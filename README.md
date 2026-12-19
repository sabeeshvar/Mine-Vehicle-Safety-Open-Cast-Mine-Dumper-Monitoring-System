# 🚛 MINE VEHICLE SAFETY – OPEN-CAST MINE DUMPER MONITORING SYSTEM

### IoT-Based Vehicle Tracking and Collision Avoidance System

**Challenge Theme:** Safer Speeds on Rural Roads and Highways

**Project Domain:** Internet of Things (IoT), Embedded Systems, Wireless Communication and Web Development

---

## 1. THEME AND PROBLEM

### Problem Statement

In open-cast mining environments, multiple heavy dumper vehicles operate on narrow, uneven and dusty roads. Poor visibility, vehicle blind spots and limited communication between drivers can increase the risk of vehicle collisions.

Traditional monitoring methods may not provide immediate information about the distance and movement of nearby vehicles. This creates dangerous situations, particularly when multiple heavy vehicles operate in the same mining area.

Therefore, an intelligent vehicle monitoring system is required to track vehicle positions, calculate separation distances and generate early warnings when vehicles approach dangerously close.

### Selected Challenge Theme

Safer Speeds on Rural Roads and Highways.

Our project extends the road-safety concept to open-cast mining environments, where heavy dumper vehicles require continuous monitoring and improved collision prevention.

---

## 2. SOLUTION OVERVIEW

### Proposed Solution

The Mine Vehicle Safety System is an IoT-based vehicle monitoring and collision avoidance solution designed to improve safety in open-cast mining areas.

The system uses GPS technology, wireless communication and a web-based monitoring dashboard.

Each dumper vehicle is equipped with an individual monitoring unit consisting of a microcontroller, GPS module, wireless communication module and LCD display.

The GPS module collects geographical coordinates, and the microcontroller processes the received information. Vehicle information is exchanged wirelessly, allowing the system to calculate the distance between nearby vehicles.

When the distance falls below a predefined safety threshold, the system generates a proximity warning.

A centralized web dashboard enables operators to monitor vehicle information, speed, GPS status, communication status and separation distance.

### Target Users

- Open-cast mining industries.
- Mining vehicle operators.
- Heavy dumper vehicle drivers.
- Mining safety officers.
- Industrial fleet managers.

### Key Features

- Real-time GPS-based vehicle tracking.
- Wireless communication between dumper units.
- Distance calculation between nearby vehicles.
- Vehicle proximity warnings.
- LCD-based vehicle information display.
- MQTT-enabled data communication.
- Live web-based monitoring dashboard.
- Centralized monitoring of multiple vehicles.

---

## 3. HOW IT WORKS

### Working Principle

1. Each dumper vehicle is equipped with an individual monitoring unit.
2. The GPS module collects the geographical coordinates of the vehicle.
3. The microcontroller receives and processes the GPS information.
4. Vehicle information is transmitted through wireless communication.
5. The system receives information from nearby dumper vehicles.
6. The distance between vehicles is calculated using their GPS coordinates.
7. The calculated distance is compared with a predefined safety threshold.
8. When vehicles approach the safety limit, a warning is generated.
9. The LCD display provides vehicle information and operating status.
10. The web dashboard displays vehicle details, speed, GPS status and communication status.

### System Architecture

```text
       DUMPER VEHICLE 1
              |
     GPS MODULE
              |
       MICROCONTROLLER
              |
    WIRELESS COMMUNICATION
              |
              |
       DUMPER VEHICLE 2
              |
     GPS MODULE
              |
       MICROCONTROLLER
              |
    WIRELESS COMMUNICATION
              |
              v
    VEHICLE DATA PROCESSING
              |
              v
    DISTANCE CALCULATION
              |
              v
    SAFETY THRESHOLD CHECK
              |
       +------+------+
       |             |
    SAFE         UNSAFE
       |             |
    NORMAL       WARNING
    STATUS       ALERT
       |             |
       +------+------+
              |
              v
       WEB DASHBOARD
              |
       VEHICLE MONITORING
```

### Hardware Components

