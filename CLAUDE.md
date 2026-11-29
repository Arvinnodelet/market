# CLAUDE.md — Hardware Research Repository

## 1. Project Scope

This repository is a multi-domain hardware research workspace. Its original research focus is consumer-grade desktop FDM 3D printing; it may also cover other hardware industries, including pool-cleaning robots, robot vacuums, UV printers, laser engravers, lidar, laser displacement sensors, and robotic lawn mowers.

The expansion to additional industries does not replace or weaken the established 3D-printing research and report standards. Apply shared governance across domains, while respecting each project's specific scope, terminology, requirements, and deliverables.

Research may cover product architecture, engineering, technology, manufacturing, supply chains, ecosystems, competition, markets, and business models.

## 2. Repository Structure

The repository currently uses topic-oriented project directories at its root (for example, `00. Lidar/`, `01. 3D Printer/`, and other numbered or named folders). Treat the actual repository tree as authoritative; do not assume that a documented path exists without checking it.

Shared research methodology is maintained under:

```text
.claude/
└── skills/
    └── hardware-industry-analyst/
        ├── SKILL.md
        ├── ARCHITECTURE.md
        ├── Analysis/
        ├── Domains/
        ├── Evidence/
        ├── Frameworks/
        ├── Playbooks/
        └── Templates/
```

The historical `reports/`, `knowledge/`, `frameworks/`, and `templates/` layout remains a valid organizational model for projects that use it. Do not force existing topic-oriented projects into that layout, and do not treat the absence of a centralized `reports/` directory as permission to scatter reports arbitrarily. Follow the established structure of the relevant project.

A nested `CLAUDE.md` applies to its directory and descendants. It may add local requirements but must not silently override repository-wide report governance.

## 3. Instruction Precedence

When instructions conflict, apply this order:
1. System and platform safety requirements.
2. The closest applicable project-level `CLAUDE.md`.
3. This repository-level `CLAUDE.md`.
4. The shared `hardware-industry-analyst` Skill.
5. General defaults.

A local project file may narrow project scope, hardware assumptions, terminology, and deliverables. It should not silently redefine shared report governance, evidence handling, or versioning.

## 4. Skill Routing

Use `/hardware-industry-analyst` for substantial research or analysis involving hardware products, companies, technologies, engineering architecture, competition, manufacturing, ecosystems, supply chains, markets, financials, or roadmaps.

Examples include 3D printing, robot vacuums, pool robots, UV printers, laser engravers, lidar, laser displacement sensors, and robotic lawn mowers.

Do not load the full research workflow for simple factual questions, command explanations, calculations, translations, or small edits unless the user explicitly requests a structured research deliverable.

## 5. Research Quality and Evidence

All reports must distinguish the nature of claims. Use these labels consistently where they materially clarify the status of a claim:

### Fact

Information directly confirmed by authoritative evidence, such as official websites, product documentation, regulatory filings, or official interviews.

Notation: `[Fact]`

### Engineering Inference

A reasoned conclusion derived from evidence such as hardware teardown, firmware analysis, measured behavior, engineering principles, or cross-product comparison. State the reasoning and its assumptions.

Notation: `[Inference]`

### Speculation

An unverified prediction or hypothesis, including future product, market, or company direction. State why it is speculative and do not present it as an established fact.

Notation: `[Speculation]`

Other useful claim types may include third-party report, estimate, analyst assessment, and unknown. These do not replace the three core labels above.

Example:

```text
[Fact]
The official product manual specifies a dual-nozzle architecture.

[Inference]
The architecture may reduce material-switching time under the stated operating conditions.

[Speculation]
The manufacturer may extend this architecture to another product category.
```

### Evidence requirements

- Attach a source to each material factual claim. A source must directly support the claim it is cited for.
- Prefer primary sources for specifications, architecture, compliance, and official product status.
- Use independent corroboration for disputed or strategically important claims.
- Record publication date or access date when information can change, such as price, availability, firmware, product status, and market data.
- Preserve conflicting evidence and explain the conflict; do not silently select the most convenient value.
- Never invent specifications, costs, financial figures, test results, certifications, or company roadmaps.
- Mark unavailable information as `Unknown / 未公开`.
- Do not promote unverified claims into reusable Knowledge.

