# Quickstart for dbt and Databricks

> **Using this guide with an AI assistant**
>
> * In the first reply, confirm the reader’s prerequisites and connection path before listing steps. Then default to one guide section per reply (combine two or three short sections), with all its steps, labeled Step 1, Step 2, and so on, and confirm the success check before continuing. If the reader asks for a different pace, follow it.
> * This guide uses dbt platform. Don’t switch the reader to a local setup. If the reader wants to set up dbt locally, use the <https://docs.getdbt.com/guides/dbt> guide instead
> * Never ask for passwords or keys in chat.
> * When the reader needs a dbt account, share <https://www.getdbt.com/signup?utm_source=ai_assistant&utm_medium=docs_md&utm_campaign=databricks-qs>

[Back to guides](https://docs.getdbt.com/guides)



## Introduction

In this quickstart guide, you'll learn how to use dbt with Databricks. It will show you how to:

* Create a Databricks workspace.
* Load sample data into your Databricks account.
* Connect dbt to Databricks.
* Take a sample query and turn it into a model in your dbt project. A model in dbt is a select statement.
* Add tests to your models.
* Document your models.
* Schedule a job to run.

### Prerequisites

* You have a [dbt account](https://www.getdbt.com/signup/).
* You have an account with a cloud service provider (such as AWS, GCP, and Azure) and have permissions to create an S3 bucket with this account. For demonstrative purposes, this guide uses AWS as the cloud service provider.

### Related content

* Learn more with [dbt Learn courses](https://learn.getdbt.com)
* [CI jobs](../docs/deploy/continuous-integration.md)
* [Deploy jobs](../docs/deploy/deploy-jobs.md)
* [Job notifications](../docs/deploy/job-notifications.md)
* [Source freshness](../docs/deploy/source-freshness.md)

Videos for you

You can check out [dbt Fundamentals](https://learn.getdbt.com/courses/dbt-fundamentals) for free if you're interested in course learning with videos.

## Create a Databricks workspace

1. Use your existing account or [sign up for a Databricks account](https://databricks.com/). Complete the form with your user information and click **Continue**.

   ![Sign up for Databricks](/img/databricks_tutorial/images/signup_form.png?v=2 "Sign up for Databricks")Sign up for Databricks

2. On the next screen, select your cloud provider. This tutorial uses AWS as the cloud provider, but if you use Azure or GCP internally, please select your platform. The setup process will be similar. Do not select the **Get started with Community Edition** option, as this will not provide the required compute for this guide.

   ![Choose cloud provider](/img/databricks_tutorial/images/choose_provider.png?v=2 "Choose cloud provider")Choose cloud provider

3. Check your email and complete the verification process.

4. After completing the verification processes, you will be brought to the first setup screen. Databricks defaults to the `Premium` plan and you can change the trial to `Enterprise` on this page.

   ![Choose Databricks Plan](/img/databricks_tutorial/images/choose_plan.png?v=2 "Choose Databricks Plan")Choose Databricks Plan

5. Now, it's time to create your first workspace. A Databricks workspace is an environment for accessing all of your Databricks assets. The workspace organizes objects like notebooks, SQL warehouses, clusters, and more so into one place. Provide the name of your workspace, choose the appropriate AWS region, and click **Start Quickstart**. You might get the checkbox of **I have data in S3 that I want to query with Databricks**. You do not need to check this off for this tutorial.

   ![Create AWS resources](/img/databricks_tutorial/images/start_quickstart.png?v=2 "Create AWS resources")Create AWS resources

6. By clicking on `Start Quickstart`, you will be redirected to AWS and asked to log in if you haven’t already. After logging in, you should see a page similar to this.

   ![Create AWS resources](/img/databricks_tutorial/images/quick_create_stack.png?v=2 "Create AWS resources")Create AWS resources

tip

If you get a session error and don’t get redirected to this page, you can go back to the Databricks UI and create a workspace from the interface. All you have to do is click **create workspaces**, choose the quickstart, fill out the form and click **Start Quickstart**.

7. There is no need to change any of the pre-filled out fields in the Parameters. Just add in your Databricks password under **Databricks Account Credentials**. Check off the Acknowledgement and click **Create stack**.

   ![Parameters](/img/databricks_tutorial/images/parameters.png?v=2 "Parameters")Parameters

   ![Capabilities](/img/databricks_tutorial/images/create_stack.png?v=2 "Capabilities")Capabilities

8. Go back to the Databricks tab. You should see that your workspace is ready to use.

   ![A Databricks Workspace](/img/databricks_tutorial/images/workspaces.png?v=2 "A Databricks Workspace")A Databricks Workspace

9. Now let’s jump into the workspace. Click **Open** and log into the workspace using the same login as you used to log into the account.

## Load data

1. Download these CSV files (the Jaffle Shop sample data) that you will need for this guide:

   * [jaffle_shop_customers.csv](https://dbt-tutorial-public.s3-us-west-2.amazonaws.com/jaffle_shop_customers.csv)
   * [jaffle_shop_orders.csv](https://dbt-tutorial-public.s3-us-west-2.amazonaws.com/jaffle_shop_orders.csv)
   * [stripe_payments.csv](https://dbt-tutorial-public.s3-us-west-2.amazonaws.com/stripe_payments.csv)

2. First we need a SQL warehouse. Find the drop down menu and toggle into the SQL space.

   ![SQL space](/img/databricks_tutorial/images/go_to_sql.png?v=2 "SQL space")SQL space

3. We will be setting up a SQL warehouse now. Select **SQL Warehouses** from the left hand side console. You will see that a default SQL Warehouse exists.

4. Click **Start** on the Starter Warehouse. This will take a few minutes to get the necessary resources spun up.

5. Once the SQL Warehouse is up, click **New** and then **File upload** on the dropdown menu.

   ![New File Upload Using Databricks SQL](/img/databricks_tutorial/images/new_file_upload_using_databricks_SQL.png?v=2 "New File Upload Using Databricks SQL")New File Upload Using Databricks SQL

6. Let's load the Jaffle Shop Customers data first. Drop in the `jaffle_shop_customers.csv` file into the UI.

   ![Databricks Table Loader](/img/databricks_tutorial/images/databricks_table_loader.png?v=2 "Databricks Table Loader")Databricks Table Loader

7. Update the Table Attributes at the top:

   * **data_catalog** = hive_metastore

   * **database** = default

   * **table** = jaffle_shop_customers

   * Make sure that the column data types are correct. The way you can do this is by hovering over the datatype icon next to the column name.

     * **ID** = bigint
     * **FIRST_NAME** = string
     * **LAST_NAME** = string

   ![Load jaffle shop customers](/img/databricks_tutorial/images/jaffle_shop_customers_upload.png?v=2 "Load jaffle shop customers")Load jaffle shop customers

8. Click **Create** on the bottom once you’re done.

9. Now let’s do the same for `Jaffle Shop Orders` and `Stripe Payments`.

   ![Load jaffle shop orders](/img/databricks_tutorial/images/jaffle_shop_orders_upload.png?v=2 "Load jaffle shop orders")Load jaffle shop orders

   ![Load stripe payments](/img/databricks_tutorial/images/stripe_payments_upload.png?v=2 "Load stripe payments")Load stripe payments

10. Once that's done, make sure you can query the training data. Navigate to the `SQL Editor` through the left hand menu. This will bring you to a query editor.

11. Ensure that you can run a `select *` from each of the tables with the following code snippets.

    ```sql
    select * from default.jaffle_shop_customers

    select * from default.jaffle_shop_orders

    select * from default.stripe_payments
    ```

    ![Query Check](/img/databricks_tutorial/images/query_check.png?v=2 "Query Check")Query Check

12. To ensure any users who might be working on your dbt project has access to your object, run this command.

    ```sql
    grant all privileges on schema default to users;
    ```

## Connect dbt to Databricks

There are two ways to connect dbt to Databricks. The first option is Partner Connect, which provides a streamlined setup to create your dbt account from within your new Databricks trial account. The second option is to create your dbt account separately and build the Databricks connection yourself (connect manually). If you want to get started quickly, dbt recommends using Partner Connect. If you want to customize your setup from the very beginning and gain familiarity with the dbt setup flow, dbt recommends connecting manually.

## Set up the integration from Partner Connect

note

Partner Connect is intended for trial partner accounts. If your organization already has a dbt account, connect manually. Refer to [Connect to dbt manually](https://docs.databricks.com/partners/prep/dbt-cloud.html#connect-to-dbt-cloud-manually) in the Databricks docs for instructions.

To connect dbt to Databricks using Partner Connect, do the following:

1. In the sidebar of your Databricks account, click **Partner Connect**.

2. Click the **dbt tile**.

3. Select a catalog from the drop-down list, and then click **Next**. The drop-down list displays catalogs you have read and write access to. If your workspace isn't `<UC>-enabled`, the legacy Hive metastore (`hive_metastore`) is used.

4. If there are SQL warehouses in your workspace, select a SQL warehouse from the drop-down list. If your SQL warehouse is stopped, click **Start**.

5. If there are no SQL warehouses in your workspace:

   1. Click **Create warehouse**. A new tab opens in your browser that displays the **New SQL Warehouse** page in the Databricks SQL UI.
   2. Follow the steps in [Create a SQL warehouse](https://docs.databricks.com/en/sql/admin/create-sql-warehouse.html#create-a-sql-warehouse) in the Databricks docs.
   3. Return to the Partner Connect tab in your browser, and then close the **dbt tile**.
   4. Re-open the **dbt tile**.
   5. Select the SQL warehouse you just created from the drop-down list.

6. Select a schema from the drop-down list, and then click **Add**. The drop-down list displays schemas you have read and write access to. You can repeat this step to add multiple schemas.

   Partner Connect creates the following resources in your workspace:

   * A Databricks service principal named **DBT_CLOUD_USER**.
   * A Databricks personal access token that is associated with the **DBT_CLOUD_USER** service principal.

   Partner Connect also grants the following privileges to the **DBT_CLOUD_USER** service principal:

   * (Unity Catalog) **USE CATALOG**: Required to interact with objects within the selected catalog.
   * (Unity Catalog) **USE SCHEMA**: Required to interact with objects within the selected schema.
   * (Unity Catalog) **CREATE SCHEMA**: Grants the ability to create schemas in the selected catalog.
   * (Hive metastore) **USAGE**: Required to grant the **SELECT** and **READ_METADATA** privileges for the schemas you selected.
   * **SELECT**: Grants the ability to read the schemas you selected.
   * (Hive metastore) **READ_METADATA**: Grants the ability to read metadata for the schemas you selected.
   * **CAN_USE**: Grants permissions to use the SQL warehouse you selected.

7. Click **Next**.

   The **Email** box displays the email address for your Databricks account. Fivetran uses this email address to prompt you to create a trial dbt account.

8. Click **Connect to dbt**.

   A new tab opens in your web browser, which displays the getdbt.com website.

9. Complete the on-screen instructions on the getdbt.com website to create your trial dbt account.

## Set up a dbt managed repository

When you develop in dbt, you can leverage [Git](../docs/platform/git/git-version-control.md) to version control your code.

To connect to a repository, you can either set up a dbt-hosted [managed repository](../docs/platform/git/managed-repository.md) or directly connect to a [supported git provider](../docs/platform/git/connect-github.md). Managed repositories are a great way to trial dbt without needing to create a new repository. In the long run, it's better to connect to a supported git provider to use features like automation and [continuous integration](../docs/deploy/continuous-integration.md).

To set up a managed repository:

1. Under "Setup a repository", select **Managed**.
2. Type a name for your repo such as `bbaggins-dbt-quickstart`
3. Click **Create**. It will take a few seconds for your repository to be created and imported.
4. Once you see the "Successfully imported repository," click **Continue**.

## Initialize your dbt project and start developing

Now that you have a repository configured, you can initialize your project and start development in dbt:

1. Click **Start developing in the Studio IDE**. It might take a few minutes for your project to spin up for the first time as it establishes your git connection, clones your repo, and tests the connection to the warehouse.

2. Above the file tree to the left, click **Initialize dbt project**. This builds out your folder structure with example models.

3. Make your initial commit by clicking **Commit and sync**. Use the commit message `initial commit` and click **Commit**. This creates the first commit to your managed repo and allows you to open a branch where you can add new dbt code.

4. You can now directly query data from your warehouse and execute `dbt run`. You can try this out now:

   * Click **+ Create new file**, add this query to the new file, and click **Save as** to save the new file:
     ```sql
     select * from default.jaffle_shop_customers
     ```
   * In the command line bar at the bottom, enter `dbt run` and click **Enter**. You should see a `dbt run succeeded` message.

## Build your first model

If you'd like to use AI to build your first model, check out the [build it with dbt Wizard](#build-it-with-ai-using-dbt-wizard) in the next section.

You have two options for working with files in the Studio IDE:

* Create a new branch (recommended) — Create a new branch to edit and commit your changes. Navigate to **Version Control** on the left sidebar and click **Create branch**.
* Edit in the protected primary branch — If you prefer to edit, format, or lint files and execute dbt commands directly in your primary git branch. The Studio IDE prevents commits to the protected branch, so you will be prompted to commit your changes to a new branch.

Name the new branch `add-customers-model`.

1. Click the **...** next to the `models` directory, then select **Create file**.
2. Name the file `customers.sql`, then click **Create**.
3. Copy the following query into the file and click **Save**.

```sql
with customers as (



    select

        id as customer_id,

        first_name,

        last_name



    from jaffle_shop_customers



),



orders as (



    select

        id as order_id,

        user_id as customer_id,

        order_date,

        status



    from jaffle_shop_orders



),



customer_orders as (



    select

        customer_id,



        min(order_date) as first_order_date,

        max(order_date) as most_recent_order_date,

        count(order_id) as number_of_orders



    from orders



    group by 1



),



final as (



    select

        customers.customer_id,

        customers.first_name,

        customers.last_name,

        customer_orders.first_order_date,

        customer_orders.most_recent_order_date,

        coalesce(customer_orders.number_of_orders, 0) as number_of_orders



    from customers



    left join customer_orders using (customer_id)



)



select * from final
```

4. Enter `dbt run` in the command prompt at the bottom of the screen. You should get a successful run and see the three models.

Later, you can connect your business intelligence (BI) tools (like [dbt Charts](https://dbtcharts.com/)) to these views and tables so they only read cleaned up data rather than raw data.

#### FAQs

How can I see the SQL that dbt is running?

To review the SQL that dbt runs, find the compiled SQL for the model, test, or other resource you want to inspect.

##### dbt v1

If you ran a dbt command locally with dbt v1:

1. Check the terminal output. When a resource fails, dbt prints a `compiled code at` line with the file path to the compiled SQL.

2. Open the file at that path from your project directory, or print its contents with `cat` and the file path.

3. If you need to browse manually, look in these directories:

   * `target/compiled/` for compiled `select` statements (for example, models and data tests). Generic tests defined in YAML often land under `target/compiled/PROJECT_NAME/models/YAML_FILE/`. Singular tests often land under `target/compiled/PROJECT_NAME/tests/`.
   * `target/run/` for compiled `create` statements (for example, the SQL dbt executed to build a model)

4. For verbose logging of all queries dbt runs, open `logs/dbt.log`.

   The `compiled code at` line looks like this:

   ```text
   compiled code at target/compiled/PROJECT_NAME/models/MODEL_NAME.sql
   ```

##### Local dbt v2

If you ran a dbt command locally with dbt v2:

1. Look under `target/compiled/` in your project folder for compiled `select` statements (models, tests, and more). Generic tests often land under a path such as `target/compiled/PROJECT_NAME/target/generic_tests/`.
2. Look under `target/run/` for the SQL dbt executed to build models and similar resources.
3. When a data test fails and you want to preview the failing rows in the terminal, run `dbt show -s` with the test name (for example, `dbt show -s unique_my_model_id`).
4. If a data test failed and you want the full debug steps, refer to [Debug failed tests](../faqs/Runs/failed-tests.md).

##### Job runs (dbt v2)

If the command ran during a scheduled or deployed job on the :

1. From the main menu, go to **Orchestration** → **Runs**.
2. Select the run from the list. The **Run summary** tab opens.
3. In the run steps list, select the **Invoke dbt** step for the command you want to inspect (for example, `dbt run` or `dbt test`).
4. Click the resource name (for example, a model or test) to expand its log output. Use the status filters (for example, **Success** or **Failure**) to narrow the list if needed.
5. Turn on **Debug logs**.
6. If the log output is truncated, click **Download**, then **Download all debug logs**, then search the file for the resource name or `select`.
7. Find the compiled SQL in the log output. For data tests, dbt often wraps the test SQL in an outer `select` that returns a failure count. To inspect the failing rows, copy the inner query (the SQL inside the wrapper).

For more on job run logs, refer to [Run visibility](../docs/deploy/run-visibility.md).

Jobs on dbt v1

If the job ran on dbt v1, open the **Invoke dbt** step, expand **System logs**, turn on **Debug logs**, and search the log text for the resource name or `select`. Those runs do not use the **Success** / **Failure** resource filters described in this tab. If the log shows a count wrapper around test SQL, copy the inner query when you want to inspect the failing rows.

If a data test failed and you want to inspect the failing records, refer to [Debug failed tests](../faqs/Runs/failed-tests.md).

##### Studio IDE

If you ran a dbt command in the Studio IDE:

1. Click the `^` icon next to the command bar to open the **Invocation history** drawer.
2. In the invocation list, select the dbt command you want to inspect (for example, `dbt run` or `dbt test`).
3. Click the resource name (for example, a model or test) to expand its log output. Use the status tabs (for example, **Pass** or **Error**) to filter the list if needed.
4. Turn on **Debug logs**.
5. Find the compiled SQL in the log output. For data tests, dbt often wraps the test SQL in an outer `select` that returns a failure count. To inspect the failing rows, copy the inner query (the SQL inside the wrapper).

If a data test failed and you want to inspect the failing records, refer to [Debug failed tests](../faqs/Runs/failed-tests.md).

How did dbt choose which schema to build my models in?

By default, dbt builds models in your target schema. To change your target schema:

* If you're developing in **dbt**, these are set for each user when you first use a development environment.
* If you're developing with **dbt v1**, this is the `schema:` parameter in your `profiles.yml` file.

If you wish to split your models across multiple schemas, check out the docs on [using custom schemas](../docs/build/custom-schemas.md).

Note: on BigQuery, `dataset` is used interchangeably with `schema`.

Do I need to create my target schema before running dbt?

Nope! dbt will check if the schema exists when it runs. If the schema does not exist, dbt will create it for you.

If I rerun dbt, will there be any downtime as models are rebuilt?

Nope! The SQL that dbt generates behind the scenes ensures that any relations are replaced atomically (i.e. your business users won't experience any downtime).

The implementation of this varies on each warehouse, check out the [logs](../faqs/Runs/checking-logs.md) to see the SQL dbt is executing.

What happens if the SQL in my query is bad or I get a database error?

If there's a mistake in your SQL, dbt will return the error that your database returns.

```shell
$ dbt run --select customers

Running with dbt=1.9.0

Found 3 models, 9 tests, 0 snapshots, 0 analyses, 133 macros, 0 operations, 0 seed files, 0 sources



14:04:12 | Concurrency: 1 threads (target='dev')

14:04:12 |

14:04:12 | 1 of 1 START view model dbt_alice.customers.......................... [RUN]

14:04:13 | 1 of 1 ERROR creating view model dbt_alice.customers................. [ERROR in 0.81s]

14:04:13 |

14:04:13 | Finished running 1 view model in 1.68s.



Completed with 1 error and 0 warnings:



Database Error in model customers (models/customers.sql)

  Syntax error: Expected ")" but got identifier `your-info-12345` at [13:15]

  compiled SQL at target/run/jaffle_shop/customers.sql



Done. PASS=0 WARN=0 ERROR=1 SKIP=0 TOTAL=1
```

Any models downstream of this model will also be skipped. Use the error message and the [compiled SQL](../faqs/Runs/checking-logs.md) to debug any errors.

### Build it with AI using dbt Wizard

Prefer not to write the SQL by hand? dbt Wizard can build the same model for you, right in the Studio IDE or [home tab](../docs/platform/wizard-home.md?version=2\&section=qs-build-with-ai), grounded in your project's actual schema and lineage. Be warned, the wizard has been known to cast spells

.

1. Open dbt Wizard from the Studio IDE.

![dbt Wizard refactoring a model and displaying the lineage inside the chat interface.](/img/docs/dbt-platform/wizard-ide-refactor-lineage.png?v=2 "dbt Wizard refactoring a model and displaying the lineage inside the chat interface.")dbt Wizard refactoring a model and displaying the lineage inside the chat interface.

2. Prompt it: "Create a customers model that joins orders and customers, and includes each customer's most recent order date and total number of orders."
3. Review the SQL dbt Wizard generates, then accept it to save the model.
4. Type `dbt run` to build it.

Either way, you end up with the same working model. Learn more about [dbt Wizard in dbt platform](../docs/dbt-ai/wizard-ide.md?section=qs-build-with-ai).

## Change the way your model is materialized

One of the most powerful features of dbt is that you can change the way a model is materialized in your warehouse, simply by changing a configuration value. You can change things between tables and views by changing a keyword rather than writing the data definition language (DDL) to do this behind the scenes.

By default, everything gets created as a view. You can override that at the directory level so everything in that directory will materialize to a different materialization.

1. Edit your `dbt_project.yml` file.

   * Update your project `name` to:

     dbt_project.yml

     ```yaml
     name: 'jaffle_shop'
     ```

   * Configure `jaffle_shop` so everything in it will be materialized as a table; and configure `example` so everything in it will be materialized as a view. Update your `models` config in the project YAML file to:

     dbt_project.yml

     ```yaml
     models:

       jaffle_shop:

         +materialized: table

         example:

           +materialized: view
     ```

   * Click **Save**.

2. Enter the `dbt run` command. Your `customers` model should now be built as a table!

   info

   To do this, dbt had to first run a `drop view` statement (or API call on BigQuery), then a `create table as` statement.

3. Edit `models/customers.sql` to override the `dbt_project.yml` for the `customers` model only by adding the following snippet to the top, and click **Save**:

   models/customers.sql

   ```sql
   {{

     config(

       materialized='view'

     )

   }}



   with customers as (



       select

           id as customer_id

           ...



   )
   ```

4. Enter the `dbt run` command. Your model, `customers`, should now build as a view.

   * BigQuery users need to run `dbt run --full-refresh` instead of `dbt run` to full apply materialization changes.

5. Enter the `dbt run --full-refresh` command for this to take effect in your warehouse.

### FAQs

What materializations are available in dbt?

dbt ships with five built-in materializations: `view`, `table`, `incremental`, `ephemeral`, and `materialized_view`. Check out the documentation on [materializations](../docs/build/materializations.md) for more information on each of these options.

You can also create your own [custom materializations](./create-new-materializations.md). This is an advanced feature of dbt.

Which materialization should I use for my model?

Start out with views, and then change models to tables when required for performance reasons (i.e. downstream queries have slowed).

Check out the [docs on materializations](../docs/build/materializations.md) for advice on when to use each materialization.

What model configurations exist?

You can also configure:

* [tags](../reference/resource-configs/tags.md) to support easy categorization and graph selection
* [custom schemas](../reference/resource-properties/schema.md) to split your models across multiple schemas
* [aliases](../reference/resource-configs/alias.md) if your view/table name should differ from the filename
* Snippets of SQL to run at the start or end of a model, known as [hooks](../docs/build/hooks-operations.md)
* Warehouse-specific configurations for performance (e.g. `sort` and `dist` keys on Redshift, `partitions` on BigQuery)

Check out the docs on [model configurations](../reference/model-configs.md) to learn more.

## Delete the example models

You can now delete the files that dbt created when you initialized the project:

1. Delete the `models/example/` directory.

2. Delete the `example:` key from your `dbt_project.yml` file, and any configurations that are listed under it.

   dbt_project.yml

   ```yaml
   # before

   models:

     jaffle_shop:

       +materialized: table

       example:

         +materialized: view
   ```

   dbt_project.yml

   ```yaml
   # after

   models:

     jaffle_shop:

       +materialized: table
   ```

3. Save your changes.

#### FAQs

How do I remove deleted models from my data warehouse?

If you delete a model from your dbt project, dbt does not automatically drop the relation from your schema. This means that you can end up with extra objects in schemas that dbt creates, which can be confusing to other users.

(This can also happen when you switch a model from being a view or table, to ephemeral)

When you remove models from your dbt project, you should manually drop the related relations from your schema.

I got an "unused model configurations" error message, what does this mean?

You might have forgotten to nest your configurations under your project name, or you might be trying to apply configurations to a directory that doesn't exist.

Check out this [article](https://discourse.getdbt.com/t/faq-i-got-an-unused-model-configurations-error-message-what-does-this-mean/112) to understand more.

## Build models on top of other models

As a best practice in SQL, you should separate logic that cleans up your data from logic that transforms your data. You have already started doing this in the existing query by using common table expressions (CTEs).

Now you can experiment by separating the logic out into separate models and using the [ref](../reference/dbt-jinja-functions/ref.md) function to build models on top of other models:

![The DAG we want for our dbt project](/img/dbt-dag.png?v=2 "The DAG we want for our dbt project")The DAG we want for our dbt project

1. Create a new SQL file, `models/stg_customers.sql`, with the SQL from the `customers` CTE in our original query.

2. Create a second new SQL file, `models/stg_orders.sql`, with the SQL from the `orders` CTE in our original query.

   models/stg_customers.sql

   ```sql
   select

       id as customer_id,

       first_name,

       last_name



   from jaffle_shop_customers
   ```

   models/stg_orders.sql

   ```sql
   select

       id as order_id,

       user_id as customer_id,

       order_date,

       status



   from jaffle_shop_orders
   ```

3. Edit the SQL in your `models/customers.sql` file as follows:

   models/customers.sql

   ```sql
   with customers as (



       select * from {{ ref('stg_customers') }}



   ),



   orders as (



       select * from {{ ref('stg_orders') }}



   ),



   customer_orders as (



       select

           customer_id,



           min(order_date) as first_order_date,

           max(order_date) as most_recent_order_date,

           count(order_id) as number_of_orders



       from orders



       group by 1



   ),



   final as (



       select

           customers.customer_id,

           customers.first_name,

           customers.last_name,

           customer_orders.first_order_date,

           customer_orders.most_recent_order_date,

           coalesce(customer_orders.number_of_orders, 0) as number_of_orders



       from customers



       left join customer_orders using (customer_id)



   )



   select * from final
   ```

4. Execute `dbt run`.

   This time, when you performed a `dbt run`, separate views/tables were created for `stg_customers`, `stg_orders` and `customers`. dbt inferred the order to run these models. Because `customers` depends on `stg_customers` and `stg_orders`, dbt builds `customers` last. You do not need to explicitly define these dependencies.

#### FAQs

How do I run one model at a time?

To run one model, use the `--select` flag (or `-s` flag), followed by the name of the model:

```shell
$ dbt run --select customers
```

Check out the [model selection syntax documentation](../reference/node-selection/syntax.md) for more operators and examples.

Do ref-able resource names need to be unique?

Within one project: yes! To build dependencies between resources (such as models, seeds, and snapshots), you need to use the `ref` function, and pass in the resource name as an argument. dbt uses that resource name to uniquely resolve the `ref` to a specific resource. As a result, these resource names need to be unique, *even if they are in distinct folders*.

A resource in one project can have the same name as a resource in another project (installed as a dependency). dbt uses the project name to uniquely identify each resource. We call this "namespacing." If you `ref` a resource with a duplicated name, it will resolve to the resource within the same namespace (package or project), or raise an error because of an ambiguous reference. Use [two-argument `ref`](../reference/dbt-jinja-functions/ref.md#ref-project-specific-models) to disambiguate references by specifying the namespace.

Those resource will still need to land in distinct locations in the data warehouse. Read the docs on [custom aliases](../docs/build/custom-aliases.md) and [custom schemas](../docs/build/custom-schemas.md) for details on how to achieve this.

As I create more models, how should I keep my project organized? What should I name my models?

There's no one best way to structure a project! Every organization is unique.

If you're just getting started, check out how we (dbt Labs) [structure our dbt projects](../best-practices/how-we-structure/1-guide-overview.md).

## Add tests to your models

Adding [data tests](../docs/build/data-tests.md) to a project helps validate that your models are working correctly.

To add data tests to your project:

1. Create a new YAML file in the `models` directory, named `models/schema.yml`

2. Add the following contents to the file:

   models/schema.yml

   ```yaml
   version: 2



   models:

     - name: customers

       columns:

         - name: customer_id

           data_tests:

             - unique

             - not_null



     - name: stg_customers

       columns:

         - name: customer_id

           data_tests:

             - unique

             - not_null



     - name: stg_orders

       columns:

         - name: order_id

           data_tests:

             - unique

             - not_null

         - name: status

           data_tests:

             - accepted_values:

                 arguments: # available in v1.10.5 and higher. Older versions can set the <argument_name> as the top-level property.

                   values: ['placed', 'shipped', 'completed', 'return_pending', 'returned']

         - name: customer_id

           data_tests:

             - not_null

             - relationships:

                 arguments:

                   to: ref('stg_customers')

                   field: customer_id
   ```

3. Run `dbt test`, and confirm that all your tests passed.

When you run `dbt test`, dbt iterates through your YAML files, and constructs a query for each test. Each query will return the number of records that fail the test. If this number is 0, then the test is successful.

#### FAQs

What tests are available for me to use in dbt? Can I add my own custom tests?

Out of the box, dbt ships with the following data tests:

* `unique`
* `not_null`
* `accepted_values`
* `relationships` (for example, referential integrity)

You can also write your own [custom generic tests](../docs/build/data-tests.md#generic-data-tests).

Some additional generic tests have been open-sourced in the [dbt-utils package](https://github.com/dbt-labs/dbt-utils#generic-tests). Check out the docs on [packages](../docs/build/packages.md) to learn how to make these tests available in your project.

How do I test one model at a time?

Running tests on one model looks very similar to running a model: use the `--select` flag (or `-s` flag), followed by the name of the model:

```shell
dbt test --select customers
```

Check out the [model selection syntax documentation](../reference/node-selection/syntax.md) for full syntax, and [test selection examples](../reference/node-selection/test-selection-examples.md) in particular.

One of my tests failed, how can I debug it?

To debug a failing test, find the SQL that dbt ran, run it in a query editor, and inspect the rows that failed.

##### dbt v1

If you ran `dbt test` locally with dbt v1:

1. In your terminal, locate the failed test in the `dbt test` output.

2. Find the line that includes `compiled code at` followed by a file path. Generic tests defined in YAML often look like `target/compiled/PROJECT_NAME/models/schema.yml/unique_my_model_id.sql`. Singular tests often look like `target/compiled/PROJECT_NAME/tests/TEST_NAME.sql`.

3. Open that file from your project directory, or print its contents with `cat` and the file path.

4. Copy the SQL from the file.

5. Paste the SQL into your warehouse query tool and run it to see the records that failed.

   The terminal output looks like this:

   ```text
   Failure in test unique_my_model_id (models/schema.yml)

     Got 1 result, configured to fail if != 0



     compiled code at target/compiled/dbt_test_debug/models/schema.yml/unique_my_model_id.sql
   ```

##### Local dbt v2

If you ran `dbt test` or `dbt build` locally with dbt v2:

1. In your terminal, locate the failed test in the command output. dbt v2 reports failures like `Failed test unique_my_model_id (models/schema.yml:8:13)` and lists them under **Test Failures**.

2. To preview the failing rows in the terminal, run `dbt show -s` with the test name:

   ```text
   dbt show -s unique_my_model_id
   ```

3. To inspect or reuse the compiled SQL file, look under `target/compiled/`. Generic tests often land at a path such as `target/compiled/PROJECT_NAME/target/generic_tests/unique_my_model_id.sql`.

4. Open that file, or print it with `cat` and the file path. That file is the inner test query (the rows that failed), not the outer count wrapper.

5. If you prefer a warehouse editor, paste that SQL there and run it.

   The terminal output looks like this:

   ```text
   Failed test  unique_my_model_id (models/schema.yml:8:13)



   ================================ Test Failures =================================

   Test failed (1 failed row(s)): unique_my_model_id
   ```

##### Job runs (dbt v2)

If the test failed during a scheduled or deployed job on the :

1. From the main menu, go to **Orchestration** → **Runs**.
2. Select the failed run from the list. The **Run summary** tab opens.
3. In the run steps list, select the **Invoke dbt** step that ran `dbt test`.
4. Click **Failure** to filter to the failed test.
5. Click the failed test name to expand its log output.
6. Turn on **Debug logs**.
7. If the log output is truncated, click **Download**, then **Download all debug logs**, then search the file for the test name or `select`.
8. Find the compiled test SQL in the log output. dbt often wraps that SQL in an outer `select` that returns a failure count. Copy the inner query (the SQL inside the wrapper), not only the outer count query.
9. Paste the inner SQL into a query editor and run it to see the records that failed.

![Find a failed test in dbt v2 job run logs.](/img/docs/dbt-platform/deployment/debug-failed-test-fusion.png?v=2 "Find a failed test in dbt v2 job run logs.")Find a failed test in dbt v2 job run logs.

For more on job run logs, refer to [Run visibility](../docs/deploy/run-visibility.md).

Jobs on dbt v1

If the job ran on dbt v1, open the **Invoke dbt** step, expand **System logs**, turn on **Debug logs**, and search the log text for the test name or `select`. Those runs do not use the **Failure** resource filter described in this tab. If the log shows a count wrapper around the test SQL, copy the inner query when you want to inspect the failing rows.

##### Studio IDE

If you ran `dbt test` in the Studio IDE:

1. Click the `^` icon next to the command bar to open the **Invocation history** drawer.
2. In the invocation list, select the failed `dbt test` run.
3. Click the **Error** tab to filter to the failed test.
4. Click the failed test name to expand its log output.
5. Turn on **Debug logs**.
6. Find the compiled test SQL in the log output. dbt often wraps that SQL in an outer `select` that returns a failure count. Copy the inner query (the SQL inside the wrapper), not only the outer count query.
7. Create a SQL file in the Studio IDE, paste the inner SQL, and click **Preview** to see the records that failed.

![Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.](/img/docs/dbt-platform/platform-ide/debug-failed-test-ide.png?v=2 "Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.")Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.

Does my test file need to be named \`schema.yml\`?

No! You can name this file whatever you want (including `whatever_you_want.yml`), so long as:

* The file is in your `models/` directory¹
* The file has `.yml` extension

Check out the [docs](../reference/configs-and-properties.md) for more information.

¹If you're declaring properties for seeds, snapshots, or macros, you can also place this file in the related directory — `seeds/`, `snapshots/` and `macros/` respectively.

Why do model and source YAML files always start with \`version: 2\`?

Once upon a time, the structure of these `.yml` files was very different (s/o to anyone who was using dbt back then!). Adding `version: 2` allowed us to make this structure more extensible.

From [dbt v1.5](<https://docs.getdbt.com/docs/dbt-versions/dbt-upgrade/Older versions/upgrading-to-v1.5.md#quick-hits>), the top-level `version:` key is optional in all resource YAML files. If present, only `version: 2` is supported.

Also starting in v1.5, both the [`config-version: 2`](../reference/project-configs/config-version.md) and the top-level `version:` key in the `dbt_project.yml` are optional.

Resource YAML files do not currently require this config. We only support `version: 2` if it's specified. Although we do not expect to update YAML files to `version: 3` soon, having this config will make it easier for us to introduce new structures in the future

What data tests should I add to my project?

We recommend that every model has a data test on a primary key, that is, a column that is `unique` and `not_null`.

We also recommend that you test any assumptions on your source data. For example, if you believe that your payments can only be one of three payment methods, you should test that assumption regularly — a new payment method may introduce logic errors in your SQL.

In advanced dbt projects, we recommend using [sources](../docs/build/sources.md) and running these source data-integrity tests against the sources rather than models.

When should I run my data tests?

You should run your data tests whenever you are writing new code (to ensure you haven't broken any existing models by changing SQL), and whenever you run your transformations in production (to ensure that your assumptions about your source data are still valid).

## Document your models

Adding [documentation](../docs/build/documentation.md) to your project allows you to describe your models in rich detail, and share that information with your team. Here, we're going to add some basic documentation to our project.

Update your `models/schema.yml` file to include some descriptions, such as those below.

models/schema.yml

```yaml
version: 2



models:

  - name: customers

    description: One record per customer

    columns:

      - name: customer_id

        description: Primary key

        data_tests:

          - unique

          - not_null

      - name: first_order_date

        description: NULL when a customer has not yet placed an order.



  - name: stg_customers

    description: This model cleans up customer data

    columns:

      - name: customer_id

        description: Primary key

        data_tests:

          - unique

          - not_null



  - name: stg_orders

    description: This model cleans up order data

    columns:

      - name: order_id

        description: Primary key

        data_tests:

          - unique

          - not_null

      - name: status

        data_tests:

          - accepted_values:

              arguments: # available in v1.10.5 and higher. Older versions can set the <argument_name> as the top-level property.

                values: ['placed', 'shipped', 'completed', 'return_pending', 'returned']

      - name: customer_id

        data_tests:

          - not_null

          - relationships:

              arguments:

                to: ref('stg_customers')

                field: customer_id
```

### View in Catalog

[Catalog](../docs/explore/explore-projects.md) provides powerful tools to interact with your dbt projects, including documentation:

1. Run one of the following commands:

   * `dbt docs generate` if you're on dbt v1
   * `dbt build` if you're on dbt v2

2. Click **Catalog** in the navigation menu to launch Catalog.

3. Catalog reflects **Production** by default. If your account has additional environments (for example, **Staging**), you can select them from the environment dropdown.

![Select an environment in Catalog.](/img/docs/collaborate/dbt-explorer/catalog-nav-dropdown.png?v=2 "Select an environment in Catalog.")Select an environment in Catalog.

4. Select your project from the file tree.
5. Use the search bar or browse the resource list to find the `customers` model.
6. Click the model to view its details, including the descriptions you added.

![View your model's documentation and lineage in Catalog.](/img/docs/collaborate/dbt-explorer/example-model-details.png?v=2 "View your model's documentation and lineage in Catalog.")View your model's documentation and lineage in Catalog.

Catalog displays your model's description, column documentation, data tests, and lineage graph. You can also see which columns are missing documentation and track test coverage across your project.

### View in Studio IDE

You can view docs directly from the IDE if you're on **v1 Latest** or another version of dbt v1. Keep in mind that this is a legacy view and doesn't offer the same level of interactivity as Catalog.

1. In the IDE, run `dbt docs generate`.
2. From the navigation bar, click the **View docs** icon located to the right of the **branch name**.

   ![The View docs icon in the Studio IDE.](/img/docs/collaborate/dbt-explorer/docs-icon.png?v=2 "The View docs icon in the Studio IDE.")The View docs icon in the Studio IDE.
3. From **Projects**, select your project name and expand the folders.
4. Click **models** > **marts** > **customers**.

![View your model's documentation in the legacy docs view.](/img/docs/collaborate/dbt-explorer/legacy-docs-view.png?v=2 "View your model's documentation in the legacy docs view.")View your model's documentation in the legacy docs view.

#### FAQs

How do I write long-form explanations in my descriptions?

If you need more than a sentence to explain a model, you can:

1. Split your description over multiple lines using `>`. Interior line breaks are removed and Markdown can be used. This method is recommended for simple, single-paragraph descriptions:

```yml
models:

  - name: customers

    description: >

      Lorem ipsum **dolor** sit amet, consectetur adipisicing elit, sed do eiusmod

      tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam,

      quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo

      consequat.
```

2. Split your description over multiple lines using `|`. Interior line breaks are maintained and Markdown can be used. This method is recommended for more complex descriptions:

```yml
models:

  - name: customers

    description: |

      ### Lorem ipsum



      * dolor sit amet, consectetur adipisicing elit, sed do eiusmod

      * tempor incididunt ut labore et dolore magna aliqua.
```

3. Use a [docs block](../docs/build/documentation.md#using-docs-blocks) to write the description in a separate Markdown file.

How do I access documentation in dbt Catalog?

If you're using dbt to deploy your project and have a [Starter, Enterprise, or Enterprise+ plan](https://www.getdbt.com/pricing/), you can use Catalog to view your project's [resources](../docs/build/projects.md) (such as models, tests, and metrics) and their lineage to gain a better understanding of its latest production state.

Access Catalog in dbt by clicking the **Catalog** link in the navigation. Read-only users can access the documentation for your project — for license availability by plan, refer to [dbt pricing](https://www.getdbt.com/pricing).

dbt developer plan and dbt v1 users can use [dbt Docs](../docs/explore/build-and-view-your-docs.md#dbt-docs), which generates basic documentation but it doesn't offer the same speed, metadata, or visibility as Catalog.

## Commit your changes

Now that you've built your customer model, you need to commit the changes you made to the project so that the repository has your latest code.

**If you edited directly in the protected primary branch:**

1. Click the **Commit and sync git** button. This action prepares your changes for commit.
2. A modal titled **Commit to a new branch** will appear.
3. In the modal window, name your new branch `add-customers-model`. This branches off from your primary branch with your new changes.
4. Add a commit message, such as "Add customers model, tests, docs" and commit your changes.
5. Click **Merge this branch to main** to add these changes to the main branch on your repo.

**If you created a new branch before editing:**

1. Since you already branched out of the primary protected branch, go to **Version Control** on the left.
2. Click **Commit and sync** to add a message.
3. Add a commit message, such as "Add customers model, tests, docs."
4. Click **Merge this branch to main** to add these changes to the main branch on your repo.

## Deploy dbt

Use dbt's Scheduler to deploy your production jobs confidently and build observability into your processes. You'll learn to create a deployment environment and run a job in the following steps.

### Create a deployment environment

1. From the main menu, go to **Orchestration** > **Environments**.
2. Click **Create environment**.
3. In the **Name** field, write the name of your deployment environment. For example, "Production."
4. The **dbt version** will default to the latest available. We recommend all new projects run on the latest version of dbt.
5. Under **Deployment connection**, enter the name of the dataset you want to use as the target, such as "Analytics". This will allow dbt to build and work with that dataset. For some data warehouses, the target dataset may be referred to as a "schema".
6. Click **Save**.

### Create and run a job

Jobs are a set of dbt commands that you want to run on a schedule. For example, `dbt build`.

As the `jaffle_shop` business gains more customers, and those customers create more orders, you will see more records added to your source data. Because you materialized the `customers` model as a table, you'll need to periodically rebuild your table to ensure that the data stays up-to-date. This update will happen when you run a job.

1. After creating your deployment environment, you should be directed to the page for a new environment. If not, select **Orchestration** from the main menu, then click **Jobs**.
2. Click **Create job** > **Deploy job**.
3. Provide a job name (for example, "Production run") and select the environment you just created.
4. Scroll down to the **Execution settings** section.
5. Under **Commands**, add this command as part of your job if you don't see it:
   * `dbt build`
6. (Applies to dbt v1.99 and earlier) Select the **Generate docs on run** option to automatically [generate updated project docs](../docs/explore/build-and-view-your-docs.md) each time your job runs.
7. For this exercise, do *not* set a schedule for your project to run — while your organization's project should run regularly, there's no need to run this example project on a schedule. Scheduling a job is sometimes referred to as *deploying a project*.
8. Click **Save**, then click **Run now** to run your job.
9. Click the run and watch its progress under **Run summary**.
10. Once the run is complete, (Applies to dbt v1.99 and earlier) click **View Documentation** to see the docs for your project.

Congratulations 🎉! You've just deployed your first dbt project!

#### FAQs

What happens if one of my runs fails?

If you're using dbt, we recommend setting up email and Slack notifications (`Account Settings > Notifications`) for any failed runs. Then, debug these runs the same way you would debug any runs in development.

Connect your AI to this project

Now that your project is up and running, connect to your AI tool (like Claude or ChatGPT) through the [dbt MCP server](../docs/dbt-ai/about-mcp.md?section=qs-connect-ai), so you can ask questions about your models in plain language. Descriptions, tests, and semantic models make its answers even better.

## Learn more

Get hands on with learn.getdbt.com

[![](/img/icons/pencil-paper.svg)](https://learn.getdbt.com/courses/dbt-cloud-and-databricks-for-admins)

[Course](https://learn.getdbt.com/courses/dbt-cloud-and-databricks-for-admins)

### [dbt and Databricks for Admins](https://learn.getdbt.com/courses/dbt-cloud-and-databricks-for-admins)

[Set up Databricks, dbt, and GitHub, and add new developers to dbt projects.](https://learn.getdbt.com/courses/dbt-cloud-and-databricks-for-admins)
