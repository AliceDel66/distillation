# Distillation

> 将各大 coding 工具的 agent 设定，按照 fable5 的 Markdown 范式进行蒸馏、整理、对齐与开源沉淀。

<p align="center">
  <a href="#开源协议"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-111827.svg"></a>
  <a href="#项目状态"><img alt="Status" src="https://img.shields.io/badge/Status-Early%20Stage-2563eb.svg"></a>
  <a href="#贡献方式"><img alt="Contributions" src="https://img.shields.io/badge/Contributions-Welcome-16a34a.svg"></a>
</p>

## 项目愿景

`Distillation` 是一个开源的 agent 设定蒸馏项目。

这个项目的目标不是简单收集 prompt，也不是复制某个工具的默认系统设定。它关注的是：把不同 coding 工具中真正影响工程行为的 agent 规则拆解出来，按照统一的 fable5-style Markdown 结构重新组织，使它们更容易阅读、比较、复用、审查和持续改进。

项目预计覆盖多类 coding 工具和 agent 工作流，例如：

- Codex 风格的本地代码协作 agent
- Claude Code / Claude Desktop 风格的工程协作设定
- Cursor、Windsurf、Cline、Roo Code 等 IDE / editor agent 设定
- Repo-local `AGENTS.md`、`CLAUDE.md`、rules、skills、workflow prompts
- 面向 review、debug、frontend、security、docs、ship 等场景的专用 agent 配置

最终希望形成一套可演进的开源知识库：每个工具都有独立的 agent 设定文档，同时所有文档共享相近的结构、术语、质量标准和工程边界。

## 为什么做这个项目

coding agent 的能力并不只来自模型。很多时候，真正决定输出质量的是 agent 设定：

- 它如何读代码
- 它什么时候应该动手实现
- 它如何处理脏工作区
- 它如何做验证
- 它如何在 frontend、security、docs、review 等任务中切换工作模式
- 它如何尊重用户意图、仓库约束和开源协作边界

不同工具在这些问题上有不同默认行为。`Distillation` 希望把这些行为显式化，把散落在提示词、规则文件、工具说明和工作流经验里的隐性知识，蒸馏成可维护的 Markdown agent profile。

## 核心产物

本仓库计划沉淀以下几类内容：

| 类型 | 说明 |
| --- | --- |
| Agent Profile | 面向具体 coding 工具的 agent 设定文档 |
| Distillation Notes | 从原始规则到目标设定的分析记录 |
| Comparison Matrix | 不同工具在行为、边界、验证、协作方式上的对照 |
| Scenario Rules | 针对 review、debug、frontend、security、docs 等场景的规则 |
| Templates | 可复用的 fable5-style Markdown 模板 |
| Examples | 典型 repo-local agent 配置示例 |

## 推荐目录结构

当前项目处于初始化阶段。后续建议按下面的结构扩展：

```text
distillation/
├── README.md
├── LICENSE
├── sources/
│   └── README.md
├── docs/
│   ├── initial-source-materials.md
│   ├── codex-source-materials.md
│   ├── distillation-handbook.md
│   └── methodology.md
├── agents/
│   ├── claude/
│   │   ├── README.md
│   │   └── general.md
│   ├── codex/
│   │   ├── README.md
│   │   ├── codex-fable5.md
│   │   └── codex-design.md
│   ├── cursor/
│   │   └── rules.md
│   └── ...
├── templates/
│   └── fable5-agent-profile.md
├── notes/
│   └── distillation-log.md
└── comparisons/
    └── tool-behavior-matrix.md
```

这不是强制结构。它的目的只是让每类内容有清晰的位置，避免项目后期变成难以检索的 prompt 堆。

## 蒸馏方法

每个工具的 agent 设定建议按同一套流程整理。

### 1. 收集原始材料

原始材料可以包括：

- 官方文档中公开的 agent 使用建议
- repo-local `AGENTS.md`、`CLAUDE.md`、rules 文件
- 用户实际工作流中验证过的规则
- 工具支持的 MCP、skills、plugins、browser、terminal、review 等能力说明
- 典型失败案例和修复后的规则沉淀

### 2. 拆解行为层

把原始材料拆成可比较的行为维度：

| 维度 | 关注问题 |
| --- | --- |
| Identity | agent 应该扮演什么工程角色 |
| Autonomy | 什么时候直接执行，什么时候询问用户 |
| Repository Discovery | 如何读仓库、定位代码、理解架构 |
| Editing Rules | 如何改文件，如何保护用户已有改动 |
| Verification | 如何选择测试、构建、lint、运行时验证 |
| Communication | 如何汇报进展、结果和风险 |
| Safety | 如何处理权限、隐私、安全和破坏性操作 |
| Special Workflows | review、debug、frontend、security、docs、ship 等专项流程 |

### 3. 对齐 fable5-style Markdown

每份设定文档尽量采用一致结构：

```text
# Tool / Agent Name

## Core Identity
## Work Ethic
## Progressive Due Diligence
## Repository Discovery
## File Editing Rules
## Git Rules
## Verification
## Tool Use
## Communication
## Safety And Boundaries
## Frontend Defaults
## Documentation Defaults
## Completion Checklist
```

