# analysis-paths

dbt_project.yml

```yml
analysis-paths: [directorypath]
```

## Definition

`analysis-paths` tells dbt which directories contain your [analyses](../../docs/build/analyses.md). dbt compiles the `.sql` files in these directories as analyses. Use this config if your analyses live outside the default directories.

## Default

(Applies to dbt v2.0 and later)

Without specifying this config, dbt looks for analyses in the `analyses` and `analysis` directories. Setting `analysis-paths: []` is treated as unset, so dbt still uses these defaults.

The [`dbt init` command](../commands/init.md) also sets this value to `analyses` in the starter project ([source](https://github.com/dbt-labs/dbt-starter-project/blob/HEAD/dbt_project.yml#L15)).

Paths specified in `analysis-paths` must be relative to the location of your `dbt_project.yml` file. Avoid using absolute paths like `/Users/username/project/analyses`, as it will lead to unexpected behavior and outcomes.

* ✅ **Do**

  * Use relative path:
    ```yml
    analysis-paths: ["analyses"]
    ```

* ❌ **Don't**

  * Avoid absolute paths:
    ```yml
    analysis-paths: ["/Users/username/project/analyses"]
    ```

## Examples

The following examples show how to use `analysis-paths`:

### Use a subdirectory named `analyses`

This is the value populated by the [`dbt init` command](../commands/init.md).

dbt_project.yml

```yml
analysis-paths: ["analyses"]
```

### Use a subdirectory named `custom_analyses`

dbt_project.yml

```yml
analysis-paths: ["custom_analyses"]
```
