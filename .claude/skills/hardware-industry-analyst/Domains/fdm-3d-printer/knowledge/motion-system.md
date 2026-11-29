# FDM Motion System

## Purpose

Analyze how kinematic architecture, mechanical structure, drive components, moving mass, and motion control jointly determine positioning behavior, usable throughput, vibration, reliability, and manufacturing cost.

This module is an engineering analysis framework. It is not a verified benchmark database. Do not reuse vendor examples or numerical performance bands as product facts unless each item is tied to a dated source and comparable test conditions.

## 1. Architecture Taxonomy

Common architectures include:

- Cartesian / Bedslinger
- CoreXY
- CoreXZ
- H-bot
- Delta
- IDEX
- Tool-changing systems

Do not assume that machines sharing an architecture have equivalent performance. Frame geometry, moving mass, drive layout, belt path, rail selection, motor sizing, firmware, tuning, extrusion capacity, and cooling all affect the result.

## 2. Mechanical Elements

- Frame, gantry, and structural joints
- Linear rails, rods, or wheels
- Belts, pulleys, idlers, and tensioning
- Lead screws or ball screws
- Stepper or servo motors and drivers
- Moving bed and toolhead
- Cable chains and moving harnesses
- Assembly tolerances and alignment features

## 3. Performance Causal Chain

```text
Kinematic Architecture
        ↓
Moving Mass + Stiffness + Drive Geometry
        ↓
Resonance / Backlash / Compliance / Error
        ↓
Motion Planner + Compensation
        ↓
Usable Acceleration and Velocity
        ↓
Positioning + Layer Registration
        ↓
Print Quality and Throughput
```

## 4. Key Metrics

Record definitions and test methods, not only headline values:

- Absolute positioning accuracy
- Repeatability
- Orthogonality and straightness
- Backlash and lost motion
- Acceleration and jerk / cornering behavior
- Usable velocity under a defined print workload
- Resonance frequency and residual vibration
- Belt tension stability
- Frame / gantry stiffness
- Thermal drift
- Long-run wear and calibration drift

Distinguish commanded or advertised maximum speed from sustained production speed at a stated quality level. A maximum axis speed is not a print-throughput metric.

## 5. Architecture Trade-offs

| Architecture | Potential strengths | Typical engineering concerns |
|---|---|---|
| Bedslinger / Cartesian | Simple kinematics, accessible design, broad ecosystem | Moving-bed inertia, footprint, tall-part sensitivity to bed motion |
| CoreXY | Bed can remain stationary in XY; high dynamic potential | Belt routing, tension symmetry, alignment, structural dynamics |
| CoreXZ | Can reduce moving-bed travel in selected layouts | Coupled axes and implementation-specific belt / screw complexity |
| Delta | Low moving effector mass and cylindrical workspace | Kinematic calibration, workspace-dependent behavior |
| IDEX | Independent toolheads and specialized dual-tool workflows | Offset calibration, collision management, higher mechanical and software complexity |
| Tool-changing | Multiple tools with reduced purge in suitable workflows | Docking repeatability, tool identity, calibration, added moving mass and complexity |
| H-bot | Compact belt-driven XY layout | Belt force geometry can introduce gantry racking if not controlled |

These are architecture-level tendencies, not guaranteed product outcomes. Validate each implementation.

## 6. Required Comparison Conditions

Before comparing two printers, record:

- Exact model and hardware revision
- Firmware and motion-planning configuration
- Nozzle diameter and material
- Layer height, line width, and quality target
- Acceleration / velocity settings actually used
- Extrusion and cooling limits
- Measurement method and instrument
- Test duration and repeat count

If conditions differ or are unknown, label the comparison as non-equivalent.

## 7. Evaluation Matrix

| Dimension | Questions |
|---|---|
| Kinematics | What moves, and how are axes coupled? |
| Structure | Where are the load paths and compliance sources? |
| Drive | Belt, screw, rail, wheel, motor, and bearing choices? |
| Dynamics | What limits acceleration and cornering? |
| Control | What is measured, compensated, or closed-loop? |
| Print process | Does extrusion or cooling become the bottleneck first? |
| Reliability | How do tension, wear, alignment, and thermal drift evolve? |
| Manufacturing | How difficult are assembly, calibration, and service? |
| Economics | What does the architecture add to BOM and production cost? |

## 8. Evidence Rules

For every quantitative range or named product example, record:

- Exact source URL or document
- Publication / access date
- Exact model and hardware revision
- Whether the value is vendor-rated, independently measured, or analyst-estimated
- Test conditions and measurement method
- Confidence and limitations

Do not infer a product's performance from architecture alone. If a source or comparable test is unavailable, use `Unknown / 未公开` or describe the relationship qualitatively.