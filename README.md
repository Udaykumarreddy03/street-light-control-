# Adaptive Street Light Control Using Time and Environmental Illumination

An Embedded C project using the **LPC2148 ARM7 microcontroller** to control a streetlight according to the time maintained by the Real-Time Clock (RTC) and ambient illumination measured by an LDR sensor. The project includes an LCD, a 4×4 matrix keypad, and an external interrupt to enter the RTC time-editing menu.

## Project Overview

The controller reads the current time from the LPC2148 RTC and measures the LDR sensor output through ADC0 channel 0. It compares the time and measured voltage against conditions defined in the firmware, then switches an active-low LED to represent the streetlight. A 16×2 LCD displays the time, LDR voltage, and LED status.

## System Block Diagram

The following block diagram shows the main inputs, controller, and outputs of the implemented system.

```mermaid
flowchart LR
    subgraph Inputs
        RTC[Real-Time Clock]
        LDR[LDR Sensor]
        KP[4x4 Matrix Keypad]
        PB[Push Button]
    end

    subgraph Controller
        MCU[LPC2148 ARM7 Microcontroller]
        ADC[Internal ADC]
        LOGIC[Time and Light-Level Decision]
        EDIT[RTC Time-Edit Menu]
    end

    subgraph Outputs
        LCD[16x2 LCD Display]
        LED[Streetlight LED]
    end

    RTC --> MCU
    LDR --> ADC
    ADC --> MCU
    KP --> EDIT
    PB -->|EINT0 interrupt| MCU
    MCU --> EDIT
    EDIT -->|Updated time| MCU
    MCU --> LOGIC
    LOGIC -->|LED ON/OFF| LED
    MCU -->|Time, LDR voltage, status| LCD
```

**Diagram flow:** The RTC supplies the current time, while the LDR signal is sampled by the LPC2148 ADC. The controller evaluates the time and illumination conditions to switch the streetlight LED. The LCD displays system information. The push button triggers EINT0, allowing the keypad menu to edit the RTC time.

## Features

- RTC-based timekeeping and HH:MM:SS display.
- LDR sensing through the LPC2148 10-bit ADC.
- Automatic streetlight LED control based on time and ambient illumination.
- 16×2 LCD status display.
- 4×4 matrix keypad input.
- EINT0 interrupt to open the RTC editing menu.
- Keypad editing of hours, minutes, and seconds with range validation.

## Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2148 development board | Main controller |
| LDR and voltage-divider circuit | Ambient-light sensing |
| 16×2 LCD | Displays time, LDR voltage, and LED state |
| 4×4 matrix keypad | RTC time input |
| Push button / interrupt input | Triggers EINT0 |
| LED with suitable current-limiting resistor/driver | Streetlight output |

A buzzer is mentioned in the project description, but the current source code does not contain buzzer-control logic.

## Software Requirements

- Embedded C toolchain for LPC2148 (for example, Keil µVision)
- LPC214x device header and startup support
- Flash Magic or a compatible programmer for downloading the HEX file

## Working Principle

1. **Initialization:** The program initializes the LCD, EINT0, RTC, keypad, ADC, and LED GPIO.
2. **Timekeeping:** The RTC provides the current hour, minute, and second values.
3. **Light sensing:** ADC0 channel 0 samples the LDR voltage. The 10-bit ADC result is converted to a voltage using a 3.3 V reference.
4. **Decision:** The firmware checks the time and LDR voltage to determine whether the streetlight LED should be ON or OFF.
5. **RTC editing:** Pressing the EINT0 input sets a flag in the interrupt service routine. The main loop then opens a keypad menu for editing hours, minutes, or seconds.
6. **Display:** The LCD shows the RTC time on line 1 and the measured voltage and LED state on line 2.

### Current control conditions

The current implementation in `firmware/led_status.c` turns the active-low LED ON only when both conditions are true:

- The RTC hour is greater than 17 or less than 7 (6:00 PM through 6:59 AM).
- The measured LDR voltage is greater than 1.5 V.

Otherwise, the LED is turned OFF. These are fixed firmware conditions, not values configurable through the keypad.

> **Abstract versus implementation:** The project description refers to configurable streetlight ON/OFF schedules. The current keypad menu edits RTC hours, minutes, and seconds only. Separate user-configurable streetlight ON/OFF schedule settings are not implemented in the source files currently present.

## Repository Structure

All embedded source and header files are grouped in the `firmware/` directory. The block diagram source is stored in `docs/`.

```text
street-light-control-/
├── README.md
├── docs/
│   └── block_diagram.mmd
└── firmware/
    ├── maiin.c
    ├── funs.c
    ├── led_status.c
    ├── edit.c
    ├── eint.c
    ├── kpm2.c
    ├── lcd.c
    ├── delay.c
    └── Header files...
```

### File descriptions

| File | Description |
|---|---|
| `maiin.c` | Main application loop and peripheral initialization |
| `funs.c` | RTC and ADC initialization, ADC conversion, RTC LCD display, and Timer0 setup |
| `led_status.c` | LDR threshold and time-based LED control |
| `edit.c` | Keypad menu for editing RTC time |
| `eint.c` | EINT0 configuration and interrupt service routine |
| `kpm2.c` | 4×4 keypad scanning and numeric input handling |
| `lcd.c` | LCD initialization and display utility functions |
| `delay.c` | Software delay routines |
| Header files | Function declarations, pin definitions, data types, and macros |
| `docs/block_diagram.mmd` | Editable Mermaid source for the system block diagram |

## Pin Configuration

Pin assignments below are taken from the current source/header definitions. Verify them against the actual circuit before powering the board.

| Function | LPC2148 pin |
|---|---|
| Streetlight LED | P0.0 (active-low) |
| EINT0 input | P0.1 |
| LDR analog input | P0.27 / AD0.0 |
| LCD data bus | P0.8–P0.15 |
| LCD RS | P0.16 |
| LCD RW | P0.17 |
| LCD EN | P0.17 (as currently defined in `lcd_definesh.h`) |
| Keypad rows | P1.16–P1.19 |
| Keypad columns | P1.20–P1.23 |

**Hardware issue to check:** The current `lcd_definesh.h` defines both `LCD_RW` and `LCD_EN` as pin 17. This may be an unintended pin conflict. Confirm the LCD wiring and correct the definitions if necessary before testing.

## Build and Programming

1. Clone or download this repository.
2. Open Keil µVision and create/open an LPC2148 project.
3. Add the C source files from `firmware/` to the project.
4. Add `firmware/` to the compiler's header-file include/search path.
5. Select the correct LPC2148 device and configure startup code and clock settings for your board.
6. Build the project and resolve any toolchain-specific configuration issues.
7. Program the generated HEX file to the LPC2148 using Flash Magic or a compatible programmer.
8. Connect the LCD, keypad, LDR circuit, interrupt input, and LED according to the verified pin mapping.

## Limitations and Future Enhancements

- Streetlight operating hours and the LDR threshold are hard-coded.
- The keypad edits RTC hours, minutes, and seconds; it does not configure the streetlight schedule.
- Date and calendar editing are not included in the current menu.
- Buzzer control is not present in the current source code.
- The LCD RW/EN pin definitions require hardware verification.
- LDR threshold calibration may be needed for the actual sensor circuit and installation.

Possible future improvements include configurable ON/OFF schedules, adjustable LDR thresholds, calendar editing, buzzer/status indication, and control of multiple streetlights.

## Author

**Uday Kumar Reddy**

---

**Project:** Adaptive Street Light Control Using Time and Environmental Illumination
