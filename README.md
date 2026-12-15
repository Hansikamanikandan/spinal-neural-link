# 🧠 SPINAL NEURAL LINK

### Reimagining Mobility Through Human-Machine Interaction

\<p align="center">
&#x20; \<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:050816,35:172554,70:4F46E5,100:06B6D4&height=230&section=header&text=SPINAL%20NEURAL%20LINK&fontSize=43&fontColor=FFFFFF&animation=twinkling&fontAlignY=38&desc=Empowering%20Mobility%20Through%20Technology&descAlignY=60&descSize=16](https://capsule-render.vercel.app/api?type=waving\&color=0:050816,35:172554,70:4F46E5,100:06B6D4\&height=230\&section=header\&text=SPINAL%20NEURAL%20LINK\&fontSize=43\&fontColor=FFFFFF\&animation=twinkling\&fontAlignY=38\&desc=Empowering%20Mobility%20Through%20Technology\&descAlignY=60\&descSize=16)" width="100%"/>
\</p>

\<p align="center">
&#x20; \<img src="[https://readme-typing-svg.demolab.com?font=Orbitron&weight=600&size=18&pause=1000&color=22D3EE&center=true&vCenter=true&width=750&lines=TECHNOLOGY+FOR+PEOPLE+WITH+PARALYSIS;TURNING+INTENT+INTO+MOBILITY+COMMANDS;RETHINKING+ACCESSIBLE+MOVEMENT;ENGINEERING+A+MORE+INCLUSIVE+FUTURE](https://readme-typing-svg.demolab.com?font=Orbitron\&weight=600\&size=18\&pause=1000\&color=22D3EE\&center=true\&vCenter=true\&width=750\&lines=TECHNOLOGY+FOR+PEOPLE+WITH+PARALYSIS;TURNING+INTENT+INTO+MOBILITY+COMMANDS;RETHINKING+ACCESSIBLE+MOVEMENT;ENGINEERING+A+MORE+INCLUSIVE+FUTURE)" />
\</p>

\<p align="center">
&#x20; \<img src="[https://img.shields.io/badge/DOMAIN-ASSISTIVE_TECHNOLOGY-06B6D4?style=for-the-badge&labelColor=050816](https://img.shields.io/badge/DOMAIN-ASSISTIVE_TECHNOLOGY-06B6D4?style=for-the-badge\&labelColor=050816)"/>
&#x20; \<img src="[https://img.shields.io/badge/FOCUS-PARALYSIS_SUPPORT-6366F1?style=for-the-badge&labelColor=050816](https://img.shields.io/badge/FOCUS-PARALYSIS_SUPPORT-6366F1?style=for-the-badge\&labelColor=050816)"/>
&#x20; \<img src="[https://img.shields.io/badge/STATUS-PROTOTYPE-10B981?style=for-the-badge&labelColor=050816](https://img.shields.io/badge/STATUS-PROTOTYPE-10B981?style=for-the-badge\&labelColor=050816)"/>
\</p>

---

## ◈ THE PROBLEM WE WANT TO ADDRESS

Imagine wanting to move independently but being unable to use a conventional wheelchair joystick because of physical limitations.

For individuals affected by paralysis, especially those with limited voluntary movement, conventional mobility-control interfaces may not always be suitable.

Paralysis can affect different parts of the body and can vary significantly between individuals. Some people retain limited voluntary muscle activity, while others may have very little or no voluntary movement in the affected areas.

This creates a need to explore alternative ways of interacting with assistive mobility devices.

**Spinal Neural Link explores one such possibility — connecting available human movement signals with intelligent mobility control.**

---

## 🧠 OUR VISION

> What if a person's available muscle activity and intentional movements could become an alternative way to communicate with a mobility device?

Spinal Neural Link is an assistive-technology prototype designed with the goal of supporting individuals affected by paralysis and mobility impairments.

The project explores wearable sensing technology to detect available muscle activity and arm movements, interpret predefined input patterns, and translate them into corresponding mobility commands.

By combining surface electromyography (sEMG), motion sensing and embedded processing, the project investigates an alternative human-machine interaction approach.

**Our goal is not to restore lost nerve function, but to explore ways technology can adapt to the individual's remaining abilities.**

---

## ⚡ HOW THE SYSTEM WORKS

