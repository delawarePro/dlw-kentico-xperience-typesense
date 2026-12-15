# Xperience by Kentico Typesense integration by delaware consulting

## Description

This integration enables you to create [Typesense](https://typesense.org/) search collections to collection content of pages ([content types](https://docs.xperience.io/x/gYHWCQ) with the 'Page' feature enabled) from the Xperience content tree using a code-first approach. To provide a search interface for the collectioned content, developers can use the [.NET API](https://github.com/DAXGRID/typesense-dotnet), [JavaScript API](https://github.com/typesense/typesense-js), or the [InstantSearch.js](https://typesense.org/docs/guide/search-ui-components.html) library.

**Be aware that this integration has been developed by delaware consulting and is not an official Kentico product.**

## Packages

The integration ships as two NuGet packages. Install both in the web application.

| Package | Purpose |
| ------- | ------- |
| `Delaware.Kentico.Xperience.Typesense` | Core library: Typesense client, collection strategies, indexing queue, and the services you register in `Program.cs`. |
| `Delaware.Kentico.Xperience.Typesense.Admin` | Administration UI (the **Search** application) used to create, configure and rebuild collections. It references the core package. |

Both packages are versioned together: always use the same version for the two.

## Version Matrix

| Xperience Version | Library Version |
| ----------------- | --------------- |
| 32.x              | >= 1.0.34       |
| 31.x              | 1.0.33 and earlier |

Library versions built for Xperience 31 do not work on Xperience 32 (`MissingFieldException` on `ApplicationEvents.PostStart` at startup).

## Dependencies

- [.NET 10](https://dotnet.microsoft.com/en-us/download)
- [Xperience by Kentico](https://docs.xperience.io/xp/changelog) (see the version matrix)
- A running [Typesense](https://typesense.org/docs/guide/) server. A local one can be started with [`typesense-docker-compose.yml`](typesense-docker-compose.yml).

## Package Installation

Add both packages to your web application using the .NET CLI:

```powershell
dotnet add package Delaware.Kentico.Xperience.Typesense
dotnet add package Delaware.Kentico.Xperience.Typesense.Admin
```

If you use central package management, add both versions to `Directory.Packages.props` instead.

## Quick Start

1. Add the Typesense connection to the ASP.NET Core `appsettings.json` file. All values are required, otherwise startup fails with "Typesense configuration is not valid":

   ```json
   "CMSTypesenseSearch": {
     "ApiKey": "<your Typesense API key>",
     "Node": {
       "Host": "<your Typesense host, e.g. localhost>",
       "Port": 8108,
       "Protocol": "http"
     }
   }
   ```

2. Optionally, define a custom collection strategy to control how content is processed for the collection. See [`Custom-collection-strategy.md`](docs/Custom-collection-strategy.md).
3. Register the library in `Program.cs`. The last argument selects the indexing queue: `true` for an in-memory queue, `false` for a SQL-backed queue.

   ```csharp
   // Program.cs
   // Default strategy only
   builder.Services.AddKenticoTypesense(builder.Configuration);

   // or with your own strategies
   builder.Services.AddKenticoTypesense(typesense =>
   {
       typesense.RegisterStrategy<MyCollectionStrategy>("MyStrategy");
   }, builder.Configuration, useInMemoryQueue: false);
   ```

   The Admin package needs no registration. Its module is discovered automatically at startup.
4. Start the application. The first start creates the module classes in the database. See [Continuous Integration](docs/Usage-Guide.md#continuous-integration) if you use CI/CD.
5. Create a collection in the Xperience administration, in the **Search** application added by the Admin package.
   ![Administration search edit form](/images/xperience-administration-search-collection-edit-form.jpg)
6. Rebuild the collection in the same application.
   ![Administration search collection list](/images/xperience-administration-search-collection-list.jpg)
7. Query the collection from your site, for example with a Razor view. See [`Search-collection-querying.md`](docs/Search-collection-querying.md).

A complete working setup is in [`examples/DancingGoat`](examples/DancingGoat).

## Full Instructions

View the [Usage Guide](docs/Usage-Guide.md) for more detailed instructions.

## Contributing

To see the guidelines for Contributing to Kentico open source software, please see [Kentico's `CONTRIBUTING.md`](https://github.com/Kentico/.github/blob/main/CONTRIBUTING.md) for more information and follow the [Kentico's `CODE_OF_CONDUCT`](https://github.com/Kentico/.github/blob/main/CODE_OF_CONDUCT.md).

Instructions and technical details for contributing to **this** project can be found in [Contributing Setup](docs/Contributing-Setup.md).

## License

Distributed under the MIT License. See [`LICENSE.md`](LICENSE.md) for more information.

## Support

We didn't provide support for this project, but you can submit an issue or a pull request. The feedbacks are welcome.

## Releasing a new version

1. Edit `VersionPrefix` in `Directory.Build.props` (it applies to both packages).
2. Open a pull request into `main` and merge it once CI is green.
3. Tag the merge commit and push the tag:

   ```powershell
   git checkout main; git pull
   git tag v1.0.35
   git push origin v1.0.35
   ```

   The `Release` workflow (`.github/workflows/release.yml`) runs on `v*.*.*` tags. It builds, tests, packs both packages, publishes them to nuget.org and creates a GitHub Release.
