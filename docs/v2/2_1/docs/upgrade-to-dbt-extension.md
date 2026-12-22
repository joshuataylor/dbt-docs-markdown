# Upgrade to dbt v2

Local development

After [installing the dbt VS Code extension](./install-dbt-extension.md), use the **Get started** panel to upgrade your project to dbt v2 if you haven't already done so.

note

If you are already running dbt v2, you must be on version `2.0.0-beta.66` or higher to use the upgrade tool.

The dbt extension provides two ways to upgrade your project to dbt v2 from the **Get started** panel:

* [**Agentic migration**:](#agentic-migration) Runs the dbt v1-to-dbt v2 migration with AI agents. Select this option in the **Check dbt v2 compatibility** step. Requires AI agents.
* [**Manual CLI onboarding**:](#manual-cli-onboarding) Walks you through the upgrade in your terminal. Use this if you prefer the CLI or don't use AI agents.

## Agentic migration

1. Select **Start with an agent** from the **Check dbt v2 compatibility** step.
2. The extension installs the **Migrate dbt v1 to dbt v2** agent skill to your editor's skill folder, then opens your AI chat with a migration prompt.
3. Click **Install & open chat** to continue. The chat opens with the migration prompt already loaded, so you can run it directly from the editor. No CLI commands are required.

## Manual CLI onboarding

The **Get started** panel has an upgrade assistant that guides you through the upgrade process in your terminal.

![The dbt extension Get started panel and upgrade assistant.](/img/docs/extension/vsce-manual-upgrade.png?v=2 "The dbt extension Get started panel and upgrade assistant.")The dbt extension Get started panel and upgrade assistant.

`dbt` or `dbtf`?

Use the `dbt` command. If you have another dbt command-line tool installed, for example while you're moving from dbt v1 to dbt v2, `dbt` runs whichever one comes first in your `PATH`. The `dbtf` alias, which the [installation script](./local/install-dbt.md) adds to your shell profile, always runs dbt v2.

You can start manual onboarding in either of the following ways:

### From the Get started panel

* From the **Get started** panel, select **Start manually in CLI** in the **Check dbt v2 compatibility** step.
* Follow the prompts in the upgrade assistant to complete the upgrade.
* Run `dbt compile` to verify your project is ready for dbt v2.

![The message received when you have completed upgrading your project to v2.](/img/docs/extension/v2-onboarding-complete.png?v=2 "The message received when you have completed upgrading your project to v2.")The message received when you have completed upgrading your project to v2.

Once the upgrade is completed, you're ready to dive into all the features that dbt v2 has to offer!

Next, [sign in](./sign-in-dbt-extension.md) to a dbt platform account if you want to use the extension's dbt platform capabilities.

### From your terminal

* From your terminal, run:

  ```shell
  dbt init --v2-upgrade
  ```

The upgrade tool guides you through a series of prompts:

 Do you have an existing dbt platform account?

If you answer `Y`, the tool provides instructions for downloading your dbt platform profile or authenticating. If you answer `N`, the flow continues to local project setup.

 Ready to run dbt init?

If no `profiles.yml` file is present, the tool guides you through creating one and connecting to your data warehouse.

 Ready to run dbt debug?

If a `profiles.yml` file exists, the tool validates that your project is configured correctly and can connect to your data warehouse.

 Ready to run dbt parse?

The tool parses your dbt project to check compatibility with dbt v2.

* If parsing fails, the tool can run [dbt-autofix](https://github.com/dbt-labs/dbt-autofix?tab=readme-ov-file#installation) to help resolve errors.
* If you skip dbt-autofix, you can run it later or manually fix errors. The upgrade tool can't continue until parsing errors are resolved.

 Ready to run dbt compile with static analysis off?

After parsing succeeds, the tool compiles your project without static analysis. This mimics dbt v1 behavior by rendering Jinja into SQL while temporarily disabling dbt v2's advanced SQL comprehension.

AI Agents

There are cases where dbt-autofix may not resolve all errors and requires manual intervention. For those cases, the dbt-autofix tool provides an [AI Agents.md](https://github.com/dbt-labs/dbt-autofix/blob/main/AGENTS.md) file to help AI agents continue the migration work after dbt-autofix has completed its part.

 Ready to run dbt compile?

The tool compiles your project with full dbt v2 static analysis. This checks that your SQL code is valid in the context of your warehouse's tables and columns.

![The message received when you have completed upgrading your project to v2.](/img/docs/extension/v2-onboarding-complete.png?v=2 "The message received when you have completed upgrading your project to v2.")The message received when you have completed upgrading your project to v2.

Once the upgrade is completed, you're ready to dive into all the features that dbt v2 has to offer!

Next, [sign in](./sign-in-dbt-extension.md) to a dbt platform account if you want to use the extension's dbt platform capabilities.

## Next steps

Once you've upgraded your project to dbt v2, you can:

* [Sign in](./sign-in-dbt-extension.md) to a dbt platform account if you want to use the extension's dbt platform capabilities, such as the **Catalog** tab.
* [Configure your local environment](./configure-dbt-extension.md) to mirror your dbt platform environment and [set environment variables](./configure-dbt-extension.md#configure-environment-variables) required by your project.
* [Compare changes locally](./dbt/vs-compare-changes.md) to preview data changes caused by your local edits.
* [Optimize static analysis for development and deployment](../best-practices/optimize-static-analysis-for-development-and-deployment.md) for stronger local validation without slowing deployment jobs.
* Review the [limitations and unsupported features](./dbt-versions/dbt-upgrade/upgrading-to-v2.md#limitations).
