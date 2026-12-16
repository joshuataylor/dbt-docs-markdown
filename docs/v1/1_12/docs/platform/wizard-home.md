# dbt Wizard home tab [Beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles "Go to https://docs.getdbt.com/docs/dbt-versions/product-lifecycles")

dbt platform | Usage-based

The dbt Wizard home tab is an agent-native development experience in dbt platform.

Use the dbt Wizard home tab to investigate and generate changes with natural language prompts, review inline diffs and DAG previews, and validate changes without leaving the agent.

AI features are being enabled by default. They're already on for new accounts and are rolling out soon to existing accounts. If your organization opted out, they'll remain off. Admins can [turn AI off or back on and configure providers](./manage-dbt-ai.md) anytime.

The dbt Wizard home tab is complementary to the [dbt Wizard experience in Studio IDE](../dbt-ai/wizard-ide.md). Where the Studio IDE supports users working directly within a traditional IDE environment, the home tab is purpose-built for agent-native development and keeps you focused on supervising and validating agent-generated work.

![dbt Wizard home tab — empty state with quick-start prompts](/img/docs/dbt-platform/wizard-home-empty.png?v=2 "dbt Wizard home tab — empty state with quick-start prompts")dbt Wizard home tab — empty state with quick-start prompts

![dbt Wizard agent refactoring a docs github model for tech writers :) ](/img/docs/dbt-platform/wizard-home-agent.png?v=2 "dbt Wizard agent refactoring a docs github model for tech writers :) ")dbt Wizard agent refactoring a docs github model for tech writers :)

## Prerequisites

