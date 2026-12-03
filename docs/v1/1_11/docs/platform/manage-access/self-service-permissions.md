# Self-service Starter account permissions

dbt platform | Starter

Self-service Starter accounts are a quick and easy way to get dbt up and running for a small team.

For teams looking to scale and access advanced features like SSO, group management, and support for larger user bases, upgrading to an [Enterprise-tier](./enterprise-permissions.md) account unlocks these capabilities — if you're interested in upgrading, contact [dbt Labs today](https://www.getdbt.com/contact).

## Groups and permissions

Groups determine a user's permission and there are three groups are available for the Starter plan dbt accounts: Owner, Member, and Everyone. The first Owner user is the person who created the dbt account.

New users are added to the Member and Everyone groups when they onboard but this can be changed when the invitation is created. These groups only affect users with a [Developer license](#licenses) assigned.

The group access permissions are as follows:

* **Owner** — Full access to account features.
* **Member** — Robust access to the account with restrictions on features that can alter billing or security.
* **Everyone** — A catch-all group for all users in the account. This group does not have any permission assignments beyond the user's profile. Users must be assigned to either the Member or Owner group to work in dbt.

## Licenses

You assign licenses to every user onboarded into dbt. You only assign Developer-licensed users to the Owner and Member groups. The groups have no impact on Read-only or IT licensed users.

There are three license types:

* **Developer** — The default license. Developer licenses don't restrict access to any features, so users with this license should be assigned to either the Owner or Member group. You're allotted up to 5 developer licenses per account.
* **Read-Only** — Read-only access to your project, including environments and Catalog. Doesn't have access to account settings at all. Functions the same regardless of group assignments. Non-developer [plans](https://www.getdbt.com/pricing) may provision an unlimited number of Read-Only licenses at no additional charge.
* **IT** — Partial access to the account settings including users, integrations, billing, and API settings. Cannot create or edit connects or access the project at all. Functions the same regardless of group assignments. You're allocated 1 seat per account.

See [Seats and Users](./seats-and-users.md) for more information on the impact of licenses on these permissions.

License types override group permissions

**User license types always override their assigned group permission sets.** For example, a user with a Read-Only license cannot perform administrative actions, even if they belong to an Account Admin group.

This ensures that license restrictions are always enforced, regardless of group membership.

## Table of groups, licenses, and permissions

Key:

* (W)rite — Create new or modify existing. Includes `send`, `create`, `delete`, `allocate`, `modify`, and `read`.
* (R)ead — Can view but can not create or change any fields.
* No value — No access to the feature.

Permissions:

* [Account-level permissions](#account-permissions-for-account-roles) — Permissions related to management of the dbt account. For example, billing and account settings.
* [Project-level permissions](#project-permissions-for-account-roles) — Permissions related to the projects in dbt. For example, Catalog and the Studio IDE.

The following tables outline the access that users have if they are assigned a Developer license and the Owner or Member group, Read-only license, or IT license.

#### Account permissions for account roles

| Account-level permission                                                                     | Owner | Member | Read-only license | IT license |
| -------------------------------------------------------------------------------------------- | ----- | ------ | ----------------- | ---------- |
| Account settings                                                                             | W     | W      | -                 | W          |
| [AI providers](../manage-dbt-ai.md#configure-ai-provider) | W     | W      | -                 | R          |
| Billing                                                                                      | W     | -      | -                 | W          |
| Invitations                                                                                  | W     | W      | -                 | W          |
| Licenses                                                                                     | W     | R      | -                 | W          |
| Users                                                                                        | W     | R      | -                 | W          |
| Project (create)                                                                             | W     | W      | -                 | W          |
| Connections                                                                                  | W     | W      | -                 | W          |
| Service tokens                                                                               | W     | -      | -                 | W          |
| Webhooks                                                                                     | W     | W      | -                 | -          |

#### Project permissions for account roles

| Project-level permission        | Owner | Member | Read-only | IT license |
| ------------------------------- | ----- | ------ | --------- | ---------- |
| Adapters                        | W     | W      | R         | -          |
| Connections                     | W     | W      | R         | W          |
| Credentials                     | W     | W      | R         | -          |
| Custom env. variables           | W     | W      | R         | -          |
| Develop (Studio IDE or dbt CLI) | W     | W      | -         | -          |
| Environments                    | W     | W      | R         | -          |
| Jobs                            | W     | W      | R         | -          |
| Catalog                         | W     | W      | R         | -          |
| Permissions                     | W     | R      | -         | -          |
| Profile                         | W     | W      | R         | -          |
| Projects                        | W     | W      | R         | -          |
| Repositories                    | W     | W      | R         | -          |
| Runs                            | W     | W      | R         | -          |
| Semantic Layer Config           | W     | W      | R         | -          |
