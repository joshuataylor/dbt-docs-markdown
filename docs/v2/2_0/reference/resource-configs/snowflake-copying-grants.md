# Copying grants

When you set `copy_grants: true` in dbt, it tells Snowflake to retain existing privileges when it rebuilds a table, view, or [dynamic table](./snowflake-dynamic-tables.md#copy-grants-dynamic-tables) by adding `COPY GRANTS` to its SQL. Dynamic tables need `dbt-snowflake` v1.11 or later. The default is `false`.

dbt_project.yml

```yaml
models:

  +copy_grants: true
```

`COPY GRANTS` retains existing object privileges (except ownership) on the table, view, or dynamic table when Snowflake runs `CREATE OR REPLACE`. Object ownership remains with the role that runs the rebuild.

(Applies to dbt v1.13 and later)

When `copy_grants` is `false` or unset, dbt adds `IGNORE GRANTS` for tables, views, and clones. That drops existing privileges on recreate, so [copying grants on CREATE OR REPLACE](https://docs.snowflake.com/en/release-notes/bcr-bundles/2026_08/bcr-2433) does not leave leftover grants. dbt then applies your [`grants`](./grants.md) config as usual.

This `IGNORE GRANTS` path does not apply to [dynamic tables](./snowflake-dynamic-tables.md#copy-grants-dynamic-tables).
