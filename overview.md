# VayuRakshak — Project Overview

**Team:** VayuRakshak (Sumeet Gite, Harshal Andhale, Soham Ingole)
**Objective:** Multi-Zone Air Quality Monitoring, Gas Leak Detection, & Automated Safety Response System

---

## 1. Executive Summary
VayuRakshak is a distributed, 4-tier IoT safety system engineered to monitor air quality, detect hazardous gas leaks (LPG, Methane, CO₂), and execute automated, fail-safe responses. Designed for **commercial/institutional spaces** (e.g., university labs, cafeterias) and **light-industrial facilities**, it bridges the gap between basic maker projects and industrial-grade safety systems.

While the system does not pursue formal certification, its architecture strictly adheres to the **intent and design guidelines** of major safety standards, including **EN 50402** (Fault Tolerance), **IEC 61508 SIL 2** (Redundancy & Reliability), and **NFPA 72** (False Alarm Suppression).

## 2. Target Deployment & Scope
- **Environment:** Mid-scale environments requiring reliable multi-zone monitoring.
- **Zone A (Indoor/Control Room):** Monitored by a localized sensor node co-located with the central hub.
- **Zone B (Remote/Kitchen/Boiler):** Monitored by a wireless sensor node.
- **Automated Response:** Fully automated hazard mitigation (exhaust fans, sirens, gas valve shutoff) requiring no human-in-the-loop confirmation during critical events.

## 3. System Architecture (4-Tier Design)

The system relies on a hybrid micro-controller and single-board computer architecture to isolate sensing, decision-making, and physical actuation.

### Tier 1: Node A / Bridge (ESP32)
- **Role:** Indoor zone sensing, edge ML inference, and wireless bridging.
- **Sensors:** MQ2/MQ4 (LPG/Methane), MQ135 (Air Quality), Flame Sensor, BME688 (VOC), BME280 (Temp/Hum/Press for environmental compensation).
- **Function:** Reads local sensors, evaluates hazards using TinyML, and receives encrypted wireless data from Node B via ESP-NOW. Forwards all data to the Central Hub over a stable USB Serial connection.

### Tier 2: Node B — Remote (ESP32)
- **Role:** Remote zone sensing and edge ML inference.
- **Sensors:** NDIR CO₂ (Serial), MQ135, BME280, DS18B20 (High-temp pipe monitoring).
- **Function:** Operates entirely wirelessly, securely transmitting environmental data and ML classifications to Node A using CCMP encrypted ESP-NOW protocols.

### Tier 3: Central Hub (Raspberry Pi 4)
- **Role:** Data aggregation, advanced fusion, logging, and remote alerting.
- **Components:** OLED Display, RTC DS3231, GSM SIM7600 Module.
- **Function:** Uses a deterministic **Dempster-Shafer Evidence Fusion Engine** to combine the ML probabilities from both nodes, drastically reducing false positives. It handles SMS/Call alerting, adaptive SQLite Write-Ahead Logging (WAL), and hosts a live Flask web dashboard. A hardware watchdog ensures the system reboots instantly upon kernel lockups.

### Tier 4: Actuator Controller (Arduino Uno)
- **Role:** High-reliability physical safety responses.
- **Components:** IRLZ44N Logic-Level MOSFETs, 8-Ch Relays, Physical Emergency Stop.
- **Function:** Isolated from the Linux environment of the RPi to guarantee deterministic actuation. Controls high-current loads like exhaust fans, water pumps, and a normally-open gas solenoid valve. The E-stop hard-cuts 12V power to the relay coils while simultaneously signaling an interrupt state to the software.

## 4. Edge AI & Machine Learning Strategy

Instead of relying on rigid thresholds, VayuRakshak utilizes a robust ML pipeline:
- **Edge Inference:** Both ESP32 nodes run a **1D-CNN Supervised Classifier** via TensorFlow Lite for Microcontrollers. It evaluates a 10-second sliding window of raw analog data.
- **Hybrid Data Collection:** The model is trained using a pragmatic, multi-phase approach:
  1. Continuous deployment logging to establish a rich "normal" baseline.
  2. Controlled gas spray tests to capture authentic positive leak signatures.
  3. Synthetic augmentation (time-warping, noise injection) to expand the dataset robustness.

## 5. Power & Resiliency
- **Dual-Tier Power:** Driven by a 12V 8A SMPS, backed up by a 12V SLA Battery via a Schottky diode-OR configuration for seamless, zero-latency failover during mains outages.
- **Load Shedding:** High-power actuators (fans, pumps) operate only on mains power. During a battery failover, the system sheds these loads and prioritizes essential sensing, logging, and GSM alerting.
- **Sensor Redundancy & Compensation:** BME280 environmental data (temperature, humidity, pressure) is actively used to dynamically compensate the logarithmic curves of the analog MQ gas sensors, preventing false alarms caused by weather/climate shifts.

## 6. Conclusion
By cleanly separating the real-time sensor loops (ESP32), high-level data aggregation (RPi), and critical fail-safe actuation (Arduino), VayuRakshak ensures that no single point of software failure can compromise the physical safety mechanisms. It represents a resilient, edge-intelligent approach to distributed environmental safety.
