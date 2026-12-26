# ⚡ Earth Leakage Detection & Earthing Health Monitoring System

An IoT-based electrical safety system that monitors **leakage current** and **earthing condition**, and sends alerts when something looks wrong.

![ESP32](https://img.shields.io/badge/ESP32--S3-E7352C?style=flat-square&logo=espressif&logoColor=white)
![GSM](https://img.shields.io/badge/GSM_Alerts-2c7da0?style=flat-square)
![IoT](https://img.shields.io/badge/IoT-1b6ca8?style=flat-square)

## How it works

```mermaid
flowchart LR
    A[ACS712 current sensor] --> C[ESP32-S3]
    B[ZMPT101B voltage sensor] --> C
    C --> D[16x2 I2C LCD]
    C --> E[GSM alerts]
    C --> F[MOSFET switching circuit]
```

## Features
- Real-time earth leakage detection
- Earthing continuity monitoring
- Earthing health score (%)
- Fault alerts and remote monitoring

## Components

| Part | Role |
|---|---|
| ESP32-S3 DevKitC-1 | Main controller |
| ACS712 | Current sensing |
| ZMPT101B | Voltage sensing |
| MOSFET circuit | Switching |
| GSM module | Alerts |
| 16x2 I2C LCD | Local display |

## Applications
Street lighting · Electric poles · Industrial grounding · Smart electrical infrastructure
