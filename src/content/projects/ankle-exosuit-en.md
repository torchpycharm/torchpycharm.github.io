---
lang: "en"
title: "Soft Ankle Exosuit"
description: "Internship project: a soft ankle exosuit for foot drop. Six-phase gait segmentation, cascaded motor control and 250 Hz communication on a RoboMaster C board, real-time walking speed from toe-mounted inertial odometry, and co-authorship of a Bayesian-optimization paper on personalized assistance."
date: 2025-01-01
endDate: 2025-05-01
role: "Internship · Embedded software"
tags: ["STM32", "FreeRTOS", "Gait detection", "CAN"]
stack:
  - "STM32F407 (RoboMaster C board)"
  - "FreeRTOS"
  - "DJI M3508 + C620"
  - "CAN / RabbitMQ"
  - "Python (imufusion, Bayesian optimization)"
  - "C / C++"
metrics:
  - { label: "Gait phases", value: "6" }
  - { label: "Gait recognition accuracy (healthy walking)", value: "98%" }
  - { label: "Board-to-host data rate", value: "250 Hz" }
  - { label: "Cable-tension sampling period", value: "2 ms" }
cover: "/projects/ankle-exosuit/wearing-test.jpg"
featured: true
videos: []
---

## Background

From January to August 2025 I interned as an embedded software engineer and worked on two lower-limb rehabilitation devices. This page covers the first: a soft ankle exosuit for foot drop (weak ankle dorsiflexion). A motor in a backpack pulls on the top of the foot through a Bowden cable and helps lift the toes during the swing phase of walking. The second device is the [knee isokinetic training system](/en/projects/knee-isokinetic-trainer).

What I did, following the timeline in my internship defense:

- **February 2025:** helped the hardware engineer design the exosuit's electrical layout and set up the multimodal sensing system.
- **March 2025:** finished the gait segmentation algorithm, reaching 98% recognition accuracy on healthy walking.
- **April 2025:** finished the toe-mounted inertial odometry, computing walking speed and trajectory in real time and helping predict the personalized parameter space for assistance.
- **May 2025:** built the communication protocol, exchanging data at 250 Hz.

![The worn part of the exosuit: Bowden cable, straps, and the tension sensor and IMU at the toe](/projects/ankle-exosuit/hardware-labeled.jpg)

## System overview

- **Actuation:** the backpack actuator holds a DJI M3508 brushless motor (19:1 gearbox) with a C620 driver; a spool sends the pulling force to the top of the foot through a Bowden cable. A tension sensor measures the cable force and a toe IMU measures orientation and acceleration.
- **Low-level controller:** a RoboMaster C board (STM32F407, 168 MHz, FreeRTOS) handles sensor acquisition, gait-phase detection, execution of the assistance profile, and motor control.
- **High-level controller:** a Horizon Robotics RDK X3 talks to the C board over CAN and to the PC over RabbitMQ.
- **PC:** records Noraxon surface EMG (sEMG) and runs gait generation and Bayesian optimization.

![How the exosuit is worn: the backpack actuator pulls on the top of the foot through a Bowden cable](/projects/ankle-exosuit/wearing.png)

## Firmware

The firmware builds on the lab's existing C-board project (FreeRTOS, maintained by several students since 2023). I ported the six-phase gait segmentation into it, wrapping the C++ classifier with `extern "C"` functions so FreeRTOS tasks can call it, and worked on debugging the communication protocol and low-level control.

- **Tasks:** FreeRTOS with a 1 kHz tick. A tension task reads the ADS8689 16-bit ADC every 2 ms and converts it to newtons after a Kalman filter; a gait task runs the segmentation state machine at about 100 Hz; the control task runs every 2 ms.
- **Cascaded motor control:** in force mode, a force PID outputs a target speed and a speed PID outputs a current command, sent to the C620 over CAN at 1 Mbps. Position mode swaps the force loop for a position loop measured in cable length (about 172.8 mm per spool turn). The current loop runs inside the C620 driver.
- **Assistance profile:** the host sends a PVT curve of 7 control points (position or force, velocity, time) over CAN as 21 acknowledged frames. The board interpolates it with cubic Hermite splines, indexed by the time since the last heel strike, to get the target force at every instant; the host rescales the time axis to the measured stride time.
- **Startup pretension:** at power-up the cable is pulled to 8 N and must stay within ±0.6 N for 30 consecutive samples; if that doesn't happen within 5 s, the current is set to zero and a buzzer sounds.
- **Communication:** CAN2 (500 kbps) connects the host and the IMU nodes using a custom 8-byte frame (header, index, type, float32 value, checksum); a UART at 1.152 Mbps streams 39 debug channels to VOFA+.

