 <div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:050B1F,40:123B69,75:087FBA,100:00E5FF&height=230&section=header&text=SPINAL%20NEURAL%20LINK&fontSize=43&fontColor=FFFFFF&animation=fadeIn&fontAlignY=38&desc=WEARABLE%20ASSISTIVE%20MOBILITY%20CONTROL%20SYSTEM&descSize=14&descAlignY=60" width="100%"/>

<a href="https://git.io/typing-svg">
<img src="https://readme-typing-svg.demolab.com?font=Orbitron&weight=600&size=17&duration=3000&pause=900&color=00E5FF&center=true&vCenter=true&width=650&lines=From+Muscle+Signals+to+Meaningful+Movement;Wearable+Technology+for+Accessible+Mobility;Sensing.+Processing.+Recognising.+Responding." alt="Typing SVG"/>
</a>

<br/>

![C++](https://img.shields.io/badge/C++-Embedded_Programming-00599C?style=for-the-badge&logo=cplusplus)
![ESP32](https://img.shields.io/badge/ESP32-Microcontroller-E7352C?style=for-the-badge)
![Assistive Technology](https://img.shields.io/badge/Assistive-Technology-00BCD4?style=for-the-badge)
![sEMG](https://img.shields.io/badge/sEMG-Muscle_Sensing-8A5CF6?style=for-the-badge)

<br/>

**Turning muscle activity and movement into meaningful mobility commands.**

</div>

---

## 🧠 01. The Vision

What if a small movement could communicate a big intention?

For individuals with limited movement, controlling mobility devices through conventional interfaces can be challenging.

**Spinal Neural Link** explores an alternative approach through wearable sensing technology.

The prototype uses muscle activity and arm movement signals to recognise predefined patterns and translate them into commands for a prototype mobility chair.

The idea is simple:

**Sense → Process → Recognise → Respond**

---

## 🎯 02. Project Objective

To develop a wearable assistive-control prototype that explores how muscle signals and movement patterns can be used as an intuitive, hands-free mobility-control interface.

### Key Objectives

- Detect muscle activity using surface electromyography (sEMG).
- Capture movement and orientation using an inertial measurement unit.
- Process sensor information using an ESP32.
- Identify predefined movement patterns.
- Convert recognised patterns into mobility commands.
- Demonstrate the commands through a prototype mobility chair.

---

## ⚡ 03. System Architecture

<div align="center">

```mermaid
flowchart TD
    A["👤 User Movement"] --> B["⌚ Wearable Armband"]
    B --> C["MyoWare 2.0 sEMG Sensor"]
    B --> D["MPU6050 IMU Sensor"]
    C --> E["ESP32"]
    D --> E
    E --> F["Signal Processing"]
    F --> G["Predefined Pattern Recognition"]
    G --> H["Mobility Command Mapping"]
    H --> I["Prototype Mobility Chair"]
    
    style A fill:#102A43,color:#fff,stroke:#00D4FF
    style E fill:#075985,color:#fff,stroke:#00E5FF
    style G fill:#312E81,color:#fff,stroke:#A78BFA
    style I fill:#064E3B,color:#fff,stroke:#34D399
```

</div>

### How the System Works

| Stage | Component | Responsibility |
|---|---|---|
| 01 | MyoWare 2.0 | Detects muscle activity |
| 02 | MPU6050 | Measures movement and orientation |
| 03 | ESP32 | Processes sensor information |
| 04 | Pattern Recognition | Identifies predefined patterns |
| 05 | Command Mapping | Converts patterns into commands |
| 06 | Prototype Chair | Demonstrates mobility control |

---

## 🔬 04. The Technology Behind It

### 1. MyoWare 2.0 — Muscle Activity Detection

The MyoWare 2.0 surface EMG sensor detects electrical activity associated with muscle contractions.

It provides information about muscle activation without requiring an implanted sensor.

**Role:** Muscle activity input.

### 2. MPU6050 — Motion Detection

The MPU6050 combines an accelerometer and gyroscope.

It helps capture information about movement and orientation.

**Role:** Movement and orientation input.

### 3. ESP32 — Processing Unit

The ESP32 acts as the central controller of the prototype.

It receives sensor information, processes the signals and identifies predefined movement patterns.

**Role:** Embedded processing and command generation.

### 4. Prototype Mobility Chair

Recognised patterns are mapped to corresponding mobility commands for demonstration on a prototype chair.

**Role:** Demonstration of assistive mobility control.

---

## 🌐 05. Signal-to-Movement Workflow

<div align="center">

```mermaid
flowchart TD
    A([Start]) --> B["Acquire Muscle Signals"]
    B --> C["Acquire Motion Data"]
    C --> D["ESP32 Receives Sensor Inputs"]
    D --> E["Process Sensor Information"]
    E --> F["Identify Predefined Pattern"]
    F --> G{"Recognised Pattern?"}
    G -->|Yes| H["Map to Mobility Command"]
    G -->|No| I["No Valid Command"]
    H --> J["Prototype Chair Response"]
    I --> B
    J --> B
```

</div>

### The Processing Journey

```text
MUSCLE ACTIVITY + ARM MOVEMENT
              │
              ▼
       SENSOR ACQUISITION
              │
              ▼
         ESP32 INPUT
              │
              ▼
       SIGNAL PROCESSING
              │
              ▼
     PATTERN IDENTIFICATION
              │
              ▼
       COMMAND MAPPING
              │
              ▼
     MOBILITY PROTOTYPE
```

---

## 🔄 06. Sensor Fusion Concept

The prototype explores two complementary sources of information.

<div align="center">

```mermaid
flowchart LR
    A["MyoWare 2.0<br/>Muscle Activity"] --> C["ESP32"]
    B["MPU6050<br/>Motion and Orientation"] --> C
    C --> D["Combined Sensor Information"]
    D --> E["Predefined Pattern Recognition"]
    E --> F["Mobility Command"]
    
    style A fill:#164E63,color:#fff
    style B fill:#312E81,color:#fff
    style C fill:#075985,color:#fff
    style F fill:#065F46,color:#fff
```

</div>

- **sEMG:** Provides information about muscle activation.
- **IMU:** Provides information about physical movement and orientation.
- **ESP32:** Brings the sensor inputs together for processing.

Combining these inputs can provide a richer basis for recognising predefined control patterns.

---

## 🧩 07. Hardware Components

| Component | Purpose |
|---|---|
| ESP32 | Main microcontroller |
| MyoWare 2.0 | Surface muscle activity sensing |
| MPU6050 | Motion and orientation sensing |
| Wearable Armband | Sensor mounting |
| Prototype Mobility Chair | Mobility-control demonstration |
| Supporting Circuitry | Electrical connections and integration |

---

## 🏆 08. Achievement

<div align="center">

<img src="https://img.shields.io/badge/TECHNOINNOVATE-2nd%20PLACE-FFD700?style=for-the-badge&logo=medal&logoColor=black"/>

# 🥈 SECOND PLACE

### TechnoInnovate

**Prize: ₹3,000**

An assistive-technology prototype developed around wearable sensing and mobility control.

</div>

---

## 🌍 09. Potential Impact

Spinal Neural Link explores how wearable technology could support more intuitive interactions with mobility devices.

Potential areas of application include:

- Assistive mobility interfaces.
- Alternative control systems for individuals with limited movement.
- Wearable human-machine interaction.
- Research into muscle-signal-based interfaces.
- Accessible embedded-system applications.

*This is an educational prototype, not a certified medical device. It does not establish clinical effectiveness or guarantee safe mobility control for people with paralysis.*

---

## 🚀 10. Future Enhancements

- More predefined movement commands.
- Improved signal filtering and calibration.
- Better wearable comfort and portability.
- More robust pattern recognition.
- Feedback mechanisms for the user.
- Emergency stop and independent safety controls.
- Further testing across different users and movement conditions.

---

## 🛠️ 11. Technology Stack

<div align="center">

![C++](https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=flat-square&logo=espressif&logoColor=white)
![Embedded Systems](https://img.shields.io/badge/Embedded_Systems-14213D?style=flat-square)
![sEMG](https://img.shields.io/badge/sEMG-Sensor-087E8B?style=flat-square)
![MPU6050](https://img.shields.io/badge/MPU6050-IMU-6A4C93?style=flat-square)

</div>

---

## 📁 12. Repository Structure

```text
Spinal-Neural-Link/
│
├── README.md
│
├── images/
│   ├── project-overview.jpg
│   ├── wearable-armband.jpg
│   ├── hardware-setup.jpg
│   └── prototype-chair.jpg
│
├── diagrams/
│   ├── system-architecture.png
│   └── signal-workflow.png
│
└── src/
    └── [Add actual project source files]
```

*Update this structure to match the files actually uploaded to the repository.*

---

## 💡 13. What This Project Represents

Spinal Neural Link represents an exploration of the connection between human movement, wearable sensors and embedded systems.

It brings together:

- Biomedical sensing concepts.
- Embedded-system development.
- Sensor integration.
- Pattern recognition.
- Assistive technology.

**The goal is not just to build a device. It is to explore a different way for people to interact with technology.**

---

## 👩‍💻 Author

**Hansika B. M**

Second-Year B.E. Computer Science and Engineering  
Mepco Schlenk Engineering College

[![GitHub](https://img.shields.io/badge/GitHub-Hansikamanikandan-181717?style=for-the-badge&logo=github)](https://github.com/Hansikamanikandan)

*Beyond syntax. Focused on systems, solutions, and scale.*

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00E5FF,45:123B69,100:050B1F&height=150&section=footer&animation=fadeIn" width="100%"/>

### 🧠 SENSE THE SIGNAL. RECOGNISE THE INTENT. ENABLE MOVEMENT.

**Built with curiosity. Designed around accessibility.**

</div>
