## Project Overview

Traditional street lighting systems often operate according to fixed schedules. However, sunrise and sunset times change throughout the year.

For example:

- During summer, sunlight may remain available even after 6:00 PM.
- During winter, darkness may begin before 6:00 PM.
- In the morning, natural daylight may become sufficient before the scheduled OFF time.

A fixed-time streetlight system cannot respond to these environmental changes.

This project addresses that limitation by combining two inputs:

- **RTC (Real-Time Clock):** Defines the time period during which streetlights are allowed to operate.
- **LDR (Light Dependent Resistor):** Measures the surrounding light level and determines whether artificial lighting is required.

The LPC2148 processes both inputs and controls the streetlight output accordingly.

**Main concept:**

> RTC decides WHEN the system is allowed to operate. LDR decides WHETHER illumination is required.

## 2. Problem Statement

Conventional streetlights may remain ON even when sufficient natural daylight is available. This results in unnecessary electricity consumption.

A fixed schedule also cannot automatically adjust to seasonal changes in sunrise and sunset.

Therefore, an intelligent control system is required that considers both the scheduled operating period and the actual environmental illumination.

## 3. Project Objective

The main objectives are:

- To develop an automatic streetlight control system using LPC2148.
- To use RTC for time-based operation.
- To measure environmental illumination using an LDR sensor.
- To interface the LDR with the microcontroller's ADC.
- To control streetlight LEDs according to time and light intensity.
- To provide an LCD display for time, LDR voltage, and LED status.
- To provide a keypad interface for editing RTC hours, minutes, and seconds.
- To use an external interrupt to enter RTC editing mode.
- To implement a keypad input timeout using Timer0.

## 4. Working Principle

The system works using three main stages.

### Stage 1: Time Monitoring

The RTC maintains the current time and provides hour, minute, and second values to the LPC2148.

The current time is displayed on the LCD.

The program checks whether the current hour is within the permitted operating period:

- 6:00 PM to 11:59 PM
- 12:00 AM to 6:59 AM

In the current implementation, the permitted period is fixed in the source code.

### Stage 2: Environmental Light Monitoring

An LDR is used to sense the surrounding light intensity.

The LDR is connected to an ADC input through a voltage-divider circuit.

The LPC2148 ADC converts the analog voltage into a 10-bit digital value.

The program converts this digital value into voltage using:

V_ADC = (ADC_Result × 3.3) / 1023

The current ADC voltage is displayed on the LCD.

### Stage 3: Streetlight Control

The RTC condition and LDR voltage condition are checked together.

The streetlight LED turns ON only when:

1. The RTC hour is within the permitted operating period.
2. The measured LDR voltage is greater than 1.9 V.

Otherwise, the LED remains OFF.

The output LED is connected in an active-low configuration.

## 5. System Architecture

The overall system can be represented as:

