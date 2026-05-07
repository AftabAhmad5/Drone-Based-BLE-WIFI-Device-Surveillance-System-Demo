<div align="center">

# 🚁 Drone BLE + WiFi + GPS Scanner

<p align="center">
  <img src="https://img.shields.io/badge/Status-Delivered%20%26%20v2%20In%20Progress-brightgreen?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Client-Private%20%7C%20Confidential-blue?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Platform-Drone--Mounted-orange?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Architecture-Offline--First-red?style=for-the-badge" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/Raspberry%20Pi-A22846?style=flat-square&logo=raspberry-pi&logoColor=white" />
  <img src="https://img.shields.io/badge/SQLite-07405E?style=flat-square&logo=sqlite&logoColor=white" />
  <img src="https://img.shields.io/badge/Asyncio-3776AB?style=flat-square&logo=python&logoColor=white" />
  <img src="https://img.shields.io/badge/REST%20API-009688?style=flat-square&logo=fastapi&logoColor=white" />
</p>

> A **drone-mounted autonomous scanning system** that detects nearby BLE and WiFi devices, tags each detection with precise GPS coordinates, buffers data locally, and transmits in real time to a remote base station — enabling **area-wide device density mapping from the air** with no ground-level deployment required.

</div>

---

## 📌 Project Overview

Built for a confidential private client, this system turns a drone into a **flying wireless intelligence platform**. A Raspberry Pi 4B payload scans for BLE and WiFi devices simultaneously during flight, stamps every detection with live GPS coordinates, and streams the data back to a base station over REST API.

If the transmission link drops mid-flight, a **local SQLite buffer** ensures zero data loss — everything syncs automatically on reconnection.

---

## 🎯 Use Cases

| Use Case | Description |
|----------|-------------|
| 📊 Market Intelligence | Map device density to understand product adoption and consumer presence across regions |
| 📡 Network Surveying | Identify wireless device distribution for telecom or infrastructure planning |
| 🗺️ Area Coverage Analysis | Passive geographic scanning at scale using drone flight paths |

---

## 🏗️ System Architecture

```
Drone in Flight
      │
      ├──► BLE Scanner    (bleak, async)
      ├──► WiFi Scanner   (iwlist, async)
      └──► GPS Module     (serial, NMEA 0183, continuous)
                │
                ▼
      ┌─────────────────────────────┐
      │   Async Detection Queue     │
      │   MAC + RSSI + GPS +        │
      │   Timestamp per device      │
      └─────────────────────────────┘
                │
                ▼
      ┌─────────────────────────────┐
      │   SQLite Local Buffer       │  ← zero data loss if signal drops
      └─────────────────────────────┘
                │
           WiFi / 4G link
                │
                ▼
      ┌─────────────────────────────┐
      │   Remote Base Station       │
      │   REST API / HTTP POST      │
      └─────────────────────────────┘
```

---

## 🚀 Key Features

| Feature | Details |
|---------|---------|
| 🚁 Drone-Mounted | Raspberry Pi 4B designed as a compact drone payload |
| 📶 Dual Scanner | BLE + WiFi scanned **simultaneously** via `asyncio.gather()` |
| 📊 RSSI Capture | Signal strength (dBm) logged for every detected device |
| 📍 GPS Tagging | Every device stamped with lat/lon at exact time of detection |
| 💾 SQLite Buffer | Local buffer ensures **zero data loss** if transmission drops mid-flight |
| 🌐 REST Transmission | HTTP POST to configurable base station endpoint |
| 🔁 Auto Retry | Buffered records retransmitted automatically on reconnect |
| 📄 CSV Backup | Per-cycle CSV saved locally as an additional backup layer |

---

## 📦 Data Collected Per Device

| Field | Description |
|-------|-------------|
| MAC Address | Unique device identifier |
| RSSI | Signal strength at time of detection (dBm) |
| Device Type | BLE or WiFi |
| SSID | Network name (WiFi only) |
| GPS Latitude | Position at time of detection |
| GPS Longitude | Position at time of detection |
| Timestamp | UTC time of detection |

---

## 🧠 Async Architecture

BLE and WiFi run fully concurrently — neither blocks the other. GPS runs continuously in the background feeding coordinates to both scanners in real time.

```python
import asyncio

async def scan_ble(queue, tag_id, gps):               # BLE scan → queue
async def scan_wifi(queue, tag_id, gps):              # WiFi scan → queue
async def process_queue(queue, conn, session, n):     # SQLite + REST POST

async def main():
    queue = asyncio.Queue()

    # BLE and WiFi run concurrently — no blocking
    await asyncio.gather(
        scan_ble(queue, tag_id, gps),
        scan_wifi(queue, tag_id, gps),
    )

    # Buffer locally → transmit to base station
    await process_queue(queue, conn, session, total_found)
```

Each cycle:
1. Scans BLE + WiFi simultaneously for `SCAN_DURATION` seconds
2. Tags each device with live GPS coordinates
3. Buffers all detections to local SQLite
4. Transmits to base station REST API
5. Retries any previously failed transmissions
6. Saves a CSV backup and increments the cycle counter

---

## 🛠️ Tech Stack

| Component | Technology |
|-----------|-----------|
| Hardware | Raspberry Pi 4B, USB GPS module |
| Language | Python 3.11+ (asyncio) |
| BLE Scanning | bleak |
| WiFi Scanning | iwlist (built into Raspberry Pi OS) |
| Local Storage | SQLite3 |
| Transmission | REST API (HTTP POST via aiohttp) |
| GPS Protocol | NMEA 0183 — `$GPRMC` sentence parsing |

---

## 📋 Version History

| Version | File | Description |
|---------|------|-------------|
| v1 ✅ | `drone_ble_gps_scanner.py` | BLE only · CSV output · FTP upload |
| v2 🔧 | `drone_scanner_v2.py` | BLE + WiFi · RSSI · SQLite buffer · REST API |

---

## ⚙️ Setup & Configuration

**1. Install dependencies**
```bash
pip install bleak pyserial aiohttp
# iwlist is pre-installed on Raspberry Pi OS
```

**2. Configure environment variables**
```bash
# Create a .env file in the project root (never commit this)
BASE_STATION_URL=http://your-server-ip:5000/api/detections
API_KEY=your_api_key_here
GPS_PORT=/dev/ttyACM0
SCAN_DURATION=15
TAG_ID_START=9001
```

**3. Run**
```bash
python drone_scanner_v2.py
```

---

## 🔒 Note on Source Code

> Source code is private under a **client confidentiality agreement**.
> v1 and v2 architecture are documented here for portfolio purposes.
> The full codebase is available upon request for verified employers and clients.

---

## 👤 Author

<div align="center">

**Aftab Ahmad Lodhi**
*Electrical Engineer | Embedded Systems & IoT*

[![GitHub](https://img.shields.io/badge/GitHub-AftabAhmad5-181717?style=flat-square&logo=github)](https://github.com/AftabAhmad5)
[![Email](https://img.shields.io/badge/Email-aftabahmadlodhi%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:aftabahmadlodhi@gmail.com)

</div>