结构一致后，不同工具之间才容易做横向比较，也更容易做二次编辑。

### 4. 标注来源和边界

每份蒸馏文档都应该写清楚：

- 哪些内容来自公开资料
- 哪些内容来自实际工程经验
- 哪些内容是为了适配目标工具而重新表达
- 哪些能力依赖具体运行环境
- 哪些行为只是建议，不是工具官方保证

这样可以降低误用风险，也方便后续协作者审查。

## 项目状态

当前状态：初始化阶段。

已完成：

- 建立项目定位
- 绑定 GitHub 远程仓库
- 添加开源 README
- 添加 MIT License
- 记录第一批本地源材料 manifest
- 添加 fable5-style agent profile 模板
- 添加 agent 设定蒸馏手册
- 添加 Claude general agent profile 草案
- 添加 Codex Fable5 与 Codex Design profile 草案

计划推进：

- 建立 Claude design agent profile 草案
- 增加不同 coding 工具的行为对照表
- 形成贡献规范和文档审查标准

## 初始材料

第一批源材料已记录在 [docs/initial-source-materials.md](./docs/initial-source-materials.md)。

Codex 蒸馏源材料已记录在 [docs/codex-source-materials.md](./docs/codex-source-materials.md)。

仓库不会默认提交未经授权的 raw prompt 或私有系统设定。原始材料处理规则见 [sources/README.md](./sources/README.md)。如果需要本地保留 raw 文件，请放入被忽略的 `sources/raw/` 目录。

## 蒸馏手册

所有 coding 工具都应按 [docs/distillation-handbook.md](./docs/distillation-handbook.md) 执行蒸馏。这个手册定义了输入包、目录边界、manifest、行为抽取、fable5-style 归一化、质量门槛和 ZCode 执行规范。

如果用智谱 ZCode 执行蒸馏，请先把手册中的“ZCode 任务说明模板”复制给 ZCode，再指定源材料 manifest 和目标输出路径。

## 如何使用

如果你只是想阅读某个工具的 agent 设定：

1. 进入 `agents/<tool-name>/`
2. 阅读对应 Markdown 文件
3. 对照 `comparisons/` 中的矩阵理解它和其他工具的差异

如果你想基于本项目创建自己的 repo-local agent 规则：

1. 阅读 [docs/distillation-handbook.md](./docs/distillation-handbook.md)
2. 从 `templates/` 复制最接近的模板
3. 删除不适用于你的工具或仓库的部分
4. 补充你的真实工作流、验证命令和安全边界
5. 把最终规则放入目标仓库的 `AGENTS.md`、`CLAUDE.md` 或工具指定配置文件

## 已有 Profiles

| Tool | Profile | Status | Description |
| --- | --- | --- | --- |
| Claude | [general](./agents/claude/general.md) | draft | 通用 assistant、memory、connector、search、artifact、安全与版权边界 |
| Codex | [codex-fable5](./agents/codex/codex-fable5.md) | draft | 本地工程协作、P1/P2/P3、工具真实使用、验证和交付 |
| Codex | [codex-design](./agents/codex/codex-design.md) | draft | 视觉、前端、原型、文档、设计系统和 handoff 规则 |

## 贡献方式

欢迎提交 issue、pull request 或讨论建议。贡献内容可以包括：

- 新增某个 coding 工具的 agent profile
- 改进已有 profile 的结构、表达或边界说明
- 补充不同工具的行为对照
- 增加真实项目中的使用经验
- 修正不准确、不清晰或容易误导的规则

提交贡献时请尽量遵守以下原则：

- 不提交未获授权的私有系统提示词或机密配置
- 不把工具输出中的敏感信息、token、账号、内部路径写入仓库
- 对外部资料保留来源说明
- 区分事实、经验判断和项目自己的改写
- 保持 Markdown 可读、可 diff、可长期维护

## 质量标准

一份合格的 agent 设定文档应该满足：

- 能让新读者快速理解这个 agent 的工作边界
- 能让工程师直接迁移到真实仓库中使用
- 能明确说明什么时候该执行、什么时候该询问
- 能保护用户已有改动和敏感信息
- 能覆盖实现、验证、汇报、失败处理和安全边界
- 不依赖模糊口号，而是给出可执行的行为规则

## 开源协议

本项目采用 [MIT License](./LICENSE) 开源。

除非单独声明，本仓库中的原创文档、模板、示例和项目维护内容均按 MIT License 发布。你可以自由使用、复制、修改、合并、发布、分发、再授权或用于商业项目，但需要保留原始版权声明和许可证声明。

请注意：

- 各 coding 工具名称、商标和品牌归其各自所有者所有
- 本项目不是任何第三方 coding 工具的官方项目
- 不应提交或传播未获授权的私有提示词、内部规则、密钥或敏感信息
- 对第三方资料的引用应遵守其原始许可证和使用条款

## 免责声明

本项目提供的是 agent 设定、规则整理和工程协作经验，不保证适用于所有模型、工具版本或运行环境。不同工具的能力、权限、插件系统和安全边界会变化，使用前请结合你的项目实际情况进行审查和验证。

如果你把本项目中的规则用于生产仓库，请先在低风险分支或测试仓库中验证行为，再迁移到关键项目中。
