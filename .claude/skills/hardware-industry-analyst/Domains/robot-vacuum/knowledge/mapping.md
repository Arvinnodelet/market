# Robot Vacuum Mapping and Software Knowledge

## Purpose

Evaluate how sensor measurements and state estimates become maps, room/zone structures, cleaning plans, user controls, and recovery behavior.

This module focuses on map representation, map lifecycle, room management, app/cloud behavior, and user workflow. Sensor physics and localization algorithms belong primarily in `navigation.md`.

This is a framework, not a verified benchmark database. Do not use generic map-accuracy ranges, mapping-time tiers, or performance labels without exact model-specific tests and sources.

## 1. Map Representation

Possible representations include:
- 2D occupancy grids
- 2D feature / landmark maps
- Topological maps
- 2.5D representations with height or surface attributes
- 3D point clouds or depth maps
- Semantic maps with object or room labels

A product may combine several representations internally. Do not infer its internal map format from the user-visible app display.

## 2. Map Quality

Evaluate:
- Geometric accuracy against a measured floor plan
- Completeness and missed regions
- Loop-closure consistency
- Map stability across repeated runs
- Dynamic obstacle and furniture-change handling
- Multi-floor identification and map switching
- Recovery after localization loss
- Map update and rollback behavior

For quantitative comparison, define reference geometry, measurement method, test area, floor plan, robot starting pose, number of runs, firmware version, and uncertainty.

## 3. Room and Zone Management

Evaluate whether the user can:
- Segment and merge rooms
- Rename rooms
- Define no-go zones and no-mop zones
- Set room-specific cleaning order and intensity
- Schedule by room or zone
- Save multiple floor maps
- Edit boundaries and recover from mapping errors

Feature availability may vary by model, region, app version, and subscription. Verify the exact configuration.

## 4. Cleaning Plan and Map Interaction

Trace:

```text
User Settings / Schedule
        ↓
Room / Zone Task
        ↓
Map + Robot State
        ↓
Coverage Planner
        ↓
Navigation / Motion Controller
        ↓
Observed Coverage + Recovery
        ↓
Map / Task Status Update
```

Separate map visualization from the actual planner. A visually detailed app map does not prove higher navigation accuracy or more efficient coverage.

## 5. App, Cloud, and Smart-Home Integration

Evaluate:
- Local versus cloud task execution
- Offline functionality
- Remote control and notifications
- Voice-assistant and smart-home integrations
- Multi-user access and permissions
- OTA update behavior
- Data retention and privacy controls
- Account, region, and subscription dependencies

Do not assume a cloud feature is required for basic cleaning unless product behavior or documentation confirms it.

## 6. Software Reliability

Test:
- Map corruption and recovery
- App/firmware compatibility
- Interrupted updates
- Network loss during a task
- Power loss and task resumption
- Multi-floor switching errors
- Stale map synchronization
- Remote command latency and failure reporting

## 7. Evidence Rules

For each product-specific feature or performance value, record exact model, region, app version, firmware version, source URL, publication/access date, and test conditions. Distinguish UI features, documented software behavior, and independently measured navigation outcomes. Unsupported numerical ranges should be marked `Unknown / 未公开`.