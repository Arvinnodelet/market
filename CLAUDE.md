# CLAUDE.md

This repository contains **3D printing industry research** — comprehensive analyses of consumer-grade desktop FDM 3D printer manufacturers, products, technologies, ecosystems, and market trends.

All deliverables are Markdown reports with structured versioning.

---

# Repository Structure

```text
.
├── reports/
│   ├── companies/
│   ├── products/
│   ├── technologies/
│   ├── ecosystems/
│   ├── competitors/
│   ├── market/
│   ├── roadmaps/
│   └── sources/
│
├── knowledge/
│
├── frameworks/
│
├── templates/
│
└── .claude/
    └── skills/
        └── 3d-printing-industry-analyst/
            └── SKILL.md
```

---

# Key Files

| File                                                    | Role                              | Version |
| ------------------------------------------------------- | --------------------------------- | ------- |
| reports/companies/拓竹科技_BambuLab_产品报告_2026.md            | Bambu Lab flagship product report | V1.0.4  |
| reports/technologies/拓竹科技_BambuLab_硬件与嵌入式软件技术报告_2026.md | Hardware & firmware deep dive     | V1.0.0  |
| reports/companies/创想三维_Creality_产品报告_2026.md            | Creality product report           | V1.0.0  |
| reports/competitors/Snapmaker_U1_技术分析报告_2026.md         | Competitive technical analysis    | —       |
| reports/sources/消费级3D打印行业-浙商证券-20250802.pdf             | Industry equity research          | —       |
| .claude/skills/3d-printing-industry-analyst/SKILL.md    | Domain analysis methodology       | V1.1.1  |

---

# Rules

## Versioning (SemVer)

| Level | Trigger                              | Example         |
| ----- | ------------------------------------ | --------------- |
| Patch | Fix errors, add data, enrich content | V1.0.0 → V1.0.1 |
| Minor | Add new report sections              | V1.0.1 → V1.1.0 |
| Major | Structural reorganization or rewrite | V1.1.0 → V2.0.0 |

---

## Report Metadata

Every report must begin with:

```markdown
> **版本**：V<major>.<minor>.<patch>
>
> **更新日期**：YYYY-MM-DD
>
> **报告日期**：YYYY-MM-DD
>
> **作者**：Claude Code + 3D Printing Industry Analyst
>
> **研究类别**：Company / Product / Technology / Competition / Market
>
> **置信度**：High / Medium / Low
>
> **数据来源**：Official Website / Industry Media / Community
>
> **Change List**
>
> | Version | Date | Change Description |
> |---------|------|-------------------|
```

Requirements:

* Change log entries must be Chinese.
* Newest entries appear first.
* Versioning follows SemVer.

---

## Naming Convention

### File Names

```text
公司名_Brand_报告类型_年份.md
```

Examples:

```text
拓竹科技_BambuLab_产品报告_2026.md
创想三维_Creality_产品报告_2026.md
CoreXZ_技术分析报告_2026.md
消费级3D打印机市场研究报告_2026.md
```

---

### Company Naming

First mention:

```text
中文官方名称（English Name）
```

Example:

```text
拓竹科技（Bambu Lab）
创想三维（Creality）
```

Subsequent references may use short forms.

---

### Product Naming

Always use official model names:

```text
X1 Carbon
P1S
A1 mini
H2D
K2 Plus
SPARKX i7
```

---

# Report Repository

All reports shall be stored under:

```text
reports/
├── companies/
├── products/
├── technologies/
├── ecosystems/
├── competitors/
├── market/
├── roadmaps/
└── sources/
```

---

## Directory Rules

| Report Type        | Directory             |
| ------------------ | --------------------- |
| Company Report     | reports/companies/    |
| Product Report     | reports/products/     |
| Technology Report  | reports/technologies/ |
| Ecosystem Report   | reports/ecosystems/   |
| Competitor Report  | reports/competitors/  |
| Market Report      | reports/market/       |
| Roadmap Prediction | reports/roadmaps/     |

---

## Reference Search Scope

When searching benchmark reports:

```text
reports/**/*.md
```

Priority:

1. Same report category
2. Same company
3. Same technology
4. Same market segment

Archived and backup folders should not be used unless explicitly requested.

---

# Notation Standard

## Build Volume

```text
180³
```

means:

```text
180 × 180 × 180 mm
```

Non-cubic:

