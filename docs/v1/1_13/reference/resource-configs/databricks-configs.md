# Databricks configurations

This page has a new layout

This page lists the Databricks settings as cards. Select a card to open the full page.

Share any feedback by [opening a GitHub issue](https://github.com/dbt-labs/docs.getdbt.com/issues/new/choose), or answer **Was this page helpful?** at the bottom of the page.

This page covers configurations specific to the Databricks adapter. Settings shared across adapters are documented in [Model configurations](../model-configs.md).

Most configurations can be set in `dbt_project.yml`, a properties file, or a model's `config()` block.

Compute and `query_tags` can be set in `profiles.yml` and on a model.

Topics include: tables, columns, row filters, incremental models, Python models, compute, query tags, file formats, materialized views, streaming tables, and metric views.

## [Tables](./databricks-tables.md)

[Optional Databricks settings for models materialized as tables.](./databricks-tables.md)

## [Columns and row filters](./databricks-columns.md)

[Optional Databricks column settings, including tags, masks, and row filters.](./databricks-columns.md)

## [Incremental models](./databricks-incremental-models.md)

[Choose how dbt updates an incremental model on Databricks.](./databricks-incremental-models.md)

## [Python models](./databricks-python-model-configuration.md)

[Choose how Databricks runs Python models.](./databricks-python-model-configuration.md)

## [Compute](./databricks-compute.md)

[Choose the compute resource for each Databricks model.](./databricks-compute.md)

## [Query tags](./databricks-query-tags.md)

[Attach key-value metadata to Databricks SQL queries.](./databricks-query-tags.md)

## [File formats](./databricks-file-formats.md)

[Set the default file format for Databricks tables.](./databricks-file-formats.md)

## [Materialized views](./databricks-materialized-views.md)

[Configure Databricks materialized views and streaming tables.](./databricks-materialized-views.md)

## [Metric views](./databricks-metric-views.md)

[Manage a Unity Catalog metric view with dbt.](./databricks-metric-views.md)
