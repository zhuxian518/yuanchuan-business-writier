# Yuanchuan Business Writing Master · Automated Article Generator

**AI-generated 8,000–10,000-character business-analysis articles in the Yuanchuan style.** You give a topic → automatic material search → full article generation → automatic fact-checking → delivery.

[![Platform](https://img.shields.io/badge/Markdown-Skill-3B6D11)](SKILL.md)
[![License](https://img.shields.io/badge/license-Not_provided-lightgrey)](#license)

English · [中文](README.md)

[One-sentence start](#core-capabilities) · [Output tiers](#output-tiers) · [Workflow](#workflow) · [Usage example](#usage-example) · [Knowledge base](#knowledge-base) · [When to use](#when-to-use)

> This repository is a collection of Markdown Skill, modules and reference material — no standalone generator, no background jobs, no package-manager dependencies, no CLI entry point. For runtime prerequisites and delivery boundaries see [Install, dependencies & delivery boundaries](#install-dependencies--delivery-boundaries).

## Table of Contents

- [Core Capabilities](#core-capabilities)
- [Output Tiers](#output-tiers)
- [Workflow](#workflow)
- [Usage Example](#usage-example)
- [Knowledge Base](#knowledge-base)
- [When to Use](#when-to-use)
- [Important Notes](#important-notes)
- [Advanced Features](#advanced-features)
- [Expected Results](#expected-results)
- [Start Now](#start-now)
- [Install, Dependencies & Delivery Boundaries](#install-dependencies--delivery-boundaries)
- [Documentation & Maintenance](#documentation--maintenance)
- [Data & Material Rights](#data--material-rights)
- [License](#license)

## Core Capabilities

### ✨ One sentence launches a complete article

```
我想写一篇关于[公司名/事件/趋势]的商业分析文章
```

**The system automatically**:
1. ✅ Collects detailed requirements (5–8 questions to pin down direction)
2. ✅ Searches the web (filings, industry reports, in-depth coverage)
3. ✅ Generates a structured outline (framework + word-count allocation)
4. ✅ Writes the full article (8,000–10,000 characters, Yuanchuan style)
5. ✅ Fact-checks automatically (four rounds, multi-source)
6. ✅ Outputs two ways (in-chat + saved file)

### 🎨 Yuanchuan-style business writing

- **Data made vivid**: "¥271 billion" → "about ¥740 million a day"
- **Rhythm**: 7:3 long/short sentence mix, 4:6 tight/loose pacing
- **Punchlines**: one per 800 characters, 2–4 across the article
- **Philosophical lift**: from the individual case to the industry pattern

### 🔍 Strict fact-checking

- **Four-round method**: data → timeline → entities → citations
- **Multi-source verification**: cross-checked; single-source items are flagged
- **Source grading**: 5 levels (⭐⭐⭐⭐⭐ filings → ⭐ self-media)
- **Auto-correction**: clear errors are fixed automatically

## Output Tiers

| Tier | Length | Time | Best for |
|------|------|------|----------|
| Basic | 5,000–6,000 chars | 3–4 h | quick reads, time-sensitive topics |
| Advanced ⭐ | 8,000–10,000 chars | 6–8 h | deep analysis, combined research (recommended) |
| Professional | 10,000+ chars | 2–3 days | professional research, authoritative reports |

> Times and lengths above are process references, not performance guarantees; see [delivery boundaries](#install-dependencies--delivery-boundaries).

## Workflow

```mermaid
graph TD
    A[User enters topic] --> B[Stage 1: requirements]
    B --> C[5-8 questions to pin down needs]
    C --> D[Stage 2: material collection]
    D --> E[Automatic web search + verification]
    E --> F[Stage 3: outline]
    F --> G[User confirms outline]
    G --> H[Stage 4: writing]
    H --> I[Section by section + style control]
    I --> J[Stage 5: fact-checking]
    J --> K[Four systematic rounds]
    K --> L[Stage 6: output]
    L --> M[In-chat + saved file]
```

## Usage Example

### Example 1: Xiaomi Auto analysis

```
👤 我想写一篇关于小米汽车的商业分析文章

🤖 【阶段1: 需求收集】
您想研究的对象是: 小米汽车
✅ 已识别: 单一公司 | 新能源汽车行业

请选择生成级别:
a) 基础版 (5000-6000字, 3-4小时)
b) 进阶版 (8000-10000字, 6-8小时) ⭐ 推荐
c) 专业版 (10000+字, 2-3天)

👤 b

🤖 您最关心什么问题?(可多选)
a) 商业模式  b) 竞争优势  c) 发展历程  
d) 面临困境  e) 未来趋势

👤 a,b

🤖 【阶段2: 素材收集】
🔍 自动搜索中...
✅ 基础信息收集完成
✅ 核心数据收集完成 (27个数据点)
✅ 深度文章收集完成 (15篇)

【阶段3: 大纲生成】
📋 已生成详细大纲:

标题: 小米汽车亏本卖,雷军到底在下什么棋？

一、开篇引子 (300字)
二、背景铺陈 (700字)
三、正文模块1: 第一层逻辑 (1400字)
四、正文模块2: 第二层逻辑 (1300字)
五、正文模块3: 第三层逻辑 (1500字)
六、风险与挑战 (1000字)
七、结尾升华 (500字)

预计字数: 8500字

是否确认? (y/n)

👤 y

🤖 【阶段4: 内容生成】
🚀 开始生成...
✅ [1/5] 背景铺陈 (720字) 已完成
✅ [2/5] 正文模块1 (1350字) 已完成
⏳ [3/5] 正文模块2 生成中...

【阶段5: 事实核查】
🔍 四轮核查中...
✅ 数据核查: 23个数据点, 2个需修正
✅ 时间线核查: 15个时间点, 全部通过
✅ 实体核查: 20个实体, 全部通过
✅ 引用核查: 23处引用, 2处需补充来源

🔧 自动修正完成
📚 参考文献已生成 (12条)

【阶段6: 输出文章】
✅ 文章生成完成!

📊 统计:
- 总字数: 8520字
- 阅读时长: 11分钟
- 数据点: 27个 (已验证100%)
- 参考文献: 12条

[完整文章内容...]

💾 已保存: 小米汽车_战略分析_20250128.md
```

## Knowledge Base

This Skill is built on a 60,000-character deep writing methodology:

| File | Content |
|------|------|
| 01-writing-methodology.md | Title formulas, openings, body structure, closing techniques |
| 02-case-library.md | Three benchmark articles broken down paragraph by paragraph |
| 03-template-library.md | 40+ reusable templates |
| 04-fact-checking-standards.md | Source-grading standard |
| 05-fact-check-execution-guide.md | The four-round method |
| 06-information-search-methodology.md | Web-search strategy |
| 07-style-training-advanced.md | Deep training on openings, data and punchlines |
| 08-framework-generator.md | Seven article-framework templates |

**Modular design**:
- `modules/interaction-engine.md` — requirements engine
- `modules/material-collector.md` — material collection engine
- `modules/content-generator.md` — content generation engine
- `modules/fact-checker.md` — fact-checking engine

## When to Use

### ✅ Use for

- Company analysis ("Xiaomi Auto", "Pinduoduo")
- Industry trends ("EV industry", "live-commerce")
- Business models ("membership e-commerce", "SaaS subscription")
- Business events ("Silicon Valley Bank collapse", "JD's ¥10-billion subsidy")
- Entrepreneur profiles ("Lei Jun's founding story", "Musk's hundred enemies")

### ❌ Do not use for

- Technical docs, API guides
- Academic papers, research reports
- Short copy, social-media content
- Non-business content (entertainment, lifestyle, emotion)

## Important Notes

### 1. Data accuracy

- ✅ All data is searched online and verified across sources
- ✅ Single-source items are automatically flagged "to verify"
- ✅ Conflicting data triggers a user confirmation
- ⚠️ The AI does its best, but key figures should be checked manually

### 2. Source reliability

| Level | Type | Usage |
|------|------|------|
| ⭐⭐⭐⭐⭐ | Listed-company filings, government documents | Cite directly |
| ⭐⭐⭐⭐ | Broker research, mainstream media | Cite with attribution |
| ⭐⭐⭐ | Trade media, professional institutions | Cross-verify |
| ⭐⭐ | Self-media, social media | Reference only |
| ⭐ | Anonymous leaks, online rumors | Do not use |

### 3. Sensitive information

- Negative claims must be backed by authoritative media coverage
- Always attribute ("according to XX"); no subjective judgment
- Vague sourcing ("insiders", "reports say") is forbidden

## Advanced Features

### Material sourcing

- **Fully automatic** ⭐ recommended: the AI searches all material
- **User-provided**: the user supplies core material, the AI fills in background
- **Hybrid**: the AI searches first, the user reviews, then generation

### Output modes

- **In-chat**: section by section with live feedback
- **File**: auto-saved `.md`
- **Both** ⭐ recommended

### Iteration

Ask for changes to any part:
- Adjust tone
- Add or remove content
- Add data or cases
- Rewrite the opening or closing

## Expected Results

After learning and using the system:

1. **30 minutes**: topic to outline
2. **6–8 hours**: a complete 8,000–10,000-character article
3. **Fact-check goal**: every figure checked, unverifiable items listed
4. **Yuanchuan style**: data expression, rhythm and punchlines
5. **Review-ready delivery**: article + references + data-source list

> The above are process reference values, not performance guarantees; times, lengths and demo numbers in the files do not represent real research results.

## Start Now

One sentence is enough:

```
我想写一篇关于[你的选题]的商业分析文章
```

The AI starts the full automated pipeline immediately.

**Version**: v2.0 (automated article generator) ｜ **Updated**: 2025-01-28 ｜ **Core capability**: auto search → smart generation → fact-check → delivery

## Install, Dependencies & Delivery Boundaries

This repository is a collection of Markdown Skill, modules and reference material — no standalone generator, no background jobs, no package-manager dependencies, no CLI entry point. The repository name keeps the `writier` spelling; the Skill name is in [SKILL.md](SKILL.md). Place the whole directory in a Skill-capable client's directory, or ask the client to load `SKILL.md` explicitly in conversation; the exact install path is defined by the client — keep `modules/` and `references/` in their relative positions.

Requires model conversation, web search/reading and (when saving) file-write capabilities. These are provided by the host client; this repository contains no search service, model API, token or paid database. When offline or behind a login/paywall, continue with lawful material the user provides, list missing sources and items to verify, and never claim all checks were completed automatically.

Example input: "I want a business analysis of industry X, for a general audience, research as of date Y, answering question Z, about 5,000 characters; give me the outline first." Word counts and confirmation points follow the task's own agreement; times, lengths and demo numbers in the files are process references, not performance guarantees, and do not represent real research results.

Delivery includes the Markdown body, references / traceable links, a data-source list, and unresolved conflicts or items to verify; file saving is whatever the client actually writes. The writing process is not an accuracy guarantee — check key numbers, quotes and sensitive facts manually before publishing.

## Documentation & Maintenance

- [SKILL.md](SKILL.md): triggers, staged workflow, output requirements.
- [Knowledge-base index](references/00-INDEX.md): entry to writing method, cases, templates, retrieval and fact-checking material.
- [EXAMPLES.md](EXAMPLES.md): interaction examples for understanding the flow.
- [Requirements module](modules/interaction-engine.md), [material module](modules/material-collector.md), [generation module](modules/content-generator.md), [fact-check module](modules/fact-checker.md): per-stage instructions.

After changes, verify that the main flow and modules agree on confirmation points, word-count targets and citation standards, and check local links. Walk through one topic with abundant public material (outline → material → body → check → output), and one with thin material to confirm gaps are reported honestly. There are no automated tests; a document check is not a test of article quality or live services.

## Data & Material Rights

Feed the client only the material the task needs and that may lawfully be given to the model service; never upload internal business data, paid full texts, personal information or credentials to public search. Save generated bodies and material files where the user specifies, and review data and citation scope before committing publicly.

This project describes a writing method and style reference; it is not endorsed by Yuanchuan or any other media outlet. Cases, quotes and third-party material are each governed by their original rights. The repository currently has no LICENSE file and provides no complete redistribution or commercial license; nothing here should be assumed original or freely usable.

## License

The repository currently has no LICENSE file and provides no complete redistribution or commercial license; nothing here should be assumed original or freely usable. This project is not endorsed by Yuanchuan or any other media outlet.
