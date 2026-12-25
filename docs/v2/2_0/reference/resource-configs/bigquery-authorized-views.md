# Authorized views

Set `grant_access_to` on a view model, for example in `dbt_project.yml`, when that view should read datasets that the person running the query cannot access directly. dbt grants the view access to select from the datasets you list, and does not give that person full access to those datasets. Refer to [Authorized views](https://cloud.google.com/bigquery/docs/share-access-views) for more details.

Note

The `grants` config and the `grant_access_to` config are distinct.

* **`grant_access_to`:** Enables you to set up authorized views. When configured, dbt provides an authorized view access to show partial information from other datasets, without providing end users with full access to those underlying datasets. For more information, see [Authorized views](./bigquery-authorized-views.md).
* **`grants`:** Provides specific permissions to users, groups, or service accounts for managing access to datasets you're producing with dbt. For more information, see ["Resource configs: grants"](./grants.md)

You can use the two features together: "authorize" a view model with the `grants_access_to` configuration, and then add `grants` to that view model to share its query results (and *only* its query results) with other users, groups, or service accounts.

dbt_project.yml

```yml
models:

  <resource-path>:

    +grant_access_to:

      - project: project_1

        dataset: dataset_1

      - project: project_2

        dataset: dataset_2
```

models/\<modelname>.sql

```sql


{{ config(

    grant_access_to=[

      {'project': 'project_1', 'dataset': 'dataset_1'},

      {'project': 'project_2', 'dataset': 'dataset_2'}

    ]

) }}
```

Views with this configuration will be able to select from objects in `project_1.dataset_1` and `project_2.dataset_2`, even when they are located elsewhere and queried by users who do not otherwise have access to `project_1.dataset_1` and `project_2.dataset_2`.
