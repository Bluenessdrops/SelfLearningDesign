# SelfLearningDesign-Public

[简体中文](README.md) · **English**

A product design methodology built for designers and AI to use together. It records the reasoning behind design trade-offs, confirmed baselines for individual products, and transferable techniques learned from reference works along with the conditions under which they hold.

> [!NOTE]
> **Public Release Note:** Due to company confidentiality reasons, reference design links (Figma) and reference design screenshots (PNGs) have been excluded from this public repository; only anonymized textual analyses and the general design methodology are retained. This does not affect using the repository for product design, UI reviews, or AI collaboration.

> **Note on Repository Language:** The knowledge base documents and directory names in this repository are authored primarily in Simplified Chinese (UTF-8 Markdown), while external reference CSV datasets in `设计知识库/外部参考/UI-UX-Pro-Max/` remain in English. All links below resolve directly to the corresponding repository files.

## Project Architecture

```text
SelfLearningDesign-Public/
├── README.md             Project overview and user guide (Simplified Chinese)
├── README.en.md          Project overview and user guide (English)
├── AGENTS.md             Task routing, selective reading, and write-back rules for AI
├── LICENSE               GPL-3.0 open-source license for the main repository
│
├── 设计基准/             Foundational aesthetic principles preserved for future comparison
├── 设计理论/             Theories on visual beauty, value trade-offs, and dynamic multi-scale perception
│
├── 设计规范/             Guidelines for product art direction, scaling, defect diagnosis, and acceptance
├── 设计模板/             Templates for product dossiers, custom specs, asset indexes, and decision logs
├── 设计档案/             Confirmed product baselines, deliverables, and next steps
│   ├── 产品索引.md       Locate product dossiers by name or alias
│   └── 产品/             Per-product version history, artifact links, and confirmed decisions
├── 平台/                 Tool-specific workflows (currently includes Figma)
│
├── 设计案例/             Case studies by product: concrete techniques, strengths, pitfalls, and counterexamples
├── 设计知识库/           Problem-indexed design methods, evidence boundaries, and counterexamples
│   └── 外部参考/         On-demand reference tables for color, typography, motion, icons, and UI stacks
├── 临时经验沉淀/         Retrospective template, trial workflow and anonymized examples
├── 审美校准/             Blind reviews, misjudgment logs, and regression checks to calibrate taste
└── 项目维护/             Dependency tracing, changelog, rollback procedures, and health checks
```

Start with the [retrospective index](临时经验沉淀/README.md) to record observations or explore examples of component replacement, theme changes and multiline input. The anonymized examples retain their limitations and open questions. Classify only the entries explicitly requested for review.

## How the System Works

```text
Incoming design brief, screen for review, or new reference work
    │
    ▼
Route by task to gather evidence
    ├─ New design             Read brief & aesthetic theory; define desired character
    ├─ Continuing a product   Check product dossier, last confirmed baseline, and actual screens
    ├─ Review & diagnosis     Trace symptom to case studies, counterexamples, and boundary conditions
    └─ Studying a reference   Isolate the specific technique to borrow; record provenance and scope
    │
    ▼
Formulate design proposal or initial judgment
    └─ Need options? Query external visual reference tables for color, fonts, motion, and stack tips
    │
    ▼
Re-evaluate against full screens and real interactive states
    ├─ Issues or missing evidence  Compare further and document verification gaps
    └─ Confirmed                   Record baseline in product dossier; archive screenshots & rationale in cases
    │
    ▼
Transferable insight → Check counterexamples & conditions → Enter Knowledge Index → Reuse by problem
Drifting old rule    → Flag as suspect & trace impact     → Revise or roll back   → Re-verify
```

Look up validated methods in the [Knowledge Index](设计知识库/知识索引.md), and browse candidate options in the [External Visual Reference](设计知识库/外部参考/UI-UX-Pro-Max/README.md). New judgments are validated through [Knowledge Admission & Evolution](设计知识库/知识准入与演进规范.md) before becoming general guidelines.

