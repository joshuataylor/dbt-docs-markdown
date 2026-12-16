# dbt Wizard in Studio IDE [Beta](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles "Go to https://docs.getdbt.com/docs/dbt-versions/product-lifecycles")

dbt platform | Usage-based

Use dbt Wizard in the Studio IDE to ship trusted dbt changes faster. It understands your project, answers context-grounded questions, generates models, tests, docs, and Semantic Layer definitions, and shows file diffs before changes are persisted.

dbt Wizard supports the dbt development lifecycle from investigation to review. Use it to:

* Ask project-aware questions using lineage, metadata, and catalog context.
* Build or refactor models from natural-language prompts.
* Generate and validate YAML for tests, documentation, semantic models, and metrics.
* Make scoped edits to logic, names, materializations, tests, and related YAML.
* Investigate job and run failures with dbt Agent Skills.

The agent comes with the following out of the box, meaning no configuration needed:

* [dbt Agent Skills](https://github.com/dbt-labs/dbt-agent-skills): dbt-recommended guidance and instructions, managed by dbt.
* [dbt MCP server Product docs toolset](./mcp-available-tools.md#product-docs): Tools for searching and fetching content from dbt's official documentation.

AI features are being enabled by default. They're already on for new accounts and are rolling out soon to existing accounts. If your organization opted out, they'll remain off. Admins can [turn AI off or back on and configure providers](../platform/manage-dbt-ai.md) anytime.

Prefer to learn by video?

Check out the free [dbt Wizard video course](https://learn.getdbt.com/courses/dbt-wizard) on dbt Learn!

### Prerequisites

* A [dbt platform account](https://www.getdbt.com/signup) and [Developer seat license](../platform/manage-access/seats-and-users.md).
  * [Legacy Team plans](../platform/billing/plans-and-billing.md#legacy-plans) don't have access to dbt Wizard. Move to a [Starter, Enterprise, or Enterprise+ plan](https://www.getdbt.com/pricing) to use it.
* A [development environment](../platform/studio-ide/develop-in-studio.md#get-started-with-the-studio-ide) and credentials set up in the Studio IDE.
* Use a supported AI provider. Refer to [Supported AI providers](../platform/wizard-platform.md#supported-ai-providers), or the [Model Provider Rate Table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model) for the full model list and rates.

If dbt Wizard stops responding, your account may have used up its usage credits. Refer to [Trial and billing](./pricing-billing/trial-and-billing.md).

 Availability and considerations

* **Where it runs:** Supported in the [Studio IDE](../platform/studio-ide/develop-in-studio.md) only, all [deployment types](../platform/about-platform/tenancy.md?version=2.0). Not supported in VS Code or the dbt platform CLI.
* **Engines:** Works with dbt v2 and dbt v1.
* **Conversations:** In the conversation list, open **More actions** menu (three dots) of the conversation you want to delete, then click **Delete** to remove one thread. Deleting the open thread clears the panel.
* **Sessions:** Chats keep running in the background. You can refresh, switch tabs, or close the tab, then reopen the chat from your conversation list. Refer to [Background chats](./wizard-ide.md#background-chats).
* **Chat history:** Retained for 90 days only. Chat history isn't supported yet on single-tenant deployments, so save anything important before closing.
* **Plan mode:** Not supported yet. The agent doesn't show a separate plan before applying changes, however you can use the **Ask for approval** mode to approve each file.
* **New chat:** Click **Start new dbt Wizard chat** (top right of the dbt Wizard panel) to begin a new session.

### Using dbt Wizard

Use the dbt Wizard panel to generate resources with quick actions, or use the agent to build and refactor models end-to-end with natural language prompts.

To use the dbt Wizard, follow these steps:

1. Open your dbt project in the [Studio IDE](../platform/studio-ide/develop-in-studio.md), then click **dbt Wizard** in the command palette.

2. Start a prompt in several ways in the [dbt Wizard panel](./wizard-ide.md?version=2#panel-controls):

   * **Quick actions**: Use [quick-action resource generation](./wizard-ide.md#quick-action-resource-generation) at the top of the panel for quick action prompts.
   * **Plain text**: Type directly into the text field to describe what you want to build or change.
   * **File context**: Type `@` to select a file, such as a model, as context. It displays a chip with a file icon. Press `Tab` or `Enter` to pick a suggestion, and backspace into a chip to edit it as text. This scopes the agent's changes to that resource.

3. Select the [**Agent mode** button](./wizard-ide.md#agent-modes) to specify the mode for the dbt Wizard. Available modes are **Explore only**, **Ask for approval** (default), **Edit automatically**, and **Bypass approvals**.

4. Select the dbt managed model you'd like to work with from the [model picker](./pricing-billing/overview.md#choose-a-model) next to the **Agent mode** button.

5. [Review the agent's suggestions](./wizard-ide.md#reviewing-agent-suggestions) and approve or reject the changes. You can also use the **Start new dbt Wizard chat** button to start a new chat session.

6. [Approve dbt commands](./wizard-ide.md#granting-command-permissions) when the dbt Wizard requests to run commands like `dbt compile` or `dbt build`.

7. Repeat the process to build or change more models.

8. Commit the changes to your dbt project and open a pull request. Be warned, the wizard has been known to cast spells.

The following images show how dbt Wizard displays its work and outcome:

![dbt Wizard refactoring a model and displaying the lineage inside the chat interface.](/img/docs/dbt-platform/wizard-ide-refactor-lineage.png?v=2 "dbt Wizard refactoring a model and displaying the lineage inside the chat interface.")dbt Wizard refactoring a model and displaying the lineage inside the chat interface.

![Wizard final refactor result displayed as a diff](/img/docs/dbt-platform/wizard-ide-refactor-diff.png?v=2 "Wizard final refactor result displayed as a diff")Wizard final refactor result displayed as a diff

For more details on the dbt Wizard and how it works, expand the following sections to open additional information.

 Panel controls

The dbt Wizard panel contains:

1. **Quick actions** (center): Buttons at the top of the panel for common tasks like generating documentation, tests, semantic models, and metrics. When selected, the text field is pre-filled with a prompt.
2. **Agent mode button** (bottom left): Switch between **Explore only**, **Ask for approval**, **Edit automatically**, and **Bypass approvals** mode. Click the button to change modes.
3. **Model picker** (bottom left): Select the dbt managed model to use for the session. Refer to [Choose a model](#choose-a-model) for the available models.
4. **dbt model context** (bottom left): Shows the currently open file. Use `@` in the text field to reference a different dbt model. Click **x** to remove the dbt model context.
5. **Text input field** (bottom left): Type your prompt in the text field to describe what you want to build or change. Type `@` to select a file, such as a dbt model, as context. It displays as a chip with a file icon. Click a mention in a sent message to open the file in a new editor tab. This scopes the agent's changes to that resource.
6. **Start new dbt Wizard chat** (top right): Starts a new chat session.
7. **Stop** or **Enter** (bottom right): Press **Enter** to submit your prompt. Press **Stop** to stop the current session and agent processing. You cannot undo this action.

![The Wizard panel in the Studio IDE showing quick-action buttons, the agent mode button, the model picker, and the text input field.](/img/docs/dbt-platform/wizard-panel.png?v=2 "The Wizard panel in the Studio IDE showing quick-action buttons, the agent mode button, the model picker, and the text input field.")The Wizard panel in the Studio IDE showing quick-action buttons, the agent mode button, the model picker, and the text input field.

dbt Wizard also has a simplified wayfinder bar above the text input field. The wayfinder bar shows your current project and branch and guides you through Git tasks, such as committing files or creating a branch.

 Agent modes

The dbt Wizard operates in four modes:

| Mode                           | Behavior                                                                                                                                                                                                                                                                                                                                                                                  |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Explore only**               | The agent explores project metadata and queries your warehouse, but can't edit files or run builds. It asks before using MCP tools it doesn't recognize as read-only. Best when you want to analyze data or validate a model's output without the agent proposing changes. Every answer comes with the SQL or metric definition behind it. Available for read-only users in the home tab. |
| **Ask for approval** (default) | The agent drafts edits to files, and you approve each file change before it's saved. It also asks before dbt, Git, or MCP actions it doesn't recognize as read-only. Best when you want tight control over what gets saved to your branch.                                                                                                                                                |
| **Edit automatically**         | The agent saves file edits without asking. It still asks before dbt, Git, or MCP actions it doesn't recognize as read-only. Best for faster iteration when you're confident in the prompt.                                                                                                                                                                                                |
| **Bypass approvals**           | The agent edits files, runs dbt and Git commands, and uses MCP tools automatically. Best for tasks you trust the agent to finish on its own, like a well-scoped change on a dev branch. We highly recommend reviewing the results before you merge.                                                                                                                                       |

Switch between modes anytime with the **Agent mode** button (bottom-left). The authoring modes keep the analytical tools available, so switching out of **Explore only** doesn't cost you anything.

![The Agent mode menu in dbt Wizard showing Explore only, Ask for approval, Edit automatically, and Bypass approvals.](/img/docs/dbt-platform/wizard-agent-modes.png?v=2 "The Agent mode menu in dbt Wizard showing Explore only, Ask for approval, Edit automatically, and Bypass approvals.")The Agent mode menu in dbt Wizard showing Explore only, Ask for approval, Edit automatically, and Bypass approvals.

 Reviewing agent suggestions

When the dbt Wizard proposes code changes, you can review them before they are saved to your project:

* **View the diff**: The agent displays a diff of the proposed changes. Click **Show all X lines** to expand and view the full suggestion.
* **Line indicators**: Added and removed lines are highlighted with line number indicators so you can see exactly what changed.
* **Copy or open in editor**: Use the options in the top-right corner of the diff view to copy the suggestion or open it directly in the editor.

 Granting command permissions

To validate or run models during a session, the agent may request to run dbt commands such as `dbt compile` or `dbt build`. You'll be prompted to approve each request before it executes, unless you're in [**Bypass approvals** mode](./wizard-ide.md#agent-modes), which runs commands automatically. For example, the agent might request to run:

```bash
dbt compile --select model_name
```

You can select one of the following options:

| Option                                                | Behavior                                                                                         |
| ----------------------------------------------------- | ------------------------------------------------------------------------------------------------ |
| **Yes, run once**                                     | Grants permission to run this specific command one time.                                         |
| **Yes, and allow `dbt_command_name` for the session** | Grants permission to run dbt commands for the remainder of your session without prompting again. |
| **No**                                                | Denies the request. The agent will not run the command.                                          |

After you run a command, dbt Wizard adds an icon and a tooltip to the Studio IDE [**Commands** tab](../platform/studio-ide/ide-user-interface.md#console-section) results. This helps you distinguish agent-run commands from manually run commands in the run results and logs.

### Lineage in chat

When dbt Wizard looks up lineage, for example when you ask about model dependencies, it shows the result as a lineage graph in the chat.

In the Studio IDE, dbt Wizard reads lineage from your development session. The graph includes models you just created or changed, even before you commit them.

### Bringing your own skills

You can extend dbt Wizard with custom skills to encode your team's SQL conventions, naming rules, and modeling workflows — so you don't repeat them in every prompt. See [Skills](./wizard-platform-skills.md) for the full reference, including how to create, structure, and invoke skills.

### Debug job failures

You can debug a failed [job](../deploy/jobs.md) run with dbt Wizard in a couple of ways: start from the failed run, or ask in a chat. Both use the `troubleshooting-dbt-job-errors` [dbt Agent Skill](https://github.com/dbt-labs/dbt-agent-skills), which comes pre-configured and doesn't require setup.

#### From a failed run

Every failed run has a **Debug with Wizard** option to help troubleshoot why the job failed and how to resolve. The debug option is available to all users who have access to Wizard. Debugging with dbt Wizard is available in the following **Orchestration** pages:

* [**Run history**](../deploy/run-visibility.md#run-history): Displays a **Debug with Wizard** badge on the failed run. Opens dbt Wizard home tab and starts a new chat about that run
* [**Run details**](../deploy/run-visibility.md#job-run-details): Click **Debug with Wizard** to open the home tab. Select the caret on the button to open the menu options **Debug with Wizard** or **Debug with Wizard in Studio**.
  * Selecting **Debug with Wizard in Studio** opens the Studio IDE with the dbt Wizard panel.

The chat opens pre-filled with a prompt that includes the run ID and job ID, so you can send it as is.

#### From a chat

If you're working in the Studio IDE or home tab, you can open dbt Wizard directly and ask it to debug a dbt failure (like a job run or command run). For example:

* "What jobs have failed recently?"
* "What is the root cause of the job failure?"
* "How can I fix the recent job failure?"
* "Fix the job failure."

dbt Wizard will explain the likely root cause, suggested next steps to try, and more. The agent notes when your local project state may differ from the job — for example, if you're on a different branch or have uncommitted changes — so you have full context before acting on any suggested fixes.

### Timeout handling

When a dbt command run by dbt Wizard runs for more than 5 minutes, the agent automatically attempts to stop the command on the server before returning control to you.

Instead of hanging or showing a generic error, the agent returns a clear message that explains the command timed out and was aborted. The message also tells you whether the cancellation request succeeded. If cancellation fails, it's possible the command may still be running on the server.

You can then choose whether to retry the command, narrow the request, or take another action.

### dbt v2 migration workflow

If you have access to [dbt Wizard](./wizard-ide.md) with [AI features](../platform/manage-dbt-ai.md) enabled, you can use the [dbt v2 migration workflow](./wizard-ide.md#fusion-migration-workflow) skill. This skill can help you fix compatibility errors directly from the Studio IDE using dbt Wizard — no manual log investigation needed. It classifies every error, applies validated fixes automatically, and surfaces what's blocked.

info

The dbt v2 migration workflow is accessible through the dbt Wizard in the Studio IDE. If you're using VS Code or the dbt platform CLI, use the [autofix tool](https://docs.getdbt.com/guides/dbt-package-compat?step=4) instead.

1. From the job list, click the **Review job** button for a job with a successful run.
   * If you don't see the **Review job** button, enable the **Show dbt v2 eligibility** toggle in the job list.
2. In the **dbt v2 eligibility unknown for this job** pop-up, click **Debug in Studio with dbt Wizard**.
3. dbt redirects you to the Studio IDE and sets your personal development environment to dbt v2.
4. dbt Wizard opens and automatically triggers the dbt v2 migration skill with this prompt:
   ```text
   I need help fixing dbt v2 compatibility issues in this project. Please investigate and resolve any deprecation warnings or incompatibilities. Please use the migrating-dbt-core-to-fusion skill to guide this.
   ```
5. Review and approve dbt Wizard's permission requests so it can run the commands it needs.
6. The dbt Wizard iteratively runs `dbt compile`, reads the results, and applies fixes until it reaches a successful compile or encounters an error it can't resolve. If it gets blocked, it exits cleanly, explains what it could not fix, and creates and links to a markdown file summarizing all changes made.
7. When the project compiles with no warnings or errors, commit and publish your changes.
8. After you merge the changes, wait for the job to run again or run it manually on dbt v2.

![The Developer Agent's v2 migration workflow triaging and fixing v2 compatibility errors in the Studio IDE.](/img/docs/dbt-platform/v2-migration-workflow.gif?v=2 "The Developer Agent's v2 migration workflow triaging and fixing v2 compatibility errors in the Studio IDE.")The Developer Agent's v2 migration workflow triaging and fixing v2 compatibility errors in the Studio IDE.

For more on how to prepare your project for dbt v2 and what to do when you hit compatibility errors, see the [dbt v2 readiness checklist](../dbt/dbt-readiness.md) and the [Upgrade to dbt v2 guides](../../guides/prepare-v2-upgrade.md).

### Writing effective prompts

Good prompts include the *scope* (which models or area of the project), the *intent* (the transformation or business logic you want), and any *constraints* (naming conventions, materialization, tests). Here are a few examples:

| Task                       | Example prompt                                                                                                                                  |
| -------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| Build a new model          | "Create a model called `fct_daily_revenue` that joins `stg_orders` and `stg_payments`, aggregates revenue by day, and materializes as a table." |
| Refactor an existing model | "Refactor `fct_orders` to use incremental materialization. Keep existing tests and follow our naming conventions."                              |
| Generate tests and docs    | "Add `not_null` and `unique` tests to the primary key of `dim_customers`, and generate documentation for all columns."                          |

For detailed guidance, patterns, and more examples across SQL, documentation, tests, and semantic models, see the [Prompt cookbook](../../guides/prompt-cookbook.md).

Best practices for using dbt Wizard

For recommended workflows on real project tasks — understanding a project, validating changes, building Semantic Layer definitions, and more — refer to [How to use dbt Wizard in your dbt project](../../best-practices/how-to-use-wizard/wizard-1-intro.md). Most of these prompts work the same in Studio IDE.

## Ask questions in Explore mode

Explore mode in Studio IDE lets you ask questions of your production data in plain language. dbt Wizard in Explore mode answers and explains but never changes your project. This option is great for exploratory data analysis and getting a quick understanding of your data.

Explore mode queries with your personal warehouse credentials.

1. Open dbt Wizard and set the mode picker (bottom-left) to **Explore only** if needed.

2. Type your question and press **Enter**. Make sure you're specific and include the time period, grouping, and filter you care about:

   * `what was total revenue in Q2 2026, by month?`
   * `how many new customers signed up in July?`
   * `which regions grew fastest this year?`

3. dbt Wizard gives a plain-language summary of what it did, then the result. Switch between **Chart**, **Table**, and **SQL** to see the data your way.

4. Validate the data by using the **SQL** view to review the query or governed metric behind the answer. Note that you can't edit the SQL query but you can copy it.

5. Keep going by asking a follow-up in the same conversation. For example, `now break that out by region` works after your first question.

Explore mode uses dbt-managed inference, so questions draw from your account's dbt Wizard [consumption pool](./wizard-billing-faqs.md) like any other dbt Wizard usage.

In the Studio IDE, the answer and its visualization appear inline in the dbt Wizard panel alongside your project.

![Explore mode in the Studio IDE, showing a chart and Chart/Table/SQL toggles in the dbt Wizard panel.](/img/docs/dbt-platform/wizard-ide-explore-viz.png?v=2 "Explore mode in the Studio IDE, showing a chart and Chart/Table/SQL toggles in the dbt Wizard panel.")Explore mode in the Studio IDE, showing a chart and Chart/Table/SQL toggles in the dbt Wizard panel.

## Background chats

dbt Wizard chats keep running in the background. If you start a chat, then switch tabs, open another page, or close your laptop, dbt Wizard keeps working, and your results are ready when you're back.

* Pick up where you left off: Open any chat from your chat history to see its full conversation and current state. If it's still running, you see it live.
* Check status at a glance: Each active chat displays a color badge telling you if a chat is running, unread, idle, done, waiting for input, or failed.
* Run multiple chats at once: Start more than one chat across tabs and windows. Chats using any mode keep running in the background while you work in another.

## Choose a model

With dbt managed inference, you can switch between the supported managed models at any time using the model picker dropdown next to the **Agent mode** control (where you choose a mode like **Ask for approval** or **Edit automatically**).

* In [Studio IDE](./wizard-ide.md) and the [dbt Wizard home tab](../platform/wizard-home.md), open the model picker dropdown next to the **Agent mode** control in the dbt Wizard panel, then select a model.
* The picker lists the managed models available to you. Refer to the [Model Provider Rate table](https://www.getdbt.com/legal/dbt-wizard-token-costs-by-model) for the available models and their token rates.
* In dbt platform, you only see models from the model families your admin turned on. If a model you used before disappears from the picker, your admin might have turned off its model family. Refer to [Manage AI providers and access](../platform/manage-dbt-ai.md#configure-ai-provider).
* If you [bring your own key (BYOK)](./wizard-byok.md), dbt Wizard uses the provider and model you configured with your key rather than the managed model picker.

![The model picker dropdown next to the Agent mode control in the Wizard panel.](/img/docs/dbt-platform/wizard-model-picker.png?v=2 "The model picker dropdown next to the Agent mode control in the Wizard panel.")The model picker dropdown next to the Agent mode control in the Wizard panel.

## Related docs

* [About dbt Wizard in dbt platform](../platform/wizard-platform.md)
* [dbt v2 readiness checklist](../dbt/dbt-readiness.md)
* [Develop with dbt Wizard](../platform/studio-ide/develop-studio-ai.md)
* [Prompt cookbook](../../guides/prompt-cookbook.md)
* [Semantic models](../build/semantic-models.md)
* [About dbt AI and intelligence](./about-dbt-ai.md)
