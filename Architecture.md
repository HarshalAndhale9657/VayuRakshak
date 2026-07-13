# VayuRakshak — System Architecture Document

> **Team VayuRakshak** | Sumeet Gite (SCOC14) · Harshal Andhale (SCOA31) · Soham Ingole (TCOA37)
>
> **Project**: Multi-Zone Air Quality Monitoring, Gas Leak Detection & Automated Safety Response System
>
> **Document Version**: 3.0 | **Date**: May 2026
>
> **Design Reference Standards**: EN 50402 (Guidelines), IEC 61508 SIL 2 (Intent), NFPA 72 (Intent)

---

## Table of Contents

1. [High-Level System Overview](#1-high-level-system-overview)
2. [Detailed Node Architecture](#2-detailed-node-architecture)
3. [Communication Architecture](#3-communication-architecture)
4. [I2C Bus Architecture](#4-i2c-bus-architecture)
5. [Power Architecture](#5-power-architecture)
6. [Software Architecture](#6-software-architecture)
7. [Hardware Watchdog Subsystem](#7-hardware-watchdog-subsystem)
8. [Alert & Response Protocol](#8-alert--response-protocol)
9. [Physical Deployment Diagram](#9-physical-deployment-diagram)
10. [Connector & Wiring Plan](#10-connector--wiring-plan)
11. [Bill of Materials](#11-bill-of-materials)
12. [AI/ML Pipeline Architecture](#12-aiml-pipeline-architecture)
13. [Development Phases](#13-development-phases)
14. [Functional Safety Integration](#14-functional-safety-integration)
15. [Revision History](#revision-history)

---

## 1. High-Level System Overview

VayuRakshak is a **3-tier distributed IoT architecture** built around two microcontrollers and a single-board computer, designed to monitor air quality and gas leaks in a commercial, institutional, or light-industrial facility.

| Tier | Hardware | Role | Connection to Hub |
|------|----------|------|-------------------|
| **Tier 1 — Sensor Node A / Bridge** | ESP32 #1 | Co-located with Central Hub. Indoor zone sensing + Edge AI supervised hazard classification + Wireless ESP-NOW bridge to Node B | USB Serial |
| **Tier 2 — Sensor Node B** | ESP32 #2 | Remote zone sensing + Edge AI supervised hazard classification | Wireless (ESP-NOW) |
| **Tier 3 — Central Hub** | Raspberry Pi 4 | Data aggregation, Dempster-Shafer evidence-based sensor fusion, history logging, dashboard hosting, GSM alerting, internal hardware watchdog | N/A (Host) |
| **Tier 4 — Actuator Controller** | Arduino Uno | Real-time relay switching, logic-level MOSFET actuation, physical emergency stop | USB Serial |

```mermaid
graph TB
    subgraph TIER1["TIER 1 — Sensor Node A / Bridge · ESP32 no.1"]
        direction LR
        MQ2A["MQ2/MQ4\nLPG · Methane"]:::sensor
        MQ135A["MQ135\nAir Quality"]:::sensor
        FLAME["Flame Sensor\nIR Detection"]:::sensor
        VOC["BME688\nVOC Index"]:::sensor
        BME280A["BME280\nTemp · Humid · Press"]:::sensor
        TINYML_A["TinyML 1D-CNN\nSupervised Classifier"]:::ml
    end

    subgraph TIER2["TIER 2 — Sensor Node B · ESP32 no.2 · Wireless"]
        direction LR
        NDIR["NDIR CO2\nConcentration ppm"]:::sensor
        MQ135B["MQ135\nAir Quality"]:::sensor
        BME280B["BME280\nTemp · Humid · Press"]:::sensor
        DS18["DS18B20 x2\nHigh Temp"]:::sensor
        TINYML_B["TinyML 1D-CNN\nSupervised Classifier"]:::ml
    end

    subgraph TIER3["TIER 3 — Central Hub · Raspberry Pi 4"]
        RTC["RTC DS3231\nSystem Clock"]:::peripheral
        AGG["Data Aggregator"]:::hub
        FUSION["Dempster-Shafer\nEvidence Fusion Engine"]:::hub
        LOG["SQLite WAL Logger\nAdaptive Buffer"]:::hub
        OLED["OLED Display\nStatus Screen"]:::peripheral
        GSM["GSM SIM7600\nSMS · Call · Data"]:::comm
        DASH["Web Dashboard\nFlask + SocketIO"]:::hub
        WDT_MON["CPU Watchdog\n/dev/watchdog"]:::safety
    end

    subgraph TIER4["TIER 4 — Actuator Controller · Arduino Uno"]
        direction LR
        ESTOP["Emergency Stop\nNC Power Cut"]:::safety
        RELAY["8-Ch Relay x2\nSwitching Module"]:::actuator
        MOSFET_DRV["IRLZ44N MOSFETs\nDirect 5V Gate"]:::actuator
        BUZZ["Buzzer x3\nAlarm"]:::actuator
        PUMP["Water Pump\n12V DC"]:::actuator
        FAN["Exhaust Fan\n12V DC"]:::actuator
    end

    MQ2A --> TINYML_A
    MQ135A --> TINYML_A
    FLAME --> TINYML_A
    VOC --> TINYML_A
    BME280A --> TINYML_A

    NDIR --> TINYML_B
    MQ135B --> TINYML_B
    BME280B --> TINYML_B
    DS18 --> TINYML_B

    TINYML_B -.->|"ESP-NOW\nCCMP Encrypted"| TINYML_A
    TINYML_A ==>|"USB Serial"| AGG

    RTC --> AGG
    AGG --> FUSION
    FUSION --> LOG
    FUSION --> OLED
    FUSION --> GSM
    FUSION --> DASH
    AGG -->|"Ping"| WDT_MON

    FUSION ==>|"USB Serial\nActuator CMD"| RELAY
    RELAY --> BUZZ
    RELAY --> PUMP
    RELAY --> FAN
    MOSFET_DRV -.->|"PWM Drive"| PUMP
    MOSFET_DRV -.->|"PWM Drive"| FAN
    ESTOP -->|"NC Cutoff"| RELAY
    ESTOP -->|"INT0 ISR"| RELAY

    classDef sensor fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#e0e7ff
    classDef ml fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff
    classDef hub fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
    classDef peripheral fill:#1e293b,stroke:#94a3b8,stroke-width:1px,color:#cbd5e1
    classDef comm fill:#713f12,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef safety fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fee2e2
    classDef actuator fill:#78350f,stroke:#f97316,stroke-width:2px,color:#ffedd5
```

---

## 2. Detailed Node Architecture

### 2.1 Tier 1 — Sensor Node A (ESP32 #1) — Indoor Zone & Bridge

This node sits physically in the control room co-located with the Central Hub. It performs local indoor sensing, runs local TinyML classification, receives encrypted telemetry from Node B via ESP-NOW, and forwards both data streams to the RPi over USB Serial.

| Sensor / Interface | Interface | ESP32 Pin(s) | Reads / Purpose |
|--------------------|-----------|-------------|-----------------|
| MQ2/MQ4 ×2 | Analog (ADC1) | GPIO 34, 35 | LPG, Methane, Smoke (ppm) |
| MQ135 | Analog (ADC1) | GPIO 32 | NH₃, CO₂, Benzene (AQI) |
| Flame Sensor | Analog (ADC1) + Digital | GPIO 33 (A), GPIO 14 (D) | IR flame wavelength / Interrupt |
| BME688 VOC | I2C | GPIO 21 (SDA), 22 (SCL) | VOC Index, Indoor Air Quality |
| BME280 | I2C | GPIO 21 (SDA), 22 (SCL) | Temp, Humidity, Pressure (MQ Compensation) |
| Central Hub USB | USB Serial | Micro-USB Port | Telemetry forward & Power source |

> [!NOTE]
> **ADC Pin Selection:** Only ADC1 pins are utilized on the ESP32 for analog sensors. The ESP32's ADC2 channels are disabled when the WiFi radio / ESP-NOW is active. Using ADC1 pins (GPIO 32–39) prevents reading lockups.

**Firmware Responsibilities:**
- Sample all local sensors every **2 seconds**.
- Apply **MQUnifiedsensor logarithmic regression** with dynamic BME280 environmental compensation to calculate Rs/R0 ratios.
- Run a local **TinyML 1D-CNN Supervised Classifier** (TensorFlow Lite for Microcontrollers) to evaluate the last 10 seconds of sensor data. Output classification probabilities for `[NORMAL, LPG_LEAK]`.
- Act as the **ESP-NOW receiver**: listen for encrypted unicast packets from Node B on Core 0. Send hardware MAC-layer ACKs instantly upon receipt.
- Forward all local and remote data packets as JSON streams to the Raspberry Pi over USB Serial.
- Cache remote Node B data in local **ESP32 RTC SRAM (8 KB)** if the USB Serial connection to the RPi is interrupted.

---

### 2.2 Tier 2 — Sensor Node B (ESP32 #2) — Remote Zone (Wireless)

This node monitors a secondary zone (e.g., kitchen, boiler room, or perimeter) and operates wirelessly.

| Sensor / Interface | Interface | ESP32 Pin(s) | Reads |
|--------------------|-----------|-------------|-------|
| NDIR CO2 | UART (Serial2) | GPIO 25 (RX), 26 (TX) | CO₂ concentration (ppm) |
| MQ135 | Analog (ADC1) | GPIO 34 | General air quality |
| BME280 | I2C | GPIO 21 (SDA), 22 (SCL) | Temp, Humidity, Pressure (MQ Compensation) |
| DS18B20 ×2 | 1-Wire | GPIO 5 | High-temp pipe monitoring (up to 125 °C) |

**Firmware Responsibilities:**
- Sample all local sensors every **2 seconds**.
- Remap `Serial2` to GPIO 25 and 26 to interface with the NDIR CO₂ sensor, avoiding conflicts with boot strap and PSRAM pins (GPIO 16/17).
- Apply MQ compensation using BME280. Run the TinyML 1D-CNN Supervised Classifier to output hazard probabilities for `[NORMAL, CO2_RISE, HIGH_TEMP]`.
- Encrypt data using **CCMP** and transmit to Node A via ESP-NOW. Rely on MAC-layer ACK feedback; if sending fails, queue the packet in **ESP32 RTC memory** and enter an exponential backoff loop.
- **Auto-R0 Calibration with Safety Bounds:** Track the 7-day trailing highest resistance (cleanest air). If the calculated R0 drifts by more than **±20%** of the factory baseline R0, reject the calibration, retain the last known safe R0, and flag a `SENSOR_FAULT_DRIFT` status.

---

### 2.3 Tier 3 — Central Hub (Raspberry Pi 4)

The hub aggregates all sensor data, runs a deterministic Dempster-Shafer evidence fusion algorithm, log data, and hosts the dashboard.

```mermaid
graph TD
    subgraph RPi4["Raspberry Pi 4 — Software Stack"]
        direction TB
        USB_RX["USB Serial Receiver\nasyncio / aioserial"]:::input
        PARSER["JSON Stream Parser"]:::process
        DS_FUSION["Dempster-Shafer\nEvidence Fusion Engine"]:::core
        ADAPT_BUF["Adaptive Write Buffer\n30s batch · Instant on alert"]:::process
        LOGGER["SQLite WAL Logger\naiosqlite"]:::storage
        WEB["Flask-SocketIO\nWeb Dashboard"]:::output
        ALERT["Alert Engine\nThreshold Evaluator"]:::core
        GSM_DRV["GSM SIM7600 Driver\nAT Commands"]:::output
        I2C_DRV["I2C Bus Driver"]:::process
        USB_TX["USB Serial Transmitter\nActuator Commands"]:::output
        INT_WDT["System Watchdog\n/dev/watchdog · 15s timeout"]:::safety
    end

    OLED_D["OLED Display\nAddr 0x3C"]:::peripheral
    RTC_D["RTC DS3231\nAddr 0x68"]:::peripheral

    USB_RX --> PARSER
    PARSER --> DS_FUSION
    DS_FUSION -->|"Combined\nBeliefs"| ALERT
    DS_FUSION -->|"All\nTelemetry"| ADAPT_BUF
    ADAPT_BUF --> LOGGER
    DS_FUSION -->|"Live\nUpdate"| WEB
    ALERT -->|"SMS / Voice\nCall"| GSM_DRV
    ALERT -->|"Actuator\nCMD"| USB_TX
    I2C_DRV --> OLED_D
    I2C_DRV --> RTC_D
    PARSER -->|"Heartbeat\nPing"| INT_WDT

    classDef input fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#e0e7ff
    classDef process fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#cbd5e1
    classDef core fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
    classDef storage fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff
    classDef output fill:#713f12,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef safety fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fee2e2
    classDef peripheral fill:#1e293b,stroke:#94a3b8,stroke-width:1px,color:#cbd5e1
```

**Key Peripherals & Port Allocations:**
- **USB Port 1:** Arduino Uno (Serial commands, `/dev/ttyACM0`).
- **USB Port 2:** ESP32 Node A (Telemetry receiver, `/dev/ttyUSB0`).
- **USB Port 3:** GSM SIM7600 (AT commands / Data, `/dev/ttyUSB1`).
- **I2C Bus (SDA/SCL):** OLED Display (0x3C) & RTC DS3231 (0x68) wired in parallel (no multiplexer).
- **Internal Watchdog:** Broadcom CPU `/dev/watchdog` daemon.

---

### 2.4 Tier 4 — Actuator Controller (Arduino Uno)

Dedicated to high-reliability physical safety responses, isolated from the primary Linux hub.

```mermaid
graph TD
    subgraph UNO["Arduino Uno — Actuator Controller"]
        USB_IN["USB Serial from RPi\nCommand Receiver"]:::input
        FSM["Safety Logic FSM\nIDLE · WARNING · EMERGENCY"]:::core
        RELAY_DRV["Relay Control\nGPIO Digital Out"]:::process
        MOSFET_DRV["IRLZ44N Gate Driver\n5V GPIO · 100 Ohm Gate R"]:::process
        ESTOP_ISR["E-Stop ISR\nINT0 · Pin D2"]:::safety
    end

    subgraph POWER_SW["Power Switching Loops"]
        NC_LINE["12V Power Line\nMains Supply"]:::power
        RELAY_VCC["Relay Module VCC\nCoil Power"]:::power
        PUMP_OUT["Water Pump\n12V DC Motor"]:::actuator
        FAN_OUT["Exhaust Fan\n12V DC"]:::actuator
        VALVE_OUT["Gas Solenoid Valve\nNormally Open"]:::actuator
    end

    USB_IN --> FSM
    FSM --> RELAY_DRV
    FSM --> MOSFET_DRV
    ESTOP_ISR ==>|"Software\nState Lock"| FSM

    NC_LINE -->|"Physical Button\nNC Contacts"| RELAY_VCC
    RELAY_DRV --> RELAY_VCC
    RELAY_VCC -->|"Ch 4"| PUMP_OUT
    RELAY_VCC -->|"Ch 5"| FAN_OUT
    RELAY_VCC -->|"Ch 6"| VALVE_OUT

    classDef input fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#e0e7ff
    classDef core fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
    classDef process fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#cbd5e1
    classDef safety fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fee2e2
    classDef power fill:#713f12,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef actuator fill:#78350f,stroke:#f97316,stroke-width:2px,color:#ffedd5
```

> [!IMPORTANT]
> **Hybrid Emergency Stop Design:** The emergency stop button utilizes dual-contact blocks. One normally-closed (NC) block is wired directly in series with the 12V VCC power rail feeding the relay coils. Pressing the button cuts physical power to all relays instantly. The second contact block is wired to the Arduino's INT0 hardware interrupt pin; on trigger, the Arduino locks into an `EMERGENCY_STOP` software state and reports it to the RPi, preventing accidental restart until a manual system reset is performed.

---

## 3. Communication Architecture

| Link | Protocol | Medium | Rationale |
|------|----------|--------|-----------|
| ESP32 Node B → ESP32 Node A | ESP-NOW (CCMP Encrypted) | 2.4 GHz RF | Direct MAC-layer, <15 ms latency, low-power sleep compatible |
| ESP32 Node A → RPi | USB Serial | USB Cable | Plug-and-play, logic-level matched, stable power |
| RPi → Arduino | USB Serial | USB Cable | Safe level-shifted serial, prevents RPi RX damage |
| RPi → GSM SIM7600 | USB Serial | USB Cable (Data Only) | Clean data interface; isolated power prevents USB brownouts |
| RPi → OLED / RTC | I2C | Shared Bus | Standard 400 kHz multi-device bus |
| RPi → CPU Watchdog | Kernel Watchdog Daemon | Internal | Non-blocking kernel security loop |

```mermaid
graph LR
    subgraph REMOTE["Zone B — Remote Area"]
        NODE_B["ESP32 Node B\nSensor + TinyML"]:::tier2
    end

    subgraph CONTROL["Zone A — Control Room"]
        NODE_A["ESP32 Node A\nBridge + Sensor"]:::tier1
        RPI["Raspberry Pi 4\nCentral Hub"]:::tier3
        ARD["Arduino Uno\nActuator FSM"]:::tier4
        GSM_M["GSM SIM7600\nSMS + Voice + Data"]:::comm
    end

    subgraph I2C_DEVICES["I2C Peripherals"]
        OLED_C["OLED Display\n0x3C"]:::peripheral
        RTC_C["RTC DS3231\n0x68"]:::peripheral
    end

    NODE_B ==>|"ESP-NOW · CCMP\n2.4 GHz · <15ms"| NODE_A
    NODE_A ==>|"USB Serial\n/dev/ttyUSB0"| RPI
    RPI ==>|"USB Serial\n/dev/ttyACM0"| ARD
    RPI ==>|"USB Serial\n/dev/ttyUSB1"| GSM_M
    RPI -.->|"I2C · 400 kHz"| OLED_C
    RPI -.->|"I2C · 400 kHz"| RTC_C

    classDef tier1 fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#e0e7ff
    classDef tier2 fill:#134e4a,stroke:#14b8a6,stroke-width:2px,color:#ccfbf1
    classDef tier3 fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff
    classDef tier4 fill:#78350f,stroke:#f97316,stroke-width:2px,color:#ffedd5
    classDef comm fill:#713f12,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef peripheral fill:#1e293b,stroke:#94a3b8,stroke-width:1px,color:#cbd5e1
```

---

## 4. I2C Bus Architecture

All I2C devices share a single physical bus without the need for a multiplexer, as there are no address conflicts.

```mermaid
graph TD
    MASTER["Raspberry Pi 4\nI2C Master\nGPIO 2 SDA · GPIO 3 SCL"]:::master

    MASTER -->|"Channel 0\nAddr 0x3C"| OLED_BUS["OLED SSD1306 Display\n128 x 64 · Status Screen"]:::device
    MASTER -->|"Channel 1\nAddr 0x68"| RTC_BUS["RTC DS3231\nBattery-Backed Clock\nTimestamp Sync"]:::device

    classDef master fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff
    classDef device fill:#1e293b,stroke:#94a3b8,stroke-width:2px,color:#cbd5e1
```

---

## 5. Power Architecture

The power delivery system is isolated into a **two-tier battery backup** via a Schottky diode-OR configuration, ensuring that sensing and alerting stay active during a mains failure.

```mermaid
graph TD
    subgraph PRIMARY["Primary Power Source"]
        MAINS["220V AC Mains\nWall Supply"]:::source
        SMPS["12V 8A SMPS\n96W Power Budget"]:::converter
    end

    subgraph BACKUP["Backup Power Source"]
        BATT["12V SLA / LiPo\nRechargeable Battery"]:::battery
    end

    MAINS --> SMPS
    SMPS --> DIODE["Schottky Diode-OR\nAuto-Failover"]:::junction
    BATT --> DIODE

    DIODE ==> RAIL["12V Main Distribution Rail"]:::rail

    RAIL -->|"Direct\nMains-Only Path"| ACT12["12V Actuators\nPump · Fan"]:::load_high
    RAIL -->|"Buck LM2596 no.1\nStep-Down"| BUCK1["5V at 3A"]:::converter
    RAIL -->|"Buck LM2596 no.2\nStep-Down"| BUCK2["5V at 3A"]:::converter
    RAIL -->|"Buck LM2596 no.3\nStep-Down"| BUCK3["5V at 3A"]:::converter
    RAIL -->|"Direct\n12V"| RELAYCOIL["Relay Module Coils\n12V Driven"]:::load_low

    BUCK1 --> RPI_PWR["Raspberry Pi 4\n5V at 3A"]:::device
    BUCK1 --> ESP1_PWR["ESP32 no.1\n3.3V via onboard LDO"]:::device
    BUCK2 --> GSM_PWR["GSM SIM7600\n5V at 3A Dedicated"]:::device
    BUCK3 --> SENSOR_PWR["MQ Sensor Heaters\nAnalog Sensors 5V"]:::device
    BUCK3 --> ESP2_PWR["ESP32 no.2\n3.3V via onboard LDO"]:::device

    classDef source fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#e0e7ff
    classDef battery fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
    classDef converter fill:#713f12,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef junction fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff
    classDef rail fill:#7f1d1d,stroke:#f87171,stroke-width:3px,color:#fee2e2
    classDef load_high fill:#78350f,stroke:#f97316,stroke-width:2px,color:#ffedd5
    classDef load_low fill:#1e293b,stroke:#94a3b8,stroke-width:1px,color:#cbd5e1
    classDef device fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#cbd5e1
```

*\*Note: High-current actuators (mini water pump, exhaust fan) are only connected to the SMPS path of the 12V rail. During battery operation, only low-current warning buzzers and GSM alerting remain functional to preserve battery life.*

---

## 6. Software Architecture

### 6.1 Software Stack Summary
*   **Microcontrollers:** PlatformIO / Arduino IDE using the **Arduino Core for ESP32/Uno**. High-level FreeRTOS tasks on the ESP32 pin radio interrupts to Core 0 and ADC calculations to Core 1.
*   **Central Hub:** **Python 3.11+** running within a local virtual environment (`venv`). Managed as a **systemd service** for automatic start on boot.
*   **Database:** **SQLite 3** using `aiosqlite` for asynchronous file writes. Database is configured to run in **WAL (Write-Ahead Logging)** mode with `synchronous=NORMAL` to prevent micro-SD card wear.
*   **Adaptive SQLite Logging:** Telemetry is accumulated in RAM and committed in 30-second batches. If a node transitions to a `WARNING` or `CRITICAL` state, the buffer is instantly flushed, and real-time logging is engaged.

### 6.2 Gateway Fusion Engine
The Raspberry Pi utilizes a python-based **Dempster-Shafer Evidence Theory** engine to combine independent hazard probabilities from Node A and Node B:
*   Treats edge classifier outputs as independent belief masses.
*   Fuses inputs deterministically without needing a complex trained model on the hub.
*   If Node A reports `LPG_LEAK` with 95% confidence, but Node B and the BME280 report nominal air parameters, the joint belief is adjusted downward, preventing false triggers.

---

## 7. Hardware Watchdog Subsystem

Instead of an external TPL5010 watchdog IC, the system uses the Raspberry Pi's **internal BCM2835 hardware watchdog**.
*   The python gateway application periodically writes to `/dev/watchdog`.
*   If the Python process locks up, the systemd service fails, or the Linux kernel panics, the write halts.
*   The Broadcom processor automatically triggers a hardware-level reboot within 15 seconds.

---

## 8. Alert & Response Protocol

| Level | Condition | Response Action |
|-------|-----------|-----------------|
| **NORMAL** | All fused hazard probabilities < 50% | Update OLED, log telemetry to SQLite in 30s batches, update dashboard. |
| **WARNING** | Fused hazard probability 50–89% | LED warning lights turn Amber, localized buzzers sound intermittent chirps, send Warning SMS via GSM. |
| **CRITICAL** | Fused hazard probability ≥ 90% OR Flame detected | Exhaust fan activated (ON), water pump activated (ON if flame), alarm sirens sound continuously, gas shutoff valve triggered (OFF), send Emergency SMS and initiate GSM voice call. |

### Sensor Thresholds (Initial Baselines)
*   **MQ2 (LPG):** Warning > 200 ppm | Critical > 500 ppm
*   **MQ4 (Methane):** Warning > 1000 ppm | Critical > 5000 ppm
*   **NDIR CO2:** Warning > 1000 ppm | Critical > 2000 ppm
*   **DS18B20 (Pipe Temp):** Warning > 80 °C | Critical > 100 °C
*   **Flame Sensor:** Immediate Critical trigger on IR detection.

---

## 9. Physical Deployment Diagram

```mermaid
graph LR
    subgraph ZA["Zone A — Indoor / Enclosed Room"]
        ESPA["ESP32 Node A\n+ MQ2 · MQ135 · BME280\n+ Flame · BME688\n+ Local Buzzer"]:::tier1
    end

    subgraph ZB["Zone B — Kitchen / Boiler Room"]
        ESPB["ESP32 Node B\n+ NDIR CO2 · MQ135\n+ BME280 · DS18B20 x2"]:::tier2
    end

    subgraph CR["Control Room — Main Panel"]
        CENTRAL["RPi 4 Central Hub\n+ OLED + GSM + SQLite\n+ Flask Web Dashboard"]:::tier3
        ACT["Arduino Actuator\n+ 8-Ch Relay x2\n+ Emergency Stop"]:::tier4
    end

    subgraph OUTPUTS["Actuator Outputs — Field Devices"]
        EXFAN["Exhaust Fan\nCeiling / Wall Mount"]:::actuator
        WPUMP["Water Pump\nFire Suppression Line"]:::actuator
        SIREN["Alarm Sirens\nZone A + B + Control"]:::actuator
        GASV["Gas Solenoid\nShutoff Valve"]:::actuator
    end

    ESPB ==>|"ESP-NOW\nWireless ~15m"| ESPA
    ESPA ==>|"USB Serial\nJSON Telemetry"| CENTRAL
    CENTRAL ==>|"USB Serial\nActuator CMD"| ACT
    ACT --> EXFAN
    ACT --> WPUMP
    ACT --> SIREN
    ACT --> GASV

    classDef tier1 fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#e0e7ff
    classDef tier2 fill:#134e4a,stroke:#14b8a6,stroke-width:2px,color:#ccfbf1
    classDef tier3 fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff
    classDef tier4 fill:#78350f,stroke:#f97316,stroke-width:2px,color:#ffedd5
    classDef actuator fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fee2e2
```

---

## 10. Connector & Wiring Plan

| Connection | Cable Type | Wire Gauge | Note |
|------------|------------|------------|------|
| Sensors → ESP32 | JST-XH 2.54 mm | 26 AWG | Soldered to perfboard |
| Actuators → Relays | Screw Terminals | 18 AWG | High-current lines (Pump/Fan) |
| MOSFET Gate → Arduino | Pin Header | 24 AWG | Includes 100–220 Ω series resistor |
| SMPS → Buck Converters | Screw Terminals | 16 AWG | 12V Main distribution rail |
| RPi Peripherals | USB Cables | Standard | Connects ESP32 #1, Arduino, and GSM |

---

## 11. Bill of Materials

| Component | Qty | Role | Rationale |
|-----------|-----|------|-----------|
| ESP32 Dev Board | 2 | Node A, Node B | Dual-core MCUs for sensing + TinyML |
| Raspberry Pi 4 | 1 | Central Hub | Data aggregator & Dashboard host |
| Arduino Uno | 1 | Actuator Controller | High-reliability safety FSM |
| GSM SIM7600 | 1 | Central Hub | Out-of-band SMS & Voice Call alerts |
| 8-Ch Relay Module | 2 | Actuators | Isolates 12V pump/fan/valve switching |
| IRLZ44N MOSFET | 3 | Actuators | Direct 5V logic-level gate PWM drive |
| BME280 | 2 | Environment | Replaces DHT22; provides temp, humidity, pressure |
| NDIR CO2 Sensor | 1 | Zone B Sensor | Accurate CO₂ ppm measurement |
| MQ2/MQ4 | 2 | Zone A Sensor | Combustible gas detection |
| MQ135 | 2 | Zone A, Zone B | Air quality indexes |
| Flame Sensor | 1 | Zone A Sensor | Infrared fire detector |
| DS18B20 | 2 | Zone B Sensor | High-temperature pipe monitoring |
| RTC DS3231 | 1 | Central Hub | I2C timekeeper backup |
| OLED Display | 1 | Central Hub | I2C status screen |
| 12V 8A SMPS | 1 | Power Supply | 96W main power budget |
| 12V SLA Battery | 1 | Power Backup | Diode-OR emergency battery backup |
| Buck Converter | 3 | Power Supply | Three LM2596 step-down modules |
| Resistor Kit | 1 | Passives | Pull-ups, current limiting, dividers |
| Emergency Stop | 1 | Safety | Physical NC dual-contact button |

---

## 12. AI/ML Pipeline Architecture

*   **Edge Unit Anomaly Classifier (ESP32):** Run a **Supervised 1D-CNN Classifier** on raw analog timeseries tensors (10s sliding window). Classifies features into `[NORMAL, LPG_LEAK]` (Node A) or `[NORMAL, CO2_RISE, HIGH_TEMP]` (Node B).
*   **Central Hub Evidence Fusion (RPi):** Combines the probability vectors using rule-based **Dempster-Shafer Evidence Theory** to compute a final, unified hazard confidence score.

```mermaid
graph TD
    subgraph EDGE_A["Edge Inference — ESP32 Node A"]
        RAW_A["Raw Sensor Stream\nMQ2 · MQ135 · Flame\nBME688 · BME280"]:::sensor
        WIN_A["10s Sliding Window\nTimeseries Tensor\n5 features x 5 samples"]:::process
        CNN_A["TinyML 1D-CNN\nTFLite Micro Runtime"]:::ml
        PROB_A["Probability Vector\nP NORMAL · P LPG_LEAK"]:::output
    end

    subgraph EDGE_B["Edge Inference — ESP32 Node B"]
        RAW_B["Raw Sensor Stream\nNDIR CO2 · MQ135\nBME280 · DS18B20"]:::sensor
        WIN_B["10s Sliding Window\nTimeseries Tensor\n4 features x 5 samples"]:::process
        CNN_B["TinyML 1D-CNN\nTFLite Micro Runtime"]:::ml
        PROB_B["Probability Vector\nP NORMAL · P CO2_RISE\nP HIGH_TEMP"]:::output
    end

    subgraph HUB_ML["Central Fusion — Raspberry Pi 4"]
        DS_ENGINE["Dempster-Shafer\nEvidence Fusion Engine\nDeterministic Combination"]:::core
        HAZARD["Unified Hazard\nConfidence Score\n0 to 100 pct"]:::core
        DECISION["Alert Level Decision\nNORMAL · WARNING · CRITICAL"]:::decision
    end

    RAW_A --> WIN_A --> CNN_A --> PROB_A
    RAW_B --> WIN_B --> CNN_B --> PROB_B
    PROB_A ==>|"USB Serial\nvia Node A Bridge"| DS_ENGINE
    PROB_B ==>|"ESP-NOW then\nUSB Serial"| DS_ENGINE
    DS_ENGINE --> HAZARD --> DECISION

    classDef sensor fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#e0e7ff
    classDef process fill:#1e293b,stroke:#64748b,stroke-width:1px,color:#cbd5e1
    classDef ml fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff
    classDef output fill:#713f12,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef core fill:#064e3b,stroke:#34d399,stroke-width:2px,color:#d1fae5
    classDef decision fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fee2e2
```

---

## 13. Development Phases

1.  **Phase 1 (Week 1–2): Sensor Integration & Calibration.** Set up ESP32 Nodes with BME280 compensation. Run a continuous logging script on Node A to collect raw baseline data (Hybrid A+B+D data collection starts).
2.  **Phase 2 (Week 2–3): Node-to-Hub USB Serial Setup.** Establish serial JSON transfer between ESP32 Node A and RPi using Python `asyncio`. Configure local SQLite with WAL mode.
3.  **Phase 3 (Week 3–4): Actuator FSM & Safety Loop.** Solder Arduino Uno relay shield and IRLZ44N gate drivers. Connect Emergency Stop in hybrid layout. Verify logic FSM.
4.  **Phase 4 (Week 4–5): Wireless Backhaul & Watchdog.** Connect Node B via ESP-NOW with CCMP encryption. Enable the RPi's internal watchdog daemon.
5.  **Phase 5 (Week 5–6): ML Edge Training & Deployment.** Perform controlled gas sprays (Week 5), compile the 1D-CNN supervised models using Edge Impulse, and deploy via TensorFlow Lite for Microcontrollers.
6.  **Phase 6 (Week 6–7): Dashboard & GSM Alerting.** Build the Flask-SocketIO web interface and integrate the SIM7600 USB AT driver. Test adaptive logging behavior.
7.  **Phase 7 (Week 7–8): Integration & Fault Injection.** Validate the entire mesh under forced failures (disconnecting nodes, sensor blockages).

```mermaid
graph LR
    P1["Phase 1\nWeek 1-2\nSensor Integration\nand Calibration"]:::hw
    P2["Phase 2\nWeek 2-3\nUSB Serial Setup\nJSON + SQLite WAL"]:::comm
    P3["Phase 3\nWeek 3-4\nActuator FSM\nRelay + E-Stop"]:::hw
    P4["Phase 4\nWeek 4-5\nESP-NOW Wireless\nWatchdog Setup"]:::comm
    P5["Phase 5\nWeek 5-6\nML Training\n1D-CNN Deploy"]:::ml
    P6["Phase 6\nWeek 6-7\nDashboard\nGSM Alerting"]:::sw
    P7["Phase 7\nWeek 7-8\nIntegration\nFault Injection"]:::test

    P1 ==> P2 ==> P3 ==> P4 ==> P5 ==> P6 ==> P7

    classDef hw fill:#1e3a5f,stroke:#3b82f6,stroke-width:2px,color:#e0e7ff
    classDef comm fill:#134e4a,stroke:#14b8a6,stroke-width:2px,color:#ccfbf1
    classDef ml fill:#312e81,stroke:#818cf8,stroke-width:2px,color:#e0e7ff
    classDef sw fill:#713f12,stroke:#fbbf24,stroke-width:2px,color:#fef3c7
    classDef test fill:#7f1d1d,stroke:#f87171,stroke-width:2px,color:#fee2e2
```

---

## 14. Functional Safety Integration

While not seeking certification, the design implements safety structures corresponding to regulatory intent:
*   **EN 50402 (Fault Tolerance):** Addressed by dividing sensing (ESP32) and actuation (Arduino FSM). If the Pi crashes, the Arduino maintains safe logic and the emergency stop is hardwired.
*   **IEC 61508 SIL 2 (Redundancy):** Partially addressed by edge-node local buzzer fallbacks and isolated USB power lines.
*   **NFPA 72 (False Alarm Suppression):** Addressed by Dempster-Shafer fusion rejecting single-sensor transients.

---

## Revision History

| Version | Date | Summary of Changes |
|---------|------|---------------------|
| 1.0 | — | Initial draft with IRF540 MOSFETs, LM358 gate drivers, default SQLite. |
| 2.0 | May 2026 | Swapped to IRLZ44N, SQLite WAL mode, external TPL5010 watchdog, ESP-NOW CCMP encryption. |
| **3.0** | **May 2026** | Reduced to 2 ESP32s (Node A acting as bridge); dropped DHT22 (retained BME280 only); connected all RPi serial lines via USB; reallocated buck converters for Pi/GSM/Sensors; dropped SVM on gateway for pure Dempster-Shafer fusion; swapped to RPi internal watchdog; changed TinyML to supervised 1D-CNN; added safety bounds for Auto-R0 calibration; added adaptive database flush strategy. |
