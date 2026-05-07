# 🌬️ Air Quality Dashboard

A production-grade IoT system for real-time indoor air quality monitoring — built on **ESP32** with a **Quectel EC200U LTE modem**, publishing CO₂, temperature, and humidity data over **MQTT** to a live **Node.js + Socket.io** web dashboard.

![Platform](https://img.shields.io/badge/Platform-ESP32-blue?style=flat-square)
![Framework](https://img.shields.io/badge/Framework-PlatformIO%20%2F%20Arduino-orange?style=flat-square)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%2B%20Socket.io-green?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

---

## 📸 Overview

This system monitors indoor air quality using an SCD30 CO₂ sensor and streams live data to both a local web dashboard (served directly from the ESP32 via SPIFFS) and a remote cloud dashboard (deployed on Render.com) — all over cellular LTE when Wi-Fi is unavailable.

### Key Features

- 📡 **Dual connectivity** — Wi-Fi (WiFiManager) + LTE (Quectel EC200U via AT commands)
- 🌡️ **Real-time sensor data** — CO₂ (ppm), Temperature (°C), Humidity (%)
- 🧮 **Hygiene score** — weighted algorithm combining all three readings into a single health index
- 📊 **Live web dashboard** — served from ESP32 SPIFFS, auto-refreshes via REST API
- ☁️ **Remote cloud dashboard** — Node.js + Socket.io backend, deployable on Render for free
- 🔄 **OTA firmware updates** — update firmware and SPIFFS filesystem wirelessly from the dashboard
- 🔁 **Auto-reconnect** — MQTT and LTE reconnection handled automatically on Core 0
- 🔧 **Sensor health monitoring** — error tracking, I2C recovery, consecutive-error detection
- 💾 **Persistent config** — thresholds and network settings stored in ESP32 NVS (Preferences)

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────┐
│           ESP32 Device              │
│  ┌──────────┐   ┌────────────────┐  │
│  │  Core 1  │   │    Core 0      │  │
│  │  SCD30   │   │  LTE Modem     │  │
│  │  Sensor  │   │  MQTT Publish  │  │
│  │  Web API │   │  AT Commands   │  │
│  └──────────┘   └────────────────┘  │
└──────────┬──────────────────────────┘
           │ MQTT (LTE / Wi-Fi)
           ▼
┌─────────────────────┐
│   MQTT Broker       │
│  broker.uniolabs.in │
└──────────┬──────────┘
           │
           ▼
┌─────────────────────┐       ┌──────────────────────┐
│  Node.js Backend    │──────▶│   Web Dashboard      │
│  Express + Socket.io│  WS   │  (Remote / Local)    │
│  Render.com         │       └──────────────────────┘
└─────────────────────┘
```

---

## 🛠️ Hardware Requirements

| Component | Details |
|-----------|---------|
| **Microcontroller** | ESP32 (any dev board with dual-core) |
| **CO₂ Sensor** | SparkFun SCD30 (I2C) |
| **LTE Modem** | Quectel EC200U (UART via AT commands) |
| **LED** | NeoPixel (WS2812B) — status indicator |
| **Power** | 5V USB or LiPo with regulator |

### Wiring

| ESP32 Pin | Connected To |
|-----------|-------------|
| GPIO 21 (SDA) | SCD30 SDA |
| GPIO 22 (SCL) | SCD30 SCL |
| GPIO 15 | NeoPixel Data |
| GPIO 16 (RX2) | Quectel TX |
| GPIO 17 (TX2) | Quectel RX |
| GPIO 0 | Config Reset Button |

---

## 🚀 Getting Started

### Prerequisites

- [PlatformIO IDE](https://platformio.org/) (VS Code extension recommended)
- [Node.js](https://nodejs.org/) ≥ 14.0.0 (for the remote backend)
- An MQTT broker (default: `broker.uniolabs.in` — or use [HiveMQ Cloud](https://www.hivemq.com/mqtt-cloud-broker/) free tier)

### 1. Clone the Repository

```bash
git clone https://github.com/adithya1471/air-quality-dashboard.git
cd air-quality-dashboard
```

### 2. Flash the Firmware

Open the project in **PlatformIO** (VS Code):

```bash
# Install dependencies and build
pio run

# Upload filesystem (dashboard HTML to SPIFFS)
pio run --target uploadfs

# Upload firmware
pio run --target upload
```

> **Note:** PlatformIO auto-downloads all library dependencies from `platformio.ini`. No manual installation needed.

### 3. Configure the Device

On first boot, the ESP32 creates a Wi-Fi access point:

- **SSID:** `AQM_Industrial`
- **Password:** `12345678`

Connect to it and navigate to `192.168.4.1` to access the dashboard. From there you can configure:
- Wi-Fi credentials (via WiFiManager)
- MQTT broker address and port
- Alert thresholds for CO₂, temperature, and humidity

### 4. Run the Remote Backend (Optional)

```bash
cd remote_backend
cp .env.example .env      # edit with your MQTT broker details
npm install
npm start
```

Dashboard will be live at `http://localhost:3000`

---

## ☁️ Deploy to Render (Free)

1. Push the `remote_backend/` folder to a GitHub repo
2. Go to [render.com](https://render.com) → New Web Service
3. Connect your repo
4. Set environment variables in Render dashboard:

| Variable | Value |
|----------|-------|
| `MQTT_BROKER` | `mqtt://your-broker-address` |
| `MQTT_USER` | your MQTT username |
| `MQTT_PASS` | your MQTT password |
| `PORT` | `10000` |

Render auto-detects `render.yaml` and configures the service.

---

## 📡 MQTT Topic Structure

| Topic | Direction | Payload |
|-------|-----------|---------|
| `{IMEI}/aqi/data` | Device → Broker | JSON with CO₂, temp, humidity, hygiene score |
| `aqm/{deviceId}/cmd` | Broker → Device | JSON command (e.g., OTA start) |
| `aqm/{deviceId}/ota_status` | Device → Broker | OTA progress updates |

**Example payload published every 7 seconds:**
```json
{
  "hygiene_score": 87.3,
  "temperature": 24.1,
  "humidity": 52.4,
  "co2": 612,
  "device_status": "online",
  "timestamp": 3842
}
```

---

## 🔧 REST API (Local Dashboard)

The ESP32 runs a web server on `192.168.4.1` with the following endpoints:

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/sensors` | Live CO₂, temperature, humidity |
| GET | `/api/system` | Uptime, free heap memory |
| GET | `/api/sensor/health` | Sensor error count, I2C status |
| GET | `/api/network/status` | LTE signal, operator, IP, MQTT status |
| GET/POST | `/api/config` | Read/write alert thresholds |
| POST | `/api/network/config` | Update APN and MQTT broker settings |
| POST | `/api/ota/upload` | Upload new firmware or SPIFFS image |
| POST | `/api/reboot` | Restart the device |

---

## 📁 Project Structure

```
AirQualityMonitoring/
├── src/
│   ├── new_main.ino              # Core 0: LTE modem, MQTT publish loop
│   ├── AirQualityMonitoring.ino  # setup(), FreeRTOS task creation
│   ├── ConnectivityManager.cpp/h # LTE state machine (AT commands)
│   ├── SensorHealthMonitor.ino/h # SCD30 error tracking & I2C recovery
│   ├── web_handlers.ino/h        # REST API routes, OTA handler
│   ├── Core1Task.ino             # Core 1: sensor reading loop
│   ├── eeprome.ino               # NVS read/write helpers
│   ├── pixel_led.ino             # NeoPixel status indicator
│   ├── globals.cpp               # Shared global variables
│   └── config.h                  # Pin definitions, extern declarations
├── data/
│   └── index.html                # Web dashboard (served via SPIFFS)
├── remote_backend/
│   ├── server.js                 # Express + Socket.io + MQTT bridge
│   ├── package.json
│   ├── render.yaml               # Render.com deployment config
│   └── public/                   # Static frontend for remote dashboard
├── platformio.ini                # PlatformIO build config + library deps
└── README.md
```

---

## 📦 Firmware Release

Pre-built firmware binary available in [Releases](https://github.com/adithya1471/air-quality-dashboard/releases):

- Flash directly using [esptool.py](https://github.com/espressif/esptool) or the [ESP Flash Download Tool](https://www.espressif.com/en/support/download/other-tools)
- For SPIFFS filesystem, use `pio run --target uploadfs` from source

---

## 🧰 Libraries Used

| Library | Purpose |
|---------|---------|
| `SparkFun SCD30` | CO₂, temperature, humidity sensor driver |
| `WiFiManager` | Captive portal Wi-Fi configuration |
| `PubSubClient` | MQTT client over Wi-Fi |
| `Adafruit NeoPixel` | RGB LED status indicator |
| `TinyGSM` | GSM/LTE modem abstraction layer |
| `ESP32 WebServer` | Local REST API server |
| `SPIFFS` | Filesystem for dashboard HTML |
| `Update` | OTA firmware/filesystem update handler |

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you'd like to change.

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

*Built with ❤️ using ESP32, PlatformIO, and Node.js*