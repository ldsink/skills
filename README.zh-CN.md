# Agent Skills

[English](README.md) | 简体中文

面向编程智能体的技能集合。每个技能都可以按需安装到当前项目，也可以全局安装，供多个项目使用。

## 技能目录

点击技能名称，查看适用场景、使用条件和操作步骤。

| 技能                                                         | 适用场景                                                                                                                                             |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| [maintain-linux-hosts](skills/maintain-linux-hosts/SKILL.md) | 通过 SSH 巡检 Linux 主机，按需回填汇总表。常规巡检默认更新软件包，满足条件时自动限制当前账户的密码和 RSA 登录，重启 SSH 服务并复验。可指定只读巡检。 |

## 安装及更新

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
