# dbt Information Schema

Available in v2

The dbt Information Schema is a contracted interface into your project’s metadata. You can query it using SQL with [`dbt show`](#querying-with-dbt-show) or in your [checks](#using-the-information-schema-in-checks).

The metadata is stored as [Parquet](https://parquet.apache.org/) files, which are more compact and efficient to query than JSON artifacts. For example, a project whose `manifest.json` and `catalog.json` total \~70 MB has an Information Schema of \~5 MB.

The Information Schema doesn't use warehouse compute to build or to query it. dbt writes the files from its internal project metadata, using an embedded DuckDB engine that runs inside the dbt process. You don't need to install, configure, or manage DuckDB to use the Information Schema.

(Applies to dbt v2.1 and later)

`dbt build` and `dbt run` write the Information Schema to a versioned directory (such as `target/info_schema/v1/`) by default. For `dbt compile` and `dbt parse`, use the [`--generate-info-schema`](#generating-the-information-schema) flag. The available metadata grows as dbt processes your project:

* Parsing provides basic project metadata
* Compiling adds model column types and column-level lineage (with `--static-analysis strict`)
* Running or building adds runtime results

Use `dbt show --inline` to run SQL queries or `dbt show --info` to query a view by name. You can also read the files with Parquet-compatible tools such as Pandas or Polars.

For available tables and their descriptions, see [Information Schema tables](../../reference/info-schema.md).

dbt Wizard also uses the Information Schema to understand your project. Refer to [How dbt Wizard works](../dbt-ai/wizard-how-it-works.md#dbt-information-schema) to learn more.

## Generating the Information Schema

(Applies to dbt v2.1 and later)

`dbt build` and `dbt run` write the Information Schema automatically. For `dbt compile` and `dbt parse`, pass `--generate-info-schema` or set `DBT_ENGINE_GENERATE_INFO_SCHEMA=true` explicitly.

By default, the `dbt.node_columns` table contains only YAML-declared columns for both models and sources.

* To include inferred model column types and column-level lineage, add `--static-analysis strict`:

  (Applies to dbt v2.1 and later)

  ```shell
  dbt build --static-analysis strict
  ```

  With this flag, dbt infers column types from your model SQL. Source columns are still limited to what's declared in YAML.

* To include warehouse column types and all columns from sources used by the selected nodes, add [`--write-catalog`](../../reference/commands/cmd-docs.md#--write-catalog-flag) on `dbt build` or `dbt run`:

  (Applies to dbt v2.1 and later)

  ```shell
  dbt build --write-catalog

  dbt build --static-analysis strict --write-catalog # to get inferred model column types and column-level lineage
  ```

* For [`dbt parse`](../../reference/commands/parse.md), the Information Schema contains no column types, no lineage, and no runtime results, because `dbt parse` doesn't connect to your warehouse.

* `dbt show` reads your project's metadata directly, so you don't need to generate anything before using the command. (Applies to dbt v2.1 and later) For `dbt compile` and `dbt parse`, use `--generate-info-schema` to export Parquet files to disk (for example, to read them with [external tools](#querying-with-external-tools)).

(Applies to dbt v2.1 and later)

* To opt out of generating the Information Schema by default on `dbt build` or `dbt run`, use the `--no-generate-info-schema` flag.

### Schema directory

The Information Schema Parquet files live in a versioned subdirectory under your project's `target/info_schema/` directory (or wherever you've set with [`--info-schema-dir`](#overriding-the-output-directory)). They aren't stored in your data warehouse.

#### Overriding the output directory

Use `--info-schema-dir` or `DBT_ENGINE_INFO_SCHEMA_DIR` to write the Information Schema to a custom directory. The versioned subdirectory (`v1/`) is still appended under whatever directory you set.

(Applies to dbt v2.1 and later)

```shell
dbt build --info-schema-dir /tmp/my_schema

# writes to /tmp/my_schema/v1/
```

## Querying the Information Schema

You can query the Information Schema locally with `dbt show` or any Parquet-compatible tool.

### Querying with `dbt show`

Use `dbt show --info <view>` to query a view directly from the CLI:

```shell
dbt show --info models

dbt show --info models --format json --limit 20
```

This queries the intermediate views directly, without connecting to your warehouse. `--info <view>` is equivalent to `--inline "select * from {{ info_schema('<view>') }}"`.

You can also use `--inline` SQL that calls `{{ info_schema() }}` directly:

```shell
dbt show --inline "select name from {{ info_schema('models') }} order by name"
```

### Querying with external tools

Point any Parquet-compatible tool at the files in `target/info_schema/v1/`. For example, with pandas:

```python
import pandas as pd

models = pd.read_parquet("target/info_schema/v1/dbt.models.parquet")
```

## Using the Information Schema in checks

[Checks](./checks.md) are SQL queries that run against the dbt Information Schema to check your project quality.

Use the [`{{ info_schema() }}`](../../reference/dbt-jinja-functions/info-schema-macro.md) macro in your check to reference a view in the dbt Information Schema. Checks use a version of the Information Schema built during parsing, so you don't need to run `--generate-info-schema` before `dbt check`.

Set the `info_schema` version in `dbt_project.yml`. Currently, `1` is the only available version.

```yaml
info_schema:

  version: 1
```

You can find the schema version in the versioned subdirectory name (for example, `target/info_schema/v1/`).

## Related docs

* [Information Schema tables](../../reference/info-schema.md)
* [Commands for generating metadata](../../reference/commands/cmd-docs.md#commands-for-generating-metadata)
* [`dbt build`](../../reference/commands/build.md)
* [`dbt run`](../../reference/commands/run.md)
* [`dbt compile`](../../reference/commands/compile.md)
* [`dbt parse`](../../reference/commands/parse.md)
