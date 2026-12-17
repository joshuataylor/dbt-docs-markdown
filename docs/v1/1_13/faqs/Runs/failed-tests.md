# One of my tests failed, how can I debug it?

To debug a failing test, find the SQL that dbt ran, run it in a query editor, and inspect the rows that failed.

## dbt v1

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

## Local dbt v2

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

## Job runs (dbt v2)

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

For more on job run logs, refer to [Run visibility](../../docs/deploy/run-visibility.md).

Jobs on dbt v1

If the job ran on dbt v1, open the **Invoke dbt** step, expand **System logs**, turn on **Debug logs**, and search the log text for the test name or `select`. Those runs do not use the **Failure** resource filter described in this tab. If the log shows a count wrapper around the test SQL, copy the inner query when you want to inspect the failing rows.

## Studio IDE

If you ran `dbt test` in the Studio IDE:

1. Click the `^` icon next to the command bar to open the **Invocation history** drawer.
2. In the invocation list, select the failed `dbt test` run.
3. Click the **Error** tab to filter to the failed test.
4. Click the failed test name to expand its log output.
5. Turn on **Debug logs**.
6. Find the compiled test SQL in the log output. dbt often wraps that SQL in an outer `select` that returns a failure count. Copy the inner query (the SQL inside the wrapper), not only the outer count query.
7. Create a SQL file in the Studio IDE, paste the inner SQL, and click **Preview** to see the records that failed.

![Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.](/img/docs/dbt-platform/platform-ide/debug-failed-test-ide.png?v=2 "Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.")Find compiled test SQL in the Studio IDE invocation history with Debug logs enabled.
