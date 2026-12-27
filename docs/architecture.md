# Hardware Architecture & Inter-Sheet Signals

This document defines the hardware architecture, power rails, Teensy 4.1 pinout, and inter-sheet signals for **`Rover_PCB_v1`** (`v1-breakout`).

## System Overview

| Subsystem | Sheet | Main Components | Notes |
| :--- | :--- | :--- | :--- |
| **Power Supply** | `sheets/Power_Supply.kicad_sch` | 4S Li-ion input (`J7`, XT60), `15A` fuse (`F1`), `12V` Buck (`U5`, ≥10 A), `6V` Servo Buck (`U9`, ≥10 A + `1000uF`), `5V` Buck (`U6`, ≥3 A), `VBAT_SENSE` divider (`R2=47k`, `R3=10k`) | Regulates 4S battery (`12.0 V – 16.8 V`) to isolated `+12V` motor rail, `+6V` steering servo rail, and `+5V` Teensy rail |
| **MCU Core** | `sheets/MCU_core.kicad_sch` | **Teensy 4.1** (`U1`, 48-pin 2×24 breakout) | Strictly **3.3 V logic** (NOT 5 V tolerant); powered via `+5V` on `VIN`, generates `+3V3` |
| **Motor Drivers** | `sheets/Motor_Drivers.kicad_sch` | **3× TB6612FNG** (`U2`–`U4`), **6× JGB37-520** headers (`J1`–`J6`), **PCA9685** (`U10`, I2C `0x40`) + **4× Miuzei 20 kg 270° Steering Servos** (`J11`–`J14`) | 4 drive motors active (`M1`–`M4`), 2 DNP (`M5`–`M6`); 4 steering servos (`CH0=FL`, `CH1=FR`, `CH2=RL`, `CH3=RR`, 12 spare channels) |
| **Sensors & I/O** | `sheets/Sensors_IO.kicad_sch` | **Adafruit 2472 BNO055 IMU** (`U7`, active, I2C `0x28`), **VL6180X ToF** (`U8`, optional/DNP, I2C `0x29`), `I2C0` (`J8` + 4.7 kΩ pull-ups), `UART1` (`J9`), `SPI` (`J10`) | All sensors and expansion buses operate strictly at **3.3 V** |

## Critical Hardware Engineering Notes

> [!CAUTION]
> **4S Lithium Battery vs. TB6612FNG `VM` Limit:** A fully charged 4S Li-ion/LiPo pack reaches **16.8 V**, which **exceeds** the TB6612FNG recommended maximum (`13.5 V`) and absolute maximum rating (`15 V`). **Never connect `+BATT` directly to `VM`!** `Power_Supply` includes a dedicated high-current **12 V buck module (`U5`)** to supply a regulated `+12V` rail to all TB6612FNG drivers and JGB37-520 12 V motors.

> [!WARNING]
> **Teensy 4.1 3.3 V Logic & JGB37-520 Encoders:** Teensy 4.1 GPIOs are **NOT 5 V tolerant**. All TB6612FNG logic pins (`VCC`, `PWMA/B`, `AIN1/2`, `BIN1/2`, `STBY`) and all JGB37-520 encoder headers (`ENC_VCC`) are powered from **`+3V3`**. Verify before powering on that your JGB37-520 Hall-effect encoder boards operate reliably at 3.3 V (if a specific batch requires 5 V, add level shifters or voltage dividers on `ENCx_A/B`).

- **Safe Boot (`MOTOR_STBY`):** A shared `10k` pull-down resistor (`R1`) on `MOTOR_STBY` keeps all TB6612FNG outputs disabled while the Teensy 4.1 boots or resets.
- **Battery Monitoring (`VBAT_SENSE`):** The `47k / 10k` voltage divider (`R2`, `R3`) with `100nF` filter cap (`C7`) scales `16.8 V` down to **`2.95 V`** (`< 3.3 V` safe for Teensy 4.1 ADC pin `41 / A17`). Scale factor: $V_{\text{batt}} = V_{\text{ADC}} \times \frac{47 + 10}{10} = V_{\text{ADC}} \times 5.7$.

---

## Power Rails