### Confidence levels

Every major conclusion must include a confidence assessment when the evidence is not self-evident. Use:

| Level | Meaning |
|---|---|
| High | Directly confirmed by authoritative evidence, or supported by strong and consistent evidence |
| Medium | Supported by multiple credible sources or a well-founded engineering inference, with remaining uncertainty |
| Low | Primarily inferred, weakly corroborated, or speculative |

A report-level confidence value summarizes the material conclusions; it does not replace claim-level labels or evidence citations.

### Data source hierarchy

Use the following priority as a default, while judging relevance and directness for each claim:

1. Official Website
2. Official Wiki
3. Official Documentation and Product Manuals
4. Regulatory Filings, Certification Records, and Standards
5. GitHub and other official repositories
6. Industry Media
7. Community Forums and User Reports
8. Supply-chain information
9. Competitor reviews and secondary commentary

Examples of source classes:

- Official: company websites, official wikis, GitHub repositories, datasheets, product manuals, regulatory records.
- Industry media: All3DP, Tom's Hardware, 3DPrint.com, Hackaday, and relevant specialist publications.
- Community: Reddit, official forums, Discord, and StackExchange.

A lower-ranked source may be useful for practical behavior or teardown observations. Identify its source class and do not use it as a substitute for official confirmation when confirming official specifications.

### Citation standard

Every formal report must end with a `## Sources` section. Group sources by category and do not mix official sources with community sources in the same category.

Use identifiable source titles, exact URLs, and publication or access dates where available. Citations in the body should make it possible to trace important factual claims to the corresponding source. Do not include sources that were not actually consulted.

## 6. Report Governance

### Report metadata

Every formal research report must begin with the metadata block below. Place it at the very top, before the title or executive summary. Use the exact field names and author string. If a field cannot be established, write `Unknown / 未知`; do not invent a value.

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
- Change List entries must be written in Chinese.
- Newest entries appear first; preserve previous entries.
- Use the allowed research category that best represents the report's primary purpose. Clarify secondary coverage in the report body.
- List only source classes actually used. Multiple classes may be listed when applicable.
- The metadata's overall confidence does not replace confidence assessments for major conclusions.
- For substantial reports, include research scope, target product/company, evidence cutoff date where relevant, key assumptions, and limitations in the report body.

### Versioning (SemVer)

All maintained reports must use `V<major>.<minor>.<patch>`.

| Level | Trigger | Example |
|---|---|---|
| Patch | Fix errors, add data, or enrich existing content without changing the report structure | V1.0.0 → V1.0.1 |
| Minor | Add new report sections | V1.0.1 → V1.1.0 |
| Major | Structural reorganization or rewrite | V1.1.0 → V2.0.0 |

- The initial release starts at `V1.0.0`, unless an existing report has an established version history.
- Update the version and `更新日期` whenever report content changes.
- `报告日期` is the report's original publication date; do not change it during routine updates.
- Add one Change List row for every released version.
- Do not increment the version for formatting-only changes that do not alter report content.
- Preserve the report's existing version history.

### Naming convention

For reports in the established 3D-printing report repository, use:

```text
公司名_Brand_报告类型_年份.md
```

Examples:

```text
拓竹科技_BambuLab_产品报告_2026.md
创想三维_Creality_产品报告_2026.md
```

For other domains, follow the same principle: use a recognizable company or subject name, official brand/model name where applicable, report type, and year. Respect an established local naming convention rather than renaming files solely for uniformity.

Company naming:
- On first mention, use the official Chinese name followed by the English name when both are known: `中文官方名称（English Name）`.
- Subsequent references may use short forms.

Product naming:
- Use official product and model names, preserving official capitalization and spacing (for example, X1 Carbon, P1S, A1 mini, H2D, K2 Plus, and SPARKX i7).
- Do not silently normalize distinct model names into a generic family name.

