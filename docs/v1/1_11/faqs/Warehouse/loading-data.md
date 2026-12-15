# How do I load data into my warehouse?

dbt assumes you already have a copy of your data in your data warehouse. We recommend [Fivetran](https://fivetran.com/) to get it there. Fivetran extracts data from your sources and loads it into your warehouse, so dbt can start from the transformation step.

If you store your data in Apache Iceberg tables, Fivetran's [Managed Data Lake Service](https://fivetran.com/docs/managed-data-lake-service) can load data into your data lake as Iceberg tables.

**Can dbt be used to load data?**

No, dbt does not extract or load data. It focuses on the transformation step only.