\<p align="center">
&#x20; \<img src="[https://capsule-render.vercel.app/api?type=rect&color=0:050816,100:172554&height=4&section=header](https://capsule-render.vercel.app/api?type=rect\&color=0:050816,100:172554\&height=4\&section=header)" width="85%"/>
\</p>

```mermaid
flowchart TD
    A["🧍 USER WITH MOBILITY LIMITATIONS"] --> B["WEARABLE INPUT SYSTEM"]

    B --> C["sEMG MUSCLE ACTIVITY"]
    B --> D["MPU6050 MOTION SENSING"]

    C --> E["ESP32 CONTROLLER"]
    D --> E

    E --> F["SIGNAL PROCESSING"]
    F --> G["INPUT PATTERN INTERPRETATION"]
    G --> H["CONTROL COMMAND GENERATION"]
    H --> I["MOBILITY CHAIR PROTOTYPE"]

    style A fill:#172554,stroke:#22D3EE,color:#fff
    style B fill:#312E81,stroke:#818CF8,color:#fff
    style C fill:#172554,stroke:#22D3EE,color:#fff
    style D fill:#172554,stroke:#22D3EE,color:#fff
    style E fill:#312E81,stroke:#A78BFA,color:#fff
    style F fill:#172554,stroke:#22D3EE,color:#fff
    style G fill:#312E81,stroke:#818CF8,color:#fff
    style H fill:#172554,stroke:#22D3EE,color:#fff
    style I fill:#164E63,stroke:#22D3EE,color:#fff
```

\<p align="center">
&#x20; \<b>HUMAN INPUT → SENSOR DETECTION → PROCESSING → COMMAND → MOBILITY\</b>
\</p>

---

## ◈ THE TECHNOLOGY BEHIND IT

### 01. Surface Electromyography — Muscle Activity Detection

The MyoWare 2.0 sEMG sensor detects electrical activity associated with muscle contractions.

- Captures available muscle activity.
- Provides sensor readings for processing.
- Explores the possibility of recognizing intentional muscle contractions.

### 02. Motion Sensing — MPU6050

The MPU6050 combines an accelerometer and gyroscope.

- Measures acceleration.
- Detects angular movement.
- Provides information about arm movement and orientation.

### 03. Embedded Processing — ESP32

The ESP32 acts as the central processing unit.

- Receives sensor readings.
- Processes incoming information.
- Evaluates predefined input patterns.
- Generates corresponding control commands.

### 04. Mobility Interface

The processed commands are used to demonstrate mobility control through the prototype chair.

- Provides an alternative interaction concept.
- Connects wearable input with mobility commands.
- Demonstrates sensor-based human-machine interaction.

---

## ◈ SYSTEM ARCHITECTURE

```mermaid
sequenceDiagram
    participant U as User
    participant S as Wearable Sensors
    participant E as ESP32
    participant P as Processing Logic
    participant W as Mobility Prototype

    U->>S: Performs available intentional movement
    S->>E: Sends muscle and motion readings
    E->>P: Transfers sensor information
    P->>P: Evaluates predefined patterns
    P->>E: Produces corresponding command
    E->>W: Sends mobility control instruction
    W-->>U: Demonstrates prototype response
```

---

## ◈ HARDWARE COMPONENTS

| Component                     | Function                          |
| ----------------------------- | --------------------------------- |
| ESP32                         | Main embedded controller          |
| MyoWare 2.0                   | Surface muscle activity sensing   |
| MPU6050                       | Motion and orientation sensing    |
| Mobility chair prototype      | Demonstration of mobility control |
| Supporting circuit components | Hardware interfacing              |

---

## ◈ THE HUMAN IMPACT

\<p align="center">
&#x20; \<img src="[https://readme-typing-svg.demolab.com?font=Orbitron&weight=600&size=17&duration=2800&pause=1000&color=22D3EE&center=true&vCenter=true&width=750&lines=INDEPENDENCE+SHOULD+NOT+BE+A+LUXURY;ACCESSIBILITY+BEGINS+WITH+UNDERSTANDING;ENGINEERING+CAN+CREATE+NEW+POSSIBILITIES](https://readme-typing-svg.demolab.com?font=Orbitron\&weight=600\&size=17\&duration=2800\&pause=1000\&color=22D3EE\&center=true\&vCenter=true\&width=750\&lines=INDEPENDENCE+SHOULD+NOT+BE+A+LUXURY;ACCESSIBILITY+BEGINS+WITH+UNDERSTANDING;ENGINEERING+CAN+CREATE+NEW+POSSIBILITIES)" />
\</p>

