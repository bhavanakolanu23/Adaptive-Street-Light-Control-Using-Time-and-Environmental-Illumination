<div align="center">

# 🚦 Adaptive Street Light Control Using LPC2148

![Project Banner](banner.png.jpeg)

💡 **An Embedded C-based adaptive street lighting system built on the ARM7TDMI-S (NXP LPC2148) microcontroller.**  
*Automates streetlight operation by combining a user-configurable RTC schedule with real-time ambient illumination sensing via an LDR, reducing energy waste and improving operational efficiency.*<br>
**`Language: Embedded C`** • **`Architecture: ARM7TDMI-S`** • **`MCU: LPC2148`** • **`IDE: Keil uVision`** • **`Programmer: Flash Magic`**<br>
[🎯 Objective](#-project-objective) • [📌 Pinout](#-pin-configuration) • [📊 Architecture](#-block-diagram) • [🚀 Build & Flash](#-build-and-flash-instructions)

</div>

---

> [!IMPORTANT]
> **Dual-Condition Fail-Safe Control:** The streetlight switches **ON** only when the current RTC time falls within the configured operating window **AND** measured ambient illumination drops below `THRESHOLD` (`20`). This prevents daytime power waste while ensuring reliable illumination during overcast weather.

---

## 📑 Table of Contents

- 🎯 [Project Objective](#-project-objective)
- 🖥️ [System Overview](#%EF%B8%8F-system-overview)
- ✨ [Key Features](#-key-features)
- 🛠️ [Hardware Components](#%EF%B8%8F-hardware-components)
- 📌 [Pin Configuration](#-pin-configuration)
- ⚙️ [System Operation](#%EF%B8%8F-system-operation)
- ⏱️ [Clock Configuration](#%EF%B8%8F-clock-configuration)
- 🧩 [Firmware Modules](#-firmware-modules)
- 🔧 [Firmware Configuration](#%EF%B8%8F-firmware-configuration)
- 📊 [Block Diagram](#-block-diagram)
- 🚀 [Build and Flash Instructions](#-build-and-flash-instructions)
- ✅ [Validation Checklist](#-validation-checklist)
- 📂 [Repository Structure](#-repository-structure)
- 🔮 [Future Improvements](#-future-improvements)

---

## 🎯 Project Objective

To implement an intelligent, bare-metal streetlight control system that uses **Real-Time Clock (RTC)** scheduling and environmental illumination sensing—paired with user-configurable ON/OFF timings through an **interrupt-driven menu system**—to lower power consumption and enhance operational reliability.

---

## 🖥️ System Overview

This project uses the ARM7TDMI-S based **NXP LPC2148** microcontroller to manage streetlight switching without manual intervention. The firmware integrates time-based scheduling with optical sensing across five subsystems:

- **🕒 Timekeeping:** The on-chip RTC tracks the live time and calendar date.
- **⌨️ User Input:** A 4×4 matrix keypad lets operators configure streetlight ON/OFF schedules and update RTC registers.
- **☀️ Ambient Sensing:** An LDR voltage-divider circuit feeds analog light levels into the LPC2148 on-chip 10-bit ADC.
- **📟 Status Interface:** A 16×2 character LCD displays current time, date, light intensity, and active system states.
- **⚡ Interrupt Menu:** An external hardware interrupt (`EINT0`) pauses normal operation to launch the configuration menu.

---

## ✨ Key Features

- **Flexible Scheduling:** Configurable streetlight ON and OFF schedules, including overnight windows crossing midnight.
- **Live RTC Setup:** Interactive RTC time and date configuration directly via the 4×4 keypad.
- **Optical Feedback:** LDR-based ambient light measurement using the LPC2148 10-bit ADC.
- **Dual-Condition Switching:** Deterministic logic combining RTC schedule validation + illumination threshold.
- **Real-Time Telemetry:** Continuous status monitoring on a 16×2 alphanumeric LCD.
- **Ergonomic Keypad Handling:** 4×4 matrix keypad scanning with numeric entry, backspace correction, and confirmation keys.
- **Interrupt-Driven Menu:** Non-blocking menu access triggered by external hardware interrupt (`EINT0`).
- **Modular Architecture:** Clean, reusable Embedded C peripheral drivers separated into `.c` and `*_defines.h` headers.

---

## 🛠️ Hardware Components

| Component | Role / Function | Notes |
| :--- | :--- | :--- |
| **NXP LPC2148** | Main 32-bit ARM7TDMI-S microcontroller | Runs bare-metal firmware at `60 MHz` CCLK |
| **LDR & Voltage Divider** | Ambient environmental light sensing | Feeds analog voltage into on-chip 10-bit ADC |
| **16×2 Alphanumeric LCD** | User interface and live status display | Shows RTC time, date, lux/ADC level & load state |
| **4×4 Matrix Keypad** | Schedule and RTC time/date configuration | Row-scanned input interface (`P1.16`–`P1.23`) |
| **On-Chip RTC** | Real-time clock and calendar tracking | Tracks hours, minutes, seconds, and date |
| **LED / Driver Stage** | Streetlight output indication | Configured with **active-low** drive logic |
| **Custom PCB** | Integrated hardware assembly & power routing | Schematic & photos stored in `hardware/images/` |


---

## 📌 Pin Configuration

The following pin assignments are defined in the current firmware headers (`kpm_defines.h`, `intrpt_defines.h`, `project_main_defines.h`):

| Signal | LPC2148 Pin | Peripheral Mode | Direction | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **Keypad Row 0** | `P1.16` | `GPIO` | Output | Matrix row scan line 0 |
| **Keypad Row 1** | `P1.17` | `GPIO` | Output | Matrix row scan line 1 |
| **Keypad Row 2** | `P1.18` | `GPIO` | Output | Matrix row scan line 2 |
| **Keypad Row 3** | `P1.19` | `GPIO` | Output | Matrix row scan line 3 |
| **Keypad Column 0** | `P1.20` | `GPIO` | Input | Matrix column sense line 0 |
| **Keypad Column 1** | `P1.21` | `GPIO` | Input | Matrix column sense line 1 |
| **Keypad Column 2** | `P1.22` | `GPIO` | Input | Matrix column sense line 2 |
| **Keypad Column 3** | `P1.23` | `GPIO` | Input | Matrix column sense line 3 |
| **Menu Interrupt** | `P0.1` | `EINT0` | Input | External Interrupt 0 (`VIC` vectored) |
| **Streetlight LED** | `P0.3` | `GPIO` | Output | **Active-low** output stage |
| **LDR Sensor** | `ADC Pin` | `AD0.x` | Analog In | Confirm exact ADC channel & `PINSEL` mux from PCB |

*LCD data and control pins are configured in `lcd_defines.h`. Refer to the hardware schematic for complete connection mappings.*

### ⚡ Active-Low Output Logic (`P0.3`)

| Pin State (`P0.3`) | Logic Level | Streetlight Load State |
| :--- | :---: | :--- |
| **`0` (`LOW`)** | Active | 💡 **Streetlight ON** |
| **`1` (`HIGH`)** | Idle | ⚫ **Streetlight OFF** |

---

## ⚙️ System Operation

1. **Initialization:** Configure GPIO, LCD, 4×4 keypad, on-chip RTC, ADC, and `EINT0`. Initialize the streetlight LED output (`P0.3`) to its `OFF` (`HIGH`) state.
2. **Menu Configuration (`ISR`):** Trigger `EINT0` (`P0.1`) to open the setup menu. Use the keypad to enter streetlight ON/OFF times (`onHH:onMM` to `offHH:offMM`) and adjust the RTC date/time.
3. **Schedule Check:** Read the current RTC time and check whether it lies inside the configured operating window.
4. **Illumination Sensing:** Sample the LDR voltage through the 10-bit ADC and compute the ambient light level.
5. **Control Decision:** Switch the streetlight LED **ON** (`P0.3 = LOW`) only if the schedule is active **AND** measured illumination is below `THRESHOLD`; otherwise keep it **OFF** (`P0.3 = HIGH`).
6. **Display Refresh:** Continuously update the 16×2 LCD with the live time, date, light intensity, and streetlight status.

> [!TIP]
> **Midnight Wrap-Around Support:** The scheduler includes wrap-around comparison logic to seamlessly handle operating windows that cross midnight (e.g., `18:00` to `06:00`). Verify boundary transitions on target hardware with your chosen test timings.

---

## ⏱️ Clock Configuration

The firmware clock tree and ADC prescaler parameters are configured as follows:

| Parameter | Symbol | Value | Derivation / Notes |
| :--- | :---: | :---: | :--- |
| **External Crystal** | `FOSC` | `12 MHz` | On-board reference crystal oscillator |
| **CPU Core Clock** | `CCLK` | `60 MHz` | `FOSC × M` (`M = 5`, `P = 2` in `Startup.s`) |
| **Peripheral Bus Clock** | `PCLK` | `15 MHz` | `CCLK / 4` (`VPBDIV = 0x00`) |
| **ADC Clock** | `ADC_CLK` | `3 MHz` | Within LPC2148 `≤ 4.5 MHz` ADC spec |
| **ADC Clock Divider** | `CLKDIV_VAL` | `4` | `(PCLK / ADC_CLK) - 1 = (15 / 3) - 1` |

```c
/* ADC Clock Prescaler Formula (ADC_defines.h) */
#define CLKDIV_VAL ((PCLK / ADC_CLK) - 1)  /* Evaluates to 4 for 3 MHz ADC_CLK */
```
## 📊 Block Diagram

![block1 Banner](block1.jpg)

---
## 🏗️ System Architecture

The firmware follows a **layered bare-metal architecture** that isolates hardware register manipulation from application decision logic:

```mermaid
graph TD
    subgraph APP ["🧠 Application & Control Layer"]
        MAIN["<b>project_main.c</b><br/>Dual-Condition Decision Engine<br/>(RTC Window && Lux &lt; Threshold)"]
        MENU["<b>settime.c</b><br/>Interactive Configuration State Machine<br/>(Edit RTC Date/Time &amp; ON/OFF Schedule)"]
    end

    subgraph HAL ["⚙️ Hardware Abstraction & Driver Layer"]
        RTC["<b>rtc.c</b><br/>On-Chip RTC Driver"]
        LDR["<b>ldr.c / ADC.c</b><br/>10-Bit ADC &amp; Lux Conversion"]
        KPM["<b>kpm.c</b><br/>4×4 Matrix Keypad Scanner"]
        LCD["<b>lcd.c</b><br/>16×2 Alphanumeric LCD Driver"]
        INT["<b>intrpt.c</b><br/>VIC &amp; EINT0 ISR Handler"]
        DLY["<b>delay.c</b><br/>Calibrated Timing Routines"]
    end

    subgraph HW ["🔌 NXP LPC2148 Physical Peripherals"]
        P_RTC[("Internal RTC<br/>Registers")]
        P_ADC[("ADC0 Channel<br/>(LDR Divider)")]
        P_KPM[("GPIO Port 1<br/>P1.16 – P1.23")]
        P_LCD[("GPIO Data/Ctrl<br/>(lcd_defines.h)")]
        P_INT[("External IRQ<br/>P0.1 (EINT0)")]
        P_LED[("Streetlight Driver<br/>P0.3 (Active-Low)")]
    end

    MAIN --> RTC & LDR & LCD
    MAIN -->|Active-Low Switch| P_LED
    INT -.->|Triggers Setup Mode| MENU
    MENU --> KPM & LCD & RTC
    RTC <--> P_RTC
    LDR <--> P_ADC
    KPM <--> P_KPM
    LCD --> P_LCD
    P_INT -.-> INT
```

### Architectural Design Highlights
* **Interrupt-Driven Menu (`EINT0`):** Normal execution stays deterministic in the main loop until `P0.1` triggers `EINT0`, cleanly pausing automation to launch the keypad configuration state machine (`settime.c`).
* **Decoupled Driver Definitions:** Hardware register masks and pin mappings live strictly inside `*_defines.h` headers, allowing PCB pin remapping without modifying driver `.c` logic.
* **Fail-Safe Output State:** On reset (`Startup.s` → `project_main.c`), `P0.3` is immediately driven `HIGH` (`OFF`) before peripheral initialization completes to prevent unintended power-on flashes.

---

## 🚀 Build and Flash Instructions

### 1️⃣ Prerequisites
* **IDE & Compiler:** [Keil µVision (MDK-ARM)](https://keil.com) with the **ARM7 / NXP LPC2148 Legacy Device Support Pack** installed.
* **ISP Programmer:** [Flash Magic](https://flashmagictool.com) for serial flashing via UART0.
* **Hardware Interface:** USB-to-TTL (UART0) converter connected to `TXD0` (`P0.0`) and `RXD0` (`P0.1`), with `P0.14` (`BSL`) pulled `LOW` during reset to enter ISP bootloader mode.

### 2️⃣ Clone & Configure in Keil µVision

```bash
git clone https://github.com<your-username>/Adaptive-Street-Light-Control.git
cd Adaptive-Street-Light-Control
```

1. **Open / Create Project:** Launch **Keil µVision**, open the existing `.uvproj` / `.uvprojx` file (or create a new project targeting **NXP → LPC2148**).
2. **Add Source Files:** Add `Startup.s` and all `.c` files from `src/` into your project Source Group.
3. **Configure Include Path:** Go to **Project → Options for Target → C/C++** and add `./include` to **Include Paths**.
4. **Verify Target & Clock Settings:**
   * Under **Target**, set **Xtal (MHz)** to `12.0`.
   * Ensure `Startup.s` configures `M = 5`, `P = 2` (`CCLK = 60 MHz`) and `VPBDIV = 0x00` (`PCLK = 15 MHz`).
5. **Generate `.hex` Output:** Under **Output**, check ✅ **Create HEX File**, then press **F7 (Build Target)** and confirm `0 Error(s), 0 Warning(s)`.

### 3️⃣ Flash Firmware via Flash Magic (UART0 ISP)

| Flash Magic Setting | Recommended Value |
| :--- | :--- |
| **Device** | `LPC2148` |
| **COM Port** | Check Windows Device Manager (`COMx`) |
| **Baud Rate** | `38400` or `9600` bps |
| **Interface** | `None (ISP)` |
| **Oscillator (MHz)** | `12.000` |
| **Erase Option** | ✅ `Erase blocks used by Hex File` |
| **Verify Option** | ✅ `Verify after programming` |

1. Place the LPC2148 board into **ISP Programming Mode** (hold `ISP` / `P0.14` LOW, press & release `RESET`, then release `ISP`).
2. Browse and select the compiled `.hex` file from your Keil `Objects/` output folder.
3. Click **Start** to flash and verify the firmware.
4. Press the hardware **RESET** button (with `ISP` released) to boot into the application.


## 🧩 Firmware Modules

| Module | Source & Header Files | Responsibility |
| :--- | :--- | :--- |
| **Application Core** | `project_main.c`, `project_main.h`, `project_main_defines.h` | Main control loop, schedule evaluation, and streetlight decision logic |
| **System Types & Macros** | `types.h`, `defines.h` | Fixed-width type aliases (`u8`, `u16`, `u32`) and GPIO bit-manipulation macros |

---
---

## 🔧 Firmware Configuration

All tunable system thresholds, hardware pin mappings, and schedule boundaries are centralized in the `include/*_defines.h` header files so you can calibrate behavior without modifying core driver logic.

### 1️⃣ Ambient Light Threshold (`ldr_defines.h` / `project_main_defines.h`)

```c
/* Ambient Brightness Cut-Off Threshold (Scaled Illumination Value) */
#define THRESHOLD 20
```

| Parameter | Default Value | Header File | Purpose |
| :--- | :---: | :--- | :--- |
| **`THRESHOLD`** | `20` | `ldr_defines.h` | Streetlight turns **ON** only when measured ambient light drops below this value during an active schedule window. |
| **`CLKDIV_VAL`** | `4` | `ADC_defines.h` | Sets 10-bit ADC sampling clock to `3 MHz` from `15 MHz` `PCLK` (`(15 / 3) - 1`). |

> [!TIP]
> **Field Calibration Guide:** Measure the raw ADC / scaled light values displayed on the 16×2 LCD under **bright daylight**, **overcast twilight**, and **nighttime** conditions on your assembled PCB. Adjust `THRESHOLD` midway between twilight and dark readings to match your specific LDR resistance and voltage-divider resistor values.

---

### 2️⃣ Runtime Schedule & RTC Variables (`project_main.c` / `settime.c`)

Operating time boundaries are stored in global runtime variables and updated dynamically via the `EINT0` (`P0.1`) keypad setup menu:

| Variable | Type | Range | Description |
| :--- | :---: | :---: | :--- |
| **`onHH`** | `u8` / `int` | `00 – 23` | Scheduled Streetlight **ON** Hour (24-hour format) |
| **`onMM`** | `u8` / `int` | `00 – 59` | Scheduled Streetlight **ON** Minute |
| **`offHH`** | `u8` / `int` | `00 – 23` | Scheduled Streetlight **OFF** Hour (24-hour format) |
| **`offMM`** | `u8` / `int` | `00 – 59` | Scheduled Streetlight **OFF** Minute |

#### Supported Schedule Modes
* **Same-Day Window (`onTime < offTime`):** Active when `currentTime >= onTime && currentTime < offTime` *(e.g., `18:00` → `23:30`)*.
* **Midnight Wrap-Around Window (`onTime > offTime`):** Active when `currentTime >= onTime || currentTime < offTime` *(e.g., `18:30` → `06:00`)*.

---

### 3️⃣ Pin & Logic Polarity Macros (`project_main_defines.h` / `kpm_defines.h`)

```c
/* Streetlight Output Pin & Active-Low Logic */
#define LED_PIN        3          /* P0.3 connected to driver stage */
#define LED_ON()       (IOCLR0 = (1 << LED_PIN))   /* Drive LOW to turn ON  */
#define LED_OFF()      (IOSET0 = (1 << LED_PIN))   /* Drive HIGH to turn OFF */

/* 4x4 Matrix Keypad GPIO Port 1 Pin Group */
#define KPM_ROW_START  16         /* P1.16 – P1.19 (Outputs) */
#define KPM_COL_START  20         /* P1.20 – P1.23 (Inputs)  */
```


## ✅ Validation Checklist

> [!NOTE]
> Complete these hardware-in-the-loop (HIL) verification checks on the assembled **NXP LPC2148** target board before deploying or publishing final builds.

### 🔌 Hardware & Peripheral Bring-Up
- [ ] **ADC Channel & Mux:** Confirm the LDR voltage divider connects to the exact `AD0.x` channel configured in `PINSEL` (`ADC_defines.h`).
- [ ] **16×2 LCD Interface:** Verify data (`D4–D7` / `D0–D7`) and control (`RS`, `RW`, `EN`) pin mappings against `lcd_defines.h`.
- [ ] **4×4 Matrix Keypad:** Validate row (`P1.16`–`P1.19`) and column (`P1.20`–`P1.23`) continuity and key-decode matrix accuracy.
- [ ] **Active-Low Driver Stage:** Confirm streetlight load turns **ON** when `P0.3 = LOW (0)` and **OFF** when `P0.3 = HIGH (1)`.

### ⏱️ Firmware Logic & Edge-Case Testing
- [ ] **RTC Persistence & Accuracy:** Verify date/time updates via keypad and confirm 1-second tick accuracy (`32.768 kHz` / prescaler setup).
- [ ] **Same-Day Schedule Window:** Test normal daytime/evening window transitions (e.g., `18:00` → `23:00`).
- [ ] **Midnight Wrap-Around Window:** Test overnight schedules crossing `00:00` (e.g., `18:00` → `06:00`).
- [ ] **Exact Boundary Transitions:** Verify clean state switching right at `onHH:onMM` and `offHH:offMM`.
- [ ] **LDR Threshold Calibration:** Calibrate `THRESHOLD` (`20`) under ambient daylight, twilight, and dark conditions.
- [ ] **Interrupt & Keypad Robustness:** Verify `EINT0` (`P0.1`) menu entry/exit and test invalid digit entry, backspace correction, and rapid key presses.

---

## 📂 Repository Structure

```text
Adaptive-Street-Light-Control/
├── src/                        # Application & bare-metal peripheral drivers (.c / .s)
├── include/                    # Register masks, pin mappings & prototypes (.h)
├── hardware/
│   ├── README.md               # Hardware documentation, BOM & assembly notes
│   └── images/                 # Schematic diagrams, PCB layout & board photos
├── docs/
│   └── project_report.pdf      # Architecture notes, flowcharts & test results
├── banner.png.jpeg             # Project hero banner
├── block.jpeg                  # System hardware block diagram
└── README.md                   # Project overview, setup & usage guide
```

<details>
<summary><b>📁 Click to expand complete source & header file tree (<code>src/</code> & <code>include/</code>)</b></summary>

```text
Adaptive-Street-Light-Control/
├── src/
│   ├── Startup.s               # LPC2148 startup assembly, PLL (60 MHz) & stack setup
│   ├── project_main.c          # Main application loop & dual-condition control logic
│   ├── ADC.c                   # On-chip 10-bit ADC initialization & conversion
│   ├── delay.c                 # Calibrated millisecond/microsecond software delays
│   ├── intrpt.c                # VIC & External Interrupt (EINT0) configuration & ISR
│   ├── kpm.c                   # 4x4 matrix keypad row/column scanning & decoding
│   ├── lcd.c                   # 16x2 alphanumeric LCD driver routines
│   ├── ldr.c                   # LDR ambient light sensing & intensity calculation
│   ├── rtc.c                   # On-chip RTC initialization & live time/date reads
│   └── settime.c               # Menu-driven RTC time/date & schedule configuration
└── include/
    ├── types.h                 # Fixed-width data type aliases (u8, u16, u32, etc.)
    ├── defines.h               # General GPIO bit-manipulation macros
    ├── project_main.h          # Main application function prototypes
    ├── project_main_defines.h  # Main application pin & threshold definitions
    ├── ADC.h                   # ADC driver function prototypes
    ├── ADC_defines.h           # ADC register bit masks & CLKDIV_VAL constants
    ├── delay.h                 # Delay function prototypes
    ├── delay_defines.h         # Delay timing constants
    ├── intrpt.h                # Interrupt initialization & ISR declarations
    ├── intrpt_defines.h        # VIC & EINT0 register definitions
    ├── kpm.h                   # Keypad driver function prototypes
    ├── kpm_defines.h           # Keypad row/column GPIO pin definitions (P1.16-P1.23)
    ├── lcd.h                   # LCD driver function prototypes
    ├── lcd_defines.h           # LCD command codes & data/control pin mappings
    ├── ldr.h                   # LDR sensor function prototypes
    ├── ldr_defines.h           # LDR ADC channel & THRESHOLD macros
    ├── rtc.h                   # RTC driver function prototypes
    ├── rtc_defines.h           # RTC register & prescaler definitions
    ├── settime.h               # Time/schedule configuration prototypes
    └── settime_defines.h       # Menu state & input boundary definitions
```

</details>

---

## 🔮 Future Improvements

| Enhancement | Technical Approach | Expected Benefit |
| :--- | :--- | :--- |
| **🌗 ADC Hysteresis Band** | Implement dual upper/lower thresholds (`THRESHOLD ± 5` ADC counts) in `ldr.c` | Eliminates rapid relay/LED chattering during gradual dusk and dawn transitions |
| **💾 Non-Volatile Memory** | Persist `onHH:onMM` and `offHH:offMM` schedules in on-chip Flash (IAP) or external I2C EEPROM (`AT24C32`) | Retains user-configured schedules across complete power outages |
| **🔆 Adaptive PWM Dimming** | Replace binary GPIO switching (`P0.3`) with LPC2148 hardware PWM (`PWM1`–`PWM6`) | Dims streetlights to 30%–50% during low-traffic late-night hours for extra energy savings |
| **⚡ Current & Fault Sensing** | Add an ACS712 current sensor on an auxiliary ADC channel to detect open/shorted lamps | Enables automated hardware fault detection and maintenance alerts |
| **📡 IoT Remote Telemetry** | Interface an ESP8266/ESP32 or GSM module over `UART0`/`UART1` | Allows remote schedule updates, energy logging, and centralized dashboard monitoring |

