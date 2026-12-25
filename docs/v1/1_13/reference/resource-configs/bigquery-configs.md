# BigQuery configurations

This page has a new layout

Each BigQuery setting now has its own page. This page lists the settings as cards. Select a card to open the full page.

Share any feedback by [opening a GitHub issue](https://github.com/dbt-labs/docs.getdbt.com/issues/new/choose), or answer **Was this page helpful?** at the bottom of the page.

This page covers configurations specific to the BigQuery adapter. Settings shared across adapters are documented in [Model configurations](../model-configs.md).

Most configurations can be set in `dbt_project.yml`, a properties file, or a model's `config()` block.

`reservation` can be set in `profiles.yml`, in `dbt_project.yml`, or on a model.

Topics include: using project and dataset instead of database and schema, partitioning and clustering, reservations, encryption keys, labels and tags, incremental merge behavior, table expiration, authorized views, materialized views, and Python models.

## [Project and dataset](./bigquery-project-and-dataset.md)

[Declare project and dataset in place of database and schema.](./bigquery-project-and-dataset.md)

## [Partitioning and clustering](./bigquery-partitioning-and-clustering.md)

[Partition and cluster BigQuery tables so queries scan less data.](./bigquery-partitioning-and-clustering.md)

## [Reservations](./bigquery-reservations.md)

[Route dbt jobs in BigQuery to a specific reservation.](./bigquery-reservations.md)

## [KMS encryption](./bigquery-kms-encryption.md)

[Set a customer-managed encryption key on BigQuery tables.](./bigquery-kms-encryption.md)

## [Labels and tags](./bigquery-labels-and-tags.md)

[Add labels, tags, and policy tags to BigQuery tables and views.](./bigquery-labels-and-tags.md)

## [Merge behavior](./bigquery-merge-behavior.md)

[Choose how dbt updates an incremental model in BigQuery.](./bigquery-merge-behavior.md)

## [Table expiration](./bigquery-table-expiration.md)

[Make dbt-created BigQuery tables expire after a set number of hours.](./bigquery-table-expiration.md)

## [Authorized views](./bigquery-authorized-views.md)

[Let a view read datasets that the querying user cannot access directly.](./bigquery-authorized-views.md)

## [Materialized views](./bigquery-materialized-views.md)

[Configure BigQuery materialized views, including how they refresh.](./bigquery-materialized-views.md)

## [Python models](./bigquery-python-model-configuration.md)

[Choose how BigQuery runs Python models and which packages they use.](./bigquery-python-model-configuration.md)

## [Unit tests](./bigquery-unit-tests.md)

[Use BigQuery pseudocolumns in unit test fixtures and include every field of a STRUCT.](./bigquery-unit-tests.md)
