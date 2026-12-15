# Upgrades and uninstalling

## Upgrades

Upgrade both packages (`Delaware.Kentico.Xperience.Typesense` and `Delaware.Kentico.Xperience.Typesense.Admin`) to the same version, and use a version built for your Xperience version (see the version matrix in the [README](../README.md)). After upgrading Xperience itself, run the Xperience update (`dotnet run --kxp-update`) before starting the site.

## Uninstall

This integration programmatically inserts custom module classes and their configuration into the Xperience solution on startup (see `TypesenseModuleInstaller.cs`).

To remove this configuration and the added database tables perform one of the following sets of changes to your solution:

### Using Continuous Integration (CI)

1. Remove the `Delaware.Kentico.Xperience.Typesense` and `Delaware.Kentico.Xperience.Typesense.Admin` NuGet packages from the solution
1. Remove any code references to the packages (including the `CMSTypesenseSearch` configuration section if you no longer need it) and recompile your solution
1. If you are using Xperience's Continuous Integration (CI), delete the files with the paths from your CI repository folder:

   - `\App_Data\CIRepository\@global\cms.class\kenticotypesense.*\**`
   - `\App_Data\CIRepository\@global\kenticotypesense.*\**`
   - `\App_Data\CIRepository\@global\cms.resource\cms.integration.typesense*`

1. Run a CI restore, which will clean up the database tables and `CMS_Class` records.

### No Continuous Integration

If you are not using CI run the following SQL _after_ removing the NuGet packages from the solution:

```sql
drop table KenticoTypesense_TypesenseContentTypeItem
drop table KenticoTypesense_TypesenseIncludedPathItem
drop table KenticoTypesense_TypesenseIndexLanguageItem
drop table KenticoTypesense_TypesenseIndexItem
drop table KenticoTypesense_TypesenseIndexQueueItem
drop table KenticoTypesense_TypesenseQueryFieldWeightItem
drop table KenticoTypesense_TypesenseQueryItem

delete
FROM [dbo].[CMS_Class] where ClassName like 'kenticotypesense%'

delete
from [CMS_Resource] where ResourceName = 'CMS.Integration.Typesense'
```

Collections that were already created remain on the Typesense server. Delete them there if they are no longer needed.
