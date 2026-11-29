# Robot Vacuum Sensor Systems Knowledge

## Purpose

Map sensing technologies to the variables they measure, the functions they support, and the actions that follow. Sensor presence alone does not establish perception quality, navigation capability, or closed-loop control.

This module is a system-analysis framework. It intentionally does not publish generic detection-rate, range, BOM-cost, or market-adoption numbers because these depend on the exact sensor, optics, firmware, object set, environment, and test protocol.

## 1. Sensor Function Map

| Function | Possible sensing approaches | What must be verified |
|---|---|---|
| Contact / collision | Mechanical bumper, contact switch, motor-current inference | Contact threshold, coverage, debounce, response action |
| Near-field obstacle detection | IR proximity, ultrasonic, laser triangulation, structured light, dToF, RGB/depth camera | Range, field of view, object size/material, ambient-light behavior |
| Cliff / drop detection | Downward-facing optical proximity or other distance sensing | Floor reflectivity, transparent surfaces, sensor placement, fail-safe response |
| Localization | Rotating LDS, camera, IMU, wheel encoders, other ranging sensors | Measurement principle, calibration, drift, fusion |
| Carpet detection | Ultrasonic, optical sensing, motor-current/load inference, vision | Carpet types, detection latency, false positives, resulting behavior |
| Dirt / debris detection | Acoustic, optical, mechanical, or vision-based sensing where implemented | Whether the feature exists in the target model and how it changes cleaning |
| State / fault monitoring | Current, voltage, temperature, pressure, encoder, tank/cover switches | Fault thresholds, diagnostics, recovery behavior |

The listed approaches are possible design options, not claims that every product or market segment uses them.

## 2. Optical Obstacle Sensing

Potential approaches include:
- IR reflective proximity sensing
- Line-laser triangulation
- Structured-light depth sensing
- Direct time-of-flight
- RGB or RGB-D vision

Do not group these under one generic “laser sensor” category. Identify emitter, detector, optics, geometry, signal processing, and ranging principle where possible.

For each sensor, record:
- Wavelength and emitter characteristics where public
- Detector type
- Field of view
- Working distance and invalid measurement conditions
- Target material, color, and reflectivity dependence
- Ambient-light sensitivity
- Update rate and end-to-end latency
- Calibration requirements
- Eye-safety information where relevant

## 3. Object Recognition and Detection

Object recognition performance must be tied to a reproducible test protocol. A detection percentage is meaningless without:
- Exact robot model and software version
- Object taxonomy and physical dimensions
- Object color, material, and surface condition
- Floor type and ambient illumination
- Object placement and approach direction
- Number of trials and test area
- Definition of successful detection and collision
- False-positive and false-negative counts

Do not use generic “premium robot detection rate” tables or year-over-year percentage improvements without a published, comparable dataset. Do not infer a model's capability from marketing feature names alone.

## 4. Cliff / Drop Detection

Downward-facing sensors may detect a sudden change in measured floor distance or reflected signal. Performance depends on sensor principle, geometry, floor material, incidence angle, contamination, and firmware thresholds.

Test cases should include:
- Dark / low-reflectance floors
- Highly reflective surfaces
- Transparent or glass-like surfaces
- Different floor colors and textures
- Sensor contamination and aging
- Approach angle and speed
- Safe stopping distance and recovery behavior

Do not assume a fixed sensor count or universal detection range. Confirm the target model's hardware and test conditions.

## 5. Carpet and Floor-Type Recognition

Possible signals include ultrasonic response, optical reflectance, motor current/load, brush behavior, and camera-based classification.

Evaluate:
- Carpet pile height and material
- Hard-floor transitions
- Rugs with dark or patterned surfaces
- Detection latency
- False-positive / false-negative behavior
- Whether the result changes suction, brush speed, mop lift, or route planning

A sensor reading is not equivalent to a validated classification result.

## 6. Sensor Fusion Architecture

A product may distribute sensing and control across a main application processor, sensor hub, and real-time controller. This is an architecture pattern, not a universal implementation.

For each sensor path, identify:

```text
Physical Variable
      ↓
Sensor / Front End
      ↓
Sampling + Calibration
      ↓
State Estimation / Classification
      ↓
Decision / Control
      ↓
Actuator or User Notification
```

If the chain ends at an alert, describe it as monitoring or detection. Use “closed-loop control” only when the measured result changes machine behavior and the response can be verified.

## 7. Evaluation Matrix

| Dimension | Questions |
|---|---|
| Measurement | What physical quantity is sensed? |
| Coverage | What field of view and blind spots exist? |
| Performance | What are accuracy, repeatability, latency, and invalid-data rate? |
| Environment | How do lighting, reflectivity, transparency, dust, and floor type affect it? |
| Calibration | What is calibrated at factory or in the field? |
| Fusion | Which other sensors contribute to the estimate? |
| Control | What action changes based on the measurement? |
| Reliability | How do contamination, aging, and misalignment affect behavior? |
| Economics | What is the sourced component / module cost and integration burden? |

## 8. Evidence Rules

For numerical performance, adoption, cost, and product-specific claims, record the exact source, date, model/revision, software version, test conditions, sample size, and confidence. Prefer controlled independent testing for detection-rate claims. Manufacturer feature descriptions are not equivalent to independent performance measurements. If no comparable evidence exists, write `Unknown / 未公开`.