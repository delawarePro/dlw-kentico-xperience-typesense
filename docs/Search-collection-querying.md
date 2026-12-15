# Search collection querying

## Rebuild the Search collection

Each collection will initially be empty after creation until you create or modify some content.

To collection all existing content, rebuild the collection in Xperience's Administration within the Search application added by this library.

## Create a search result model

Derive from `TypesenseSearchResultModel`. It already contains `ItemGuid`, `ItemName`, `ContentTypeName`, `LanguageName`, `Url` and the document `id`. Add the fields your collection strategy stores, using `JsonPropertyName` to match the Typesense field names.

```csharp
public class DancingGoatSearchResultModel : TypesenseSearchResultModel
{
    [JsonPropertyName("Title")]
    public string Title { get; set; } = string.Empty;

    [JsonPropertyName("Content")]
    public string Content { get; set; } = string.Empty;

    public DancingGoatSearchResultModel(string id) : base(id)
    {
    }
}
```

## Create a search service

Inject the `ITypesenseClient` from the [Typesense .NET client](https://github.com/DAXGRID/typesense-dotnet) (registered by `AddKenticoTypesense`) and search the collection with `SearchParameters`. `QueryBy` lists the fields to search, and the parameters also support filters, facets and sorting. The collection name is the name you gave the collection in the Xperience administration.

```csharp
public class SearchService
{
    private readonly ITypesenseClient typesenseClient;

    public SearchService(ITypesenseClient typesenseClient) => this.typesenseClient = typesenseClient;

    public async Task<SearchResult<DancingGoatSearchResultModel>> GlobalSearch(
        string collectionName,
        string searchText,
        int page = 1,
        int pageSize = 10)
    {
        page = Math.Max(page, 1);

        var searchParameters = new SearchParameters(searchText)
        {
            Page = page,
            PerPage = pageSize,
            QueryBy = "Title,Content",
        };

        return await typesenseClient.Search<DancingGoatSearchResultModel>(collectionName, searchParameters);
    }
}
```

Register the service in `Program.cs`, for example `services.AddSingleton<SearchService>();`. See `examples/DancingGoat/Search/Services` for simple and advanced variants.

## Display Results

Create a controller which uses `SearchService` to display a view with a search bar.

```csharp
[Route("[controller]")]
public class SearchController : Controller
{
    private readonly SearchService searchService;

    private const string NAME_OF_DEFAULT_COLLECTION = "Default";

    public SearchController(SearchService searchService) => this.searchService = searchService;

    [HttpGet]
    public async Task<IActionResult> Index(string query, int pageSize = 10, int page = 1, string? collectionName = null)
    {
        var results = await searchService.GlobalSearch(collectionName ?? NAME_OF_DEFAULT_COLLECTION, query, page, pageSize);
        return View(results);
    }
}
```

The view is `Views/Search/Index.cshtml`. The model is `SearchResult<T>`: iterate `Model.Hits` and read each result through `item.Document`. `Model.Found` is the total number of matches and `Model.Page` the current page. A complete view with a search form and pagination is in `examples/DancingGoat/Views/Search`.

```cshtml
@model Typesense.SearchResult<DancingGoatSearchResultModel>

<h1>Search</h1>

<form asp-action="Index" method="get">
    <input class="form-control" name="query" />
    <input type="submit" value="Search" />
</form>

@foreach (var item in Model.Hits)
{
    <div class="row search-tile">
        <h3 class="h4 search-tile-title">
            <a href="@item.Document.Url">@item.Document.Title</a>
        </h3>
    </div>
}
```
