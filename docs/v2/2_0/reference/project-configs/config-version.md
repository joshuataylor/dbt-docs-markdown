# config-version

The `config-version:` tag is optional.

dbt_project.yml

```yml
config-version: 2
```

## Definition

`config-version` identifies the `dbt_project.yml` structure. The only supported value is `2`, which is also the default when omitted.

(Applies to dbt v2.0 and later)

dbt v2 accepts the key for compatibility and ignores it.

## Default

Without this configuration, dbt uses `2`. Version 1 of the `dbt_project.yml` structure is no longer supported.
