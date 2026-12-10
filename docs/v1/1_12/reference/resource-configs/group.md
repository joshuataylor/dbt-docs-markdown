# group

## Models

dbt_project.yml

```yml
models:



  <resource-path>:

    +group: GROUP_NAME
```

models/schema.yml

```yml


models:

  - name: MODEL_NAME

    config:

      group: GROUP # changed to config in v1.10
```

models/\<modelname>.sql

```sql


{{ config(

  group='GROUP_NAME'

) }}



select ...
```

## Seeds

dbt_project.yml

```yml
models:

  <resource-path>:

    +group: GROUP_NAME
```

seeds/properties.yml

```yml
seeds:

  - name: [SEED_NAME]

    config:

      group: GROUP_NAME # changed to config in v1.10
```

## Snapshots

dbt_project.yml

```yml
snapshots:

  <resource-path>:

    +group: GROUP_NAME
```

(Applies to dbt v1.9 and later)

snapshots/properties.yml

```yaml


snapshots:

  - name: snapshot_name

    config:

      group: GROUP_NAME
```

snapshots/\<filename>.sql

```sql
{% snapshot snapshot_name %}



{{ config(

  group='GROUP_NAME'

) }}



select ...



{% endsnapshot %}
```

## Tests

dbt_project.yml

```yml
data_tests:

  <resource-path>:

    +group: GROUP_NAME
```

tests/properties.yml

```yml


<resource_type>:

  - name: <resource_name>

    data_tests:

      - <test_name>:

          config:

            group: GROUP_NAME
```

tests/\<filename>.sql

```sql
{% test <testname>() %}



{{ config(

  group='GROUP_NAME'

) }}



select ...



{% endtest %}
```

tests/\<filename>.sql

```sql
{{ config(

  group='GROUP_NAME'

) }}
```

## Analyses

analyses/\<filename>.yml

```yml


analyses:

  - name: ANALYSIS_NAME

    config:

      group: GROUP_NAME # changed to config in v1.10
```

## Metrics

dbt_project.yml

```yaml
metrics:

  <resource-path>:

    +group: GROUP_NAME
```

models/metrics.yml

```yaml


metrics:

  - name: [METRIC_NAME]

    config:

      group: GROUP_NAME
```

## Semantic models

dbt_project.yml

```yaml
semantic-models:

  <resource-path>:

    +group: GROUP_NAME
```

(Applies to dbt v1.12 and later)

models/file_name.yml

```yaml
models:

  - name: model_name

    semantic_model:

      enabled: true

      group: group_name
```

## Saved queries

dbt_project.yml

```yaml
saved-queries:

  <resource-path>:

    +group: GROUP_NAME
```

models/semantic_models.yml

```yaml
saved_queries:

  - name: SAVED_QUERY_NAME

    config:

      group: GROUP_NAME
```

Note that for backwards compatibility, `group` is supported as a top-level key, but without the capabilities of config inheritance.

## Definition

An optional configuration for assigning a group to a resource. When a resource is grouped, dbt will allow it to reference private models within the same group.

For more details on reference access between resources in groups, check out [model access](../../docs/mesh/govern/model-access.md#groups).

## Examples

### Prevent a 'marketing' group model from referencing a private 'finance' group model

This is useful if you want to prevent other groups from building on top of models that are rapidly changing, experimental, or otherwise internal to a group or team.

models/schema.yml

```yml
models:

  - name: finance_model

    config:

      group: finance # changed to config in v1.10

      access: private # changed to config in v1.10

  - name: marketing_model

    config:

      group: marketing # changed to config in v1.10
```

models/marketing_model.sql

```sql
select * from {{ ref('finance_model') }}
```

```shell
$ dbt run -s marketing_model

...

dbt.exceptions.DbtReferenceError: Parsing Error

  Node model.jaffle_shop.marketing_model attempted to reference node model.jaffle_shop.finance_model, 

  which is not allowed because the referenced node is private to the finance group.
```

## Related docs

* [Model Access](../../docs/mesh/govern/model-access.md#groups)
* [Defining groups](../../docs/build/groups.md)