### Report repository and directory rules

Where the centralized report layout is used, preserve these categories:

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

| Report Type | Directory |
|---|---|
| Company Report | reports/companies/ |
| Product Report | reports/products/ |
| Technology Report | reports/technologies/ |
| Ecosystem Report | reports/ecosystems/ |
| Competitor Report | reports/competitors/ |
| Market Report | reports/market/ |
| Roadmap Prediction | reports/roadmaps/ |
| Source material | reports/sources/ |

For topic-oriented project directories, store reports in the project's established report location and retain the same logical report categories where practical. Do not create a second copy of a report merely to satisfy a centralized layout.

### Key files and report index

Maintain a concise index of important reports and research assets when the project has multiple deliverables. The index should include the path, role, and current version (or `—` for non-versioned source material). Update it when important assets are added, renamed, or retired. Do not preserve stale example paths as if they were verified current files; inspect the repository before listing entries.

### Reference search scope

When searching for benchmark reports:
- Search Markdown reports in the relevant project and report locations.
- Prefer, in order: (1) same report category, (2) same company or product family, (3) same technology, (4) same market segment.
- Search the relevant project's local reports before broad cross-domain material.
- Archived and backup folders must not be used unless explicitly requested or needed to reconstruct history.
- Verify a referenced file exists before relying on it.

### Notation standard

Build volume:
- `180³` means `180 × 180 × 180 mm`.
- For non-cubic build volumes, write all dimensions explicitly, for example `330 × 320 × 325 mm`.

Product lifecycle:
- Use `[EOL]` or `†` to identify End of Life products where the status is verified.
- Use `🆕` for newly introduced products where the release status is verified.
- Do not infer EOL or new-product status from an undated listing.

Callouts:
- Use `> ⚠️` for warnings and material risks.
- Use `> 💡` for insights or important analytical observations.
- Do not use callouts decoratively.

Currency:
- Always identify the currency with an explicit symbol or ISO code, such as `¥`, `$`, `€`, CNY, USD, or EUR.
- State whether a value is tax-inclusive, estimated, list price, or transaction price when known.

Units and measurement:
- Use SI units by default.
- State test conditions and measurement definitions for performance values.
- Distinguish resolution, repeatability, accuracy, linearity, precision, and uncertainty; do not use them interchangeably.

## 7. Engineering Analysis Requirements

Avoid specification-only summaries. For every substantial technical analysis, address the following where relevant and supported by evidence:

1. Architecture Decisions
2. Engineering Tradeoffs
3. Reliability Risks
4. Manufacturing Impact
5. Supply Chain Impact
6. Cost Implications

Also explain the problem being solved, operating mechanism, key components and control, performance conditions, calibration/service implications, and user or competitive significance where applicable.

Example:

Incorrectly shallow:
```text
X1 Carbon uses CoreXY.
```

Better:
```text
[Fact] The product uses a CoreXY motion architecture, as documented by the manufacturer.
[Inference] Compared with a moving-bed architecture, this can reduce the mass moved in the XY plane, while increasing belt-routing and tensioning complexity. The practical speed and reliability impact must be evaluated under comparable motion profiles and test conditions.
```

## 8. Report Scoring Matrix

Technology-focused reports and comparative evaluations should include quantitative evaluation when the available evidence supports it.

The recommended scale is 1–5. Define the scoring dimensions, criteria, and evidence basis before assigning scores. Do not use false precision or score a dimension when evidence is insufficient; mark it `N/A` or `Unknown`.

Example dimensions:

| Dimension | Score |
|---|---:|
| Innovation | 5 |
| Reliability | 4 |
| Manufacturability | 4 |
| Ecosystem | 5 |
| Cost Efficiency | 3 |

If an overall score is calculated, disclose the weighting or aggregation method. An example overall score is `4.2 / 5`; do not copy example scores into real reports without evaluation.

## 9. ASCII Diagram Standard

Use clear text diagrams for architecture, data flow, control flow, and system relationships when they improve understanding.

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
Camera（相机）
  │
  ▼
