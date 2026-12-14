# Check configurations

Available in v2

Checks are SQL queries that assert standards about your project metadata before warehouse work runs. Configs control severity, whether a check is enabled, and how `--select` filters results (`selection_filter_on`). You can set them in `dbt_project.yml`, in a check's properties YAML file, or with a `{{ config() }}` block in the check's SQL file.

## Related documentation

* [Checks](../docs/build/checks.md)
* [Check properties](./check-properties.md)
* [`dbt check` command](./commands/check.md)

## Available configurations

Checks support two kinds of configurations: [Check-specific configurations](#check-specific-configurations), which only apply to checks, and [general configurations](#general-configurations), which work across most resource types.

### Check-specific configurations

These configurations apply only to checks.

#### Project YAML file

dbt_project.yml

```yaml
checks:

  <resource-path>:

    +severity: error | warn

    +selection_filter_on: column_name | [column_names] | none
```

#### Properties YAML file

checks/\_checks.yml

```yaml
version: 2



checks:

  - name: check-name

    config:

      severity: error | warn

      selection_filter_on: column_name | [column_names] | none
```

#### SQL config

checks/\<check_name>.sql

```sql
{{ config(

    severity = "error" | "warn",

    selection_filter_on = "column_name" | ["column_names"] | "none"

) }}



select ...

from {{ info_schema('models') }}

where ...
```

### General configurations

General configurations apply across multiple resource types.

#### Project YAML file

dbt_project.yml

```yaml
checks:

  <resource-path>:

    +enabled: true | false

    +tags: string | [string]

    +meta: {dictionary}
```

#### Properties YAML file

checks/\_checks.yml

```yaml
version: 2



checks:

  - name: check-name

    config:

      enabled: true | false

      tags: string | [string]

      meta: {dictionary}
```

#### SQL config

checks/\<check_name>.sql

```sql
{{ config(

    enabled = true | false,

    tags = ["string"],

    meta = {"key": "value"}

) }}



select ...

from {{ info_schema('models') }}

where ...
```

## Examples

The following examples show how to set `severity: warn` and how to use `selection_filter_on` so `--select` scopes check results.

### Warn on check failure

You can use `severity: warn` when rolling out a new rule gradually. Issues are logged but the build does not fail.

checks/\_public_models_have_owners.yml

```yaml
checks:

  - name: public_models_have_owners

    config:

      severity: warn  # default is error
```

### Filter by a specific column

The `edges` table has no `unique_id` column, so checks that query it won't return one. When you use `--select`, dbt looks for a `unique_id` column to scope results and finds none, so the check runs against the whole project regardless of the selector. Set `selection_filter_on` to the columns that contain resource IDs so `--select` scopes rows by those columns. For example, the `multiple_sources_joined` check aggregates by `child_unique_id`, so only that column needs to be set:

checks/\_multiple_sources_joined.yml

```yaml
checks:

  - name: multiple_sources_joined

    config:

      selection_filter_on: child_unique_id
```
