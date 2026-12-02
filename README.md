# VayuRakshak

Design documents for a multi-zone air quality monitor and gas-leak detector that responds automatically (fan, alarm, gas valve) using ESP32 sensor nodes, a Raspberry Pi 4 hub and an Arduino actuator controller.

It was planned as a team project to show how sensing, decision-making and physical actuation can be separated so that a software crash on the hub cannot disable the safety logic.

> **Status: design and planning only.** This repository contains documents, not firmware or application code. It is not a finished or tested system, and the design is not certified against any standard.

## What is in this repo

| File | Contents |
|---|---|
| [Architecture.md](Architecture.md) | Full system architecture (v3.0, May 2026): nodes, communication, I2C, power, software stack, watchdog, alert protocol, wiring plan, bill of materials, ML pipeline, development phases (with Mermaid diagrams) |
| [overview.md](overview.md) | Two-page summary of the design |

## The design in brief

- **Node A (ESP32, indoor zone and bridge):** MQ2/MQ4, MQ135, flame sensor, BME688, BME280; forwards data to the hub over USB serial.
- **Node B (ESP32, remote zone):** NDIR CO2, MQ135, BME280, DS18B20; sends to Node A over encrypted ESP-NOW.
- **Hub (Raspberry Pi 4):** combines the nodes' outputs with a Dempster-Shafer evidence-fusion step, logs to SQLite (WAL mode), serves a Flask-SocketIO dashboard and sends SMS/call alerts through a SIM7600 GSM module.
- **Actuator controller (Arduino Uno):** a small state machine (IDLE, WARNING, EMERGENCY) that drives the fan, pump and a normally-open gas valve and has a hardwired emergency stop, independent of the Pi.
- **Planned edge ML:** a 1D-CNN classifier on each ESP32 (TensorFlow Lite for Microcontrollers, trained with Edge Impulse) over a 10-second window of sensor readings.
- **Power:** 12 V supply with a battery backup through a diode-OR, with heavy loads shed on battery.

```mermaid
flowchart LR
  B[Node B ESP32] -- ESP-NOW --> A[Node A ESP32]
  A -- USB serial --> H[Raspberry Pi hub: fusion, SQLite, dashboard, GSM]
  H -- USB serial --> C[Arduino actuator controller]
  C --> L[Fan / pump / gas valve / alarm]
```

## Relationship to LeakSense

[LeakSense-Dashboard](https://github.com/HarshalAndhale9657/LeakSense-Dashboard) is a separate, working software prototype of the "ESP32 over USB serial, then SQLite, then Flask/Socket.IO dashboard" part of this design. It uses a different sensor set (MQ2, MQ5, MQ135) and has no fusion, ML or actuator logic. The firmware, fusion engine and actuator code described here are not in either repository.

## Limitations

- No firmware, hub software, schematics or test results are included; every behaviour above is a design intention.
- Thresholds in `Architecture.md` are initial baselines that were never calibrated against real sensors.
- The ML approach (including planned training data collection with gas sprays) was not carried out in this repository.
- Standards (EN 50402, IEC 61508, NFPA 72) are used as design guidance only; no compliance is claimed.

## Team

Sumeet Gite, Harshal Andhale and Soham Ingole (Team VayuRakshak), as credited in the design documents.

## License

No licence is set: the design is shared work of the team above.
