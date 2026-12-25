# seed-paths

dbt_project.yml

```yml
seed-paths: [directorypath]
```

## Definition

Use the optional `seed-paths` config to tell dbt which directories contain your [seed](../../docs/build/seeds.md) files. This is useful when seeds live outside the default `seeds` directory, in more than one directory, or in the same directory as models.

## Default

By default, dbt expects seeds to be located in the `seeds` directory. For example, `seed-paths: ["seeds"]`.

Paths specified in `seed-paths` must be relative to the location of your `dbt_project.yml` file. Avoid using absolute paths like `/Users/username/project/seed`, as it will lead to unexpected behavior and outcomes.

* ✅ **Do**

  * Use relative path:
    ```yml
    seed-paths: ["seed"]
    ```

* ❌ **Don't:**

  * Avoid absolute paths:
    ```yml
    seed-paths: ["/Users/username/project/seed"]
    ```

## Examples

The following examples show how to use `seed-paths`:

### Use a directory named `custom_seeds` instead of `seeds`

dbt_project.yml

```yml
seed-paths: ["custom_seeds"]
```

### Co-locate your models and seeds in the `models` directory

Note: this works because dbt is looking for different file types for seeds (`.csv` files) and models (`.sql` files).

dbt_project.yml

```yml
seed-paths: ["models"]

model-paths: ["models"]
```

### Split your seeds across two directories

Note: We recommend that you instead use two subdirectories within the `seeds/` directory to achieve a similar effect.

dbt_project.yml

```yml
seed-paths: ["seeds", "custom_seeds"]
```
