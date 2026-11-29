# FDM Calibration Algorithms

## Purpose

Analyze calibration workflows that measure a machine or process, estimate parameters, and apply compensation. Keep this module focused on the measurement procedure, estimator, parameter scope, and validation; do not duplicate the general algorithm inventory in `algorithms.md`.

## Calibration Chain

```text
Machine State
   ↓
Measurement
   ↓
Model / Parameter Estimation
   ↓
Compensation Parameter
   ↓
Firmware / Slicer
   ↓
Improved Print Result
```

## Main Calibration Types

- Z offset
- bed mesh
- extrusion / flow ratio
- pressure advance
- input shaping / resonance
- PID tuning
- first-layer calibration
- toolhead / nozzle alignment
- belt or motion characterization

## Key Evaluation Dimensions

- measurement method
- repeatability
- calibration time
- temperature dependence
- material dependence
- automatic vs manual operation
- parameter scope
- persistence / per-material profiles

## Research Rules

A calibration feature should be decomposed into sensor, measurement procedure, algorithm, resulting parameter and where that parameter is applied. Avoid describing a wizard as "AI" unless an actual learned model is used.
