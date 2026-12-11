# About behavior changes

A behavior change is a deliberate update to dbt where the same project code and commands produce a different result than before—for example, a new validation error, a changed macro signature, or a breaking change to artifacts or structured logs. It is not a bug fix, a new warning, or a non-breaking addition.

dbt gates these changes behind behavior change flags, so you control when to adopt the new behavior.

The following are examples of behavior changes:

* dbt begins raising a validation *error* that it didn't previously.
* dbt changes the signature of a built-in macro. Your project has a custom re-implementation of that macro. This could lead to errors, because your custom re-implementation will be passed arguments it cannot accept.
* A dbt adapter renames or removes a method that was previously available on the `{{ adapter }}` object in the dbt-Jinja context.

The following are *not* behavior changes:

* Fixing a bug where the previous behavior was defective, undesirable, or undocumented.
* dbt begins raising a *warning* that it didn't previously.
* dbt updates the language of human-friendly messages in log events.

## Behavior change flags

These flags *must* be set in the `flags` dictionary in `dbt_project.yml`. They configure behaviors closely tied to project code, which means they should be defined in version control and modified through pull or merge requests, with the same testing and peer review.

### Flag lifecycle

Behavior change flags go through three phases of development:

1. **Introduced (disabled by default):** dbt adds logic to support both 'old' and 'new' behaviors. The 'new' behavior is gated behind a flag, disabled by default, preserving the old behavior.
2. **Mature (enabled by default):** The default value of the flag is switched to the new behavior by default. You can still preserve the old behavior, but you may see deprecation warnings.
3. **Removed (generally enabled):** The old behavior is removed from the dbt codebase(s). Most flags are supported indefinitely, but there is no commitment to supporting them forever. If a flag is removed, there will be significant advance warning.

