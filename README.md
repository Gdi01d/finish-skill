# Finish Skill / 阶段收尾 Skill

`finish` 是一个用于 Codex 的阶段收尾 skill。它适合在一个功能、模块、修复、文档整理或开发阶段完成后使用，帮助 Codex 检查当前状态、同步交接文档、整理计划文件、更新项目文档，并保存真正有长期价值的项目记忆。

它不是用来继续写新功能的工具，而是用来回答一个更重要的问题：当前阶段到底完成到什么程度，是否已经可以交接、提交或作为下一阶段的基线。

## 主要用途

- 先检查 Git 状态，避免混入用户已有改动。
- 轻量验证当前阶段，不默认重跑所有历史测试。
- 检查 diff 范围和文件边界，发现误改、越界改动或敏感数据风险。
- 更新 `START_HERE.md`、`PROJECT_HANDOFF.md`、`task_plan.md`、`findings.md`、`progress.md` 等交接和计划文件。
- 对 README、架构文档、决策记录做最小必要同步。
- 把重要阶段状态、技术决策、风险和下一步重点保存到长期记忆。
- 输出明确结论：`passed` / `failed`，以及是否 `recommended as phase baseline`。

## 配套 Skills

这个 `finish` skill 是用 skill-creator 设计的编排型 skill，会协调几个更专门的 skill。为了别人安装后也能使用完整流程，本仓库已把这些配套 skill 放在 `bundled-skills/` 中：

- `planning-with-files-zh`：维护 `task_plan.md`、`findings.md`、`progress.md`。
- `project-manager-senior`：做轻量阶段验收、范围控制和基线判断。
- `neat-freak`：检查文档、规则、文件分类和记忆是否与项目真实状态一致。
- `remember`：保存少量长期有用的项目记忆。
- `recall`：在需要时读取历史记忆，避免重复解释上下文。

如果你的 Codex 环境已经有这些 skill，可以只安装根目录的 `finish`。如果没有，建议把 `bundled-skills/` 里的配套 skill 一起复制到 Codex skills 目录。

## 安装

推荐安装结构：

```text
D:\Codex\.codex\skills
├── finish
│   ├── SKILL.md
│   └── agents
│       └── openai.yaml
├── planning-with-files-zh
├── project-manager-senior
├── neat-freak
├── remember
└── recall
```

如果从本仓库安装，可以这样复制：

```powershell
Copy-Item -Recurse .\SKILL.md,.\agents D:\Codex\.codex\skills\finish\
Copy-Item -Recurse .\bundled-skills\* D:\Codex\.codex\skills\
```

如果目标目录不存在，先创建：

```powershell
New-Item -ItemType Directory -Force D:\Codex\.codex\skills\finish
```

## 使用

在 Codex 中输入：

```text
/finish
```

也可以用自然语言：

```text
帮我 finish 这个阶段
收尾一下当前任务
整理当前开发阶段的交接文档
close out this phase
```

## 工作流程

`finish` 会按保守顺序执行：

1. 检查 Git 状态。
2. 轻量验证当前阶段。
3. 查看 diff 范围。
4. 检查文件边界和敏感数据。
5. 同步交接、计划和进度文件。
6. 做文档一致性整理。
7. 必要时更新长期记忆。
8. 输出阶段收尾总结、验证结果、剩余风险和下一步建议。

默认情况下，它不会提交 commit、不会新增依赖、不会重构代码、不会扩大任务范围。如果发现阻塞问题，它会先报告问题、影响范围和建议修复方向。

## 文件结构

```text
finish-skill
├── SKILL.md
├── README.md
├── README-ZH.md
├── agents
│   └── openai.yaml
└── bundled-skills
    ├── planning-with-files-zh
    ├── project-manager-senior
    ├── neat-freak
    ├── remember
    └── recall
```

## 安全边界

这个 skill 会避免保存或扩散敏感内容，包括 API key、token、私信、用户数据、数据库文件、私有配置和无关项目文件。它只把已验证的事实写入文档或记忆，不把假设当成事实。

---

## English

`finish` is a Codex skill for closing out a completed development phase, module, fix, or documentation pass.

It is a workflow orchestrator, not a feature-development command. It helps Codex check the current Git state, run lightweight validation, review file boundaries, update compact handoff and planning notes, reconcile documentation, and save only durable project memory.

### What It Includes

This repository also bundles the supporting skills used by the finish workflow:

- `planning-with-files-zh` for task plans, findings, and progress notes.
- `project-manager-senior` for lightweight phase acceptance and baseline judgment.
- `neat-freak` for documentation and memory consistency checks.
- `remember` for durable memory updates.
- `recall` for retrieving memory context when needed.

### Usage

Invoke it in Codex with:

```text
/finish
```

or ask Codex to close out the current phase.

By default, this skill does not commit, add dependencies, refactor product code, or expand the task scope. It reports blockers and risks first, then waits for explicit approval before any broader fix.

