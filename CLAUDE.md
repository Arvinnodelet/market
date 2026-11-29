# CLAUDE.md — Hardware Research Repository

## 1. Project Scope

This repository is a multi-domain hardware research workspace. It covers product architecture, engineering, technology, manufacturing, supply chains, ecosystems, competition, markets, and business models.

Current research areas include (but are not limited to):
- 3D printers and additive manufacturing
- Pool-cleaning robots
- Robot vacuums
- UV printers
- Laser engravers and laser systems
- Robotic lawn mowers
- Lidar, laser displacement sensors, and other sensing systems

Do not assume the repository is limited to 3D printing. Treat each project directory as an independent research context while reusing shared methods where appropriate.

## 2. Repository Layout

The repository uses topic-oriented project directories at its root (for example, `00. Lidar/`, `01. 3D Printer/`, and other numbered or named folders). Do not create or assume a centralized `reports/`, `knowledge/`, `frameworks/`, or `templates/` tree unless that structure is explicitly introduced by a project-level decision.

Shared research methodology is maintained here:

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

A project directory may contain its own `CLAUDE.md`. Such a file provides local instructions for that directory and its descendants. Local instructions may add project-specific requirements, but must not silently contradict repository-wide governance.

## 3. Instruction Precedence

When instructions conflict, apply this order:
1. System and platform safety requirements.
2. The closest applicable project-level `CLAUDE.md`.
3. This repository-level `CLAUDE.md`.
4. The shared `hardware-industry-analyst` Skill.
5. General defaults.

A local project file may narrow the scope, requirements, hardware assumptions, terminology, and deliverables for its project. It should not redefine shared research governance.

## 4. Skill Routing

Use `/hardware-industry-analyst` for substantial research or analysis involving hardware products, companies, technologies, engineering architecture, competition, manufacturing, ecosystems, supply chains, markets, financials, or roadmaps.

Examples include 3D printing, robot vacuums, pool robots, UV printers, laser engravers, lidar, laser displacement sensors, and robotic lawn mowers.

Do not load the full research workflow for simple factual questions, command explanations, calculations, translations, or small edits. Answer those directly unless the user explicitly requests a structured research report.

The Skill defines analytical methodology. This file defines repository governance and does not duplicate the Skill's detailed analysis models.

## 5. Research and Evidence Rules

- Separate sourced facts, third-party reports, engineering inferences, estimates, analyst assessments, and unknowns.
- Attach a source to each material factual claim. A source must directly support the claim it is cited for.
- Prefer primary sources for specifications, architecture, compliance, and official product status.
- Use independent corroboration for disputed or strategically important claims.
- Record the source date or access date when information can change, such as price, availability, firmware, product status, and market data.
- Preserve conflicting evidence and explain the conflict; do not silently select the most convenient value.
- Never invent specifications, costs, financial figures, test results, certifications, or company roadmaps.
- Mark missing information as `Unknown / 未公开`.
- Do not promote unverified claims into reusable Knowledge.

The shared evidence rules are maintained in:
- `.claude/skills/hardware-industry-analyst/Evidence/source-hierarchy.md`
- `.claude/skills/hardware-industry-analyst/Evidence/fact-vs-inference.md`
- `.claude/skills/hardware-industry-analyst/Evidence/confidence.md`

## 6. Report Governance

Every research report must begin with the metadata block below. This is mandatory for all report types and project domains; do not omit fields. Replace placeholders with actual values. If a field cannot be established, write `Unknown / 未知` rather than inventing information. Keep the metadata at the very top of the report, before the title or executive summary.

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

### Versioning (SemVer)

All maintained reports must use `V<major>.<minor>.<patch>` and follow these rules:

| Level | Trigger | Example |
|---|---|---|
| Patch | Fix errors, add data, or enrich existing content without changing the report structure | V1.0.0 → V1.0.1 |
| Minor | Add new report sections | V1.0.1 → V1.1.0 |
| Major | Structural reorganization or rewrite | V1.1.0 → V2.0.0 |

- The initial release starts at `V1.0.0`, unless an existing report has an established version history.
- Update the version and `更新日期` whenever report content changes.
- `报告日期` is the report's original publication date; do not change it during routine updates.
- Add one row to the Change List for every released version, newest first. Keep previous entries.
- Do not increment the version for formatting-only changes that do not alter report content.
- Use the exact metadata field names and author string shown above. Do not substitute a different template based on the research domain.
- The allowed research categories are Company, Product, Technology, Competition, and Market. Select the primary category; if a report genuinely spans categories, list the primary category and clarify the secondary scope in the report body.
- For Data Sources, list the source classes actually used (Official Website, Industry Media, Community). Add more than one when applicable; do not imply a source class was used if it was not.
- Confidence is an overall assessment of the report's material conclusions, not a substitute for claim-level evidence labels.

For substantial reports, also include the research scope, target product/company, evidence cutoff date where relevant, key assumptions, and limitations in the report body.

## 7. Naming, Units, and Terminology

- Follow an existing project's naming convention before introducing a new one.
- Prefer official company and product names. On first mention, use the official Chinese name and English name when both are known.
- Use SI units by default. State the test condition and measurement definition for performance values.
- Distinguish resolution, repeatability, accuracy, linearity, precision, and uncertainty; do not use them interchangeably.
- For dimensions, use explicit units and multiplication signs, for example `330 × 320 × 325 mm`.
- State currency and whether a value is tax-inclusive, estimated, list price, or transaction price when known.

## 8. Engineering Analysis Standard

Do not stop at specification lists. For important technologies and design choices, explain where evidence permits:
1. The problem being solved.
2. Architecture and operating mechanism.
3. Key components, sensors, actuators, software, and control.
4. Performance impact and test conditions.
5. Engineering trade-offs and failure modes.
6. Reliability, calibration, and service implications.
7. Manufacturing, supply-chain, and cost implications.
8. User value and competitive significance.

Distinguish confirmed implementation from inferred architecture. A technically plausible explanation is not automatically a verified product fact.

## 9. Web Research and Tools

- Use current sources when the question depends on current product status, prices, firmware, market conditions, regulations, or company announcements.
- Prefer official manuals, datasheets, regulatory records, repositories, and company publications for primary evidence.
- Use community sources to discover issues and practical behavior, but label their evidence level.
- Record exact URLs and relevant publication/access dates in reports.
- Do not claim to have tested hardware or executed code unless that action was actually performed.

## 10. File and Change Safety

- Inspect the target directory and existing documents before creating, moving, or replacing files.
- Preserve project-specific requirements and existing research unless the user explicitly asks to remove or rewrite them.
- Avoid duplicate documents that differ only by naming or version.
- Do not move project reports into a new centralized structure without an explicit migration plan.
- When changing shared Skill files, check all referenced paths against the repository tree.
- Prefer a focused change set and summarize changed files, validation performed, and known limitations.

## 11. Local Project Instructions

A nested `CLAUDE.md` applies to its own project directory and descendants. Keep it focused on:
- Project objective and scope
- Hardware/software baseline
- Confirmed requirements and constraints
- Project-specific terminology and assumptions
- Deliverables and acceptance criteria

Do not copy the entire shared research methodology into every project file.
