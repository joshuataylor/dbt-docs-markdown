# Service principals

dbt platform | Starter, Enterprise, Enterprise+

A service principal is a non-user identity leveraged for automated tools, like a CI pipeline or a scheduled script, that call dbt. The principal's permissions determine what the tool can do. Its service tokens provide the credentials the tool uses to sign in.

## How it works

A service principal works like a user: you assign it permissions, and its service tokens provide the credentials it uses to authenticate. Because a service principal can't connect to dbt on its own, you need to create both:

1. [Create a service principal](#create-a-service-principal) and choose its permissions.
2. [Assign a service token](#add-a-service-token) to it, then give that token to your tool.

Note that a service principal can have multiple service tokens, so you can rotate tokens without downtime. dbt checks the service principal's permissions on every request, so permission changes and deletes take effect on the next request.

Every service principal is either account-scoped or project-scoped:

* **Account-scoped**

  * Access: any permission set [available to service tokens on your plan](./service-tokens.md#permissions-for-service-account-tokens), across projects
  * Managed by: account admins and owners
  * Not visible to project admins

* **Project-scoped**

  * Access: one project, set when you create it
  * Managed by: project admins, project creators, account admins, and owners
  * Visible to project admins for their project only

You can't change a service principal's scope or project after you create it.

Project admins can't access account service principals, because an account service principal can have account-wide access, like Account Admin. If a project needs automation, [create a project scoped service principal](./service-principals.md?scope=project#create-a-service-principal).

## Authenticate as a service principal

A service principal proves who it is with an authentication method. Each method is its own credential, and you can revoke it without touching the principal's permissions.

Right now, that method is [service tokens](./service-tokens.md). Your tool sends a token with each request, and you can add multiple tokens to one service principal.

## Create a service principal

Create an account-scoped or project-scoped service principal, then assign it the permission sets it needs.

### Account-scoped

1. From dbt, click your account name in the left side menu and select **Account settings**.
2. Expand **API tokens** and click **Service principals**.
3. Select the **Account scoped** tab, which lists your account service principals, and click **Create service principal**.
4. Enter a **Principal name**.
5. Click **Add permission**. For each row, choose a **Permission set**, then set the **Project** (it starts as **All projects**) and **Environment write access**. Click **Add permission set** to add another row.

* **Environment write access** lets you choose which [types of environments](../dbt-platform-environments.md?version=2#types-of-environments) principals with the permission set can make changes in. You can choose from **All environments**, **Development**, **Staging**, **Production**, and **General**. This setting is available for select permission sets, including **Job Creator**.

  ![Choose which environments a permission set can write to](/img/docs/dbt-platform/service-principals/environment-write-access.png?v=2 "Choose which environments a permission set can write to")Choose which environments a permission set can write to

  * On Enterprise plans, account-scoped service principals can use these permission sets. The **Cost Insights** and **Semantic Layer Only** sets only appear if their respective services are enabled. On Starter plans, you can use Account Admin, Member, Billing Admin, Job Admin, Read-Only, Metadata Only, and Semantic Layer Only (if enabled). Refer to [account permissions](../platform/manage-access/enterprise-permissions.md#account-permissions) and [project permissions](../platform/manage-access/enterprise-permissions.md#project-permissions) to see what each set allows:

     Permission sets for account scoped service principals

    | Permission set       | Permission set          | Permission set       |
    | -------------------- | ----------------------- | -------------------- |
    | Account Admin        | Developer               | Notification Manager |
    | Account Viewer       | Git Admin               | Project Creator      |
    | Admin                | Job Admin               | Read-Only            |
    | Analyst              | Job Creator             | Security Admin       |
    | Billing Admin        | Job Runner              | Semantic Layer Only  |
    | Cost Insights Admin  | Job Viewer              | Stakeholder          |
    | Cost Insights Viewer | Manage Marketplace Apps | Team Admin           |
    | Database Admin       | Metadata Only           |                      |

6. Click **Save**.

![The Service principals page](/img/docs/dbt-platform/service-principals/service-principals-list.png?v=2 "The Service principals page")The Service principals page

![Create an account scoped service principal](/img/docs/dbt-platform/service-principals/create-account-scoped-service-principal.png?v=2 "Create an account scoped service principal")Create an account scoped service principal

### Project scoped

1. From dbt, click your account name in the left side menu and select **Account settings**.

2. Start a new service principal in one of two ways:

   * Expand **API tokens**, click **Service principals**, and select the **Project scoped** tab. Click **Create service principal**, then select the **Project**.
   * Click **Projects** and select the project. Under **Service principals**, click **Create service principal**. The project is already attached.

3. A banner confirms the service principal will be project scoped.

4. Enter a **Principal name**.

5. Click **Add permission**. For each row, choose a **Permission set**. Click **Add permission set** to add another row.

* On Enterprise plans, project scoped service principals can only use these permission sets. On Starter plans, you can use Job Admin, Metadata Only, and Semantic Layer Only (if enabled). The Cost Insights sets only appear if your account has **Cost Insights**, and **Semantic Layer Only** only appears if your account has the Semantic Layer enabled. Refer to [project permissions](../platform/manage-access/enterprise-permissions.md#project-permissions) to see what each set allows:

 Permission sets for project scoped service principals

| Permission set       | Permission set | Permission set      |
| -------------------- | -------------- | ------------------- |
| Admin                | Developer      | Job Viewer          |
| Analyst              | Git Admin      | Metadata Only       |
| Cost Insights Admin  | Job Admin      | Semantic Layer Only |
| Cost Insights Viewer | Job Creator    | Stakeholder         |
| Database Admin       | Job Runner     | Team Admin          |

Project creators can only grant these permission sets: Analyst, Job Creator, Job Runner, Job Viewer, Metadata Only, Semantic Layer Only, and Stakeholder.

6. Click **Save**.

![Select a project when you create from the Project scoped tab](/img/docs/dbt-platform/service-principals/create-project-scoped-select-project.png?v=2 "Select a project when you create from the Project scoped tab")Select a project when you create from the Project scoped tab

![Create a project scoped service principal](/img/docs/dbt-platform/service-principals/create-project-scoped-service-principal.png?v=2 "Create a project scoped service principal")Create a project scoped service principal

You can view all project-scoped service principals on the **Project scoped** tab of the **Service principals** page.

### Edit a service principal

Edit a service principal to change its name or permissions.

1. Open the service principal and click **Edit**.
2. Change the name or permissions.
3. Click **Save**.

![The service principal details page. Click Edit to make changes](/img/docs/dbt-platform/service-principals/service-principal-details.png?v=2 "The service principal details page. Click Edit to make changes")The service principal details page. Click Edit to make changes

New permissions apply to all of its tokens on the next request. Tokens aren't revoked or reissued, so check them before you add permissions.

## Add a service token

Add a service token so your tool can sign in as the service principal. Refer to [service tokens](./service-tokens.md) for more about how tokens work.

1. Open the service principal. The **Service tokens** table shows each token's name, when it was last used, and when it expires.
2. Click **New service token**.
3. Enter a **Service token name**. For **Expiration**, the default is **30 days**. You can also choose **7 days**, **14 days**, **90 days**, **365 days**, or **No expiry**.
4. Copy the token and store it somewhere safe.

![A new service principal shows a banner and no service tokens](/img/docs/dbt-platform/service-principals/service-principal-no-tokens.png?v=2 "A new service principal shows a banner and no service tokens")A new service principal shows a banner and no service tokens

![The service principal after you add a service token](/img/docs/dbt-platform/service-principals/service-principal-with-token.png?v=2 "The service principal after you add a service token")The service principal after you add a service token

Store your token somewhere safe

dbt only shows the token once. If you lose it, you need to revoke it and create a new one.

## Revoke a token or delete a service principal

Revoke a token when you no longer need it or it's been exposed. Or delete the service principal if you don't need it anymore.

1. Open the service principal and click **Edit**.

2. Choose what to remove:

   * **Revoke a token:** Click the trash can icon next to the service token, then click **Confirm delete** in the confirmation.
   * **Delete the service principal:** Click **Delete** at the top right, then click **Yes, delete it** in the confirmation.

3. For a revoked token, click **Save**.

![Edit a service principal to revoke a token](/img/docs/dbt-platform/service-principals/service-principal-edit-tokens.png?v=2 "Edit a service principal to revoke a token")Edit a service principal to revoke a token

![Confirm deleting a service principal](/img/docs/dbt-platform/service-principals/delete-service-principal.png?v=2 "Confirm deleting a service principal")Confirm deleting a service principal

Revoking a token doesn't affect the service principal or its other tokens.

To rotate a token without downtime, add a new token, update your tool to use it, then revoke the old one. Set an expiration on your tokens so they don't stay valid forever.

You can't undo deleting a service principal

All of its service tokens become invalid, and anything using them breaks.

## Good to know

### Managed service principals

A managed service principal is one dbt creates and controls for a feature, like SCIM or Git webhooks. You can't view, edit, or delete it. On Enterprise plans, its actions appear in the [audit log](../platform/manage-access/audit-log.md) under the feature's service token.

### Existing service tokens

Your existing service tokens keep working with no changes. dbt already converted their permissions to service principal permissions.

### Audit log

The [audit log](../platform/manage-access/audit-log.md#service-principals) records when a service principal is created, renamed, or deleted, when its permissions change, and when a service token is issued or revoked.

| Event name                            | Event type                            | Description                                                                 |
| ------------------------------------- | ------------------------------------- | --------------------------------------------------------------------------- |
| Service Principal Created             | service_principal.created             | A service principal was created                                             |
| Service Principal Renamed             | service_principal.renamed             | A service principal was renamed                                             |
| Service Principal Permissions Changed | service_principal.permissions.changed | A service principal's permissions changed                                   |
| Service Principal Deleted             | service_principal.deleted             | A service principal was deleted. The event also lists the tokens it revoked |
| Service Principal Token Issued        | service_principal.token.issued        | A service token was added to a service principal                            |
| Service Principal Token Revoked       | service_principal.token.revoked       | A service token was revoked                                                 |
