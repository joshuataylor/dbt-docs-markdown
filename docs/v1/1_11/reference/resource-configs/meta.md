# meta

## Models

dbt_project.yml

```yml
models:

  <resource-path>:

    +meta: {<dictionary>}
```

models/schema.yml

```yml


models:

  - name: model_name

    config:

      meta: {<dictionary>}



    columns:

      - name: column_name

        config:

          meta: {<dictionary>} # changed to config in v1.10 and backported to 1.9
```

The `meta` config can be defined:

* Under the `models` config in the project file (shown in previous 'models/schema.yml' example)
* Under the `models` config in the project file (`dbt_project.yml`)
* in a `config()` Jinja macro within a model's SQL file

See [configs and properties](../configs-and-properties.md) for details.

## Sources

dbt_project.yml

```yml
sources:

  <resource-path>:

    +meta: {<dictionary>}
```

models/schema.yml

```yml


sources:

  - name: model_name

    config:

      meta: {<dictionary>}



    tables:

      - name: table_name

        config:

          meta: {<dictionary>}



        columns:

          - name: column_name

            config:

              meta: {<dictionary>} # changed to config in v1.10 and backported to 1.9
```

## Seeds

dbt_project.yml

```yml
seeds:

  <resource-path>:

    +meta: {<dictionary>}
```

seeds/schema.yml

```yml


seeds:

  - name: seed_name

    config:

      meta: {<dictionary>}



    columns:

      - name: column_name

        config:

          meta: {<dictionary>} # changed to config in v1.10 and backported to 1.9
```

The `meta` config can be defined:

* Under the `seeds` config in the property file (shown in previous 'seeds/schema.yml' example)
* Under the `seeds` config in the project file (`dbt_project.yml`). See [configs and properties](../configs-and-properties.md) for details.

## Snapshots

dbt_project.yml

```yml
snapshots:

  <resource-path>:

    +meta: {<dictionary>}
```

snapshots/schema.yml

```yml


snapshots:

  - name: snapshot_name

    config:

      meta: {<dictionary>}



    columns:

      - name: column_name

        config:

          meta: {<dictionary>} # changed to config in v1.10 and backported to 1.9
```

The `meta` config can be defined:

* under the `snapshots` config in the properties file (shown in previous `snapshots/schema.yml` example)
* under the `snapshots` config in the project file (`dbt_project.yml`)
* in a `config()` Jinja macro within a snapshot's SQL block

See [configs and properties](../configs-and-properties.md) for details.

## Tests

