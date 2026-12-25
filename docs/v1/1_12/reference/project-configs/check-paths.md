# check-paths

Available in v2

dbt_project.yml

```yml
check-paths: [directorypath]
```

## Definition

`check-paths` tells dbt which directories contain your [checks](../../docs/build/checks.md). Use this when checks live outside the default `checks` directory, or in more than one directory.

## Default

By default, dbt looks for checks in the `checks` directory.

dbt_project.yml

```yml
check-paths: ["checks"]
```

## Examples

Use a subdirectory named `project_rules` instead of `checks`:

dbt_project.yml

```yml
check-paths: ["project_rules"]
```

Use multiple directories:

dbt_project.yml

```yml
check-paths: ["checks", "shared_checks"]
```
