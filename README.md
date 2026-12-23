# Multi-Sensor Threat Detection System

An RTOS-based embedded safety monitoring and control system built around the **LPC17xx ARM Cortex-M3 microcontroller** and **RTX RTOS**.

The system monitors obstacle distance, temperature, and hazardous gas levels. When an unsafe condition is detected, it activates an audible alert and reduces or stops the motor using PWM control.

## Features

- **Obstacle detection:** HC-SR04 ultrasonic sensor.
- **Temperature monitoring:** LM35 analog sensor via ADC.
- **Gas monitoring:** MQ-series gas sensor via ADC.
- **Motor control:** PWM output through an external motor driver.
- **Audible warning:** Buzzer activated on unsafe conditions.
- **RTOS multitasking:** Separate tasks for sensing, motor control, and alerts.

## Configured thresholds

| Parameter | Value |
|---|---:|
| Obstacle distance | 20 cm |
| Temperature | 50 °C |
| Gas ADC reading | 1500 |

These are configured software thresholds from the project material. Calibrate sensors and validate thresholds on actual hardware before deployment.

## Pin connections

| LPC17xx pin | Connection |
|---|---|
| P0.22 | HC-SR04 TRIG |
| P0.21 | HC-SR04 ECHO |
| P0.23 / AD0.0 | LM35 output |
| P0.24 / AD0.1 | MQ-series analog output |
| P1.18 / PWM1.1 | Motor-driver PWM enable |
| P0.19 | Buzzer control |

## RTOS tasks

1. **Ultrasonic Task** – measures obstacle distance and raises an event when the configured limit is crossed.
2. **Sensor Task** – reads temperature and gas values through ADC and raises events when thresholds are exceeded.
3. **Motor Task** – adjusts motor PWM based on monitored conditions.
4. **Alert Task** – responds to event flags and activates the buzzer.

## Hardware safety notes

- HC-SR04 ECHO is typically 5 V. Use a suitable voltage divider or level shifter before connecting it to a 3.3 V LPC17xx input.
- Drive the motor through a suitable motor driver and separate motor supply. Share ground with the controller.
- Verify pin multiplexing, wiring, and peripheral configuration before powering the circuit.

## Project files

- `D_RTOS_15.pdf` – project report/documentation.
- `OS_ED_Project.pptx` – project presentation.
- `video.mp4` – project demonstration video.

## Team

| Roll No. | Name | USN |
|---:|---|---|
| 401 | Govardhan | 01FE23BEC160 |
| 402 | Danesh Koti | 01FE23BEC162 |
| 403 | Hanamant Managuli | 01FE23BEC163 |
| 446 | Abhilash Kagawad | 01FE23BEC210 |

## Setup

1. Review the report and presentation.
2. Connect sensors, motor driver, and buzzer according to the pin mapping.
3. Configure the firmware for the exact LPC17xx board, compiler, and RTX version used.
4. Build and flash using the ARM development environment.
5. Test each sensor independently, then validate alert and motor response.

> Firmware and hardware should be validated on the target board before real-world use. This README does not claim an independent build or hardware test.
