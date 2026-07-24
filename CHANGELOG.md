# Changelog

All notable changes to **catalyst-search-skill** are documented here.
Format: [Keep a Changelog](https://keepachangelog.com/) · Versioning: [SemVer](https://semver.org/)

---

## [1.0.3] — 2026-07-24

### Fixed
- `SKILL.md`: split each bilingual section into two paragraphs — an English block first, then a separate Chinese block — so each language reads as a self-contained section instead of in-line mixed content.
- `SKILL.md` frontmatter `description`: reduced to English-only so that platform auto-imports (ClawHub, etc.) display one clean description rather than a Chinese-first bilingual block.

---

## [1.0.2] — 2026-07-24

### Removed
- `templates/report.html` (HTML report template). It caused raw HTML markup to render on the GitHub repository page and was not referenced by the skill's core logic. The `templates/` directory now contains Markdown only (GB/T 7714 citation, literature matrix), consistent with `catalyst-design-skill`.

### Added
- `CHANGELOG.md` (this file).
- README: **Related Links** section — project home, companion skill, and distribution pages (SkillHub / ClawHub) for easier navigation.
- `SKILL.md`: `homepage` metadata field and a **Project home** section linking the source repository and the companion skill.
- Docs now explicitly list supported platforms: **Claude Code, Cursor, OpenClaw, Hermes (Nous Research), WorkBuddy, QClaw, ima** — plus **Codex** via AGENTS.md adaptation. Notably, **OpenClaw and Hermes** support was added on top of the original platform set.

### Changed
- README structure notes updated to drop the "HTML report" entry.
- Version bumped to 1.0.2. (1.0.1 was an automatic SkillHub version increment caused by a listing-note edit; no content change.)

### 移除
- `templates/report.html`(HTML 报告模板)。该文件导致 GitHub 仓库页面渲染出原始 HTML 标记,且不被技能核心逻辑引用。`templates/` 现仅含 Markdown(GB/T 7714 引用、文献矩阵),与 `catalyst-design-skill` 保持一致。

### 新增
- `CHANGELOG.md`(本文件)。
- README:新增「相关链接」段——项目主页、配套技能与发布页(SkillHub / ClawHub),方便查阅。
- `SKILL.md`:新增 `homepage` 元数据字段与「项目主页」段(链接源码仓库与配套技能)。
- 文档明确列出支持平台:**Claude Code、Cursor、OpenClaw、Hermes(Nous Research)、WorkBuddy、QClaw、ima**,另支持 **Codex**(经 AGENTS.md 适配)。其中 **OpenClaw 与 Hermes** 为在原有平台基础上新增的支持。

### 变更
- README 结构说明移除 "HTML report" 条目。
- 版本号升至 1.0.2。(1.0.1 为 SkillHub 平台因修改备注自动递增,无内容变更。)

---

## [1.0.0] — 2026-07-24

### Added
- Initial public release: open-web catalysis literature search into a structured matrix (bilingual EN/CN).
- `SKILL.md` (allowed-tools: WebSearch, WebFetch) + `references/` (capabilities, reaction systems) + `templates/` (GB/T 7714 citation, literature matrix).
- Bilingual README (EN then CN) with 8-tool compatibility table; MIT LICENSE.

### 新增
- 首次公开发发布:开放网络催化文献检索 → 结构化文献矩阵(中英双语)。
- `SKILL.md`(allowed-tools:WebSearch、WebFetch)+ `references/`(能力边界、反应体系)+ `templates/`(GB/T 7714 引用、文献矩阵)。
- 中英双语 README(先英后中)+ 8 工具兼容性表;MIT LICENSE。
