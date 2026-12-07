# ESP32 Psychoacoustic Machine Health Monitor

An edge-based predictive maintenance and fault-detection system built using an **ESP32** microcontroller and an **INMP441 I2S MEMS microphone**. The system continuously listens to rotating machinery, performs real-time Fast Fourier Transform (FFT) spectral analysis on the ESP32, isolates high-frequency mechanical friction bands (`3.0 kHz – 7.5 kHz`), dynamically calibrates against ambient room noise, streams live telemetry over WebSockets to a web dashboard, and sends automated Telegram alerts when sustained anomalies occur.

---

## Problem Statement & Main Purpose

Industrial motors, bearings, and rotating equipment emit subtle high-frequency acoustic signatures—such as dry friction, surface roughness, and early bearing wear—long before catastrophic mechanical breakdown or audible low-frequency vibration occurs. Traditional predictive maintenance relies on expensive, contact-mounted piezoelectric accelerometers that require physical coupling and cloud-heavy processing.

**The core purpose of this project is to provide a non-contact, low-cost, edge-AI/DSP alternative** that:
* Detects early-stage mechanical friction and bearing degradation purely from airborne sound.
* Runs all digital signal processing (FFT, frequency-band isolation, baseline calibration, and threshold classification) locally on the ESP32 without needing external cloud compute.
* Adapts automatically to changing background room noise rather than relying on fragile hardcoded thresholds.
* Delivers instant visual diagnostics on a local browser dashboard alongside remote mobile alerts via Telegram.

---

## System Workflow

```text
[INMP441 I2S MEMS Mic]
         │  (16 kHz, 32-bit Digital I2S Audio via DMA)
         ▼
[ESP32 Edge DSP Pipeline]
  ├── 1. Frame Capture (512 samples) & Hamming Windowing
  ├── 2. 512-Point FFT (31.25 Hz/bin resolution, 0–8 kHz)
  ├── 3. Friction-Band Isolation (Bins 96–240 → 3.0 kHz – 7.5 kHz)
  ├── 4. Adaptive Baseline Calibration (1.30x ambient floor, min 80.0)
  └── 5. Multi-Frame Debouncer (3 consecutive anomaly frames = CRITICAL)
         │
         ├───────────────────────────────┐
         ▼                               ▼
[WebSocket Server (Port 8080)]   [HTTPS Telegram Bot API]
         │                               │
         ▼                               ▼
[Live Web Diagnostic Dashboard]  [Instant Mobile Alert (Spam-Locked)]
```

### End-to-End Execution Pipeline
1. **Ambient Noise Calibration (Startup / On-Demand):** During the initial 3-second calibration window (with the motor OFF), the ESP32 samples background room noise across the `3.0–7.5 kHz` band and sets `dynamicFrictionThreshold = max(ambientNoiseBaseline * 1.30, 80.0)`. Calibration can be re-triggered anytime from the web dashboard or by sending `c` in the Serial Monitor.
2. **Continuous Audio Ingestion:** The INMP441 microphone captures 512 samples per frame at `16,000 Hz` over I2S (`GPIO 25`, `GPIO 32`, `GPIO 33`) using DMA buffers.
3. **Spectral Feature Extraction:** Each 512-sample frame undergoes Hamming windowing and a forward 512-point FFT (`31.25 Hz` per bin). Mean spectral magnitude is computed across bins `96–240` (`3.0 kHz – 7.5 kHz`), filtering out low-frequency motor hum and electrical mains noise.
4. **Debounced Anomaly Classification:** A single frame exceeding `dynamicFrictionThreshold` triggers a `WARNING` state. If **3 consecutive frames** (`REQUIRED_ANOMALY_FRAMES = 3`) exceed the threshold, transient room noises (like claps or footsteps) are ruled out and the system escalates to `CRITICAL`.
5. **Real-Time Telemetry & Alerting:**
   * **Web Dashboard:** JSON packets (`peakFreq`, `anomalyScore`, `status`, `noiseFloor`, and the 256-bin `frequencySpectrum`) are broadcast over WebSockets (`port 8080`) to update live charts and health indicators.
   * **Telegram Notifications:** When `CRITICAL` status is reached, the ESP32 dispatches an urgent HTTPS message via the Telegram Bot API, using a state lock (`alertAlreadySent`) so only one alert is sent per fault event until the machine returns to `HEALTHY`.

