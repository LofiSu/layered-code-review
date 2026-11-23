# Layered Code Review

Layered Code Review 是面向 AI 编码助手的代码审查 skill，帮助开发者产出有证据、对应到具体提交的审查报告；采用 MIT 许可证，兼容 Claude Code、Cursor、OpenCode 和 Codex。

## 用途

Layered Code Review 是适用于 Claude Code、Cursor、OpenCode 和 Codex 的可复用代码审查 skill。它分阶段审查变更，记录带文件与行号的问题，并生成对应到审查提交的结构化报告。

## 快速开始

在要接受审查的项目中，按[安装](#安装)步骤添加 skill，再用[用法](#用法)中的示例提示让 Claude Code 审查。

## 功能

- 兼容 Claude Code、Cursor、OpenCode 和 Codex；文中提供的非交互安装命令面向 Claude Code。
- 先运行当前环境允许的检查，再请人审查；明确区分通过、受阻和未运行的检查。
- 把发现问题与尝试反证分开。没有独立的新上下文时，会说明审查与反证并不独立。
- 按 **Important**、**Nit** 和 **Pre-existing** 分类报告问题，写明触发条件、文件与行号、影响和证据；未经验证的疑点会明确标注。
- 每份报告都对应到审查时的 head SHA。复审聚焦新 diff 和仍未解决的重要问题，不重复照搬未变的结论。
- 默认只生成报告，不代表获准修改代码、发布 PR 评论、批准或合并 PR，也不代表可修改仓库保护规则。
- 0.1.0 版提供[skill 正文](skills/layered-code-review/SKILL.md)、[提示示例](skills/layered-code-review/references/invocations.md)、[报告示例](skills/layered-code-review/references/example-report.md)、Python 校验器和回归测试。校验器与测试只使用 Python 标准库；GitHub Actions 以 `contents: read` 权限运行这些检查，不具备仓库写权限。

## 安装

先查看 CLI 能发现哪些 skill：

```bash
npx skills add LofiSu/layered-code-review --list
```

在当前项目中为 Claude Code 安装：

```bash
npx skills add LofiSu/layered-code-review --skill layered-code-review -a claude-code -y
```

CLI 会把 skill 复制到 `.claude/skills/layered-code-review/SKILL.md`，并将 `references/` 放在旁边，同时在接收项目根目录写入 `skills-lock.json`。以上命令使用默认分支。要固定到某次提交，请使用完整 SHA，例如 `npx skills add LofiSu/layered-code-review@<sha> --skill layered-code-review -a claude-code -y`。

也可以从本仓库克隆目录手动安装：将 `PROJECT` 设为要加载 skill 的项目，再运行：

```bash
mkdir -p "$PROJECT/.claude/skills"
cp -R skills/layered-code-review "$PROJECT/.claude/skills/layered-code-review"
```

## 用法

在 Claude Code 中提出审查请求，并说明需要遵守的边界。例如：

```text
用 layered-code-review 审查这个 PR。运行当前环境允许的检查，然后写出报告。不要改文件、发评论、批准或合并。
```

更多请求示例见[提示示例](skills/layered-code-review/references/invocations.md)。[报告示例](skills/layered-code-review/references/example-report.md)仅展示格式，不是一次真实审查。

要检查本仓库，可运行：

```bash
python3 scripts/validate_skill.py
python3 -m unittest discover -s tests -v
```

## 配置

不需要环境变量或项目专用配置。skill 遵循仓库已有规则，只运行当前会话允许的检查和操作。审查本身不会授予修改文件、发布评论、批准、合并或更改仓库保护规则的权限。

## 许可证

[MIT](LICENSE)（`SPDX-License-Identifier: MIT`）。Copyright (c) 2026 LofiSu。

## 联系

项目相关问题请联系 [GitHub 上的 LofiSu](https://github.com/LofiSu)。