* A [dbt account](https://www.getdbt.com/signup) and [Developer or Read-only seat license](./manage-access/seats-and-users.md).
  * [Legacy Team plans](./billing/plans-and-billing.md#legacy-plans) don't have access to dbt Wizard. Move to a [Starter, Enterprise, or Enterprise+ plan](https://www.getdbt.com/pricing) to use it.
* A [development environment](./studio-ide/develop-in-studio.md#get-started-with-the-studio-ide) and credentials set up in the Studio IDE.
* Use a supported AI provider. Refer to [Supported AI providers](./wizard-platform.md#supported-ai-providers), or the [Model Provider Rate Table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model) for the full model list and rates.
* If you're using dbt Wizard in the home tab, you need to [enable experimental features](../dbt-versions/experimental-features.md) for your account.

If dbt Wizard stops responding, your account may have used up its usage credits. Refer to [Trial and billing](../dbt-ai/pricing-billing/trial-and-billing.md).

## What you can do

Use dbt Wizard in the home tab to:

* **Answer project-aware questions**: Ask about lineage, dependencies, model logic, and project context.
* **Debug failed jobs**: Investigate run and job failures using dbt Agent Skills with full project context. Click **Debug with Wizard** on a failed [run](../deploy/run-visibility.md#debug-job-failures), or ask in chat. Refer to [Debug job failures](#debug-job-failures).
* **Create and manage branches**: Initiate and switch branches directly from the agent workflow.
* **Make model and project changes**: Refactor SQL, update YAML, and modify project configuration through natural language.
* **Generate and refine transformation logic**: Build or rewrite models, tests, documentation, and semantic definitions from plain-language prompts.
* **Run validation workflows**: Execute compile and build checks to validate proposed changes before they're persisted.
* **Ask questions of production data**: Use [Explore mode](#agent-modes) to query governed metrics and models in plain language, and see the SQL or metric definition behind every answer. This is the main surface for [read-only users](./wizard-read-only-users.md).
* **Choose your model**: Select the dbt managed model you'd like to work with from the [model picker](../dbt-ai/pricing-billing/overview.md#choose-a-model).

Best practices for using dbt Wizard

Refer to [How to use dbt Wizard in your dbt project](../../best-practices/how-to-use-wizard/wizard-1-intro.md) for recommended workflows — including [debugging a failed job](../../best-practices/how-to-use-wizard/wizard-5-debug-failed-job.md), which applies directly to the home tab.

## Agent modes

The dbt Wizard operates in four modes:

| Mode                           | Behavior                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Explore only**               | The agent explores project metadata and queries your warehouse, but can't edit files or run builds. It asks before using MCP tools it doesn't recognize as read-only. Best when you want to analyze data or validate a model's output without the agent proposing changes. Every answer comes with the SQL or metric definition behind it. Available for read-only users in the home tab. |
| **Ask for approval** (default) | The agent drafts edits to files, and you approve each file change before it's saved. It also asks before dbt, Git, or MCP actions it doesn't recognize as read-only. Best when you want tight control over what gets saved to your branch.                                                                                                                                                |
| **Edit automatically**         | The agent saves file edits without asking. It still asks before dbt, Git, or MCP actions it doesn't recognize as read-only. Best for faster iteration when you're confident in the prompt.                                                                                                                                                                                                |
| **Bypass approvals**           | The agent edits files, runs dbt and Git commands, and uses MCP tools automatically. Best for tasks you trust the agent to finish on its own, like a well-scoped change on a dev branch. We highly recommend reviewing the results before you merge.                                                                                                                                       |

Switch between modes anytime with the **Agent mode** button (bottom-left). The authoring modes keep the analytical tools available, so switching out of **Explore only** doesn't cost you anything.

## Ask questions in Explore mode

Explore mode in the dbt Wizard home tab lets you ask questions of your production data in plain language. dbt Wizard in Explore mode answers and explains but never changes your project. This option is great for exploratory data analysis and getting a quick understanding of your data.

Explore mode queries with your personal warehouse credentials. If you don't have any, it falls back to the project's [analytics credential](./wizard-read-only-users.md#set-up-analytics-credentials), a shared credential an admin sets up on Snowflake, BigQuery, Redshift, or Databricks connections. This is how [read-only users](./wizard-read-only-users.md) query without their own credentials. If neither exists, dbt Wizard asks you to set up credentials or contact an admin.

Explore mode answers are grounded in what your project defines, so it needs metadata or Semantic Layer definitions to answer against. For what makes answers better, refer to [Set your team up for good answers](./wizard-read-only-users.md#set-your-team-up-for-good-answers).

1. Open dbt Wizard and set the mode picker (bottom-left) to **Explore only** if needed.

2. Type your question and press **Enter**. Make sure you're specific and include the time period, grouping, and filter you care about:

   * `what was total revenue in Q2 2026, by month?`
   * `how many new customers signed up in July?`
   * `which regions grew fastest this year?`

3. dbt Wizard gives a plain-language summary of what it did, then the result. Switch between **Chart**, **Table**, and **SQL** to see the data your way.

4. Validate the data by using the **SQL** view to review the query or governed metric behind the answer. Note that you can't edit the SQL query but you can copy it.

5. Keep going by asking a follow-up in the same conversation. For example, `now break that out by region` works after your first question.

Explore mode uses dbt-managed inference, so questions draw from your account's dbt Wizard [consumption pool](../dbt-ai/wizard-billing-faqs.md) like any other dbt Wizard usage.

In the home tab, click **Open** on a result to view the visualization in the right-hand context sidebar, and download the data from there.

![Explore mode in the dbt Wizard home tab, with a plain-language summary, a chart, and Chart/Table/SQL toggles.](/img/docs/dbt-platform/wizard-home-explore-viz.png?v=2 "Explore mode in the dbt Wizard home tab, with a plain-language summary, a chart, and Chart/Table/SQL toggles.")Explore mode in the dbt Wizard home tab, with a plain-language summary, a chart, and Chart/Table/SQL toggles.

## Inline preview mode

A core part of the home tab experience is **inline preview mode**, which gives you multiple ways to review and validate agent-generated changes directly in the workflow without switching to a separate tool.

The preview experience includes:

* **Enhanced SQL diffs**: Review proposed code changes side by side before accepting them.
* **Structural DAG visualizations**: Inspect transformations as operator-level DAG views that break logic into familiar patterns — joins, filters, aggregations, and projections — making it easier to understand how a model changed beyond the raw SQL.
* **Execution-aware validation feedback**: See results from compile and build checks inline, so you can assess both the proposed implementation and how the transformation behaves in practice.
* **Jump to related surfaces**: From the preview, open a model directly in Catalog to explore metadata and lineage, or open the file in Studio IDE to iterate manually when needed.

## When to use the home tab or Studio IDE

The home tab and Studio IDE support different parts of the development workflow:

|                      | Home tab                                                         | Studio IDE                                                       |
| -------------------- | ---------------------------------------------------------------- | ---------------------------------------------------------------- |
| **Primary workflow** | Supervise and validate agent-generated work                      | Write and edit code directly in the editor                       |
| **Interface**        | Streamlined agent-native chat                                    | Full IDE with file explorer, editor, console                     |
| **Best for**         | Natural language iteration, reviewing diffs, running validations | Manual file edits, direct SQL authoring, complex multi-file work |
| **Inline preview**   | ✅ SQL diffs, DAG visualizations, build feedback                 | File diffs shown before changes are persisted                    |

For most development workflows, you can move between the two surfaces freely. Use the home tab to investigate and generate, and drop into Studio IDE when you need direct control.

## Debug job failures

You can debug a failed [job](../deploy/jobs.md) run with dbt Wizard in a couple of ways: start from the failed run, or ask in a chat. Both use the `troubleshooting-dbt-job-errors` [dbt Agent Skill](https://github.com/dbt-labs/dbt-agent-skills), which comes pre-configured and doesn't require setup.

### From a failed run

Every failed run has a **Debug with Wizard** option to help troubleshoot why the job failed and how to resolve. The debug option is available to all users who have access to Wizard. Debugging with dbt Wizard is available in the following **Orchestration** pages:

* [**Run history**](../deploy/run-visibility.md#run-history): Displays a **Debug with Wizard** badge on the failed run. Opens dbt Wizard home tab and starts a new chat about that run
* [**Run details**](../deploy/run-visibility.md#job-run-details): Click **Debug with Wizard** to open the home tab. Select the caret on the button to open the menu options **Debug with Wizard** or **Debug with Wizard in Studio**.
  * Selecting **Debug with Wizard in Studio** opens the Studio IDE with the dbt Wizard panel.

The chat opens pre-filled with a prompt that includes the run ID and job ID, so you can send it as is.

### From a chat

If you're working in the Studio IDE or home tab, you can open dbt Wizard directly and ask it to debug a dbt failure (like a job run or command run). For example:

* "What jobs have failed recently?"
* "What is the root cause of the job failure?"
* "How can I fix the recent job failure?"
* "Fix the job failure."

dbt Wizard will explain the likely root cause, suggested next steps to try, and more. The agent notes when your local project state may differ from the job — for example, if you're on a different branch or have uncommitted changes — so you have full context before acting on any suggested fixes.

## Background chats

dbt Wizard chats keep running in the background. If you start a chat, then switch tabs, open another page, or close your laptop, dbt Wizard keeps working, and your results are ready when you're back.

* Pick up where you left off: Open any chat from your chat history to see its full conversation and current state. If it's still running, you see it live.
* Check status at a glance: Each active chat displays a color badge telling you if a chat is running, unread, idle, done, waiting for input, or failed.
* Run multiple chats at once: Start more than one chat across tabs and windows. Chats using any mode keep running in the background while you work in another.

## Choose a model

With dbt managed inference, you can switch between the supported managed models at any time using the model picker dropdown next to the **Agent mode** control (where you choose a mode like **Ask for approval** or **Edit automatically**).

* In [Studio IDE](../dbt-ai/wizard-ide.md) and the [dbt Wizard home tab](./wizard-home.md), open the model picker dropdown next to the **Agent mode** control in the dbt Wizard panel, then select a model.
* The picker lists the managed models available to you. Refer to the [Model Provider Rate table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model) for the available models and their token rates.
* In dbt platform, you only see models from the model families your admin turned on. If a model you used before disappears from the picker, your admin might have turned off its model family. Refer to [Manage AI providers and access](./manage-dbt-ai.md#configure-ai-provider).
* If you [bring your own key (BYOK)](../dbt-ai/wizard-byok.md), dbt Wizard uses the provider and model you configured with your key rather than the managed model picker.

![The model picker dropdown next to the Agent mode control in the Wizard panel.](/img/docs/dbt-platform/wizard-model-picker.png?v=2 "The model picker dropdown next to the Agent mode control in the Wizard panel.")The model picker dropdown next to the Agent mode control in the Wizard panel.

## Related docs

* [dbt Wizard in Studio IDE](../dbt-ai/wizard-ide.md)
* [Invite read-only users to dbt Wizard](./wizard-read-only-users.md)
* [About dbt Wizard in dbt platform](./wizard-platform.md)
* [How dbt Wizard works](../dbt-ai/wizard-how-it-works.md)
* [Prompt cookbook](../../guides/prompt-cookbook.md)
* [dbt AI FAQs](../dbt-ai/dbt-ai-faqs.md)
