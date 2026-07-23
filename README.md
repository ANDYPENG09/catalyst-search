# catalyst-search · Skill

> A bilingual **catalysis literature search skill** for AI agents. | 面向 AI 智能体的双语**催化文献检索技能**。

## 简介 | Introduction

**中文**：催化领域文献检索技能。根据催化剂主题 / 反应类型 / 材料体系，从开放网络（ScienceDirect / arXiv / OpenAlex / Google Scholar）检索并整理相关文献，输出结构化文献矩阵（标题 / 作者 / 期刊 / 年份 / DOI / 反应类型 / 催化剂体系 / 关键指标 / OA状态 / 摘要要点）+ 支撑结论 + 验证建议。优先高影响因子期刊、高被引、近 5–10 年文献；引用采用 GB/T 7714。可与 [catalyst-design](https://github.com/ANDYPENG09/catalyst-design) 协作——本技能的结构化输出即作为 catalyst-design 的输入。

**English**: A catalysis literature search skill. Given a catalyst topic / reaction type / material system, it retrieves and organizes relevant papers from the open web (ScienceDirect / arXiv / OpenAlex / Google Scholar) into a structured literature matrix (title / authors / journal / year / DOI / reaction / catalyst system / key metrics / OA status / abstract highlights) + supporting conclusions + validation suggestions. Prioritizes high-IF, highly cited, recent (5–10y) literature; cites in GB/T 7714. Pairs with [catalyst-design](https://github.com/ANDYPENG09/catalyst-design) — its output feeds directly into catalyst-design.

## 兼容性 | Compatibility

本技能遵循标准 [Agent Skills](https://github.com/anthropics/agent-skills)（`SKILL.md`）格式。
This skill follows the standard [Agent Skills](https://github.com/anthropics/agent-skills) (`SKILL.md`) format.

| 工具 Tool | 状态 Status | 说明 Note |
|---|---|---|
| Claude Code | ✅ | 原生支持 Native；`~/.claude/skills/` |
| Cursor | ✅ | `~/.cursor/skills/` |
| WorkBuddy | ✅ | SkillHub 生态 SkillHub ecosystem |
| QClaw | ✅ | OpenClaw 框架 |
| ima | ✅ | 知识号发布 |
| Codex (OpenAI) | ⚠️ | 需经 AGENTS.md 适配 Non-native; adapt via AGENTS.md |

> ⚠️ catalyst-search 需工具支持 `WebSearch` + `WebFetch`；无此工具的环境下无法检索。
> ⚠️ catalyst-search requires `WebSearch` + `WebFetch` support; cannot retrieve without them.

## 安装 | Install

**SkillHub CLI**（推荐 Recommended）：
```bash
skillhub install catalyst-search
```

**手动 Manual** — 将本仓库内容复制到对应工具的 skills 目录 / copy this repo into your tool's skills directory：
- Claude Code: `~/.claude/skills/catalyst-search/`
- Cursor: `~/.cursor/skills/catalyst-search/`

## 结构 | Structure
- `SKILL.md` — skill 入口 entry point
- `references/` — 能力边界 / capabilities，反应体系 / reaction systems
- `templates/` — GB7714 引用 / citation，文献矩阵 / literature matrix，HTML 报告 / report

## 配套 | Pairs with
[catalyst-design](https://github.com/ANDYPENG09/catalyst-design) — 催化剂设计指导技能 / catalyst design guidance skill

## License
MIT
