# Enterprise permissions

dbt platform | Enterprise, Enterprise+

Available to Enterprise-tier plans

This feature is available to the dbt Enterprise and Enterprise+ plans. If you're interested in learning more, contact us at <sales@getdbt.com>.

The dbt Enterprise and Enterprise+ plans support a number of pre-built permission sets to help manage access controls within a dbt account. See the docs on [access control](./about-user-access.md) for more information on Role-Based access control (RBAC).

## Permission sets

The following permission sets are available for assignment in all dbt Enterprise-tier accounts. They can be granted to dbt groups and then to users. A dbt group can be associated with more than one permission set. Permission assignments with more access take precedence.

Access to dbt features and functionality is split into `account-level` and `project-level` permission sets. Account-level permissions are primarily for account administration (inviting users, configuring SSO, and creating groups). Project-level permissions are for the configuration and maintenance of the projects themselves (configuring environments, accessing IDE, and running jobs). Account permission sets may have access to project features, and project permission sets may have access to account features. Check out the [permissions tables](./enterprise-permissions.md#account-permissions) to compare sets and their access.

You can also assign permission sets to [service principals](../../dbt-apis/service-principals.md), which are identities for automated tools, like CI pipelines.

Read-Only users

If you have users with a Read-Only license, you can [enable granular permissions](./about-user-access.md#enable-granular-permissions-for-read-only-users-) for your account. This is a one-time, irreversible setting. After you enable it, Read-Only users keep their project access only if they're in a group with a Read-Only permission set that covers all projects.

 Account admin

The Account admin permission set is the highest level of access and control over your dbt account and projects. We recommend limiting the number of users and groups assigned the account admin permission set.

Notable features:

* Account admin is an account-level set.
* Unrestricted access to every feature.
* The default permissions for every user who creates a new dbt account.
* The default permissions assigned to the `Owner` group.
* The only permission set that can turn AI features on or off and [manage AI providers and access](../manage-dbt-ai.md#configure-ai-provider) for the account.

 Admin

The Admin permission set is intended for project administration but with limited account-level access to invite and assign users.

Notable features:

* Admin is a project-level set.
* Unrestricted access to existing projects, but can't create new projects.
* Can invite new members and assign access but can't create groups.
* Can access Catalog.
* The default permissions assigned to the `Member` group.

 Account Viewer

The Account Viewer permissions set provides read-only access to the dbt account. Useful for any persona who needs insights into your dbt account without access to create or change configurations.

The Account Viewer permission set is frequently paired with the [Read-only license-type](./seats-and-users.md).

Notable features:

* Account Viewer is an account-level set.
* Read-only access to all settings, projects, environments, and runs.
* Read-only access to audit logs, including sensitive account-level information.
* Read-only access to [webhook](../../deploy/webhooks.md) subscriptions. Can't test webhooks or view their deliveries.
* No access to the IDE.
* Can access Catalog

 Analyst

The Analyst permission set is designed for users who need to run and analyze dbt models in the IDE but can't create or edit anything outside the IDE.

Notable features:

* Analyst is a project-level set.
* Full access to the IDE and the ability to configure personal credentials for adapters and Git.
* Read-only access to environment configs.
* Can view jobs but can't edit them.
* Can access Catalog.

 Analyst read

The Analyst read permission set is a project-level set designed for users who need read-only access to analyze dbt models and project resources without the ability to develop or make changes. It does not change the user's license.

On Enterprise-tier plans, you can assign Analyst read to Read-Only users. That lets those users manage their own warehouse credentials and use the [dbt MCP server](../../dbt-ai/about-mcp.md). They can connect with OAuth or a personal access token. For MCP authentication options, refer to [Connect dbt MCP server to dbt platform](../../dbt-ai/mcp-quickstart-oauth.md).

Notable features:

* Analyst read is a project-level set.
* Read-only access to **Connections** (account and project), **Projects**, repositories (Git repository settings), Semantic Layer configuration, **Environments**, custom environment variables, and Catalog metadata (Metadata GraphQL API).
* No read access to jobs or runs.
* Includes `user_credential_write`, so users can view and edit their own user credentials on **Your profile** > **Credentials** without access to the Studio IDE or dbt platform CLI. Read-only users need personal user credentials on this page to run warehouse queries in analysis features such as the Semantic Layer. In dbt Wizard [Explore mode](../wizard-home.md#ask-questions-in-explore-mode), users without personal credentials fall back to the project's [analytics credential](../wizard-read-only-users.md#set-up-analytics-credentials) instead.
* No write access and no access to develop in the Studio IDE or dbt platform CLI.

To access the capabilities of this permission set, you *must* add users to a group that's assigned the Analyst read permission set. Users won't have access until they're added to the group. For the setup steps, refer to [Set up read-only user access](./about-user-access.md#set-up-read-only-user-access).

 Billing admin

The Billing admin permission set can review product usage information that impacts the final billing of dbt (for example, models run).

Notable features:

* Billing admin is an account-level set.
* Unrestricted access to the **Billing** section of your **Account settings**.
* Read access to public models.
* No other access.

 Cost Insights Admin

The Cost Insights Admin permission set provides the minimum permissions needed to configure and manage [Cost Insights](../../explore/cost-insights.md) settings and view cost data.

Notable features:

* Cost Insights Admin is both an account-level and project-level set.
* Can configure platform metadata credentials and Cost Insights settings in connection settings.
* Can view cost and savings data across projects, models, and jobs.
* Read-only access to connections, projects, jobs, and metadata.
* Can access dbt Catalog.

 Cost Insights Viewer

The Cost Insights Viewer permission set provides read-only access to [Cost Insights](../../explore/cost-insights.md) data with the minimum permissions needed to view estimated cost and reduction information.

A Read-Only license is not enough to view Cost Insights. Assign this permission set through a group.

Notable features:

* Cost Insights Viewer is both an account-level and project-level set.
* Read-only access to cost and savings data across projects, models, and jobs.
* Read-only access to connections, platform metadata credentials, projects, jobs, and metadata.
* Cannot configure or edit Cost Insights settings.
* Can access dbt Catalog.

 Database admin

Database admins manage configurations between dbt and the underlying databases.

Notable features:

* Database admin is a project-level set.

* Can set up and maintain Semantic Layer configs.

* Write access to data platform configurations within environments (credentials, warehouse, schema per environment), including:

  * Editing [profile](../about-profiles.md) configs like profile name, deployment credentials, extended attributes, and connection overrides such as `schema`, `role`, `database`, and so on (fields vary by data platform).
  * Creating new profiles for projects they have access to, including setting which connection the profile is associated with

* Helpful for scenarios where your data warehouse admins only need access to dbt to configure data platform settings within environments.

* Read-only access to account-level connections, Git repo, job, and run settings.

* Can access Catalog.

* Has limited access to environment variables. Use the following table to see what's allowed at each level:

| Level            | Access                                                         |
| ---------------- | -------------------------------------------------------------- |
| Job              | Can override an environment variable's value on a job          |
| Environment      | Read-only. Can't create, edit, or delete environment variables |
| User credentials | No access, because this set doesn't include Studio IDE access  |

Granting [environment write access](./about-user-access.md#environment-write-access) doesn't change this. It elevates job and run permissions to write, but leaves environment variables read-only.

 Developer

The Developer permission set is intended for users who build and maintain dbt models under development and manage production behavior. This is the primary permission set for users working in the IDE and should not be conflated with the [Developer license](./seats-and-users.md#licenses).

Notable features:

* Developer is a project-level set.
* Can create, edit, and test dbt code in the IDE.
* Read-only access to the underlying configs for environments, jobs, runs, and Git.
* Users manage their credentials to data warehouses and Git.
* Can access Catalog.

 v2 Migration Admin

This permission set enables users to interact with dbt v2 upgrade workflows. We recommend limiting this permission to users who are actively [working on migrating](../../../guides/upgrade-to-v2.md?step=1) a project to dbt v2.

By default, all users can access the dbt v2 upgrade experience. When the upgrade permissions setting is enabled, only users with the **v2 Migration Admin** or **Account admin** permission set can perform upgrades. If the setting is disabled (no check mark), upgrades are not restricted.

* **v2 Migration Admin** — Assign to user accounts only. Cannot be assigned to service tokens.
* **Account admin** — Assign to user accounts or service tokens. Allows both users and service tokens to perform upgrades.

For more information, refer to [Upgrade to dbt v2](../../dbt-versions/upgrade-dbt-platform-version.md#dbt-v2).

 Git admin

Git admins manage Git repository integrations and cloning.

Notable features:

* Git admin is a project-level set.
* Can create new Git integrations and environment variables.
* Can edit project settings.
* Read-only access to account settings (including users and groups).
* No access to the IDE.
* Can access Catalog.

 Job admin

Job admin is an administrative permission set for users who create, run, and manage jobs in dbt.

Notable features:

* Job admin is a project-level set.
* Job admins can create and delete environments.
* Job admins can create and edit jobs, runs, environment variables, and data warehouse configs.
* Job admins can set up project integrations, including [Tableau lineage](../../platform-integrations/semantic-layer/tableau.md).
* Read-only access to project configs.
* Read-only access to connections and public models.
* Can access Catalog.

 Job creator

Job creator is a scoped project-level permission set for users who need to manage jobs within assigned projects without broader administrative access.

Notable features:

* Job creator is a project-level set.
* Can create, edit, and run jobs in environment types where the group has [environment write access](./environment-permissions-setup.md). Without write access, job and run actions are read-only.
* Cannot create or delete environments or edit environment variables.
* More limited than [Job admin](#job-admin), which can edit environments, environment variables, and data platform configurations.

 Job runner

Job runner is a specialized permission set for users who need access to run jobs and view the outcomes.

Notable features:

* Job runner is a project-level set.
* Can run jobs.
* Has read-only access to jobs, including status and results.
* No other access to dbt features.

 Job viewer

Job viewer enables users to monitor and review job executions within dbt. Users with this role can see jobs’ status, logs, and outcomes but cannot initiate or modify them.

Notable features:

* Job viewer is a project-level set.
* Read-only access to job results, status, and logs.
* No other access to dbt features.
* Can access Catalog.

 Manage marketplace apps

Manage marketplace apps is a specialized permission set associated with dbt marketplace apps. Usually implemented for the Snowflake Native App.

Notable features:

* Manage marketplace apps is an account-level set.
* Used exclusively for marketplace app integrations.
* Not intended for general user/group assignment.

 Metadata (Discovery API only)

Metadata is intended to be a read-only [Discovery API](../../dbt-apis/discovery-api.md) integration permission set.

Notable features:

* Metadata is a project-level set.
* Grants read-only access to metadata related to dbt models, runs, sources, and tests.
* No access to modify, execute, or manage dbt jobs, repositories, or users.
* No other access to dbt features.

 Notification Manager

The Notification Manager permission set allows users to configure and manage Slack, Microsoft Teams, and email [job notifications](../../deploy/job-notifications.md) without requiring full Account Admin access. This is ideal for team leads or operations users who need to manage who receives job alerts.

Notable features:

* Notification Manager is an account-level set.
* Can create, edit, and delete job notification rules for Slack, Microsoft Teams, and email recipients **across all projects** on the account.
* Read-only access to members (to populate the recipient picker).
* Read-only access to Slack and Microsoft Teams OAuth configuration status (for viewing the Slack and Microsoft Teams integration connection).
* Connecting or disconnecting the Slack or Microsoft Teams integration remains Account Admin-only.
* Can create, edit, delete, and test [webhooks](../../deploy/webhooks.md), and view their deliveries.
* No access to other account settings, jobs, runs, or environments.

 Project creator

The Project creator permission set can create, configure, and set up new projects. It is recommended for the admin of teams that will own a project.

Notable features:

* Project creator is an account-level set.
* Only permission set other than Account admin that can create projects.
* Limited account settings access. The project creator can create and edit connections, invite users, create groups, and assign licenses.
* Unrestricted access to project configurations.
* Can access Catalog

 Security Admin

Security Admins have limited access to the security settings and policies for the dbt account. This is intended for members of a security team who need to ensure compliance with security standards and oversee the implementation of best security practices across the account. The [IT license-type](./seats-and-users.md#licenses) includes this permission set by default, except read access to webhooks.

Notable features:

* Security Admin is an account-level set.
* Can create and edit users and groups and assign licenses.
* Can create and edit authentication and SSO settings.
* Can create and edit IP restrictions, view service tokens, and manage user access controls.
* Read-only access to [webhook](../../deploy/webhooks.md) subscriptions. Can't test webhooks or view their deliveries.
* No access to jobs, runs, environments, or the IDE.

 Semantic Layer

A specialized permission set with strict access to only query the Semantic Layer using a service token.

Notable features:

* Semantic Layer is a project-level set.
* Can only query Semantic Layer.
* No other access to dbt features.

 Stakeholder and Read-Only

The Stakeholder and Read-Only are identical permission sets that are similar to Account Viewer, but without access to sensitive content such as account settings, billing information, or audit logs. Useful for personas who need to monitor projects and their configurations.

Notable features:

* Stakeholder is a project-level set.
* Read-only access to projects, environments, jobs, and runs.
* Read-only access to user and group information.
* Can access Catalog.
* No access to the IDE.
* Limited access to audit log content that excludes sensitive information, such as user settings and account-level changes.

 Team admin

Team admin is an administrative permission set intended for team leaders or similar personas. The permissions grants the ability to manage projects for the team.

Notable features:

* Team admin is a project-level set.
* Access to manage the project(s) for a team of users. Limited scope and access can be extended via environment permissions.
* Read-only access to many account settings (excluding sensitive content like billing and auth providers).
* Can access Catalog.

License types override group permissions

**User license types always override their assigned group permission sets.** For example, a user with a Read-Only license cannot perform administrative actions, even if they belong to an Account Admin group.

This ensures that license restrictions are always enforced, regardless of group membership.

Permissions:

* **Account-level permissions** — Permissions related to the management of the dbt account. For example, billing and account settings.
* **Project-level permissions** — Permissions related to the projects in dbt. For example, repos and access to the Studio IDE or dbt platform CLI.

note

Some permissions sets have read-only access to environment settings that can be overridden with more privileged access if the user is assigned to a group with [Environment write access](./about-user-access.md#environment-write-access) configured.

### Account permissions

Account permission sets enable you to manage the dbt account and manage the account settings (for example, generating service tokens, inviting users, and configuring SSO). They also provide project-level permissions. The **Account Admin** permission set is the highest level of access you can assign.

Key:

* **(W)rite** — Create new or modify existing. Includes `send`, `create`, `delete`, `allocate`, `modify`, and `develop`.
* **(R)ead** — Can view but cannot create or change any fields.

#### Account access for account permissions

| Account-level permission | Account Admin | Billing admin | Cost Insights Admin | Cost Insights Viewer | Manage marketplace apps | Notification Manager | Project creator | Security admin | Account Viewer |
| ------------------------ | ------------- | ------------- | ------------------- | -------------------- | ----------------------- | -------------------- | --------------- | -------------- | -------------- |
| Account settings\*       | W             | -             | -                   | -                    | -                       | -                    | R               | R              | R              |
| App integrations (OAuth) | W             | -             | -                   | -                    | -                       | R                    | W               | W              | R              |
| Audit logs               | R             | -             | -                   | -                    | -                       | -                    | -               | R              | R              |
| Auth provider            | W             | -             | -                   | -                    | -                       | -                    | -               | W              | R              |
| Billing                  | W             | W             | -                   | -                    | -                       | -                    | -               | -              | R              |
| Connections              | W             | -             | R\*\*               | R                    | -                       | R                    | W               | -              | R              |
| Cost Insights            | R             | -             | R                   | R                    | -                       | -                    | R               | -              | R              |
| Groups                   | W             | -             | -                   | -                    | -                       | -                    | R               | W              | R              |
| Invitations              | W             | -             | -                   | -                    | -                       | -                    | W               | W              | R              |
| IP restrictions          | W             | -             | -                   | -                    | -                       | -                    | -               | W              | R              |
| Job notifications        | W             | -             | -                   | -                    | -                       | W                    | -               | -              | R              |
| Licenses                 | W             | -             | -                   | -                    | -                       | -                    | W               | W              | R              |
| Marketplace app          | -             | -             | -                   | -                    | W                       | -                    | -               | -              | -              |
| Members                  | W             | -             | -                   | -                    | -                       | R                    | W               | W              | R              |
| Project (create)         | W             | -             | -                   | -                    | -                       | -                    | W               | -              | -              |
| Public models            | R             | R             | -                   | -                    | -                       | -                    | R               | R              | R              |
| Service tokens           | W             | -             | -                   | -                    | -                       | -                    | -               | R              | R              |
| Webhooks\*\*\*           | W             | -             | -                   | -                    | -                       | W                    | -               | R              | R              |

\*Permission sets with write (**W**) access to Account settings can modify account-level settings. The **Notification Manager** permission set has dedicated write access to **Job notifications** (Slack, Microsoft Teams, and email) without requiring full Account settings access.

\*\***Cost Insights Admin** can edit [platform metadata credentials](../../explore/set-up-cost-insights.md#configure-platform-metadata-credentials) and [Cost Insights](../../explore/set-up-cost-insights.md) settings in **Connection settings**, even though **Connections** is read-only (**R**) for this permission set.

\*\*\*Read (**R**) access to **Webhooks** lets you view webhook subscriptions. Testing a webhook and viewing its deliveries require write (**W**) access.

Credentials access

Users can access the **Credentials** page under **Your profile** when they have `develop_access` or `user_credential_write` on at least one project.

An admin can grant `user_credential_write` to any group, regardless of which permission set the group is assigned. Users with only `user_credential_write` can configure warehouse and Git credentials on that page; environment variable and dbt version overrides still require `develop_access`.

#### Project access for account permissions

| Project-level permission     | Account Admin | Billing admin | Cost Insights Admin | Cost Insights Viewer | Notification Manager | Project creator | Security admin | Account Viewer |
| ---------------------------- | ------------- | ------------- | ------------------- | -------------------- | -------------------- | --------------- | -------------- | -------------- |
| Environment credentials      | W             | -             | -                   | -                    | -                    | W               | -              | R              |
| Custom env. variables        | W             | -             | -                   | -                    | -                    | W               | -              | R              |
| Cost Insights                | R             | -             | R                   | R                    | -                    | R               | -              | R              |
| Data platform configurations | W             | -             | -                   | -                    | -                    | W               | -              | R              |
| Develop (IDE or CLI)         | W             | -             | -                   | -                    | -                    | W               | -              | -              |
| Environments                 | W             | -             | -                   | -                    | -                    | W               | -              | R              |
| Jobs                         | W             | -             | R                   | R                    | -                    | W               | -              | R              |
| Metadata GraphQL API access  | R             | -             | R                   | R                    | -                    | R               | -              | R              |
| Permissions                  | W             | -             | -                   | -                    | -                    | W               | W              | R              |
| Projects                     | W             | -             | R                   | R                    | -                    | W               | R              | R              |
| Repositories                 | W             | -             | -                   | -                    | -                    | W               | -              | R              |
| Runs                         | W             | -             | -                   | -                    | -                    | W               | -              | R              |
| Semantic Layer config        | W             | -             | -                   | -                    | -                    | W               | -              | R              |

### Project permissions

The project permission sets enable you to work within the projects in various capacities. They primarily provide access to project-level permissions such as repos and the Studio IDE or dbt platform CLI, but may also provide some account-level permissions.

Key:

* **(W)rite** — Create new or modify existing. Includes `send`, `create`, `delete`, `allocate`, `modify`, and `develop`.
* **(R)ead** — Can view but cannot create or change any fields.

#### Account access for project permissions

| Account-level permission | Admin | Analyst | Analyst read | Cost Insights Admin | Cost Insights Viewer | Database admin | Developer | Git Admin | Job admin | Job creator | Job runner | Job viewer | Metadata (Discovery API only) | Semantic Layer | Stakeholder/Read-Only | Team admin |
| ------------------------ | ----- | ------- | ------------ | ------------------- | -------------------- | -------------- | --------- | --------- | --------- | ----------- | ---------- | ---------- | ----------------------------- | -------------- | --------------------- | ---------- |
| Account settings         | R     | -       | R            | -                   | -                    | R              | -         | R         | -         | -           | -          | -          | -                             | -              | R                     | R          |
| App integrations (OAuth) | R     | R       | -            | -                   | -                    | R              | R         | -         | -         | -           | -          | -          | -                             | -              | -                     | -          |
| Auth provider            | -     | -       | -            | -                   | -                    | -              | -         | -         | -         | -           | -          | -          | -                             | -              | -                     | -          |
| Billing                  | -     | -       | -            | -                   | -                    | -              | -         | -         | -         | -           | -          | -          | -                             | -              | -                     | -          |
| Connections              | R     | R       | R            | R\*                 | R                    | R              | R         | R         | R         | R           | -          | -          | -                             | R              | R                     | R          |
| Cost Insights            | -     | -       | R            | R                   | R                    | R              | -         | R         | R         | -           | -          | -          | -                             | -              | R                     | R          |
| Groups                   | R     | -       | R            | -                   | -                    | R              | R         | R         | -         | -           | -          | -          | -                             | R              | R                     | R          |
| Invitations              | W     | R       | R            | -                   | -                    | R              | R         | R         | R         | -           | R          | -          | -                             | R              | R                     | R          |
| Licenses                 | W     | R       | R            | -                   | -                    | R              | R         | R         | R         | -           | R          | -          | -                             | -              | R                     | R          |
| Members                  | W     | -       | R            | -                   | -                    | R              | R         | R         | -         | -           | -          | -          | -                             | R              | R                     | R          |
| Project (create)         | -     | -       | -            | -                   | -                    | -              | -         | -         | -         | -           | -          | -          | -                             | -              | -                     | -          |
| Public models            | R     | R       | R            | -                   | -                    | R              | R         | R         | R         | R           | R          | R          | R                             | R              | R                     | R          |
| Service tokens           | -     | -       | -            | -                   | -                    | -              | -         | -         | -         | -           | -          | -          | -                             | -              | -                     | -          |
| Webhooks                 | W     | -       | -            | -                   | -                    | -              | W         | -         | -         | -           | -          | -          | -                             | -              | -                     | -          |

\***Cost Insights Admin** can edit [platform metadata credentials](../../explore/set-up-cost-insights.md#configure-platform-metadata-credentials) and [Cost Insights](../../explore/set-up-cost-insights.md) settings in **Connection settings**, even though **Connections** is read-only (**R**) for this permission set.

#### Project access for project permissions

| Project-level permission    | Admin | Analyst | Analyst read\*\*\* | Cost Insights Admin | Cost Insights Viewer | Database admin | Developer | v2 Migration Admin | Git Admin | Job admin | Job creator | Job runner | Job viewer | Metadata (Discovery API only) | Semantic Layer | Stakeholder/Read-Only | Team admin |
| --------------------------- | ----- | ------- | ------------------ | ------------------- | -------------------- | -------------- | --------- | ------------------ | --------- | --------- | ----------- | ---------- | ---------- | ----------------------------- | -------------- | --------------------- | ---------- |
| Environment credentials     | W     | R       | R                  | -                   | -                    | W              | R         | -                  | R         | W         | R           | -          | -          | -                             | -              | R                     | R          |
| Custom env. variables       | W     | W\*\*   | R                  | -                   | -                    | R\*\*\*\*      | W\*\*     | -                  | W         | W         | R           | -          | R          | -                             | -              | R                     | W          |
| Cost Insights               | -     | -       | -                  | R                   | R                    | R              | -         | -                  | R         | R         | -           | -          | -          | -                             | -              | -                     | R          |
| Data platform configs       | W     | W       | R                  | -                   | -                    | W              | W         | -                  | R         | W         | R           | -          | -          | -                             | -              | R                     | R          |
| Develop (IDE or CLI)        | W     | W       | -                  | -                   | -                    | -              | W         | -                  | -         | -         | -           | -          | -          | -                             | -              | -                     | -          |
| Environments                | W     | R       | R                  | -                   | -                    | R              | R         | -                  | R         | W         | R           | -          | R          | -                             | -              | R                     | R          |
| dbt v2 upgrade              | -     | -       | -                  | -                   | -                    | -              | -         | W                  | -         | -         | -           | -          | -          | -                             | -              | -                     | -          |
| Jobs                        | W     | R\*     | -                  | R                   | R                    | R\*            | R\*       | -                  | R\*       | W         | R\*         | R          | R          | -                             | -              | R                     | R\*        |
| Metadata GraphQL API access | R     | R       | R                  | R                   | R                    | R              | R         | -                  | R         | R         | R           | -          | R          | R                             | -              | R                     | R          |
| Permissions                 | W     | -       | -                  | -                   | -                    | R              | R         | -                  | R         | -         | -           | -          | -          | -                             | -              | -                     | R          |
| Projects                    | W     | R       | R                  | R                   | R                    | W              | R         | -                  | W         | R         | R           | -          | R          | -                             | -              | R                     | W          |
| Repositories                | W     | R       | R                  | -                   | -                    | R              | R         | -                  | W         | -         | R           | -          | -          | -                             | -              | R                     | R          |
| Runs                        | W     | R\*     | -                  | -                   | -                    | R\*            | R\*       | -                  | R\*       | W         | R\*         | W          | R          | -                             | -              | R                     | R\*        |
| Semantic Layer config       | W     | R       | R                  | -                   | -                    | W              | R         | -                  | R         | R         | R           | -          | -          | -                             | W              | R                     | R          |

\*These permissions are `R`ead-only by default, but may be changed to `W`rite with [environment permissions](./environment-permissions.md#environment-write-permissions). That setting lets those sets create, edit, and delete jobs and runs. It does not let them create or delete the environment. Write (`W`) on Environments is a different right. Admin and Job admin have it, and it includes creating and deleting environments.

\*\*Custom env. variables for the `Developer` and `Analyst` roles are set in the **Credentials** section of **Account settings**.

\*\*\*The **Analyst read** permission set also includes `user_credential_write`, letting users manage their own credentials on the **Credentials** page (under **Your profile**).

\*\*\*\***Database admin** can override an environment variable's value on a job, but can't create, edit, or delete environment variables at the environment level. Enabling [environment write access](./about-user-access.md#environment-write-access) doesn't change this. For more detail, refer to [Database admin](./enterprise-permissions.md#database-admin).

## Additional resources

* [Grant users access](./about-user-access.md#grant-access)
* [Role-based access control](./about-user-access.md#role-based-access-control-)
* [Environment-level permissions](./environment-permissions.md)
