# Intelligent Bridge Monitoring System

## 1. Project Overview / Scenario

### 1.1 Project Description

The project aims to develop an intelligent bridge monitoring system for suspension bridges that span wide gaps, such as those over valleys or rivers. A mobile node, mounted on an RC car and equipped with sensors, collects data on bridge vibrations and the distance from the bridge sag to the riverbed or the ground—an important metric, as rising water levels can pose structural risks. An ultrasonic sensor node is mounted at the center-bottom of the bridge, while two vibration sensors are placed at the anchor point. The mobile node employed on the RC car collects data from these sensors and wirelessly transmits it to a base station using the MQTT protocol. At the base station, data fusion of data from the ultrasonic node and vibration takes place, data is processed to assess the safety of the bridge. Based on this assessment, a servo-controlled boom gate either allows or restricts access. A web-based dashboard provides real-time visualisation of the bridge's condition. Figure below illustrates the project idea in form of the diagram.

![Project Idea](https://raw.githubusercontent.com/Abhinavmohindersingh/Atlas-Grey/main/Diagrams/Idea.png)

### 1.2 System Architecture Pyramid

The system follows a hierarchical architecture depicted in the pyramid below:

```
                        ▲
                       / \
                      /   \
                     /     \
                    /       \
                   /         \
                  /           \
                 /    Data     \
                / Visualization \
               /     Layer       \
              /-------------------\
             /                     \
            /    Processing &       \
           /    Decision Layer       \
          /---------------------------\
         /                             \
        /       Communication Layer     \
       /---------------------------------\
      /                                   \
     /          Data Collection Layer      \
    /---------------------------------------\
```

**Layer Description:**
1. **Data Collection Layer**: Sensors (accelerometer and ultrasonic) form the foundation, gathering raw data about bridge conditions.
2. **Communication Layer**: MQTT protocol and BLE handle transmitting sensor data to the base station.
3. **Processing & Decision Layer**: Data fusion algorithms determine bridge safety status and control the boom gate.
4. **Data Visualization Layer**: Grafana dashboard presents processed data in an intuitive interface for monitoring and assessment.

---

### 1.3 Deliverables and Key Performance Indicators (KPIs)

| Deliverable | Description | KPI | Measurement Method | Success Criteria |
|-------------|-------------|-----|-------------------|------------------|
| Functional Monitoring System | Complete end-to-end system that collects, processes, and visualizes bridge health data | System uptime > 90% | Continuous monitoring of system availability during testing period | System remains operational for at least 90% of the 2-week testing period |
| Accurate Measurement System | Precise measurements of bridge vibration parameters and sag distance | Sensor accuracy < 5% error | Comparison with calibrated reference instruments | Measurements within 5% of reference values across multiple test scenarios |
| Wireless Communication Network | Reliable data transmission between mobile node, sensors, and base station | Packet loss < 5% | Analysis of sent vs. received packet counts | Successfully transmit over 95% of data packets during operation |
| Boom Gate Control Mechanism | Access control system that responds to safety assessments | Response time < 3 seconds | Timing from safety alert to gate position change | Gate consistently changes position within 3 seconds of safety status change |
| Web Dashboard | User interface displaying real-time bridge status and historical data | Dashboard update rate < 5 seconds | Measurement of time between data changes and UI updates | Dashboard consistently reflects new data within 5 seconds |
| System Documentation | Comprehensive technical documentation including setup guides, API references, and maintenance procedures | Documentation completeness score > 85% | Evaluation against documentation checklist | Documentation covers at least 85% of system functionality and operations |
| Test Results | Validation of system performance under various conditions | Test coverage > 90% | Analysis of test scenarios vs. requirements | Tests validate at least 90% of system requirements |

---

### 1.4 System Overview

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

- **Web Dashboard (Grafana):**
  - Real-time and historical data
  - Visual indicators for:
    - Sag level
    - Vibration intensity
    - Access status


Block Diagram for each Node is displayed below:
![BlockDiagram](https://raw.githubusercontent.com/Abhinavmohindersingh/Atlas-Grey/main/Diagrams/Nodesblockdiagram.png)
---

### 1.5 Sensor Integration

- **Accelerometer**: Measures bridge vibrations (x, y, z).
- **Ultrasonic Sensor**: Measures vertical distance from deck to ground/river.

---

### 1.6 Wireless Network Communication

- **Protocol**: Bluetooth Low Energy (BLE) communication using GATT (Generic Attribute Profile) in a server-client architecture
- **Topology**: Star (base node as central hub)
- **Message Format**: JSON

![BlockDiagram](https://raw.githubusercontent.com/Abhinavmohindersingh/Atlas-Grey/main/Diagrams/Communicationtopology.png)

### 1.7 Message Protocol Diagram

The system uses a structured messaging protocol for communication between components. The diagram below illustrates the message flow and format:

```
┌─────────────┐                 ┌─────────────┐                 ┌─────────────┐
│             │   1. Request    │             │   3. Request    │             │
│ Mobile Node │ ─────────────→  │ Sensor Node │ ─────────────→  │ Sensor      │
│ (Thingy:52) │                 │ Controller  │                 │ (LSM6DSL/   │
│             │ ←───────────────│             │ ←─────────────  │  HC-SR04)   │
│             │   2. Response   │             │   4. Response   │             │
└─────────────┘                 └─────────────┘                 └─────────────┘
      │                                                               
      │ 5. MQTT Publish                                               
      ▼                                                               
┌─────────────┐                 ┌─────────────┐                 ┌─────────────┐
│             │  6. Process &   │             │   8. Update     │             │
│ Base Node   │ ─────────────→  │ Safety      │ ─────────────→  │  Dashboard  │
│ (ESP32-C3)  │     Analyze     │ Controller  │                 │  (Grafana)  │
│             │                 │             │                 │             │
└─────────────┘                 └─────────────┘                 └─────────────┘
                                      │                               
                                      │ 7. Control Signal              
                                      ▼                               
                                ┌─────────────┐                        
                                │             │                        
                                │ Boom Gate   │                        
                                │ (Servo)     │                        
                                │             │                        
                                └─────────────┘                        
```

**Message Format Structure:**

```json
{
  "node_id": "string",
  "timestamp": "ISO8601_string",
  "message_type": "data|control|alert",
  "payload": {
    "sensor_type": "accelerometer|ultrasonic",
    "readings": {
      "x": "float",
      "y": "float",
      "z": "float",
      "distance": "float"
    },
    "battery": "float",
    "status": "normal|warning|critical"
  },
  "checksum": "string"
}
```

### 1.8 Algorithm Schemas

#### Bridge Safety Evaluation Algorithm

```
START
  INITIALIZE thresholds (max_vibration, min_sag_distance)
  
  WHILE system_active DO
    COLLECT vibration_data FROM accelerometer
    COLLECT sag_data FROM ultrasonic
    
    IF connection_lost THEN
      SET bridge_status = "UNKNOWN"
      SET gate_status = "CLOSED"
    ELSE
      // Calculate RMS vibration magnitude
      vibration_magnitude = SQRT(x² + y² + z²)
      
      // Apply moving average filter to smooth data
      filtered_vibration = moving_average(vibration_magnitude, window_size=10)
      filtered_sag = moving_average(sag_data, window_size=5)
      
      // Weight and combine parameters
      safety_score = (0.7 * normalized(filtered_vibration)) + 
                     (0.3 * normalized(MAX_SAG - filtered_sag))
      
      IF safety_score > high_threshold THEN
        SET bridge_status = "DANGER"
        SET gate_status = "CLOSED"
        TRIGGER alert_system
      ELSE IF safety_score > warning_threshold THEN
        SET bridge_status = "WARNING"
        SET gate_status = "RESTRICTED"
      ELSE
        SET bridge_status = "SAFE"
        SET gate_status = "OPEN"
      END IF
    END IF
    
    UPDATE dashboard WITH bridge_status, gate_status
    CONTROL boom_gate WITH gate_status
    
    WAIT sampling_interval
  END WHILE
END
```

#### Data Fusion Algorithm

```
START
  INITIALIZE sensor_weights, time_window
  
  FUNCTION fuse_data(vibration_data, sag_data):
    // Validate timestamp alignment
    IF abs(vibration_data.timestamp - sag_data.timestamp) > max_time_diff THEN
      APPLY timestamp_alignment(vibration_data, sag_data)
    END IF
    
    // Normalize data to common scale
    norm_vibration = normalize(vibration_data)
    norm_sag = normalize(sag_data)
    
    // Apply Kalman filter to reduce noise
    filtered_vibration = kalman_filter(norm_vibration)
    filtered_sag = kalman_filter(norm_sag)
    
    // Calculate confidence based on sensor reliability
    vibration_confidence = calculate_confidence(filtered_vibration)
    sag_confidence = calculate_confidence(filtered_sag)
    
    // Weighted fusion based on confidence
    fused_data = {
      "timestamp": max(vibration_data.timestamp, sag_data.timestamp),
      "vibration": filtered_vibration * vibration_confidence,
      "sag": filtered_sag * sag_confidence,
      "confidence": (vibration_confidence + sag_confidence) / 2
    }
    
    RETURN fused_data
  END FUNCTION
  
  WHILE system_active DO
    vibration_batch = collect_vibration_data(time_window)
    sag_batch = collect_sag_data(time_window)
    
    fused_result = fuse_data(vibration_batch, sag_batch)
    publish_to_evaluator(fused_result)
    
    WAIT fusion_interval
  END WHILE
END
```

## 2. Grafana Dashboard Design

The Grafana dashboard serves as the primary visual interface for the bridge monitoring system, providing real-time data visualization and historical analysis capabilities. The dashboard is designed to be intuitive, informative, and actionable for operators monitoring bridge conditions.

### 2.1 Dashboard Layout and Components

The dashboard consists of the following panels and visualizations:

1. **Bridge Status Overview**
   * Visual indicator showing current bridge safety status (Safe, Warning, Danger)
   * Boom gate status indicator (Open, Restricted, Closed)
   * System uptime counter and last data update timestamp

2. **Vibration Monitoring**
   * Real-time graph showing X, Y, Z axis vibration measurements
   * Vibration magnitude trend over time (1h, 6h, 24h selectable timeframes)
   * Heatmap visualization of vibration intensity across monitoring duration
   * Threshold indicators for warning and danger levels

3. **Sag Distance Monitoring**
   * Current sag distance gauge with color-coded regions
   * Trend line showing sag distance changes over time
   * Correlation panel showing relationship between sag and vibration
   * Water level indicator (if applicable)

4. **System Health**
   * Node status indicators (Mobile Node, Base Station, Sensors)
   * Battery levels for wireless components
   * Signal strength visualization
   * Packet loss rate graph

5. **Alert History**
   * Table showing recent alerts, their severity, and resolution status
   * Timeline visualization of system status changes
   * Alert frequency analysis

6. **Data Analytics**
   * Statistical summary of vibration patterns
   * Anomaly detection visualization
   * Daily/weekly trend comparison

### 2.2 Dashboard Features

* **Responsive Design**: Optimized for desktop and mobile viewing
* **Real-time Updates**: < 5-second refresh rate for critical metrics
* **Interactive Elements**: Drill-down capabilities for detailed analysis
* **Alerting Integration**: Visual and email notifications for critical conditions
* **Export Capabilities**: Data export in CSV/JSON for offline analysis
* **User Authentication**: Role-based access control for different user types
* **Dark/Light Mode**: Visual preference options for different environments

### 2.3 Data Sources and Integration

* **InfluxDB**: Time-series database storing all sensor readings
* **MQTT Broker**: Direct connection for real-time data streaming
* **Alert Manager**: Integration with Grafana's alert management system
* **MySQL Database**: Historical data storage for long-term analysis

### 2.4 Dashboard Implementation Plan

1. Basic dashboard setup with InfluxDB data source connection
2. Implementation of core visualization panels (vibration, sag, status)
3. Addition of system health monitoring components
4. Integration of alerting system
5. Development of advanced analytics panels
6. User testing and refinement
7. Documentation and deployment

## 3. Team Member Roles and Justifications

### Team Member 1: Hardware Integration & Mobile Node Specialist
- **Responsibilities:**
  - Setup and program the mobile node (Thingy:52)
  - Interface LSM6DSL accelerometer and HC-SR04 ultrasonic sensor
  - Calibrate sensors and develop firmware
  - Assist with wireless testing
  - Design sensor mounting solutions for bridge installation
  - Develop low-power optimization strategies for mobile node
  - Create sensor data pre-processing algorithms
- **Justification:**  
  "My focus will be on ensuring the reliable collection of raw sensor data from the bridge. I will concentrate on the intricacies of the Thingy:52, sensor interfacing, and the mobile data gathering aspect, which is critical for providing the foundational data for the system. My experience with embedded systems and sensor calibration makes me well-suited to handle the hardware integration challenges of this project. I'll ensure that all sensors are properly calibrated and that the mobile node can efficiently collect and transmit data while operating within power constraints. Additionally, I'll develop and implement noise reduction techniques to improve data quality before transmission, enhancing the overall system reliability."

---

### Team Member 2: Base Station & System Logic Lead
- **Responsibilities:**
  - Program ESP32-C3 base node
  - Receive and fuse data using MQTT
  - Develop safety evaluation algorithm
  - Control the boom gate via servo motor
  - Implement error handling and system recovery procedures
  - Design and implement data fusion algorithms
  - Create system diagnostics and self-monitoring capabilities
- **Justification:**  
  "I will take the lead on the central processing unit of our system. My efforts will be directed towards creating reliable data reception, implementing the core decision-making logic for bridge safety, and ensuring the boom gate responds accurately and promptly to the system's assessment. With my background in signal processing and control systems, I can develop robust algorithms that can handle noise, sensor failures, and edge cases while maintaining system reliability. I'll focus on creating a bridge safety evaluation system that minimizes false positives while ensuring critical safety issues are never missed. My implementation will include comprehensive logging and diagnostic capabilities to facilitate troubleshooting and future improvements to the system logic."

---

### Team Member 3: Wireless Communication & Dashboard Developer
- **Responsibilities:**
  - Establish MQTT communication
  - Format and transmit JSON packets
  - Design and implement Grafana dashboard
  - Create data visualization components
  - Implement alert notification system
  - Develop user authentication and access control
  - Create system documentation and user guides
- **Justification:**  
  "My primary contribution will be to ensure seamless data flow from the bridge to the end-user. I will focus on robust wireless communication and creating an intuitive, real-time Grafana dashboard that clearly visualizes the bridge's condition and the system's status, making the information accessible and actionable. With my expertise in data visualization and UI/UX design, I'll create a dashboard that presents complex data in an easily understandable format, allowing for quick decision-making by operators. I'll implement responsive design principles to ensure the dashboard is usable on various devices, from desktop monitors to tablets and smartphones. Additionally, I'll develop a comprehensive alerting system that can notify relevant personnel through multiple channels when potential issues are detected."

## 4. Gantt Chart: Project Timeline (2 Weeks)

| Task ID | Task Name                                  | Assignee      | Week 1 (D1–D7)     | Week 2 (D8–D14)    | Dependencies  |
|---------|--------------------------------------------|---------------|--------------------|--------------------|----------------|
| T1.1    | Hardware Acquisition & Setup               | All           | ████████           |                    | -              |
| T1.2    | Thingy:52 Sensor Integration (LSM6DSL)     | Member 1      | █████████          |                    | T1.1           |
| T1.3    | Ultrasonic Sensor Integration (HC-SR04)    | Member 1      | █████████          |                    | T1.1           |
| T1.4    | ESP32 Base Node Setup                      | Member 2      | ██████             |                    | T1.1           |
| T1.5    | Wireless Communication (MQTT)              | Member 3      | ████████           |                    | T1.1           |
| T1.6    | Grafana Server Setup                       | Member 3      | ██████             |                    | T1.1           |
| T2.1    | Mobile Node JSON Packetization             | Member 1      | ██████             | ██                 | T1.2, T1.3     |
| T2.2    | Base Node Data Parsing                     | Member 2      | ██████             | ██                 | T1.4, T1.5     |
| T2.3    | Data Fusion (Sag + Vibration)              | Member 2      | ████               | ████               | T2.2           |
| T2.4    | Safety Algorithm Development               | Member 2      | ████               | ██████             | T2.3           |
| T2.5    | Servo Motor (Boom Gate) Control            | Member 2      | ██                 | ██████             | T2.4           |
| T2.6    | Dashboard Layout & Panels                  | Member 3      | ████               | ██████             | T1.6           |
| T2.7    | Alert System Implementation                | Member 3      | ██                 | ████               | T2.6           |
| T3.1    | Wireless Communication Testing             | Member 3      |                    | ████████           | T2.1, T2.2     |
| T3.2    | Mobile Node Field Testing                  | Member 1      |                    | ██████             | T2.1           |
| T3.3    | Sensor Accuracy Validation                 | Member 1,2    |                    | ██████             | T1.2, T1.3     |
| T3.4    | Boom Gate Response Time Testing            | Member 2      |                    | ██████             | T2.5           |
| T3.5    | Grafana Visualization Implementation       | Member 3      |                    | ████████           | T1.6, T2.6     |
| T3.6    | Dashboard Update Rate Test                 | Member 3      |                    | ████               | T3.5           |
| T3.7    | System Stability Testing                   | All           |                    | ████████           | T3.1, T3.5     |
| T3.8    | Performance Optimization                   | All           |                    | ██████             | T3.7           |
| T4.1    | Wiki Documentation Finalization            | All           |                    | ██████             | -              |
| T4.2    | Demo & Presentation Preparation            | All           |                    | ████████           | T3.7, T3.8     |
| T4.3    | User Guide Creation                        | Member 3      |                    | ████               | T4.1           |
| T4.4    | Final Integration Testing                  | All           |                    | ████               | T3.8           |

Legend: █ = Task in progress

## 5. Risk Management

| Risk ID | Description | Likelihood | Impact | Mitigation Strategy | Owner |
|---------|-------------|------------|--------|---------------------|-------|
| R1 | Hardware component failure | Medium | High | Purchase backup components; Build modular system with fault tolerance | Member 1 |
| R2 | Wireless communication issues | High | High | Implement retry mechanisms; Design fallback communication protocols | Member 3 |
| R3 | Inaccurate sensor readings | Medium | Critical | Regular calibration; Implement sensor fusion techniques | Member 1 |
| R4 | Battery life limitations | High | Medium | Implement power-saving modes; Optimize transmission frequency | Member 1 |
| R5 | Environmental interference | Medium | Medium | Shield sensitive components; Implement signal filtering | Member 2 |
| R6 | Time constraints | High | Medium | Prioritize core functionality; Create minimal viable product first | All |
| R7 | Integration challenges | Medium | High | Regular integration tests; Clear interface definitions | Member 2 |
| R8 | Boom gate malfunction | Low | Critical | Fail-safe design; Manual override option | Member 2 |
| R9 | Dashboard performance issues | Medium | Low | Optimize queries; Implement data aggregation | Member 3 |

## 6. Technical Specifications

### 6.1 Hardware Specifications

| Component | Model | Key Specifications | Purpose |
|-----------|-------|-------------------|---------|
| Mobile Node | Nordic Thingy:52 | nRF52832 SoC, BLE 5.0, 9-axis IMU | Data collection, sensor interfacing |
| Base Station | ESP32-C3 DevKit | 160MHz RISC-V CPU, Wi-Fi, BLE 5.0 | Data processing, gateway functionality |
| Accelerometer | LSM6DSL | ±2/±4/±8/±16 g range, 1.6Hz-6.6kHz bandwidth | Vibration measurement |
| Ultrasonic Sensor | HC-SR04 | 2-400cm range, 15° measurement angle | Sag distance measurement |
| Servo Motor | MG996R | 10kg/cm torque, 120° rotation | Boom gate control |
| Power Supply | LiPo Battery | 3.7V, 2000mAh | Mobile node power |
| Server | Raspberry Pi 4B | 4GB RAM, 32GB SD, Ethernet | Dashboard hosting |

### 6.2 Software Specifications

| Component | Technology | Version | Purpose |
|-----------|------------|---------|---------|
| Firmware (Mobile) | Zephyr RTOS | 3.2.0 | Real-time operating system for sensor nodes |
| Firmware (Base) | ESP-IDF | 4.4.0 | Development framework for ESP32 |
| Communication | MQTT | 5.0 | Data transmission protocol |
| Database | InfluxDB | 2.6.0 | Time-series data storage |
| Visualization | Grafana | 9.3.2 | Dashboard and analytics |
| Data Processing | Python | 3.9 | Data preprocessing and algorithm implementation |
| Web Server | Nginx | 1.20.1 | Dashboard hosting |

## 7. Future Work

1. **Machine Learning Integration**
   - Predictive maintenance capabilities
   - Anomaly detection for early warning
   - Pattern recognition for advanced diagnostics

2. **Expanded Sensor Network**
   - Additional vibration sensors for comprehensive coverage
   - Weather station integration for environmental context
   - Strain gauges for structural load monitoring

3. **Advanced Visualization**
   - 3D bridge model with real-time sensor overlays
   - AR/VR interface for immersive monitoring
   - Mobile application for on-the-go monitoring

4. **System Autonomy**
   - Self-calibrating sensors
   - Adaptive sampling rates based on conditions
   - Autonomous mobile nodes for routine inspections

5. **Integration Capabilities**
   - API for third-party system integration
   - Smart city infrastructure connectivity
   - Emergency services alert system
