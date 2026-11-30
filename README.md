# QIDI Q2C - Klipper configuration (Refluidded)

Backup of the Klipper configuration of a QIDI Q2C with Qidi Box, running Fluidd.
This repository is a flat copy of `/home/qidi/printer_data/config/` on the
printer. It mirrors one machine, it is not a generic distribution.

## Printer

| | |
|---|---|
| Model | QIDI Q2C, CoreXY |
| Travel | X 275 mm, Y 295 mm, Z 265 mm |
| Main MCU | `QIDI_MAIN_V2 1.0.9`, firmware `02.01.01.09` |
| Box MCU | `QIDI_BOX_V2 1.1.3`, four slots, RFID, drying up to 90 C |
| Host | Debian 11, kernel 5.10.160, aarch64 |
| Motion | Klipper, vendor build without a version string |
| Web | Moonraker API 1.4.0, Fluidd on port 80 |

## Repository layout

| Path | Content |
|---|---|
| `printer.cfg` | main configuration |
| `box.cfg` | Qidi Box |
| `MCU_ID.cfg` | main MCU serial; rewritten by the printer on every start |
| `timelapse.cfg` | timelapse macros |
| `klipper-macros-qd/gcode_macro.cfg` | vendor macros |
| `klipper-macros-qd/KAMP_Settings.cfg` | KAMP settings and adaptive mesh override |
| `moonraker.conf` | Moonraker, trusted clients, timelapse paths |
| `crowsnest.conf` | camera |
| `drying.conf` | box drying |
| `saved_variables.cfg` | runtime variables written by Klipper |
| `officiall_filas_list.cfg` | filament list |

## Configuration structure since 2026-11-30

`printer.cfg` is grouped by function: external includes, kinematics,
motherboard and pins, features, macros, input shaping, hotend, heated bed,
probe and mesh, bed screws and Z tilt, fans and cooling, light and buzzer,
drives, filament runout, Qidi Box and vendor extensions, and finally the
auto-generated `SAVE_CONFIG` block.

`gcode_macro.cfg` follows the structure of the reference `macros.cfg`: homing
and parameters, print lifecycle, nozzle cleaning and filament handling, fan
macros, temperature macros, sound and light, Z-height and leveling, calibration
and tuning, PID tuning, tool changes `T0` to `T15`, and status.

The optional KAMP modules (`Adaptive_Meshing.cfg`, `Line_Purge.cfg`, `Smart_Park.cfg`) are not part of this machine and are not kept in the repository; the matching include lines in `KAMP_Settings.cfg` are commented out.

`box.cfg` groups the four slots, the feeder motion, the box heater and its
sensors, the fans, the RFID readers, the box extras and the box MCU.

Chinese comments were translated to English, missing comments were added where
sections were touched, and commented-out vendor blocks were kept as comments
instead of being deleted.

Every macro in `gcode_macro.cfg`, `timelapse.cfg`, `KAMP_Settings.cfg` and
`printer.cfg` carries an English `description:` line. Fluidd shows it in the
macro list, and internal helpers are documented the same way.

## PID tuning

Three macros wrap `PID_CALIBRATE` and save the result with `SAVE_CONFIG`:

| Macro | Heater | Default target | Cycles |
|---|---|---|---|
| `NOZZLE_PID_TUNE` | `extruder` | 210 C | default |
| `BED_PID_TUNE` | `heater_bed` | 80 C | 5 |
| `BOX_PID_TUNE` | `heater_box1` (drying) | 45 C, capped at 90 C | 3 |

They come from the operator's `macros.cfg`. The original `CHAMBER_PID_TUNE`
was adapted to `BOX_PID_TUNE`, because the Q2C has no chamber heater; the
drying heater of the Qidi Box is the comparable circuit.

## Include order

`box.cfg` must stay in the "Qidi Box and vendor extensions" section of
`printer.cfg`. Moving the include to the top of the file makes Klipper refuse
to start with:

```
Option 'enable_force_move' is not valid in section 'force_move'
```

The rest of the include block (`MCU_ID.cfg`, `timelapse.cfg`,
`klipper-macros-qd/*.cfg`) stays at the top.

## What changed in this revision

- Five Klipper files were restructured by function and commented:
  `printer.cfg`, `box.cfg`, `timelapse.cfg`,
  `klipper-macros-qd/gcode_macro.cfg`, `klipper-macros-qd/KAMP_Settings.cfg`.
- No value, pin or macro body was changed. The effective configuration was
  read from Moonraker before and after the change: 152 sections, identical
  values; Klipper reports `ready` after `FIRMWARE_RESTART`.
- `PRINT_START` and `G29` use `G28 O` to skip axes that are already homed, and
  `Z_TILT_ADJUST` runs after the bed is hot. The two fixed 3 s waits were
  reduced. Write-back and acceleration settings are unchanged.
- On 2026-11-30 the input shaper was calibrated to X `mzv` 51.0 Hz and Y
  `mzv` 40.2 Hz, and the nozzle and bed PID values were refreshed. The box
  PID was skipped.
- The previous files are kept on the printer as `*.bak.2026-11-30`.
- `MCU_ID.cfg` was left alone: the printer rewrites it on every start.

## Restore

Copy the files back into `/home/qidi/printer_data/config/`, keep the original
owners (`qidi:qidi` for `printer.cfg`, `root:root` for `box.cfg`,
`timelapse.cfg`, `qidi:netdev` for the macro files), then send
`FIRMWARE_RESTART` from Fluidd or Moonraker. The printer's own backups are
`*.bak.2026-11-30`.

`MCU_ID.cfg` is generated, so it may be left out of a restore; the printer
writes the current serial number itself.

## Notes

- This configuration runs Moonraker without authentication inside the LAN
  (trusted clients `192.168.0.0/16`). The printer must not be exposed to the
  internet.
- The repository contains no credentials.
