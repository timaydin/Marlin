# Local configuration: DIY printer on a BTT SKR Pro v1.2

This document records the configuration choices for this DIY printer: what each group of settings in
`Marlin/Configuration.h` and `Marlin/Configuration_adv.h` was changed for, compared with Marlin's stock
configuration. The values themselves are only in those two files.

## Board and communication

- The board is a BigTreeTech SKR Pro v1.2 (STM32F407).
- The host connects over the board's native USB port (`SERIAL_PORT -1`).
- A second serial port is enabled on the board's UART 1 (`SERIAL_PORT_2`), with its own baud rate.
- `STRING_CONFIG_H_AUTHOR` names the owner of this configuration.

## Stepper drivers

- X, Y and E0 use TMC2209 drivers; Z uses a TMC5160.
- The TMC drivers are driven through software SPI (`TMC_USE_SW_SPI`).
- Z runs at a much higher current and a much coarser microstepping than stock (`Z_CURRENT`,
  `Z_MICROSTEPS`).
- Sensorless homing is not used: homing uses physical endstops.

## Kinematics and mechanics

- The printer is a CoreYX (`COREYX`), with a 300 × 300 × 300 mm build volume.
- The Z and E0 directions are inverted (`INVERT_Z_DIR`, `INVERT_E0_DIR`).
- The X, Y and Z min endstops and the probe read LOW when triggered (`*_ENDSTOP_HIT_STATE`).
- Z homes at a safe XY position (`Z_SAFE_HOMING`), because the probe sits off the nozzle.

## Motion

- Z acceleration is raised well above stock (`DEFAULT_MAX_ACCELERATION`).
- S-curve acceleration is on (`S_CURVE_ACCELERATION`).
- Babystepping is on (`BABYSTEPPING`).

## Toolhead profiles

The configuration carries two toolhead profiles. Each block that differs between them has the active one
uncommented and the other one commented out, labelled with the toolhead's name:

| Setting                       | Biqu H2 (active) | BMG / Super Volcano |
| ----------------------------- | ---------------- | ------------------- |
| `DEFAULT_AXIS_STEPS_PER_UNIT` | yes              | yes                 |
| `DEFAULT_KP` / `KI` / `KD`    | yes              | yes                 |
| `NOZZLE_TO_PROBE_OFFSET`      | yes              | not recorded        |

Switching toolheads means swapping the commented and uncommented lines in each labelled block. The probe
offset of the BMG / Super Volcano head has to be measured and added.

## Temperatures

- The hotend sensor is a PT1000 (`TEMP_SENSOR_0` type 1047); the bed uses the stock thermistor type.
- The hotend runs PID with tuned values for the active toolhead, and its PID output is capped slightly
  below full power (`PID_MAX`).
- The bed runs PID (`PIDTEMPBED`) with values tuned for the CoreMax 300 Pro bed. The stock example
  values are kept, commented out, above them.

## Probing and levelling

- A fixed-mounted probe (`FIX_MOUNTED_PROBE`) is used for Z homing and levelling.
- Bed and hotend are heated before probing (`PREHEAT_BEFORE_PROBING`), so the mesh is taken at
  printing temperature.
- Levelling is Unified Bed Leveling (`AUTO_BED_LEVELING_UBL`), stored in EEPROM (`EEPROM_SETTINGS`).
- Assisted tramming is on, with its wizard on the LCD and deviations reported in mm. The tramming
  points sit 50 mm in from each corner of the bed, and the bed screws are M4, turned clockwise
  (`TRAMMING_SCREW_THREAD`).

## Diagnostics

These are on for commissioning the printer and can be turned off once it runs reliably:

- `Z_MIN_PROBE_REPEATABILITY_TEST` (`M48`)
- `DEBUG_LEVELING_FEATURE`
- `MONITOR_DRIVER_STATUS` and `TMC_DEBUG`

## Building

The PlatformIO environment for this board is `BTT_SKR_PRO`; `platformio.ini` does not select it by
default, so it is named on the command line:

```bash
pio run -e BTT_SKR_PRO
```
