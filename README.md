# 🏠 SmartNest

### A smart-home automation starter with sensor data, device control, and automation rules

[![Backend](https://img.shields.io/badge/Backend-Django%20REST-092E20?logo=django&logoColor=white)](https://www.djangoproject.com/)
[![Frontend](https://img.shields.io/badge/Frontend-React%20%2B%20Vite-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![Database](https://img.shields.io/badge/Database-PostgreSQL-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Hardware](https://img.shields.io/badge/Hardware-Arduino-00979D?logo=arduino&logoColor=white)](https://www.arduino.cc/)
[![Docker](https://img.shields.io/badge/Deployment-Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)

SmartNest combines a React dashboard with a Django REST API and PostgreSQL database to create a complete smart-home automation prototype.

It supports simulated devices, temperature and humidity readings, IR beam-break detection, device commands, automation rules, analytics, and optional Arduino sensor integration.

---

## ✨ Features

- 🌡️ **Environmental monitoring** — Temperature, humidity, and heat-index readings
- 🚶 **Motion detection** — Track interrupted and cleared IR beam events
- 💡 **Device control** — Control simulated lights and fans
- 🔔 **Hardware alerts** — Trigger a buzzer through Arduino
- ⚙️ **Automation rules** — Connect sensors to devices with configurable thresholds
- 📊 **Analytics** — View sensor trends and system summaries
- 🧪 **Demo mode** — Generate simulated sensor readings without hardware
- 🐳 **Docker support** — Run the complete application with one command
- 🔌 **Expandable architecture** — Designed for staged hardware integration

---

## 🖥️ Dashboard Preview

> Replace this section with screenshots or a short demo GIF of the SmartNest dashboard.

```text
┌──────────────────────────────────────────────┐
│  SmartNest                                   │
├──────────────────────────────────────────────┤
│  🌡  Temperature        25.4 °C              │
│  💧 Humidity            50.2 %               │
│  🚶 Motion              Beam interrupted     │
├──────────────────────────────────────────────┤
│  [Office]      Desk Light        ● ON       │
│  [Living Room] Ceiling Fan      ● OFF       │
│  [Bedroom]     Bedside Light    ● ON        │
└──────────────────────────────────────────────┘
```

---

## 🧩 System Architecture

```text
React + Vite Dashboard
          │
          │ HTTP / JSON
          ▼
Django REST API
          │
          ├── Device management
          ├── Sensor readings
          ├── Automation engine
          └── Analytics
          │
          ▼
     PostgreSQL
          │
          ├── Devices
          ├── Sensor readings
          ├── Motion events
          └── Automation rules

Arduino + DHT11 + IR Beam
          │ USB Serial
          ▼
      Python Gateway
          │ HTTP / JSON
          ▼
      Django REST API
```

---

## 🛠️ Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React, Vite |
| Backend | Django REST Framework |
| Database | PostgreSQL |
| Hardware | Arduino, DHT11, IR beam sensor |
| Gateway | Python serial reader |
| Alerts | Active buzzer |
| Deployment | Docker, Docker Compose |
| Testing | Django test framework |
| CI | GitHub Actions |

---

## 📋 Requirements

- Python 3.11+
- Node.js 20+
- Docker Desktop — recommended
- Arduino IDE — only required for physical sensor integration

For components, wiring, sensor setup, API contracts, and the staged integration process, see the [Hardware and System Expansion Guide](docs/hardware-and-expansion-guide.md).

---

## 🚀 Quick Start

### Option 1: Docker

1. Copy the example environment file:

```bash
cp .env.example .env
```

2. Start all services:

```bash
docker compose up --build
```

3. Open:

- **Dashboard:** http://localhost:5173
- **API:** http://localhost:8000/api/health/

Docker Compose automatically seeds seven simulated devices across five rooms.

---

## 💻 Local Development

### Start the backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment:

```bash
# Windows
.venv\Scripts\activate
```

```bash
# macOS / Linux
source .venv/bin/activate
```

Install dependencies and initialize the database:

```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py seed_devices
python manage.py runserver
```

### Start the frontend

```bash
cd frontend
npm install
npm run dev
```

The Vite development server forwards `/api` requests to `http://127.0.0.1:8000` by default.

Set `SMARTNEST_BACKEND_URL` if the backend runs at another address. Docker Compose configures this automatically.

### Start the hardware gateway

```bash
cd gateway
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python serial_reader.py --port COM3 --api-url http://127.0.0.1:8000
```

Replace `COM3` with the correct port:

- Windows: `COM3`
- Linux: `/dev/ttyACM0`
- macOS: `/dev/tty.usbmodem...`

> ⚠️ Close the Arduino Serial Monitor before starting the gateway.

---

## 🔌 Arduino Setup

1. Install the DHT sensor library in Arduino IDE.
2. Open `firmware/arduino_dht11/arduino_dht11.ino`.
3. Connect the sensors using the following default pins:

| Component | Arduino Pin | Description |
|---|---:|---|
| DHT11 data | D2 | Temperature and humidity |
| IR beam output | D3 | Active-low beam detection |
| Buzzer driver | D4 | Active-high buzzer control |

4. Select your board and serial port.
5. Upload the firmware.

The gateway reads Arduino serial output and sends readings to the Django API.

---

## 🔄 Automation Examples

### Motion-controlled light

```json
{
  "name": "Entry light",
  "sensor": "motion",
  "operator": "gte",
  "threshold": 1,
  "release_threshold": 0,
  "device": 1,
  "target_state": "on",
  "enabled": true
}
```

Motion rules switch the configured lights or buzzers on while the beam is interrupted and restore the opposite state when it clears. Create separate rules for the light and buzzer.

---

## 📡 API Reference

### Health and devices

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/health/` | API health check |
| `GET` | `/api/devices/` | List devices |
| `POST` | `/api/devices/` | Create a device |
| `POST` | `/api/devices/<id>/command/` | Send a device command |
| `POST` | `/api/devices/bulk-command/` | Switch off all online controllable devices |

Create a device:

```json
{
  "name": "Desk Light",
  "room": "Office",
  "device_type": "light"
}
```

Supported commands include:

```json
{"state":"on"}
```

```json
{"brightness":45}
```

```json
{"fan_speed":2}
```

### Sensors

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/sensors/readings/` | List sensor readings |
| `POST` | `/api/sensors/readings/` | Submit a sensor reading |
| `POST` | `/api/sensors/simulate/` | Create a simulated reading when demo mode is enabled |
| `GET` | `/api/sensors/motion/` | List recent beam-break events |
| `POST` | `/api/sensors/motion/` | Submit a motion event |
| `POST` | `/api/sensors/motion/simulate/` | Simulate a beam event when demo mode is enabled |

Submit a sensor reading:

```json
{
  "device_id": "arduino-dht11",
  "temperature": 25.4,
  "humidity": 50.2,
  "heat_index": 25.1
}
```

Submit a beam-break event:

```json
{
  "device_id": "arduino-ir-beam",
  "detected": true
}
```

### Automation

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/automation/rules/` | List automation rules |
| `POST` | `/api/automation/rules/` | Create an automation rule |
| `POST` | `/api/automation/rules/evaluate/` | Manually evaluate the latest reading |

Enabled rules run on each accepted sensor reading or motion event. High-value rules release at or below `release_threshold`; low-value rules release at or above it. Default temperature and humidity release thresholds are 1°C and 2% below their trigger thresholds, respectively.

Lights scale brightness and fans map proportional output to speed levels 1–3. Output starts at 20% of `calibration_percent` at the trigger and ramps to that configured cap over the next 5°C or 20% humidity change.

The dashboard can create, pause, resume, and delete rules, and edit the reset threshold and output calibration.

### Analytics

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/api/analytics/summary/` | Retrieve analytics summary |

---

## 🧪 Running Tests

```bash
cd backend
python manage.py test config.tests apps.devices apps.sensors apps.automation apps.analytics
```

---

## 🌿 Git Workflow

Use focused feature branches and issues, for example:

```text
feature/SN-02-device-api
```

Run tests before opening a pull request. GitHub Actions runs Django tests on pushes and pull requests.

---

## 🚧 Current Implementation Boundaries

SmartNest is a working vertical slice:

- Device control is **simulated and persisted in the database**; it does not switch physical mains appliances.
- The DHT11 measures temperature and humidity, not occupancy.
- The IR beam sensor detects beam interruption, not person identity.

---

## 🔐 Security and Deployment

Before deploying:

- Set a unique `DJANGO_SECRET_KEY`.
- Set `DJANGO_DEBUG=False`.
- Set `SMARTNEST_DEMO_DATA=False`.
- Configure `DJANGO_ALLOWED_HOSTS`.

The API refuses to start with a missing or example secret key.

---

<p align="center">
  Built for learning, experimentation, and safe smart-home prototyping.
</p>