| Rail | Source Sheet | Destination Sheets | Nominal / Range | Description |
| :--- | :--- | :--- | :--- | :--- |
| `+BATT` | `Power_Supply` (`J7` + `F1`) | `Power_Supply` (`U5`, `U6`, `R2`) | `14.8 V` (`12.0–16.8 V`) | Fused 4S Lithium battery bus (internal to `Power_Supply`) |
| `+12V` | `Power_Supply` (`U5`) | `Motor_Drivers` (`U2`–`U4` `VM`) | `12.0 V` (≥10 A) | Regulated motor power rail for TB6612FNGs & JGB37-520s |
| `+6V` | `Power_Supply` (`U9`) | `Motor_Drivers` (`U10` `V+`, `J11`–`J14`) | `6.0 V` (≥10 A) | Dedicated steering servo rail for 4× Miuzei 20 kg servos (`4.8–6.8 V`, isolated from `+5V`) |
| `+5V` | `Power_Supply` (`U6`) | `MCU_core` (`U1` `VIN_5V`) | `5.0 V` (≥3 A) | Regulated 5 V rail feeding Teensy 4.1 `VIN` |
| `+3V3` | `MCU_core` (`U1` `3V3`) | `Motor_Drivers`, `Sensors_IO` | `3.3 V` | Logic supply for TB6612FNG `VCC`, encoders, and sensor buses |
| `GND` | `Power_Supply` (`J7`) | All sheets | `0 V` | Common ground reference |

---

## Inter-Sheet Hierarchical Signal Table (Hierarchical Labels & Sheet Pins)

### Power Monitoring & Global Motor Enable

| Signal Name | Teensy 4.1 Pin | Source Sheet | Destination Sheet | Voltage / Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `VBAT_SENSE` | `41 (A17)` | `Power_Supply` | `MCU_core` | `0–2.95 V / Analog` | Scaled 4S battery voltage (`47k/10k` divider) |
| `MOTOR_STBY` | `8` | `MCU_core` | `Motor_Drivers` | `3.3 V / Digital` | Shared standby/enable for `U2`, `U3`, `U4` (`10k` pull-down) |

### Motor Control Signals (4 Active + 2 Expansion Ready)

| Signal Name | Teensy 4.1 Pin | Source Sheet | Destination Sheet | Voltage / Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `M1_PWM` | `2 (PWM)` | `MCU_core` | `Motor_Drivers` (`U2` `PWMA`) | `3.3 V / PWM` | Motor 1 speed PWM |
| `M1_IN1` | `9` | `MCU_core` | `Motor_Drivers` (`U2` `AIN1`) | `3.3 V / Digital` | Motor 1 direction input 1 |
| `M1_IN2` | `14 (A0)` | `MCU_core` | `Motor_Drivers` (`U2` `AIN2`) | `3.3 V / Digital` | Motor 1 direction input 2 |
| `M2_PWM` | `3 (PWM)` | `MCU_core` | `Motor_Drivers` (`U2` `PWMB`) | `3.3 V / PWM` | Motor 2 speed PWM |
| `M2_IN1` | `15 (A1)` | `MCU_core` | `Motor_Drivers` (`U2` `BIN1`) | `3.3 V / Digital` | Motor 2 direction input 1 |
| `M2_IN2` | `16 (A2)` | `MCU_core` | `Motor_Drivers` (`U2` `BIN2`) | `3.3 V / Digital` | Motor 2 direction input 2 |
| `M3_PWM` | `4 (PWM)` | `MCU_core` | `Motor_Drivers` (`U3` `PWMA`) | `3.3 V / PWM` | Motor 3 speed PWM |
| `M3_IN1` | `17 (A3)` | `MCU_core` | `Motor_Drivers` (`U3` `AIN1`) | `3.3 V / Digital` | Motor 3 direction input 1 |
| `M3_IN2` | `20 (A6)` | `MCU_core` | `Motor_Drivers` (`U3` `AIN2`) | `3.3 V / Digital` | Motor 3 direction input 2 |
| `M4_PWM` | `5 (PWM)` | `MCU_core` | `Motor_Drivers` (`U3` `PWMB`) | `3.3 V / PWM` | Motor 4 speed PWM |
| `M4_IN1` | `21 (A7)` | `MCU_core` | `Motor_Drivers` (`U3` `BIN1`) | `3.3 V / Digital` | Motor 4 direction input 1 |
| `M4_IN2` | `22 (A8)` | `MCU_core` | `Motor_Drivers` (`U3` `BIN2`) | `3.3 V / Digital` | Motor 4 direction input 2 |
| `M5_PWM` | `6 (PWM)` | `MCU_core` | `Motor_Drivers` (`U4` `PWMA`, DNP) | `3.3 V / PWM` | Motor 5 speed PWM (6-motor expansion) |
| `M5_IN1` | `23 (A9)` | `MCU_core` | `Motor_Drivers` (`U4` `AIN1`, DNP) | `3.3 V / Digital` | Motor 5 direction input 1 (6-motor expansion) |
| `M5_IN2` | `24 (A10)` | `MCU_core` | `Motor_Drivers` (`U4` `AIN2`, DNP) | `3.3 V / Digital` | Motor 5 direction input 2 (6-motor expansion) |
| `M6_PWM` | `7 (PWM)` | `MCU_core` | `Motor_Drivers` (`U4` `PWMB`, DNP) | `3.3 V / PWM` | Motor 6 speed PWM (6-motor expansion) |
| `M6_IN1` | `25 (A11)` | `MCU_core` | `Motor_Drivers` (`U4` `BIN1`, DNP) | `3.3 V / Digital` | Motor 6 direction input 1 (6-motor expansion) |
| `M6_IN2` | `26 (A12)` | `MCU_core` | `Motor_Drivers` (`U4` `BIN2`, DNP) | `3.3 V / Digital` | Motor 6 direction input 2 (6-motor expansion) |