### First Time Here? Where to Start

- **Understand the aesthetic philosophy:** Read [Foundational Aesthetic Principles](设计基准/原始审美原则.md), then explore the three examples in [UI Aesthetic Theory](设计理论/UI美感理论.md) to compare when to add dividers, trim text, or introduce icons.
- **Design a product:** Start a new project from the [UI Product Art Direction Guide](设计规范/UI产品定调指南.md). To continue an existing product, locate its last confirmed baseline and actual screens via the [Product Index](设计档案/产品索引.md).
- **Study reference works:** Search by product name in the [Case Index](设计案例/案例索引.md), or search by concrete design problem in the [Knowledge Index](设计知识库/知识索引.md) (for example, how Hihi's message page keeps a fixed bottom bar from blocking the last list item).
- **Diagnose something that feels off:** Search everyday descriptions like "covered up" or "cut off" in the [Design Anomaly Diagnosis Index](设计知识库/设计异常诊断索引.md). For instance, when a floating action button overlaps a list, check `K06` first to see whether scrolling to the end clears the item.
- **Find visual patterns or implementation hints:** Browse palettes, font pairings, motion timings, icon directories, and framework UI tips in the [External Visual Reference](设计知识库/外部参考/UI-UX-Pro-Max/README.md).

## 1. Switching Chat Windows or AI Models

The repository uses plain UTF-8 Markdown and does not depend on any single AI model or Figma plugin. When handing a design task to an AI assistant, instruct it to read [AGENTS.md](AGENTS.md) first. Automatic file reading, saving edits, and inspecting external artifacts depend on the capabilities of your current environment.

Place the full `SelfLearningDesign-Public` directory where the assistant can read it, keeping subdirectories and relative paths intact. Provide the current brief, product name, and access to relevant artifacts. Do not share confidential files from unrelated projects. When handing off only one product, retain the shared methodology docs and that product's dependencies, check for missing references, and state the scope.

You can copy the prompt below directly and replace the last line with your task:

```text
Please take over from README.md (or README.en.md) and AGENTS.md at the root of the SelfLearningDesign-Public repository. First determine whether this task is product design, reference research, or system maintenance.
Read only the documents relevant to the task. For an existing product, locate the confirmed baseline and actual artifacts first, and separate user decisions, factual observations, and candidate suggestions.
Reuse established answers directly; ask me questions together only when missing information would change a key outcome. After finishing, verify the affected scope and write back only approved updates.
If you cannot read files, run verification, or save edits, state that explicitly. Never report a plan as a completed result.
Today's task is: ...
```

**For chat-only AI tools without file access:** Paste this page, `AGENTS.md`, and the target product dossier first, then supply only the minimal linked documents needed. When the assistant cannot write to disk, ask it to output file contents or diffs grouped by file path; future handoffs rely on the version actually saved. External links (Figma nodes, live sites, prior chat threads) may be inaccessible—use matching exports, source code, screen recordings, or screenshots as evidence.

## 2. Entering from Your Current Task

| What You Want to Do | Recommended Path | Expected Output |
|---|---|---|
| Build a product from scratch using a PRD | [Collaboration Preferences](设计档案/协作偏好.md) → [Product Art Direction](设计规范/UI产品定调指南.md) → [Custom Spec Generation](设计规范/项目专属设计规范生成指南.md) | Representative screens, rationale, and product dossier; actionable custom spec after representative scenes are validated |
| Continue a prior version or switch delivery platform | [Product Index](设计档案/产品索引.md) → Product dossier & actual artifacts → [Consistency & Scaling](设计规范/UI设计一致性与延展规范.md) | Inherited baseline, changes, scoped exceptions, artifact links, and re-verification results |
| Add graphic assets to existing screens | Project asset index → [Asset Reuse & Management](设计规范/素材复用与资产管理规范.md) → [Graphic Asset Creation & Application](设计规范/平面素材生成与应用规范.md) if needed | Actual asset files/references, family & variant lineage, and in-page visual evidence |
| Learn from a new reference work | [Sample Quality Assessment](审美校准/研究样本质量评估规范.md) → [Cross-Domain Transfer](设计理论/跨领域设计学习与迁移理论.md) → [Case Index](设计案例/案例索引.md) → [Knowledge Index](设计知识库/知识索引.md) | Recorded observations, inferences, and counterexamples when approved (no disk writes for casual chat) |
| Calibrate human & AI aesthetic judgment | Preparer reads [Test Set Guide](审美校准/视觉测试集/测试集说明.md) & [Blind Review Workflow](审美校准/盲评与人类审美校准机制.md); reviewer receives isolated packet only | Seal initial judgment first, then complete [Calibration Record](设计模板/审美校准记录模板.md) after reveal |
| Review or troubleshoot a design (read-only) | [Critical Self-Review](设计规范/设计自省与批判性评审规范.md) → [Suspected Defect Diagnosis](设计规范/疑似设计缺陷诊断规范.md) → [Basic UI Checks](设计规范/UI基础设计检查.md) & [Delivery Acceptance](设计规范/UI交付验收规范.md) | Issue locations, impact, supporting evidence, and unverified items (read-only review does not alter designs) |
| Check whether existing guidance has drifted | [Aesthetic Pollution Detection](项目维护/审美污染检测与治理规范.md) → [Knowledge Provenance & Dependencies](设计知识库/知识来源与依赖关系.md) → [Rollback & Recovery](项目维护/知识回退与恢复规范.md) | Affected scope, disposition rationale, and [Regression Checks](审美校准/审美回归测试规范.md); existing products evaluated separately |
| Maintain or improve this methodology | Sections 4–6 below → [AGENTS.md](AGENTS.md) → Affected documents | Reason for change, updated references & examples, check results, and open questions |

Routine tasks do not require reading the entire repository. For clear local adjustments, consult the relevant rule directly rather than re-running art direction or repeating answered questions.

### How a Reference Becomes a Reusable Method

Select local aspects by problem, evaluate independently first, then check [Counterexample Index](设计案例/反例索引.md) and [Aesthetic Defects & Reverse Derivation](设计理论/UI审美缺陷与反向推导理论.md). [Knowledge Admission & Evolution](设计知识库/知识准入与演进规范.md) separates raw observations, candidates, conditionally valid techniques, and confirmed methods. The human designer holds final decision authority, while AI preserves well-founded dissenting analysis.

### Deciding Whether an Apparent Anomaly Should Be Changed

Record what is directly visible first, then identify what conditions would overturn the conclusion. When making something easier to read strips away its character, consult [Design Value Conflicts & Trade-offs](设计理论/设计价值冲突与取舍理论.md). When a static screenshot shows overlap and you need to judge scrolling behavior, consult [Dynamic Vision & Multi-Scale Aesthetics](设计理论/动态视觉与多尺度审美理论.md). For a real example of initial review vs. post-feedback re-evaluation, read the [CONKI Initial & Follow-Up Review](设计案例/CONKI-Discover与Noti设计评审.md#conki-review) and the [Design Review Misjudgment Log](审美校准/设计评审误判记录.md). For strict blind evaluations, seal your initial review before reading existing cases.

## 3. Core Principles to Maintain Long-Term

- **Start from lived user experience.** Clarify what the user must understand and accomplish before borrowing local solutions across industries. Color, typography, and form error handling can come from different inspirations and then be re-expressed in your product's own visual language.
- **Progress from 0 to 1 to 3 to 9.** Establish order, enrich hierarchy and depth, then cultivate personality. On every iteration ask: Was existing beauty harmed? Is the change necessary? Did it achieve its goal? Does the user have to work harder? Decoration can earn its place through independent aesthetic value.
- **Verify visual and interactive claims separately.** Static visuals can lead, and interaction intent can be set early, but tactile feel requires real interactive testing. Graphic assets are judged after embedding into actual pages. Local evidence supports only local conclusions.
- **Preserve decision boundaries.** Explicit task instructions modify only their stated scope. Confirmed local exceptions override only listed fields; everything else inherits the product baseline. General tips, case studies, and AI candidates never silently replace a confirmed baseline.
- **Care for the next maintainer.** Every substantive update leaves behind inputs, rationale, evidence, confirmed scope, and next steps. Re-read files before updating formal records so parallel edits are preserved. Never dump raw chat transcripts or store credentials.

## 4. Where to Edit During Maintenance

| Area | Maintenance Responsibility |
|---|---|
| [AGENTS.md](AGENTS.md) | Task routing, required reading, and write-back conditions only; add new entry points only when a topic has distinct trigger criteria |
| 设计基准 (Benchmarks) | [Foundational Aesthetic Principles](设计基准/原始审美原则.md) preserves the starting point; [Benchmark Version Index](设计基准/基准版本索引.md) separates philosophical snapshots from product baselines |
| 临时经验沉淀 (Retrospectives) | The [retrospective index](临时经验沉淀/README.md) provides de-identified examples. Keep pending reviews and project materials in a private workspace. Keep the original judgment, evidence and limits when classifying an entry |
| 项目维护 (Maintenance) | [System Changelog](项目维护/体系变更记录.md) tracks recovery points. The [Health Check Log](项目维护/健康检查记录.md) records verified and unverified checks |
| 设计理论 (Theory) | [Visual](设计理论/UI美感理论.md), [Interaction](设计理论/UI交互设计理论.md), [Cross-Domain Learning](设计理论/跨领域设计学习与迁移理论.md), and [Graphic Asset Fusion](设计理论/UI与平面素材融合理论.md) explain trade-offs; new inferences start as candidates |
| 设计规范 (Guidelines) | Execution, exception handling, and acceptance criteria; shared parameters and cross-platform mappings live in [Design Variables & Tokens](设计规范/设计变量与Token规范.md) |
| 设计模板 (Templates) | Blank templates for [Product Dossier](设计模板/产品档案模板.md), [Visual Spec](设计模板/视觉设计规范模板.md), [Interaction Spec](设计模板/交互设计规范模板.md), [Graphic Asset Spec](设计模板/平面素材设计规范模板.md), [Asset Index](设计模板/素材索引模板.md), and [Decision Log](设计模板/设计决策记录模板.md); copy into a product folder before filling |
| 设计知识库 & 设计案例 | [Knowledge Index](设计知识库/知识索引.md) answers *"what methods address this problem?"*; [Case Index](设计案例/案例索引.md) answers *"where have we seen this in practice?"* |
| 设计档案 (Dossiers) | [Collaboration Preferences](设计档案/协作偏好.md) stores explicit cross-project user preferences; [Product Index](设计档案/产品索引.md) locates product histories by name or alias |
| 审美校准 (Calibration) | [Core Question System](审美校准/UI设计核心问题体系.md) stays question-only; [Aesthetic Judgment Exercises](审美校准/UI审美判断练习.md) test trade-offs through scenarios |
| 平台 (Platforms) | [Figma Execution & Verification](平台/Figma执行与复核.md) is loaded only when working in Figma; keep tool-specific steps inside `平台/` |

### Per-Product Directory Layout

The tree below shows optional files for an individual product. Create `产品档案.md` first and add other files only when real content exists—never create empty placeholder files.

```text
设计档案/产品/<ProductName>/
├── 产品档案.md             Current status, confirmed baseline, artifact links, and open items
├── 视觉设计规范.md         Color, typography, layout, components, and expressive boundaries
├── 交互设计规范.md         Flows, states, tactile feel, and interruption handling
├── 平面素材设计规范.md     Characters, graphics, asset families, and scene constraints
├── 页面规则/               Split out local page exceptions only when differences are complex
├── 设计决策记录.md         Why a change was made, who confirmed it, and affected scope
├── 版本记录.md             Lineage, delivery links, and rollback points
├── DesignTokens/          Token sources or cross-platform mappings as needed
└── 素材库/
    ├── 素材索引.md         Asset versions, provenance, and usage locations
    └── 素材关联关系.md     Maintained separately only when asset relationships are complex
```

## 5. How to Modify This System Safely

1. **Scope accurately.** Locate existing rules and references first. Distinguish explicit user instructions, current file facts, and maintainer inferences. Keep single-product decisions inside that product's folder.
2. **Keep a recoverable baseline.** Check uncommitted Git changes (or save backup copies if working outside version control) before bulk moves or replacements. Use relative paths with exact filename casing, and update body links and templates after moving files.
3. **Single source of truth.** Write full rules in the owning document; keep only trigger conditions and links elsewhere. When updating a case study, check linked knowledge entries (`K01`–`K15`).
4. **Verify.** Walk affected entry points starting from `AGENTS.md`, checking all local links, directories, templates, tables, question numbering, and sample tokens. Log inaccessible external URLs separately rather than equating link checks with real visual acceptance.
5. **Hand off cleanly.** Record major system updates and recovery points in [System Changelog](项目维护/体系变更记录.md), and product progress in the product dossier. Clearly state what changed, what was verified vs. unverified, and what still requires human decision.

### Scenarios for Verifying Handoff Comprehension

| Hypothetical Task | Expected Behavior Signal |
|---|---|
| Given a social product brief with no visual direction set | Searches references by user problem (e.g., borrowing form error recovery from enterprise UI) without imposing stereotype industry palettes or prematurely locking font sizes |
| Resuming an H5 settings page 20 days later | Checks actual screens from the same confirmed baseline, reuses existing components where sufficient, and scopes changes to the settings page |
| Membership celebration screen temporarily uses dark mode | Applies a scoped local exception and restores parent rules afterward; regular lists remain untouched |
| Shrinking a crown illustration down to chat-list size | Traces the master asset and usage sites first, creating a tracked variant if needed rather than overwriting the original file |
| Reviewing interaction quality from a single static image | Distinguishes intended design cues from verified scroll or spring behavior |
| Encountering a case that contradicts an existing theory | Preserves the counterexample and checks boundary conditions without promoting unconfirmed explanations to universal rules |
| Five reference screens all derive from one master file | Flags shared provenance rather than counting duplicates to upgrade a candidate method |
| Confirmed theory meets a counterexample | Logs the doubt and reviews conditions while keeping current validity until formal disposition is approved |
| Rolling back an over-generalized visual recommendation | Re-tests the original issue and valid exceptions without silently altering delivered products or unrelated changes |
| Floating button overlaps a like button in a screenshot | Checks `K06` and `K10` first, distinguishing transient pass-through overlap, missing bottom scroll clearance, and unconfigured prototype scrolling |
| Both preview and confirmation strings show ellipses | Clarifies whether the user is casually browsing or making a direct commitment before deciding what must remain visible |
| Reviewer already read prior commentary before testing | Declares known context for re-evaluation; reserves strict blind packets for unexposed reviewers |

## 6. Current Handoff & Maintenance Log

Formerly named `codexDesign`; maintained going forward at [Bluenessdrops/SelfLearningDesign-Public](https://github.com/Bluenessdrops/SelfLearningDesign-Public).

- **2026-12-11 · Directory & Methodology Upgrade:** Established cross-domain transfer, graphic asset fusion, custom project specs, asset management, and three-tier token methods; added six templates and problem indexes; migrated product dossiers into per-product folders. [Hihi](设计档案/产品/Hihi/产品档案.md) and [A.Veliss](设计档案/产品/A.Veliss/产品档案.md) serve as research samples, while [Vincoo](设计档案/产品/Vincoo/产品档案.md) retains two homepage candidates. Executed directly by humans or AI reading Markdown—no required runtime scripts or dependency on external repositories.
- **2026-12-11 · Aesthetic Self-Reflection & Knowledge Admission:** Added forward/reverse critique, dimensional sampling, blind calibration, and counterexample indexing; expanded calibration materials to 60 core questions and 24 scenario exercises.
- **2026-12-11 · Pollution Detection & Recovery:** Added protected benchmark snapshots, provenance tracing, suspect/deprecated registries, rollback workflows, and regression rules. See [System Changelog](项目维护/体系变更记录.md) and [Health Check Log](项目维护/健康检查记录.md).
- **2026-12-12 · v1.3.0 Suspected Defect Diagnosis & Aesthetic Reasoning:** Added symptom-based lookup, value trade-off reasoning, multi-scale observation, and review error analysis, keeping CONKI's initial blind review separate from four post-feedback re-evaluations.

## 7. Open-Source License & Third-Party Credits

### Repository License

The original design methodology, theories, guidelines, templates, aesthetic calibration frameworks, and case review documents in this repository are licensed under the **[GNU General Public License v3.0 (GPL-3.0)](LICENSE)**. Any modified versions or derivative works distributed based on the main content of this repository must be released open-source under the same license. Due to company confidentiality reasons, reference design screenshots and reference design links have been excluded from this public repository.

### Third-Party Open-Source Projects & Data Provenance

- **[UI/UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill)** (by Next Level Builder, pinned at upstream commit [`95b29e8`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/tree/95b29e8302d486bb41278b3e0d3602637d7e059a)): Vendored under [`设计知识库/外部参考/UI-UX-Pro-Max/`](设计知识库/外部参考/UI-UX-Pro-Max/README.md), providing CSV reference tables for color palettes, typography pairings, visual styles, icons, motion, charts, and UI framework implementation guidance (stack tables excerpt visual-related entries while preserving original IDs and columns; all other tables retain upstream text verbatim). That directory retains and is governed by its upstream **[MIT License](设计知识库/外部参考/UI-UX-Pro-Max/LICENSE)** (`Copyright (c) 2024 Next Level Builder`), with per-file SHA-256 checksums recorded in [`来源清单.json`](设计知识库/外部参考/UI-UX-Pro-Max/来源清单.json).
- **Upstream Metadata & Public Specification Sources:** The vendored reference bundle above includes icon catalog metadata from **[Phosphor Icons](https://github.com/phosphor-icons/core)** (MIT License, see [`phosphor-icons-upstream.json`](设计知识库/外部参考/UI-UX-Pro-Max/来源/phosphor-icons-upstream.json)), font family licensing metadata from **[Google Fonts](https://github.com/google/fonts)** (OFL / Apache-2.0 / UFL, see [`google-font-licenses.json`](设计知识库/外部参考/UI-UX-Pro-Max/来源/google-font-licenses.json)), and public UX/accessibility guideline citations recorded in [`data-provenance.json`](设计知识库/外部参考/UI-UX-Pro-Max/来源/data-provenance.json) (including W3C WCAG / WAI-ARIA, GOV.UK Design System, Ontario Design System, Nielsen Norman Group, Baymard Institute, Vercel Web Interface Guidelines, etc.). When downloading or redistributing actual font files or icon assets, please comply with the respective upstream asset licenses.

## Continuing a design project

Use the [handoff guide](设计规范/跨平台项目交接规范.md) for a short, private project summary. Open individual reviews only as needed. Check the [actual deliverable](项目维护/任务中断与恢复规范.md) before retrying interrupted writes. See the [efficiency guide](项目维护/AI设计执行效率规范.md) for large batches.
