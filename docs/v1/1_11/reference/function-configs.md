# Function configurations

Did you know\...

Available from dbt v1.11 or with the [dbt "v1 Latest" release track](../docs/dbt-versions/dbt-release-tracks.md).

Functions (user-defined functions, or UDFs) let you define SQL or Python logic once in your dbt project and call it from other queries. Configs control where they are built and how they are selected, including schema, database, alias, and tags. You can set them in `dbt_project.yml`, in a function's properties YAML file, or with a `{{ config() }}` block in the function's SQL file.

## Available configurations

Functions support two kinds of configurations: [Function-specific configurations](#function-specific-configurations), which only apply to functions, and [general configurations](#general-configurations), which work across most resource types.

### Function-specific configurations

These configurations apply only to functions.

#### Project YAML file

dbt_project.yml

```yml
functions:

  <resource-path>:

    +type: scalar | aggregate # optional, defaults to scalar

    +volatility: deterministic | stable | non-deterministic # optional

    +runtime_version: <string> # required for Python UDFs

    +entry_point: <string> # required for Python UDFs

    +packages: [<string>] # optional, Python UDFs only

    +snowflake:

      quote_args: true | false # optional, JavaScript UDFs on Snowflake only, available in 1.12+
```

#### Properties YAML file

functions/properties.yml

```yaml


functions:

  - name: [<function-name>]

    config:

      type: scalar | aggregate # optional, defaults to scalar

      volatility: deterministic | stable | non-deterministic # optional

      runtime_version: <string> # required for Python UDFs

      entry_point: <string> # required for Python UDFs

      packages: [<string>] # optional, Python UDFs only

      snowflake:

        quote_args: true | false # optional, JavaScript UDFs on Snowflake only, available in 1.12+

      # standard configs that apply to functions

      database: <string>

      schema: <string>

      alias: <string>

      tags: <string> | [<string>]

      meta: {<dictionary>}
```

#### SQL file config

functions/\<function_name>.sql

```sql
{{ config(

    volatility="deterministic" | "stable" | "non-deterministic",  # optional

    database="<string>",

    schema="<string>",

    alias="<string>",

    tags="<string>" | ["<string>"],

    meta={<dictionary>}

) }}



-- function body
```

### General configurations

General configurations apply across multiple resource types.

Database, schema, and alias configuration

Functions support `database`, `schema`, and `alias` configurations just like models. These determine where the function is created in your warehouse. The function will use the standard dbt configuration precedence (specific config > project config > target profile defaults).

#### Project YAML file

dbt_project.yml

```yaml
functions:

  <resource-path>:

    +enabled: true | false

    +tags: <string> | [<string>]

    +database: <string>

    +schema: <string>

    +alias: <string>

    +meta: {<dictionary>}
```

#### Properties YAML file

functions/properties.yml

```yaml


functions:

  - name: [<function-name>]

    config:

      enabled: true | false

      tags: <string> | [<string>]

      database: <string>

      schema: <string>

      alias: <string>

      meta: {<dictionary>}
```

#### SQL file config

functions/\<function_name>.sql

```sql
{{ config(

    enabled=true | false,

    tags="<string>" | ["<string>"],

    database="<string>",

    schema="<string>",

    alias="<string>",

    meta={<dictionary>}

) }}



-- function body
```

## Configuring functions

You can configure functions in `dbt_project.yml`, in a function's properties YAML file, or with `{{ config() }}` in the function's SQL file. The body lives in a SQL, Python, or JavaScript file under `functions/`. JavaScript bodies need dbt v1.12+ on Snowflake and BigQuery. For language and adapter support, refer to [User-defined functions](../docs/build/udfs.md).

In the properties YAML file, put a `config` block on each function under `functions:`. dbt doesn't support a shared `config` at the `functions:` level. Use YAML anchors and aliases to reuse settings.

Function configurations, like model configurations, are applied hierarchically. For more info, refer to [config inheritance](./define-configs.md#config-inheritance).

Functions respect the same name-generation macros as models: [`generate_database_name`](../docs/build/custom-databases.md), [`generate_schema_name`](../docs/build/custom-schemas.md#how-does-dbt-generate-a-models-schema-name), and [`generate_alias_name`](../docs/build/custom-aliases.md).

### Examples

The following examples show how to apply the `schema` config to all functions, to functions in your project only, to a single function, and with a `{{ config() }}` block in the function SQL file.

#### Apply the `schema` configuration to all functions

To apply a configuration to all functions, including those in any installed [packages](../docs/build/packages.md), nest the configuration directly under the `functions` key:

dbt_project.yml

```yml


functions:

  +schema: udf_schema
```

#### Apply the `schema` configuration to all functions in your project

To apply a configuration to all functions in your project only (that is, *excluding* any functions in installed packages), provide your [project name](./project-configs/name.md) as part of the resource path.

For a project named `jaffle_shop`:

dbt_project.yml

```yml


functions:

  jaffle_shop:

    +schema: udf_schema
```

Similarly, you can use the name of an installed package to configure functions in that package.

#### Apply the `schema` configuration to one function only

To apply a configuration to one function only in a properties YAML file, specify the configuration in the function's `config` block:

functions/is_positive_int.yml

```yml


functions:

  - name: is_positive_int

    config:

      schema: udf_schema
```

To apply a configuration to one function only in `dbt_project.yml`, provide the full resource path (including the project name and subdirectories). For a project named `jaffle_shop`, with a function file at `functions/is_positive_int.sql`:

dbt_project.yml

```yml
functions:

  jaffle_shop:

    is_positive_int:

      +schema: udf_schema
```

#### Apply a config in the function SQL file

You can also set configs with a `{{ config() }}` block at the top of the function's SQL file:

functions/is_positive_int.sql

```sql
{{ config(

    schema='udf_schema'

) }}



select a_string rlike '^[0-9]+$'
```

## Example function configuration

The following example shows how to configure functions in a project named `jaffle_shop` that has two function files:

* `functions/is_positive_int.sql`
* `functions/marketing/clean_url.sql`

dbt_project.yml

```yml
name: jaffle_shop

...

functions:

  jaffle_shop:

    +enabled: true

    +schema: udf_schema

    # This configures functions/is_positive_int.sql

    is_positive_int:

      +tags: ['validation']

    marketing:

      +schema: marketing_udfs # this will take precedence
```

functions/is_positive_int.yml

```yml


functions:

  - name: is_positive_int

    description: Determines if a string represents a positive integer

    config:

      type: scalar

      volatility: deterministic

      database: analytics

      schema: udf_schema

    arguments:

      - name: a_string

        data_type: string

        description: The string to check

    returns:

      data_type: boolean

      description: Returns true if the string represents a positive integer
```
