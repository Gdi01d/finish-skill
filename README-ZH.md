# Codex Finish Skill 中文说明

`finish` 是一个用于 Codex 的阶段收尾 skill。它适合在一个功能、模块、修复、文档整理或开发阶段完成后使用，帮助 Codex 做最后的状态检查、文档同步、交接信息整理和长期记忆更新。

它的核心目的不是继续开发新功能，而是把当前阶段的真实状态整理清楚，方便你下次继续工作，或者交给另一个 Codex 会话、同事、远程 agent 接手。

## 适合解决什么问题

当你完成一段开发后，经常会遇到这些问题：

- 不确定当前 Git 工作区有哪些改动。
- 忘记哪些测试已经跑过，哪些还没验证。
- `README.md`、`PROJECT_HANDOFF.md`、`task_plan.md`、`progress.md` 之类的文件和真实代码状态不一致。
- 文档里堆了太多历史记录，新会话一打开上下文就很混乱。
- 重要决策没有保存，下次继续时又要重新解释。
- 不确定这个阶段是否可以作为一个稳定基线。

`finish` skill 的作用就是在开发结束时，把这些事情用一个保守、可控、最小改动的流程处理掉。

## 核心原则

这个 skill 的设计非常保守：

- 不默认写业务代码。
- 不默认重构。
- 不默认新增依赖。
- 不默认提交 Git commit。
- 不把假设写成事实。
- 不保存 API key、token、私信、用户数据等敏感信息。
- 只更新和当前阶段收尾直接相关的文档、计划和记忆。

它更像一个阶段验收和交接助手，而不是一个自动开发工具。

## 安装方式

把整个 `finish` 文件夹复制到 Codex 的 skills 目录中。

Windows 示例：

```powershell
Copy-Item -Recurse .\finish D:\Codex\.codex\skills\finish
```

如果你是从这个 GitHub repo 下载的，可以把 repo 里的内容放到：

```powershell
D:\Codex\.codex\skills\finish
```

最终目录结构应该类似：

```text
D:\Codex\.codex\skills\finish
├── SKILL.md
├── README.md
├── README-ZH.md
└── agents
    └── openai.yaml
```

其中最重要的是：

```text
SKILL.md
```

Codex 会读取这个文件来理解 skill 的名称、触发方式和执行流程。

## 使用方式

在 Codex 中输入：

```text
/finish
```

也可以用自然语言触发，例如：

```text
帮我 finish 这个阶段
```

```text
收尾一下当前任务
```

```text
整理当前开发阶段的交接文档
```

```text
close out this phase
```

## 它会做什么

### 1. 先检查 Git 状态

`finish` 会先运行类似下面的检查：

```powershell
git status
```

如果工作区已经有未提交改动，它会先报告这些改动，避免把旧改动、新改动、用户手动改动混在一起。

它不会默认执行：

```powershell
git reset --hard
git checkout --
git commit
```

除非用户明确要求。

### 2. 轻量验证当前阶段

它会根据当前项目情况做最低限度验证，例如：

- 编译是否通过。
- 关键页面是否能打开。
- 关键导入是否正常。
- 当前阶段的核心功能是否可用。

它不会默认重新跑完整历史测试，除非当前阶段确实需要。

### 3. 检查 Git diff 范围

它会查看当前改动范围，判断是否有不相关文件被改动。

典型命令：

```powershell
git diff --stat
```

如果发现可疑范围，例如误改了配置、数据文件、认证逻辑、部署配置，它会先报告风险。

### 4. 检查文件边界和敏感数据

它会关注是否意外触碰了这些内容：

- 私密配置。
- API key 或 token。
- 用户数据。
- Telegram session。
- 私信内容。
- 数据库文件。
- 与当前任务无关的模块。

如果发现敏感内容，应该停止上传、提交或保存记忆。

### 5. 更新交接和计划文件

如果项目中存在这些文件，它会按需更新：

```text
START_HERE.md
PROJECT_HANDOFF.md
task_plan.md
findings.md
progress.md
```

