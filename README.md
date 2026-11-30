# Adaptive Street Light Control Using LPC2148

![Project Banner](hardware/images/banner.png)

An Embedded C-based adaptive street lighting system built on the ARM7 LPC2148 microcontroller. It automates streetlight operation by combining a user-configurable RTC schedule with real-time ambient illumination sensing via an LDR, reducing energy waste and improving operational efficiency.

---

## Table of Contents

- [Project Objective](#project-objective)
- [System Overview](#system-overview)
- [Key Features](#key-features)
- [Hardware Components](#hardware-components)
- [Pin Configuration](#pin-configuration)
- [System Operation](#system-operation)
- [Clock Configuration](#clock-configuration)
- [Firmware Modules](#firmware-modules)
- [Firmware Configuration](#firmware-configuration)
- [Build and Flash Instructions](#build-and-flash-instructions)
- [Hardware Prototype & Diagrams](#hardware-prototype--diagrams)
- [Validation Checklist](#validation-checklist)
- [Project Structure](#project-structure)
- [Repository Structure](#repository-structure)
- [Future Improvements](#future-improvements)

---

## Project Objective

To implement an intelligent streetlight control system that uses Real-Time Clock (RTC) scheduling and environmental illumination sensing—paired with user-configurable ON/OFF timings through an interrupt-driven menu system—to lower power consumption and enhance operational reliability.

---

## System Overview

This project uses the ARM7TDMI-S based **NXP LPC2148** microcontroller to manage streetlight switching without manual intervention. The firmware integrates time-based scheduling with optical sensing:

- **Timekeeping:** The on-chip RTC tracks the live time and calendar date.
- **User Input:** A 4×4 matrix keypad lets operators configure streetlight ON/OFF schedules and update RTC registers.
- **Ambient Sensing:** An LDR sensor circuit feeds analog light levels into the LPC2148 on-chip ADC.
- **Status Interface:** A 16×2 character LCD displays current time, date, light intensity, and active system states.
- **Interrupt Menu:** An external interrupt (`EINT0`) pauses normal operation to launch the configuration menu.

The streetlight switches **ON** only when the current time falls within the active schedule window **and** the measured ambient illumination drops below the configured threshold. The LED output stage in the current firmware uses **active-low** logic.

---

## Key Features

- Configurable streetlight ON and OFF schedules (including overnight windows crossing midnight).
- Interactive RTC time and date configuration via keypad.
- LDR-based ambient light measurement using the LPC2148 10-bit ADC.
- Dual-condition automatic control (RTC schedule + illumination threshold).
- Real-time status monitoring on a 16×2 alphanumeric LCD.
- 4×4 matrix keypad support with numeric entry, backspace correction, and confirmation keys.
- Non-blocking menu access triggered by external hardware interrupt (`EINT0`).
- Clean, modular Embedded C peripheral drivers.

---

## Hardware Components

| Component | Purpose |
| :--- | :--- |
| **LPC2148** | Main 32-bit ARM7 microcontroller |
| **LDR & Voltage Divider** | Ambient environmental light sensing |
| **16×2 LCD** | User interface and live status display |
| **4×4 Matrix Keypad** | Schedule and RTC time/date configuration |
| **On-Chip RTC** | Real-time clock and calendar tracking |
| **LED / Driver Stage** | Streetlight output indication (active-low) |
| **Custom PCB** | Integrated hardware assembly and power routing |

> **Hardware Note:** Place your final schematic and PCB photographs inside the `hardware/images/` directory, and verify the exact LDR ADC channel and LCD pin wiring against your physical board before publishing.

---

## Pin Configuration

The following pin assignments are defined in the current firmware headers:

| Signal | LPC2148 Pin | Notes |
| :--- | :--- | :--- |
| **Keypad Row 0** | `P1.16` | GPIO Output |
| **Keypad Row 1** | `P1.17` | GPIO Output |
| **Keypad Row 2** | `P1.18` | GPIO Output |
| **Keypad Row 3** | `P1.19` | GPIO Output |
| **Keypad Column 0** | `P1.20` | GPIO Input |
| **Keypad Column 1** | `P1.21` | GPIO Input |
| **Keypad Column 2** | `P1.22` | GPIO Input |
| **Keypad Column 3** | `P1.23` | GPIO Input |
| **Menu Interrupt** | `P0.1` | `EINT0` (External Interrupt 0) |
| **Streetlight LED** | `P0.3` | Active-low output |
| **LDR Sensor** | `ADC Pin` | Confirm exact ADC channel & `PINSEL` mux from PCB |

*LCD data and control pins are configured in `lcd_defines.h`. Refer to the hardware schematic for complete connection mappings.*

### Active-Low LED Logic
- **GPIO `LOW` (`0`):** Streetlight LED **ON**
- **GPIO `HIGH` (`1`):** Streetlight LED **OFF**

---

## System Operation

1. **Initialization:** Configure GPIO, LCD, 4×4 keypad, on-chip RTC, ADC, and `EINT0`. Initialize the streetlight LED output to its `OFF` (`HIGH`) state.
2. **Menu Configuration:** Trigger `EINT0` (`P0.1`) to open the setup menu. Use the keypad to enter streetlight ON/OFF times and adjust the RTC date/time.
3. **Schedule Check:** Read the current RTC time and check whether it lies inside the configured operating window.
4. **Illumination Sensing:** Sample the LDR voltage through the ADC and compute the ambient light level.
5. **Control Decision:** Switch the streetlight LED **ON** only if the schedule is active **and** measured illumination is below `THRESHOLD`; otherwise keep it **OFF**.
6. **Display Refresh:** Continuously update the 16×2 LCD with the live time, date, and streetlight status.

*The scheduler includes wrap-around logic to support operating windows that cross midnight (e.g., `18:00` to `06:00`). Verify boundary transitions on target hardware with your chosen test timings.*

---

## Clock Configuration

The firmware clock parameters are configured as follows:

| Parameter | Value |
| :--- | :--- |
| **External Crystal (`FOSC`)** | `12 MHz` |
| **CPU Clock (`CCLK`)** | `60 MHz` |
| **Peripheral Clock (`PCLK`)** | `15 MHz` |
| **ADC Clock (`ADC_CLK`)** | `3 MHz` |
| **ADC Clock Divider (`CLKDIV_VAL`)** | `4` |

The ADC clock divider is derived using:

```c
CLKDIV_VAL = (PCLK / ADC_CLK) - 1;
```

*Ensure your startup file (`Startup.s`) configures the PLL multiplier (`M = 5`, `P = 2`) and VPB divider (`VPBDIV = 0x00`) to match these frequencies.*

---

## Firmware Modules

| File(s) | Responsibility |
| :--- | :--- |
| `main.c` | Main application loop and streetlight control decision logic |
| `types.h` | Project-specific data type aliases |
| `defines.h` | General GPIO bit-manipulation macros |
| `lcd.c`, `lcd.h` | 16×2 LCD initialization and display routines |
| `lcd_defines.h` | LCD command codes and pin mappings |
| `kpm.c`, `kpm.h` | 4×4 matrix keypad scanning and key decoding |
| `kpm_defines.h` | Keypad row and column pin definitions |
| `ADC.c`, `ADC.h` | On-chip ADC setup and analog-to-digital conversion |
| `ADC_defines.h` | ADC clock divider and control register bit masks |
| `RTC.c`, `RTC.h` | RTC initialization, time/date setting, and register reads |
| `RTC_defines.h` | RTC register and clock prescaler definitions |
| `delay.c`, `delay.h` | Calibrated software delay functions |
| `intrp.c`, `intrp.h` | External interrupt (`EINT0`) configuration and ISR |

---

## Firmware Configuration

The ambient brightness threshold is defined in the application header/source:

```c
#define THRESHOLD 20
```

- **Threshold Calibration:** Adjust `THRESHOLD` based on raw ADC readings measured under bright and dark conditions on your assembled PCB, as calculated illumination depends on your specific LDR and voltage-divider resistor values.
- **Schedule Variables:** Active operating boundaries are stored in `onHH`, `onMM`, `offHH`, and `offMM`.

---

## Build and Flash Instructions

1. Install **Keil µVision** along with the **NXP LPC2148** legacy device support pack.
2. Open the Keil project file (`.uvproj` / `.uvprojx`) or create a new project targeting `LPC2148`.
3. Verify the target crystal frequency (`12.0 MHz`), PLL settings, and peripheral clock divider.
4. Add all `.c` source files from `src/` and configure the include path to point to `include/`.
5. Compile the project and verify there are zero build errors.
6. Enable **Create HEX File** in target output options and rebuild.
7. Flash the generated `.hex` file onto the LPC2148 board using **Flash Magic** (via UART0 ISP).
8. Test keypad responsiveness, RTC updates, LDR ADC readings, LCD output, and active-low LED switching.

---

## Hardware Prototype & Diagrams

| Custom PCB & Circuit Schematic | Physical Hardware & LCD Output |
| :---: | :---: |
| ![Circuit Schematic](hardware/images/schematic.png) | ![Hardware Setup](hardware/images/pcb_board.jpg) |

---

## Validation Checklist

- [ ] Confirm the LDR ADC channel matches the actual pin mux configuration.
- [ ] Verify LCD data and control line connections against `lcd_defines.h`.
- [ ] Validate 4×4 keypad row/column wiring and key character mapping.
- [ ] Verify RTC time and date setting, retention, and live readout.
- [ ] Test a same-day schedule window (e.g., `18:00`–`23:00`).
- [ ] Test an overnight schedule crossing midnight (e.g., `18:00`–`06:00`).
- [ ] Verify active-low LED ON (`LOW`) and OFF (`HIGH`) switching behavior.
- [ ] Calibrate `THRESHOLD` under ambient daylight and dark conditions.
- [ ] Test exact boundary transitions at `onHH:onMM` and `offHH:offMM`.
- [ ] Verify input handling for invalid keypad entries and rapid key presses.

---

## Project Structure
## Project Structure

```text
Adaptive-Street-Light-Control/
├── src/
│   ├── Startup.s               # LPC2148 startup assembly, PLL, and stack setup
│   ├── project_main.c          # Main application loop and streetlight control logic
│   ├── ADC.c                   # On-chip ADC initialization and conversion
│   ├── delay.c                 # Software delay routines
│   ├── intrpt.c                # External interrupt (EINT0) configuration and ISR
│   ├── kpm.c                   # 4x4 matrix keypad scanning and decoding
│   ├── lcd.c                   # 16x2 alphanumeric LCD driver routines
│   ├── ldr.c                   # LDR ambient light sensing and calculation
│   ├── rtc.c                   # On-chip RTC initialization and time/date reads
│   └── settime.c               # Menu-driven RTC time/date and schedule setup
├── include/
│   ├── types.h                 # Custom data type aliases (u8, u16, u32, etc.)
│   ├── defines.h               # General bit-manipulation macros
│   ├── project_main.h          # Main application prototypes and thresholds
│   ├── project_main_defines.h  # Main application pin and threshold definitions
│   ├── ADC.h                   # ADC driver function prototypes
│   ├── ADC_defines.h           # ADC register bit masks and clock divider values
│   ├── delay.h                 # Delay function prototypes
│   ├── delay_defines.h         # Delay timing constants
│   ├── intrpt.h                # Interrupt initialization and ISR declarations
│   ├── intrpt_defines.h        # VIC and EINT0 register definitions
│   ├── kpm.h                   # Keypad driver function prototypes
│   ├── kpm_defines.h           # Keypad row/column GPIO pin definitions
│   ├── lcd.h                   # LCD driver function prototypes
│   ├── lcd_defines.h           # LCD command codes and data/control pin mappings
│   ├── ldr.h                   # LDR sensor function prototypes
│   ├── ldr_defines.h           # LDR ADC channel and threshold macros
│   ├── rtc.h                   # RTC driver function prototypes
│   ├── rtc_defines.h           # RTC register and prescaler definitions
│   ├── settime.h               # Time/schedule configuration prototypes
│   └── settime_defines.h       # Menu state and input limit definitions
├── hardware/
│   ├── README.md               # Hardware documentation and assembly notes
│   └── images/                 # Schematic diagrams, PCB layout, and board photos
├── docs/
│   └── project_report.pdf      # Architecture notes, flowcharts, and test results
└── README.md                   # Project overview, setup, and usage guide
```

## Repository Structure

```text
Adaptive-Street-Light-Control/
├── src/                 # Application and peripheral driver .c files
├── include/             # Project header and pin definition .h files
├── hardware/
│   ├── README.md        # Hardware documentation and assembly notes
│   └── images/          # Schematic diagrams, PCB layout, and board photos
├── docs/