Spinal Neural Link explores potential applications in:

- **Paralysis support:** Alternative interaction methods for people with limited voluntary movement.
- **Assistive mobility:** Sensor-based wheelchair-control interfaces.
- **Human-machine interaction:** Connecting biological signals and electronic systems.
- **Accessible engineering:** Developing technology around individual physical capabilities.

The suitability of the system depends on the individual's remaining muscle activity, movement ability and sensor configuration.

---

## 🏆 RECOGNITION

\<p align="center">
&#x20; \<img src="[https://capsule-render.vercel.app/api?type=rect&color=0:111827,45:312E81,100:164E63&height=150&text=2ND%20PLACE&fontSize=42&fontColor=FFFFFF&animation=twinkling&desc=TECHNOINNOVATE&descSize=18&descAlignY=80](https://capsule-render.vercel.app/api?type=rect\&color=0:111827,45:312E81,100:164E63\&height=150\&text=2ND%20PLACE\&fontSize=42\&fontColor=FFFFFF\&animation=twinkling\&desc=TECHNOINNOVATE\&descSize=18\&descAlignY=80)" width="90%"/>
\</p>

\<p align="center">
&#x20; 🥈 \<b>Second Place – TechnoInnovate\</b>\<br/>
&#x20; 💰 Prize Money: ₹3,000
\</p>

Recognition for the development and presentation of the Spinal Neural Link project.

---

## ◈ FUTURE POSSIBILITIES

Our future development goals include:

- Improving muscle activity detection and signal filtering.
- Exploring additional input patterns.
- Developing more adaptable control mechanisms.
- Improving wearable comfort and sensor placement.
- Introducing robust emergency-stop and command-validation mechanisms.
- Exploring alternative input methods for individuals with little or no detectable muscle activity.
- Conducting structured usability and safety testing.

---

## ◈ ENGINEERING WITH RESPONSIBILITY

Spinal Neural Link is an experimental assistive-technology prototype.

It does not restore damaged spinal nerves, reverse paralysis or provide a medical treatment. sEMG-based input requires detectable muscle activity, and the system's suitability for individuals with complete paralysis has not been established.

The prototype is not a clinically validated or certified mobility device. Real-world use would require extensive safety engineering, clinical evaluation and supervised testing.

---

## ◈ OUR PHILOSOPHY

\<p align="center">   \<img src="[https://readme-typing-svg.demolab.com?font=Orbitron&weight=600&size=18&duration=3000&pause=1000&color=22D3EE&center=true&vCenter=true&width=750&lines=EVERY+PERSON+DESERVES+ACCESSIBILITY.;TECHNOLOGY+SHOULD+ADAPT+TO+HUMANITY.;ENGINEERING+SHOULD+EMPOWER+POSSIBILITIES](https://readme-typing-svg.demolab.com?font=Orbitron\&weight=600\&size=18\&duration=3000\&pause=1000\&color=22D3EE\&center=true\&vCenter=true\&width=750\&lines=EVERY+PERSON+DESERVES+ACCESSIBILITY.;TECHNOLOGY+SHOULD+ADAPT+TO+HUMANITY.;ENGINEERING+SHOULD+EMPOWER+POSSIBILITIES)." /> \</p>

\<p align="center">   \<b>SPINAL NEURAL LINK\</b>\<br/>   \<i>Connecting Human Intent. Exploring New Possibilities.\</i> \</p>

\<p align="center">
&#x20; \<img src="[https://capsule-render.vercel.app/api?type=waving&color=0:06B6D4,50:312E81,100:050816&height=130&section=footer&animation=twinkling](https://capsule-render.vercel.app/api?type=waving\&color=0:06B6D4,50:312E81,100:050816\&height=130\&section=footer\&animation=twinkling)" width="100%"/>
\</p>

\<p align="center">
&#x20; \<sub>Built with a vision for more accessible assistive mobility.\</sub>
\</p>