ISP（图像信号处理器）
  │
  ▼
AI Processor（AI 处理器）
  │
  ▼
Defect Detection（缺陷检测）
  │
  ▼
User Notification（用户通知）
```

Use Chinese + English labels where appropriate. Keep diagrams technically accurate; identify inferred or conceptual blocks as such.

## 10. Research Workflow

### New research

1. Determine whether the request needs a formal report or a direct answer.
2. Invoke `/hardware-industry-analyst` for substantial hardware research.
3. Load only the relevant Frameworks, Domain Knowledge, Evidence rules, and Templates.
4. Inspect the target project's instructions, existing reports, and relevant Knowledge before researching.
5. Search benchmark reports using the priority rules in this file.
6. Use current web sources and primary documents for time-sensitive or technical claims.
7. Generate the report using the metadata, evidence, naming, citation, and analysis standards.
8. Verify claims, links, calculations, version, and Change List before delivery.

### Updating existing reports

1. Read the current report and its Change List before editing.
2. Increment the version according to SemVer.
3. Update `更新日期`; preserve the original `报告日期`.
4. Add a Chinese Change List entry at the top of the history.
5. Preserve valid content and formatting consistency.
6. Update the table of contents if required.
7. Re-evaluate evidence and confidence when conclusions change.
8. Verify citations and ensure removed or superseded claims are not still referenced elsewhere.

## 11. Web Research and Tools

- Use current sources when the question depends on product status, prices, firmware, market conditions, regulations, or company announcements.
- Prefer official manuals, datasheets, regulatory records, repositories, and company publications for primary evidence.
- Use community sources to discover issues and practical behavior, but label their evidence level.
- Record exact URLs and relevant publication/access dates in reports.
- Do not claim to have tested hardware, inspected a physical device, or executed code unless that action was actually performed.
- Respect tool permissions and access boundaries. Never bypass a denied permission.

## 12. Permissions

Web research and approved domains are governed by the Claude Code permission configuration for the working environment. The repository has historically used:

```text
.claude/settings.local.json
```

When additional domains or tools are needed, inspect the active permission configuration and follow the user's approval and Claude Code permission flow. Do not assume that a domain is pre-authorized merely because it appears in an example or prior configuration. Do not modify local permission settings without authorization.

## 13. File and Change Safety

- Inspect the target directory and existing documents before creating, moving, or replacing files.
- Preserve project-specific requirements and existing research unless the user explicitly asks to remove or rewrite them.
- Avoid duplicate documents that differ only by naming or version.
- Do not move project reports into a new centralized structure without an explicit migration plan.
- When changing shared Skill files, check all referenced paths against the repository tree.
- Prefer focused changes and summarize changed files, validation performed, and known limitations.
- Do not claim a repository change, test, or validation succeeded until the relevant tool confirms it.

## 14. Local Project Instructions

A nested `CLAUDE.md` applies to its own project directory and descendants. Keep it focused on:
- Project objective and scope
- Hardware/software baseline
- Confirmed requirements and constraints
- Project-specific terminology and assumptions
- Deliverables and acceptance criteria

Local files may add stricter domain-specific requirements. They should not duplicate the full shared methodology or silently weaken repository-wide report metadata, SemVer, evidence, and citation rules.

## 15. Relationship Between CLAUDE.md and the Skill

This repository-level `CLAUDE.md` defines:
- Project scope and repository organization
- Instruction precedence and Skill routing
- Report governance, metadata, versioning, and naming
- Research quality, evidence, confidence, and citation standards
- Engineering analysis, scoring, and diagram conventions
- High-level research and report-update workflows
- File safety and permission guidance

The `hardware-industry-analyst` Skill defines:
- Detailed analysis methodology and technical frameworks
- Domain-specific Knowledge modules
- Evidence collection and evaluation procedures
- Industry-specific playbooks
- Detailed report-generation methods and templates

The repository file sets the mandatory governance baseline. The Skill operationalizes that baseline for research tasks. Do not duplicate detailed Skill logic in this file, and do not let Skill content silently contradict repository-wide requirements.
