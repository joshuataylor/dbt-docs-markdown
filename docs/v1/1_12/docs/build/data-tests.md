# Add data tests to your DAG

Tip

Use [dbt Wizard](../platform/wizard-overview.md) to generate data tests in the dbt platform or locally in the CLI.

## Related reference docs

* [Test command](../../reference/commands/test.md)
* [Data test properties](../../reference/resource-properties/data-tests.md)
* [Data test configurations](../../reference/data-test-configs.md)
* [Test selection examples](../../reference/node-selection/test-selection-examples.md)
* [Batch tests](../../reference/global-configs/batch-tests.md)

important

Tests are now called data tests to disambiguate from [unit tests](./unit-tests.md). The YAML key `tests:` is still supported as an alias for `data_tests:`. Refer to [New `data_tests:` syntax](#new-data_tests-syntax) for more information.

## Overview

Data tests are assertions you make about your models and other resources in your dbt project (for example, sources, seeds, and snapshots). When you run `dbt test`, dbt will tell you if each test in your project passes or fails.

You can use data tests to improve the integrity of the SQL in each model by making assertions about the results generated. Out of the box, you can test whether a specified column in a model only contains non-null values, unique values, or values that have a corresponding value in another model (for example, a `customer_id` for an `order` corresponds to an `id` in the `customers` model), and values from a specified list. You can extend data tests to suit business logic specific to your organization – any assertion that you can make about your model in the form of a select query can be turned into a data test.

Data tests return a set of failing records. Generic data tests (also known as schema tests) are defined using `test` blocks.

Like almost everything in dbt, data tests are SQL queries. In particular, they are `select` statements that seek to grab "failing" records, ones that disprove your assertion. If you assert that a column is unique in a model, the test query selects for duplicates; if you assert that a column is never null, the test seeks nulls. If the data test returns zero failing rows, it passes, and your assertion has been validated.

There are two ways of defining data tests in dbt:

* A **singular** data test, in its simplest form, is when you write a SQL query that returns failing rows, you can save that query in a `.sql` file within your [test directory](../../reference/project-configs/test-paths.md). It's now a data test, and it will be executed by the `dbt test` command.
* A **generic** data test is a parameterized query that accepts arguments. The test query is defined in a special `test` block (like a [macro](./jinja-macros.md)). Once defined, you can reference the generic test by name throughout your `.yml` files—define it on models, columns, sources, snapshots, and seeds. dbt ships with four generic data tests built in, and we think you should use them!

Defining data tests is a great way to confirm that your outputs and inputs are as expected, and helps prevent regressions when your code changes. Because you can use them over and over again, making similar assertions with minor variations, generic data tests tend to be much more common—they should make up the bulk of your dbt data testing suite. That said, both ways of defining data tests have their time and place.

Creating your first data tests

If you're new to dbt, we recommend that you check out our [online dbt Fundamentals course](https://learn.getdbt.com/learn/course/dbt-fundamentals/data-tests-30min/building-tests?page=1) or [quickstart guide](https://docs.getdbt.com/guides) to build your first dbt project with models and tests.

## Singular data tests

The simplest way to define a data test is by writing the exact SQL that will return failing records. We call these "singular" data tests, because they're one-off assertions usable for a single purpose.

These tests are defined in `.sql` files, typically in your `tests` directory (as defined by your `test-paths` config). **Note:** The `tests/` directory (`test-paths`) is reserved for singular and generic data tests (SQL). Unit test YAML definitions must live under your project’s `model-paths` (for example, in the `models/` directory), not in `tests/`. You can use Jinja (including `ref` and `source`) in the test definition, just like you can when creating models. Each `.sql` file contains one `select` statement, and it defines one data test:

tests/assert_total_payment_amount_is_positive.sql

```sql
-- Refunds have a negative amount, so the total amount should always be >= 0.

-- Therefore return records where total_amount < 0 to make the test fail.

select

    order_id,

    sum(amount) as total_amount

from {{ ref('fct_payments') }}

group by 1

having total_amount < 0
```

The test name is the file name: `assert_total_payment_amount_is_positive`.

Note:

* Omit semicolons (;) at the end of the SQL statement in your singular test files, as they can cause your data test to fail.
* Singular data tests placed in the tests directory are automatically executed when running `dbt test`. Don't reference singular tests in `model_name.yml`, as they are not treated as generic tests or macros, and doing so will result in an error.

To add a description to a singular data test in your project, add a `.yml` file to your `tests` directory, for example, `tests/schema.yml` with the following content:

tests/schema.yml

```yaml
data_tests:

  - name: assert_total_payment_amount_is_positive

    description: >

      Refunds have a negative amount, so the total amount should always be >= 0.

      Therefore return records where total amount < 0 to make the test fail.
```

Singular data tests are so easy that you may find yourself writing the same basic structure repeatedly, only changing the name of a column or model. By that point, the test isn't so singular! In that case, we recommend generic data tests.

## Generic data tests

Certain data tests are generic: they can be reused over and over again. A generic data test is defined in a `test` block, which contains a parameterized query and accepts arguments. It might look like:

```sql
{% test not_null(model, column_name) %}



    select *

    from {{ model }}

    where {{ column_name }} is null



{% endtest %}
```

You'll notice that there are two arguments, `model` and `column_name`, which are then templated into the query. This is what makes the data test "generic": it can be defined on as many columns as you like, across as many models as you like, and dbt will pass the values of `model` and `column_name` accordingly. Once that generic test has been defined, it can be added as a *property* on any existing model (or source, seed, or snapshot). These properties are added in `.yml` files in the same directory as your resource.

info

If this is your first time working with adding properties to a resource, check out the docs on [declaring properties](../../reference/configs-and-properties.md).

Out of the box, dbt ships with four generic data tests already defined: `unique`, `not_null`, `accepted_values`, and `relationships`. Here's a full example using those tests on an `orders` model:

```yaml


models:

  - name: orders

    columns:

      - name: order_id

        data_tests:

          - unique

          - not_null

      - name: status

        data_tests:

          - accepted_values:

              arguments: # available in v1.10.5 and higher. Older versions can set the <argument_name> as the top-level property.

                values: ['placed', 'shipped', 'completed', 'returned']

      - name: customer_id

        data_tests:

          - relationships:

              arguments:

                to: ref('customers')

                field: id
```

In plain English, these data tests translate to:

* `unique`: the `order_id` column in the `orders` model should be unique
* `not_null`: the `order_id` column in the `orders` model should not contain null values
* `accepted_values`: the `status` column in the `orders` model should be one of `'placed'`, `'shipped'`, `'completed'`, or `'returned'`
* `relationships`: each `customer_id` in the `orders` model exists as an `id` in the `customers` table (also known as referential integrity)

Behind the scenes, dbt constructs a `select` query for each data test, using the parameterized query from the generic test block. These queries return the rows where your assertion is *not* true; if the test returns zero rows, your assertion passes.

You can find more information about these data tests, and additional configurations (including [`severity`](../../reference/resource-configs/severity.md) and [`tags`](../../reference/resource-configs/tags.md)) in the [reference section](../../reference/resource-properties/data-tests.md). You can also add descriptions to the Jinja macro that provides the core logic of a generic data test. Refer to the [Add description to generic data test logic](../../best-practices/writing-custom-generic-tests.md#add-description-to-generic-data-test-logic) for more information.

### More generic data tests

Those four tests are enough to get you started. You'll quickly find you want to use a wider variety of data tests — a good thing! You can also install generic data tests from a package, or write your own, to use (and reuse) across your dbt project. Check out the [guide on custom generic data tests](../../best-practices/writing-custom-generic-tests.md) for more information.

info

There are generic data tests defined in some open-source packages, such as [dbt-utils](https://hub.getdbt.com/dbt-labs/dbt_utils/latest/) and [dbt-expectations](https://hub.getdbt.com/calogica/dbt_expectations/latest/) — skip ahead to the docs on [packages](./packages.md) to learn more!

### Example

To add a generic (or "schema") data test to your project:

1. Add a `.yml` file to your `models` directory, for example, `models/schema.yml`, with the following content (you may need to adjust the `name:` values for an existing model)

models/schema.yml

```yaml


models:

  - name: orders

    columns:

      - name: order_id

        data_tests:

          - unique

          - not_null
```

2. Run the [`dbt test` command](../../reference/commands/test.md):

```text
$ dbt test



Found 3 models, 2 tests, 0 snapshots, 0 analyses, 130 macros, 0 operations, 0 seed files, 0 sources



17:31:05 | Concurrency: 1 threads (target='learn')

17:31:05 |

17:31:05 | 1 of 2 START test not_null_order_order_id..................... [RUN]

17:31:06 | 1 of 2 PASS not_null_order_order_id........................... [PASS in 0.99s]

17:31:06 | 2 of 2 START test unique_order_order_id....................... [RUN]

17:31:07 | 2 of 2 PASS unique_order_order_id............................. [PASS in 0.79s]

17:31:07 |

17:31:07 | Finished running 2 tests in 7.17s.



Completed successfully



Done. PASS=2 WARN=0 ERROR=0 SKIP=0 TOTAL=2
```

3. To review the SQL dbt ran for each test:

   * **Studio IDE:**

     1. After `dbt test` completes, click the `^` icon next to the command bar to open **Invocation history**.
     2. Select your `dbt test` command, then select the test by name (for example, `unique_order_order_id`).
     3. Turn on **Debug logs**. The compiled SQL appears in the log output below the test name.

   * **Job runs:**

     1. From the main menu, go to **Orchestration** → **Runs** and open the run.
     2. Select the **Invoke dbt** step and turn on **Debug logs**. On jobs, you can also use the **Failure** filter.

   * **dbt v1:** Open the `target/compiled` directory in your project folder.

     * Generic tests defined in YAML often land at a path such as `target/compiled/PROJECT_NAME/models/YAML_FILE/TEST_NAME.sql`.
     * Singular tests often land under `target/compiled/PROJECT_NAME/tests/`.
     * If dbt reported an error, the terminal output also includes a `compiled code at` line with the file path.

   For data tests, dbt often wraps the compiled SQL in an outer `select` that returns a failure count. To inspect the failing rows, copy the inner query. If a test failed, refer to [Debug failed tests](../../faqs/Runs/failed-tests.md). For more on reviewing SQL, refer to [Reviewing SQL that dbt runs](../../faqs/Runs/checking-logs.md).

**Unique test**

#### Compiled SQL

```sql
select *

from (



    select

        order_id



    from analytics.orders

    where order_id is not null

    group by order_id

    having count(*) > 1



) validation_errors
```

#### Templated SQL

```sql
select *

from (



    select

        {{ column_name }}



    from {{ model }}

    where {{ column_name }} is not null

    group by {{ column_name }}

    having count(*) > 1



) validation_errors
```

**Not null test**

##### Compiled SQL

```sql
select *

from analytics.orders

where order_id is null
```

##### Templated SQL

```sql
select *

from {{ model }}

where {{ column_name }} is null
```

## Running only data tests

To run data tests while excluding unit tests, use the `test_type` selector — this works across all engines (dbt v1 and dbt v2):

```bash
dbt test --select "test_type:data"
```

In dbt (v1.9+), you can also use `dbt test --resource-type test`. For more options, refer to [test selection examples](../../reference/node-selection/test-selection-examples.md).

## Batch your data tests

In dbt v2, you can reduce the number of queries dbt issues for tests by enabling [batch tests](../../reference/global-configs/batch-tests.md). Batching groups `unique` and `not_null` tests that are attached to the same model into one query per test type, and each test still reports its own pass or fail result.

## Storing data test failures

Normally, a data test query will calculate failures as part of its execution. If you set the optional `--store-failures` flag, the [`store_failures`](../../reference/resource-configs/store_failures.md), or the [`store_failures_as`](../../reference/resource-configs/store_failures_as.md) configs, dbt will first save the results of a test query to a table in the database, and then query that table to calculate the number of failures.

This workflow allows you to query and examine failing records much more quickly in development:

![Store test failures in the database for faster development-time debugging.](/img/docs/building-a-dbt-project/test-store-failures.gif?v=2 "Store test failures in the database for faster development-time debugging.")Store test failures in the database for faster development-time debugging.

Note that, if you choose to store data test failures:

* Test result tables are created in a schema suffixed or named `dbt_test__audit`, by default. It is possible to change this value by setting a `schema` config. (For more details on schema naming, see [using custom schemas](./custom-schemas.md).)
* A test's results will always **replace** previous failures for the same test.

## New `data_tests:` syntax

Data tests were historically called "tests" in dbt as the only form of testing available. With the introduction of unit tests, the key was renamed from `tests:` to `data_tests:`.

dbt still supports `tests:` in your YAML configuration files for backward-compatibility purposes, and you might see it used throughout our documentation. However, you can't have a `tests` and a `data_tests` key associated with the same resource (for example, a single model) at the same time.

models/schema.yml

```yaml
models:

  - name: orders

    columns:

      - name: order_id

        data_tests:

          - unique

          - not_null
```

dbt_project.yml

```yaml
data_tests:

  +store_failures: true
```

## Tests with and without `arguments`

Some generic data tests need only the test name. Others need extra inputs, which you nest under an `arguments` property (available in v1.10.5 and higher). In v2, nesting test inputs under `arguments` is required. You will get a validation error if you set test inputs as top-level properties next to the test name.

### Without `arguments`

Tests like `unique` and `not_null` don't need extra inputs. For example, `unique` asserts that a column has no duplicate values, and `not_null` asserts that a column has no nulls. dbt already knows the model and column from the YAML context, so you can list the test by name:

models/schema.yml

```yaml
models:

  - name: orders

    columns:

      - name: order_id

        data_tests:

          - unique

          - not_null
```

### With `arguments`

Tests like `accepted_values` and `relationships` need extra inputs for the test macro. For example, `accepted_values` asserts that a column's values are in a supplied list, and `relationships` asserts that each value exists in another model (referential integrity). Nest those inputs under `arguments:`:

models/schema.yml

```yaml
models:

  - name: orders

    columns:

      - name: status

        data_tests:

          - accepted_values:

              arguments: # available in v1.10.5 and higher. 

                values: ['placed', 'shipped', 'completed', 'returned']

      - name: customer_id

        data_tests:

          - relationships:

              arguments:

                to: ref('customers')

                field: id
```

Use `arguments:` for inputs to the test macro (for example, `values`, `to`, and `field`). Use [`config`](../../reference/data-test-configs.md) for framework options such as `severity`, `where`, and `store_failures`.

If you previously set test inputs as top-level properties next to the test name, nest them under `arguments:` instead. For details, refer to [`require_generic_test_arguments_property`](../../reference/global-configs/behavior-flags/require_generic_test_arguments_property.md) and [MissingArgumentsPropertyInGenericTestDeprecation](../../reference/deprecations.md#missingargumentspropertyingenerictestdeprecation).

## Add context to failing rows

Data tests return one row for each failure. The columns in your test's SQL select statement are the columns you see when you debug failures, including when you [store test failures](#storing-data-test-failures).

Built-in tests often return only the failing value. To include more context per failing row, write a [singular data test](#singular-data-tests) (or a [custom generic data test](../../best-practices/writing-custom-generic-tests.md)) that selects the extra columns you want. Building on the `accepted_values` test above, here's a singular test that also captures `customer_id` for context.

tests/assert_unexpected_order_status.sql

```sql
select

    order_id,

    status,

    customer_id

from {{ ref('orders') }}

where status not in ('placed', 'shipped', 'completed', 'returned')
```

When you run `dbt test --store-failures` (or set the [`store_failures`](../../reference/resource-configs/store_failures.md) config), dbt saves those rows so you can query them and inspect every selected column.

## FAQs

What data tests are available for me to use in dbt?

Out of the box, dbt ships with the following data tests:

* `unique`
* `not_null`
* `accepted_values`
* `relationships` (for example, referential integrity)

You can also write your own [custom generic tests](./data-tests.md#generic-data-tests).

Some additional generic tests have been open-sourced in the [dbt-utils package](https://github.com/dbt-labs/dbt-utils#generic-tests). Check out the docs on [packages](./packages.md) to learn how to make these tests available in your project.

How do I test one model at a time?

Running tests on one model looks very similar to running a model: use the `--select` flag (or `-s` flag), followed by the name of the model:

```shell
dbt test --select customers
```

Check out the [model selection syntax documentation](../../reference/node-selection/syntax.md) for full syntax, and [test selection examples](../../reference/node-selection/test-selection-examples.md) in particular.

One of my tests failed, how can I debug it?

To debug a failing test, find the SQL that dbt ran, run it in a query editor, and inspect the rows that failed.

### dbt v1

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

### Local dbt v2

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

### Job runs (dbt v2)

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

For more on job run logs, refer to [Run visibility](../deploy/run-visibility.md).

Jobs on dbt v1

If the job ran on dbt v1, open the **Invoke dbt** step, expand **System logs**, turn on **Debug logs**, and search the log text for the test name or `select`. Those runs do not use the **Failure** resource filter described in this tab. If the log shows a count wrapper around the test SQL, copy the inner query when you want to inspect the failing rows.

### Studio IDE

If you ran `dbt test` in the Studio IDE:

1. Click the `^` icon next to the command bar to open the **Invocation history** drawer.
2. In the invocation list, select the failed `dbt test` run.
3. Click the **Error** tab to filter to the failed test.
4. Click the failed test name to expand its log output.
5. Turn on **Debug logs**.
6. Find the compiled test SQL in the log output. dbt often wraps that SQL in an outer `select` that returns a failure count. Copy the inner query (the SQL inside the wrapper), not only the outer count query.
7. Create a SQL file in the Studio IDE, paste the inner SQL, and click **Preview** to see the records that failed.

![Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.](/img/docs/dbt-platform/platform-ide/debug-failed-test-ide.png?v=2 "Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.")Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.

What data tests should I add to my project?

We recommend that every model has a data test on a primary key, that is, a column that is `unique` and `not_null`.

We also recommend that you test any assumptions on your source data. For example, if you believe that your payments can only be one of three payment methods, you should test that assumption regularly — a new payment method may introduce logic errors in your SQL.

In advanced dbt projects, we recommend using [sources](./sources.md) and running these source data-integrity tests against the sources rather than models.

When should I run my data tests?

You should run your data tests whenever you are writing new code (to ensure you haven't broken any existing models by changing SQL), and whenever you run your transformations in production (to ensure that your assumptions about your source data are still valid).

Can I store my data tests in a directory other than the \`tests\` directory in my project?

By default, dbt expects your singular data test files to be located in the `tests` subdirectory of your project, and generic data test definitions to be located in `tests/generic` or `macros`.

To change this, update the [test-paths](../../reference/project-configs/test-paths.md) configuration in your `dbt_project.yml` file, like so:

dbt_project.yml

```yml
test-paths: ["my_cool_tests"]
```

Then, you can define generic data tests in `my_cool_tests/generic/`, and singular data tests everywhere else in `my_cool_tests/`.

How do I run data tests on just my sources?

To run data tests on all sources, use the following command:

```shell
  dbt test --select "source:*"
```

(You can also use the `-s` shorthand here instead of `--select`)

To run data tests on one source (and all of its tables):

```shell
$ dbt test --select source:jaffle_shop
```

And, to run data tests on one source table only:

```shell
$ dbt test --select source:jaffle_shop.orders
```

Can I set test failure thresholds?

You can use the `error_if` and `warn_if` configs to set custom failure thresholds in your tests. For more details, see [reference](../../reference/resource-configs/severity.md) for more information.

You can also try the following solutions:

* Setting the [severity](../../reference/resource-configs/severity.md) to `warn` or `error`
* Writing a [custom generic test](../../best-practices/writing-custom-generic-tests.md) that accepts a threshold argument ([example](https://discourse.getdbt.com/t/creating-an-error-threshold-for-schema-tests/966))

Can I test the uniqueness of two columns?

Yes, there's a few different options for testing the uniqueness of two columns.

Consider an orders table that contains records from multiple countries, and the combination of ID and country code is unique:

| order_id | country_code |
| -------- | ------------ |
| 1        | AU           |
| 2        | AU           |
| ...      | ...          |
| 1        | US           |
| 2        | US           |
| ...      | ...          |

Here are some approaches:

#### 1. Create a unique key in the model and test that

models/orders.sql

```sql


select

  country_code || '-' || order_id as surrogate_key,

  ...
```

models/orders.yml

```yml
models:

  - name: orders

    columns:

      - name: surrogate_key

        data_tests:

          - unique
```

#### 2. Test an expression

models/orders.yml

```yml
models:

  - name: orders

    data_tests:

      - unique:

          arguments: # available in v1.10.5 and higher. Older versions can set the <argument_name> as the top-level property.

            column_name: "(country_code || '-' || order_id)"
```

#### 3. Use the `dbt_utils.unique_combination_of_columns` test

This is especially useful for large datasets since it is more performant. Check out the docs on [packages](./packages.md) for more information.

models/orders.yml

```yml
models:

  - name: orders

    data_tests:

      - dbt_utils.unique_combination_of_columns:

          arguments: # available in v1.10.5 and higher. Older versions can set the <argument_name> as the top-level property.

            combination_of_columns:

              - country_code

              - order_id
```
