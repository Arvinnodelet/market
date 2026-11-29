# Hardware Industry Analyst Architecture

## 1. System Model

```text
User Request
     ↓
SKILL.md — scope, routing, and depth selection
     ↓
Research Type + Domain + Quick / Standard / Deep
     ↓
Relevant Frameworks + Domain + Knowledge + Playbooks
     ↕
Evidence Management — capture, verify, trace, and update throughout
     ↓
Analysis Models + Evaluation
     ↓
Templates — when a structured deliverable is needed
     ↓
Report / Focused Answer
     ↓
Quality Audit
```

Reference reports are optional side inputs used only for output-style and depth calibration.

## 2. Layer Responsibilities

| Layer | Question | Contents |
|---|---|---|
| SKILL | How should the agent operate? | routing, workflow, quality gates |
| Frameworks | What should be investigated and how should it be evaluated? | company, product, technology, market, competition, ecosystem, financial |
| Domains | What is technically important in this category? | taxonomy, workflow, technology model, subsystems, software, algorithms, sensors, electronics, materials, reliability |
| Knowledge | What reusable technical claims and mechanisms are currently understood? | principles, parameters, implementation patterns, failure modes, provenance, applicability, uncertainty |\n| Knowledge | What reusable technical claims and mechanisms are currently understood? | principles, parameters, implementation patterns, failure modes, provenance, applicability, uncertainty |
| Evidence | Why should this claim be trusted? | source hierarchy, confidence, fact/inference rules |
| Playbooks | How should a recurring task be executed? | teardown, BOM, competitor comparison, launch, roadmap, supply chain, cost |
| Templates | How should the result be presented? | company, product, technology, market, competition, ecosystem, financial |
| Reference Reports | What output standard is useful as a precedent? | optional structure, density, depth, formatting examples |

## 3. Domain Architecture

A mature Domain uses the following structure:

```text
Domains/<domain>/
├── domain.md
├── technology-model.md
└── knowledge/
    ├── Core Technology
    ├── Hardware / Subsystems
    ├── Software
    ├── Algorithms
    ├── Sensors
    ├── Electronics / Control
    ├── Materials / Consumables
    └── Reliability / Service
```

### Domain Lifecycle

```text
Scaffold
  ↓
Domain Model complete
  ↓
Technology Model established
  ↓
Core Knowledge modules established
  ↓
Active
  ↓
Repeated research / validation
  ↓
Continuous refinement
```

- **Scaffold**: routing entry exists, but technical model and knowledge coverage are incomplete.
- **Developing**: core scope or technical model is being established; coverage is partial.\n- **Active**: sufficient Domain Model + Technology Model + useful core Knowledge coverage exists for routine research.\n- **Validated**: key models and reusable claims have been reviewed against reliable sources and, where applicable, practical or technical evidence.\n\nA lifecycle status describes the maturity of the research assets, not the truth of every claim they contain.

### Responsibilities inside a Domain

| File | Responsibility |
|---|---|
| `domain.md` | Defines what the domain is, product taxonomy, workflow, research scope, benchmarks, terminology and knowledge map. |
| `technology-model.md` | Defines how domain technologies are organized, connected, measured and causally related; maps technology nodes to Knowledge. |
| `knowledge/*.md` | Stores reusable technical knowledge: principles, components, parameters, mechanisms, failure modes and long-term reference facts. |

Do not force all domains to contain identical knowledge files. A UV printer may need printhead, UV ink, curing, RIP, color management, sensors and control; an FDM printer may need motion, extrusion, hotend, firmware, sensors and materials; a robot vacuum may need SLAM, perception, navigation, drive, battery and docking.

The Domain technology model is not a second evaluation framework. It defines the technical system; `Frameworks/technology.md` defines how that system is evaluated.

## 4. Research Routing

### Product question
`product.md + technology.md + relevant Domain technology-model.md + relevant Domain knowledge + product-report.md`

### Company question
`company.md + technology.md + relevant Domain technology-model.md + relevant Domain knowledge + company-report.md`

