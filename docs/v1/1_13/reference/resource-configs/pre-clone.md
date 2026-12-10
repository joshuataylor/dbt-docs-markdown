# pre_clone

## Project YAML file

dbt_project.yml

```yaml
models:

  <resource-path>:

    +state:

      pre_clone: never | if_missing | always



snapshots:

  <resource-path>:

    +state:

      pre_clone: never | if_missing | always
```

## Properties YAML file

models/\<filename>.yml

```yaml
models:

  - name: my_model

    config:

      state:

        pre_clone: never | if_missing | always
```

snapshots/\<filename>.yml

```yaml
snapshots:

  - name: my_snapshot

    relation: source('my_source', 'my_table')

    config:

      state:

        pre_clone: never | if_missing | always
```

## SQL file config

models/\<filename>.sql

```sql
{{ config(

    state={

      "pre_clone": "never" | "if_missing" | "always"

    }

) }}
```

## Definition

`pre_clone` controls whether and when dbt State clones incremental models and snapshots from the environment you defer to before a run. It applies to any target schema, including your development schema and the temporary pull request schemas used by continuous integration (CI) jobs.

| Value                  | Behavior                                                                                                                                                                                            |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `never`                | Never pre-clone. dbt uses the table in the target schema if it exists and builds it from scratch otherwise.                                                                                         |
| `if_missing` (default) | Clone only if the table doesn't exist in the target schema. Subsequent runs build on the existing table.                                                                                            |
| `always`               | Clone before every run, even if the table already exists in the target schema. This ensures the target table starts each run with the same data as its counterpart in the environment you defer to. |

note

Non-incremental materializations are never pre-cloned. This setting has no effect on them.

## Examples

### Test an incremental model in a temporary CI schema

Suppose `fct_orders` is an incremental model that already exists in the environment your CI job defers to. With the default `if_missing` setting, the first time the job builds `fct_orders` in a new pull request schema, dbt clones the table into that schema and then runs the model incrementally. If the table still exists on the next run for the same pull request, dbt uses it without cloning again.

To verify the clone, open the CI run's debug logs in the dbt platform run details.

### Always sync development with production

Use `always` when you want development to reflect the current production state before every run:

models/fct_orders.yml

```yaml
models:

  - name: fct_orders

    config:

      state:

        pre_clone: always
```

### Isolate dev state from production

Use `never` when you want development to be fully independent from production:

dbt_project.yml

```yaml
models:

  +state:

    pre_clone: never
```

## Related docs

* [About dbt State](../../docs/deploy/dbt-state-about.md)
* [Set up dbt State](../../docs/deploy/dbt-state-setup.md)
