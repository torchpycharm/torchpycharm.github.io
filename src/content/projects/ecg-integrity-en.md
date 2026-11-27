---
lang: "en"
title: "On-Device Data Integrity Detection for Wearable ECG (nRF5340)"
description: "Decide on the device whether ECG data is intact and upload only valid data over BLE: an INT8 fixed-point SVM with 100% test accuracy, about 1 ms per inference, and 13.7% less energy for each invalid window it does not send."
date: 2025-10-01
endDate: 2026-04-01
role: "Final Year Project"
tags: ["nRF5340", "Zephyr", "TinyML", "BLE"]
stack:
  - "nRF5340"
  - "Zephyr / nRF Connect SDK"
  - "TensorFlow Lite Micro"
  - "INT8 fixed-point inference"
  - "BLE (Nordic UART Service)"
  - "C / C++"
  - "Python"
metrics:
  - { label: "INT8 SVM test accuracy", value: "100%" }
  - { label: "INT8 SVM per inference", value: "~1 ms" }
  - { label: "Energy saved per invalid window", value: "13.7%" }
  - { label: "Model configs compared", value: "26" }
repo: "https://github.com/torchpycharm/nrf5340_ecg"
cover: "/projects/ecg-integrity/cover.jpg"
featured: true
videos: []
# Example videos (the three types can be mixed; they show above the body in this order):
# videos:
#   - { type: "bilibili", id: "BV1xx411c7mD", title: "Running on the board" }
#   - { type: "youtube", id: "xxxxxxxxxxx", title: "Demo" }
#   - { type: "file", src: "/projects/ecg-integrity/demo.mp4", poster: "/projects/ecg-integrity/demo-poster.jpg", title: "Live waveform page" }
---

## The problem

Wearable ECG devices that monitor for long periods pick up distorted signals. Distorted data has no diagnostic value, and sending all of it over Bluetooth anyway just wastes power.

This project moves the decision onto the device: the board first checks whether a segment of ECG data is intact, and only valid data is sent out.

## Results

- The whole pipeline runs on the nRF5340, from UART reception, windowing, feature extraction, and inference to BLE transmission, and collection and computation never block each other.
- Compared 13 algorithms in float and INT8 form, 26 model configurations in all, and chose the INT8 fixed-point SVM: all 55 test samples classified correctly (100% accuracy), at about 1 ms per inference on the nRF5340.
- Measured with a PPK2 at 3.0 V: sending a roughly 30 s window over BLE costs 273.75 mJ, while judging it invalid on the board and not sending it costs 236.25 mJ, 13.7% less.

## Hardware and data

- **Board:** nRF5340 DK. The application core (non-secure) does the processing and inference, and the network core runs the BLE stack; nRF Connect SDK v3.1.1 (Zephyr).
- **Data source:** single-lead ECG recordings from the PhysioNet/CinC Challenge 2017 (300 Hz). A Raspberry Pi replays each recording sample by sample at 300 Hz over a USB-UART adapter, standing in for the front end of a wearable device.
- **Datasets:** 512 training samples (268 valid, 244 invalid) and 55 test samples (27 valid, 28 invalid); each sample is the 6-dimensional feature vector of one window.
- **Labels:** valid samples come from the dataset's Normal class and invalid ones from its Noisy class; AF and Other describe heart rhythm rather than data integrity, so they were not used.

![Test bench: a Raspberry Pi 4B (left) sends ECG data over UART through a USB-to-TTL adapter to the nRF5340 DK (center); a Power Profiler Kit II (right) is wired to the board to measure its current](/projects/ecg-integrity/test-bench.jpg)

## System pipeline

<picture>
  <source media="(max-width: 520px)" srcset="/projects/ecg-integrity/pipeline-en-narrow.svg" />
  <img src="/projects/ecg-integrity/pipeline-en.svg" alt="ECG data integrity detection pipeline" loading="lazy" decoding="async" />
</picture>

