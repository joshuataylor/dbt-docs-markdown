# skill-paths

dbt_project.yml

```yml
skill-paths: [directorypath]
```

## Definition

Use the optional `skill-paths` config to tell dbt which directories contain your [agent skills](../../docs/dbt-ai/package-skills.md). This is useful when skills live outside the default `skills` directory, or in more than one directory.

Every subdirectory containing a `SKILL.md` file is treated as one skill. dbt scans `skill-paths` in your root project and in each installed package when it installs packages.

## Default

By default, dbt looks for skills in a directory named `skills` in the root of your project.

Paths specified in `skill-paths` must be relative to the location of your `dbt_project.yml` file. Avoid using absolute paths like `/Users/username/project/skills`, as it will lead to unexpected behavior and outcomes.

* ✅ **Do**

  * Use relative path:
    ```yml
    skill-paths: ["skills"]
    ```

* ❌ **Don't**

  * Avoid absolute paths:
    ```yml
    skill-paths: ["/Users/username/project/skills"]
    ```

## Examples

The following examples show how to use `skill-paths`:

### Use a subdirectory named `agent-skills` for skills

dbt_project.yml

```yml
skill-paths: ["agent-skills"]
```

### Use more than one directory for skills

dbt_project.yml

```yml
skill-paths: ["skills", "team-skills"]
```