```text
330 × 320 × 325 mm
```

---

## Product Lifecycle

```text
[EOL]
†
```

End of Life.

```text
🆕
```

New products.

---

## Callouts

Warnings:

```text
> ⚠️
```

Insights:

```text
> 💡
```

---

## Currency

Always specify:

```text
¥
$
€
```

---

# Research Quality Standard

All reports must distinguish:

## Fact

Officially confirmed information.

Sources:

* Official websites
* Official documentation
* Regulatory filings
* Official interviews

Notation:

```text
[Fact]
```

---

## Engineering Inference

Derived from:

* Hardware teardown
* Firmware analysis
* Engineering reasoning
* Industry comparison

Notation:

```text
[Inference]
```

---

## Speculation

Unverified future prediction.

Notation:

```text
[Speculation]
```

Example:

```text
[Fact]
H2D uses a dual-nozzle architecture.

[Inference]
Dual-nozzle architecture improves multi-material throughput.

[Speculation]
Bambu Lab may enter industrial additive manufacturing before 2028.
```

---

# Confidence Levels

Every major conclusion should include a confidence assessment.

| Level  | Meaning                           |
| ------ | --------------------------------- |
| High   | Officially confirmed              |
| Medium | Supported by multiple sources     |
| Low    | Primarily inferred or speculative |

Example:

```text
Confidence: High
```

---

# Data Sources

Priority order:

1. Official Website
2. Official Wiki
3. Official Documentation
4. Industry Media
5. Community Forums
6. Supply Chain Information
7. Competitor Reviews

Preferred sources:

### Official

* Company Website
* Official Wiki
* GitHub
* Product Manuals

### Industry Media

* All3DP
* Tom's Hardware
* 3DPrint.com
* Hackaday

### Community

* Reddit
* Official Forums
* Discord
* StackExchange

---

# Citation Standard

Every report should end with:

```markdown
## Sources
```

Format:

```text
Official Website
https://example.com

Official Wiki
https://wiki.example.com

Industry Media
https://example.com/article

Community
https://reddit.com/...
```

Group sources by category.

Do not mix official and community sources.

---

# Engineering Analysis Requirements

Avoid specification summaries.

Every technical analysis should discuss:

1. Architecture Decisions
2. Engineering Tradeoffs
3. Reliability Risks
4. Manufacturing Impact
5. Supply Chain Impact
6. Cost Implications

Example:

❌

```text
X1 Carbon uses CoreXY.
```

✅

```text
CoreXY reduces moving mass compared with Bedslinger architectures, enabling higher acceleration while increasing belt-routing complexity and assembly requirements.
```

---

# Report Scoring Matrix

Technology-focused reports should include quantitative evaluation.

Recommended scale:

```text
1–5
```

Example:

| Dimension         | Score |
| ----------------- | ----- |
| Innovation        | 5     |
| Reliability       | 4     |
| Manufacturability | 4     |
| Ecosystem         | 5     |
| Cost Efficiency   | 3     |

Overall Score:

```text
4.2 / 5
```

---

# ASCII Diagram Standard

Preferred characters:

```text
│
├
└
┌
┐
┘
─
╱
╲
═
```

Example:

```text
Camera
  │
  ▼
ISP
  │
  ▼
AI Processor
  │
  ▼
Defect Detection
  │
  ▼
User Notification
```

All diagrams should use:

```text
中文 + English
```

where appropriate.

---

# Workflow

## New Research

1. Invoke `/3d-printing-industry-analyst`
2. Load frameworks and knowledge modules
3. Search benchmark reports under `reports/`
4. Use WebSearch/WebFetch for latest information
5. Generate report following repository standards
6. Apply versioning, naming, citation, and confidence rules

---

## Updating Existing Reports

1. Increment version per SemVer
2. Add Change List entry
3. Preserve formatting consistency
4. Update TOC if required
5. Re-evaluate confidence level when conclusions change

---

# Permissions

WebSearch and approved research domains are pre-authorized through:

```text
.claude/settings.local.json
```

When additional domains are required, add them to:

```json
permissions.allow
```

after validation.

---

# Relationship With Skill

The repository defines:

* Project governance
* File organization
* Versioning
* Citation standards
* Report formatting

The Skill defines:

* Analysis methodology
* Technical frameworks
* Knowledge modules
* Evaluation logic
* Report generation workflow

Do not duplicate Skill logic inside this file.
