# Agent Skills

English | [简体中文](README.zh-CN.md)

A collection of skills for coding agents. Install only the skills you need, either for one project or across projects.

## Skill catalog

Select a skill to review its scope, prerequisites, and instructions.

| Skill                                                        | When to use it                                                                                                                                                                                                                                                       |
| ------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [maintain-linux-hosts](skills/maintain-linux-hosts/SKILL.md) | Routine Linux inspections over SSH apply package updates, adjust SSH settings, clean up Docker resources, suppress MOTD ads, remove Cockpit and restart services as needed. Host reboots are manual. Supports read-only checks and summary table updates on request. If network issues prevent a remote Docker pull, the agent can pull locally and transfer the image over SSH. |
| [review-pull-request](skills/review-pull-request/SKILL.md) | Review pull requests and merge requests, recheck fixes, and draft comments that explain the change, evidence, merge risks, and next steps. |

## Installation and updates

Before each run, `maintain-linux-hosts` checks for updates unless you skip the check. It pauses if an update is available. If a network error prevents the check, it warns you and continues with the installed version.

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
