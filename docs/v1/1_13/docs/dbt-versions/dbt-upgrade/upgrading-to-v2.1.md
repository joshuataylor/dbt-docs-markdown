# Upgrading to v2.1 [Beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles "Go to https://docs.getdbt.com/docs/dbt-versions/product-lifecycles")

Available in v2

important

dbt v2 is available for installation in:

* [Local command line interface (CLI) tools](../../local/install-dbt.md?version=2)
* [VS Code and Cursor with the dbt extension](../../install-dbt-extension.md)
* [dbt platform environments](../upgrade-dbt-platform-version.md#dbt-v2)

Join the conversation in our dbt Community Slack channel [`#dbt-v2`](https://getdbt.slack.com/archives/C088YCAB6GH).

## Resources

* dbt v2.1 changelog (coming soon)
* [Install dbt](../../local/install-dbt.md)
* [dbt platform upgrade guide](../upgrade-dbt-platform-version.md)

## What to know before upgrading

dbt is committed to providing backward compatibility for all versions 2.x. Any behavior changes will be accompanied by a [behavior change flag](../../../reference/global-configs/behavior-changes.md#behavior-change-flags) to provide a migration window for existing projects. If you encounter an error upon upgrading, please let us know by [opening an issue](https://github.com/dbt-labs/dbt/issues/new).

dbt provides the functionality from new versions of dbt v2 via [release tracks](../dbt-release-tracks.md) with automatic upgrades. If you have selected the **v2 Preview** release track in dbt, you already have access to all the features, fixes, and other functionality included in the latest dbt v2 version! If you have selected the **v2 Extended** release track, you will have access to the next monthly **v2 Extended** release after the dbt v2.1 final release.

## New and changed features and functionality

### `--limit` flag for `dbt check` [Beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles "Go to https://docs.getdbt.com/docs/dbt-versions/product-lifecycles")

You can use the `--limit` flag with [`dbt check`](../../../reference/commands/check.md#--limit) to control how many violation rows are shown per check. By default, `dbt check` shows up to 10 rows. Use `--limit -1` to show all violations.

### `dbt build` and `dbt run` generate the Information Schema [Beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles "Go to https://docs.getdbt.com/docs/dbt-versions/product-lifecycles")

`dbt build` and `dbt run` now write the [dbt Information Schema](../../build/dbt-information-schema.md) by default. You no longer need to pass the `--generate-info-schema` flag for these commands.

### dbt Information Schema fixes [Beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles "Go to https://docs.getdbt.com/docs/dbt-versions/product-lifecycles")

* Resolved gaps in the [columns available for checks](../../../reference/info-schema.md#columns-available-for-checks):

  * The `exposures` view now includes `meta` and `config` columns. Previously these were always `NULL`, preventing checks from reading exposure `meta` or config values.
  * The `unit_tests`, `saved_queries`, `semantic_models`, `semantic_entities`, `semantic_measures`, and `semantic_dimensions` views now include `config`. The `node_columns` view now includes `meta`.

* `models.config` in the [dbt Information Schema](../../../reference/info-schema.md) is now correctly encoded, so `json_extract` and `json_extract_string` return the correct values in [checks](../../build/checks.md). Previously, `models.config` was double-encoded, causing these functions to return `NULL` silently and preventing checks from reading config values such as `config.enabled` or `config.meta`.
