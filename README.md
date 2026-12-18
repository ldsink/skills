# Agent Skills

English | [简体中文](README.zh-CN.md)

A collection of agent skills you can install individually. Each skill lives in its own directory under `skills/<name>/SKILL.md`.

## Remote Linux node maintenance

Use [maintain-remote-nodes](skills/maintain-remote-nodes/SKILL.md) to inspect Linux hosts, verify new nodes before they go live, and perform rolling maintenance. It uses your existing SSH configuration and permissions. Checks are read-only by default. A full inspection reviews authentication logs for signs of intrusion over the last 24 hours unless you specify another time range.

Optional tasks include suppressing promotional login messages on Debian/Ubuntu systems and removing Cockpit on Fedora/RHEL systems.

## Installation

Run this command from the repository root to install the skill in the current project. To install it in another project, run the command there and replace `.` with the absolute path to this repository.

```sh
npx skills add . --skill maintain-remote-nodes
```

To install the skill globally for your user account from GitHub, run

```sh
npx skills add ldsink/skills --skill maintain-remote-nodes --global --copy
```

## Examples

In Codex, replace the SSH aliases in these prompts with your own.

> Use $maintain-remote-nodes to run read-only checks on web-01 and web-02. Flag disk usage above 85% and list anything you couldn't verify for each host.

> Use $maintain-remote-nodes to check time synchronization on db-01. Report the current upstream time source and the result of the last sync.

## License

This repository is licensed under the [MIT License](LICENSE).
