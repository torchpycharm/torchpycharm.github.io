---
lang: "en"
title: "Smart Guide Vehicle on Raspberry Pi + Arduino"
description: "A team project at NUS's 2024 summer workshop: a remote-controlled car that finds cat photos in a maze and identifies the breed, then a guide car that follows a line along a planned route and stops for obstacles."
date: 2024-06-01
endDate: 2024-07-01
role: "NUS SWS 2024 · Team 7"
tags: ["Raspberry Pi", "Arduino", "Flask", "YOLO"]
stack:
  - "Raspberry Pi + Picamera2"
  - "Arduino Mega 2560"
  - "Flask / MJPEG streaming"
  - "YOLOv10 + ResNet-50"
  - "Python / Arduino C++"
metrics:
  - { label: "Baseline recognition rate", value: "100%" }
  - { label: "Cat photos found", value: "6 / 8" }
  - { label: "Cat breeds recognized", value: "5" }
repo: "https://github.com/huaji1hao/Pi7_RemoteControl_DeepLearning_Vehicle"
cover: "/projects/pi-guide-vehicle/cover.jpg"
featured: false
videos: []
---

## Background

This was a team project at the National University of Singapore's 2024 summer workshop (SWS3009B); we were Team 7. It had two stages:

- **Baseline:** drive the car by keyboard through a lab maze to find hidden photos of cats, identify each breed with the on-board camera, and show the result and confidence on a web page.
- **Advanced:** build a "smart guide vehicle", imagined as a low-cost alternative to a guide dog, that follows a black line along a route on a known map and stops when something is in front of it.

I was one of the two core members, responsible for the hardware module design and the serial communication design (the split listed in the project README). Later I also tried porting the car to the Donkeycar framework for autonomous driving, which was not finished.

## Results

In the baseline test our search strategy only found 6 of the 8 cat photos, but every photo we found was identified correctly: a 100% recognition rate.

## System overview

- **Raspberry Pi:** Picamera2 streams 640×480 video through the hardware MJPEG encoder (HTTP multipart), and Flask serves the control page. Commands typed on the page go to the Arduino over serial (9600 baud), and the Arduino's reply is shown on the page.
- **Recognition (a separate PC with a GPU):** frames from the stream go through a COCO-pretrained YOLOv10s that finds the cats; each box is enlarged 1.7× and cropped, and a ResNet-50 classifies it into one of 5 breeds (Pallas cat, Persian, Ragdoll, Singapura, Sphynx). The frame, annotated with breed and confidence, is streamed back to the page, and results can be saved to SQLite.
- **Arduino Mega 2560:** an L293D motor shield drives four DC motors with differential (skid) steering; three IR line sensors track the line; an ultrasonic sensor stops the car when something is within 10 cm.

## Serial commands

The Arduino tells commands apart by length:

- **Single characters:** `l` / `r` turn left or right, `s` slows down (yellow light), `x` stops (red light), `g` goes on (green light).
- **Two characters:** select one of the preset routes.
- **`[d0,d1,…]`:** a list of directions; each time the car reaches a junction (both side sensors on the line) it takes the next one.
- **Manual mode:** `w` / `a` / `s` / `d` move one step, uppercase letters move continuously, and `x` stops.

## Line following and route planning

- **Line following:** when a side sensor hits the line, the car briefly corrects the other way (bang-bang correction). At a junction it pauses for 600 ms before the next instruction, and a 90° pivot takes about 650 ms. An early version tried PID correction before switching to bang-bang.
- **Route planning:** a Python Dijkstra (priority queue) finds the shortest route on a 15-node grid map and converts the headings into straight / left / right instructions. This step was never connected to the car.

## Donkeycar port (unfinished)

Added parts to Donkeycar 5.2 for an L293D four-motor drive, serial control, and keyboard control, and configured a four-wheel differential drivetrain. No driving data was collected and no model was trained.

## What wasn't finished

The voice prompts and camera-based route checks planned in the README were not implemented, and route planning and the Donkeycar autonomous driving stayed half-built.
