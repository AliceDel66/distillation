# Claude Profiles

本目录存放从 Claude 风格源材料中蒸馏出的 agent profile。

## Files

| File | Status | Purpose |
| --- | --- | --- |
| [general.md](./general.md) | draft | 通用 assistant / connected-app agent 行为设定 |

## Source Boundary

当前 profile 基于 [docs/initial-source-materials.md](../../docs/initial-source-materials.md) 中记录的本地源材料。raw 文件保留在 `sources/raw/`，不提交到 Git。

这里的文件不是官方 Claude 系统提示词，也不是 raw prompt 镜像。它们是按 [docs/distillation-handbook.md](../../docs/distillation-handbook.md) 重写后的开源蒸馏结果。