![[image](https://private-user-images.githubusercontent.com/155881554/735226009-e3fb0cde-7c20-442b-891d-06e72596612e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzM1MjI2MDA5LWUzZmIwY2RlLTdjMjAtNDQyYi04OTFkLTA2ZTcyNTk2NjEyZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00M2RjZjdhYjI0ZDlkNGI5YTkwMzA5NDQxZTAzMmU2YTJlMjY1MTI2YmY3ZDlkNGU4YzQ5MjcxYzUzYTYzN2UzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.-Vc0Wvp0aHn5-u1XVsQTXQjYoLaYM0r1Z7Uyn7puCJU)](https://private-user-images.githubusercontent.com/155881554/735226009-e3fb0cde-7c20-442b-891d-06e72596612e.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzM1MjI2MDA5LWUzZmIwY2RlLTdjMjAtNDQyYi04OTFkLTA2ZTcyNTk2NjEyZS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT00M2RjZjdhYjI0ZDlkNGI5YTkwMzA5NDQxZTAzMmU2YTJlMjY1MTI2YmY3ZDlkNGU4YzQ5MjcxYzUzYTYzN2UzJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.-Vc0Wvp0aHn5-u1XVsQTXQjYoLaYM0r1Z7Uyn7puCJU)

### Input Section

- RTC provides current time.
- LDR provides environmental illumination information.
- Keypad provides user input.
- External interrupt button activates RTC editing mode.

### Processing Section

The LPC2148 processes the RTC and ADC information and controls the output.

### Output Section

- LCD displays the current time, LDR voltage, and LED status.
- LED represents the streetlight output.

## 6. Control Logic

The control logic implemented in `led_status.c` is:

```
if (((HOUR > 17) || (HOUR < 7)) && (adc_val > 1.9))
{
    IOCLR0 = (1 << 0);   // LED ON - Active LOW
}
else
{
    IOSET0 = (1 << 0);   // LED OFF - Active LOW
}
```

### Explanation

| **Condition**                                                          | **Streetlight** |
| ---------------------------------------------------------------------- | --------------- |
| RTC hour is within the permitted period AND LDR voltage is above 1.9 V | ON              |
| RTC hour is outside the permitted period                               | OFF             |
| LDR voltage is 1.9 V or below                                          | OFF             |

The threshold of 1.9 V is the value currently used in the source code. It may need calibration depending on the LDR circuit, resistor values, and surrounding conditions.

### Flowchart

![[image](https://private-user-images.githubusercontent.com/155881554/735235025-629aa5e0-a017-41cc-850c-406783e2666a.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzM1MjM1MDI1LTYyOWFhNWUwLWEwMTctNDFjYy04NTBjLTQwNjc4M2UyNjY2YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kZTIwYzdkMTc0ZTRiMDVmNDlhY2VjODNjNGMyN2Y3YTNmNGNlNTMyZWQ2OGFlODEzM2VmMzU1NTYwODQ0NTViJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.-po6RsM6Azt5yZvrf0m3deIBA0gbKxxcA10eVkzBmps)](https://private-user-images.githubusercontent.com/155881554/735235025-629aa5e0-a017-41cc-850c-406783e2666a.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzM1MjM1MDI1LTYyOWFhNWUwLWEwMTctNDFjYy04NTBjLTQwNjc4M2UyNjY2YS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1kZTIwYzdkMTc0ZTRiMDVmNDlhY2VjODNjNGMyN2Y3YTNmNGNlNTMyZWQ2OGFlODEzM2VmMzU1NTYwODQ0NTViJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.-po6RsM6Azt5yZvrf0m3deIBA0gbKxxcA10eVkzBmps)

## 7. Hardware Requirements

| **Component**             | **Purpose**                                                        |
| ------------------------- | ------------------------------------------------------------------ |
| LPC2148 Development Board | Main microcontroller                                               |
| LDR Sensor                | Detects surrounding illumination                                   |
| Resistor                  | Forms the LDR voltage-divider circuit                              |
| 16x2 LCD                  | Displays time, LDR voltage, and LED status                         |
| 4x4 Matrix Keypad         | Allows RTC time editing                                            |
| LEDs                      | Represent streetlights                                             |
| Push Button               | Activates external interrupt                                       |
| 32.768 kHz Crystal        | External RTC clock source                                          |
| CMOS Coin-Cell Battery    | Provides RTC backup power, when connected to the RTC backup supply |
| Power Supply              | Powers the development board and interfacing circuits              |
| Connecting Wires          | Hardware interconnections                                          |

**Note:** The CMOS coin-cell battery is for RTC backup. It does not power the entire LPC2148 board. The external 32.768 kHz crystal provides the RTC clock source; the battery maintains RTC operation when the main supply is removed.

## 8. Software Requirements

| **Software / Tool**    | **Purpose**                                     |
| ---------------------- | ----------------------------------------------- |
| Keil µVision           | Writing and compiling Embedded C code           |
| Flash Magic            | Programming the LPC2148                         |
| Proteus Design Suite   | Circuit simulation                              |
| LPC2148 Device Support | Microcontroller header and device configuration |

## 9. Hardware Connections

The following table describes the connections used by the source code.

### LCD Connections

The LCD is configured in 8-bit mode.

![[image](https://private-user-images.githubusercontent.com/155881554/725312576-d36db12e-eeac-4519-9d1f-c1f3751cdbdd.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzI1MzEyNTc2LWQzNmRiMTJlLWVlYWMtNDUxOS05ZDFmLWMxZjM3NTFjZGJkZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hMzJlOTllZTdhNTJmNjUzMDcwODZkNjMyNDQyZmY3OWQzMjFlNzMxNTFkNjk5MGM0ZTlhY2E5NjNiMDFiODdmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.WUMBc_Bxhvijgfl2ycyb_HHJSFXoN07a7FyL476HeIE)](https://private-user-images.githubusercontent.com/155881554/725312576-d36db12e-eeac-4519-9d1f-c1f3751cdbdd.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzI1MzEyNTc2LWQzNmRiMTJlLWVlYWMtNDUxOS05ZDFmLWMxZjM3NTFjZGJkZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hMzJlOTllZTdhNTJmNjUzMDcwODZkNjMyNDQyZmY3OWQzMjFlNzMxNTFkNjk5MGM0ZTlhY2E5NjNiMDFiODdmJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.WUMBc_Bxhvijgfl2ycyb_HHJSFXoN07a7FyL476HeIE)

| **LCD Pin** | **LPC2148 Pin** |
| ----------- | --------------- |
| D0          | P0.8            |
| D1          | P0.9            |
| D2          | P0.10           |
| D3          | P0.11           |
| D4          | P0.12           |
| D5          | P0.13           |
| D6          | P0.14           |
| D7          | P0.15           |
| RS          | P0.16           |
| RW          | P0.17           |
| EN          | P0.18           |

### LDR and ADC Connections

The current source code initializes ADC0 channel 1.

| **Signal**        | **LPC2148 Pin** |
| ----------------- | --------------- |
| LDR analog output | P0.28 / AD0.1   |

The LDR should be connected through a voltage-divider circuit. Ensure that the analog voltage applied to the ADC input remains within the permitted ADC input range.

**Important:** The uploaded Proteus schematic shows the LDR connected to P0.27 / AD0.0, while the uploaded source code selects P0.28 / AD0.1. Update the schematic connection to P0.28 / AD0.1, or modify the source code consistently before testing. The source code and circuit must use the same ADC channel.

### Keypad Connections

![[image](https://private-user-images.githubusercontent.com/155881554/725308958-8e63b7c0-1e2e-4e43-9a48-87f0062c739c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzI1MzA4OTU4LThlNjNiN2MwLTFlMmUtNGU0My05YTQ4LTg3ZjAwNjJjNzM5Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hZGYzNGRjZDBmNTliN2U2ZGQ4YjMyNzhjMjgwNjZlYWQwZjJkM2RlNjMxMDU0ZGY5MjI3MjU2NmI3M2Y2ZDFkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.MPXabcQb-cEcNXGEWwxDcZiobEU184-TQ22A_7IwAfM)](https://private-user-images.githubusercontent.com/155881554/725308958-8e63b7c0-1e2e-4e43-9a48-87f0062c739c.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzI1MzA4OTU4LThlNjNiN2MwLTFlMmUtNGU0My05YTQ4LTg3ZjAwNjJjNzM5Yy5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1hZGYzNGRjZDBmNTliN2U2ZGQ4YjMyNzhjMjgwNjZlYWQwZjJkM2RlNjMxMDU0ZGY5MjI3MjU2NmI3M2Y2ZDFkJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.MPXabcQb-cEcNXGEWwxDcZiobEU184-TQ22A_7IwAfM)

| **Keypad Signal** | **LPC2148 Pin** |
| ----------------- | --------------- |
| Row 0             | P1.16           |
| Row 1             | P1.17           |
| Row 2             | P1.18           |
| Row 3             | P1.19           |
| Column 0          | P1.20           |
| Column 1          | P1.21           |
| Column 2          | P1.22           |
| Column 3          | P1.23           |

### Streetlight LED

| **Component**   | **LPC2148 Pin** |
| --------------- | --------------- |
| Streetlight LED | P0.0            |

The LED output is active-low:

- `IOCLR0` turns the LED ON.
- `IOSET0` turns the LED OFF.

### External Interrupt

| **Signal** | **LPC2148 Pin** |
| ---------- | --------------- |
| EINT0      | P0.1            |

The external interrupt is configured for edge-sensitive operation. The ISR sets a flag, and the main program enters RTC editing mode when it detects that flag.

### RTC Connections

The RTC uses an external 32.768 kHz crystal connected to the RTC oscillator pins.

The RTC backup supply can be connected to a suitable CMOS coin-cell battery as supported by the development board.

Refer to the LPC2148 board documentation for the exact RTC crystal and backup-supply connections.

## 10. Project Folder Structure

```
Adaptive-Street-Light-Control/
│
├── README.md
├── Documentation/
│   └── Adaptive Street Light Control Using Time and Environmental Illumination.pdf
└── Source_Code/
    ├── .gitkeep
    ├── adc_defines.h
    ├── adc.c
    ├── adc.h
    ├── defines.h
    ├── delay.c
    ├── delay.h
    ├── edit.c
    ├── edit.h
    ├── eint.c
    ├── eint.h
    ├── kpm_defines.h
    ├── kpm.h
    ├── kpm2.c
    ├── lcd_definesh.h
    ├── lcd.c
    ├── lcd.h
    ├── led_status.c
    ├── led_status.h
    ├── maiin.c
    ├── rtc_defines.h
    ├── rtc.c
    ├── rtc.h
    ├── timer_defines.h
    ├── timer.c
    ├── timer.h
    └── types.h

```

All project source and header files are kept together in the `Source_Code` folder. This makes the project easier to download and add to Keil µVision.

### Folder Description

| **Folder**      | **Purpose**                                  |
| --------------- | -------------------------------------------- |
| `Documentation` | Project report PDF                           |
| `Source_Code`   | All Embedded C source files and header files |

## 11. How to Build the Project Using Keil

Follow these steps to compile the project.

### Step 1: Open Keil µVision

Open Keil µVision on your computer.

### Step 2: Create a New Project

1. Select **Project → New µVision Project**.
2. Choose a project folder.
3. Enter a project name.
4. Select the appropriate LPC2148 device.
5. Add the required startup file if Keil prompts you.

### Step 3: Add Source Files

Add all the `.c` files from the downloaded project to your Keil project:

- `maiin.c`
- `adc.c`
- `rtc.c`
- `lcd.c`
- `kpm2.c`
- `timer.c`
- `eint.c`
- `led_status.c`
- `edit.c`
- `delay.c`

### Step 4: Add Header Files

Ensure that all corresponding `.h` files are available in the project directory or included in the compiler's include path.

### Step 5: Configure the Target

Configure the target according to your LPC2148 development board.

Check the oscillator and clock configuration used by your board.

The source-code clock definitions assume:

- External oscillator: 12 MHz
- CPU clock: 60 MHz
- Peripheral clock: 15 MHz

Make sure your hardware and Keil target configuration are consistent with these assumptions.

### Step 6: Compile the Project

Click **Build** or press `F7`.

If the project is configured correctly, Keil will generate the output file, normally with a `.hex` extension when HEX generation is enabled.

If errors occur, check the device header, startup file, source-file list, and include paths.

## 12. How to Upload the Program to LPC2148

After successfully compiling the program, upload it to the development board using Flash Magic.

![[image](https://private-user-images.githubusercontent.com/155881554/725310622-b9e640e8-2e03-4cf8-9013-9608c17a1d38.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzI1MzEwNjIyLWI5ZTY0MGU4LTJlMDMtNGNmOC05MDEzLTk2MDhjMTdhMWQzOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03M2EyZjQ2NDI2MDRjNTQ5YTZmYWE5ZTZjYTExNWUwOWU3NTgyNmJmYzIyNTcyNWJjMDllNzI5NmM5MTAyYjkwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.vXeu_hUQEsBvXHajLfJ0a6JvcRR1GRI_KYTnYO-QGl8)](https://private-user-images.githubusercontent.com/155881554/725310622-b9e640e8-2e03-4cf8-9013-9608c17a1d38.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzI1MzEwNjIyLWI5ZTY0MGU4LTJlMDMtNGNmOC05MDEzLTk2MDhjMTdhMWQzOC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT03M2EyZjQ2NDI2MDRjNTQ5YTZmYWE5ZTZjYTExNWUwOWU3NTgyNmJmYzIyNTcyNWJjMDllNzI5NmM5MTAyYjkwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.vXeu_hUQEsBvXHajLfJ0a6JvcRR1GRI_KYTnYO-QGl8)

### Step 1: Connect the Board

Connect the LPC2148 development board to your computer using the supported programming interface, such as UART.

### Step 2: Open Flash Magic

Start the Flash Magic application.

### Step 3: Select Microcontroller

Select the correct LPC2148 device and the appropriate COM port.

### Step 4: Configure Communication

Set the baud rate and other serial communication settings according to your board and bootloader configuration.

### Step 5: Select HEX File

Browse and select the HEX file generated by Keil.

### Step 6: Erase and Program

Select the required erase option and start programming.

Wait until Flash Magic confirms that programming is complete.

### Step 7: Restart the Board

Reset or power-cycle the board as required by your development board.

The project should start running.

**Important:** The exact Flash Magic settings depend on the LPC2148 board, boot mode, and UART connection. Follow your board's programming instructions.

## 13. How to Use the System

After powering ON the board:

1. The LCD initializes and displays the RTC time.
2. The RTC starts maintaining the current time using the external 32.768 kHz crystal.
3. The ADC reads the LDR analog voltage.
4. The program checks the RTC operating period.
5. The LDR voltage is compared with the 1.9 V threshold.
6. The streetlight LED turns ON or OFF according to both conditions.
7. The LCD displays the LDR voltage and LED status.

### RTC Editing

![[image](https://private-user-images.githubusercontent.com/155881554/723726322-924e873f-34c6-4577-aa53-63307908594d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzIzNzI2MzIyLTkyNGU4NzNmLTM0YzYtNDU3Ny1hYTUzLTYzMzA3OTA4NTk0ZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jODdjZGZhZTRmZDhjYzNlNjZkMGY5ZTA3YzJiNTc3NjFhNzBjNzNhNTM4ODU1MmU0ZWFlYjAxN2M2NjVhODNiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.xbdYoy1V1PXu8wzCE_7ehQVn-hbIa7oGWxmIr8U4beA)](https://private-user-images.githubusercontent.com/155881554/723726322-924e873f-34c6-4577-aa53-63307908594d.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTc3ODgxMzQsIm5iZiI6MTc5Nzc4NzgzNCwicGF0aCI6Ii8xNTU4ODE1NTQvNzIzNzI2MzIyLTkyNGU4NzNmLTM0YzYtNDU3Ny1hYTUzLTYzMzA3OTA4NTk0ZC5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjIwJTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIyMFQxNzMwMzRaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT1jODdjZGZhZTRmZDhjYzNlNjZkMGY5ZTA3YzJiNTc3NjFhNzBjNzNhNTM4ODU1MmU0ZWFlYjAxN2M2NjVhODNiJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.xbdYoy1V1PXu8wzCE_7ehQVn-hbIa7oGWxmIr8U4beA)

The system supports RTC editing using the external interrupt and keypad.

1. Press the button connected to EINT0.
2. The external interrupt service routine sets a flag.
3. The main program detects the flag and opens the RTC editing menu.
4. Use the keypad to select the value to edit:
   - `1` – Edit hours
   - `2` – Edit minutes
   - `3` – Edit seconds
   - `4` – Exit
5. Enter the required value using the keypad.
6. The program validates the entered value before updating the RTC register.

Valid ranges:

| **RTC Field** | **Valid Range** |
| ------------- | --------------- |
| Hours         | 0–23            |
| Minutes       | 0–59            |
| Seconds       | 0–59            |

The keypad uses Timer0 to implement a key-entry timeout.

## 14. Example Operating Scenarios

The following examples explain the intended working principle.

| **Situation**             | **RTC Condition**        | **Ambient Light** | **Expected Output** |
| ------------------------- | ------------------------ | ----------------- | ------------------- |
| Summer evening at 6:30 PM | Within operating period  | Bright            | OFF                 |
| Summer evening at 7:30 PM | Within operating period  | Dark              | ON                  |
| Winter evening at 6:00 PM | Within operating period  | Dark              | ON                  |
| Early morning at 6:00 AM  | Within operating period  | Bright            | OFF                 |
| Morning at 7:00 AM        | Outside operating period | Any               | OFF                 |
| Afternoon at 2:00 PM      | Outside operating period | Dark              | OFF                 |

These examples assume that the LDR voltage behaves as expected for the configured circuit and that darkness produces a voltage above 1.9 V.

The actual program uses the RTC hour and ADC voltage conditions described in the source code.

## 15. Proteus Simulation

Proteus can be used to understand and test the circuit connections and basic operation before working with the physical board.

### Simulation Microcontroller

The actual project hardware uses the **LPC2148**.

The uploaded Proteus schematic uses **LPC2138** as a simulation substitute because LPC2148 is not available in the Proteus 7.7.

The actual hardware target remains LPC2148.

### Simulation Components

- LPC2138 simulation device
- 16x2 LCD
- LDR and voltage-divider circuit
- LED
- 4x4 keypad
- Crystal and associated components

### Testing the LDR

The LDR circuit can be tested by changing the simulated light level or adjusting the variable resistance in the voltage-divider circuit.

Observe the ADC voltage on the LCD and check whether the LED responds to the configured threshold.

**Simulation note:** Ensure the LDR output is connected to the ADC pin selected in the source code. The uploaded schematic and source code currently show different ADC pins, as explained in the hardware connections section.

## 16. Important Implementation Details

This section describes what the uploaded source code currently implements.

### ADC Configuration

The main program calls:

```
Init_adc(1);
```

This selects ADC0 channel 1.

The ADC input is configured on P0.28 / AD0.1.

The ADC uses software-controlled conversion. The program starts a conversion, waits for the DONE bit, reads the 10-bit result, and converts it into voltage.

### ADC Reading Frequency

The main loop repeatedly calls:

```
led_status();
```

Inside this function, the program calls:

```
float adc_val = adc();
```

Therefore, the LDR is sampled repeatedly as the main loop runs. The source code does not configure a fixed periodic ADC sampling interval.

### RTC Configuration

The RTC is configured to use the external 32.768 kHz crystal.

The RTC is enabled using the Clock Control Register.

### LED Control

The streetlight output uses P0.0 and is active-low.

The LED is ON when the RTC hour is within the permitted period and the LDR voltage is greater than 1.9 V.

### External Interrupt

EINT0 is configured on P0.1.

The interrupt service routine sets the `flag` variable. The main loop checks this flag and enters the RTC editing function.

### Timer0

Timer0 is used by the keypad scanning code to limit the wait for a key press. The current keypad code starts a 10-second timer while waiting for input.

### RTC Editing

The keypad menu allows editing of the RTC hour, minute, and second registers.

The current source code does not provide a separate keypad menu for changing the streetlight operating hours. The operating period is currently fixed in `led_status.c`.

### Features Not Yet Implemented in the Uploaded Source

The following should not be considered implemented features unless additional code is added:

- Automatic seasonal sunrise and sunset calculation.
- A separate user-configurable streetlight schedule.
- A buzzer control routine.
- A wireless monitoring or mobile application interface.
- Hardware burst-mode ADC sampling.

The system currently adapts to illumination changes through the LDR within its fixed RTC operating period.

## 17. Troubleshooting

| **Problem**                     | **Possible Cause**                                              | **Suggested Check**                                            |
| ------------------------------- | --------------------------------------------------------------- | -------------------------------------------------------------- |
| LCD is blank                    | Incorrect connections or initialization                         | Check LCD power, contrast, RS, RW, EN, and data pins           |
| RTC time is not updating        | Crystal or RTC configuration issue                              | Check the 32.768 kHz crystal and RTC clock configuration       |
| RTC time resets after power OFF | Backup supply not connected or not working                      | Check the RTC backup battery and VBAT connection               |
| ADC value is not changing       | Incorrect ADC pin or LDR wiring                                 | Verify P0.28 / AD0.1 against `Init_adc(1)`                     |
| LED is always OFF               | RTC condition or LDR threshold not satisfied                    | Check the displayed time and ADC voltage                       |
| LED is always ON                | ADC voltage remains above threshold during the permitted period | Check the LDR voltage-divider circuit and threshold            |
| Keypad is not responding        | Incorrect row or column wiring                                  | Verify P1.16–P1.23 connections                                 |
| RTC edit button is not working  | Incorrect EINT0 wiring or configuration                         | Check the button connection to P0.1                            |
| Keypad input times out          | No key press detected within the configured time                | Check keypad connections and Timer0 operation                  |
| Programming fails               | Incorrect COM port or boot configuration                        | Check the UART connection, boot mode, and Flash Magic settings |

## 18. Possible Future Improvements

The project can be extended with the following features:

1. **Adjustable Light Threshold:** Allow the user to change the LDR threshold through the keypad.
2. **Configurable Operating Schedule:** Add a menu to edit the permitted streetlight operating hours.
3. **Hysteresis Control:** Use separate ON and OFF thresholds to reduce unnecessary switching when the LDR voltage fluctuates near the threshold.
4. **Multiple Streetlights:** Control several streetlight outputs instead of a single LED.
5. **Power Monitoring:** Measure and display energy consumption.
6. **Wireless Monitoring:** Add Wi-Fi or another communication module for remote monitoring.
7. **Fault Detection:** Detect sensor disconnection or abnormal ADC readings.
8. **Automatic Seasonal Scheduling:** Use location-based sunrise and sunset information to adjust the operating period.

## 19. Applications

This project concept can be used in:

- Smart street lighting systems
- Residential outdoor lighting
- Campus and college lighting
- Parking area lighting
- Industrial outdoor lighting
- Garden and pathway lighting
- Smart city infrastructure

---

## Project Summary

**Adaptive Street Light Control Using Time and Environmental Illumination** combines RTC-based scheduling and LDR-based environmental sensing to control streetlights intelligently.

The RTC defines the permitted operating period, while the LDR determines whether the surrounding environment requires artificial illumination.

By considering both time and actual environmental light conditions, the system avoids switching ON streetlights unnecessarily when natural daylight is sufficient. 

## Author and Contributions 

B UDAY KUMAR REDDY 

Embedded Systems | ARM7 (LPC2148) | Embedded C | Microcontrollers | IoT
