# snapshot-paths

dbt_project.yml

```yml
snapshot-paths: [directorypath]
```

## Definition

Use the optional `snapshot-paths` config to tell dbt which directories contain your [snapshots](../../docs/build/snapshots.md). This is useful when snapshots live outside the default `snapshots` directory.

In dbt v1.9+, you can co-locate your snapshots with models if they are [defined using the latest YAML syntax](../../docs/build/snapshots.md).

## Default

By default, dbt will search for snapshots in the `snapshots` directory. For example, `snapshot-paths: ["snapshots"]`.

Paths specified in `snapshot-paths` must be relative to the location of your `dbt_project.yml` file. Avoid using absolute paths like `/Users/username/project/snapshots`, as it will lead to unexpected behavior and outcomes.

* ✅ **Do**

  * Use relative path:
    ```yml
    snapshot-paths: ["snapshots"]
    ```

* ❌ **Don't:**

  * Avoid absolute paths:
    ```yml
    snapshot-paths: ["/Users/username/project/snapshots"]
    ```

## Example

The following example shows how to use `snapshot-paths`:

### Use a subdirectory named `archives` instead of `snapshots`

dbt_project.yml

```yml
snapshot-paths: ["archives"]
```