### Quadrature Encoder Signals (JGB37-520)

| Signal Name | Teensy 4.1 Pin | Source Sheet | Destination Sheet | Voltage / Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `ENC1_A` / `ENC1_B` | `27` / `28` | `Motor_Drivers` (`J1`) | `MCU_core` | `3.3 V / Quadrature` | Motor 1 encoder channels A & B |
| `ENC2_A` / `ENC2_B` | `29` / `30` | `Motor_Drivers` (`J2`) | `MCU_core` | `3.3 V / Quadrature` | Motor 2 encoder channels A & B |
| `ENC3_A` / `ENC3_B` | `31` / `32` | `Motor_Drivers` (`J3`) | `MCU_core` | `3.3 V / Quadrature` | Motor 3 encoder channels A & B |
| `ENC4_A` / `ENC4_B` | `33` / `34` | `Motor_Drivers` (`J4`) | `MCU_core` | `3.3 V / Quadrature` | Motor 4 encoder channels A & B |
| `ENC5_A` / `ENC5_B` | `35` / `36` | `Motor_Drivers` (`J5`, DNP) | `MCU_core` | `3.3 V / Quadrature` | Motor 5 encoder channels A & B (6-motor expansion) |
| `ENC6_A` / `ENC6_B` | `37` / `38` | `Motor_Drivers` (`J6`, DNP) | `MCU_core` | `3.3 V / Quadrature` | Motor 6 encoder channels A & B (6-motor expansion) |

### Sensor & Communication Buses (`Sensors_IO`)

| Signal Name | Teensy 4.1 Pin | Source Sheet | Destination Sheet | Voltage / Type | Description |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `UART1_RX` | `0 (RX1)` | `Sensors_IO` (`J9`) | `MCU_core` | `3.3 V / UART` | Serial1 RX (e.g. companion computer / GPS / telemetry) |
| `UART1_TX` | `1 (TX1)` | `MCU_core` | `Sensors_IO` (`J9`) | `3.3 V / UART` | Serial1 TX |
| `SPI_CS` | `10 (CS)` | `MCU_core` | `Sensors_IO` (`J10`) | `3.3 V / SPI` | SPI Chip Select |
| `SPI_MOSI` | `11 (MOSI)` | `MCU_core` | `Sensors_IO` (`J10`) | `3.3 V / SPI` | SPI Master Out Slave In |
| `SPI_MISO` | `12 (MISO)` | `Sensors_IO` (`J10`) | `MCU_core` | `3.3 V / SPI` | SPI Master In Slave Out |
| `SPI_SCK` | `13 (SCK)` | `MCU_core` | `Sensors_IO` (`J10`) | `3.3 V / SPI` | SPI Clock |
| `I2C_SDA` | `18 (SDA0)` | `MCU_core` | `Sensors_IO` (`J8`, `U7`, `U8`), `Motor_Drivers` (`U10`) | `3.3 V / I2C` | I2C0 Data (`4.7k` pull-up `R4`; BNO055 `0x28`, VL6180X `0x29`, PCA9685 `0x40`) |
| `I2C_SCL` | `19 (SCL0)` | `MCU_core` | `Sensors_IO` (`J8`, `U7`, `U8`), `Motor_Drivers` (`U10`) | `3.3 V / I2C` | I2C0 Clock (`4.7k` pull-up `R5`) |
| `IMU_RST` | `39 (A15)` | `MCU_core` | `Sensors_IO` (`U7` `RST`) | `3.3 V / Digital` | Hardware reset for Adafruit 2472 BNO055 IMU |
| `TOF_XSHUT` | `40 (A16)` | `MCU_core` | `Sensors_IO` (`U8` `SHDN`, DNP) | `3.3 V / Digital` | Shutdown / enable control for optional VL6180X ToF |

> **Note (Adafruit 2472 BNO055):** Always power `U7` `VIN` from **`+3V3`** (never `+5V`) so its onboard I2C level shifter keeps `SDA/SCL` within Teensy 4.1's 3.3 V limit.

