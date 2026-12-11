# About the `--empty` flag

note

The `--empty` flag is not available for Python models. If you use the flag with a Python model, dbt ignores it.

Use the `--empty` flag to validate the DML and DDL against the warehouse. dbt executes your SQL with zero-row inputs so you can confirm your code runs without the cost of processing actual data. The [`run`](../../reference/commands/run.md), [`build`](../../reference/commands/build.md), [`snapshot`](../../reference/commands/snapshot.md), and [`compile`](../../reference/commands/compile.md) commands support the `--empty` flag. Starting in dbt v1.12, [`seed`](../../reference/commands/seed.md) also supports the `--empty` flag for building schema-only dry runs.

(Applies to dbt v2.1 and later)

## Implicit table aliases

`--empty` wraps every `ref()`, `source()`, and `{{ this }}` in a subquery that has no name, which drops the table's implicit alias. If your model qualifies columns with the relation name (`orders.order_id`) and no explicit alias follows, the query fails at runtime.

This often happens when you move a query from your warehouse into a model and swap the table name for a `ref()`:

```sql
select

  orders.order_id

from {{ ref('orders') }}
```

To fix an individual model, write an explicit alias after the `ref()`:

```sql
select

  orders.order_id

from {{ ref('orders') }} as orders
```

To fix this across your project without editing individual models, enable the [`use_v2_empty_sql_rewrite`](../../reference/global-configs/behavior-flags/use_v2_empty_sql_rewrite.md) behavior flag in `dbt_project.yml`:

```yaml
flags:

  use_v2_empty_sql_rewrite: true
```

### Examples

Run all models in a project while building only the schemas in your development environment:

```text
dbt run --empty
```

Run a specific model:

```text
dbt run --select path/to/your_model --empty
```

dbt will build and execute the SQL, resulting in an empty schema in the data warehouse.
