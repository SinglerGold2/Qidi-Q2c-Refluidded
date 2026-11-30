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

`gcode_macro.cfg` is grouped by purpose: printer parameters and homing, print
lifecycle, nozzle cleaning and filament handling, tool changes `T0` to `T15`,
calibration and leveling, temperatures/fans/motion, and status/light/buzzer.

The optional KAMP modules (`Adaptive_Meshing.cfg`, `Line_Purge.cfg`, `Smart_Park.cfg`) are not part of this machine and are not kept in the repository; the matching include lines in `KAMP_Settings.cfg` are commented out.

The `box.cfg` groups the four slots, the feeder motion, the box heater and its
sensors, the fans, the RFID readers, the box extras and the box MCU.

Chinese comments were translated to English, missing comments were added where
sections were touched, and commented-out vendor blocks were kept as comments
instead of being deleted.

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
