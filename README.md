# 🤖 CodeAlpha Robotics & Automation Internship Tasks

![Domain](https://img.shields.io/badge/Domain-Robotics%20%26%20Automation-black)
![Internship](https://img.shields.io/badge/Internship-CodeAlpha-555555)
![Tasks](https://img.shields.io/badge/Tasks%20completed-3%20of%204-brightgreen)

This repository contains my submissions for the **Robotics & Automation internship at [CodeAlpha](https://www.codealpha.tech)**. I completed three of the four tasks: a research report, an automation system design, and a mini project proposal.

**Author:** Izzeldin Alashqar  
**Date:** 30 November 2026

---

## 📑 Table of Contents

- [Tasks at a Glance](#-tasks-at-a-glance)
- [Repository Structure](#-repository-structure)
- [Task 1: Research Report](#-task-1-research-report-on-robotics-applications)
- [Task 3: Automation System Design](#-task-3-automation-system-design)
- [Task 4: Mini Project Proposal](#-task-4-mini-project-iot-in-robotics-and-automation)
- [Contact](#-contact)

---

## ✅ Tasks at a Glance

| Task | Title | Deliverable | Status |
|:---:|---|---|:---:|
| 1 | Research Report on Robotics Applications | [PDF report](Task1_Research_Report/Task1_Robotics_Research_Report_Professional.pdf) | ✅ Done |
| 2 | Robotic Arm Simulation | n/a | ⏭️ Not submitted |
| 3 | Automation System Design | [Flowchart](Task3_Automation_System_Design/Task3_Flowchart_Design.png) + [PDF report](Task3_Automation_System_Design/Task3_Automation_System_Design_Report.pdf) | ✅ Done |
| 4 | Mini Project: Robotics/Automation Proposal | [PDF proposal](Task4_IoT_Mini_Project/Task4_IoT_Robotics_Automation_Mini_Project.pdf) | ✅ Done |

---

## 📂 Repository Structure

```text
CodeAlpha_Robotics_Automation_Tasks/
├── README.md
├── Task1_Research_Report/
│   └── Task1_Robotics_Research_Report_Professional.pdf
├── Task3_Automation_System_Design/
│   ├── Task3_Flowchart_Design.png
│   └── Task3_Automation_System_Design_Report.pdf
└── Task4_IoT_Mini_Project/
    └── Task4_IoT_Robotics_Automation_Mini_Project.pdf
```

---

## 📘 Task 1: Research Report on Robotics Applications

**Topic:** Robotics in Autonomous Vehicles and Drones  
**File:** [Task1_Robotics_Research_Report_Professional.pdf](https://github.com/AshqarEzz/CodeAlpha-Internship/blob/main/Task1_Robotics_Research_Report_Professional.pdf)

A research report of about 1,980 words (body text, excluding references) with 17 numbered references in IEEE style.

**Covers:**
- SAE J3016 levels of driving automation
- Core technologies: sensor fusion, localization and mapping, planning, control, and connectivity
- Deployment of robotaxis and delivery drones
- Regulation, safety and ethics
- Challenges, limitations and future outlook

---

## 🔧 Task 3: Automation System Design

**System:** Bluetooth-controlled and autonomous obstacle-avoiding robotic car  
**Files:**
- [Task3_Flowchart_Design.png](https://github.com/AshqarEzz/CodeAlpha-Internship/blob/main/Task3_Flowchart_Design.png) (design file)
- [Task3_Automation_System_Design_Report.pdf](https://github.com/AshqarEzz/CodeAlpha-Internship/blob/main/Task3_Automation_System_Design_Report.pdf) (2-page explanation report)
- 🔗 [Full-size view on Miro](https://miro.com/welcomeonboard/SHJaa2d2UnNWS01FamlMODNqRzUwMUhWZkhHSnA2VjVnRG95bGpBa0NoTlJpVEV6L2NobExteW1aRFFOZmM4Z01oRlJEZlBkVEM1bSsyNWZWU243N3owY2RtQ2JqWHVqVzQrRERrc1pBd0h4RlBQeFlEVVdSck1IT0dDem9nVkJnbHpza3F6REdEcmNpNEFOMmJXWXBBPT0hdjE=?share_link_id=675304785681)

![Flowchart of the Bluetooth and autonomous robotic car](Task3_Automation_System_Design/Task3_Flowchart_Design.png)

### How it works

A command travels from the user to the motors, and the ultrasonic sensor feeds back the information used to choose between manual and autonomous control.

| Block | Role |
|---|---|
| Android device | Sends control characters through a serial Bluetooth terminal app |
| HC-06 Bluetooth module | Receives the wireless data and passes it to the Arduino over serial (Rx/Tx) |
| Arduino Uno | Main controller: reads commands and sensor data and runs the control logic |
| Motor shield | Power stage that drives the motors |
| DC motors | Move the wheels |
| HC-SR04 ultrasonic sensor | Measures the distance to obstacles (45 cm threshold in this project) |

**Modes:**
- **Manual:** the user drives the car from the Bluetooth app or an IR remote control.
- **Autonomous:** the car drives itself and avoids obstacles.

Both modes end at **Avoid obstacles**, so obstacle avoidance is the common safety goal of the design.

---

## 🌐 Task 4: Mini Project (IoT in Robotics and Automation)

**Topic:** Monitored Robotic Cell  
**File:** [Task4_IoT_Robotics_Automation_Mini_Project.pdf](https://github.com/AshqarEzz/CodeAlpha-Internship/blob/main/Task4_IoT_Robotics_Automation_Mini_Project.pdf)

A mini project proposal with 5 pages of body text, plus cover, contents and 12 references.

**Covers:**
- Five-layer IoT architecture (device, control, edge, network, application)
- Comparison of MQTT/Sparkplug, OPC UA and ROS 2 (DDS)
- A proposed monitored robotic cell: ESP32 sensors, Raspberry Pi gateway with Node-RED, Mosquitto MQTT broker, InfluxDB and Grafana
- A six-week implementation plan with evaluation targets
- Security, safety and risks (ISA/IEC 62443, hardwired emergency stop)

---

## 📞 Contact

- **CodeAlpha:** [www.codealpha.tech](https://www.codealpha.tech)
- **Email:** services@codealpha.tech
