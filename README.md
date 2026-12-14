# ⚙️ Automated Pneumatic Stamping & Clamping Station (CODESYS + FluidSIM)

<img width="740" height="508" alt="Screenshot 2026-12-14 131345" src="https://github.com/user-attachments/assets/45d55bdc-45cc-439d-b911-92d6fe230975" />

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
```

---

## 🔧 Electro-Pneumatic Circuit & I/O Mapping

### 1. Festo FluidSIM Schematic
* **Clamping Unit (Cylinder A):** Double-acting cylinder with reed limit switches `A0` (retracted) and `A1` (extended), driven by 5/2 single-solenoid spring-return valve `RA`.
* **Stamping Unit (Cylinder B):** Double-acting cylinder with reed limit switches `B0` (retracted) and `B1` (extended), driven by 5/2 single-solenoid spring-return valve `RB`.

<img width="1047" height="753" alt="ElektroPneu" src="https://github.com/user-attachments/assets/3582b21c-1982-444d-a222-e1e7420b7e61" />


### 2. I/O & Global Variable List (`GVL`) Mapping

| Interface / Pin | CODESYS Variable (`GVL`) | Data Type | Function Description |
| :--- | :--- | :--- | :--- |
| **HMI Button** | `GVL.HMI_Start` / `GVL.HMI_Stop` | `BOOL` | Cycle Start (NO) and Stop (NC) controls on HMI |
| **HMI Switch** | `GVL.Dummy_Sensor` | `BOOL` | Simulated part-present sensor on the clamping jig |
| **Internal Flag** | `GVL.State_On` | `BOOL` | Self-holding system active (`RUN`) status bit |
| **Internal Flag** | `GVL.Stamped` | `BOOL` | Set/Reset latch indicating 2 s stamping cycle completion |
| **FluidSIM Out.1** | `GVL.Bool_In.1` | `BOOL` | Clamping cylinder home limit switch (`A0`) |
| **FluidSIM Out.2** | `GVL.Bool_In.2` | `BOOL` | Clamping cylinder extended limit switch (`A1`) |
| **FluidSIM Out.3** | `GVL.Bool_In.3` | `BOOL` | Stamping cylinder home limit switch (`B0`) |
| **FluidSIM Out.4** | `GVL.Bool_In.4` | `BOOL` | Stamping cylinder extended limit switch (`B1`) |
| **FluidSIM In.0** | `GVL.Bool_Out.0` | `BOOL` | Solenoid coil `RA` — Clamping cylinder extend (`A+`) |
| **FluidSIM In.1** | `GVL.Bool_Out.1` | `BOOL` | Solenoid coil `RB` — Stamping cylinder extend (`B+`) |
| **Timer Block** | `T1` (`TON`, `PT := T#2S`) | `TON` | 2.0-second stamping dwell timer |

---

## 📊 Sequential Timing Diagram (`A+ B+ Dwell B- A-`)

<img width="1920" height="1080" alt="Timing Diagram" src="https://github.com/user-attachments/assets/5d36195d-bd8a-4af7-9422-35b0c5c5fd46" />


1. **System Start (`State ON`):** Pressing `Start Auto` latches `GVL.State_On`.
2. **Part Detection (`Sensor Item`):** Placing a part on the jig activates `GVL.Dummy_Sensor`.
3. **Clamping (`Cyl A Clamp` / `A+`):** Solenoid `RA` energizes; Cylinder A extends from `A0` to `A1` and holds the workpiece.
4. **Stamping & Dwell (`Cyl B Stamp` / `B+`):** Solenoid `RB` energizes; Cylinder B extends to press the part while timer `T1` counts **2.0 seconds** (`Stamping Duration`).
5. **Retract & Release (`B-` then `A-`):** Once `T1` finishes, `GVL.Stamped` latches (`SET`), de-energizing `RB` (`B-`). After `B0` confirms safe retraction, `RA` de-energizes (`A-`). Removing the part resets `GVL.Stamped` (`RESET`) for the next cycle.

---

## 💻 CODESYS Ladder Logic (`PLC_PRG`)

### Rung 1–3: System Latching, Clamping (`A+`), and Interlocked Stamping (`B+`)
<img width="651" height="293" alt="image" src="https://github.com/user-attachments/assets/5cda4843-e430-4c8e-9dc1-df97fcc75578" />


### Rung 4–5: Stamping Dwell Timer (`T1`) and Cycle Latch Reset
<img width="651" height="143" alt="image" src="https://github.com/user-attachments/assets/a7b18601-7862-4a0f-b481-63671bfff7fd" />


---

## 🖥️ Operator HMI & Live Co-Simulation

### Operator Panel (`CODESYS Visualization` — Standby State)
<img width="395" height="256" alt="image" src="https://github.com/user-attachments/assets/adf9cad9-ba16-42b5-8574-43cc07937c77" />


### Real-Time Integrated Simulation (`CODESYS HMI` + `Festo FluidSIM-P`)
<img width="931" height="554" alt="Screenshot 2026-12-14 131330" src="https://github.com/user-attachments/assets/8c70b5bb-aefc-4f38-a622-d7952eb124cb" />


---

## 🚀 How to Run the Simulation

1. **Start KEPServerEX V7:** Load the OPC configuration channel (`Modbus_Festo`) mapping `Byte_In` (`400001`) and `Byte_Out` (`300001`) over **Modbus TCP/IP Port 1502**.
2. **Open Festo FluidSIM-P:** Open `fluidsim_project/Stamping_Clamping_Station.ct`, verify OPC server selection (`PTC.KepwareServer`), and press **Play (`F9`)**.
3. **Run CODESYS V3:** Open `codesys_project/TesFix2.project`, ensure **CODESYS Control Win V3** is running, click **Login (`Alt + F8`)**, and press **Start (`F5`)**.
4. **Operate via HMI:** Open the `Visualization` tab, toggle **Start Auto**, and activate **Dummy ItemSensor** to observe the automated clamping and stamping cycle.

---

## 📁 Repository Structure

```text
codesys-fluidsim-pneumatic-stamping-clamping/
├── README.md
├── LICENSE
├── codesys_project/
│   ├── TesFix2.project
│   └── Ladder_Diagram.pdf
├── fluidsim_project/
│   ├── Stamping_Clamping_Station.ct
│   └── Rangkaian_Elektro_Pneumatik.pdf
└── docs/
    ├── cover_banner.jpg
    ├── electropneumatic_schematic.png
    ├── ladder_rung1_3.png
    ├── ladder_rung4_5.png
    ├── hmi_idle.png
    ├── timing_diagram.png
    ├── simulation_live.png
    └── Portofolio_Stamping_Clamping_Otomatis_CODESYS_FluidSIM.pdf
```

---

## 👤 Author

**Tegar Bayu Segara** — S1 Electrical Engineering, Universitas Sebelas Maret  
Focus: Industrial Automation, PLC/HMI Programming, & Virtual Commissioning

---

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.