---

## Key Features

* **Non-Contact Acoustic Sensing:** Uses an omnidirectional digital I2S MEMS microphone (INMP441) with zero mechanical mounting required.
* **Targeted Psychoacoustic Band Filtering:** Focuses specifically on the `3.0 kHz – 7.5 kHz` friction band where early mechanical wear manifests.
* **Self-Calibrating Noise Floor:** Automatically adjusts sensitivity to quiet labs or noisy workshop environments in 3 seconds.
* **False-Positive Immunity:** 3-frame consecutive verification prevents transient ambient spikes from triggering false shutdown alarms.
* **Dual-Channel Monitoring:** Combines high-refresh local WebSocket visualization (`index.html`, `style.css`, `script.js`) with remote Telegram incident alerts.
* **Offline Fallback Resilience:** Continues local Serial Monitor diagnostics and acoustic detection even if Wi-Fi connectivity drops.

---

## Hardware Requirements & Pinout

### Components
* **Microcontroller:** ESP32 Development Board (Wi-Fi enabled)
* **Sensor:** INMP441 Omnidirectional I2S MEMS Microphone Module

### Wiring Connections

| INMP441 Pin | ESP32 GPIO | Description |
| :--- | :--- | :--- |
| **VDD** | `3V3` | 3.3V Regulated Power |
| **GND** | `GND` | Common Ground |
| **L/R** | `GND` | Selects Left Audio Channel |
| **WS** | `GPIO 25` | I2S Word Select (LRCLK) |
| **SCK** | `GPIO 33` | I2S Serial Bit Clock (BCLK) |
| **SD** | `GPIO 32` | I2S Serial Data Out (DOUT) |

---

## Tech Stack

* **Firmware:** C++ (Arduino Framework for ESP32)
* **Signal Processing & Networking Libraries:** `driver/i2s.h`, `arduinoFFT`, `WebSocketsServer`, `ArduinoJson`, `WiFiClientSecure`, `HTTPClient`
* **Frontend Dashboard:** HTML5, CSS3, Vanilla JavaScript (WebSocket API + real-time spectrum rendering)
* **Alerting:** Telegram Bot API over HTTPS

---

## Setup & Installation

### 1. Firmware Configuration & Flashing
1. Install the **ESP32 Board Package** in Arduino IDE.
2. Install the required libraries via Arduino Library Manager:
   * `arduinoFFT`
   * `WebSockets` (by Markus Sattler)
   * `ArduinoJson`
3. Open `acoustic_machine_health_monitor.ino` and configure your Wi-Fi and Telegram credentials:
   ```cpp
   const char* ssid     = "YOUR_WIFI_SSID";
   const char* password = "YOUR_WIFI_PASSWORD";

   const char* botToken = "YOUR_TELEGRAM_BOT_TOKEN";
   const char* chatId   = "YOUR_TELEGRAM_CHAT_ID";
   ```
4. Select your ESP32 board and COM port, upload the firmware, and open the **Serial Monitor** at **`115200` baud**.
5. Keep the machine **OFF** during the initial 3-second calibration phase, then note the printed `ESP32 IP Address`.

### 2. Launching the Web Dashboard
1. Ensure your computer/phone is connected to the same Wi-Fi network as the ESP32.
2. Open `index.html` in any modern web browser.
3. Connect using the ESP32's IP address on port `8080` to view live dominant frequency, anomaly score, noise floor, and real-time FFT spectrum bars.
4. Click **Calibrate** on the dashboard (or type `c` in the Serial Monitor) whenever ambient room noise changes.

---

## Repository Structure

```text
esp32-acoustic-monitor/
├── acoustic_machine_health_monitor.ino   # ESP32 I2S capture, 512-pt FFT, calibration, WebSocket server & Telegram alerts
├── index.html                   # Diagnostic dashboard layout and telemetry cards
├── style.css                    # Dashboard styling, responsive grid, and health state indicators
├── script.js                    # WebSocket client, live FFT spectrum visualization, and calibration triggers
└── README.md                    # Project overview, workflow architecture, wiring, and setup guide
```