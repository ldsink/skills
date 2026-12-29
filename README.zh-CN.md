# Agent Skills

[English](README.md) | 简体中文

面向编程智能体的技能集合。每个技能都可以按需安装到当前项目，也可以全局安装，供多个项目使用。

## 技能目录

点击技能名称，查看适用场景、使用条件和操作步骤。

| 技能                                                         | 适用场景                                                                                                                                                                              |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [maintain-linux-hosts](skills/maintain-linux-hosts/SKILL.md) | 通过 SSH 巡检 Linux 主机，默认更新软件包，按条件调整 SSH、清理 Docker 资源、关闭 MOTD 广告、移除 Cockpit 并重启必要服务。整机重启仅提醒用户手动执行。支持只读巡检及按要求回填汇总表。远端因网络问题无法拉取 Docker 镜像时，可在本地拉取并通过 SSH 传到远端导入。 |
| [review-pull-request](skills/review-pull-request/SKILL.md) | 评审或复审 PR 和 MR，核对修复结果，撰写说明改动、判断依据、合入风险和下一步的评审评论。 |

## 安装及更新

除非你指定跳过，`maintain-linux-hosts` 每次运行前都会检查更新。发现新版时暂停并提示更新，因网络问题检查失败时会提示并继续使用当前版本。

运行以下命令，从 GitHub 选择技能并为当前用户全局安装。

```sh
npx skills add --global ldsink/skills
```

运行以下命令，更新从本仓库全局安装的所有技能。

```sh
npx skills update --global --source ldsink/skills
```

也可以用 `--skill` 指定目录中的技能名称。以下示例为当前用户全局安装指定技能。

```sh
npx skills add --global ldsink/skills --skill maintain-linux-hosts
```

从本地仓库安装时，将 `ldsink/skills` 替换为仓库根目录的路径。如果当前就在仓库根目录，可直接使用 `.`。

## 许可证

本仓库采用 [MIT 许可证](LICENSE)。
