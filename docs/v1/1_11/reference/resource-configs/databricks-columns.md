# Configuring columns and row filters

Add tags or masks to individual columns when you need column-level labels or data masking. Apply a row filter when a query should return only some rows.

## Column tags and masks

When materializing models of various types, you may include several optional column-level configs that are specific to the dbt-databricks plugin, in addition to the standard [column configs](../resource-properties/columns.md). Support for column tags and column masks were added in dbt-databricks v1.10.4.

| Option            | Description                                                                                                                                                                                               | Required? | Model support | Materialization support                                | Example                                           |
| ----------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------- | ------------- | ------------------------------------------------------ | ------------------------------------------------- |
| `databricks_tags` | [Tags](https://docs.databricks.com/en/data-governance/unity-catalog/tags.html) to be set on individual columns                                                                                            | Optional  | SQL†, Python† | Table, Incremental, Materialized View, Streaming Table | `{'data_classification': 'pii'}`                  |
| `column_mask`     | [Column mask](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-column-mask) configuration for dynamic data masking. Accepts `function` and optional `using_columns` properties\* | Optional  | SQL, Python   | Table, Incremental, Streaming Table                    | `{'function': 'my_catalog.my_schema.mask_email'}` |

\* `using_columns` supports all parameter types listed in [Databricks column mask parameters](https://docs.databricks.com/aws/en/sql/language-manual/sql-ref-syntax-ddl-column-mask#parameters).

† `databricks_tags` are applied via `ALTER` statements. Tags cannot be removed via dbt-databricks once applied. To remove tags, use Databricks directly or a post-hook.

This example uses the column-level configurations in the previous table:

schema.yml

```yaml
models:

  - name: customers

    columns:

      - name: customer_id

        databricks_tags:

          data_classification: "public"

      - name: email

        databricks_tags:

          data_classification: "pii"

        column_mask:

          function: my_catalog.my_schema.mask_email

          using_columns: "customer_id, 'literal string'"
```

(Applies to dbt v1.11 and later)

## `databricks_tags`

`databricks_tags` applies [Unity Catalog tags](https://docs.databricks.com/en/data-governance/unity-catalog/tags.html) to tables, columns, materialized views, and streaming tables for data governance and organization. Tags are key-value pairs that can be used for data classification, access control policies, and metadata management.

```sql
{{ config(

    materialized='streaming_table',

    databricks_tags={'pii': 'contains_email', 'team': 'analytics'}

) }}
```

This applies to both table-level and column-level `databricks_tags`. Non-string values, such as numbers or booleans, are converted to strings.

Tags are applied via `ALTER` statements after the materialization is created. Once applied, tags cannot be removed through dbt-databricks configuration changes. To remove tags, you must use Databricks directly or a post-hook.