## Gait segmentation

- **Inputs:** the Y-axis acceleration and angular velocity of the foot IMU.
- **Feature extraction:** the waveforms are scanned for high/low threshold crossings, slope crossings, positive/negative troughs and neutral bands, each stamped with the time it occurred. Features older than 1 s are dropped at each heel strike, so the embedded side never buffers without bound.
- **State machine:** heel strike → flat foot → mid-stance → heel-off → toe-off → mid-swing, six phases in all. A state only advances when the required combination of features appears within a set time window; otherwise it stays put.
- **Tuning:** the algorithm is based on the open-source Gait-Cycle-Classifier. I recorded about 20 walking datasets at different speeds with Xsens DOT, MPU9250 and other IMUs (100–1000 Hz), tuned threshold sets for 0.75–1.8 m/s, and widened several state time windows so both slow and fast walking switch phases reliably. The handover document also describes how to tune thresholds for festinating gait in Parkinson's patients (hip IMU) and foot-drop gait after stroke (ankle IMU).
- **Result:** the internship defense reports 98% gait recognition accuracy on healthy walking.

![Phase segmentation on the foot's angular-velocity waveform (ST stance, HO heel-off, SW swing, HS heel strike)](/projects/ankle-exosuit/gait-phases.png)

## Toe-mounted inertial odometry

- **Pipeline:** orientation estimation (Madgwick / imufusion) → rotate acceleration into the world frame → integrate to velocity → zero-velocity updates during stance to remove drift → integrate again to position.
- **Stance comes straight from the firmware's gait phase:** flat foot and mid-stance are exactly when the foot is still, so no separate threshold is needed.
- **Real-time version:** a Python program on the PC reads the CAN bus through a PCAN-USB adapter. One thread receives the IMU data, gait phase and timestamps from the C board (83 Hz nominal) and another processes each sample; at every flat-foot event it computes stride length, stride time and walking speed and writes them to CSV.
- The algorithm is adapted from x-io Technologies' open-source Gait-Tracking.

## Personalized assistance: PSS + Bayesian optimization

I am the third author of the paper *Personalized Strategy Space Based Bayesian Optimization for Efficient Ankle Exosuit Assistance Generation* (under submission); my inertial-odometry output helped predict the personalized parameter space.

- **Idea:** the subject first walks for two minutes with zero assistance. A PCA plus attention-LSTM model (PCA-ATLSTM) uses the toe IMU's pitch, angular velocity and angular acceleration to predict a suitable range of peak force for that person, the personalized strategy space (PSS). Bayesian optimization then searches inside this small range instead of the whole parameter space.
- **Bayesian optimization:** a Gaussian process (Matérn kernel) with expected improvement optimizes peak force and peak timing, minimizing the normalized RMS of tibialis anterior (TA) surface EMG. It counts as converged when the cost changes by less than 3% and the parameters by less than 5% over 3 consecutive iterations.
- **Results (5 healthy subjects, treadmill at 1.25 m/s):** convergence in 11.5 iterations, about 23 minutes, on average; TA activation fell by 54.2% ± 20.0% compared with zero assistance, and by up to 87.3%.

![The PSS-based Bayesian optimization loop](/projects/ankle-exosuit/pss-bo.png)

## Notes

- **Code origins:** the firmware builds on the lab's existing project, with PID and Kalman filter code from the RoboMaster community; the gait segmentation is ported from the open-source Gait-Cycle-Classifier; the inertial odometry is adapted from x-io Technologies' Gait-Tracking.
- **Patient trials:** the exosuit was taken to West China Hospital and adapted for foot-drop patients with hemiplegia, stroke and other conditions. Those photos and data involve patient privacy and the employer's data, so they are not shown here.
- **Images:** from my internship defense slides, the team's project plan, the paper and photos from our experiments. The Chinese version of this page has the architecture and control diagrams.
- The code belongs to the internship employer and is not public.
