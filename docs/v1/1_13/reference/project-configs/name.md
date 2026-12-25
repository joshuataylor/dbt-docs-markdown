# name

dbt_project.yml

```yml
name: string
```

## Definition

`name` is a required configuration, which sets the name of your dbt project. Use only letters, digits, and underscores, and don't start the name with a digit.

## Recommendation

Often an organization has one dbt project, so it is sensible to name a project with your organization's name, in `snake_case`. For example:

* `name: acme`
* `name: jaffle_shop`
* `name: evilcorp`

## Troubleshooting

### Invalid project name

```text
Encountered an error while reading the project:

  ERROR: Runtime Error

  at path ['name']: 'jaffle-shop' does not match '^[^\\d\\W]\\w*$'

Runtime Error

  Could not run dbt
```

This project has:

dbt_project.yml

```yml
name: jaffle-shop
```

In this case, change your project name to be `snake_case` instead:

dbt_project.yml

```yml
name: jaffle_shop
```
