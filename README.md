# Agent Skills

English | [简体中文](README.zh-CN.md)

A collection of skills for coding agents. Install only the skills you need, either for one project or across projects.

## Skill catalog

Select a skill to review its scope, prerequisites, and instructions.

| Skill | When to use it |
| --- | --- |
| [maintain-linux-hosts](skills/maintain-linux-hosts/SKILL.md) | Inspect remote Linux hosts, review authentication logs, or perform rolling maintenance over SSH. Read-only by default. |

## Installation

Run the following command in your project to choose skills from GitHub.

```sh
npx skills add ldsink/skills
```

To install a specific skill, pass its name from the catalog with `--skill`. The following example installs a copy globally for your user account.

```sh
npx skills add ldsink/skills --skill maintain-linux-hosts --global --copy
```

To install from a local checkout, replace `ldsink/skills` with the path to the repository root. Use `.` if you're already in that directory.

## Using skills in Codex

Type `$` and select an installed skill. Describe the task, its scope, and any constraints. For example, to request a read-only inspection of two hosts, use their SSH aliases in the prompt.

> Use $maintain-linux-hosts to run read-only checks on web-01 and web-02. Flag disk usage above 85% and list anything you couldn't verify for each host.

## License

This repository is licensed under the [MIT License](LICENSE).
