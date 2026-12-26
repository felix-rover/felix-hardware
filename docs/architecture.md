# Hardware Architecture & Inter-Sheet Signals

This document tracks the hierarchical signals routed between schematic sheets in `Rover_PCB_v1.kicad_sch`:

- `Power_Supply` (`sheets/Power_Supply.kicad_sch`)
- `MCU_core` (`sheets/MCU_core.kicad_sch`)
- `Motor_Drivers` (`sheets/Motor_Drivers.kicad_sch`)
- `Sensors_IO` (`sheets/Sensors_IO.kicad_sch`)

## Inter-Sheet Hierarchical Signal Table

| Signal Name | Source Sheet | Destination Sheet | Voltage / Type | Description |
| :--- | :--- | :--- | :--- | :--- |
| `_TBD_` | `Power_Supply` | `MCU_core` | e.g. `3.3V / Power` | Regulated logic supply rail |
| `_TBD_` | `Power_Supply` | `Motor_Drivers` | e.g. `VBAT / Power` | Unregulated motor supply rail |
| `_TBD_` | `MCU_core` | `Motor_Drivers` | e.g. `3.3V / PWM` | Motor speed/direction control signals |
| `_TBD_` | `MCU_core` | `Sensors_IO` | e.g. `3.3V / I2C / SPI / UART` | Sensor communication bus and I/O lines |
| `_TBD_` | `Sensors_IO` | `MCU_core` | e.g. `3.3V / Digital / Analog` | Sensor interrupts, encoders, and ADC feedback |

> Replace the placeholder rows above as hierarchical pins and labels are finalized in KiCad.