Use the `meta` field to add metadata to [generic](../../docs/build/data-tests.md#generic-data-tests) or [singular tests](../../docs/build/data-tests.md#singular-data-tests). `meta` accepts key-value pairs, is compiled into `manifest.json`, and appears in auto-generated documentation.

**Generic data tests**

Add `meta` under the `config` block in your `properties.yml` file:

models/properties.yml

```yaml
models:

  - name: my_model

    columns:

      - name: my_column

        data_tests:

          - unique:

              config:

                meta:

                  owner: "docs team"
```

Or set defaults in `dbt_project.yml`:

dbt_project.yml

```yaml
data_tests:

  my_project:

    +meta:

      owner: "docs team"
```

**Singular data tests**

Add `meta` in the SQL test file using `config()`:

tests/my_singular_test.sql

```sql
{{ config(meta={'owner': 'docs team'}) }}



select * from {{ ref('my_model') }}

where my_column is null
```

Or document in `tests/properties.yml`:

tests/properties.yml

```yaml
data_tests:

  - name: my_singular_test

    config:

      meta:

        owner: "analytics_team"
```

## Unit tests

Did you know\...

Available from dbt v1.8 or with the [dbt "v1 Latest" release track](../../docs/dbt-versions/dbt-release-tracks.md).

dbt_project.yml

```yml
unit_tests:

  <resource-path>:

    +meta: {<dictionary>}
```

models/\<filename>.yml

```yml
unit_tests:

  - name: <test-name>

    config:

      meta: {<dictionary>}
```

## Analyses

The `meta` config is not currently supported for analyses.

## Macros

dbt_project.yml

```yml
macros:

  <resource-path>:

    +meta: {<dictionary>}
```

macros/schema.yml

```yml
macros:

  - name: macro_name

    config: 

      meta: {<dictionary>} # changed to config in v1.11

    arguments:

      - name: argument_name
```

## Exposures

dbt_project.yml

```yml
exposures:

  <resource-path>:

    +meta: {<dictionary>}
```

models/exposures.yml

```yml


exposures:

  - name: exposure_name

    config:

      meta: {<dictionary>} # changed to config in v1.10
```

## Semantic models

(Applies to dbt v1.11 and earlier)

Configure `meta` in your [semantic models](../../docs/build/semantic-models.md) YAML file or under the `semantic-models` config block in the `dbt_project.yml` file.

dbt_project.yml

```yml
semantic-models:

  <resource-path>:

    +meta: {<dictionary>}
```

models/semantic_models.yml

```yml
semantic_models:

  - name: semantic_model_name

    config:

      meta: {<dictionary>}
```

(Applies to dbt v1.11 and earlier)

[Dimensions](../../docs/build/dimensions.md), [entities](../../docs/build/entities.md), and [measures](../../docs/build/measures.md) can also have their own `meta` configurations.

models/semantic_models.yml

```yml
semantic_models:

  - name: semantic_model_name

    config:

      meta: {<dictionary>}



    dimensions:

      - name: dimension_name

        config:

          meta: {<dictionary>}



    entities:

      - name: entity_name

        config:

          meta: {<dictionary>}



    measures:

      - name: measure_name

        config:

          meta: {<dictionary>}
```

The `meta` config can be defined:

* Under the `semantic-models` config in the properties file (as showing in previous `models/semantic_models.yml` example)
* Under the `semantic-models` config in the project file (`dbt_project.yml`). See [configs and properties](../configs-and-properties.md) for details.

## Metrics

dbt_project.yml

```yml
metrics:

  <resource-path>:

    +meta: {<dictionary>}
```

(Applies to dbt v1.11 and earlier)

models/metrics.yml

```yml
metrics:

  - name: number_of_people

    label: "Number of people"

    description: Total count of people

    type: simple

    type_params:

      measure: people

    config:

      meta:

        my_meta_config: 'config_value'
```

## Saved queries

dbt_project.yml

```yml
saved-queries:

  <resource-path>:

    +meta: {<dictionary>}
```

models/semantic_models.yml

```yml
saved_queries:

  - name: saved_query_name

    config:

      meta: {<dictionary>}
```

## Functions

dbt_project.yml

```yml
functions:

  <resource-path>:

    +meta: {<dictionary>}
```

functions/properties.yml

```yaml
functions:

  - name: function_name

    config:

      meta: {<dictionary>}
```

## Definition

The `meta` config sets metadata for a resource and accepts any key-value pairs. This metadata is compiled into the `manifest.json` file generated by dbt, and is visible in the auto-generated documentation.

Depending on the resource you're configuring, `meta` may be available within the `config` property, and/or as a top-level key. (For backwards compatibility, `meta` is often (but not always) supported as a top-level key, though without the capabilities of config inheritance.)

Effect on state comparison

Changes to `meta`, including at the column level, don't trigger [`state:modified`](../node-selection/methods.md#state). dbt treats `meta` (and `tags`) as metadata only, since it doesn't affect how a resource is materialized. Refer to [caveats to state comparison](../node-selection/state-comparison-caveats.md#tags-and-meta) for more detail.

## Examples

To demonstrate how to use the `meta` config, here are some examples:

* [Designate a model owner](#designate-a-model-owner)
* [Designate a source column as containing PII](#designate-a-source-column-as-containing-pii)
* [Configure one meta attribute for all seeds](#configure-one-meta-attribute-for-all-seeds)
* [Override one meta attribute for a single model](#override-one-meta-attribute-for-a-single-model)
* [Assign owner and favorite_color in the dbt_project.yml as a config property](#assign-owner-and-favorite_color-in-the-dbt_projectyml-as-a-config-property)
* [Assign meta to semantic model](#assign-meta-to-semantic-model)
* [Assign meta to dimensions, measures, entities](#assign-meta-to-dimensions-measures-entities)
* [Add meta to generic and singular data tests](#add-meta-to-generic-and-singular-data-tests)
* [Access meta values in Python models](#access-meta-values-in-python-models)

### Designate a model owner

Additionally, indicate the maturity of a model using a `model_maturity:` key.

models/schema.yml

```yml


models:

  - name: users

    config:

      meta:

        owner: "@alice"

        model_maturity: in dev
```

### Designate a source column as containing PII

models/schema.yml

```yml


sources:

  - name: salesforce

    tables:

      - name: account

        config:

          meta:

            contains_pii: true

        columns:

          - name: email

            config:

              meta: # changed to config in v1.10 and backported to 1.9

                contains_pii: true
```

### Configure one meta attribute for all seeds

dbt_project.yml

```yml
seeds:

  +meta:

    favorite_color: red
```

### Override one meta attribute for a single model

models/my_model.sql

```sql
{{ config(meta = {

    'single_key': 'override'

}) }}



select 1 as id
```

### Assign owner and favorite_color in the dbt_project.yml as a config property

dbt_project.yml

```yml
models:

  jaffle_shop:

    +meta:

      owner: "@alice"

      favorite_color: red
```

### Assign meta to semantic model

(Applies to dbt v1.11 and earlier)

The following example shows how to assign a `meta` value to a [semantic model](../../docs/build/semantic-models.md) in the `semantic_model.yml` file and `dbt_project.yml` file:

#### Semantic model

```yaml
semantic_models:

  - name: transaction 

    model: ref('fact_transactions')

    description: "Transaction fact table at the transaction level. This table contains one row per transaction and includes the transaction timestamp."

    defaults:

      agg_time_dimension: transaction_date

    config:

      meta:

        data_owner: "Finance team"

        used_in_reporting: true
```

#### dbt_project.yml

```yaml
semantic-models:

  jaffle_shop:

    +meta:

      used_in_reporting: true
```

### Assign meta to dimensions, measures, entities

(Applies to dbt v1.11 and earlier)

#### Semantic model

The following example shows how to assign a `meta` value to a [dimension](../../docs/build/dimensions.md), [entity](../../docs/build/entities.md), and [measure](../../docs/build/measures.md) in a semantic model:

semantic_model.yml

```yml
semantic_models:

  - name: semantic_model

    ...

    dimensions:

      - name: order_date

        type: time

        config:

          meta:

            data_owner: "Finance team"

            used_in_reporting: true

    entities:

      - name: customer_id

        type: primary

        config:

          meta:

            description: "Unique identifier for customers"

            data_owner: "Sales team"

            used_in_reporting: false

    measures:

      - name: count_of_users

        expr: user_id

        config:

          meta:

            used_in_reporting: true
```

#### dbt_project.yml

This second example shows how to assign a `data_owner` and additional metadata value to a dimension in the `dbt_project.yml` file using the `+meta` syntax. The similar syntax can be used for entities and measures.

dbt_project.yml

```yml
semantic-models:

  jaffle_shop:

    ...

    dimensions:

      - name: order_date

        config:

          meta:

            data_owner: "Finance team"

            used_in_reporting: true
```

### Add meta to generic and singular data tests

The following examples show how to add `meta` to [generic data tests](../../docs/build/data-tests.md#generic-data-tests) in a `properties.yml` file, and to [singular data tests](../../docs/build/data-tests.md#singular-data-tests) using `config()`. You can also set defaults in `dbt_project.yml` or `tests/properties.yml`.

#### Generic data test

models/properties.yml

```yaml
models:

  - name: orders

    columns:

      - name: order_id

        data_tests:

          - not_null:

              config:

                meta:

                  owner: "@data_team"
```

#### Singular data test

tests/assert_order_ids.sql

```sql
{{ config(meta={'owner': '@data_team'}) }}



select *

from {{ ref('orders') }}

where order_id is null
```

### Access meta values in Python models

To access custom `meta` values in [Python models](../../docs/build/python-models.md), use the `dbt.config.meta_get()` method.

For example, if you have a model named `my_python_model` and you want to store custom values, you can do the following:

models/schema.yml

```yml
models:

  - name: my_python_model

    config:

      meta:

        batch_size: 1000

        processing_mode: "incremental"
```

models/my_python_model.py

```python
def model(dbt, session):

    # Access custom values stored in meta directly

    batch_size = dbt.config.meta_get("batch_size")

    processing_mode = dbt.config.meta_get("processing_mode")

    

    # Use the meta values in your model logic

    df = dbt.ref("upstream_model")

    

    if processing_mode == "incremental":

        df = df.limit(batch_size)

    

    return df
```