| S.No | Component | Purpose |
|---|---|---|
| 1 | Microcontroller | Processes vehicle information |
| 2 | GPS Module | Collects vehicle location |
| 3 | Wireless RF Module | Enables communication between vehicles |
| 4 | LCD Display | Displays vehicle information |
| 5 | Antenna | Supports wireless communication |
| 6 | Power Supply Unit | Provides electrical power |
| 7 | Connecting Wires | Establishes circuit connections |
| 8 | Laptop / Computer | Runs the monitoring dashboard |

### Software Components

| S.No | Technology | Purpose |
|---|---|---|
| 1 | Arduino IDE | Microcontroller programming |
| 2 | Embedded C/C++ | Embedded system development |
| 3 | HTML | Dashboard structure |
| 4 | CSS | Dashboard styling |
| 5 | JavaScript | Dashboard functionality |
| 6 | MQTT | Real-time data communication |
| 7 | GPS Technology | Vehicle location tracking |
| 8 | Web Browser | Dashboard visualization |

---

## 4. SETUP AND RUN

### Hardware Setup

1. Connect the GPS module to the microcontroller.
2. Connect the wireless communication module to the microcontroller.
3. Connect the LCD display to the monitoring unit.
4. Connect the required power supply.
5. Repeat the setup for the second vehicle monitoring unit.
6. Verify all hardware connections.
7. Power ON both monitoring units.

### Software Requirements

- Arduino IDE.
- Required microcontroller board support package.
- GPS and wireless communication libraries.
- Visual Studio Code.
- Web browser.
- MQTT broker configuration.

### Steps to Run

**Step 1: Clone the Repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**Step 2: Open the Firmware**

Open the microcontroller firmware project in Arduino IDE.

**Step 3: Configure the Board**

Select the correct microcontroller board and communication port.

**Step 4: Configure Hardware**

Verify the GPS module, wireless communication module and LCD connections.

**Step 5: Upload the Code**

Upload the firmware to the respective vehicle monitoring units.

**Step 6: Open the Dashboard**

Open the web dashboard source code in Visual Studio Code.

**Step 7: Configure Communication**

Configure the MQTT broker connection and required device settings.

**Step 8: Run the Dashboard**

Start the dashboard using the configured development environment.

**Step 9: Start Monitoring**

Power ON the monitoring units and verify the incoming vehicle information.

**Step 10: Verify the Output**

Check the vehicle details, GPS status, communication status and distance information on the dashboard.

**Note:** Replace the example repository command and configuration steps with the actual commands, pin connections, libraries and MQTT settings used in your implementation.

---

## 5. DATA OR COMPONENTS

### Vehicle Data

The system processes the following information:

- Vehicle ID.
- GPS Latitude.
- GPS Longitude.
- Vehicle Speed.
- Distance Between Vehicles.
- GPS Connection Status.
- Wireless Communication Status.

### Distance Calculation

The geographical distance between two vehicles can be calculated using the Haversine formula.

```text
a = sin²(Δφ/2) + cos(φ1)
    × cos(φ2) × sin²(Δλ/2)

c = 2 × atan2(√a, √(1-a))

Distance = R × c
```

Where:

- φ1 and φ2 represent the latitudes.
- λ1 and λ2 represent the longitudes.
- R represents the Earth's radius (approximately 6,371 km).
- Distance is calculated in kilometres.

The calculated distance is compared with the configured safety threshold to identify potentially unsafe vehicle proximity.

### Component Cost Estimation

The following components are required for the prototype.

| Component | Quantity |
|---|---:|
| Microcontroller | 2 |
| GPS Module | 2 |
| Wireless Communication Module | 2 |
| LCD Display | 2 |
| Antenna | As required |
| Power Supply | 2 |
| Connecting Wires | As required |

The actual component prices depend on the selected module models and suppliers. Add the purchased prices to the final project cost sheet.

---

## 6. RESULTS

### Prototype Results

The developed prototype demonstrates the integration of GPS-based tracking, wireless communication and web-based vehicle monitoring.

The system is designed to:

