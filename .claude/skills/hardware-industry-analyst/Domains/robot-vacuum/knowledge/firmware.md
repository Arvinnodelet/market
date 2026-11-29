# Robot Vacuum Firmware and Electronics Knowledge

## Purpose

Analyze the embedded compute and control architecture that connects sensing, navigation, motor actuation, battery management, user interfaces, communications, and safety.

This module describes possible architecture patterns. It does not assert that a named processor, RTOS, SLAM stack, or vendor is used by a particular brand unless a source verifies the exact model and revision.

## 1. Compute Architecture Patterns

A robot may use one or more processing domains:

| Processing domain | Typical responsibilities | Evidence to seek |
|---|---|---|
| Application processor / SoC | Mapping, navigation, application logic, camera processing, connectivity | SoC marking, teardown, software image, vendor documentation |
| Real-time MCU | Motor control, sensor sampling, battery / charger coordination, low-latency fault handling | PCB, firmware, service documentation |
| Dedicated sensor / vision processor | Image signal processing, depth or vision workloads | Sensor module, board markings, data path |
| Power-management devices | Rail sequencing, battery monitoring, charging, protection | Schematics, IC markings, datasheets |

A single-chip or multi-chip design is possible. Do not assume all premium robots use a separate NPU or all low-cost robots use a particular MCU family.

## 2. Real-Time Control

Possible real-time functions include:
- Wheel and brush motor control
- Fan speed control
- Sensor acquisition
- Encoder / odometry processing
- Battery and charging protection
- Bumper, cliff, tilt, and over-temperature response
- Docking and peripheral control

Identify which functions are hardware-protected, MCU-controlled, application-processor-controlled, or dependent on cloud connectivity.

## 3. Software Stack

A conceptual software stack may include:

```text
Application / Task Layer
        ↓
Navigation / Mapping / Perception
        ↓
State Estimation + Planning
        ↓
Device Services / IPC
        ↓
Drivers / Real-Time Control
        ↓
Motors / Sensors / Power / Dock
```

Possible software components include embedded Linux, RTOS, bare-metal firmware, proprietary navigation software, and open-source libraries. Confirm actual use through binaries, license notices, vendor documents, or other direct evidence.

## 4. Navigation and Sensor Data Path

For each sensor, trace:

```text
Sensor
  ↓
Driver / Acquisition
  ↓
Calibration + Timestamping
  ↓
Preprocessing / Fusion
  ↓
Localization / Perception
  ↓
Planner / Decision
  ↓
Motor or User Action
```

A diagram is a hypothesis until supported by product-specific evidence.

## 5. Communications and Connectivity

Evaluate:
- Internal interfaces between processors and modules
- Wi-Fi / Bluetooth hardware and supported bands
- App-to-device protocol
- Cloud dependency and offline behavior
- OTA package format and signature verification
- Update rollback / recovery
- Data privacy and telemetry

Do not infer the internal bus from a connector shape alone.

## 6. Safety and Fault Handling

Review:
- Battery over-current / over-temperature protection
- Motor stall and over-current detection
- Cliff and bumper response
- Charging and docking interlocks
- Watchdog and brownout handling
- Safe state during communication loss
- OTA interruption and recovery
- Fault logging and service diagnostics

Distinguish safety functions implemented in hardware from software responses that depend on the main processor.

## 7. Evaluation Dimensions

| Dimension | Questions |
|---|---|
| Compute | CPU, memory, accelerator, thermal and power limits |
| Determinism | Which tasks have bounded latency? |
| Control | Which loops are closed and at what rate? |
| Sensing | Sampling, synchronization, calibration, data quality |
| Reliability | Watchdog, fault isolation, recovery |
| Security | Secure boot, signed updates, credential handling |
| Serviceability | Logs, diagnostics, firmware recovery |
| Cost | Verified component and module costs, not assumed tiers |

## 8. Evidence Rules

For every processor, RTOS, algorithm stack, brand mapping, or performance figure, cite the exact model/revision source. PCB photos and chip markings can support component identification but do not alone prove software usage or functional responsibility. Mark unconfirmed architecture as `Inferred` or `Unknown / 未公开`.