1. **UART receive:** UART1 (115200 baud) uses Zephyr's async API with two alternating 64-byte buffers. Each recording starts with a 5-byte header (type `0xA1`, sample count, file ID) followed by little-endian int16 samples; a two-state machine in the callback parses the stream byte by byte.
2. **Ring buffer:** each sample gets an increasing sequence number in the interrupt and goes into a 200-slot ring buffer. When the buffer is full the oldest sample is overwritten, and the loss shows up later as a gap in the sequence numbers.
3. **Windowing:** windows are cut by the sample count in the header: up to 12,000 samples, typically 9,000 (30 s). The window manager also checks for sequence gaps; a window counts as valid only if at least 95% of it arrived.
4. **Snapshot:** the main loop only collects. When a window is full, it takes a semaphore without blocking, copies the whole window (about 18 KB for 9,000 samples) into a snapshot area in 2–3 ms, submits it to the system work queue, and immediately starts collecting the next window. If the previous snapshot is still being processed, the window is skipped and counted, so collection itself never blocks.
5. **Worker thread:** feature extraction and inference run in the work queue. Feature extraction takes about 148 ms for 9,000 samples, and the whole window about 200 ms, far less than the 30 s window length.
6. **Send only valid windows:** only windows that pass the integrity check and are classified as valid are handed to BLE.

## Feature extraction

Each window goes through four steps: remove the mean, drop the first second, downsample by 4, and split into three equal segments. Kurtosis and skewness are computed for each segment, giving 6 features in total.

- **Why kurtosis and skewness:** they need no QRS detection (which tends to fail under motion and baseline wander) and use only additions and multiply-accumulates. A clean ECG is peaky and skewed, with high kurtosis; noise pushes the distribution towards a Gaussian and both values drop.

- **Single pass:** each segment uses an online moments algorithm that updates the mean and the second- to fourth-order central moments as it goes. Downsampling is done on the indices, so no extra large arrays are needed.
- **Matched to training:** kurtosis is m4 / m2² (not excess kurtosis) and skewness is the population skewness, the same definitions as MATLAB's default `kurtosis` and `skewness` used for training, so the features computed on the board are the same quantities the models were trained on.

## Models

13 algorithms, each in a float and an INT8 version, for 26 configurations. Every model takes the same 6 features and outputs 0 / 1; switching models is a one-line change to `ACTIVE_MODEL` in `main.c`.

- **Neural networks (TensorFlow Lite Micro):** the FNN is 6-4-1 (ReLU + sigmoid), trained with Adam (learning rate 0.001), binary cross-entropy, batch size 8, for 100 epochs, then fully quantized to INT8 with post-training quantization on a representative dataset. There is also a bagging ensemble of 3 FNNs with majority voting, and a gradient-boosting ensemble computed as 0.5 plus the sum of 3 FNN regressors. On the board only the FullyConnected and Logistic ops are registered, with a 12 KB tensor arena.
- **Classical models:** 1-NN (462 stored training points), decision tree, SVM (RBF kernel), naive Bayes, LDA, a tree ensemble, gradient-boosted trees, and 3 fusion strategies. They were trained outside the repository and their parameters are compiled into the firmware as C constants.
- **INT8 fixed-point inference:** features are converted to Q16.16 fixed point, standardized, and quantized to int8, and everything after that is integer arithmetic. For the SVM: 131 support vectors, exp(−t) in the RBF kernel replaced by a 4,097-entry Q15 lookup table, and coefficients and bias in Q2.14. The INT8 SVM is the firmware's default model.
- **Quantization cost no accuracy:** the SVM went from 54/55 in float to 55/55 in INT8 and 1-NN from 53/55 to 54/55, with every other model unchanged. Inference time fell from 10 ms to 1 ms for the SVM and from 13 ms to 1 ms for 1-NN. Parameter memory for 1-NN dropped from 24,024 B to 3,234 B, while the SVM grew slightly from 9,480 B to 10,004 B because of the lookup table.

## On-board measurements

Results of running all 55 test samples on the board. Inference time is measured with `k_uptime_get_32()` at 1 ms resolution. Rows not marked INT8 are float versions. A false positive is an invalid window classified as valid; a false negative is a valid window classified as invalid.

