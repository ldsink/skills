# Agent Skills

English | [简体中文](README.zh-CN.md)

A collection of skills for coding agents. Install only the skills you need, either for one project or across projects.

## Skill catalog

Select a skill to review its scope, prerequisites, and instructions.

| Skill                                                        | When to use it                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [maintain-linux-hosts](skills/maintain-linux-hosts/SKILL.md) | Inspect remote Linux hosts over SSH, investigate suspicious logins, and perform rolling maintenance. Routine inspections install package updates unless you request read-only mode. The skill can collect data for your summary table and fill it in on request. |

## Installation and updates

Run the following command to select skills from GitHub and install them globally for your user account.

```sh
npx skills add --global ldsink/skills
```

Run the following command to update all skills installed globally from this repository.

```sh
npx skills update --global --source ldsink/skills
```

To install a specific skill, pass its name from the catalog with `--skill`. The following example installs the skill globally for your user account.

```sh
npx skills add --global ldsink/skills --skill maintain-linux-hosts
```

To install from a local checkout, replace `ldsink/skills` with the path to the repository root. Use `.` if you're already in that directory.

## License

This repository is licensed under the [MIT License](LICENSE).
