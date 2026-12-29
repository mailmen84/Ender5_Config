# Ender5_Config

Full Klipper configuration for my upgraded Creality Ender 5.

**Status:** calibrated on 2026-12-29. A 20 mm test cube measured 20 x 20 x 20 mm.

## Hardware

| Part | Model |
|---|---|
| Printer | Creality Ender 5 (base model) |
| Mainboard | BigTreeTech SKR Mini E3 V3.0 (STM32G0B1) |
| Extruder and hotend | Micro Swiss NG direct drive, 0.4 mm nozzle |
| Hotend temperature sensor | Stock Ender 5 sensor, limited to 250 °C |
| Bed probe | Creality CR Touch |
| Filament used for calibration | PLA |
| Build plate | IdeaFormer double-sided PEI spring steel sheet, 220 x 220 mm |
| Display | Stock Ender display on EXP1 |
| Host | Raspberry Pi 3 Model B with MainsailOS (Klipper and Mainsail), connected by USB |

### Wiring on the mainboard

| Connector | Connected to |
|---|---|
| FAN0 | Part cooling blower (blue and yellow wires) |
| FAN1 | Hotend cooling fan (red and black wires) |
| 5-pin probe connector | CR Touch |
| X-STOP, Y-STOP | X endstop (right side), Y endstop (rear) |
| Z-STOP | Not used, the CR Touch homes the Z axis |

## Files

| File | Purpose |
|---|---|
| `printer.cfg` | Main configuration, including the saved calibration results |
| `macros.cfg` | `START_PRINT` and `END_PRINT`, called by Cura |
| `motion_test.cfg` | `MOTION_TEST`, checks whether the X and Y motors lose steps |
| `models/` | Models made for this printer |
| `tests/` | Ready-to-print pressure advance test for PLA |

`mainsail.cfg` is also required. MainsailOS already contains it.

## Calibration results

| Setting | Value |
|---|---|
| Print area | 220 x 220 x 300 mm |
| Z `rotation_distance` | 8 (50 mm commanded, 50 mm measured) |
| Extruder `rotation_distance` | 8.0 (Micro Swiss value, 400 steps per mm) |
| Probe offset from the nozzle | X -45 mm, Y -19 mm, Z 0.755 mm |
| Probe repeatability | 0.010 mm range |
| Bed mesh | 5 x 5 points, 0.203 mm range, measured with the bed at 60 °C |
| Pressure advance | 0.04 (yellow PLA at 210 °C) |
| Maximum acceleration | 1000 mm/s² |

Hotend and bed heater control were tuned with `PID_CALIBRATE` at 210 °C and 60 °C.
Pressure advance depends on the filament. Print `tests/pressure_advance_test_PLA.gcode` again for a new PLA: the value is the height with the best corners in mm x 0.005.

The probe cannot reach the right 45 mm of the bed. Klipper uses the values from the edge of the mesh there.

## Cura

Add the printer **Creality3D > Creality Ender-5** and set the G-code flavor to **Marlin**.

Start G-code:

```
START_PRINT BED={material_bed_temperature_layer_0} EXTRUDER={material_print_temperature_layer_0}
```

End G-code:

```
END_PRINT
```

Settings for PLA:

| Setting | Value |
|---|---|
| Layer height | 0.28 mm |
| Line width | 0.5 mm |
| Nozzle / bed temperature | 210 °C / 60 °C |
| Print and inner wall speed | 60 mm/s |
| Outer wall speed | 45 mm/s |
| Initial layer speed | 20 mm/s |
| Travel speed | 120 mm/s |
| Retraction distance | 1.0 mm (Micro Swiss maximum: 1.5 mm) |
| Z hop | 0.4 mm |
| Brim width | 4 mm |
| Relative extrusion, coasting | Off |

## Restoring the printer from scratch

1. Write MainsailOS to the Raspberry Pi card and start it.
2. Connect the printer by USB and run `ls /dev/serial/by-id/*`.
3. Upload `printer.cfg`, `macros.cfg` and `motion_test.cfg` on the **Machine** page in Mainsail.
4. If the address from step 2 is different, change `serial:` in the `[mcu]` section.
5. Restart Klipper with `sudo systemctl restart klipper`.
6. Check the endstops with `QUERY_ENDSTOPS` before the first `G28`.
7. Run `PROBE_CALIBRATE` and `BED_MESH_CALIBRATE` again if the nozzle, probe or bed was moved. Always run `PROBE_CALIBRATE` first.

If the mainboard firmware has to be rebuilt, use these options in `make menuconfig`:

- Micro-controller: STMicroelectronics STM32, model STM32G0B1
- Bootloader offset: 8KiB
- Clock reference: 8 MHz crystal
- Communication: USB (on PA11/PA12)

Copy `out/klipper.bin` to a FAT32 microSD card as `firmware.bin` and start the board with the card inserted.

## Known issues

- **Klipper stays in STARTUP after a restart:** the board sometimes disappears from USB. Turn the printer off, unplug USB for 30 seconds, connect everything again and run `sudo systemctl restart klipper`.
- **Layer shift:** a print shifted with `max_accel: 3000`. The same model printed correctly with 1000.

## References

- [Klipper documentation](https://www.klipper3d.org/)
- [Klipper configuration for the SKR Mini E3 V3.0](https://github.com/Klipper3d/klipper/blob/master/config/generic-bigtreetech-skr-mini-e3-v3.0.cfg)
- [MainsailOS documentation](https://docs.mainsail.xyz/)
