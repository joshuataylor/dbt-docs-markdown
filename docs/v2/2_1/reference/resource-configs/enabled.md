# enabled

## Models

dbt_project.yml

```yml
models:

  <resource-path>:

    +enabled: true | false
```

models/\<modelname>.sql

```sql


{{ config(

  enabled=true | false

) }}



select ...
```

(Applies to dbt v1.9 and later)

models/properties.yml

```yaml
models:

  - name: <model_name>

    config:

      enabled: true | false
```

## Seeds

dbt_project.yml

```yml
seeds:

  <resource-path>:

    +enabled: true | false
```

(Applies to dbt v1.9 and later)

seeds/properties.yml

```yaml
seeds:

  - name: <seed_name>

    config:

      enabled: true | false
```

## Snapshots

dbt_project.yml

```yml
snapshots:

  <resource-path>:

    +enabled: true | false
```

(Applies to dbt v1.9 and later)

snapshots/properties.yml

```yaml


snapshots:

  - name: snapshot_name

    config:

      enabled: true | false
```

snapshots/\<filename>.sql

```sql
# Configuring in a SQL file is a legacy method and not recommended. Use the property file instead.



{% snapshot snapshot_name %}



{{ config(

  enabled=true | false

) }}



select ...



{% endsnapshot %}
```

## Tests

dbt_project.yml

```yml
data_tests:

  <resource-path>:

    +enabled: true | false
```

tests/\<filename>.sql

```sql
{% test <testname>() %}



{{ config(

  enabled=true | false

) }}



select ...



{% endtest %}
```

tests/\<filename>.sql

```sql
{{ config(

  enabled=true | false

) }}
```

models/properties.yml

```yaml
models:

  - name: <model_name>

    columns:

      - name: <column_name>

        data_tests:

          - <test_name>:

              config:

                enabled: true | false
```

## Unit tests

Did you know\...

Available from dbt v1.8 or with the [dbt "v1 Latest" release track](../../docs/dbt-versions/dbt-release-tracks.md).

dbt_project.yml

```yml
unit_tests:

  <resource-path>:

    +enabled: true | false
```

models/properties.yml

```yaml
unit_tests:

  - name: [<test-name>]

    config:

      enabled: true | false
```

## Sources

dbt_project.yml

```yaml
sources:

  <resource-path>:

    +enabled: true | false
```

models/properties.yml

```yaml


sources:

  - name: [<source-name>]

    config:

      enabled: true | false

    tables:

      - name: [<source-table-name>]

        config:

          enabled: true | false
```

## Analyses

analyses/properties.yml

```yaml
analyses:

  - name: <analysis_name>

    config:

      enabled: true | false
```

To configure analyses at the project level, set the [`require_corrected_analysis_fqns`](../global-configs/behavior-flags/require_corrected_analysis_fqns.md) flag to `true` in your `dbt_project.yml`.

dbt_project.yml

```yaml
flags:

  require_corrected_analysis_fqns: true



analyses:

  +enabled: true | false
```

## Metrics

dbt_project.yml

```yaml
metrics:

  <resource-path>:

    +enabled: true | false
```

models/properties.yml

```yaml


metrics:

  - name: [<metric-name>]

    config:

      enabled: true | false
```

## Exposures

dbt_project.yml

```yaml
exposures:

  <resource-path>:

    +enabled: true | false
```

models/properties.yml

```yaml


exposures:

  - name: [<exposure-name>]

    config:

      enabled: true | false
```

## Semantic models

dbt_project.yml

```yaml
semantic-models:

  <resource-path>:

    +enabled: true | false
```

(Applies to dbt v1.12 and later)

models/properties.yml

```yaml
models:

  - name: model_name

    semantic_model:

      enabled: true | false # Required under 'semantic_model'
```

## Saved queries

dbt_project.yml

```yaml
saved-queries:

  <resource-path>:

    +enabled: true | false
```

models/properties.yml

```yaml
saved_queries:

  - name: [<saved_query_name>]

    config:

      enabled: true | false
```

## Functions

dbt_project.yml

```yaml
functions:

  <resource-path>:

    +enabled: true | false
```

functions/properties.yml

```yaml
functions:

  - name: [<function-name>]

    config:

      enabled: true | false
```

## Skills

(Applies to dbt v2.0 and later)

dbt_project.yml

```yaml
skills:

  <resource-path>:

    +enabled: true | false
```

For [agent skills](../../docs/dbt-ai/package-skills.md), the resource path is the package that ships the skill, followed by the skill's name:

dbt_project.yml

```yaml
skills:

  demo_skills:

    naming-conventions:

      +enabled: false
```

A package's own `skills` config sets the defaults for the skills it ships, and your root project's `skills` config overrides it. Disabling a skill is how you resolve two packages that ship skills with the same name.

## Definition

An optional configuration for enabling or disabling a resource.

* Default: true

When a resource is disabled, dbt will not consider it as part of your project. Note that this can cause compilation errors.

If you instead want to exclude a model from a particular run, consider using the `--exclude` parameter as part of the [model selection syntax](../node-selection/syntax.md)

If you are disabling models because they are no longer being used, but you want to version control their SQL, consider making them an [analysis](../../docs/build/analyses.md) instead.

## Examples

### Disable a model in a package in order to use your own version of the model.

This could be useful if you want to change the logic of a model in a package. For example, if you need to change the logic in the `segment_web_page_views` from the `segment` package ([original model](https://github.com/dbt-labs/segment/blob/a8ff2f892b009a69ec36c3061a87e437f0b0ea93/models/base/segment_web_page_views.sql)):

1. Add a model named `segment_web_page_views` (the same name) to your own project.
2. To avoid a compilation error due to duplicate models, disable the segment package's version of the model like so:

dbt_project.yml

```yml
models:

  segment:

    base:

      segment_web_page_views:

        +enabled: false
```

(Applies to dbt v2.0 and later)

### Disable Semantic Layer resources from a package

Some packages may define Semantic Layer resources (semantic models, metrics, saved queries) using an older specification that isn’t compatible with dbt v2.

To use these packages with dbt v2 while keeping your own semantic layer definitions, disable the package’s semantic layer resources in the relevant YAML file.

dbt_project.yml

```yml
# Disable the package's time spine model (if it conflicts with yours)

models:

  ad_reporting:

    semantic_models:

      metricflow_time_spine:

        +enabled: false



# Disable all semantic layer resources from the package

semantic-models:

  ad_reporting:

    +enabled: false



metrics:

  ad_reporting:

    +enabled: false



saved-queries:

  ad_reporting:

    +enabled: false
```
