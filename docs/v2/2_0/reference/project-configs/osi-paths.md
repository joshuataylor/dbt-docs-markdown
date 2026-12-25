# osi-paths

Did you know\...

Available from dbt v1.12 or with the [dbt "v1 Latest" release track](../../docs/dbt-versions/dbt-release-tracks.md).

dbt_project.yml

```yml
osi-paths: [directorypath]
```

## Definition

Use the optional `osi-paths` config to tell dbt which directories contain your [Apache Ossie semantic layer documents](../../docs/build/ossie-semantic-models.md). This is useful when those documents live outside the default `osi` and `OSI` directories, or in more than one directory.

(Applies to dbt v2.0 and later)

dbt v2 doesn't support `osi-paths`. If you set it, dbt v2 returns an unused config key error (`dbt1060`).

## Default

By default, dbt searches for Ossie documents in the `osi` and `OSI` directories, for example, `osi-paths: ["osi", "OSI"]`.

Paths specified in `osi-paths` must be relative to the location of your `dbt_project.yml` file. Avoid using absolute paths like `/Users/username/project/osi`, as it will lead to unexpected behavior and outcomes.

* ✅ **Do**

  * Use relative path:
    ```yml
    osi-paths: ["osi"]
    ```

* ❌ **Don't:**

  * Avoid absolute paths:
    ```yml
    osi-paths: ["/Users/username/project/osi"]
    ```

## Examples

Use a subdirectory named `semantic_interchange` instead of `osi`:

dbt_project.yml

```yml
osi-paths: ["semantic_interchange"]
```

Use multiple directories to organize your Ossie documents:

dbt_project.yml

```yml
osi-paths: ["osi", "external_osi"]
```
