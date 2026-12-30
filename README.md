# Klipper Material Mixing Macros (`klipper_material_mixing_macro`)
Dual-extruder Klipper mixing macros using SYNC_EXTRUDER_MOTION: M163/M164 and (T0–T100) commands

Dual-extruder Functionally Graded Material (FGM) mixing macros for **Klipper**, pairing `M163` / `M164` mixing commands with `T0`–`T100` tool-change macros that sync `extruder` (`E0`) and `extruder_stepper extruder1` (`E1`) via `SYNC_EXTRUDER_MOTION`.

## Repository Contents

- `material_mixing_macros.cfg` — Defines `T0` through `T100` macros in 1% increments (`T0` = 100% E0 / 0% E1, `T50` = 50% / 50%, `T100` = 0% E0 / 100% E1), each calling `M163`, `M164`, and `M118`.
- `printer.cfg` — Reference CoreXY + `EBBCan` configuration including `[include material_mixing_macros.cfg]`, calibrated `rotation_distance` values (`4.637` for `extruder` and `4.732` for `extruder_stepper extruder1`), and inline `M163` / `M164` macros.


## Installation

1. Copy `material_mixing_macros.cfg` into your Klipper configuration folder (e.g., `~/printer_data/config/`).
2. Ensure your `printer.cfg` has both extruders configured and includes the macro file:
   ```ini
   [include material_mixing_macros.cfg]
