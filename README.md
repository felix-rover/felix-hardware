# felix-hardware

Hardware design repository for the **F.E.L.I.X. rover** (`felix-rover` GitHub organization), built with **KiCad 10.0**.

## Repository Layout

```text
Rover_PCB_v1/
├── Rover_PCB_v1.kicad_pro       # KiCad 10 project configuration
├── Rover_PCB_v1.kicad_sch       # Top-level root schematic
├── Rover_PCB_v1.kicad_pcb       # PCB layout
├── sheets/                      # Hierarchical schematic sheets
│   ├── Power_Supply.kicad_sch   # Power regulation and distribution
│   ├── MCU_core.kicad_sch       # Microcontroller core, clock, debug, and support circuitry
│   ├── Motor_Drivers.kicad_sch  # Motor driver stages and actuator interfaces
│   └── Sensors_IO.kicad_sch     # Sensor buses, connectors, and external I/O
├── libs/                        # Project-local KiCad libraries
│   ├── symbols/                 # Custom schematic symbols (.kicad_sym)
│   ├── footprints/              # Custom PCB footprints (.pretty)
│   └── 3dmodels/                # Custom 3D models (.step / .wrl)
├── docs/                        # Hardware documentation and signal architecture
│   ├── architecture.md          # Inter-sheet hierarchical signal table
│   └── schematics/              # Exported schematic sheet PNG views
├── production/                  # Released manufacturing outputs (Gerbers, BOM, CPL)
│   ├── v1-breakout/             # v1 breakout-based hardware production artifacts
│   └── v2-smd/                  # v2 integrated SMD hardware production artifacts
└── scripts/                     # Automation, validation, and export scripts
```

## Hierarchical Schematic Modules

The root schematic (`Rover_PCB_v1.kicad_sch`) organizes the design into four modular sub-sheets under `sheets/`:

| Sheet Name | File | Responsibility |
| :--- | :--- | :--- |
| `Power_Supply` | `sheets/Power_Supply.kicad_sch` | 4S Li-ion input (`XT60` + `15A` fuse), `12V` motor buck, `6V` steering servo buck, `5V` logic buck, and `VBAT_SENSE` divider |
| `MCU_core` | `sheets/MCU_core.kicad_sch` | **Teensy 4.1** (48-pin breakout), 3.3 V logic pinout for 6 motors, 6 encoders, and sensor buses |
| `Motor_Drivers` | `sheets/Motor_Drivers.kicad_sch` | **3× TB6612FNG** + **6× JGB37-520** drive motors (4 active, 2 DNP) + **PCA9685** (`0x40`) for **4× Miuzei 20 kg steering servos** |
| `Sensors_IO` | `sheets/Sensors_IO.kicad_sch` | **Adafruit 2472 BNO055 IMU** (active), **VL6180X ToF** (optional/DNP), and 3.3 V headers for `I2C0`, `UART1`, and `SPI` |

> Inter-sheet signals are documented in [`docs/architecture.md`](docs/architecture.md).

## Schematic Views

### Top-Level Architecture (`Rover_PCB_v1.kicad_sch`)
![Top-Level Architecture](docs/schematics/Rover_PCB_v1.png)

### Power Supply (`sheets/Power_Supply.kicad_sch`)
![Power Supply Schematic](docs/schematics/Power_Supply.png)

### MCU Core (`sheets/MCU_core.kicad_sch`)
![MCU Core Schematic](docs/schematics/MCU_core.png)

### Motor Drivers & Steering Servos (`sheets/Motor_Drivers.kicad_sch`)
![Motor Drivers Schematic](docs/schematics/Motor_Drivers.png)

### Sensors & Expansion I/O (`sheets/Sensors_IO.kicad_sch`)
![Sensors and IO Schematic](docs/schematics/Sensors_IO.png)

## Versioning Strategy

Hardware revisions are managed using Git branches:

- **`main`**: Stable baseline and released hardware milestones.
- **`v1-breakout`**: Active development branch for the initial prototype revision using breakout modules and through-hole/header interconnects.
- **`v2-smd`**: Future revision branch migrating validated breakout circuits to fully integrated surface-mount (SMD) components.

Production exports (Gerbers, drill files, BOM, pick-and-place) for each revision are stored under `production/v1-breakout/` and `production/v2-smd/` respectively.

## Working with KiCad 10

- Open `Rover_PCB_v1.kicad_pro` directly in KiCad 10.0.
- Local lock files, backups (`*-backups/`), `.history/`, cache files (`fp-info-cache`), and local UI state (`*.kicad_prl`) are excluded by `.gitignore`.
- Commit `.kicad_pro`, `.kicad_sch`, `.kicad_pcb`, and everything under `libs/` and `sheets/` together when making design changes.
