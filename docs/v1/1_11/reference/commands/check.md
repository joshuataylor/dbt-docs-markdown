# About dbt check command

Available in v2

`dbt check` parses your project, runs [checks](../../docs/build/checks.md), and reports results.

## Usage

```shell
dbt check [<check-name> …] [flags]
```

Run all enabled checks:

```shell
dbt check
```

Run one or more checks:

```shell
dbt check all_models_have_descriptions

dbt check all_models_have_descriptions public_models_have_owners
```

Passing an unknown check name fails the command. Passing a disabled check name is accepted and the check is skipped.

## Flags

### `--limit` [Beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles "Go to https://docs.getdbt.com/docs/dbt-versions/product-lifecycles")

By default, `dbt check` shows up to 10 violation rows per check. On large projects, a check may find more violations than this. Use the [`--limit` flag](./check.md#--limit-) to control how many violation rows are shown per check. If a check finds more violations than the limit, dbt shows the total count and suggests rerunning with `--limit -1` to see all violations at once. If you run multiple checks, the limit applies to each check.

```shell
dbt check --limit 50     # show up to 50 violations per check

dbt check --limit -1     # show all violations
```

## Related docs

* [Checks](../../docs/build/checks.md)
* [`dbt build`](./build.md)
* [check-paths project config](../project-configs/check-paths.md)