### Technology question
`technology.md + relevant Domain technology-model.md + relevant Domain knowledge + technology-report.md`

### Market question
`market.md + competition.md + domain.md + market-report.md`

### Ecosystem question
`ecosystem.md + relevant Domain knowledge + ecosystem-report.md`

### Financial question
`financial.md + company.md + relevant evidence + financial-report.md`

### Competitor question
`competition.md + relevant Domain knowledge + competitor-comparison.md + competition-report.md`

### Teardown question
`product.md + Domain knowledge + teardown-analysis.md`

### BOM / cost question
`product.md + cost-structure-analysis.md + bom-estimation.md`

### Roadmap question
`technology.md + product history + technology-roadmap.md`

## 5. Evidence Flow

Evidence is not a single sequential stage. It is maintained throughout discovery, verification, analysis, drafting, and review.

```text
Discover source → Capture metadata → Verify claim support
       ↑                                ↓
       └── Re-check / update ← Analyze and draft
                                        ↓
                         Fact / Reported / Inference
                         Estimate / Assessment / Unknown
                                        ↓
                              Quality audit
```

For reusable Knowledge, preserve source URL or document, publisher/type, publication or access date, applicability (model/revision/region/conditions), evidence label, confidence, and limitations where practical. Repeated copies of one source are not independent corroboration.

No silent upgrades are allowed:

```text
Inference  ≠ Fact
Estimate   ≠ Public Data
Reported   ≠ Confirmed
```

## 6. Reference Report Policy

Reference reports are **optional**.

Use one when a suitable existing report can improve consistency of presentation, for example:

- chapter organization
- table density
- technical decomposition depth
- ASCII diagrams / matrices
- parameter presentation
- Sources formatting
- overall report depth

Do not use a reference report as a substitute for research. Its facts, numbers and conclusions must be independently verified before reuse.

If no suitable report exists, proceed directly with Frameworks, Domain Model, Technology Model, Knowledge, Evidence and Templates. Do not force cross-domain report matching merely to obtain a reference.

If the user explicitly specifies a report as a reference, read it and use it only for the requested comparison of structure, depth or presentation unless the user separately asks to investigate its factual claims.

## 7. Knowledge Lifecycle

```text
Research
   ↓
Evidence Collection
   ↓
Verification
   ↓
Analysis
   ↓
Reusable Insight
   ↓
Domain Knowledge Update
   ↓
Future Research
```

Promote durable, reusable information into Domain Knowledge only with provenance and an explicit evidence label. Temporary prices, promotions, volatile availability, and unverified speculation should remain dated research evidence rather than permanent knowledge. Re-check applicability before reusing a claim for another model, hardware revision, firmware version, region, or operating condition. Mark superseded claims rather than leaving conflicting statements unexplained.

## 8. Research Depth\n\n| Mode | Purpose | Loading behavior |\n|---|---|---|\n| Quick | Focused question or initial orientation | Load only directly relevant materials; concise answer; no forced report template. |\n| Standard | Bounded product, company, or technology analysis | Load relevant Framework, Domain model, key Knowledge modules, and Evidence guidance. |\n| Deep | Strategic study, flagship product, teardown, market study, or explicit deep research | Load relevant Analysis models, Playbooks, Frameworks, Domain materials, Evidence guidance, and Templates. |\n\nUse the lightest mode that satisfies the request. Do not equate depth with word count.\n\n## 9. Design Principle

The system standardizes **how research is performed**, not the exact content of every industry.

The core semantic distinction is:

```text
Framework
= How to research / evaluate

Domain
= What matters in this category

Technology Model
= How the category's technologies connect and create capability

Knowledge
= What each technology actually is

Evidence
= Why a claim can be trusted

Playbook
= How to execute a recurring analysis task

Template
= How findings are presented

Reference Report
= Optional precedent for output style / depth
```

That makes the same Skill extensible from:

```text
FDM 3D Printer
UV Printer
Laser Engraver
Robot Vacuum
Pool Robot
Robot Lawn Mower
        ↓
Future Hardware Domains
```

without creating a separate Skill for each product category.
