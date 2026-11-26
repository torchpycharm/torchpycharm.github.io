---
lang: "en"
title: "HeiGuan: an STM32 Quadcopter"
description: "A five-person course project: on an STM32F401 we went from low-level drivers and a μC/OS-II port to attitude estimation and cascaded PID, reaching stable flight after three semesters."
date: 2023-09-01
endDate: 2025-01-01
role: "Group course project"
tags: ["STM32", "μC/OS-II", "Attitude estimation", "PID"]
stack:
  - "STM32F401RE (Nucleo-64)"
  - "GY-86 (MPU6050 / HMC5883L / MS5611)"
  - "μC/OS-II"
  - "ST Standard Peripheral Library"
  - "GCC + OpenOCD"
  - "Altium Designer"
metrics:
  - { label: "Cascaded PID loops", value: "6" }
  - { label: "PPM radio channels", value: "8" }
  - { label: "Calibration samples", value: "300" }
  - { label: "ESC PWM resolution", value: "1 µs" }
repo: "https://github.com/Crystal-PuNK/Quadcopter_Group3"
cover: "/projects/stm32-quadcopter/cover.jpg"
featured: true
videos: []
---

## Background

This was UESTC's three-semester course project "Progressive Challenge-Based Integrated Design: Multirotor Design and Implementation", done in groups of five. Stage one covers the mechatronic subsystem (drivers, interface board, motors), stage two the software subsystem (an embedded operating system), and stage three requires an aircraft that flies stably. Our group (Group 3) named its quadcopter HeiGuan (黑鹳, "black stork"); the repository was maintained and committed by my teammate Crystal-PuNK.

The parts I worked on: the μC/OS-II port, low-level drivers, attitude estimation and sensor calibration, and PID control and flight tuning.

## Results

- **v1.0, January 2024:** finished stage one. All drivers worked, the interface board was done, and the four motors followed the throttle stick, but the aircraft could not stabilize itself yet.
- **v2.0, January 2025:** added attitude estimation, sensor calibration, and cascaded PID, reached stable flight, and closed out the project.

## Hardware

- **MCU:** ST Nucleo-64 STM32F401RE (Cortex-M4F). v2.0 runs at 84 MHz from an 8 MHz external crystal through the PLL; earlier versions ran on the 16 MHz internal clock.
- **Sensors:** a GY-86 board with an MPU6050 (accelerometer + gyroscope), HMC5883L (magnetometer), and MS5611 (barometer).
- **Propulsion:** F450 frame, A2212 1000KV motors, SkyWalker 30A ESCs, and a 3S 2200 mAh LiPo.
- **Radio and debugging:** RadioLink T8S transmitter with an R8FM receiver (PPM output), an ATK-BLE01 Bluetooth module for telemetry, and two I²C OLED screens for status and menus.
- **Interface board:** a two-layer stacked board we designed ourselves (Altium Designer 20, fabricated by JLCPCB) that connects the Nucleo, GY-86, receiver, Bluetooth, OLEDs, and four ESCs.

![The stacked interface board: the bottom board (left), the top board with the Nucleo and OLED fitted (middle), and the whole stack on the frame (right)](/projects/stm32-quadcopter/board.jpg)

## Low-level drivers

The drivers are written in C on the ST Standard Peripheral Library, with some parts working on registers directly.

- **I²C:** bit-banged on GPIO (PB8 / PB9), with register configuration and readout for the MPU6050, HMC5883L, and MS5611 written from their datasheets on top. The MPU6050's I²C bypass is enabled so the magnetometer and barometer sit on the same bus; the accelerometer range is ±8 g and the gyroscope ±250°/s.
- **ESC PWM:** four channels of TIM3 with a prescaler of 84 and a period of 20,000, giving 1000–2000 µs pulses at 50 Hz with 1 µs resolution.
- **Radio input:** TIM2 input capture decodes 8 PPM channels, configured by writing the RCC, GPIO, TIM, and NVIC registers directly; channel 7 is a kill switch that cuts the motors right in the interrupt handler.
- **Bluetooth telemetry:** USART1 at 115200 baud, sending attitude and PID data in VOFA+'s JustFloat format for live plots on a PC.
- **Parameter storage:** the linker script reserves Flash sector 7 (128 KB from 0x08060000) for sensor calibration parameters, which are read back at power-up so calibration doesn't have to be redone every time.

## μC/OS-II port

- On the develop branch, ported μC/OS-II V2.93.01 to the STM32F401 with the GCC toolchain: starting from the official ARMv7-M port, hooked PendSV and SysTick into the startup file's interrupt vectors and configured `os_cfg.h` and `app_cfg.h` (the number of NVIC priority bits, the priority boundary masked in critical sections, and so on).
- Rewrote the delay functions on the DWT cycle counter, changed where the startup file calls `SystemInit`, and added SEGGER SystemView to watch task switches.
- The final flight firmware (v2.0) does not use the RTOS. It is a bare-metal main loop that reads the sensors, estimates attitude, runs the PID loops, and outputs PWM on every pass.

## Attitude estimation and sensor calibration

- **Attitude:** a Mahony quaternion complementary filter, adapted from Madgwick's open-source implementation, fusing gyroscope, accelerometer, and magnetometer (9-axis) and falling back to 6-axis when the magnetometer has no reading. The fixed sample rate was replaced with the loop time dt measured on TIM4; Kp = 2.0 and Ki = 0.005.
- **Sensor calibration:** a damped Gauss–Newton iteration (Levenberg–Marquardt) fits an offset and a scale factor per axis for each sensor so that 300 samples fall as close as possible to a unit sphere; the results are stored in Flash.
- **Level reference:** while disarmed, 100 attitude readings are averaged to set the level reference.

## Control

- **Cascaded PID:** an outer angle loop and an inner rate loop, one pair each for roll and pitch. Yaw uses the cascade while holding heading and falls back to a single rate loop when the stick is moved, for 6 PID instances in total.
- **Tuning:** the final gains are 8.0 / 0 / 0.2 for the outer loop and 0.9 / 0 / 1.8 for the inner loop (Kp / Ki / Kd); outputs are clamped to ±300 µs, about 30% throttle, and the takeoff throttle is set at 1450 µs.
- **Mixing:** X configuration, with each motor's output clamped to 1000–2000 µs.
- **Safety:** arming needs a stick combination held for 2 s; the motors stop if roll or pitch exceeds 90°; channel 7 is a kill switch; and a bug where the motors ran at full speed after losing the receiver signal was fixed.
- **User interface:** an OLED menu driven by switches on the transmitter starts the motors and edits and saves parameters.

## Tools

Stage one used Keil MDK. From v1.0 on, the project moved to VS Code with a CubeMX-generated Makefile and arm-none-eabi-gcc, flashed and debugged with OpenOCD and ST-Link, and it builds on both macOS and Windows.

## Notes

- Third-party code in the repository: the Mahony filter comes from Madgwick's open-source implementation, the comments on the PID and Gauss–Newton calibration code credit LRL52, and the μC/OS-II kernel and port come from Micrium.
- Photos are from the group's repository.
