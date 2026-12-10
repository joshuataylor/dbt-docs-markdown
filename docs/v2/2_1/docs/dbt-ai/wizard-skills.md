# Use skills with dbt Wizard CLI [Public preview](https://docs.getdbt.com/docs/dbt-versions/product-lifecycles "Go to https://docs.getdbt.com/docs/dbt-versions/product-lifecycles")

Local development

Skills are reusable instructions that help dbt Wizard follow your team's SQL conventions, naming rules, modeling patterns, and workflows without repeating them in every prompt.

dbt Wizard also includes built-in skills from [dbt Agent skills](https://github.com/dbt-labs/dbt-agent-skills), maintained by dbt Labs. These are always available, no setup needed.

When you initialize dbt Wizard in a project, it can also detect existing Claude Code skills in the current directory.

You don't need a skill for general project context. dbt Wizard reads instruction files like `AGENTS.md` and `CLAUDE.md` out of the box. Refer to [Project context files](#project-context-files) for which file it uses.

## Locations and precedence

At the start of every session, dbt Wizard scans for project-level skills in `.agents/skills/` from your dbt project root down to your current working directory:

```text
.agents/

  skills/

    your-skill-name/

      SKILL.md
```

The CLI also discovers user-level skills in `~/.agents/skills/`, user-level Claude Code skills under `~/.claude/skills/`, and project-level Claude Code skills under `.claude/skills/`.

```text
.claude/

  skills/

    your-skill-name/

      SKILL.md
```

Custom skills use the [Agent Skills](https://agentskills.io/specification) format, the same format used by [dbt Agent Skills](https://github.com/dbt-labs/dbt-agent-skills) on GitHub. A skill file contains YAML frontmatter (`name`, `description`) and a Markdown body with instructions.

The following table summarizes where dbt Wizard looks for skills. Use the intended locations for new skills, and keep compatibility locations only when migrating existing setup. Within project-level locations, the current working directory wins over parent directories. Project-level skills win over user-level and built-in skills.

| Location                                                                  | Level    | Use for new skills?                                          | Precedence                                                                                            |
| ------------------------------------------------------------------------- | -------- | ------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------- |
| `.agents/skills/NAME/SKILL.md`                                            | Project  | Yes. Use this for skills shared with a repo or subdirectory. | Highest project skill location; closer to the current working directory wins over parent directories. |
| `~/.agents/skills/NAME/SKILL.md`                                          | User     | Yes. Use this for skills you want across all local projects. | Below project skills, above compatibility imports and built-in skills.                                |
| `.claude/skills/NAME/SKILL.md`                                            | Project  | No. Compatibility import for existing Claude Code skills.    | Below intended project and user skill locations.                                                      |
| `~/.claude/skills/NAME/SKILL.md`                                          | User     | No. Compatibility import for existing Claude Code skills.    | Below intended project and user skill locations.                                                      |
| Built-in [dbt Agent Skills](https://github.com/dbt-labs/dbt-agent-skills) | Built-in | No. Shipped with dbt Wizard.                                 | Lowest.                                                                                               |

Avoid duplicate skill names across locations. If you need to replace a built-in or imported skill, create the replacement in an intended project or user location and remove or rename the older copy.

## Project context files

Use skills for reusable workflows, and an instruction file for general project context, like conventions that apply to every session. dbt Wizard reads common instruction files automatically, so if you already use Claude Code, you don't need to move anything over.

In each directory, dbt Wizard uses the first file in the following table that has content, and skips the rest:

| Order | File                 | What Wizard does                                              |
| ----- | -------------------- | ------------------------------------------------------------- |
| 1     | `AGENTS.override.md` | Checks this first for local override instructions             |
| 2     | `AGENTS.md`          | Uses this as the primary project instruction file             |
| 3     | `CLAUDE.md`          | Uses this as a fallback when the directory has no `AGENTS.md` |
| 4     | `.claude/CLAUDE.md`  | Uses this as another fallback instruction file                |

A few things to know:

* If a directory has both `AGENTS.md` and `CLAUDE.md`, dbt Wizard uses only `AGENTS.md`. An empty `AGENTS.md` doesn't count, so dbt Wizard falls back to `CLAUDE.md`.
* dbt Wizard checks every directory from your project root (the directory that contains `.git`) down to your current working directory, and combines the files it finds for the session.
* To create a starter `AGENTS.md`, run `/init` in a dbt Wizard session.

## Skills from dbt packages

(Applies to dbt v2.0 and later)

On dbt v2, a dbt package can ship skills, and `dbt deps` installs them into the directory your coding agent reads from.

To opt in, set `ai_provider` to one of the [supported providers list](./package-skills.md?version=2#set-the-ai_provider-flag). If you use Wizard, set `ai_provider` to `wizard` in your root project:

dbt_project.yml

```yml
flags:

  ai_provider: wizard
```

Use `wizard` whether you bring your own key or use managed AI.

For the full setup, including how to ship skills in a package and disable ones you don't want, examples, and more — refer to [Installing agent skills from dbt packages](./package-skills.md).

## Create a skill

From your terminal, use the following commands to create a skill folder and file:

```bash
mkdir -p .agents/skills/my-team-style

touch .agents/skills/my-team-style/SKILL.md
```

Then write your skill file. Refer to [Skill file format](#skill-file-format) in the next section for more information. Start a new `wizard` session to apply the changes. Skills are discovered at session start and changes made mid-session won't be picked up until you restart.

## Skill file format

A skill file has two required parts: YAML frontmatter and a Markdown body.

* **Frontmatter**: Includes at minimum, `name` and `description`. The `description` is especially important: it's how dbt Wizard decides when to apply the skill automatically.
* **Body**: Markdown sections explaining when to use the skill, what it does, and any conventions or constraints.
* **References** (optional): Supporting `.md` files in a `references/` subfolder for detail that would make `SKILL.md` too long.

### Example skill file

If you're new to skills, start with a small `SKILL.md` like the following example, then grow it over time:

```markdown
---

name: my-team-style

description: Apply Santi Corp's modeling conventions when editing or creating dbt models. Use when the user asks for refactors, new models, or YAML in this project.

---



# My team style



## When to use



Use this skill whenever you are changing SQL or YAML under `models/` and the user did not override these rules.



## Conventions



- Staging models use prefix `stg_` and live in `models/staging/`.

- Facts and dimensions use `fct_` and `dim_` prefixes respectively.

- Document new columns in the same PR as the model change.



## Optional detail



For edge cases, read `references/naming-conventions.md` in this skill folder before proposing renames.
```

For a full production-style example, refer to dbt's [`adding-dbt-unit-test` skill](https://github.com/dbt-labs/dbt-agent-skills/blob/main/skills/dbt/skills/adding-dbt-unit-test/SKILL.md).

## Folder layout

```text
.agents/

  skills/

    my-team-style/

      SKILL.md                      ← required

      references/                   ← optional: extra detail Wizard loads when needed

        naming-conventions.md

        sql-patterns.md
```

The `references/` subfolder is for supporting material that would make `SKILL.md` too long. dbt Wizard reads reference files when the skill is active and the task is relevant.

## Use a skill

dbt Wizard applies skills automatically when it detects a match between the skill's `description` and your task. You can also invoke a skill explicitly:

Reference the skill by name in your prompt:

```text
Use my-team-style to refactor fct_orders.
```

Or point to the file directly with `@`:

```text
@.agents/skills/my-team-style/SKILL.md — apply these conventions to the new model.
```

## Global skills (CLI only)

If you use the CLI, you can store skills in `~/.agents/skills/` to make them available across all your dbt projects. This is useful for personal conventions you want everywhere:

\~/.agents/skills/

```text
personal-defaults/

SKILL.md
```

If a project skill and a global skill use the same name, the project skill takes precedence.

## Built-in dbt skills

dbt Wizard ships with skills from [dbt Agent Skills](https://github.com/dbt-labs/dbt-agent-skills), maintained by dbt Labs and the community. These capture analytics engineering knowledge for common workflows and are always available. The agent loads the relevant skill automatically when your prompt matches its use case.

The following skills all ship bundled with dbt Wizard. You don't call them directly as the agent loads whichever one best matches your prompt. Refer to the [dbt Agent Skills repository](https://github.com/dbt-labs/dbt-agent-skills) for installation in other AI clients, contributing new skills, and the latest catalog.

| Skill                                           | What it does                                                                 |
| ----------------------------------------------- | ---------------------------------------------------------------------------- |
| `using-dbt-for-analytics-engineering`           | Build and modify dbt models, debug errors, explore data sources, write tests |
| `adding-dbt-unit-test`                          | Add unit tests for dbt models; practice test-driven development              |
| `building-dbt-semantic-layer`                   | Create semantic models, metrics, and dimensions with MetricFlow              |
| `answering-natural-language-questions-with-dbt` | Answer business questions by querying the semantic layer                     |
| `working-with-dbt-mesh`                         | Implement dbt Mesh governance and cross-project collaboration                |
| `troubleshooting-dbt-job-errors`                | Diagnose and resolve dbt platform job failures                               |
| `configuring-dbt-mcp-server`                    | Set up the dbt MCP server for Claude, Cursor, or VS Code                     |
| `fetching-dbt-docs`                             | Look up dbt documentation efficiently                                        |
| `running-dbt-commands`                          | Run dbt CLI commands with correct flags, selectors, and parameter formats    |

### Migration (one-off use)

These skills are for migration projects rather than everyday sessions:

| Skill                                    | What it does                               |
| ---------------------------------------- | ------------------------------------------ |
| `migrating-dbt-core-to-v2`               | Migrate dbt projects from dbt v1 to dbt v2 |
| `migrating-dbt-project-across-platforms` | Migrate dbt projects across data platforms |

Built-in skills are updated with each dbt Wizard release. Custom skills with the same name take precedence.

## Tips

* **Keep `SKILL.md` focused.** One skill per concern (style guide, testing conventions, deployment workflow). Smaller skills are loaded more reliably than large monolithic ones.
* **Use `description` to control when dbt Wizard activates the skill.** A precise description ("Use when creating or editing models in models/marts/") means the skill fires when relevant, not on every prompt.
* **Start a new session after adding or editing a skill.** Skills are discovered at session start — mid-session changes aren't picked up until you start a new chat.
* **Share skills across projects**: To share skills across projects in v2, [ship them in a dbt package](./package-skills.md?version=2) and install it with `dbt deps`. Refer to [Skills from dbt packages](./package-skills.md?version=2). For personal skills you want across all your local projects, use \~/.agents/skills/.

## Related docs

* [dbt Wizard in Studio IDE](./wizard-ide.md)
* [Use skills in the dbt platform](./wizard-platform-skills.md)
* [Installing agent skills from dbt packages](./package-skills.md)
* [How dbt Wizard works](./wizard-how-it-works.md)
* [dbt Wizard CLI overview](./wizard-cli.md)
