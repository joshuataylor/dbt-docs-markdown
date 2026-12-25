# Controlling table expiration

By default, dbt-created tables never expire. Set `hours_to_expiration` in `dbt_project.yml` or in the model config when a table should expire after a set number of hours.

dbt_project.yml

```yml
models:

  <resource-path>:

    +hours_to_expiration: 6
```

models/\<modelname>.sql

```sql


{{ config(

    hours_to_expiration = 6

) }}



select ...
```

The `hours_to_expiration` config only applies when the underlying table is first created. It doesn't reset on incremental runs. To work around this, call a macro in your +post-hook that resets the expiration timestamp manually. Update the hours argument to match your hours_to_expiration value.

**Example macro SQL:**

```sql
{% macro reset_expiration_for_incremental(hours) %}

  -- Check if the current model is being run incrementally

  {% if is_incremental() %}

    -- Set expiration timestamp because it's only applied on creation, not on merge

    ALTER TABLE {{ this }}

      SET OPTIONS (expiration_timestamp = TIMESTAMP_ADD(CURRENT_TIMESTAMP(), INTERVAL {{ hours }} HOUR))

  {% endif %}

{% endmacro %}
```

dbt_project.yml

```yml
models:

  my_project:

    +post-hook:

      - "{{ reset_expiration_for_incremental(hours=6) }}"
```
