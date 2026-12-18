# Agent Skills

[English](README.md) | 简体中文

可按需安装的 Agent 技能集合。每个技能独立存放在 `skills/<name>/SKILL.md`。

## 远程 Linux 节点维护

[maintain-remote-nodes](skills/maintain-remote-nodes/SKILL.md) 用于节点巡检、上线验收和滚动维护。默认只读，使用已有的 SSH 配置和权限。完整巡检会查看认证日志并提示可疑入侵迹象，默认检查最近 24 小时，也可指定时间段。

可按需关闭 Debian/Ubuntu 系列系统的登录推广提示，或在 Fedora/RHEL 系列系统上移除 Cockpit。

## 安装

从仓库根目录安装到当前项目，也可以在其他项目中将 `.` 换成本仓库的绝对路径。

```sh
npx skills add . --skill maintain-remote-nodes
```

从 GitHub 安装到当前用户的全局技能目录。

```sh
npx skills add ldsink/skills --skill maintain-remote-nodes --global --copy
```

## 使用示例

在 Codex 中使用时，将示例中的 SSH 别名替换为实际目标。

> 用 $maintain-remote-nodes 只读巡检 web-01 和 web-02，磁盘使用率超过 85% 时提醒我，逐台列出未验证的项目。

> 用 $maintain-remote-nodes 检查 db-01 的时间同步，报告当前上游和最近的同步结果。

## 许可证

本仓库采用 [MIT 许可证](LICENSE)。
