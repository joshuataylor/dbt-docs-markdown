# Use project and dataset in configurations

In BigQuery, a project is the same setting as a [`database`](./database.md), and a dataset is the same setting as a [`schema`](./schema.md). dbt creates each relation as `database.schema.identifier`. On BigQuery, that location is a project, a dataset, and the relation name.

Set the default `project` and `dataset` for a connection in [`profiles.yml`](../../docs/local/connect-data-platform/bigquery-setup.md). Declare `project` instead of `database`, and `dataset` instead of `schema`, when a model, seed, snapshot, or data test should read from or write to a different project or dataset.

* `schema` is interchangeable with the BigQuery concept `dataset`
* `database` is interchangeable with the BigQuery concept of `project`
