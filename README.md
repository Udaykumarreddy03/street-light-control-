# Adaptive Street Light Control Using Time and Environmental Illumination

An Embedded C project using the **LPC2148 ARM7 microcontroller** to control a streetlight according to the time maintained by the on-chip Real-Time Clock (RTC) and ambient illumination measured by an LDR sensor.

## Project Summary

The Adaptive Street Light Control Using Time and Environmental Illumination project demonstrates an embedded streetlight controller built around the LPC2148 ARM7 microcontroller. It combines the on-chip Real-Time Clock (RTC) with an LDR sensor connected to the ADC to make an automatic streetlight ON/OFF decision. A 16×2 LCD provides local status information, while a 4×4 matrix keypad and an EINT0 push button allow the user to enter a menu and edit RTC hours, minutes, and seconds.

In the current firmware, the LED is turned ON when the RTC hour is greater than 17 or less than 7 and the measured LDR voltage is greater than 1.5 V. The LED is active-low. The operating-hour window and voltage threshold are fixed in the code; the keypad currently edits RTC time rather than configuring the streetlight schedule. The project provides a practical demonstration of microcontroller peripherals, ADC sensing, RTC operation, GPIO control, keypad interfacing, LCD interfacing, and external interrupts.



## Table of Contents

- [System Architecture](#system-architecture)
- [System Block Diagram](#system-block-diagram)
- [Working Principle](#working-principle)
- [Control Logic](#control-logic)
- [Main Program Flowchart](#main-program-flowchart)
- [RTC Editing Operation](#rtc-editing-operation)
- [LCD Interface Diagram](#lcd-interface-diagram)
- [How to Upload the Program to LPC2148](#how-to-upload-the-program-to-lpc2148)
- [Hardware and Software Requirements](#hardware-and-software-requirements)
- [Pin Configuration](#pin-configuration)
- [Repository Structure](#repository-structure)
- [Build and Programming](#build-and-programming)
- [Limitations and Future Enhancements](#limitations-and-future-enhancements)

## System Architecture

The architecture is divided into input, processing, and output sections:

- **Inputs:** RTC time, LDR sensor voltage, 4×4 keypad entries, and EINT0 push-button input.
- **Processing:** LPC2148 reads RTC time, converts the LDR ADC reading into a voltage, processes keypad input, and evaluates the streetlight control conditions.
- **Outputs:** The LCD displays time, LDR voltage, and LED status. The GPIO output controls the streetlight LED.

![System architecture](docs/system_architecture.mmd)

[View system architecture diagram source](docs/system_architecture.mmd)

## System Block Diagram

```mermaid
flowchart LR
    subgraph Inputs
        RTC[Real-Time Clock]
        LDR[LDR Sensor]
        KP[4x4 Matrix Keypad]
        PB[Push Button / EINT0]
    end
    MCU[LPC2148 ARM7 Microcontroller]
    ADC[Internal ADC]
    LCD[16x2 LCD]
    LED[Streetlight LED]
    RTC --> MCU
    LDR --> ADC --> MCU
    KP --> MCU
    PB -->|External interrupt| MCU
    MCU -->|Time, voltage, status| LCD
    MCU -->|ON/OFF control| LED
```

## Working Principle

1. The LPC2148 initializes the LCD, RTC, ADC, keypad, EINT0, and LED GPIO.
2. The RTC supplies the current hour, minute, and second.
3. The LDR voltage is sampled through ADC0 channel 0.
4. The ADC reading is converted into a voltage using the configured ADC reference.
5. The firmware checks the time and LDR voltage against fixed conditions.
6. The LED is switched ON or OFF, and the LCD is refreshed with the current status.
7. If the EINT0 push button is pressed, the keypad-based RTC editing menu is entered.

## Control Logic

The current implementation in `firmware/led_status.c` uses the following conditions:

| Condition | Streetlight LED |
|---|---|
| RTC hour is 18–23 or 0–6 **and** LDR voltage is greater than 1.5 V | ON |
| Any other condition | OFF |

The condition can be represented as:

```c
if ((hour > 17 || hour < 7) && (ldr_voltage > 1.5))
{
    // LED ON (active-low output)
}
else
{
    // LED OFF
}
```

Because the LED output is active-low, the firmware drives the output LOW to turn it ON and HIGH to turn it OFF.

```mermaid
flowchart TD
    A[Read RTC hour and LDR voltage] --> B{Hour > 17 OR hour < 7?}
    B -- No --> C[LED OFF]
    B -- Yes --> D{LDR voltage > 1.5 V?}
    D -- No --> C
    D -- Yes --> E[LED ON: output LOW]
    C --> F[Update LCD]
    E --> F
```

[View control logic diagram source](docs/control_logic.mmd)

## Main Program Flowchart

The main program continuously reads the RTC and LDR sensor, checks whether RTC editing was requested, evaluates the control conditions, and updates the LCD and LED.

```mermaid
flowchart TD
    START([Power ON / Reset]) --> INIT[Initialize peripherals]
    INIT --> READ[Read RTC time]
    READ --> SAMPLE[Read LDR through ADC]
    SAMPLE --> EDIT{RTC edit requested?}
    EDIT -- Yes --> MENU[Run RTC keypad menu]
    MENU --> CHECK[Evaluate time and light conditions]
    EDIT -- No --> CHECK
    CHECK --> NIGHT{Hour > 17 OR hour < 7?}
    NIGHT -- No --> OFF[LED OFF]
    NIGHT -- Yes --> LIGHT{LDR voltage > 1.5 V?}
    LIGHT -- Yes --> ON[LED ON]
    LIGHT -- No --> OFF
    ON --> DISPLAY[Update LCD]
    OFF --> DISPLAY
    DISPLAY --> READ
```

[View main flowchart source](docs/main_flowchart.mmd)

## RTC Editing Operation

The RTC editing feature uses the EINT0 push button and 4×4 matrix keypad:

1. During normal operation, the program continuously monitors the RTC and LDR.
2. Pressing the push button activates the EINT0 external interrupt.
3. The interrupt service routine sets an edit-request flag; the main program handles the menu outside the ISR.
4. The LCD displays the RTC editing menu.
5. The user selects the hour, minute, or second field using the keypad and enters a value.
6. The firmware validates the selected value: hours 0–23, minutes 0–59, and seconds 0–59.
7. A valid value is written to the corresponding RTC field. The user can edit another field or exit to normal monitoring.

```mermaid
flowchart TD
    A[Normal monitoring] --> B{EINT0 button pressed?}
    B -- No --> A
    B -- Yes --> C[ISR sets edit flag]
    C --> D[Main program opens RTC menu]
    D --> E[Select hour / minute / second]
    E --> F[Enter value using keypad]
    F --> G{Value valid?}
    G -- No --> H[Show error and re-enter]
    H --> E
    G -- Yes --> I[Update RTC field]
    I --> J{Edit another field?}
    J -- Yes --> E
    J -- No --> K[Clear flag and resume monitoring]
    K --> A
```

[View RTC editing diagram source](docs/rtc_editing.mmd)

## LCD Interface Diagram

The 16×2 LCD is used to display the RTC time, LDR voltage, and streetlight status. The source definitions indicate an 8-bit data bus.

| LCD signal | LPC2148 connection defined in source |
|---|---|
| D0–D7 | P0.8–P0.15 |
| RS | P0.16 |
| RW | P0.17 |
| EN | P0.17 (currently defined) |

```mermaid
flowchart LR
    MCU[LPC2148 GPIO]
    LCD[16x2 LCD]
    MCU -->|D0-D7: P0.8-P0.15| LCD
    MCU -->|RS: P0.16| LCD
    MCU -->|RW: P0.17| LCD
    MCU -->|EN: P0.17 as currently defined| LCD
```

**Important hardware check:** The current `firmware/lcd_definesh.h` assigns both RW and EN to P0.17. This is a pin conflict if both signals are connected separately. Verify the actual wiring and correct one of the definitions before connecting or testing the LCD. Also connect LCD power, ground, contrast, and backlight according to the LCD module datasheet; these connections are not fully specified by the firmware pin macros.

[View LCD interface diagram source](docs/lcd_interface.mmd)

## How to Upload the Program to LPC2148

The typical workflow is to compile the Embedded C project in Keil µVision, generate a HEX file, and program the LPC2148 using Flash Magic through a supported ISP serial connection.

```mermaid
flowchart TD
    A[Write Embedded C source] --> B[Open Keil µVision]
    B --> C[Select LPC2148 target and startup support]
    C --> D[Add firmware source and header files]
    D --> E[Build project]
    E --> F{Build successful?}
    F -- No --> G[Fix errors]
    G --> E
    F -- Yes --> H[Generate HEX file]
    H --> I[Connect LPC2148 to PC using supported ISP interface]
    I --> J[Set board to ISP / boot mode]
    J --> K[Open Flash Magic]
    K --> L[Select device, COM port and oscillator settings]
    L --> M[Choose HEX file]
    M --> N[Start programming]
    N --> O{Programming successful?}
    O -- No --> P[Check power, cable, COM port and ISP mode]
    P --> K
    O -- Yes --> Q[Return board to normal run mode and reset]
    Q --> R[Verify LCD, sensor and LED operation]
```

### Upload procedure

1. Open Keil µVision and create or open an LPC2148 project.
2. Select the correct LPC2148 device and include the required startup code.
3. Add all required `.c` files from `firmware/` and make sure the header files are in the include path.
4. Configure the project clock and linker settings to match the target board.
5. Build the project. Resolve all compilation and linker errors.
6. Enable HEX file generation in the Keil output settings and rebuild if required.
7. Connect the LPC2148 board to the PC using the board's supported ISP serial interface and select the required ISP/boot mode.
8. Open Flash Magic. Select the exact LPC2148 device, correct COM port, and oscillator frequency required by the board.
9. Browse to the generated HEX file, configure the required programming options, and start programming.
10. After successful programming, return the board to normal execution mode and reset/power-cycle it.
11. Verify the LCD output, LDR reading, RTC operation, keypad editing, and LED response.

The exact cable, COM port, oscillator value, boot-mode jumper settings, and Flash Magic options depend on the LPC2148 development board. Follow the board documentation; do not assume these settings.

[View upload workflow diagram source](docs/upload_to_lpc2148.mmd)

## Hardware and Software Requirements

### Hardware

| Component | Purpose |
|---|---|
| LPC2148 development board | Main controller |
| LDR and voltage-divider circuit | Ambient-light sensing |
| 16×2 LCD | Displays time, LDR voltage, and LED state |
| 4×4 matrix keypad | RTC time input |
| Push button / interrupt input | Triggers EINT0 |
| LED with suitable current-limiting resistor/driver | Streetlight output |

A buzzer may be mentioned in the project abstract, but buzzer-control logic is not present in the current firmware files.

### Software

- Embedded C toolchain such as Keil µVision
- LPC214x device header and startup support
- Flash Magic or compatible ISP programming utility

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
| LCD EN | P0.17 (as currently defined) |
| Keypad rows | P1.16–P1.19 |
| Keypad columns | P1.20–P1.23 |

## Repository Structure

```text
street-light-control-/
├── README.md
├── docs/
│   ├── block_diagram.mmd
│   ├── system_architecture.mmd
│   ├── rtc_editing.mmd
│   ├── upload_to_lpc2148.mmd
│   ├── lcd_interface.mmd
│   ├── main_flowchart.mmd
│   └── control_logic.mmd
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

### Source file descriptions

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
