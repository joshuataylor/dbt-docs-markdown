# Copying grants

When you set `copy_grants: true` in dbt, it tells Snowflake to retain existing privileges when it rebuilds a table, view, or [dynamic table](./snowflake-dynamic-tables.md#copy-grants-dynamic-tables) by adding `COPY GRANTS` to its SQL. Dynamic tables need `dbt-snowflake` v1.11 or later. The default is `false`.

dbt_project.yml

```yaml
models:

  +copy_grants: true
```

`COPY GRANTS` retains existing object privileges (except ownership) on the table, view, or dynamic table when Snowflake runs `CREATE OR REPLACE`. Object ownership remains with the role that runs the rebuild.

(Applies to dbt v1.12 and earlier)

When `copy_grants` is `false`, dbt emits a bare `CREATE OR REPLACE` for tables and views. If [copying grants on CREATE OR REPLACE](https://docs.snowflake.com/en/release-notes/bcr-bundles/2026_08/bcr-2433) is enabled on your account, Snowflake keeps existing privileges even when `copy_grants` is `false`. dbt adds the grants you configured and does not remove extras.

To have dbt manage the full grant list after a recreate on these versions, set `copy_grants: true` and declare those grants. If `grants` is missing or set to `{}`, leftovers stay. From `dbt-snowflake` v1.13, `copy_grants: false` emits `IGNORE GRANTS` for tables, views, and clones instead.
