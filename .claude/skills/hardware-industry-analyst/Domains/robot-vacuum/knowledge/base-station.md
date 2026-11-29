# Robot Vacuum Base Station Knowledge

## Purpose

Evaluate the docking station as a system that restores robot readiness and reduces manual maintenance. Analyze docking, charging, dust transfer, mop service, water handling, drying, consumables, safety, reliability, and user workload.

This module is an engineering framework, not a market specification database. Do not treat generic temperature, capacity, pressure, noise, power, service-interval, or success-rate values as product facts. Verify every numerical value against an exact model, region, hardware revision, and test condition.

## 1. Functional Architecture

A multifunction base may implement some combination of:

- Charging and battery communication
- Dustbin auto-emptying
- Mop washing / rinsing
- Mop drying
- Clean-water refill
- Dirty-water collection
- Detergent dispensing
- Wastewater filtration or separation
- Direct plumbing connection
- Consumable and fault monitoring

Feature presence varies by model. Do not infer a complete feature set from a product family name.

## 2. Docking and Electrical Interface

Evaluate:
- Mechanical alignment and tolerance
- Contact-based or contactless charging
- Dock detection and communication
- Docking success across approach angles and floor conditions
- Charging power and thermal behavior
- Contact contamination and corrosion
- Recovery after interrupted docking
- Electrical and water-system safety separation

## 3. Auto-Empty System

Typical functional chain:

```text
Robot Dustbin
    ↓
Docking Port Alignment
    ↓
Airflow / Transfer Mechanism
    ↓
Filter / Dust Bag / Collection Bin
    ↓
Exhaust Path
```

Evaluate:
- Transfer efficiency by debris type
- Hair and fine-dust handling
- Filter efficiency and pressure drop
- Dust leakage during docking and bag replacement
- Noise spectrum and duration
- Bag / bin capacity and replacement burden
- Clogging, sealing, and motor reliability

Do not compare suction-pressure claims without knowing measurement location, operating point, airflow, nozzle restriction, and test method.

## 4. Mop Washing and Water Management

Possible functions include pad rinsing, rotary mop washing, roller cleaning, clean-water delivery, dirty-water collection, and detergent dosing.

Evaluate:
- Water flow and distribution
- Soil removal under controlled contamination
- Cross-contamination between clean and dirty paths
- Filter and tray clogging
- Odor and biofilm management
- Tank usability and spill risk
- Plumbing compatibility and backflow protection
- Maintenance frequency under a defined household workload

Hot-water washing claims require the measured water temperature at the relevant interface, not only heater setpoint or marketing wording.

## 5. Drying

Drying architectures may use passive ventilation, forced ambient air, or heated air.

Evaluate:
- Air temperature at the mop / drying interface
- Airflow distribution
- Drying time under controlled humidity and mop loading
- Energy consumption
- Noise
- Thermal protection
- Odor / microbial-control claims and supporting test method

Do not equate “heated drying” with sterilization or disinfection without validated microbiological evidence.

## 6. Maintenance and Consumables

| Component | Maintenance question |
|---|---|
| Dust bag / bin | Replacement, dust leakage, clogging |
| Clean-water tank | Refill, cleaning, biofilm |
| Dirty-water tank | Emptying, odor, residue |
| Wash tray / filter | Access, debris accumulation, cleaning effort |
| Mop / roller | Wear, replacement, drying |
| Detergent | Compatibility, dosing, residue |
| Sensors / contacts | Cleaning, corrosion, fault detection |
| Plumbing kit | Installation, leak detection, service access |

Measure user effort and maintenance interval under a stated usage profile. Avoid universal replacement intervals.

## 7. Autonomy and System-Level Value

The base station can reduce manual intervention, but it also adds cost, size, energy use, water handling, noise, and new failure modes.

Assess autonomy as a complete workflow:

```text
Cleaning Task
   ↓
Return / Dock
   ↓
Charge + Empty + Wash + Dry + Refill (functions vary)
   ↓
Fault / Consumable Check
   ↓
Ready for Next Task
```

Quantify the number of manual interventions avoided and the maintenance work introduced by the station itself.

## 8. Evidence Rules

For each product-specific claim, record exact model, region, hardware revision, source URL, publication/access date, and test conditions. Separate manufacturer specifications from independent measurements and analyst estimates. Treat unsupported tier tables and market-wide ranges as hypotheses, not facts.