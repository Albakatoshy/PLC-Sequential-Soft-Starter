# Advanced Sequential Soft Starter Management System (SS SMS)

## 📌 Project Overview
This project contains the logic and control programming for an advanced Sequential Soft Starter Management System (SS SMS) developed using a SIMATIC S7 PLC. The system autonomously governs a four-stage operational sequence, ensuring safe and precise load transitions within an industrial environment. 

The core control logic is engineered as a robust state machine within the main program cycle (OB1), integrating strict timing intervals, comprehensive safety interlocks, and maintenance functionalities.

## 🎥 Project Simulation & Demo
To see the PLC logic in action, watch the system simulation:
* **[▶️ Watch the SIMATIC Simulation Video](https://drive.google.com/file/d/1BaZT_OI3DVMJ8i1In9rBP0h85les3fXZ/view?usp=drive_link)**

## ⚙️ System Architecture
The system operates sequentially through four distinct phases (**M1, M2, M3, M4**). Each phase utilizes a structured, 3-step state machine:
1. **Decide:** System evaluates preconditions and safety interlocks before proceeding.
2. **Ramp:** A 10-second transitional phase controlled via `S_PULSE` timers.
3. **Cool:** A 1-minute settling phase controlled via `S_PULSE` timers before the next stage is enabled.

## 🛡️ Key Features & Interlocks
* **Precision Timing:** Automated management of ramping and cooling intervals to prevent mechanical or electrical stress on the connected loads.
* **Individual Overload Protection:** Dedicated Overload (OL) trip monitoring for each specific motor/load stage (M1-M4).
* **Global Safety Controls:** Integrated System Fault monitoring and a global Emergency Stop pushbutton that instantly halts the execution sequence.
* **Maintenance Mode:** A dedicated maintenance bypass capability specifically engineered for the M3 phase, complete with visual indicator lamps.
* **Execution Tracking:** Automated cycle-counting logic to track system runs, complete with a manual reset function.

## 🛠️ Technologies & Tools
* **Hardware/Platform:** SIMATIC S7 PLC
* **Programming Language:** Ladder Logic (LAD)
* **Key Components:** S_PULSE Timers, Up-Counters, Organization Block 1 (OB1)

## 📂 Repository Structure
```text
├── docs/
│   └── network_logic_diagrams.pdf    # PLC network and block logic documentation
├── src/                              # Step 7 / TIA Portal project files
└── README.md
