# asset-paths

dbt_project.yml

```yml
asset-paths: [directorypath]
```

## Definition

Use the optional `asset-paths` config to list directories whose files dbt copies to the `target` directory when you run `docs generate`. This is useful when you want images from your repository to render in your project documentation.

## Default

By default, dbt will not copy any additional files as part of docs generate. For example, `asset-paths: []`.

Paths specified in `asset-paths` must be relative to the location of your `dbt_project.yml` file. Avoid using absolute paths like `/Users/username/project/assets`, as it will lead to unexpected behavior and outcomes.

* ✅ **Do**

  * Use relative path:
    ```yml
    asset-paths: ["assets"]
    ```

* ❌ **Don't**

  * Avoid absolute paths:
    ```yml
    asset-paths: ["/Users/username/project/assets"]
    ```

## Example

The following example shows how to use `asset-paths`:

### Compile files in the `assets` subdirectory as part of `docs generate`

dbt_project.yml

```yml
asset-paths: ["assets"]
```

Any files included in this directory will be copied to the `target/` directory as part of `dbt docs generate`, making them accessible as images in your project documentation.

Check out the full writeup on including images in your descriptions [here](../resource-properties/description.md#include-an-image-from-your-repo-in-your-descriptions).
