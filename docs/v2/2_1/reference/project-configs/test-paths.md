# test-paths

dbt_project.yml

```yml
test-paths: [directorypath]
```

## Definition

Use the optional `test-paths` config to tell dbt which directories contain your [singular tests](../../docs/build/data-tests.md#singular-data-tests) and [custom generic tests](../../docs/build/data-tests.md#generic-data-tests). This is useful when tests live outside the default `tests` directory.

## Default

Without specifying this config, dbt will search for tests in the `tests` directory, that is, `test-paths: ["tests"]`. Specifically, it will look for `.sql` files containing:

* Generic test definitions in the `tests/generic` subdirectory
* Singular tests (all other files)

Paths specified in `test-paths` must be relative to the location of your `dbt_project.yml` file. Avoid using absolute paths like `/Users/username/project/test`, as it will lead to unexpected behavior and outcomes.

* ✅ **Do**

  * Use relative path:
    ```yml
    test-paths: ["test"]
    ```

* ❌ **Don't:**

  * Avoid absolute paths:
    ```yml
    test-paths: ["/Users/username/project/test"]
    ```

## Example

The following example shows how to use `test-paths`:

### Use a subdirectory named `custom_tests` instead of `tests` for data tests

dbt_project.yml

```yml
test-paths: ["custom_tests"]
```
