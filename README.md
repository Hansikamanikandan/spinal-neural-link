# 🧠 SPINAL NEURAL LINK

### Reimagining Mobility Through Human-Machine Interaction






\


---

# ◈ 01. THE PROBLEM

Imagine wanting to move independently but being unable to operate a conventional wheelchair joystick because of physical limitations.

For individuals affected by paralysis, everyday mobility can become challenging. Depending on the type and extent of paralysis, some individuals may retain limited voluntary muscle activity, while others may have very little or no voluntary movement in affected areas.

Conventional mobility interfaces may not always accommodate these different physical abilities.

**What if we could explore another way of controlling mobility devices using the body's available movement signals?**

This is the problem that inspired Spinal Neural Link.

---

# 🧠 02. OUR VISION

> Technology should adapt to people, not force people to adapt to technology.

Spinal Neural Link is an assistive-technology prototype developed with the vision of supporting individuals affected by paralysis and mobility impairments.

The project explores the use of wearable sensors to detect available muscle activity and intentional movements, interpret predefined input patterns, and translate them into mobility-control commands.

By combining muscle activity sensing, motion detection and embedded processing, the project investigates an alternative approach to human-machine interaction.

### Our mission

- Explore alternative mobility-control methods.
- Make human-machine interaction more adaptable.
- Investigate wearable sensor-based interfaces.
- Encourage accessible and human-centred engineering.

**The objective is not to restore damaged nerves or cure paralysis. It is to explore how technology can work with an individual's available physical abilities.**

---

# ⚡ 03. THE SYSTEM WORKFLOW



```mermaid
flowchart TD
    A["🧍 USER WITH PARALYSIS"] --> B["WEARABLE INPUT SYSTEM"]

    B --> C["MUSCLE ACTIVITY SENSOR"]
    B --> D["MOTION SENSOR"]

    C --> E["ESP32 CONTROLLER"]
    D --> E

    E --> F["SIGNAL PROCESSING"]
    F --> G["INPUT PATTERN INTERPRETATION"]
    G --> H["CONTROL COMMAND GENERATION"]
    H --> I["♿ MOBILITY CHAIR PROTOTYPE"]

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

**HUMAN INPUT → SENSOR DETECTION → PROCESSING → COMMAND → MOBILITY**

---

# 🔬 04. TECHNOLOGY BEHIND THE PROJECT

### 01 — Surface Electromyography (sEMG)

The MyoWare 2.0 sensor detects electrical activity associated with muscle contractions.

- Captures available muscle activity.
- Provides readings for signal processing.
- Explores recognition of intentional muscle contractions.

### 02 — Motion Detection (MPU6050)

The MPU6050 combines an accelerometer and gyroscope.

- Measures acceleration.
- Detects angular movement.
- Provides movement and orientation information.

### 03 — Embedded Processing (ESP32)

The ESP32 acts as the central controller.

- Receives sensor readings.
- Processes incoming information.
- Evaluates predefined input patterns.
- Generates corresponding control commands.

### 04 — Mobility Interface

The mobility-chair prototype demonstrates how processed input can be translated into mobility-control instructions.

- Alternative human-machine interaction.
- Sensor-based command generation.
- Assistive mobility demonstration.

---

# ⚙️ 05. SYSTEM ARCHITECTURE

```mermaid
sequenceDiagram
    participant U as User
    participant S as Wearable Sensors
    participant E as ESP32
    participant P as Processing Logic
    participant W as Mobility Prototype

    U->>S: Performs available intentional movement
    S->>E: Sends sensor readings
    E->>P: Transfers input information
    P->>P: Evaluates predefined patterns
    P->>E: Generates corresponding command
    E->>W: Sends mobility instruction
    W-->>U: Demonstrates prototype response
```

---

# 🧩 06. HARDWARE COMPONENTS

| Component                        | Purpose                        |
| -------------------------------- | ------------------------------ |
| ESP32                            | Embedded controller            |
| MyoWare 2.0                      | Muscle activity sensing        |
| MPU6050                          | Motion and orientation sensing |
| Mobility chair prototype         | Mobility-control demonstration |
| Supporting electronic components | Circuit integration            |

---

# ❤️ 07. THE HUMAN IMPACT



Spinal Neural Link explores potential applications in:

- **Paralysis support:** Alternative interaction methods for individuals with limited voluntary movement.
- **Assistive mobility:** Exploring sensor-based wheelchair-control interfaces.
- **Human-machine interaction:** Connecting biological signals with electronic systems.
- **Accessible engineering:** Designing technology around individual physical capabilities.

The system's suitability depends on the individual's remaining muscle activity, movement abilities and sensor configuration.

---

# 🏆 08. ACHIEVEMENTS



### 🥈 Second Place — TechnoInnovate

**Prize Money: ₹3,000**

Recognition for the development and presentation of the Spinal Neural Link project.

---

# 🚀 09. FUTURE POSSIBILITIES

Our future development goals include:

- Improving muscle activity detection.
- Enhancing signal filtering and input interpretation.
- Exploring additional control patterns.
- Improving wearable comfort and sensor placement.
- Introducing emergency-stop and command-validation mechanisms.
- Exploring alternative interfaces for individuals with little or no detectable muscle activity.
- Conducting structured usability and safety testing.

---

# 🌍 10. ENGINEERING WITH RESPONSIBILITY

Spinal Neural Link is an experimental assistive-technology prototype.

It does not restore damaged spinal nerves, reverse paralysis or provide medical treatment. sEMG-based control requires detectable muscle activity, and suitability for individuals with complete paralysis has not been established.

The prototype is not a clinically validated or certified mobility device. Real-world application would require extensive safety engineering, clinical evaluation and supervised testing.

---

# 💡 11. OUR PHILOSOPHY



### SPINAL NEURAL LINK

**Connecting Human Intent. Exploring New Possibilities.**



---

\<p align="center">   Built with a vision for more accessible assistive mobility. \</p>
