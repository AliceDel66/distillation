# Initial Source Materials

本文记录 `Distillation` 项目的第一批本地源材料。它们来自用户提供的本地 Markdown 文件，用作 fable5-style agent 设定蒸馏的初始参考。

这些文件目前不原样提交到开源仓库。原因是它们属于大体量系统设定类文本，包含第三方产品语境、工具规则、运行时约束和安全策略，许可证与再发布授权尚未确认。当前仓库只记录 manifest、结构观察和使用边界。

## Manifest

| Source file | Lines | Size | SHA-256 |
| --- | ---: | ---: | --- |
| `claude-fable-5(1).md` | 3,825 | 187,672 bytes | `e9af7d784b2c6e6f5027c5cb6290076e8313c5bc88e50dc9dae56d8dfb87f1b2` |
| `claude-design(1).md` | 7,009 | 310,792 bytes | `a71a0e224a7e5fe58070b121e23faf5d76466b109fadede0f63defd138e14304` |

## Observed Structure

### `claude-fable-5(1).md`

这份材料更接近通用 assistant / coding-adjacent agent 的完整运行设定。它覆盖模型身份、产品信息、安全拒绝、语气格式、用户记忆、工具选择、连接器、artifact、可视化、搜索、地图、天气、体育、文件展示、浏览和工具注册等内容。

可蒸馏的重点不是具体产品声明，而是这些行为层：

- Identity and product boundary
- Refusal and safety handling
- Tone and formatting
- User wellbeing and legal/financial boundaries
- Memory and user-edit handling
- Connector and MCP selection policy
- Artifact and visualization routing
- Image search decision rules
- Tool registry reference style
- Copyright and source-use constraints

### `claude-design(1).md`

这份材料更接近设计 artifact 生产环境的 agent 设定。它以 HTML / Design Components 为核心，覆盖运行时上下文、设计系统、技能注入、直接编辑、文件路径、提问、验证、web search、GitHub、内容安全、工具、starter components，以及 deck、doc、prototype、frontend design、PPTX、PDF、standalone HTML、Canva handoff 等技能。

可蒸馏的重点包括：

- Designer-as-agent operating role
- Runtime context handling
- Design system discovery
- File and project boundary rules
- Question-asking policy
- Visual verification requirements
- Design Components authoring constraints
- Starter component reuse
- Deck / document / prototype workflows
- Export and handoff workflows
- Copyright and brand recreation boundaries

## Open Source Handling

当前处理策略：

- 不把 raw source 全文纳入 Git
- 不在 README 或模板中复写长段原文
- 只记录文件级 metadata 和结构分析
- 蒸馏产物使用本项目自己的表达
- 对第三方产品名称只做事实性描述，不暗示官方关系

如果后续确认这些源材料可以公开再发布，可以把原文放入 `sources/raw-cleared/` 或其他明确目录，并在同级补充许可说明。否则，蒸馏文档应只保留行为规则、结构映射和必要的短引用。

## Distillation Targets

第一批建议产物：

| Target | Output path | Purpose |
| --- | --- | --- |
| Distillation handbook | `docs/distillation-handbook.md` | 规定 ZCode、Codex 等工具执行蒸馏时必须遵守的流程 |
| General fable5 profile template | `templates/fable5-agent-profile.md` | 为所有工具蒸馏提供统一结构 |
| Claude-style general agent draft | `agents/claude/general.md` | 提炼通用 assistant / connected-app agent 行为 |
| Claude-style design agent draft | `agents/claude/design.md` | 提炼设计 artifact agent 行为 |
| Behavior matrix | `comparisons/fable5-behavior-matrix.md` | 比较不同工具设定的行为维度 |

## Review Checklist

每次从这些材料产出新 profile 前，先检查：

- 是否保留了行为规则，而不是照搬原文
- 是否删除了特定产品的未验证声明
- 是否移除了私有路径、账号、密钥、个人数据
- 是否明确区分事实、推断和项目改写
- 是否符合本仓库 MIT License 的开源边界