| Model | Accuracy | False pos. | False neg. | Mean inference time |
| --- | --- | --- | --- | --- |
| **SVM (INT8, final choice)** | **55/55 (100%)** | **0** | **0** | **~1 ms** |
| SVM (float) | 54/55 (98.2%) | 0 | 1 | 9.9 ms |
| Tree ensemble | 54/55 (98.2%) | 0 | 1 | < 1 ms |
| Fusion strategy 3 | 54/55 (98.2%) | 0 | 1 | 24.1 ms |
| 1-NN | 53/55 (96.4%) | 2 | 0 | 13.2 ms |
| Decision tree | 53/55 (96.4%) | 1 | 1 | < 1 ms |
| Gradient-boosted trees | 53/55 (96.4%) | 1 | 1 | < 1 ms |
| Fusion strategy 1 | 53/55 (96.4%) | 1 | 1 | 1.3 ms |
| FNN (INT8) | 53/55 (96.4%) | 1 | 1 | 5.5 ms |
| FNN gradient boosting (INT8) | 53/55 (96.4%) | 1 | 1 | 13.3 ms |
| FNN bagging (INT8) | 52/55 (94.5%) | 2 | 1 | 12.8 ms |
| Naive Bayes | 50/55 (90.9%) | 0 | 5 | 1.0 ms |
| Fusion strategy 2 | 50/55 (90.9%) | 0 | 5 | 1.2 ms |

The float SVM computes its kernel entirely with `double` and `exp()`, while the FPU on the nRF5340 application core only handles single precision, so double-precision math is emulated in software. The INT8 version switches to fixed-point arithmetic and a lookup table and brings inference down to about 1 ms.

## Power measurement

A Nordic Power Profiler Kit II (PPK2) powered the board and measured its current at 3.0 V, with high-rate UART logging turned off. The same 9,000-sample (about 30 s) window was run in two ways:

| Case | Average current | Peak current | Duration | Charge | Energy |
| --- | --- | --- | --- | --- | --- |
| Send the whole window over BLE (no check) | 2.92 mA | 12.32 mA | 31.24 s | 91.25 mC | 273.75 mJ |
| Extract features + infer, judged invalid, not sent | 2.52 mA | 7.53 mA | 31.27 s | 78.75 mC | 236.25 mJ |

- Each invalid window saves 37.5 mJ, or 13.7%, while processing a window on the board (feature extraction + inference, about 0.2 s) costs only 2.4–2.8 mJ.
- This compares a single window. The board does not enter sleep yet and draws 2–4 mA on average even when idle, so long-term savings depend on how many windows in the data are invalid.

## BLE transfer

- The nRF5340 is a peripheral using the Nordic UART Service (NUS); `prj.conf` sets the MTU to 247 and the link-layer data length to 251.
- A small custom protocol: `START` (`0xA1`: file ID, sample count, sample rate, integrity, label) → several `DATA` packets (`0xA2`: start index and up to 6 int16 samples) → `END` (`0xA3`: samples actually sent, integrity, label).
- Sending runs in its own thread, one packet at a fixed interval (every 5 ms in the current code). The send buffer holds a single window, so if the previous window is still being sent, a new one is rejected with BUSY instead of queuing.
- A separate raw passthrough build (`ECG_RAW_BLE_MODE` and `ECG_RAW_BLE_BASELINE` in Kconfig) skips feature extraction and inference and sends every window, as the baseline for power comparisons.

## PC receiver and visualization

- The PC side is a Python + bleak central: it scans for a device named `Nordic_UART_Service`, subscribes to NUS notifications, and reassembles each window from the `START` / `DATA` / `END` packets.
- Each window is saved as a CSV file whose name records the file ID, expected and received sample counts, and the label.
- A built-in HTTP server pushes samples to a web page over SSE, where a canvas draws the waveform live; after a Bluetooth disconnect it reconnects automatically after 2 s.
- In the thesis version, received windows are also stored in PostgreSQL, and a history page lists past records.

![The live waveform page: a clean ECG (left) and an ECG corrupted by noise (right)](/projects/ecg-integrity/live-monitor.jpg)

## Takeaways

- Keep collection and computation apart: the interrupt only parses frames and writes to the buffer, and the slow feature extraction and inference run in a worker thread, so collection never blocks.
- On-board features must match training: kurtosis and skewness have several definitions, and the board has to use exactly the ones used in training for the model to mean anything.
- Compare models on the board: the choice among 26 configurations was made from on-board accuracy, inference time, and power measurements.
- Filtering on the device pays off: judging a window on the board costs 2.4–2.8 mJ, and not sending an invalid window saves 37.5 mJ.
