# Snowflake configurations

This page has a new layout

Each Snowflake setting now has its own page. This page lists the settings as cards. Select a card to open the full page.

Share any feedback by [opening a GitHub issue](https://github.com/dbt-labs/docs.getdbt.com/issues/new/choose), or answer **Was this page helpful?** at the bottom of the page.

This page covers configurations specific to the Snowflake adapter. Settings shared across adapters are documented in [Model configurations](../model-configs.md).

Most configurations can be set in `dbt_project.yml`, a properties file, or a model's `config()` block.

The default warehouse is set in `profiles.yml`. Set `snowflake_warehouse` on a model to override it.

Topics include: dynamic and interactive tables, transient and temporary tables, query tags, clustering, incremental merge behavior, Python models, virtual warehouses, grants and access policies, semantic views, table tags, and secure views.

Snowflake column size change

[Snowflake plans to increase](https://docs.snowflake.com/en/release-notes/bcr-bundles/un-bundled/bcr-2118) the default column size for string and binary data types in September 2026. `dbt-snowflake` versions below v1.10.6 may fail to build certain incremental models when this change is deployed.

 Assess impact and required actions

If you're using a `dbt-snowflake` version below v1.10.6 or have not yet migrated to a [release track](../../docs/dbt-versions/dbt-release-tracks.md) in the dbt platform, your adapter version is incompatible with this change and may fail to build incremental models that meet *both* of the following conditions:

* Contain string columns with collation defined
* Use the `on_schema_change='sync_all_columns'` config

To check whether this change affects your project, run the following [list](../commands/list.md) command:

```bash
dbt ls -s config.materialized:incremental,config.on_schema_change:sync_all_columns --resource-type model
```

* If the command returns `No nodes selected!`, no action is required.

* If the command returns one or more models (for example, `Found 1000 models, 644 macros`), you may be impacted if those models have string columns that don't specify a width. In that case, upgrade to a version that includes the fix:

  * **dbt v1**: `dbt-snowflake` v1.10.6 or later. For upgrade instructions, refer to [Upgrade adapters](../../docs/local/install-dbt.md) in the dbt v1 installation instructions.
  * **dbt platform**: Any release track (**v1 Latest**, **v1 Compatible**, **v1 Extended**, or **v1 Fallback**).
  * **dbt v2**: v2.0.0.

  This ensures your incremental models can safely handle schema changes while maintaining required collation settings.

## [Snowflake Iceberg support](../../docs/build/iceberg/adapters/snowflake-iceberg-support.md)

[Understand Snowflake support for Apache Iceberg.](../../docs/build/iceberg/adapters/snowflake-iceberg-support.md)

## [Dynamic tables](./snowflake-dynamic-tables.md)

[Configure Snowflake dynamic tables in dbt, including refresh, warehouses, and limitations.](./snowflake-dynamic-tables.md)

## [Interactive tables](./snowflake-interactive-tables.md)

[Configure Snowflake interactive tables in dbt.](./snowflake-interactive-tables.md)

## [Semantic Views](./snowflake-semantic-views.md)

[Install and configure Snowflake Semantic Views with the dbt_semantic_view package.](./snowflake-semantic-views.md)

## [Temporary tables](./snowflake-temporary-tables.md)

[Choose when Snowflake incremental builds use a temporary table.](./snowflake-temporary-tables.md)

## [Transient tables](./snowflake-transient-tables.md)

[Configure Snowflake transient tables in dbt.](./snowflake-transient-tables.md)

## [Query tags](./snowflake-query-tags.md)

[Tag Snowflake queries so you can find them later.](./snowflake-query-tags.md)

## [Merge behavior](./snowflake-merge-behavior.md)

[Choose how dbt builds incremental Snowflake models.](./snowflake-merge-behavior.md)

## [Table clustering](./snowflake-table-clustering.md)

[Cluster Snowflake tables, incremental models, and dynamic tables.](./snowflake-table-clustering.md)

## [Python model configuration](./snowflake-python-model-configuration.md)

[Configure Snowflake Python models that run with Snowpark.](./snowflake-python-model-configuration.md)

## [Virtual warehouses](./snowflake-virtual-warehouses.md)

[Choose the Snowflake warehouse dbt uses for models and tests.](./snowflake-virtual-warehouses.md)

## [Copying grants](./snowflake-copying-grants.md)

[Keep Snowflake grants when dbt rebuilds a table, view, or dynamic table.](./snowflake-copying-grants.md)

## [Row access policies](./snowflake-row-access-policies.md)

[Apply Snowflake row access policies to tables, views, and dynamic tables.](./snowflake-row-access-policies.md)

## [Table tags](./snowflake-table-tags.md)

[Add Snowflake tags to tables, views, and dynamic tables.](./snowflake-table-tags.md)

## [Secure views](./snowflake-secure-views.md)

[Hide a Snowflake view's definition from other roles.](./snowflake-secure-views.md)

## [Source freshness](./snowflake-source-freshness.md)

[Understand how Snowflake source freshness uses the LAST_ALTERED column.](./snowflake-source-freshness.md)

## [Pagination](./snowflake-pagination.md)

[Control how dbt pages through large Snowflake object listings.](./snowflake-pagination.md)
