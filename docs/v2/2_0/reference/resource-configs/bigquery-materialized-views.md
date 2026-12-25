# Materialized views

A [materialized view](https://cloud.google.com/bigquery/docs/materialized-views-intro) is a BigQuery view the adapter can create and refresh after the base table changes. Set `materialized: materialized_view` in the project file, a property file, or the model config. These configuration parameters control partitioning, clustering, labels, expiration, encryption, and how often the view refreshes:

| Parameter                                                                                                                             | Type                   | Required | Default | Change Monitoring Support |
| ------------------------------------------------------------------------------------------------------------------------------------- | ---------------------- | -------- | ------- | ------------------------- |
| [`on_configuration_change`](./on_configuration_change.md)                            | `<string>`             | no       | `apply` | n/a                       |
| [`cluster_by`](./bigquery-partitioning-and-clustering.md#clustering-clause)          | `[<string>]`           | no       | `none`  | drop/create               |
| [`partition_by`](./bigquery-partitioning-and-clustering.md#partition-clause)         | `{<dictionary>}`       | no       | `none`  | drop/create               |
| [`enable_refresh`](#auto-refresh)                                                                                                     | `<boolean>`            | no       | `true`  | alter                     |
| [`refresh_interval_minutes`](#auto-refresh)                                                                                           | `<float>`              | no       | `30`    | alter                     |
| [`max_staleness`](#auto-refresh) (in Preview)                                                                                         | `<interval>`           | no       | `none`  | alter                     |
| [`description`](../resource-properties/description.md)                                                 | `<string>`             | no       | `none`  | alter                     |
| [`labels`](./bigquery-labels-and-tags.md#specifying-labels)                          | `{<string>: <string>}` | no       | `none`  | alter                     |
| [`resource_tags`](./bigquery-labels-and-tags.md#resource-tags)                       | `{<string>: <string>}` | no       | `none`  | alter                     |
| [`hours_to_expiration`](./bigquery-table-expiration.md#controlling-table-expiration) | `<integer>`            | no       | `none`  | alter                     |
| [`kms_key_name`](./bigquery-kms-encryption.md#using-kms-encryption)                  | `<string>`             | no       | `none`  | alter                     |

## Project file

dbt_project.yml

```yaml
models:

  <resource-path>:

    +materialized: materialized_view

    +on_configuration_change: apply | continue | fail

    +cluster_by: <field-name> | [<field-name>]

    +partition_by:

      - field: <field-name>

      - data_type: timestamp | date | datetime | int64

        # only if `data_type` is not 'int64'

      - granularity: hour | day | month | year

        # only if `data_type` is 'int64'

      - range:

        - start: <integer>

        - end: <integer>

        - interval: <integer>

    +enable_refresh: true | false

    +refresh_interval_minutes: <float>

    +max_staleness: <interval>

    +description: <string>

    +labels: {<label-name>: <label-value>}

    +resource_tags: {<tag-key>: <tag-value>}

    +hours_to_expiration: <integer>

    +kms_key_name: <path-to-key>
```

## Property file

models/properties.yml

```yaml


models:

  - name: [<model-name>]

    config:

      materialized: materialized_view

      on_configuration_change: apply | continue | fail

      cluster_by: <field-name> | [<field-name>]

      partition_by:

        - field: <field-name>

        - data_type: timestamp | date | datetime | int64

          # only if `data_type` is not 'int64'

        - granularity: hour | day | month | year

          # only if `data_type` is 'int64'

        - range:

          - start: <integer>

          - end: <integer>

          - interval: <integer>

      enable_refresh: true | false

      refresh_interval_minutes: <float>

      max_staleness: <interval>

      description: <string>

      labels: {<label-name>: <label-value>}

      resource_tags: {<tag-key>: <tag-value>}

      hours_to_expiration: <integer>

      kms_key_name: <path-to-key>
```

## SQL file config

models/\<model_name>.sql

```jinja
{{ config(

    materialized='materialized_view',

    on_configuration_change="apply" | "continue" | "fail",

    cluster_by="<field-name>" | ["<field-name>"],

    partition_by={

        "field": "<field-name>",

        "data_type": "timestamp" | "date" | "datetime" | "int64",



        # only if `data_type` is not 'int64'

        "granularity": "hour" | "day" | "month" | "year",



        # only if `data_type` is 'int64'

        "range": {

            "start": <integer>,

            "end": <integer>,

            "interval": <integer>,

        }

    },



    # auto-refresh options

    enable_refresh= true | false,

    refresh_interval_minutes=<float>,

    max_staleness="<interval>",



    # additional options

    description="<description>",

    labels={

        "<label-name>": "<label-value>",

    },

    resource_tags={

        "<tag-key>": "<tag-value>",

    },

    hours_to_expiration=<integer>,

    kms_key_name="<path_to_key>",

) }}
```

Many of these parameters correspond to their table counterparts and have been linked above. The set of parameters unique to materialized views covers [auto-refresh functionality](#auto-refresh).

Learn more about these parameters in BigQuery's docs:

* [CREATE MATERIALIZED VIEW statement](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_materialized_view_statement)
* [materialized_view_option_list](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#materialized_view_option_list)

## Auto-refresh

| Parameter                    | Type         | Required | Default | Change Monitoring Support |
| ---------------------------- | ------------ | -------- | ------- | ------------------------- |
| `enable_refresh`             | `<boolean>`  | no       | `true`  | alter                     |
| `refresh_interval_minutes`   | `<float>`    | no       | `30`    | alter                     |
| `max_staleness` (in Preview) | `<interval>` | no       | `none`  | alter                     |

BigQuery supports [automatic refresh](https://cloud.google.com/bigquery/docs/materialized-views-manage#automatic_refresh) configuration for materialized views. By default, a materialized view will automatically refresh within 5 minutes of changes in the base table, but not more frequently than once every 30 minutes. BigQuery only officially supports the configuration of the frequency (the "once every 30 minutes" frequency); however, there is a feature in preview that allows for the configuration of the staleness (the "5 minutes" refresh). dbt will monitor these parameters for changes and apply them using an `ALTER` statement.

Learn more about these parameters in BigQuery's docs:

* [materialized_view_option_list](https://cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#materialized_view_option_list)
* [max_staleness](https://cloud.google.com/bigquery/docs/materialized-views-create#max_staleness)

## Limitations

As with most data platforms, there are limitations associated with materialized views. Some worth noting include:

* Materialized view SQL has a [limited feature set](https://cloud.google.com/bigquery/docs/materialized-views-create#supported-mvs).
* Materialized view SQL cannot be updated; the materialized view must go through a `--full-refresh` (DROP/CREATE).
* The `partition_by` clause on a materialized view must match that of the underlying base table.
* While materialized views can have descriptions, materialized view *columns* cannot.
* Recreating/dropping the base table requires recreating/dropping the materialized view.

Find more information about materialized view limitations in Google's BigQuery [docs](https://cloud.google.com/bigquery/docs/materialized-views-intro#limitations).
