# on-run-start & on-run-end

dbt_project.yml

```yml
on-run-start: sql-statement | [sql-statement]

on-run-end: sql-statement | [sql-statement]
```

## Definition

`on-run-start` and `on-run-end` are SQL statements, or lists of SQL statements, that dbt runs at the start or end of these commands:

`dbt build`, `dbt compile`, `dbt docs generate`, `dbt run`, `dbt seed`, `dbt snapshot`, or `dbt test`.

Use these hooks to run setup or teardown SQL around a dbt invocation, such as granting privileges. The hooks can also [call macros](#call-a-macro-to-grant-privileges) that return SQL statements.

## Usage notes

* The `on-run-end` hook has additional Jinja variables available in the context — check out the [docs](../dbt-jinja-functions/on-run-end-context.md).

## Examples

The following examples show how to use `on-run-start` and `on-run-end`:

### Grant privileges on all schemas that dbt uses at the end of a run

This leverages the [schemas](../dbt-jinja-functions/schemas.md) variable that is only available in an `on-run-end` hook.

dbt_project.yml

```yml
on-run-end:

  - "{% for schema in schemas %}grant usage on schema {{ schema }} to group reporter; {% endfor %}"
```

### Call a macro to grant privileges

dbt_project.yml

```yml
on-run-end: "{{ grant_select(schemas) }}"
```

### Additional examples

We've compiled some more in-depth examples [here](../../docs/build/hooks-operations.md#additional-examples).