---

## PCB Layout Preparation (`v1-breakout`)

All 40 schematic symbols have verified footprints assigned and registered via [`fp-lib-table`](../fp-lib-table).

### Custom Breakout Footprints (`libs/footprints/felix_breakouts.pretty/`)

| Ref | Component | Footprint | Verified Mechanical Specs |
| :--- | :--- | :--- | :--- |
| `U1` | PJRC Teensy 4.1 | `felix_breakouts:Teensy_4.1` | `60.96 × 17.78 mm`, 2×24 THT (`2.54 mm` pitch, **`15.24 mm` / `0.6"`** row spacing) |
| `U2`–`U4` | TB6612FNG Breakout (`U4` DNP) | `felix_breakouts:TB6612FNG_SparkFun_ROB14451` | `20.32 × 20.32 mm`, 2×8 THT (`2.54 mm` pitch, **`17.78 mm` / `0.7"`** row spacing) |
| `U7` | Adafruit 2472 BNO055 IMU | `felix_breakouts:Adafruit_2472_BNO055` | `27.0 × 20.0 mm`, 1×6 `2.54 mm` header (`VIN, 3VO, GND, SDA, SCL, RST`), 4× M2.5 holes (`20 × 12 mm`) |
| `U8` | VL6180X ToF (DNP) | `felix_breakouts:VL6180X_Breakout_6Pin` | `20.5 × 18.0 mm`, 1×6 `2.54 mm` header + 2× M2.5 holes |
| `U10` | PCA9685 16-Ch (Adafruit 815) | `felix_breakouts:PCA9685_Adafruit_815` | `62.5 × 25.4 mm`, 4× M2.5 holes (`56.7 × 19.0 mm`), 6-pin control header (`GND, OE, SCL, SDA, VCC, V+`) + `CH0–CH3` |

### Standard KiCad 10 Footprints

| Ref | Component | Assigned Footprint |
| :--- | :--- | :--- |
| `J1`–`J6` | JGB37-520 Motor + Encoder (`J5`–`J6` DNP) | `Connector_JST:JST_PH_B6B-PH-K_1x06_P2.00mm_Vertical` |
| `J7` | 4S Battery Input (`XT60`) | `Connector_AMASS:AMASS_XT60PW-M_1x02_P7.20mm_Horizontal` |
| `F1` | Main 15 A Blade Fuse | `Fuse:Fuseholder_Blade_ATO_Littelfuse_Pudenz_2_Pin` |
| `U5`, `U6`, `U9` | Buck Modules (`12V`, `5V`, `6V`) | `TerminalBlock_Phoenix:TerminalBlock_Phoenix_MKDS-3-4-5.08_1x04_P5.08mm_Horizontal` (24 A rated screw terminals) |
| `J8`, `J9` | `I2C0` / `UART1` Headers | `Connector_PinHeader_2.54mm:PinHeader_1x04_P2.54mm_Vertical` |
| `J10` | `SPI` Header | `Connector_PinHeader_2.54mm:PinHeader_1x06_P2.54mm_Vertical` |
| `J11`–`J14` | 4× Steering Servo Headers | `Connector_PinHeader_2.54mm:PinHeader_1x03_P2.54mm_Vertical` |
| `R1`–`R5` | Resistors (THT) | `Resistor_THT:R_Axial_DIN0207_L6.3mm_D2.5mm_P7.62mm_Horizontal` |
| `C2, C4, C6, C7, C9` | `100nF` Decoupling Caps | `Capacitor_THT:C_Disc_D5.0mm_W2.5mm_P2.50mm` |
| `C1, C3, C5` / `C10` / `C8` | Bulk Electrolytic Caps (`100uF` / `470uF` / `1000uF`) | `Capacitor_THT:CP_Radial_D6.3mm_P2.50mm` / `D8.0mm_P3.50mm` / `D10.0mm_P5.00mm` |

### Configured PCB Netclasses (`Rover_PCB_v1.kicad_pro`)

| Netclass | Nets | Track Width | Clearance | Via (Dia / Drill) |
| :--- | :--- | :--- | :--- | :--- |
| `Default` | Signals (`I2C`, `SPI`, `UART`, `PWM`, `DIR`, `ENC`) | `0.25 mm` | `0.20 mm` | `0.60 / 0.30 mm` |
| `Power_Logic` | `+5V`, `+3V3` | `0.80 mm` | `0.25 mm` | `0.80 / 0.40 mm` |
| `Power_HighCurrent` | `+BATT`, `+12V`, `+6V`, `GND`, `M*_OUT_*` | `2.00 mm` *(use copper zones/pours)* | `0.30 mm` | `1.00 / 0.50 mm` |

