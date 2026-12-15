# Platform-specific configs

Platform-specific configs are configurations unique to a data platform. These configs may change how dbt builds models and other resources.

Configurations applicable to every platform, such as `materialized` and `schema`, are documented in [Model configurations](./model-configs.md).

Choose a platform for configs such as:

* How new data is added
* How tables are stored, partitioned, clustered, or indexed
* How grants, seeds, and snapshots are created

## [Microsoft Azure Synapse DWH](./resource-configs/azuresynapse-configs.md)

[Configure index and distribution settings for Microsoft Azure Synapse data warehouse tables in dbt.](./resource-configs/azuresynapse-configs.md)

## [Amazon Athena](./resource-configs/athena-configs.md)

[Reference article for the Amazon Athena adapter for dbt v1 and the dbt platform.](./resource-configs/athena-configs.md)

## [Cloudera Impala](./resource-configs/impala-configs.md)

[Impala Configs - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/impala-configs.md)

## [Apache Spark](./resource-configs/spark-configs.md)

[Apache Spark Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/spark-configs.md)

## [BigQuery](./resource-configs/bigquery-configs.md)

[Reference guide for BigQuery configurations in dbt.](./resource-configs/bigquery-configs.md)

## [BigQuery functions in dbt v2](./resource-configs/bigquery-function-support.md)

[Check which BigQuery built-in SQL functions dbt v2 can typecheck during static analysis.](./resource-configs/bigquery-function-support.md)

## [ClickHouse](./resource-configs/clickhouse-configs.md)

[Read this guide to understand ClickHouse configurations in dbt.](./resource-configs/clickhouse-configs.md)

## [Confluent Cloud](./resource-configs/confluent-configs.md)

[Reference for Confluent Cloud-specific dbt model configurations for Apache Flink.](./resource-configs/confluent-configs.md)

## [Databricks](./resource-configs/databricks-configs.md)

[Configure Databricks-specific settings for models in dbt, including file formats, table properties, and materializations.](./resource-configs/databricks-configs.md)

## [DeltaStream](./resource-configs/deltastream-configs.md)

[DeltaStream Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/deltastream-configs.md)

## [Doris/SelectDB](./resource-configs/doris-configs.md)

[Doris/SelectDB Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/doris-configs.md)

## [DuckDB](./resource-configs/duckdb-configs.md)

[Reference for DuckDB-specific configurations in dbt-duckdb, including secrets, DuckLake, external files, incremental strategies, and more.](./resource-configs/duckdb-configs.md)

## [Exasol](./resource-configs/exasol-configs.md)

[Exasol Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/exasol-configs.md)

## [Microsoft Fabric Data Warehouse](./resource-configs/fabric-configs.md)

[Configure Microsoft Fabric Data Warehouse settings in dbt, including materializations, incremental strategies, and cross-warehouse references.](./resource-configs/fabric-configs.md)

## [Microsoft Fabric Spark](./resource-configs/fabricspark-configs.md)

[Microsoft Fabric Spark Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/fabricspark-configs.md)

## [Firebolt](./resource-configs/firebolt-configs.md)

[Configure Firebolt-specific settings for dbt models, including quote_columns and other adapter options.](./resource-configs/firebolt-configs.md)

## [Greenplum](./resource-configs/greenplum-configs.md)

[Greenplum Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/greenplum-configs.md)

## [Cloudera Hive](./resource-configs/hive-configs.md)

[Cloudera Hive Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/hive-configs.md)

## [IBM Db2](./resource-configs/ibm-db2-config.md)

[Configure IBM Db2-specific settings for dbt models, including instance requirements and adapter permissions.](./resource-configs/ibm-db2-config.md)

## [IBM Netezza](./resource-configs/ibm-netezza-config.md)

[Configure IBM Netezza-specific settings for dbt models, including instance requirements and adapter permissions.](./resource-configs/ibm-netezza-config.md)

## [Materialize](./resource-configs/materialize-configs.md)

[Materialize Configurations- Read this in-depth guide to learn about configurations in dbt.](./resource-configs/materialize-configs.md)

## [Microsoft SQL Server](./resource-configs/mssql-configs.md)

[Configure Microsoft SQL Server-specific settings for dbt models, including supported materializations and T-SQL considerations.](./resource-configs/mssql-configs.md)

## [MindsDB](./resource-configs/mindsdb-configs.md)

[Configure MindsDB-specific settings for dbt models, including authentication and connection options.](./resource-configs/mindsdb-configs.md)

## [Oracle](./resource-configs/oracle-configs.md)

[Configure Oracle-specific settings for dbt models, including parallel hints and adapter options.](./resource-configs/oracle-configs.md)

## [Postgres](./resource-configs/postgres-configs.md)

[Postgres Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/postgres-configs.md)

## [Redis](./resource-configs/redis-configs.md)

[Configure Redis materializations, incremental models, contracts, and persisted documentation with dbt-redis-adbc.](./resource-configs/redis-configs.md)

## [Redshift](./resource-configs/redshift-configs.md)

[Redshift Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/redshift-configs.md)

## [SingleStore](./resource-configs/singlestore-configs.md)

[Configure SingleStore-specific settings for dbt models, including incremental strategies such as delete+insert, append, and microbatch.](./resource-configs/singlestore-configs.md)

## [Snowflake](./resource-configs/snowflake-configs.md)

[17 items](./resource-configs/snowflake-configs.md)

## [Snowflake functions in dbt v2](./resource-configs/snowflake-function-support.md)

[Check which Snowflake built-in SQL functions dbt v2 can typecheck during static analysis.](./resource-configs/snowflake-function-support.md)

## [Starburst/Trino](./resource-configs/trino-configs.md)

[Configure Starburst/Trino-specific settings for dbt models, including cluster requirements and catalog permissions.](./resource-configs/trino-configs.md)

## [Starrocks](./resource-configs/starrocks-configs.md)

[Starrocks Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/starrocks-configs.md)

## [Teradata](./resource-configs/teradata-configs.md)

[Configure Teradata-specific settings for dbt models, including quote_columns and other adapter options.](./resource-configs/teradata-configs.md)

## [Upsolver](./resource-configs/upsolver-configs.md)

[Upsolver Configurations - Read this in-depth guide to learn about configurations in dbt.](./resource-configs/upsolver-configs.md)

## [Vertica](./resource-configs/vertica-configs.md)

[Configure Vertica-specific settings for dbt models, including incremental model configurations and supported on_schema_change options.](./resource-configs/vertica-configs.md)

## [IBM watsonx.data Presto](./resource-configs/watsonx-presto-config.md)

[Configure IBM watsonx.data Presto-specific settings for dbt models, including instance requirements and catalog permissions.](./resource-configs/watsonx-presto-config.md)

## [IBM watsonx.data Spark](./resource-configs/watsonx-spark-config.md)

[Configure IBM watsonx.data Spark-specific settings for dbt models, including instance requirements and catalog permissions.](./resource-configs/watsonx-spark-config.md)

## [Yellowbrick](./resource-configs/yellowbrick-configs.md)

[Yellowbrick Configurations: Read this in-depth guide to learn about configurations in dbt.](./resource-configs/yellowbrick-configs.md)
