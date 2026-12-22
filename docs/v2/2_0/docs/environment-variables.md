# Environment variables

Environment variables let you change how a dbt project behaves depending on where it runs, without changing the project code. Use them to keep credentials and other secrets out of your code, and to switch values such as a database, schema, or warehouse between development, staging, and production.

You set an environment variable outside your project, then read it in your project code with the [`env_var`](../reference/dbt-jinja-functions/env_var.md) Jinja function. For example, `{{ env_var('DBT_KEY', 'OPTIONAL_DEFAULT') }}` returns the value of `DBT_KEY`, or the optional default if the variable isn't set. If you don't supply a default and the variable isn't set, dbt raises an error: (Applies to dbt v2.0 and later) `'env_var': environment variable 'KEY' not found`.

You can use environment variables in both the dbt platform and local development:

* **[dbt platform](#env-vars-in-dbt-platform):** Set values at the project, environment, or job level, or set a personal override that applies only to your own work in the Studio IDE.
* **[Local development](#local-environment-variables):** Set values in your shell or in a `.env` file, which works with the dbt CLI and the dbt VS Code extension. Loading a `.env` file requires dbt v2 or v1.12 or later.

## Environment variables in the dbt platform

Environment variables in the dbt platform must start with `DBT_`. The dbt platform UI converts keys to uppercase, and the API rejects lowercase keys, so reference the uppercase key in `env_var()`.

Two prefixes add behavior on top of the `DBT_` requirement:

* `DBT_ENV_SECRET_`: Marks the variable as a secret. Refer to [Handling secrets](#handling-secrets).
* `DBT_ENV_CUSTOM_ENV_`: dbt strips the prefix and records the variable in the `env` section of the `metadata` in your artifacts.

### dbt platform order of precedence

You can set an environment variable's value in several places in the dbt platform. When a variable is set in more than one place, dbt uses the first match it finds in this list:

1. The job level (job override) or the Studio IDE level for an individual developer (personal override) *(highest precedence)*
2. The environment level
3. The project-wide default value
4. The optional default argument you supply to the `env_var` Jinja function in code *(lowest precedence)*

### Setting environment variables

To set environment variables at the project and environment level, click **Orchestration** in the left-side menu, then select **Environments**. Click **Environment variables** to add and update your environment variables.

![Environment variables tab](</img/docs/dbt-platform/using-dbt-platform/Environment Variables/navigate-to-env-vars.png?v=2> "Environment variables tab")Environment variables tab

The **Project default** column is where you set a value that persists across your whole project, regardless of where the code runs. Set this value when you want to supply a catch-all default or add a project-wide token or secret.

To the right of the **Project default** column, you can see all your environments. Values set at the environment level take priority over the project default. Use this to give a variable a different value in staging than in production, for example.

![Setting project level and environment level values](</img/docs/dbt-platform/using-dbt-platform/Environment Variables/project-environment-view.png?v=2> "Setting project level and environment level values")Setting project level and environment level values

### Overriding environment variables at the job level

If multiple jobs run in the same environment, you can give an environment variable a different value for each job.

When you set up or edit a job, a section lets you override environment variable values defined at the environment or project level.

![Navigating to environment variables job override settings](</img/docs/dbt-platform/using-dbt-platform/Environment Variables/job-override.gif?v=2> "Navigating to environment variables job override settings")Navigating to environment variables job override settings

Every job runs in a specific deployment environment. By default, a job inherits the values set at the environment level (or the highest precedence level set) for the environment it runs in. To set a different value for a job, edit the value to override it. Job overrides apply to every job type.

![Setting a job override value](</img/docs/dbt-platform/using-dbt-platform/Environment Variables/job-override.png?v=2> "Setting a job override value")Setting a job override value

### Overriding environment variables at the personal level

You can set a personal override for an environment variable when you develop in the Studio IDE. By default, dbt uses the environment variable values set in the project's development environment. To see and override these values:

1. Click your account name in the left side menu and select **Account settings**.
2. Under the **Your profile** section, click **Credentials** and then select your project.
3. Scroll to the **Environment variables** section and click **Edit** to make the necessary changes.

To supply an override, edit the value and specify a different one. The Studio IDE respects these values in both the Results and Compiled SQL tabs.

![Setting a personal override value](</img/docs/dbt-platform/using-dbt-platform/Environment Variables/personal-override.png?v=2> "Setting a personal override value")Setting a personal override value

Appropriate coverage

If you don't set a project default value for every environment variable, dbt might not know how to interpret a variable in every context. In that case, dbt raises the missing-variable error described earlier on this page.

If you change the value of an environment variable mid-session in the Studio IDE, you might need to refresh the Studio IDE for the change to take effect. To refresh the Studio IDE, click the status indicator at the bottom right corner (for example, **Parsed** or **Error**). In the modal that opens, select **Restart Studio**. This loads your environment variable values into your development environment.

![Refreshing IDE mid-session](</img/docs/dbt-platform/using-dbt-platform/Environment Variables/refresh-ide.png?v=2> "Refreshing IDE mid-session")Refreshing IDE mid-session

## Environment variables in local development

Add `.env` to your `.gitignore` file

Add `.env` to your `.gitignore` file to prevent sensitive credentials from being committed to version control. In dbt v2 and v1.12 or later, the `dbt init` command includes `.env` in the generated `.gitignore` file. Earlier versions of v1 don't.

dbt v2 and v1.12 or later automatically load environment variables from a `.env` file. This helps you manage credentials and settings without hardcoding them in your `profiles.yml` or exposing them in your shell history. Earlier versions of v1 don't load `.env` files, so set variables in your shell profile (such as `~/.zshrc` or `~/.bashrc`) instead. The dbt VS Code extension has its own settings for environment variables and reads `.env` files differently from the CLI. Refer to [VS Code extension behavior](#vs-code-extension-behavior).

### Using a `.env` file

1. Create a `.env` file in your current working directory (the folder you `cd` into and run dbt commands from in your terminal), typically at the root of your dbt project:

   ```env
   DBT_MY_DATABASE=my_database

   DBT_MY_SCHEMA=my_schema

   DBT_SECRET_KEY=my_secret_value
   ```

2. Reference these variables in your `profiles.yml` using the [`env_var` Jinja function](../reference/dbt-jinja-functions/env_var.md):

   ```yaml
   my_profile:

     target: dev

     outputs:

       dev:

         type: snowflake

         account: my_account

         database: "{{ env_var('DBT_MY_DATABASE') }}"

         schema: "{{ env_var('DBT_MY_SCHEMA') }}"
   ```

3. Run dbt commands as usual. dbt automatically loads the variables from the `.env` file. For example, running `dbt debug` shows your connection using the values from `.env`:

   ```shell
   dbt debug

   ...

   Debugging connection:

   "authenticator": "my_authenticator",

   "account": "my_account",

   "user": "my_user",

   "database": "my_database",        # Loaded from DBT_MY_DATABASE in .env

   "schema": "my_schema",            # Loaded from DBT_MY_SCHEMA in .env
   ```

(Applies to dbt v2.0 and later)

`dbt` or `dbtf`?

Use the `dbt` command. If you have another dbt command-line tool installed, for example while you're moving from dbt v1 to dbt v2, `dbt` runs whichever one comes first in your `PATH`. The `dbtf` alias, which the [installation script](./local/install-dbt.md) adds to your shell profile, always runs dbt v2.

### Placing a `.env` file

Place your `.env` file in the project root and run dbt commands from that location.

* dbt v2 loads the file *only* from your current working directory and never searches parent directories. If you run commands from a different directory, dbt doesn't find a `.env` file in your project root.
* v1.12 and later search for the file starting in your current working directory and then walk up through its parent directories.

The `--project-dir` flag and the `DBT_PROJECT_DIR` and `DBT_ENGINE_PROJECT_DIR` environment variables don't change where dbt looks for `.env`. dbt v2 loads `.env` before it parses CLI options, so a `.env` file can itself set `DBT_PROJECT_DIR` or `DBT_ENGINE_PROJECT_DIR`. From v1.11, `DBT_ENGINE_PROJECT_DIR` is the preferred name, and `DBT_PROJECT_DIR` still works.

### Local order of precedence

When a variable is set in more than one place, the dbt CLI uses the first match in this list:

1. **Shell environment:** Variables set directly in your shell (for example, `export DBT_MY_VAR=value`)
2. **`.env` file:** Variables defined in the `.env` file

In the CLI, variables set in your shell always override values from the `.env` file. The dbt VS Code extension uses a different order.

### File syntax

dbt v1 and v2 handle the following cases differently:

| Behavior           | dbt v2                                                                                 | v1.12 or later                                                                      |
| ------------------ | -------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| Duplicate keys     | The first definition wins.                                                             | The last definition wins.                                                           |
| Syntax errors      | dbt silently stops reading the file at the error, so variables after it aren't loaded. | dbt logs a warning that it couldn't parse the line and keeps loading later lines.   |
| Variable expansion | Expands `$VAR` and `${VAR}`, but not inside single quotes.                             | Expands only `${VAR}`, including inside single quotes. A bare `$VAR` stays literal. |

If a variable isn't loading as expected, check the lines above it in the `.env` file for typos.

### VS Code extension behavior

When a variable is set in more than one place, dbt VS Code uses the first match in this list:

1. The `dbt.environmentVariables` VS Code setting
2. `.env` file in your project folder
3. Shell environment (`process.env`)

Unlike the CLI, values from the `.env` file or the `dbt.environmentVariables` setting override variables set in your shell. For more details, refer to [Configure your local environment](./configure-dbt-extension.md#set-environment-variables-locally).

(Applies to dbt v1.12 and later)

### .env files in the Studio IDE

The Studio IDE doesn't load your project's `.env` file when you compile or preview, so a variable set only in `.env` has no value there. The Studio IDE uploads only an allowlist of project files, which normally doesn't include a `.env` file at your project root. There are two exceptions: dbt uploads the whole project, including `.env`, if any path configuration in your project contains Jinja, and it also uploads a `.env` file inside a model or macro directory.

## Troubleshooting environment variable changes

dbt detects changes to environment variables used in models, macros, and `dbt_project.yml`. Changes to variables used in some `profiles.yml` credential fields might not invalidate partial parsing. If your project isn't compiling to the values you set, delete the `target/partial_parse.msgpack` file in your dbt project to force dbt to recompile the whole project.

## Handling secrets

In local development, keep secrets in your shell or in a `.env` file that you exclude from version control. In the dbt platform, use the `DBT_ENV_SECRET_` prefix.

dbt platform encrypts the values of all custom environment variables at rest using an encryption key (for example, AWS KMS when your deployment is hosted on AWS). For values that are secret or otherwise sensitive, prefix the key with `DBT_ENV_SECRET_` for additional protection:

* The UI and API mask the value.
* dbt scrubs the value from logs and error messages. In dbt v2, the value appears as `*****` everywhere.
* dbt never records the value in artifacts.
* You can only use the variable in `profiles.yml` and `packages.yml`. Using it in any other context returns an error. Refer to [`env_var`](../reference/dbt-jinja-functions/env_var.md) for details.

Decryption is restricted to specific flows where the value is required, such as when a job runs.

![DBT_ENV_SECRET prefix obfuscation](</img/docs/dbt-platform/using-dbt-platform/Environment Variables/DBT_ENV_SECRET.png?v=2> "DBT_ENV_SECRET prefix obfuscation")DBT_ENV_SECRET prefix obfuscation

note

You can store a [git token for repo cloning](#clone-private-packages) in an environment variable. For good security hygiene, give the token read-only permissions and consider using a machine account or a service user's personal access token (PAT) with limited repo access.

## Special environment variables

The dbt platform sets built-in environment variables for you. You can't change them in the dbt platform, and the order of precedence on this page doesn't apply to them at the project, environment, or job level.

The variables are grouped by where they come from: the Studio IDE, the environment and invocation context, the run, and the Git pull request.

### Studio IDE variable

The following environment variable is set automatically for the Studio IDE:

* `DBT_CLOUD_GIT_BRANCH`: The development Git branch name in the [Studio IDE](./platform/studio-ide/develop-in-studio.md).

  * The value changes when you change branches, and you don't need to restart the Studio IDE.
  * It isn't available in the [dbt CLI](./platform/dbt-cli-installation.md).

Use this variable to set the Git branch name as a prefix for a [development schema](./build/custom-schemas.md), for example `{{ env_var('DBT_CLOUD_GIT_BRANCH') }}`.

### Environment and invocation variables

dbt platform sets the following environment variables automatically:

* `DBT_ENV`: Reserved for the dbt application. Don't set it or rely on its value in your project.
* `DBT_CLOUD_ENVIRONMENT_NAME`: The name of the dbt environment in which `dbt` is running.
* `DBT_CLOUD_ENVIRONMENT_TYPE`: The type of dbt environment in which `dbt` is running. The valid values are `dev`, `staging`, or `prod`. The variable isn't set for [General deployment environments](./dbt-platform-environments.md#types-of-environments), so use a default like `{{ env_var('DBT_CLOUD_ENVIRONMENT_TYPE', '') }}`.
* `DBT_CLOUD_INVOCATION_CONTEXT`: The context type in which `dbt` is invoked. The values are `dev`, `staging`, `prod`, or `ci`. Like `DBT_CLOUD_ENVIRONMENT_TYPE`, it isn't set in general deployment environments, except for CI jobs, which always get `ci`.
  * Use `DBT_CLOUD_INVOCATION_CONTEXT` in the `generate_schema_name()` macro to use the default schema only (with the `dbt_cloud_pr_JOB_ID_PR_ID` format) in CI job runs, even if those jobs run in the same environment as production jobs.

### Run variables

* `DBT_CLOUD_PROJECT_ID`\*: The ID of the dbt project for this run
* `DBT_CLOUD_JOB_ID`\*: The ID of the dbt job for this run
* `DBT_CLOUD_RUN_ID`\*: The ID of this particular run
* `DBT_CLOUD_RUN_REASON_CATEGORY`\*: The "category" of the trigger for this run (one of: `scheduled`, `github_pull_request`, `gitlab_merge_request`, `azure_pull_request`, `other`)
* `DBT_CLOUD_RUN_REASON`\*: The specific trigger for this run (for example, `Kicked off from UI by EMAIL` or a custom value set through the API)
* `DBT_CLOUD_RUN_TRIGGER_CATEGORY`\*: The category of the trigger for this run: API, CI, scheduled, or UI. Rerun, merge, and job-completion triggers are categorized as API.
* `DBT_CLOUD_RUN_UUID`\*: The unique identifier (UUID) of this run
* `DBT_CLOUD_ENVIRONMENT_ID`\*: The ID of the environment for this run
* `DBT_CLOUD_ACCOUNT_ID`\*: The ID of the dbt account for this run
* `DBT_CLOUD_ACCOUNT_IDENTIFIER`: The identifier of the dbt account for this run

\* When the value isn't empty, dbt also sets a copy of these variables with the `DBT_ENV_CUSTOM_ENV_` prefix, such as `DBT_ENV_CUSTOM_ENV_DBT_CLOUD_RUN_ID`. Like other `DBT_ENV_CUSTOM_ENV_` variables, these copies are recorded in the `env` section of the `metadata` in your artifacts. The other `DBT_CLOUD_*` variables aren't copied.

### Git variables

dbt platform sets the following variables for GitHub, GitLab, and Azure DevOps pull request builds triggered by a webhook. It also sets them for runs triggered through the API that pass `non_native_pull_request_id`, so other Git providers, such as Bitbucket, can use them. It never sets them for scheduled, UI-triggered, or merge job runs.

* `DBT_CLOUD_PR_ID`\*: The pull request ID in the connected version control system
* `DBT_CLOUD_GIT_SHA`\*: The Git commit SHA that this pull request build runs

\* When the value isn't empty, dbt also sets a copy of these variables with the `DBT_ENV_CUSTOM_ENV_` prefix, such as `DBT_ENV_CUSTOM_ENV_DBT_CLOUD_PR_ID`.

## Example usage

You can use environment variables in many ways. The following examples show common patterns.

 Clone private packages

Because you can set secrets as environment variables, you can pass Git tokens into your package HTTPS URLs to clone private repositories on the fly. Refer to [private package cloning](./build/packages.md#private-packages) for more information.

 Dynamically set your warehouse in your Snowflake or Databricks connection

Environment variables let you change the Databricks SQL or Snowflake virtual warehouse size depending on the job. Instead of hardcoding the warehouse name in your project connection, reference an environment variable that dbt sets to a specific virtual warehouse at runtime.

For example, suppose you want to run a full-refresh job in an XL warehouse, but your incremental job only needs a medium-sized warehouse. Both jobs run in the same dbt environment. In your connection configuration, set the warehouse name to `{{env_var('DBT_WAREHOUSE')}}`. Then, in the job settings, set a different value for `DBT_WAREHOUSE` depending on the job's workload.

You can't dynamically set environment variables across models within a single run, because each `env_var` has only one value for the entire run.

![Adding environment variables to your connection credentials](</img/docs/dbt-platform/using-dbt-platform/Environment Variables/warehouse-override.png?v=2> "Adding environment variables to your connection credentials")Adding environment variables to your connection credentials

### Environment variables and Snowflake OAuth limitations

Environment variables work with username/password and keypair authentication, including scheduled jobs, because dbt v1 resolves the Jinja in the autogenerated [`profiles.yml`](./local/profiles.yml.md) and does an `env_var` lookup.

You can't use environment variables in the account/host field or the role field with Snowflake OAuth, but you can use them for database and warehouse. For these fields, use [extended attributes](./dbt-platform-environments.md#extended-attributes) instead. Refer to [Deployment connection](./deploy/deploy-environments.md#deployment-connection) for more information.

If you supply an environment variable in the account/host field, the Snowflake OAuth connection *fails*. The field doesn't pass through Jinja rendering, so dbt passes the literal `env_var` code into a URL string like `{{ env_var("DBT_ACCOUNT_HOST_NAME") }}.snowflakecomputing.com`, which is an invalid hostname. The role field has the same limitation because dbt sends it as-is in the OAuth scope.

 Audit your run metadata

This example uses the dbt run ID, which dbt platform sets automatically for each run. You can use this extra data field for auditing and debugging:

```sql


{{ config(materialized='incremental', unique_key='user_id') }}



with users_aggregated as (



    select

        user_id,

        min(event_time) as first_event_time,

        max(event_time) as last_event_time,

        count(*) as count_total_events



    from {{ ref('users') }}

    group by 1



)



select *,

    -- Inject the run id if present, otherwise use "manual"

    '{{ env_var("DBT_CLOUD_RUN_ID", "manual") }}' as _audit_run_id



from users_aggregated
```

 Configure Semantic Layer credentials

Use [Extended Attributes](./dbt-platform-environments.md#extended-attributes) and [Environment Variables](./environment-variables.md) when connecting to the Semantic Layer. If you set a value directly in the Semantic Layer Credentials, it will have a higher priority than Extended Attributes. When using environment variables, the default value for the environment will be used. dbt substitutes these values with a pattern match, not Jinja, so job and personal overrides don't apply, built-in variables aren't available, and default values can contain only letters, numbers, and underscores.

For example, set the warehouse by using `{{env_var('DBT_WAREHOUSE')}}` in your Semantic Layer credentials.

Similarly, if you set the account value using `{{env_var('DBT_ACCOUNT')}}` in Extended Attributes, dbt will check both the Extended Attributes and the environment variable.
