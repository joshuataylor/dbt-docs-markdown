# dbt v2 features

Learn about the features supported by dbt v2 and how they compare with dbt v1.

Get started with many dbt features right away when you install dbt v2 and the dbt VS Code extension. When you install dbt, you get v2 by default.

## What you get with v2

For the best dbt experience, use dbt v2 with the dbt VS Code extension to access the following features:

* **dbt v1 workflows** (except dbt docs v1)
* [**Syntax error detection**](../dbt-extension-features.md?version=2#live-error-detection) (Jinja, YAML, SQL)
* [**dbt lint**](../../reference/commands/lint.md?version=2)
* [**dbt docs v2**](../../reference/commands/cmd-docs.md?version=2#dbt-docs-v2) (lite or full): Full includes column-level lineage.
* [**LSP**](../about-dbt-lsp.md?version=2): Go-to ref, source, and macro, CTE preview, hover to see schema, and more
* [**SQL comprehension, type checking, and impact analysis**](https://docs.getdbt.com/blog/the-levels-of-sql-comprehension)
* [**Precise column-level lineage**](../explore/column-level-lineage.md?version=2)

Sign in to a dbt platform account for dbt platform-based capabilities like the **Catalog** tab.

To learn more about VS Code-specific capabilities, refer to [dbt VS Code extension features](../dbt-extension-features.md).

## Parity with dbt v1

dbt v2 supports nearly all of v1.x's capabilities today. v2 has also removed some deprecated features and introduced more rigorous validation of erroneous project code compared to v1.x. Refer to the [dbt v2 upgrade guide](../dbt-versions/dbt-upgrade/upgrading-to-v2.md) for details.

## More information about dbt v2

* [dbt v2 changelog](https://github.com/dbt-labs/dbt/blob/main/CHANGELOG-dbt.md)
* [About the dbt extension](../about-dbt-extension.md)
* [Install dbt v2](../local/install-dbt.md)
* [dbt v2 quickstart guide](../../guides/dbt.md?step=1)
* [Upgrade guide](../dbt-versions/dbt-upgrade/upgrading-to-v2.md)
* [dbt v2 license agreement](https://www.getdbt.com/dbt-fusion-engine-license-agreement)
