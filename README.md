# Adaptive Street Light Control Using Time and Environmental Illumination

An Embedded C project based on the **LPC2148 ARM7 microcontroller** that controls a street-light LED using the Real-Time Clock (RTC) and ambient-light level measured through an LDR sensor. The project also provides an LCD interface, a 4×4 matrix keypad, and an external-interrupt-driven menu for adjusting RTC values.

## Overview

Conventional streetlights may remain ON when sufficient natural light is available, resulting in avoidable power consumption. This project demonstrates an adaptive control approach that considers both the time of day and surrounding illumination.

The LPC2148 maintains the current time using its RTC and reads the LDR voltage through its on-chip ADC. Based on the time window and the configured illumination threshold in the firmware, the controller switches the streetlight LED ON or OFF. The LCD displays the RTC time, measured LDR voltage, and LED status.

## Features

- RTC-based timekeeping using the LPC2148 RTC peripheral.
- LDR-based ambient-light measurement through ADC0 channel 0.
- Automatic LED control based on time and ambient illumination.
- 16×2 LCD display for time, LDR voltage, and LED status.
- 4×4 matrix keypad interface.
- External interrupt (EINT0) to enter the RTC editing menu.
- Keypad-based editing of RTC hours, minutes, and seconds.
- Input range checks for hours (0–23), minutes (0–59), and seconds (0–59).

## Hardware Requirements

| Component | Purpose |
|---|---|
| LPC2148 microcontroller board | Main controller |
| LDR sensor | Detects surrounding illumination |
| 16×2 LCD | Displays time, sensor voltage, and LED status |
| 4×4 matrix keypad | User input for RTC editing |
| Push button / interrupt input | Triggers the RTC editing menu through EINT0 |
| LED | Represents the streetlight |
| Buzzer | Listed in the project abstract requirements; buzzer control is not present in the current source files |

## Software Requirements

- Embedded C
- Keil µVision / Keil C compiler
- Flash Magic (for programming the LPC2148)
- LPC214x device header and supporting toolchain

## Working Principle

1. **Initialization:** The program initializes the LCD, external interrupt, RTC, keypad, ADC, and LED output pin.
2. **Time display:** The RTC time (HH:MM:SS) is continuously displayed on the LCD.
3. **Illumination sensing:** The LDR signal is read using ADC0 channel 0. The 10-bit ADC result is converted to a voltage value.
4. **Streetlight decision:** The firmware checks the RTC hour and measured LDR voltage. In the current implementation, the LED is switched ON when the time is between 6:00 PM and 6:59 AM and the measured ADC voltage is greater than 1.5 V. Otherwise, it is switched OFF.
5. **RTC editing:** Pressing the external interrupt button on EINT0 sets an interrupt flag. The main program then opens a keypad menu to edit hours, minutes, or seconds.
6. **LCD monitoring:** The LCD shows the current time on the first line and the LDR voltage and LED status on the second line.

> **Implementation note:** The supplied abstract describes user-configurable streetlight ON/OFF scheduling. In the current repository code, the keypad menu edits RTC hours, minutes, and seconds; the streetlight time window (6 PM to 7 AM) and LDR threshold (1.5 V) are fixed in `led_status.c`. Separate user-configurable ON/OFF schedule editing is not currently implemented in the uploaded source files.

## Repository Structure

| File | Description |
|---|---|
| `maiin.c` | Main program; initializes peripherals and runs the control loop |
| `funs.c` | RTC initialization, ADC initialization and conversion, RTC LCD display, and timer setup |
| `edit.c` | Keypad menu for editing RTC hours, minutes, and seconds |
| `eint.c` | EINT0 configuration and interrupt service routine |
| `kpm2.c` | 4×4 keypad scanning and numeric input functions |
| `kpm.h`, `kpm_defines.h` | Keypad function declarations and row/column pin definitions |
| `lcd.c` | LCD initialization and display functions |
| `lcd.h`, `lcd_definesh.h` | LCD declarations, commands, and pin definitions |
| `led_status.c` | LDR threshold and time-based LED control |
| `delay.c`, `delay.h` | Software delay routines |
| `defines.h` | GPIO bit and byte manipulation macros |
| `types.h` | Data types, clock definitions, and Timer0 macros |
| `funs.h`, `edit.h` | Function declarations |

## Pin Configuration

The following pin assignments are defined in the current source files:

| Function | LPC2148 pin / configuration |
|---|---|
| Streetlight LED | P0.0 (active-low) |
| EINT0 button input | P0.1 |
| LDR analog input | P0.27 / AD0.0 |
| LCD data bus | P0.8–P0.15 |
| LCD RS | P0.16 |
| LCD RW | P0.17 |
| LCD EN | P0.17 as currently defined in `lcd_definesh.h` |
| Keypad rows | P1.16–P1.19 |
| Keypad columns | P1.20–P1.23 |

**Hardware check:** The current `lcd_definesh.h` assigns both LCD RW and LCD EN to P0.17. Verify the actual wiring and correct the pin definition before hardware operation if this is unintended.

## Build and Program

1. Clone or download this repository.
2. Open Keil µVision and create or open an LPC2148 project.
3. Add the repository's C source files to the project:
   - `maiin.c`
   - `funs.c`
   - `edit.c`
   - `eint.c`
   - `kpm2.c`
   - `lcd.c`
   - `led_status.c`
   - `delay.c`
4. Ensure all required header files are included in the project search path.
5. Select the correct LPC2148 device and configure the project clock settings to match the hardware.
6. Build the project and resolve any toolchain or hardware-specific configuration issues.
7. Connect the LPC2148 board and use Flash Magic to program the generated HEX file.
8. Connect the LCD, keypad, LDR circuit, interrupt button, and LED according to the verified circuit connections.

## Current Limitations / Notes

- The streetlight operating hours and LDR voltage threshold are hard-coded in `led_status.c`.
- The RTC edit menu currently supports hours, minutes, and seconds; date-related editing is not implemented in the current menu.
- The buzzer is mentioned in the abstract's hardware requirements but has no control implementation in the current source files.
- The LCD pin definitions should be checked against the actual circuit before programming and testing.
- ADC voltage depends on the LDR voltage-divider circuit, supply voltage, and sensor orientation; calibrate the threshold for the actual setup.

## Expected Outcome

The system displays real-time clock information and ambient-light voltage. During the configured night-time window, the streetlight LED turns ON when the LDR voltage crosses the firmware threshold. During other conditions, the LED remains OFF. The user can invoke the interrupt-driven keypad menu to update RTC time values.

## Future Enhancements

- Add keypad configuration for streetlight ON and OFF timings.
- Add date, day, month, and year editing.
- Add buzzer alerts or status indication if required by the final hardware design.
- Add calibration options for the LDR threshold.
- Extend the controller to manage multiple streetlight units.

## Author

**Uday Kumar Reddy**

---

*Project title: Adaptive Street Light Control Using Time and Environmental Illumination*
