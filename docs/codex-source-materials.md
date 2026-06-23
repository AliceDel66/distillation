# Codex Source Materials

本文记录 Codex profile 蒸馏使用的源材料、边界和目标产物。

这些材料来自本机 Codex 默认规则文件和本仓库已有的 Fable5 蒸馏方法。输出产物是 `agents/codex/codex-fable5.md` 和 `agents/codex/codex-design.md`。

## Manifest

| Source | Type | Lines | Size | SHA-256 | License status | Handling rule |
| --- | --- | ---: | ---: | --- | --- | --- |
| `~/.codex/rules/codex-5.5.md` | local-rule | 240 | 10,299 bytes | `3c60656eac57bf267e8e45f69977f84bf63e7f32eaa42e82993e009e4f61cb2a` | user-local | distilled, do not mirror as official prompt |
| `~/.codex/rules/codex-design.md` | local-rule | 195 | 10,558 bytes | `dc4772b55020f97e49d29ab4040a3ec25b0e6306f3dcb5bb2db29cad88335781` | user-local | distilled, do not mirror as official prompt |
| `docs/distillation-handbook.md` | repo-method | 452 | tracked | repo file | MIT | process authority |
| `docs/initial-source-materials.md` | source-manifest | 83 | tracked | repo file | MIT | Fable5 behavior axis reference |

## Source Boundary

The Codex outputs are not official OpenAI or Codex system prompts. They are repo-local distilled profiles built from:

- the user's existing Codex native working rules
- the user's existing Codex design rules
- this repository's distillation handbook
- Fable5-style behavior axes observed from the initial source materials

Do not add current OpenAI product claims, pricing, model availability, or hosted-product limits unless verified from current official sources at the time of writing.

## Distillation Goals

| Target | Output path | Purpose |
| --- | --- | --- |
| Codex Fable5 profile | `agents/codex/codex-fable5.md` | Engineering execution profile with Fable5-style due diligence, tool realism, source boundary, and completion pressure |
| Codex Design profile | `agents/codex/codex-design.md` | Visual/frontend/design artifact profile constrained by Fable5-style source priority, product realism, QA, and IP boundaries |

## Fable5 Alignment Rules

For these Codex profiles, "Fable5" means a strict operating posture:

- act from the real workspace, not from assumptions
- complete the concrete task end to end when feasible
- use P1/P2/P3 before risky decisions
- preserve user edits and source boundaries
- search or verify unstable facts instead of guessing
- use tools for real progress, not decorative activity
- report actual changes, actual verification, and concrete residual risk
- build usable artifacts, not static-looking demos
- keep safety, copyright, and privacy constraints active

## Review Notes

The Codex general source already contained a pragmatic coding-agent profile. The Fable5 pass strengthens it by making due diligence, currentness, source handling, verification, and completion reporting more explicit.

The Codex design source already covered product UI and frontend quality. The Fable5 pass strengthens it by tying design decisions to source priority, real workflows, rendered verification, and handoff completeness.
