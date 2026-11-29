# Domain Knowledge Audit — 2026-11-29

## Scope

This review examined the repository structure and selected core files in:
- `fdm-3d-printer`
- `robot-vacuum`
- `uv-printer`

It focused on evidence traceability, unsupported quantitative claims, product-to-architecture mappings, technical terminology, duplicate module boundaries, and maturity status.

This was a documentation and consistency audit. It was not a complete external fact-check of every statement, nor a physical test of any product.

## Executive Findings

The three domains contain useful engineering models and broad subsystem coverage. However, many Knowledge modules are reference frameworks rather than source-verified knowledge bases. Several modules contained precise figures, tier rankings, market-adoption statements, or vendor/model mappings without source URLs, dates, test methods, or applicability metadata.

For that reason, these domains are marked **Developing**, not Active or Validated, until their material claims have been reviewed against reliable evidence.

## Findings and Actions

### High priority — technical principle was over-generalized

**Robot vacuum rotating LDS**

The former navigation note described all rotating LDS turrets as emitting infrared pulses and measuring time-of-flight. A rotating turret identifies a scanning mechanism, not a ranging principle. Implementations may use optical triangulation, phase-based ranging, pulsed ToF, or other approaches.

**Action:** Rewrote `robot-vacuum/knowledge/navigation.md` to distinguish scanning mechanism from ranging principle and require model-specific evidence.

### High priority — unsupported numerical performance claims

**Robot vacuum sensors**

The former sensor note included object-recognition percentages by year, carpet recognition accuracy, detection ranges, BOM costs, and market-adoption estimates without sources or test protocols.

**Action:** Replaced generic performance-rate tables with a testable evaluation framework. Numerical claims now require exact model/software, object set, environment, sample size, success definition, source, and confidence.

**Robot vacuum mapping**

The former mapping note included map-accuracy, loop-closure, and mapping-time tiers without source or comparable test conditions.

**Action:** Replaced generic numeric tiers with a measurement framework and explicit comparison conditions.

**Robot vacuum base station**

The former base-station note included generic suction pressure, dust capacity, temperature, noise, power, service interval, and success-rate bands without model-specific provenance.

**Action:** Replaced unsupported tier figures with subsystem architecture, evaluation criteria, and test requirements.

**FDM motion system**

The former motion-system note included speed, acceleration, build-volume bands, and named printer examples without source mapping or comparable print conditions.

**Action:** Replaced unsupported numerical bands with architecture trade-offs, required comparison conditions, and evidence rules.

### Medium priority — product / supplier mapping not verified

**Robot vacuum firmware and electronics**

The former note associated processor families, compute tiers, RTOS / SLAM stacks, and specific brands with product segments without sources for exact model and revision.

**Action:** Reframed the module as possible compute/control architecture patterns. Product-to-chip, RTOS, and software-stack assignments now require direct evidence.

**Robot vacuum cleaning systems**

The former note used qualitative rankings for brush and mop types and included product-feature examples without a controlled test basis.

**Action:** Replaced universal rankings with controlled cleaning-test requirements and model-specific evidence rules.

### Medium priority — overlapping Knowledge modules

The FDM modules `algorithms.md`, `motion-control.md`, and `calibration-algorithms.md` had overlapping scope around motion planning, input shaping, and calibration.

**Action:** Clarified their boundaries:
- `algorithms.md`: cross-subsystem algorithm inventory
- `motion-control.md`: runtime motion execution and control pipeline
- `calibration-algorithms.md`: measurement-to-parameter calibration workflow

UV Printer `algorithms.md` and `color-management.md` also overlapped.

**Action:** Clarified the boundary between rasterization / screening / pass planning and color characterization / ICC / linearization.

## Domain Maturity

| Domain | Status | Reason |
|---|---|---|
| FDM / FFF 3D Printer | Developing | Broad subsystem coverage exists, but quantitative architecture benchmarks and product examples need source-level validation. |
| Robot Vacuum | Developing | Good architecture coverage, but several formerly precise benchmarks and vendor mappings lacked provenance; core notes have been corrected to require evidence. |
| UV Printer | Developing | Strong engineering architecture and subsystem coverage, but product-specific parameters, ink/printhead compatibility, and performance claims remain to be validated. |

A Developing status does not mean the whole domain is unreliable. It means the reusable research assets are not yet sufficiently source-validated to be treated as a mature factual baseline.

## Remaining Work

1. Add source metadata to material product-specific claims in each Domain Knowledge module.
2. Build a dated, model-specific benchmark dataset for FDM motion performance using comparable print profiles and test methods.
3. Verify robot vacuum sensor, navigation, base-station, and processor configurations against exact models and hardware revisions.
4. Validate UV printhead / ink compatibility, UV wavelength and dose, substrate adhesion, and print-quality claims against manufacturer documentation and controlled tests.
5. Review all remaining Knowledge files for stale model names, unsupported market statements, and hidden numerical assumptions.
6. Run Claude Code against representative prompts to verify Skill routing and instruction precedence; this repository audit did not execute Claude Code.

## Audit Limitations

- No claim is marked Verified merely because it appears in this repository.
- No external source verification was performed for every vendor or model example retained in the broader Domain files.
- This audit does not certify product safety, regulatory compliance, or engineering performance.
- Scaffold domains (`laser-engraver`, `pool-robot`, and `lawn-mower`) were checked for structural status only, not for technical completeness.