1. Collect vehicle location information.
2. Exchange vehicle information wirelessly.
3. Calculate the distance between nearby vehicles.
4. Display vehicle information on LCD screens.
5. Monitor vehicle status through a web dashboard.
6. Generate proximity warnings when the configured safety threshold is reached.

### Testing Conditions

The system should be evaluated under the following conditions:

| Test | Condition | Expected Result |
|---|---|---|
| 1 | Both units powered ON | Monitoring units start |
| 2 | GPS signal available | Location information received |
| 3 | Wireless communication established | Vehicle data exchanged |
| 4 | Vehicles at a safe distance | Normal status displayed |
| 5 | Vehicles approach the threshold | Proximity warning generated |
| 6 | GPS signal interrupted | GPS status indicates an issue |
| 7 | Wireless communication interrupted | Communication issue indicated |

### Limitations

- GPS accuracy may be affected by environmental conditions.
- Wireless communication range depends on the selected module and surroundings.
- GPS-based distance alone cannot predict every collision situation.
- Actual mining deployment requires field testing and safety validation.
- Automatic braking is not included unless separately implemented and tested.

---

## 7. DEMO AND PITCH LINKS

### Project Demonstration Video

[Insert Google Drive Demonstration Video Link Here]

### Project Presentation

[Insert Google Drive PPT Link Here]

### GitHub Repository

[Insert GitHub Repository Link Here]

### Demonstration Overview

The demonstration showcases:

- Two dumper vehicle monitoring units.
- GPS-based location tracking.
- Wireless communication between units.
- LCD-based vehicle information.
- Web-based vehicle monitoring dashboard.
- Vehicle status and distance monitoring.

The demonstration video focuses on the actual working prototype rather than presentation slides.

---

## 8. TEAM

### Project Team

**Mine Vehicle Safety – Open-Cast Mine Dumper Monitoring System**

| S.No | Team Member Name |
|---|---|
| 1 | Sabeeshvar M |
| 2 | Rubahan P |
| 3 | Mohamed Harish S |
| 4 | Wasik Roshan S |

### Team Contribution

Our team collaboratively worked on the development of the project, including:

- Project planning and problem identification.
- Hardware development and integration.
- Embedded programming.
- GPS tracking and wireless communication.
- Web dashboard development.
- System testing and debugging.
- Project documentation and demonstration.

---

## FUTURE SCOPE

The project can be enhanced with the following additional features:

1. Integration of automatic braking systems.
2. Voice alerts and buzzer warnings inside vehicle cabins.
3. AI-based accident risk prediction.
4. Cloud-based vehicle movement history.
5. Monitoring a larger number of dumper vehicles.
6. Geofencing and restricted-zone alerts.
7. Integration with mining control rooms.
8. Advanced accident detection and emergency notification.

---

## FEASIBILITY AND ADOPTION

The proposed system uses commonly available electronic components and web technologies, making it suitable for prototype development.

It can initially be deployed as a two-vehicle prototype and later expanded to support larger mining vehicle fleets.

Mining companies can use this technology to improve vehicle monitoring, enhance driver awareness and support safer transportation operations.

---

## ROAD SAFETY IMPACT

The system aims to reduce collision risks by providing vehicle information and proximity warnings.

By improving driver awareness and supporting centralized monitoring, the solution can contribute to safer mining transportation and improved industrial road safety.

---

## CONCLUSION

The Mine Vehicle Safety – Open-Cast Mine Dumper Monitoring System provides an intelligent approach to improving safety in open-cast mining environments.

By integrating GPS tracking, wireless communication, distance calculation and real-time dashboard monitoring, the system helps identify potentially dangerous situations between nearby dumper vehicles.

The proposed solution aims to improve driver awareness, reduce collision risks and support safer mining transportation.

With further development, this project can become a scalable and cost-effective safety monitoring solution for heavy vehicle operations.

---

**Project Title:** Mine Vehicle Safety – Open-Cast Mine Dumper Monitoring System

**Challenge Theme:** Safer Speeds on Rural Roads and Highways

**Domain:** IoT, Embedded Systems, Wireless Communication and Web Development

**Team Members:**
- Sabeeshvar M
- Rubahan P
- Mohamed Harish S
- Wasik Roshan S
