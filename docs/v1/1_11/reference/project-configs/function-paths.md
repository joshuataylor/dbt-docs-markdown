# function-paths

dbt_project.yml

```yml
function-paths: [directorypath]
```

## Definition

Use the optional `function-paths` config to tell dbt which directories contain your [user-defined functions (UDFs)](../../docs/build/udfs.md). This is useful when functions live outside the default `functions` directory, or in more than one directory.

## Default

By default, dbt will search for functions in the `functions` directory, for example, `function-paths: ["functions"]`

## Examples

Use a subdirectory named `udfs` instead of `functions`:

dbt_project.yml

```yml
function-paths: ["udfs"]
```

Use multiple directories to organize your functions:

dbt_project.yml

```yml
function-paths: ["functions", "custom_udfs"]
```