更新原则是保持短、准、当前有效。

它不会把大量历史聊天记录、重复日志、过期计划一直追加进去。过长的历史内容应该移动到：

```text
docs/archive/
```

### 6. 对文档做一致性整理

它会检查文档是否和代码、计划、当前状态冲突。

可能会更新：

```text
README.md
docs/architecture.md
docs/decisions.md
```

但只在稳定事实发生变化时更新，不会为了好看而大改文档结构。

### 7. 更新长期记忆

如果项目使用 agentmemory，`finish` 只会保存真正值得未来会话知道的信息，例如：

- 当前阶段完成到哪里。
- 重要技术决策。
- 模块边界。
- 已知风险。
- 下一步重点。

它不会保存：

- 临时 debug 输出。
- API key。
- token。
- 私密聊天。
- 完整会话逐字稿。
- 已经过期的历史计划。

### 8. 输出收尾结论

最后它会输出一个简洁的收尾报告，通常包含：

- 已完成事项。
- 未完成事项。
- 实际运行过的验证。
- 未验证内容。
- 修改过的文件。
- Git 状态。
- 阶段是否通过。
- 是否建议作为阶段基线。
- 剩余风险。
- 下一步建议。

结论里会明确包含类似这样的判断：

```text
passed
recommended as phase baseline
```

或者：

```text
failed
not recommended as phase baseline
```

## 适合什么时候使用

推荐在这些时机使用：

- 一个功能刚做完。
- 一个 bug 修完并验证后。
- 一轮重构完成后。
- 文档整理完成后。
- 准备提交 PR 前。
- 准备换一个 Codex 会话继续前。
- 长时间开发后，需要整理当前真实状态。
- 想让新人或其他 agent 直接接手项目。

## 不适合什么时候使用

不建议把它当成这些工具：

- 自动写新功能的工具。
- 自动重构工具。
- 自动部署工具。
- 自动创建 commit 的工具。
- 自动修复所有问题的工具。

如果 `finish` 发现阻塞问题，它默认会报告问题、影响范围和建议修复方向，而不是直接扩大范围去改业务代码。

## 文件说明

```text
SKILL.md
```

主 skill 文件，包含 Codex 需要读取的描述、触发条件、工作流程、保护规则和输出格式。

```text
agents/openai.yaml
```

Codex UI 元数据，例如显示名称、简介、品牌颜色和默认提示。

```text
README.md
```

英文 GitHub 说明。

```text
README-ZH.md
```

中文完整说明，也就是当前文件。

## 上传到 GitHub 的建议

建议把这个 skill 单独做成一个 repo，例如：

```text
codex-finish-skill
```

推荐 GitHub repo 结构：

```text
codex-finish-skill
├── SKILL.md
├── README.md
├── README-ZH.md
├── .gitignore
└── agents
    └── openai.yaml
```

初始化并上传的命令示例：

```powershell
git init
git add .
git commit -m "Initial finish skill"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/codex-finish-skill.git
git push -u origin main
```

把 `YOUR_USERNAME` 换成你的 GitHub 用户名。

## 维护建议

每次修改 skill 后，建议按这个顺序检查：

```powershell
git status
git diff
```

确认没有敏感内容后再提交：

```powershell
git add .
git commit -m "Update finish skill"
git push
```

如果你改了工作流程，建议同步更新：

- `SKILL.md`
- `README.md`
- `README-ZH.md`

这样别人从 GitHub 安装时，不会只看到代码却看不懂用途。

## 安全提醒

公开上传前，请确认不要包含：

- API key。
- GitHub token。
- OpenAI key。
- 私人路径中的敏感项目名。
- 公司内部信息。
- 用户资料。
- 私信内容。
- 数据库文件。
- `.env` 文件。

可以用下面的命令做基础扫描：

```powershell
rg -n -i "token|secret|api_key|apikey|password|github_pat|ghp_|OPENAI_API_KEY" .
```

如果有命中，不要马上上传，先确认是不是示例文本还是实际凭证。

