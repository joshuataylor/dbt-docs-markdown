# alias

Specify a custom alias for a model, data test, snapshot, seed, or function and give it a more user-friendly name in the database.

## Models

Specify a custom alias for a model in your project YAML file (`dbt_project.yml`), properties YAML file (for example, `models/properties.yml`) config, or in a SQl file config block.

For example, if you have a model that calculates `sales_total` and want to give it a more user-friendly alias, you can alias it as shown in the following examples.

In the `dbt_project.yml` file, the following example sets a default `alias` for the `sales_total` model at the project level:

dbt_project.yml

```yml
models:

  your_project:

    sales_total:

      +alias: sales_dashboard
```

The following specifies an `alias` as part of the `models/properties.yml` file metadata, useful for centralized configuration:

models/properties.yml

```yml


models:

  - name: sales_total

    config:

      alias: sales_dashboard
```

The following assigns the `alias` directly in the In `models/sales_total.sql` file:

models/sales_total.sql

```sql
{{ config(

    alias="sales_dashboard"

) }}
```

This would return `analytics.finance.sales_dashboard` in the database, instead of the default `analytics.finance.sales_total`.

## Seeds

Configure a seed's alias in your project file (`dbt_project.yml`) or a properties file config (for example, `seeds/properties.yml`). The following examples demonstrate how to `alias` a seed named `product_categories` to `categories_data`.

In the `dbt_project.yml` file at the project level:

dbt_project.yml

```yml
seeds:

  your_project:

    product_categories:

      +alias: categories_data
```

In the `seeds/properties.yml` file:

seeds/properties.yml

```yml


seeds:

  - name: product_categories

    config:

      alias: categories_data
```

This would return the name `analytics.finance.categories_data` in the database.

In the following second example, the seed at `seeds/country_codes.csv` will be built as a table named `country_mappings`.

dbt_project.yml

```yml
seeds:

  jaffle_shop:

    country_codes:

      +alias: country_mappings
```

## Snapshots

Configure a snapshots's alias in your project YAML file (`dbt_project.yml` ), properties YAML file (for example, `snapshots/snapshot_name.yml`), or in a SQL file config block for the model.

The following examples demonstrate how to `alias` a snapshot named `your_snapshot` to `the_best_snapshot`.

In the `dbt_project.yml` file at the project level:

dbt_project.yml

```yml
snapshots:

  your_project:

    your_snapshot:

      +alias: the_best_snapshot
```

In the `snapshots/snapshot_name.yml` file:

snapshots/snapshot_name.yml

```yml


snapshots:

  - name: your_snapshot_name

    config:

      alias: the_best_snapshot
```

In `snapshots/your_snapshot.sql` file:

snapshots/your_snapshot.sql

```sql
{{ config(

    alias="the_best_snapshot"

) }}
```

This would build your snapshot to `analytics.finance.the_best_snapshot` in the database.

## Tests

Configure a data test's alias in your project YAML file (`dbt_project.yml` ), properties YAML file (for example, `models/properties.yml`) file, or in a SQL file config block for the model.

The following examples demonstrate how to `alias` a unique data test named `order_id` to `unique_order_id_test` to identify a specific data test.

In the `dbt_project.yml` file at the project level:

dbt_project.yml

```yml
data_tests:

  your_project:

    +alias: unique_order_id_test
```

In the `models/properties.yml` file:

models/properties.yml

```yml
models:

  - name: orders

    columns:

      - name: order_id

        data_tests:

          - unique:

              arguments: # available in v1.10.5 and higher. Older versions can set the <argument_name> as the top-level property.

                alias: unique_order_id_test
```

In `tests/unique_order_id_test.sql` file:

tests/unique_order_id_test.sql

```sql
{{ config(

    alias="unique_order_id_test",

    severity="error"

) }}
```

When using [`store_failures_as`](./store_failures_as.md), this would return the name `analytics.dbt_test__audit.orders_order_id_unique_order_id_test` in the database.

## Functions

Configure a function's alias in your project YAML file (`dbt_project.yml`), a properties YAML file (for example, `functions/properties.yml`), or in a SQL file config block.

The following examples demonstrate how to `alias` a function named `calculate_tax` to `tax_calculator`.

In the `dbt_project.yml` file at the project level:

dbt_project.yml

```yml
functions:

  your_project:

    calculate_tax:

      +alias: tax_calculator
```

In `functions/properties.yml`:

functions/properties.yml

```yml
functions:

  - name: calculate_tax

    config:

      alias: tax_calculator
```

In `functions/calculate_tax.sql`:

functions/calculate_tax.sql

```sql
{{ config(

    alias="tax_calculator"

) }}
```

This creates the function as `analytics.finance.tax_calculator` in the database. Without an alias, dbt uses the function name (`calculate_tax`) as the identifier.

When referencing the function in your project, use `{{ function('calculate_tax') }}`. dbt looks up the function name and returns the fully-qualified name using the alias, for example `analytics.finance.tax_calculator`.

## Definition

Optionally specify a custom alias for a [model](../../docs/build/models.md), [data test](../../docs/build/data-tests.md), [snapshot](../../docs/build/snapshots.md), [seed](../../docs/build/seeds.md), or [function](../../docs/build/udfs.md).

When dbt creates a relation (table/view) in a database, it creates it as: `{{ database }}.{{ schema }}.{{ identifier }}`, e.g. `analytics.finance.payments`

The standard behavior of dbt is:

* If a custom alias is *not* specified, the identifier of the relation is the resource name (i.e. the filename).
* If a custom alias is specified, the identifier of the relation is the `{{ alias }}` value.

**Note** With an [ephemeral model](../../docs/build/materializations.md), dbt will always apply the prefix `__dbt__cte__` to the CTE identifier. This means that if an alias is set on an ephemeral model, then its CTE identifier will be `__dbt__cte__{{ alias }}`, but if no alias is set then its identifier will be `__dbt__cte__{{ filename }}`.

To learn more about changing the way that dbt generates a relation's `identifier`, read [Using Aliases](../../docs/build/custom-aliases.md).
