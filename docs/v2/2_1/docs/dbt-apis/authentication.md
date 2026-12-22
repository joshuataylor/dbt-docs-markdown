# Authentication tokens

dbt platform | Starter, Enterprise, Enterprise+

[![](/img/icons/dbt-bit.svg)](./user-tokens.md)

#### [Personal access tokens](./user-tokens.md)

[Learn about user tokens and how to use them to execute queries against the dbt API.](./user-tokens.md)

[![](/img/icons/dbt-bit.svg)](./service-principals.md)

#### [Service principals](./service-principals.md)

[Give automated tools their own identity and permissions. A service principal logs in with service tokens, which you can revoke without losing the permissions.](./service-principals.md)

## Who is calling the API?

* **A person:** use a [personal access token](./user-tokens.md). It acts as you and has your permissions.
* **A tool, like a CI pipeline or a script:** use a [service token](./service-tokens.md). Each service token is tied to a [service principal](./service-principals.md), which is the identity that holds the permissions.

## Types of API access

**Personal access tokens:** Preferred and secure way of accessing dbt APIs on behalf of a user. PATs are scoped to an account and can be enhanced with more granularity and control.

**Service tokens:** The preferred method to enable access on behalf of the dbt account. Each service token is tied to a [service principal](./service-principals.md), which holds its permissions.

### Which one should you use

You should use service tokens broadly for any production workflow where you need a service account. You should use PATs only for developmental workflows *or* dbt client workflows that require user context. The following examples show you when to use a personal access token (PAT) or a service token:

* **Connecting a partner integration to dbt** — Some examples include the [Semantic Layer Google Sheets integration](../platform-integrations/avail-sl-integrations.md), Hightouch, Datafold, a custom app you’ve created, etc. These types of integrations should use a service token instead of a PAT because service tokens give you visibility, and you can scope them to only what the integration needs and ensure the least privilege. We highly recommend switching to a service token if you’re using a personal access token for these integrations today.
* **Production Terraform** — Use a service token since this is a production workflow and is acting as a service account and not a user account.
* **dbt platform CLI** — Use a PAT since the dbt platform CLI works within the context of a user (the user is making the requests and has to operate within the context of their user account).
* **Testing a custom script and staging Terraform or Postman** — We recommend using a PAT as this is a developmental workflow and is scoped to the user making the changes. When you push this script or Terraform into production, use a service token instead.
* **API endpoints requiring user context** — Use PATs to authenticate to any API endpoint that requires user context (for example, endpoints to create and update user credentials).
