# Run visibility

dbt platform

You can view the history of your runs and the model timing dashboard to help identify where improvements can be made to jobs.

## Run history

The **Run history** dashboard in dbt helps you monitor the health of your dbt project. It provides a detailed overview of all your project's job runs and empowers you with a variety of filters that enable you to focus on specific aspects. You can also use it to review recent runs, find errored runs, and track the progress of runs in progress. You can access it from the top navigation menu by clicking **Orchestration** and then **Runs**.

The dashboard displays your full run history, including job name, status, associated environment, job trigger, commit SHA, schema, and timing info.

dbt developers can access their run history for the last 365 days through the dbt user interface (UI) and API.

dbt Labs limits self-service retrieval of run history metadata to 365 days to improve dbt's performance.

![Run history dashboard allows you to monitor the health of your dbt project and displays jobs, job status, environment, timing, and more.](/img/docs/dbt-platform/deployment/run-history.png?v=2 "Run history dashboard allows you to monitor the health of your dbt project and displays jobs, job status, environment, timing, and more.")Run history dashboard allows you to monitor the health of your dbt project and displays jobs, job status, environment, timing, and more.

You can debug a failed run with dbt Wizard right from **Run history**. Select the **Debug with Wizard** badge on the failed run to start a chat about it. Refer to [Debug job failures](#debug-job-failures).

![A failed run in Run history with the Debug with Wizard badge highlighted](/img/docs/dbt-platform/deployment/run-history-debug-with-wizard.png?v=2 "A failed run in Run history with the Debug with Wizard badge highlighted")A failed run in Run history with the Debug with Wizard badge highlighted

## Job run details

From the **Run history** dashboard, select a run to view complete details about it. The job run details page displays job trigger, commit SHA, time spent in the scheduler queue, all the run steps and their [logs](#access-logs), [model timing](#model-timing), and more.

Click **Rerun now** to rerun the job immediately.

An example of a completed run with a configuration for a [job completion trigger](./deploy-jobs.md#trigger-on-job-completion):

![Example of run details](/img/docs/dbt-platform/deployment/example-job-details.png?v=2 "Example of run details")Example of run details

You can also debug a failed run with dbt Wizard from this page. Select **Debug with Wizard**, or open its menu to debug in Studio. Refer to [Debug job failures](#debug-job-failures).

![A failed run's details page with the Debug with Wizard button and menu highlighted](/img/docs/dbt-platform/deployment/run-details-debug-with-wizard.png?v=2 "A failed run's details page with the Debug with Wizard button and menu highlighted")A failed run's details page with the Debug with Wizard button and menu highlighted

### Debug job failures

You can debug a failed [job](./jobs.md) run with dbt Wizard in a couple of ways: start from the failed run, or ask in a chat. Both use the `troubleshooting-dbt-job-errors` [dbt Agent Skill](https://github.com/dbt-labs/dbt-agent-skills), which comes pre-configured and doesn't require setup.

#### From a failed run

Every failed run has a **Debug with Wizard** option to help troubleshoot why the job failed and how to resolve. The debug option is available to all users who have access to Wizard. Debugging with dbt Wizard is available in the following **Orchestration** pages:

* [**Run history**](./run-visibility.md#run-history): Displays a **Debug with Wizard** badge on the failed run. Opens dbt Wizard home tab and starts a new chat about that run
* [**Run details**](./run-visibility.md#job-run-details): Click **Debug with Wizard** to open the home tab. Select the caret on the button to open the menu options **Debug with Wizard** or **Debug with Wizard in Studio**.
  * Selecting **Debug with Wizard in Studio** opens the Studio IDE with the dbt Wizard panel.

The chat opens pre-filled with a prompt that includes the run ID and job ID, so you can send it as is.

#### From a chat

If you're working in the Studio IDE or home tab, you can open dbt Wizard directly and ask it to debug a dbt failure (like a job run or command run). For example:

* "What jobs have failed recently?"
* "What is the root cause of the job failure?"
* "How can I fix the recent job failure?"
* "Fix the job failure."

dbt Wizard will explain the likely root cause, suggested next steps to try, and more. The agent notes when your local project state may differ from the job — for example, if you're on a different branch or have uncommitted changes — so you have full context before acting on any suggested fixes.

### Run summary tab

You can view and download in-progress and historical logs for your dbt runs. This makes it easier for you to debug errors more efficiently.

For in-progress steps, dbt platform only displays the tail of the log output — up to the last 1,000 lines or 0.5 MB, whichever comes first. This applies to both console and debug logs.

* When logs are truncated, a notice appears at the top of the log. Because only the tail is displayed, a resource that is still running may not appear in the logs until it completes and its output reaches the tail.
* When a step is complete, the full log is available.

(Applies to dbt v1.99 and earlier)

When a job on dbt v1 finishes, selecting a step opens the **System logs**. At the top, a summary shows how many errors, warnings, deprecations, skips, and successes appear in that step’s output.

![System logs summary](/img/docs/dbt-platform/deployment/system-logs.png?v=2 "System logs summary")System logs summary

note

Counts displayed in the system logs are produced with regular expression matching on the log text. This means you may see more errors or warnings than there are nodes with failures or warnings.

To verify the actual count, use the up and down buttons on each status to navigate to each matching line.

#### Downloading logs

* To download logs for an individual step, select the step in the **Run summary** tab and click **Download** > **Download logs**.

* Note that when viewing debug logs, the log output is truncated. To view and export all debug logs for an individual step, click **Download** > **Download all debug logs**.

* You can download OpenTelemetry (OTel) logs for dbt v2 job command steps as a Parquet file. The file contains structured step-level log data that you can query or inspect outside dbt.

To download it, go to the **Run summary** tab in the job, select a step and click **Download** > **Download OTel log** to export a Parquet file

This option only appears when the step emitted an OTel log artifact. Some steps, such as `dbt deps`, don't produce one. For analysis examples, refer to [Querying telemetry data](../../reference/telemetry-observability.md#querying-telemetry-data).

![Download logs](/img/docs/dbt-platform/deployment/download-logs.png?v=2 "Download logs")Download logs

#### Log size limits

dbt enforces cumulative log size limits on run endpoints. If a single step's logs or the total run logs exceed this limit, dbt omits the logs.

When dbt omits logs due to size, it displays a **Run logs are too large** banner and shows a message where the logs would usually appear. The run step also displays an **Unknown** status.

You can still download omitted logs. If the log file is too large, the download may fail. If that happens, you can [reach out to support](mailto:support@getdbt.com).

### Lineage tab

View the lineage graph associated with the job run so you can better understand the dependencies and relationships of the resources in your project. To view a node's metadata directly in [Catalog](../explore/explore-projects.md), select it (double-click) from the graph.

![Example of accessing dbt Catalog from the Lineage tab](/img/docs/collaborate/dbt-explorer/explorer-from-lineage.gif?v=2 "Example of accessing dbt Catalog from the Lineage tab")Example of accessing dbt Catalog from the Lineage tab

### Model timing tab [Starter](https://www.getdbt.com/pricing "Go to https://www.getdbt.com/pricing")[Enterprise](https://www.getdbt.com/pricing "Go to https://www.getdbt.com/pricing")[Enterprise +](https://www.getdbt.com/pricing "Go to https://www.getdbt.com/pricing")

The **Model timing** tab displays the composition, order, and time each model takes in a job run. This helps you identify bottlenecks in your runs so you can investigate them and potentially make changes to improve performance. You can find it on the [job's run details](#job-run-details).

The tab includes the following sections:

* [Metric tiles](#metric-tiles)
* [Execution timeline](#execution-timeline)
* [Concurrency over time](#concurrency-over-time)
* [Resource details](#resource-details)

#### Metric tiles

Six metric tiles appear at the top of the tab:

* **Est. critical path**: The estimated duration of the longest chain of dependent models, and what percentage of total run time it represents.
* **Peak concurrency**: The maximum number of models running simultaneously, and at what point in the run it occurred.
* **Avg active models**: The average number of models active at any point over the run duration.
* **Longest model**: The duration and name of the slowest model in the run.
* **Wall clock**: The total elapsed time of the run.
* **Latest start**: The name and start time of the last model to start in the run.

![Metric tiles showing key run statistics like estimated critical path, peak concurrency, longest model, and more.](/img/docs/dbt-platform/deployment/model-timing-metric-tiles.png?v=2 "Metric tiles showing key run statistics like estimated critical path, peak concurrency, longest model, and more.")Metric tiles showing key run statistics like estimated critical path, peak concurrency, longest model, and more.

#### Execution timeline

A Gantt-style timeline of all resources in the run. Hover over bars to see details. You can customize the view using:

* **Group by**: Controls how resources are grouped in the timeline:

  * **Resource type**: Groups by node type: Model, Test, Snapshot, or Exposure.
  * **Folder**: Groups by the folder path of the resource in your project.
  * **Execution phase**: Groups resources into phases 0 through 4 based on execution start time — Phase 0 started earliest, while Phase 4 started latest.
  * **Thread**: Groups by the dbt execution thread that ran each resource. dbt uses multiple threads to run models in parallel; this view shows which thread handled which resources.
  * **No grouping**: Lists all resources without any grouping.

* **Highlight**: Changes how bars are colored to help you focus on what matters:

  * **Est. critical path**: Highlights resources on the estimated critical path by graying out all others.
  * **All equal**: Shows all bars in their resource type color with no additional emphasis. The legend shows the color for each type: Model, Test, Snapshot, and Exposure.
  * **By duration**: Grays out shorter-running resources and shows longer-running ones in color.

* **Search resources**: Filters the timeline to resources matching your search term.

![Execution timeline showing a Gantt-style view of all resources in the run](/img/docs/dbt-platform/deployment/model-timing-timeline.png?v=2 "Execution timeline showing a Gantt-style view of all resources in the run")Execution timeline showing a Gantt-style view of all resources in the run

#### Concurrency over time

A stacked bar chart showing model activity over the run duration. Each bar is split into **Active models** and **Queued / ready**, so you can see how many models were running versus waiting at any point in time. It also displays the peak concurrency reached during the run.

![Concurrency over time chart showing active models and queued/ready models throughout the run](/img/docs/dbt-platform/deployment/model-timing-concurrency.png?v=2 "Concurrency over time chart showing active models and queued/ready models throughout the run")Concurrency over time chart showing active models and queued/ready models throughout the run

#### Resource details

A paginated, searchable table listing all resources in the run. It includes the following columns:

* **Model**: The resource name.
* **Start**: The time the resource started.
* **End**: The time the resource finished.
* **Duration**: How long the resource took to run.
* **Execution phase**: A number from 0 to 4 indicating when the resource started relative to others in the run — Phase 0 started earliest, while Phase 4 started latest.
* **Est. critical path**: Whether the resource is on the estimated critical path.
* **Type**: The resource type (Model, Test, Snapshot, or Exposure), displayed as a color-coded badge.
* **Folder**: The folder path of the resource.

![Resource details table showing each model's start time, end time, duration, execution phase, critical path status, type, and folder](/img/docs/dbt-platform/deployment/model-timing-resource-details.png?v=2 "Resource details table showing each model's start time, end time, duration, execution phase, critical path status, type, and folder")Resource details table showing each model's start time, end time, duration, execution phase, critical path status, type, and folder

### Artifacts tab

This provides a list of the artifacts generated by the job run. The files are saved and available for download.

![Example of the Artifacts tab](/img/docs/dbt-platform/example-artifacts-tab.png?v=2 "Example of the Artifacts tab")Example of the Artifacts tab

### Explain tab

The **Explain** tab appears on job runs that used [dbt State](./dbt-state-about.md). It shows why dbt State rebuilt, reused, or cloned each resource, so you can investigate unexpected behavior or verify that State is working as expected. The tab is available while a run is in progress and updates as resources finish.

The tab displays an **Explain results** table with one row per resource. You can search by resource name and download the full results as a text file.

Expand a row to see the full decision details. Not all analyses apply to every resource type:

| Field                       | Description                                                                                                                                     |
| --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- |
| **Resource name**           | The name of the resource.                                                                                                                       |
| **Resource type**           | The resource type: model, seed, snapshot, test, and so on.                                                                                      |
| **Decision**                | The reason dbt State rebuilt, reused, or cloned this resource.                                                                                  |
| **Run step**                | The job command that ran this resource (for example, `dbt build --exclude tag:ml_pipeline`).                                                    |
| **Table analysis**          | Whether the target table already exists in the schema.                                                                                          |
| **Query analysis**          | Whether the resource query or its upstream queries have changed.                                                                                |
| **Data freshness analysis** | Whether upstream data is fresh or within the configured [`lag_tolerance`](../../reference/resource-configs/lag-tolerance.md). |

Data retention

State explanations are retained for seven days. After that, the **Explain** tab still loads, but detailed explanations are no longer available.

![Explain tab showing the decision breakdown](/img/docs/dbt-platform/deployment/explain-tab.png?v=2 "Explain tab showing the decision breakdown")Explain tab showing the decision breakdown

### Compare tab [Enterprise](https://www.getdbt.com/pricing "Go to https://www.getdbt.com/pricing")[Enterprise +](https://www.getdbt.com/pricing "Go to https://www.getdbt.com/pricing")

The **Compare** tab is shown for [CI job runs](./ci-jobs.md) with the **Run compare changes** setting enabled. It displays details about [the changes from the comparison dbt performed](./advanced-ci.md#compare-changes) between what's in your production environment and the pull request. To help you better visualize the differences, dbt highlights changes to your models in red (deletions) and green (inserts).

From the **Modified** section, you can view the following:

* **Overview**: High-level summary about the changes to the models such as the number of primary keys that were added or removed.
* **Primary keys**: Details about the changes to the records.
* **Modified rows**: Details about the modified rows. Click **Show full preview** to display all columns.
* **Columns**: Details about the changes to the columns.

To view the dependencies and relationships of the resources in your project more closely, click **View in Catalog** to launch [Catalog](../explore/explore-projects.md).

![Example of the Compare tab](/img/docs/dbt-platform/example-ci-compare-changes-tab.png?v=2 "Example of the Compare tab")Example of the Compare tab

![Example of Modified rows tab which shows you details of the modified rows.](/img/docs/dbt-platform/advanced-ci-modified-rows.png?v=2 "Example of Modified rows tab which shows you details of the modified rows.")Example of Modified rows tab which shows you details of the modified rows.
