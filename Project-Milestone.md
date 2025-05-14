# Intelligent Bridge Monitoring System

## 1. Project Overview / Scenario

### 1.1 Project Description

The project aims to develop an intelligent bridge monitoring system for suspension bridges that span wide gaps, such as those over valleys or rivers. A mobile node, mounted on an RC car and equipped with sensors, collects data on bridge vibrations and the distance from the bridge sag to the riverbed or the ground—an important metric, as rising water levels can pose structural risks. An ultrasonic sensor node is mounted at the center-bottom of the bridge, while two vibration sensors are placed at the anchor point . The mobile node employed on the RC car collects data from these sensors and wirelessly transmits it to a base station using the MQTT protocol. At the base station, data fusion of data from the ultrasonic node and vibration takes place, data is processed to assess the safety of the bridge. Based on this assessment, a servo-controlled boom gate either allows or restricts access. A web-based dashboard provides real-time visualisation of the bridge’s condition. Figure below illustrates the project idea in form of the diagram.

![Project Idea](https://raw.githubusercontent.com/Abhinavmohindersingh/Atlas-Grey/main/Diagrams/Idea.png)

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
  - Decision controls the boom gate handled by servo motor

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


Block Diagram for each Node is displayed below:
![BlockDiagram](https://raw.githubusercontent.com/Abhinavmohindersingh/Atlas-Grey/main/Diagrams/Nodesblockdiagram.png)
---

### 1.4 Sensor Integration

- **Accelerometer**: Measures bridge vibrations (x, y, z).
- **Ultrasonic Sensor**: Measures vertical distance from deck to ground/river.

---

### 1.5 Wireless Network Communication

- **Protocol**: Bluetooth Low Energy (BLE) communication using GATT (Generic Attribute Profile) in a server-client architecture
- **Topology**: Star (base node as central hub)
- **Message Format**: JSON

![BlockDiagram](https://raw.githubusercontent.com/Abhinavmohindersingh/Atlas-Grey/main/Diagrams/Communicationtopology.png)

