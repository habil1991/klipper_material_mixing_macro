# Klipper Material Mixing Macros for composite and functionally graded materials 3D printing (`klipper_material_mixing_macro`)

Dual-extruder mixing macros for **Klipper**, pairing `M163` / `M164` mixing commands with `T0`–`T100` tool-change macros that sync `extruder` (`E0`) and `extruder_stepper extruder1` (`E1`) via `SYNC_EXTRUDER_MOTION`.

## Repository Contents

- `printer.cfg` — containing `extruders and its stepper motors configuration` and the `M163` / `M164` macros to define material mixing feature.
- `material_mixing_macros.cfg` — Defines `T0` through `T100` macros in 1% increments (`T0` = 100% E0 / 0% E1, `T50` = 50% / 50%, `T100` = 0% E0 / 100% E1), each calling `M163`, `M164`, and `M118`. this one used to assign material mixing ratios to tool number to be used directly in the gcode files using T command.

## Installation

1. Upload or copy `material_mixing_macros.cfg` and `printer.cfg` (or merge the extruder/mixing sections into your main `printer.cfg`) into your Klipper config folder (e.g., `~/printer_data/config/`).
2. Confirm `[include material_mixing_macros.cfg]` is present and both extruders + `M163`/`M164` are loaded.
3. Run `FIRMWARE_RESTART` in Mainsail, Fluidd, or OctoPrint.

## Using `T0`–`T100` in G-Code Files

In your G-code file, you **only need to call `T<number>` commands**—no manual `M163`/`M164` lines are required per blend change. The number sets the ratio between **Extruder 0 (`E0`)** and **Extruder 1 (`E1`)**:

- `T0` — Pure Extruder 0 (100% E0 / 0% E1)
- `T50` — 50/50 blend (50% E0 / 50% E1)
- `T100` — Pure Extruder 1 (0% E0 / 100% E1)
- General rule: `T<n>` sets `E1 = n%` and `E0 = (100 - n)%` (for example, `T25` = 75% E0 / 25% E1, `T80` = 20% E0 / 80% E1).

```gcode
; Pure E0
T0
G1 X100 Y20 E12.5 F1800

; 50/50 mix of E0 and E1
T50
G1 X100 Y40 E12.5 F1800

; Pure E1
T100
G1 X100 Y60 E12.5 F1800
