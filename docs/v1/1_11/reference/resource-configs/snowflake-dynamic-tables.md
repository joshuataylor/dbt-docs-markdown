# Dynamic tables

The Snowflake adapter supports [dynamic tables](https://docs.snowflake.com/en/user-guide/dynamic-tables-about). This materialization is specific to Snowflake, which means that any model configuration that would normally come along for the ride from `dbt` (like with a `view`) may not be available for dynamic tables. This gap will decrease in future patches and versions. While this materialization is specific to Snowflake, it very much follows the implementation of [materialized views](../../docs/build/materializations.md#Materialized-View). In particular, dynamic tables have access to the `on_configuration_change` setting. Dynamic tables are supported with the following configuration parameters:

(Applies to dbt v1.11 and earlier)

| Parameter                                                                                                                 | Type                   | Required | Default     | Change Monitoring Support |
| ------------------------------------------------------------------------------------------------------------------------- | ---------------------- | -------- | ----------- | ------------------------- |
| [`on_configuration_change`](./on_configuration_change.md)                | `<string>`             | no       | `apply`     | n/a                       |
| [`target_lag`](#target-lag)                                                                                               | `<string>`             | yes      |             | alter                     |
| [`snowflake_warehouse`](./snowflake-virtual-warehouses.md)               | `<string>`             | yes      |             | alter                     |
| [`refresh_warehouse`](#refresh-warehouse)                                                                                 | `<string>`             | no       | `None`      | alter                     |
| [`refresh_mode`](#refresh-mode)                                                                                           | `<string>`             | no       | `AUTO`      | refresh                   |
| [`initialize`](#initialize)                                                                                               | `<string>`             | no       | `ON_CREATE` | n/a                       |
| [`cluster_by`](./snowflake-table-clustering.md#dynamic-table-clustering) | `<string>` or `<list>` | no       | `None`      | alter                     |
| [`immutable_where`](#immutable-where)                                                                                     | `<string>`             | no       | `None`      | alter                     |
| [`copy_grants`](#copy-grants-dynamic-tables)                                                                              | `<boolean>`            | no       | `false`     | full refresh              |

## Project YAML file

dbt_project.yml

```yaml
models:

  <resource-path>:

    +materialized: dynamic_table

    +on_configuration_change: apply | continue | fail

    +target_lag: downstream | <time-delta>

    +snowflake_warehouse: <warehouse-name>

    +refresh_warehouse: <warehouse-name>

    +refresh_mode: AUTO | FULL | INCREMENTAL

    +initialize: ON_CREATE | ON_SCHEDULE 

    +cluster_by: <column-name> | [<column-name>, <column-name>, ...]

    +immutable_where: <condition>

    +copy_grants: true | false
```

## Properties YAML file

models/properties.yml

```yaml


models:

  - name: [<model-name>]

    config:

      materialized: dynamic_table

      on_configuration_change: apply | continue | fail

      target_lag: downstream | <time-delta>

      snowflake_warehouse: <warehouse-name>

      refresh_warehouse: <warehouse-name>

      refresh_mode: AUTO | FULL | INCREMENTAL

      initialize: ON_CREATE | ON_SCHEDULE 

      cluster_by: <column-name> | [<column-name>, <column-name>, ...]

      immutable_where: <condition>

      copy_grants: true | false
```

## SQL file config

models/\<model_name>.sql

```jinja


{{ config(

    materialized="dynamic_table",

    on_configuration_change="apply" | "continue" | "fail",

    target_lag="downstream" | "<integer> seconds | minutes | hours | days",

    snowflake_warehouse="<warehouse-name>",

    refresh_warehouse="<warehouse-name>",

    refresh_mode="AUTO" | "FULL" | "INCREMENTAL",

    initialize="ON_CREATE" | "ON_SCHEDULE", 

    cluster_by="<column-name>" | ["<column-name>", "<column-name>", ...],

    immutable_where="<condition>",

    copy_grants=true | false,



) }}
```

Learn more about these parameters in Snowflake's [docs](https://docs.snowflake.com/en/sql-reference/sql/create-dynamic-table):

## Target lag

Snowflake allows two configuration scenarios for scheduling automatic refreshes:

* **Time-based** — Provide a value of the form `<int> { seconds | minutes | hours | days }`. For example, if the dynamic table needs to be updated every 30 minutes, use `target_lag='30 minutes'`.
* **Downstream** — Applicable when the dynamic table is referenced by other dynamic tables. In this scenario, `target_lag='downstream'` allows for refreshes to be controlled at the target, instead of at each layer.

Learn more about `target_lag` in Snowflake's [docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-refresh#understanding-target-lag). Please note that Snowflake supports a target lag of 1 minute or longer.

(Applies to dbt v1.11 and later)

## Refresh warehouse

Starting `dbt-snowflake` v1.11, you can use the `refresh_warehouse` parameter in your model configuration to specify a separate warehouse for the dynamic table's self-refresh operations. This is separate from [`snowflake_warehouse`](./snowflake-virtual-warehouses.md), which controls DDL execution. By setting `refresh_warehouse`, you can use a smaller warehouse for automatic refreshes while keeping a larger `snowflake_warehouse` for DDL operations.

To configure the `refresh_warehouse` parameter in your model, refer to the following example:

models/\<model_name>.sql

```sql
{{ config(

    materialized='dynamic_table',

    snowflake_warehouse='LARGE_EXECUTION_WH',

    refresh_warehouse='SMALL_REFRESH_WH',

    target_lag='1 hour'

) }}



select * from {{ source('raw', 'events') }}
```

**Key points:**

* If `refresh_warehouse` is not set, `snowflake_warehouse` is used for both DDL execution and self-refresh operations.
* You can change `refresh_warehouse` on an existing dynamic table without a full refresh.
* To revert to the default behavior after setting a refresh warehouse, remove the `refresh_warehouse` parameter from your model configuration or explicitly set it to `None`.

Learn more about the `WAREHOUSE` parameter in [Snowflake's docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-warehouses).

## Refresh mode

Snowflake allows three options for refresh mode:

* **AUTO** — Enforces an incremental refresh of the dynamic table by default. If the `CREATE DYNAMIC TABLE` statement does not support the incremental refresh mode, the dynamic table is automatically created with the full refresh mode.
* **FULL** — Enforces a full refresh of the dynamic table, even if the dynamic table can be incrementally refreshed.
* **INCREMENTAL** — Enforces an incremental refresh of the dynamic table. If the query that underlies the dynamic table can’t perform an incremental refresh, dynamic table creation fails and displays an error message.

Learn more about `refresh_mode` in [Snowflake's docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-refresh).

## Initialize

Snowflake allows two options for initialize:

* **ON_CREATE** — Refreshes the dynamic table synchronously at creation. If this refresh fails, dynamic table creation fails and displays an error message.
* **ON_SCHEDULE** — Refreshes the dynamic table at the next scheduled refresh.

Learn more about `initialize` in [Snowflake's docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-refresh).

(Applies to dbt v1.11 and later)

## Immutable where

Snowflake allows you to mark certain rows of a dynamic table as immutable using the `IMMUTABLE WHERE` clause. This prevents Snowflake from applying updates or deletions to matching rows during refreshes, so historical data stays the same and refreshes run faster.

From dbt v1.11, you can configure this using the `immutable_where` configuration. This config accepts a SQL condition expression and rows that match it are treated as immutable and won’t be updated or deleted during future refreshes.

For example, to mark data older than 1 day as immutable since historical data typically doesn't change:

```sql
{{ config(

    materialized='dynamic_table',

    snowflake_warehouse='MY_WH',

    target_lag='1 hour',

    immutable_where='ts < CURRENT_TIMESTAMP() - INTERVAL \'1 DAY\''

) }}



select

    id,

    ts,

    value

from {{ source('raw', 'events') }}
```

**Key points:**

* The config supports Jinja rendering (for example, dbt variables and macros), as long as the rendered result is a valid Snowflake SQL condition.
* To remove the immutable constraint from an existing dynamic table, set `immutable_where` to `None`.
* You can change `immutable_where` without a full refresh.

Learn more about `IMMUTABLE WHERE` in [Snowflake's docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-immutability-constraints).

## Copy grants (dynamic tables)

When you set `copy_grants: true` in dbt on a dynamic table, dbt adds `COPY GRANTS` to `CREATE OR REPLACE DYNAMIC TABLE` during `--full-refresh`. Snowflake retains existing privileges on the new table (except ownership). The default is `false`.

This is the same [`copy_grants`](./snowflake-copying-grants.md) config used for tables and views. Snowflake's [CREATE OR REPLACE grant change](https://docs.snowflake.com/en/release-notes/bcr-bundles/2026_08/bcr-2433) does not list dynamic tables, and dbt does not emit `IGNORE GRANTS` for them.

To configure the `copy_grants` parameter, refer to the following example:

```sql
{{ config(

    materialized='dynamic_table',

    snowflake_warehouse='MY_WH',

    target_lag='1 hour',

    copy_grants=true

) }}



select * from {{ source('raw', 'events') }}
```

Learn more about `COPY GRANTS` in [Snowflake's docs](https://docs.snowflake.com/en/sql-reference/sql/create-dynamic-table).

## Limitations

As with materialized views on most data platforms, there are limitations associated with dynamic tables. Some worth noting include:

* Dynamic table SQL has a [limited feature set](https://docs.snowflake.com/en/user-guide/dynamic-tables-tasks-create#query-constructs-not-currently-supported-in-dynamic-tables).
* Dynamic table SQL cannot be updated; the dynamic table must go through a `--full-refresh` (DROP/CREATE).
* Dynamic tables cannot be downstream from: materialized views, external tables, streams.
* Dynamic tables cannot reference a view that is downstream from another dynamic table.

Find more information about dynamic table limitations in Snowflake's [docs](https://docs.snowflake.com/en/user-guide/dynamic-tables-tasks-create#dynamic-table-limitations-and-supported-functions).

For dbt limitations, [Model contracts](../../docs/mesh/govern/model-contracts.md) are not supported.

## Troubleshooting dynamic tables

If your dynamic table model fails to rerun with the following error message after the initial execution:

```sql
SnowflakeDynamicTableConfig.__init__() missing 6 required positional arguments: 'name', 'schema_name', 'database_name', 'query', 'target_lag', and 'snowflake_warehouse'
```

Ensure that `QUOTED_IDENTIFIERS_IGNORE_CASE` on your account is set to `FALSE`.
