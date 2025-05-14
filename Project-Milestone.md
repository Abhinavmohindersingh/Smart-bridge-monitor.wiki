# Intelligent Bridge Monitoring System

## 1. Project Overview / Scenario

### 1.1 Project Description

The project aims to develop an intelligent bridge monitoring system for suspension bridges spanning wide gaps, such as those over valleys or rivers. A mobile node, mounted on an RC car and equipped with sensors, collects data on:

- **Bridge vibrations**
- **Sag distance** from the bridge deck to the riverbed or ground

This information is critical as increased sag or water level may indicate structural risks.

**System Overview:**
- An **ultrasonic sensor node** is mounted at the center-bottom of the bridge.
- Two **vibration sensors (accelerometers)** are placed at the anchor points.
- A **Thingy:52 mobile node** on an RC car collects sensor data and transmits it via **MQTT** to an **ESP32-C3 base station**.
- The base station performs **data fusion** and **risk assessment**.
- A **servo-controlled boom gate** restricts or allows access based on safety evaluation.
- A **web-based dashboard** provides real-time visualization.

![Project Idea](#)  
*[Diagrams/idea.png]*

---

### 1.2 Deliverables and Key Performance Indicators (KPIs)

| Deliverable                                 | KPI                                      |
|--------------------------------------------|------------------------------------------|
| Functional prototype of the monitoring system | System uptime > 90%                     |
| Accurate measurement of bridge vibration and sag | Sensor accuracy < 5% error          |
| Reliable wireless communication between nodes | Packet loss < 5%                      |
| Effective control of the boom gate           | Response time < 3 seconds               |
| User-friendly web dashboard                  | Dashboard update rate < 5 seconds       |

---

### 1.3 System Overview

#### Hardware Architecture

- **Sensors:**
  - *Accelerometer (LSM6DSL)*: Measures x, y, z-axis vibrations at anchor points.
  - *Ultrasonic Sensor (HC-SR04)*: Measures sag distance at the bridge center.

- **Actuator:**
  - *Servo Motor*: Boom gate that controls access based on safety.

- **Wireless Nodes:**
  - *Thingy:52 (Mobile Node)*: Mounted on RC car, collects sensor data.
  - *ESP32-C3 DevKit (Base Node)*: Performs processing and dashboard communication.

- **Web Server & Dashboard:**
  - Wi-Fi-enabled, displays:
    - Vibration trends
    - Sag distance
    - Boom gate status

#### Software Implementation

- **ESP32-C3 DevKit (Base Node):**
  - Receives MQTT packets from mobile node.
  - Fuses sag + vibration data.
  - Applies threshold or ML-based safety evaluation.
  - Sends decisions to:
    - Servo boom gate (via GPIO)
    - Web dashboard (via HTTP POST)

- **Thingy:52 (Mobile Node):**
  - Collects distance and vibration readings.
  - Formats timestamped data packets.
  - Transmits data when near base node.

- **Ultrasonic Node:**
  - Measures sag every 1s.
  - Advertises via Bluetooth/custom protocol.

- **Vibration Sensors:**
  - Continuously compute vibration magnitude.
  - Package timestamped data for collection.

- **Servo Motor:**
  - Opens/closes boom gate based on commands.

- **Web Dashboard (Node-RED / Flask):**
  - Real-time and historical data
  - Visual indicators for:
    - Sag level
    - Vibration intensity
    - Access status

---

### 1.4 Sensor Integration

- **Accelerometer**: Measures bridge vibrations (x, y, z).
- **Ultrasonic Sensor**: Measures vertical distance from deck to ground/river.

---

### 1.5 Wireless Network Communication

- **Protocol**: MQTT
- **Topology**: Star (base node as central hub)
- **Message Format**: JSON

```json
{
  "sensor_id": "sensor1",
  "timestamp": "2025-05-14T17:48:00",
  "vibration_x": 0.3,
  "vibration_y": 0.2,
  "vibration_z": 0.4,
  "sag_distance": 5.2
}
