<div align="center">

# 🚦 Adaptive Street Light Control Using LPC2148

![Project Banner](banner.png.jpeg)

💡 **An Embedded C-based adaptive street lighting system built on the ARM7TDMI-S (NXP LPC2148) microcontroller.**  
*Automates streetlight operation by combining a user-configurable RTC schedule with real-time ambient illumination sensing via an LDR, reducing energy waste and improving operational efficiency.*

[![Language](https://shields.io)](https://wikipedia.org)
[![Architecture](https://shields.io)](https://nxp.com)
[![MCU](https://shields.io)](https://nxp.comdocs/en/data-sheet/LPC2141_42_44_46_48.pdf)
[![IDE](https://shields.io)](https://keil.com)
[![Programmer](https://shields.io)](https://flashmagictool.com)

[🎯 Objective](#-project-objective) • [📌 Pinout](#-pin-configuration) • [📊 Architecture](#-block-diagram) • [🚀 Build & Flash](#-build-and-flash-instructions)

</div>

---

> [!IMPORTANT]
> **Dual-Condition Fail-Safe Control:** The streetlight switches **ON** only when the current RTC time falls within the configured operating window **AND** measured ambient illumination drops below `THRESHOLD` (`20`). This prevents daytime power waste while ensuring reliable illumination during overcast weather.

---

## 📑 Table of Contents

- 🎯 [Project Objective](#-project-objective)
- 🖥️ [System Overview](#-system-overview)
- ✨ [Key Features](#-key-features)
- 🛠️ [Hardware Components](#-hardware-components)
- 📌 [Pin Configuration](#-pin-configuration)
- ⚙️ [System Operation](#-system-operation)
- ⏱️ [Clock Configuration](#-clock-configuration)
- 🧩 [Firmware Modules](#-firmware-modules)
- 🔧 [Firmware Configuration](#-firmware-configuration)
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

> [!NOTE]
> Place your final schematic and PCB photographs inside the `hardware/images/` directory, and verify the exact LDR ADC channel and LCD pin wiring against your physical board before publishing.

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

---

## 🧩 Firmware Modules

| Module | Source & Header Files | Responsibility |
| :--- | :--- | :--- |
| **Application Core** | `project_main.c`, `project_main.h`, `project_main_defines.h` | Main control loop, schedule evaluation, and streetlight decision logic |
| **System Types & Macros** | `types.h`, `defines.h` | Fixed-width type aliases (`u8`, `u16`, `u32`) and GPIO bit-manipulation macros |
