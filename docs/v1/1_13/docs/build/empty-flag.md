# About the `--empty` flag

note

The `--empty` flag is not available for Python models. If you use the flag with a Python model, dbt ignores it.

Use the `--empty` flag to validate the DML and DDL against the warehouse. dbt executes your SQL with zero-row inputs so you can confirm your code runs without the cost of processing actual data. The [`run`](../../reference/commands/run.md), [`build`](../../reference/commands/build.md), [`snapshot`](../../reference/commands/snapshot.md), and [`compile`](../../reference/commands/compile.md) commands support the `--empty` flag. Starting in dbt v1.12, [`seed`](../../reference/commands/seed.md) also supports the `--empty` flag for building schema-only dry runs.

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
