# Agent Skills

[English](README.md) | 简体中文

面向编程智能体的技能集合。每个技能都可以按需安装到当前项目，也可以全局安装，供多个项目使用。

## 技能目录

点击技能名称，查看适用场景、使用条件和操作步骤。

| 技能 | 适用场景 |
| --- | --- |
| [maintain-linux-hosts](skills/maintain-linux-hosts/SKILL.md) | 通过 SSH 巡检远程 Linux 主机、排查异常登录或执行滚动维护。默认只读。 |

## 安装

在项目目录中运行以下命令，从 GitHub 选择需要安装的技能。

```sh
npx skills add ldsink/skills
```

也可以用 `--skill` 指定目录中的技能名称。以下示例将指定技能复制到当前用户的全局技能目录。

```sh
npx skills add ldsink/skills --skill maintain-linux-hosts --global --copy
```

从本地仓库安装时，将 `ldsink/skills` 替换为仓库根目录的路径。如果当前就在仓库根目录，可直接使用 `.`。

## 在 Codex 中使用

输入 `$` 选择已安装的技能，然后说明任务、范围和限制。例如，要对两台主机做只读巡检，可以在指令中写明它们的 SSH 别名。

> 用 $maintain-linux-hosts 只读巡检 web-01 和 web-02，磁盘使用率超过 85% 时提醒我，逐台列出未验证的项目。

## 许可证

本仓库采用 [MIT 许可证](LICENSE)。
