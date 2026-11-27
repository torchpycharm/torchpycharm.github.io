---
lang: "en"
title: "Knee Isokinetic Training System"
description: "Internship project: motor control (isokinetic and follow modes) for a RobStride 04 joint motor, host–board communication with watchdogs on both sides, and a PyQt5 host app with patient records, training plans, live plots and reports."
date: 2025-05-01
endDate: 2025-08-01
role: "Internship · Embedded software"
tags: ["STM32", "CAN", "PyQt5", "Isokinetic training"]
stack:
  - "STM32F407 (RoboMaster C board)"
  - "RobStride 04 joint motor"
  - "CAN (MIT motion control)"
  - "Python / PyQt5"
  - "pyqtgraph"
  - "SQLite"
  - "reportlab"
metrics:
  - { label: "Live data channels", value: "10" }
  - { label: "Host disconnect detection", value: "1 s" }
  - { label: "Motor CAN bus", value: "1 Mbps" }
  - { label: "Host app code", value: "~2,000 lines" }
cover: "/projects/knee-isokinetic-trainer/cover.jpg"
featured: false
videos: []
---

## Background

This was the second device of my internship, built from May to August 2025: a knee isokinetic strength-training system. In isokinetic training the patient moves the joint at a set angular speed. Below that speed the device adds no resistance; once the patient goes faster, motor torque pushes the speed back down, which both trains and measures muscle strength. The first device is the [soft ankle exosuit](/en/projects/ankle-exosuit).

What I did, following the timeline in my internship defense:

- **May 2025:** requirements analysis, comparing existing equipment with the occupational therapy room at West China Hospital.
- **June 2025:** built the communication protocol and the dual-loop PID motor control, implementing the isokinetic and follow modes.
- **July 2025:** the host app: prototype → UI → database storage → page wiring → live data stream.
- **August 2025:** system integration testing and patient trials, and work on a patent application.

## System overview

PC host app ⇄ serial (115200 baud) ⇄ C board (STM32F407) ⇄ CAN (1 Mbps) ⇄ RobStride 04 joint motor.

![Hardware layout (labels in Chinese): the host connects to the C board over a wireless serial link, and the C board drives the motor over CAN and reads its feedback](/projects/knee-isokinetic-trainer/hardware-zh.png)

## Motor control (C board)

- **Motor protocol:** the RobStride 04 uses CAN extended frames whose 29-bit ID packs the command type, data and target ID. The driver started from the vendor's RS01 sample library and was adapted to the RS04's ranges: ±12.57 rad, ±15 rad/s, ±120 N·m.
- **Each loop:** the board asks the motor to report, then reads back angle, speed, torque and q-axis current; the current goes through a Kalman filter and the speed through Holt double exponential smoothing (α = β = 0.01).
- **Isokinetic logic:** below the speed threshold, a PID drives the q-axis current to zero so the motor follows the patient with almost no resistance. Above the threshold, a speed PID computes a target torque, sent in MIT motion-control mode (Kp 0.3, Kd 0.1), that pushes the speed back to the threshold.
- **Safety:** the motor is disabled immediately above 10 rad/s and only works inside a set angle range.
- **Other modes:** position follow (PP mode), automatic follow/isokinetic switching, and temperature and current protection are written but not enabled in the current version.

## Communication and disconnect protection

- **Uplink:** each frame is 10 float32 values plus the tail `00 00 80 7F` (VOFA+ JustFloat format), 44 bytes in all: timestamp, measured torque, q-axis current, angle, target torque, speed, online status and so on.
- **Downlink:** ASCII commands of the form `command=value!`: `v` sets the speed threshold, `F` sets the maximum resistance (reserved), `STOP!` stops training, and `ACK!` answers the heartbeat.
- **Watchdogs on both sides:** the host checks every 200 ms and declares the device offline after 1 s without new data, stopping training and alerting the user; the C board disables the motor after 3 s without an `ACK!` and re-enables it automatically when heartbeats resume.

## Host app (PyQt5)

- **Pages:** patient records, training mode and live data, switched from a tab bar on the right and locked while training runs.
- **Accounts and data:** doctors register and log in, and each doctor sees only their own patients; SQLite holds four tables: doctors, patients, training plans and training reports.
- **Training plans:** angle range, speed threshold, maximum resistance and mode, with three preset isokinetic plans (basic, strength and endurance).
- **Live data:** pyqtgraph redraws at about 30 Hz and keeps 10,000 points per channel; you can switch channels, hover for values, pan and zoom, and jump back to auto-follow with one click. Every frame is also written to Excel.
- **Training reports:** when training ends, the app plots the session and generates a PDF report (reportlab), saved to the patient's record or anywhere else.

## A small side task: spherical-joint motors

For the mechanical team's spherical-joint (ABENICS) prototype I wrote a stepper driver: an STM32F407 uses TIM6 as a 1 kHz tick to drive four 28BYJ-48 steppers independently with an 8-beat half-step sequence, each with its own angle, speed and direction (4,096 steps per revolution). That is as far as it went.

## Notes

- **Code origins:** the RobStride driver library comes from the vendor's samples, and the PID and Kalman filter code from the RoboMaster community. I wrote the host app (July–August 2025).
- **Patient trials:** those photos and data involve patient privacy and the employer's data, so they are not shown here.
- **Images:** the cover is a photo of the prototype; the rest come from my internship defense slides. The Chinese version of this page also has the host-app flow and the C-board mode diagram.
- The code belongs to the internship employer and is not public.
