# Robot Vacuum Navigation Systems Knowledge

## Purpose

Evaluate localization, mapping, obstacle perception, path planning, and recovery in robot vacuums. Treat navigation as a system that combines sensors, calibration, state estimation, planning, motion control, and environmental constraints.

This module is a technology framework, not a verified product benchmark. Product examples, model assignments, numerical ranges, and industry-adoption claims must be independently sourced before use.

## 1. Navigation System Chain

```text
Sensors + Odometry
       ↓
Calibration / Time Synchronization
       ↓
Feature or Range Extraction
       ↓
Localization + Mapping (SLAM or other method)
       ↓
Map / State Representation
       ↓
Coverage + Local Path Planning
       ↓
Motion Control
       ↓
Observed Result + Recovery
```

A sensor does not by itself constitute a navigation system. Evaluate the full chain and identify where localization, planning, and control are implemented.

## 2. Rotating LDS / 2D Laser Scanning

A rotating laser distance sensor samples the surrounding environment over angle and can provide a 2D range scan for localization and mapping.

Important architecture distinction:
- The rotating turret describes the scanning mechanism, not the ranging principle.
- Depending on the sensor design, distance may be measured using optical triangulation, phase-based methods, pulsed time-of-flight, or another ranging implementation.
- Do not describe all rotating LDS units as pulsed-ToF devices.
- Confirm the actual ranging principle from the sensor datasheet, teardown, or other reliable evidence.

Strengths can include active sensing in low ambient light and useful geometric structure for room-scale mapping.

Limitations can include a largely planar scan, mechanical wear or contamination in moving assemblies, limited semantic object recognition, and occlusion from furniture geometry. The actual operating envelope depends on scan plane, optical design, calibration, reflectivity, and firmware.

## 3. Visual SLAM (vSLAM)

A camera-based system tracks visual features or learned visual representations over time to estimate motion and construct a map.

Variants include:
- Monocular camera
- Stereo camera
- RGB-D camera
- Camera combined with inertial and wheel-odometry data

Evaluation questions:
- Is metric scale observable or constrained by additional sensors?
- What happens in darkness, glare, low-texture scenes, or repeated patterns?
- Is active illumination used?
- What is the camera field of view and mounting direction?
- How are motion blur, rolling shutter, and camera calibration handled?
- Does the map contain geometry only, or semantic object labels as well?

Do not equate a camera used for obstacle detection with a vSLAM navigation camera.

## 4. Direct Time-of-Flight (dToF) and Depth Sensing

dToF estimates distance from photon travel time. Implementations may use different emitter, detector, optics, modulation, and signal-processing architectures; SPAD is one detector technology, not a mandatory property of every dToF system.

In robot vacuums, depth sensors may support near-field obstacle detection, surface measurement, or mapping. Their role must be distinguished from the robot's primary localization sensor.

Evaluate:
- Emitter wavelength and optical power
- Detector type and array geometry
- Field of view and measurement range
- Frame rate and latency
- Ambient-light tolerance
- Multipath / reflective / dark-target behavior
- Eye-safety classification and optical window design
- Calibration and coordinate-frame alignment
- Whether output is used for detection, mapping, or closed-loop navigation

Do not assume all dToF products produce a dense 3D depth map or operate at a particular frame rate.

## 5. Structured Light and Other Active Depth Methods

Structured-light systems project a known optical pattern and infer depth from its observed deformation or displacement. They are distinct from dToF even when both use infrared illumination.

Evaluate:
- Pattern type and wavelength
- Projector-camera geometry
- Baseline and calibration
- Working distance and field of view
- Ambient-light sensitivity
- Reflective, transparent, dark, or textureless target behavior
- Depth uncertainty and invalid-pixel rate

Do not use “3D structured light”, “dToF”, and “LiDAR” interchangeably. Confirm the actual principle.

## 6. Hybrid Navigation

A hybrid system may combine laser ranging, cameras, inertial sensing, wheel odometry, depth sensors, bumpers, and cliff sensors.

The benefit depends on:
- Sensor complementarity
- Calibration and time synchronization
- Fusion architecture
- Fault detection and fallback behavior
- Compute and power budget
- Whether redundant sensors improve availability or merely add complexity

The presence of multiple sensors does not prove sensor fusion. Identify which measurements are fused and how they affect the estimated state or robot action.

## 7. Evaluation Matrix

| Dimension | Required evidence |
|---|---|
| Localization | Error definition, drift, repeatability, recovery behavior |
| Mapping | Map completeness, scale accuracy, update behavior |
| Coverage | Test area, room geometry, obstacles, repeat runs |
| Obstacle handling | Object set, size, material, lighting, approach speed |
| Low-light behavior | Ambient illumination and active-light configuration |
| Robustness | Reflective, transparent, dark, and low-texture surfaces |
| Runtime | Sensor and compute power under a defined operating mode |
| Reliability | Mechanical wear, contamination, calibration drift |
| Safety | Cliff / obstacle response and failure-safe behavior |

## 8. Product Comparison Rules

For each named product, record:
- Exact model, region, and hardware revision
- Sensor model or confirmed sensing principle
- Sensor placement and field of view
- Firmware / software version where known
- Manufacturer claims separately from independent test results
- Test conditions, date, source URL, and confidence

Do not assign a company's entire product line to one sensor architecture. Product configurations can vary by model, region, and generation.

## 9. Research Questions

1. Which sensor provides global localization?
2. Which sensor handles near-field obstacle avoidance?
3. What is the actual ranging principle of the laser sensor?
4. How are IMU and wheel odometry fused?
5. How does the system recover after wheel slip or localization loss?
6. What changes when the robot enters a dark, reflective, or feature-poor area?
7. Which sensor faults are detected, and what fallback mode is used?
8. What is the measurable effect on coverage, collision rate, and cleaning time?

## 10. Evidence Rules

All numeric specifications, product-to-sensor mappings, model examples, market adoption claims, and “industry trend” statements require a source and date. Separate manufacturer specifications, independent test results, third-party reports, and engineering inference. If the evidence is absent, label the item `Unknown / 未公开` rather than presenting a precise estimate.