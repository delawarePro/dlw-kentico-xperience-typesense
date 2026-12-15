# Create a custom collection strategy

The primary functionality of this library is enabled through a custom "collection strategy", which is entirely based on your
content model and search experience. The steps below describe how to define it. A complete, working example is in
[`examples/DancingGoat/Search`](../examples/DancingGoat/Search).

## Implement a collection strategy type

Derive from `DefaultTypesenseCollectionStrategy` (which implements `ITypesenseCollectionStrategy`) to customize how page or content items are processed.

The strategy is [registered as transient](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection#transient) in the DI container, so it can use constructor injection for the services you need to gather content (for example `IContentQueryExecutor` and `IContentQueryResultMapper`).

## Create the search result model

Typesense stores one document per item. Define the document shape by deriving from `TypesenseSearchResultModel`, which already contains `id`, `ItemGuid`, `ItemName`, `ContentTypeName`, `LanguageName` and `Url`:

```csharp
public class DancingGoatSimpleSearchResultModel : TypesenseSearchResultModel
{
    [JsonPropertyName("Title")]
    public string Title { get; set; } = string.Empty;

    public DancingGoatSimpleSearchResultModel(string id) : base(id)
    {
    }
}
```

Setting `RemoveFromIndex = true` on a returned model deletes that document from Typesense.

## Declare the collection fields

Override `GetTypesenseCollectionSettings` to declare the fields of the Typesense collection schema. Start from the base settings (which declare `ItemGuid`, `ContentTypeName`, `LanguageName` and `Url`) and add your own fields. See the [Typesense schema documentation](https://typesense.org/docs/latest/api/collections.html#schema-parameters) for field types and options.

```csharp
public override async Task<ITypesenseCollectionSettings> GetTypesenseCollectionSettings(TypesenseCollection collection, bool enableNestedFields = false)
{
    // Locale is only set when the collection has exactly one language
    string? locale = GetCollectionLanguage(collection);

    var settings = await base.GetTypesenseCollectionSettings(collection, enableNestedFields);
    settings.Fields.Add(new Field(nameof(DancingGoatSimpleSearchResultModel.Title), FieldType.String, false, locale: locale));
    return settings;
}
```

## Specify a mapping process

Override `MapToTypesenseObjectsOrNull(ICollectionEventItemModel item)` and map each item to the result model(s) that should be stored. Returning `null` skips the item.

`ICollectionEventItemModel` is an abstraction of any item being processed. It is either a `CollectionEventWebPageItemModel` (web page item) or a `CollectionEventReusableItemModel` (reusable content item). Every item matching the collection configured in the administration (languages, channel, strategy, and paths with content types) is processed.

```csharp
public class ExampleSearchCollectionStrategy : DefaultTypesenseCollectionStrategy
{
    private readonly IContentQueryExecutor queryExecutor;
    private readonly IContentQueryResultMapper mapper;

    public ExampleSearchCollectionStrategy(IContentQueryExecutor queryExecutor, IContentQueryResultMapper mapper)
    {
        this.queryExecutor = queryExecutor;
        this.mapper = mapper;
    }

    public override async Task<IEnumerable<TypesenseSearchResultModel>?> MapToTypesenseObjectsOrNull(ICollectionEventItemModel item)
    {
        // Pattern matching gives access to the web page specific fields
        if (item is not CollectionEventWebPageItemModel webPageItem
            || !string.Equals(item.ContentTypeName, HomePage.CONTENT_TYPE_NAME, StringComparison.OrdinalIgnoreCase))
        {
            return null;
        }

        var page = await GetPage<HomePage>(
            webPageItem.ItemGuid,
            webPageItem.WebsiteChannelName,
            webPageItem.LanguageName,
            HomePage.CONTENT_TYPE_NAME);

        if (page is null)
        {
            return null;
        }

        return [new DancingGoatSimpleSearchResultModel(webPageItem.ItemGuid.ToString("D"))
        {
            Title = page.HomePageBanner.FirstOrDefault()?.BannerHeaderText ?? string.Empty
        }];
    }
}
```

Use `ItemGuid` as the document `id` so that updates replace the existing document instead of adding a new one.

### Retrieving web page content

It is up to your implementation how to retrieve the data to store. Any web page item can be retrieved with a query like the one below. It takes the item's GUID, channel and language from the event model:

```csharp
private async Task<T?> GetPage<T>(Guid id, string channelName, string languageName, string contentTypeName)
    where T : IWebPageFieldsSource, new()
{
    var query = new ContentItemQueryBuilder()
        .ForContentType(contentTypeName,
            config => config
                .WithLinkedItems(4)
                .ForWebsite(channelName)
                .Where(where => where.WhereEquals(nameof(WebPageFields.WebPageItemGUID), id))
                .TopN(1))
        .InLanguage(languageName);

    var result = await queryExecutor.GetWebPageResult(query, mapper.Map<T>);
    return result.FirstOrDefault();
}
```

To store the rendered text of a page, see [Scraping web page content](Scraping-web-page-content.md).

## Keeping related content up to date

If an indexed item has relationships to other items, and updates to those items should trigger reindexing of the original item, override `FindItemsToReindex(CollectionEventWebPageItemModel changedItem)` and/or `FindItemsToReindex(CollectionEventReusableItemModel changedItem)`. Both return the items that should be reindexed because of the incoming change. By default they return just the changed item.

For example, an `ArticlePage` web page links to reusable `Article` items. When an `Article` changes, the linked pages should be reindexed:

```csharp
public override async Task<IEnumerable<ICollectionEventItemModel>> FindItemsToReindex(CollectionEventReusableItemModel changedItem)
{
    var reindexedItems = new List<ICollectionEventItemModel>();

    if (string.Equals(changedItem.ContentTypeName, Article.CONTENT_TYPE_NAME, StringComparison.OrdinalIgnoreCase))
    {
        var query = new ContentItemQueryBuilder()
            .ForContentType(ArticlePage.CONTENT_TYPE_NAME,
                config => config
                    .WithLinkedItems(4)
                    // A reusable item has no website channel, so use the channel that holds the pages
                    .ForWebsite(INDEXED_WEBSITECHANNEL_NAME)
                    // Retrieves all ArticlePages that link to the changed item
                    .Linking(nameof(ArticlePage.ArticlePageArticle), new[] { changedItem.ItemID }))
            .InLanguage(changedItem.LanguageName);

        var pages = await queryExecutor.GetWebPageResult(query, mapper.Map<ArticlePage>);

        foreach (var page in pages)
        {
            // Each returned item is passed to MapToTypesenseObjectsOrNull
            reindexedItems.Add(new CollectionEventWebPageItemModel(
                page.SystemFields.WebPageItemID,
                page.SystemFields.WebPageItemGUID,
                changedItem.LanguageName,
                ArticlePage.CONTENT_TYPE_NAME,
                page.SystemFields.WebPageItemName,
                page.SystemFields.ContentItemIsSecured,
                page.SystemFields.ContentItemContentTypeID,
                page.SystemFields.ContentItemCommonDataContentLanguageID,
                INDEXED_WEBSITECHANNEL_NAME,
                page.SystemFields.WebPageItemTreePath,
                page.SystemFields.WebPageItemParentID,
                page.SystemFields.WebPageItemOrder,
                string.Empty)); // url
        }
    }
    else
    {
        // Not an Article: just reindex the item itself
        reindexedItems.Add(changedItem);
    }

    return reindexedItems;
}
```

The `FindItemsToReindex` methods only identify the items to process. Do not build the Typesense documents there. That is done in `MapToTypesenseObjectsOrNull`.

## DI Registration

Register your strategies when adding the library to the application services in `Program.cs`. The name is what administrators select as the "Indexing strategy" of a collection in the Xperience administration.

```csharp
// Program.cs

// Default behavior only (the default strategy is registered as "Default")
builder.Services.AddKenticoTypesense(builder.Configuration);

// or: register custom strategies
builder.Services.AddKenticoTypesense(typesense =>
    typesense.RegisterStrategy<ExampleSearchCollectionStrategy>("ExampleStrategy"),
    builder.Configuration,
    useInMemoryQueue: false);
```