In dbt v2, flag lifecycle changes follow the [prerelease stages](../../docs/dbt-versions.md#prerelease-stages) of each minor version. New flags are introduced as opt-in by default. A flag's default can change to the new behavior only during an alpha prerelease, never during beta or release candidate. By the time a minor version reaches beta, its flag defaults are settled, so you have advance notice before general availability (GA).

### Introduced in dbt v1

This table outlines which month of the **v1 Latest** release track in dbt and which version of dbt v1 contains the behavior change's introduction (disabled by default) or maturity (enabled by default). Flags marked 2.0 in the **Removed** column are removed in dbt v2 and the new behavior is always enabled.

| Flag                                                                                                                                                                                                  | **v1 Latest**: Intro | **v1 Latest**: Maturity | dbt v1: Intro  | dbt v1: Maturity | Removed |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- | ----------------------- | -------------- | ---------------- | ------- |
| [require_explicit_package_overrides_for_builtin_materializations](./behavior-flags/require_explicit_package_overrides_for_builtin_materializations.md) | 2024.04              | 2024.06                 | 1.6.14, 1.7.14 | 1.8.0            | 2.0     |
| [require_resource_names_without_spaces](./behavior-flags/require_resource_names_without_spaces.md)                                                     | 2024.05              | 2025.05                 | 1.8.0          | 1.10.0           | 2.0     |
| [source_freshness_run_project_hooks](./behavior-flags/source_freshness_run_project_hooks.md)                                                           | 2024.03              | 2025.05                 | 1.8.0          | 1.10.0           | 2.0     |
| [skip_nodes_if_on_run_start_fails](./behavior-flags/skip_nodes_if_on_run_start_fails.md)                                                               | 2024.10              | 2026.09                 | 1.9.0          | 1.12.0           | 2.0     |
| [state_modified_compare_more_unrendered_values](./behavior-flags/state_modified_compare_more_unrendered_values.md)                                     | 2024.10              | 2026.09                 | 1.9.0          | 1.12.0           | 2.0     |
| [require_yaml_configuration_for_mf_time_spines](./behavior-flags/require_yaml_configuration_for_mf_time_spines.md)                                     | 2024.10              | 2026.09                 | 1.9.0          | 1.12.0           | 2.0     |
| [require_batched_execution_for_custom_microbatch_strategy](./behavior-flags/require_batched_execution_for_custom_microbatch_strategy.md)               | 2024.11              | 2026.09                 | 1.9.0          | 1.12.0           | 2.0     |
| [require_nested_cumulative_type_params](./behavior-flags/require_nested_cumulative_type_params.md)                                                     | 2024.11              | 2026.09                 | 1.9.0          | 1.12.0           | 2.0     |
| [enable_truthy_nulls_equals_macro](./behavior-flags/enable_truthy_nulls_equals_macro.md)                                                               | 2025.02              | -                       | 1.9.0          | -                | -       |
| [validate_macro_args](./behavior-flags/validate_macro_args.md)                                                                                         | 2025.03              | 2026.09                 | 1.10.0         | 1.12.0           | -       |
| [require_all_warnings_handled_by_warn_error](./behavior-flags/require_all_warnings_handled_by_warn_error.md)                                           | 2025.06              | 2026.09                 | 1.10.0         | 1.12.0           | -       |
| [require_generic_test_arguments_property](./behavior-flags/require_generic_test_arguments_property.md)                                                 | 2025.07              | 2025.08                 | 1.10.5         | 1.10.8           | -       |
| [require_unique_project_resource_names](./behavior-flags/require_unique_project_resource_names.md)                                                     | 2025.12              | -                       | 1.11.0         | -                | -       |
| [require_ref_searches_node_package_before_root](./behavior-flags/require_ref_searches_node_package_before_root.md)                                     | 2025.12              | -                       | 1.11.0         | -                | -       |
| [require_valid_schema_from_generate_schema_name](./behavior-flags/require_valid_schema_from_generate_schema_name.md)                                   | 2026.1               | -                       | 1.12.0a1       | -                | -       |
| [require_sql_header_in_test_configs](./behavior-flags/require_sql_header_in_test_configs.md)                                                           | 2026.3               | -                       | 1.12.0         | -                | -       |
| [require_corrected_analysis_fqns](./behavior-flags/require_corrected_analysis_fqns.md)                                                                 | 2026.3               | -                       | 1.12.0         | -                | -       |
| [require_source_and_semantic_model_names_without_spaces](./behavior-flags/require_source_and_semantic_model_names_without_spaces.md)                   | 2026.4               | -                       | 1.12.0         | -                | -       |
| [allow_jinja_file_extensions](./behavior-flags/allow_jinja_file_extensions.md)                                                                         | 2026.5               | -                       | 1.12.0         | -                | -       |
| [latest_version_pointer_enabled_by_default](./behavior-flags/latest_version_pointer_enabled_by_default.md)                                             | 2026.5               | -                       | 1.12.0         | -                | -       |

### Introduced in dbt v2

The following flags are specific to dbt v2 and have no equivalent in dbt v1. They are configured the same way — in the `flags:` block of `dbt_project.yml`.

| Flag                                                                                                                                                        | Adapter                                                         | Default | Introduced         | Becomes default |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------- | ------- | ------------------ | --------------- |
| [use_v2_empty_sql_rewrite](./behavior-flags/use_v2_empty_sql_rewrite.md)                                     | Snowflake, BigQuery, Databricks, Redshift, Apache Spark, DuckDB | `false` | 2.1.0b1            | Not yet set     |
| [require_resource_names_without_plus_prefix](./behavior-flags/require_resource_names_without_plus_prefix.md) | All                                                             | `false` | 2.0.0-preview\.208 | Not yet set     |
| [use_catalogs_v2](../../docs/build/iceberg/catalogs-yml.md?version=2#new-spec-recommended)                                                | All                                                             | `true`  | 2.0.0-preview\.174 | 2.0.0           |
| bigquery_noop_alter_relation_comment                                                                                                                        | BigQuery                                                        | `false` | 2.0.0-preview\.124 | Not yet set     |

### Adapter-specific behavior change flags

This table outlines which version of the dbt adapter contains the behavior change's introduction (disabled by default) or maturity (enabled by default). Flags marked 2.0 are in the **Removed** column are removed in dbt v2 and the new behavior is always enabled.

| Flag                                                                                                                                                                                   | dbt-ADAPTER: Intro | dbt-ADAPTER: Maturity | Removed |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------ | --------------------- | ------- |
| [use_info_schema_for_columns](./databricks-changes.md#use-information-schema-for-columns)                                               | Databricks 1.9.0   | -                     | 2.0     |
| [use_user_folder_for_python](./databricks-changes.md#use-users-folder-for-python-model-notebooks)                                       | Databricks 1.9.0   | -                     | 2.0     |
| [use_managed_iceberg](./databricks-changes.md#use-managed-iceberg)                                                                      | Databricks 1.11.0  | 1.12.0                | -       |
| [use_materialization_v2](./databricks-changes.md#use-restructured-materializations)                                                     | Databricks 1.10.0  | -                     | -       |
| [use_replace_on_for_insert_overwrite](./databricks-changes.md#use-replace-on-for-insert_overwrite-strategy)                             | Databricks 1.11.0  | 1.11.0                | -       |
| [use_describe_as_json_for_relation_metadata](./databricks-changes.md#use-describe-as-json-for-relation-metadata)                        | Databricks 1.12.0  | -                     | -       |
| [redshift_skip_autocommit_transaction_statements](./redshift-changes.md#redshift_skip_autocommit_transaction_statements-flag)           | Redshift 1.12.0    | -                     | -       |
| [bigquery_use_batch_source_freshness](./bigquery-changes.md#bigquery-use-batch-source-freshness)                                        | BigQuery 1.11.0rc2 | -                     | -       |
| [bigquery_reject_wildcard_metadata_source_freshness](./bigquery-changes.md#the-bigquery_reject_wildcard_metadata_source_freshness-flag) | BigQuery 1.12.0    | -                     | -       |
| [bigquery_use_standard_sql_for_partitions](./bigquery-changes.md#the-bigquery_use_standard_sql_for_partitions-flag)                     | BigQuery 1.12.0    | 1.12.0                | -       |
| [snowflake_default_transient_dynamic_tables](./snowflake-changes.md#the-snowflake_default_transient_dynamic_tables-flag)                | Snowflake 1.12.0   | -                     | -       |

## FAQs

 How do I implement behavior change flags in my project?

The following example displays the current flags and their current default values in the latest dbt and dbt v1 versions. To opt out of a specific behavior change, set the value of the flag to `false` in `dbt_project.yml`. You will continue to see warnings for legacy behaviors you've opted out of, until you either:

* Resolve the issue (by switching the flag to `true`)
* Silence the warnings using the `warn_error_options.silence` flag

dbt_project.yml

```yml
flags:

  require_explicit_package_overrides_for_builtin_materializations: true

  require_resource_names_without_spaces: true

  source_freshness_run_project_hooks: true

  skip_nodes_if_on_run_start_fails: true

  state_modified_compare_more_unrendered_values: true

  require_yaml_configuration_for_mf_time_spines: true

  require_batched_execution_for_custom_microbatch_strategy: true

  require_nested_cumulative_type_params: true

  validate_macro_args: true

  require_all_warnings_handled_by_warn_error: true

  require_generic_test_arguments_property: true

  require_unique_project_resource_names: false

  require_ref_searches_node_package_before_root: false

  require_valid_schema_from_generate_schema_name: false

  enable_truthy_nulls_equals_macro: false

  require_sql_header_in_test_configs: false

  require_corrected_analysis_fqns: false

  require_source_and_semantic_model_names_without_spaces: false

  allow_jinja_file_extensions: false

  latest_version_pointer_enabled_by_default: false
```

 What does it mean if there's no maturity date?

When a maturity date has not yet been set (shown as -), we have not yet determined the exact date when the flag's default value will change. Affected users will see deprecation warnings in the meantime, and they will receive emails providing advance warning ahead of the maturity date. In the meantime, if you are seeing a deprecation warning, you can either:

* Migrate your project to support the new behavior, and then set the flag to true to stop seeing the warnings.
* Explicitly set the flag to `false`. You will continue to see warnings, and you will retain the legacy behavior even after the maturity date (when the default value changes).

 How do behavior change flags related to other changes?

Since behavior change flags are different from other dbt changes, it's important to understand the difference:

* [Deprecation warnings](../deprecations.md) — Features in your project code that will stop working (behavior flags often control when these become errors)
* [Deprecated CLI flags](../../docs/dbt-versions/dbt-upgrade/upgrading-to-v2.md#deprecated-flags) — Command-line flags being removed in v2

See the [Changes overview](../changes-overview.md) for a quick comparison.

If you're upgrading to [v2](../../docs/dbt-versions/dbt-upgrade/upgrading-to-v2.md), a subset of behavior change flags are removed and their new behavior is always enabled.
