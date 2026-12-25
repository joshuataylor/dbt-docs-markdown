# Unit tests

BigQuery has two behaviors that affect how you write [unit test](../../docs/build/unit-tests.md) fixture rows. You can include pseudocolumns, such as `_FILE_NAME`, directly in `given` rows without using `format: sql`, and you must list every field of a `STRUCT` column. This page covers both.

## Pseudocolumns

Only supported in BigQuery

Pseudocolumn support in unit tests is only available for BigQuery projects in dbt v2 and later, or in the dbt platform ([v1 Latest or any v2 release track](../../docs/dbt-versions/dbt-release-tracks.md)). This will be supported in `dbt-bigquery` in a future release.

Pseudocolumns are queryable columns that don't appear in the information schema, such as [`_FILE_NAME`](https://docs.cloud.google.com/bigquery/docs/query-cloud-storage-data#query_the_file_name_pseudo-column) on [external tables](https://docs.cloud.google.com/bigquery/docs/external-tables) and [`_TABLE_SUFFIX`](https://docs.cloud.google.com/bigquery/docs/querying-wildcard-tables#filtering_selected_tables_using_table_suffix) on wildcard tables.

You can include pseudocolumns directly in `dict` or `csv` fixture rows without using `format: sql`. For example:

my_external_model.sql

```sql
select id, value, _FILE_NAME as source_file

from {{ source('my_source', 'external_table') }}
```

schema.yml

```yaml
unit_tests:

  - name: test_external_model

    model: my_external_model

    given:

      - input: source('my_source', 'external_table')

        rows:

          - {id: 1, value: "foo", _FILE_NAME: "gs://my-bucket/file1.csv"}

          - {id: 2, value: "bar", _FILE_NAME: "gs://my-bucket/file2.csv"}

    expect:

      rows:

        - {id: 1, source_file: "gs://my-bucket/file1.csv"}

        - {id: 2, source_file: "gs://my-bucket/file2.csv"}
```

Note the following considerations:

(Applies to dbt v2.0 and later)

* `_FILE_NAME`, `_TABLE_SUFFIX`, and `_CHANGE_TYPE` are supported in unit test fixture rows. For timestamp and date pseudocolumns (such as `_PARTITIONTIME` and `_PARTITIONDATE`), use [`format: sql`](../resource-properties/unit-tests.md) to cast values to the correct type.
* If you omit `_FILE_NAME` from a `given` fixture row, dbt defaults the value to `null`.
* Your model must define an alias for `_FILE_NAME` and `_TABLE_SUFFIX`, because BigQuery does not allow a column name to start with `_FILE_` or `_TABLE_`. In `expect` rows, use that alias.

## Limitations

In a BigQuery [unit test](../../docs/build/unit-tests.md), list every field of a `STRUCT` in the test rows, including fields that can be null. You cannot use only a subset of fields.

If a test row leaves a field out:

* dbt casts each value in those rows to the column's real type.
* BigQuery tries to cast the shorter `STRUCT` to the full `STRUCT`, and the test fails.
* `struct("VALUE" as name)` cannot fill a `STRUCT` that also has `description` and `date`.
* BigQuery returns `Invalid cast from STRUCT<name STRING> to STRUCT<name STRING, description STRING, date TIMESTAMP>`.
* dbt does not fill the missing fields with null.
