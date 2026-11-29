# Robot Vacuum Cleaning Systems Knowledge

## Purpose

Evaluate the mechanical and fluidic systems that remove debris and stains from hard floors and carpets. Separate suction generation, airflow, agitation, debris transport, mopping contact, water delivery, and edge behavior.

This module is a test and analysis framework. Qualitative rankings and named product implementations must not be treated as universal facts without comparable tests and model-specific sources.

## 1. Main Brush / Agitation

Possible designs include bristle rollers, rubber rollers, hybrid rollers, blade-assisted anti-tangle designs, and brushless intake layouts.

Evaluate:
- Debris pickup by particle size and type
- Hair wrapping and removal effort
- Carpet agitation and embedded-dirt removal
- Hard-floor scattering
- Brush contact pressure and floating mechanism
- Wear, noise, and service interval

Do not rank brush types without a controlled test set and defined scoring method.

## 2. Suction and Airflow Path

Analyze the complete path:

```text
Floor / Brush Interface
       ↓
Intake
       ↓
Duct / Seal
       ↓
Fan
       ↓
Filter
       ↓
Exhaust
```

Record fan operating point, airflow, pressure differential, power, leakage, filter loading, and nozzle geometry where available. Pascal (Pa) alone is not a sufficient predictor of debris pickup.

## 3. Mopping Architectures

Possible approaches include passive drag pads, vibrating plates, rotary pads, and roller-based systems.

Evaluate:
- Contact pressure and contact area
- Motion frequency / speed
- Water delivery and recovery
- Soil removal by stain type
- Residual water and streaking
- Edge and corner coverage
- Carpet separation / mop lifting
- Pad or roller cleaning burden

Do not infer cleaning superiority from mechanism labels alone.

## 4. Water and Detergent

Evaluate:
- Tank and pump architecture
- Flow-rate control
- Water distribution
- Leakage and clogging
- Detergent compatibility and dosing
- Dirty-water separation
- Material compatibility and residue

## 5. Carpet Handling

Assess carpet detection, mop lifting or retraction, suction adjustment, brush behavior, and route avoidance as one coordinated system. Record lift geometry and timing only when measured or documented for the exact model.

## 6. Edge and Corner Cleaning

Possible mechanisms include side brushes, extendable mop arms, body geometry, and controlled wall-following. Test along straight walls, inside corners, furniture edges, and irregular obstacles. Record residual debris and uncleaned boundary width.

## 7. Controlled Benchmark Protocol

A useful comparison should define:
- Exact robot model and firmware
- Floor and carpet material
- Debris type, particle-size distribution, and mass
- Test area and starting condition
- Number of passes and cleaning mode
- Battery state and suction setting
- Water / detergent condition for mopping
- Repeat count and measurement uncertainty
- Pickup mass, residual stain, hair wrap, and maintenance effort

## 8. Evidence Rules

Separate manufacturer ratings, independent lab tests, reviewer tests, and user anecdotes. Product names and feature names require model-specific sources. If the test protocol is unknown, do not convert a qualitative review into a numeric performance ranking.