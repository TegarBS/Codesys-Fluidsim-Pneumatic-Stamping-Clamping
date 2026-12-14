# ⚙️ Automated Pneumatic Stamping & Clamping Station (CODESYS + FluidSIM)

![Cover Banner](docs/cover_banner.jpg)

![PLC](https://img.shields.io/badge/PLC-CODESYS%20V3.5%20(Soft--PLC)-005EB8?style=for-the-badge)
![Pneumatics](https://img.shields.io/badge/Simulation-Festo%20FluidSIM--P-0091DC?style=for-the-badge)
![OPC](https://img.shields.io/badge/Middleware-KEPServerEX%20V7%20(OPC%20DA)-2E7D32?style=for-the-badge)
![Protocol](https://img.shields.io/badge/Protocol-Modbus%20TCP%2FIP%20(Port%201502)-F57C00?style=for-the-badge)
![Language](https://img.shields.io/badge/Language-IEC%2061131--3%20Ladder%20Logic-1E3A8A?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

**Tags:** `codesys` • `festo-fluidsim` • `kepserverex` • `modbus-tcp` • `ladder-logic` • `hmi-visualization` • `pneumatics` • `virtual-commissioning`

An industrial manufacturing **Virtual Commissioning** case study simulating an **Automated Pneumatic Stamping & Clamping Station**. The system integrates **CODESYS V3** (IEC 61131-3 Ladder Diagram & operator HMI Visualization) with **Festo FluidSIM-P** (electro-pneumatic actuators and limit sensors) via **KEPServerEX V7** over **Modbus TCP/IP (Port 1502)**.

---

## 🎯 Key Engineering Features

* **Sequential Multi-Actuator Control (`A+ B+ [2s Dwell] B- A-`):** Clamps the workpiece rigidly before lowering the stamping cylinder, holds pressure for a calibrated **2.0-second dwell time (`T1`)**, retracts the stamp head, and releases the clamp only after safe home confirmation.
* **Position & Safety Interlocking:** Prevents the stamping cylinder (`RB`) from extending until the clamping cylinder (`RA`) is energized and confirmed in position, eliminating part slippage or tooling collision during pressing.
* **Anti-Chattering Set/Reset Memory (`GVL.Stamped`):** Latches cycle completion upon timer expiry (`T1.Q`) and resets only when the finished workpiece is removed from the jig (`GVL.Dummy_Sensor = FALSE`), preventing repeated stamping oscillation on the same part.
* **Fail-Safe Pneumatic Design:** Uses 5/2 single-solenoid spring-return directional valves so both cylinders automatically retract to safe home positions (`A0`, `B0`) upon `STOP` command or power loss.
* **Real-Time Co-Simulation & HMI:** Live bidirectional I/O exchange between CODESYS Soft-PLC, CODESYS Visualization, and Festo FluidSIM-P.

---

## 🧩 System Architecture & Communication

```text
+-----------------------------------+       Modbus TCP/IP       +-----------------------------------+
|            CODESYS V3             | <------ (Port 1502) ----> |          KEPServerEX V7           |
|  - Soft-PLC (PLC_PRG Ladder LD)   |    %IW0 (400001) Input    |  - Channel: Modbus_Festo          |
|  - CODESYS Visualization (HMI)    |    %QW0 (300001) Output   |  - Tags: Byte_In / Byte_Out       |
+-----------------------------------+                           +-----------------------------------+
                                                                                  ^
                                                                                  | OPC DA (PTC.KepwareServer)
                                                                                  v
                                                                +-----------------------------------+
                                                                |         Festo FluidSIM-P          |
                                                                |  - FluidSIM Out (Sensors A0..B1)  |
                                                                |  - FluidSIM In  (Solenoids RA/RB) |
                                                                +-----------------------------------+
