# Finish Skill 中文说明

`finish` 是一个用于 Codex 的阶段收尾 skill。它适合在完成一个功能、模块、修复、文档整理或开发阶段后使用，用来检查真实状态、同步交接信息、整理计划文件、更新项目文档，并保存少量长期有用的项目记忆。

它的重点不是继续开发，而是帮助你确认：当前阶段完成了什么、还剩什么、验证过什么、风险在哪里，以及是否可以作为下一阶段的稳定基线。

## 它解决什么问题

- Git 工作区有没有未提交或不相关改动。
- 当前阶段是否做过必要验证。
- 计划文件和真实项目状态是否一致。
- 交接文档是否足够短、准、可接手。
- README、架构文档、决策记录是否需要同步。
- 重要结论是否需要写入长期记忆。
- 当前阶段是否可以明确判定为 `passed` 或 `failed`。

## 配套 Skills

`finish` 是一个编排型 skill，会协调这些配套 skill：

- `planning-with-files-zh`
- `project-manager-senior`
- `neat-freak`
- `remember`
- `recall`

本仓库已经把它们放在 `bundled-skills/` 中。别人安装时，如果本机没有这些 skill，可以一起复制到 Codex skills 目录。

## 安装

推荐结构：

```text
D:\Codex\.codex\skills
├── finish
├── planning-with-files-zh
├── project-manager-senior
├── neat-freak
├── remember
└── recall
```

复制根目录的 `SKILL.md` 和 `agents/` 到：

```text
D:\Codex\.codex\skills\finish
```

再把 `bundled-skills/` 里的配套 skill 复制到：

```text
D:\Codex\.codex\skills
```

## 使用

在 Codex 输入：

```text
/finish
```

也可以说：

```text
帮我 finish 这个阶段
收尾一下当前任务
整理当前开发阶段的交接文档
```

## 默认工作流程

1. 检查 Git 状态。
2. 轻量验证当前阶段。
3. 检查 Git diff 范围。
4. 检查文件边界和敏感数据。
5. 同步交接、计划、进度文件。
6. 做文档一致性整理。
7. 必要时更新长期记忆。
8. 输出收尾总结、验证记录、剩余风险和下一步建议。

## 安全原则

`finish` 默认不会：

- 写业务代码。
- 新增依赖。
- 重构项目。
- 自动提交 commit。
- 扩大任务范围。
- 保存 API key、token、私信、用户数据或私有配置。

如果发现阻塞问题，它会先报告问题、影响范围和建议修复方向，而不是直接继续扩大修改。

