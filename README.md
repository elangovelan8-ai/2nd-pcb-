# 5V Linear Voltage Regulator Module (LM7805) with Reverse Polarity Protection

A compact, 2-layer DC-DC linear step-down power supply module based on the **LM7805** voltage regulator in a TO-220 package. It converts an unregulated DC input voltage (7.5V – 25V) into a regulated, low-noise +5.0V DC rail, complete with input Schottky diode reverse-polarity protection and output LED diagnostics.

---

## 📸 Design & 3D Previews

### 1. Circuit Schematic
<img width="2320" height="1635" alt="SCH_2nd_project_1-Sheet_1_2026-08-25" src="https://github.com/user-attachments/assets/a5056b90-7ceb-46d0-b974-36cf6c602f29" />

### 2. 2D PCB Layout (Top & Bottom Layer Routing)
<img width="2160" height="1324" alt="PCB_PCB1_2026-08-25" src="https://github.com/user-attachments/assets/60ba1137-262c-4548-95e9-0fb8e9c7c785" />

### 3. 3D Board Rendering
<img width="2160" height="1805" alt="3D_PCB1_2026-08-25" src="https://github.com/user-attachments/assets/4a873b60-e4ce-42c3-921a-4bf4dbea3067" />
---

## 🛠️ Practical Applications

* **Microcontroller & Development Board Powering:** Steps down 9V/12V/24V adapter rails to a stable +5V for Arduino Uno/Nano, ESP32, Raspberry Pi Pico, and STM32 boards.
* **Sensor & Actuator Interfacing:** Provides clean, low-ripple DC power for 5V analog sensors (gas sensors, ultrasonic distance sensors, current sensors) and 5V relay coils.
* **Automotive & Industrial Prototyping:** Regulates standard 12V / 24V vehicle battery and industrial control rails down to 5V logic levels with built-in reverse connection defense.
* **Benchtop Breadboard Power Supply:** Serves as a rugged, plug-and-play step-down module with screw-terminal wire connections for lab prototyping.

---

## 🔍 Component Functions & Working Principle

| Component | Designator | Value / Package | Detailed Functional Role |
| :--- | :--- | :--- | :--- |
| **Input Protection Diode** | `D1` | 1N5819WS (SOD-323 / SMA) | **Reverse Polarity Protection:** Prevents circuit damage if positive and ground input wires are swapped at `P1`. Schottky architecture ensures a minimal forward voltage drop (~0.3V). |
| **LM7805 Linear Regulator** | `U2` | TO-220-3 (Through-Hole) | **Core Voltage Regulation:** Steps down unregulated DC inputs (7.5V–25V) to a fixed +5.0V output rail. Features internal thermal shutdown and short-circuit current limiting. |
| **Input Screw Terminal** | `P1` | KF301-2P (5.08mm Pitch) | **DC Input Interface:** Secure screw-down terminal for raw DC power sources (Pin 1: $V_{\text{IN}}$, Pin 2: Ground). |
| **Output Screw Terminal** | `P2` | KF301-2P (5.08mm Pitch) | **Regulated DC Output Interface:** Delivers stabilized +5.0V to target loads/circuits (Pin 1: +5V, Pin 2: Ground). |
| **Input Filter Capacitor** | `C1` | 10µF (SMD 0805) | **Input Filtering & Decoupling:** Bypasses wire inductance, suppresses incoming supply ripple, and prevents regulator input oscillation. |
| **Output Filter Capacitor** | `C2` | 1µF (SMD 0805) | **Transient Stability:** Enhances loop stability and stabilizes output voltage during fast load-current step transients. |
| **Current Limiting Resistor** | `R1` | 1kΩ ±5% (SMD 0805) | **LED Bias Control:** Limits current through `U1` to ~3.0mA at 5V, ensuring long indicator lifespan without wasting power. |
| **Power Indicator LED** | `U1` | Red (SMD 0805) | **Visual Diagnostics:** Illuminates when the +5.0V output rail is energized. |

---

## ⚡ Technical Specifications

| Parameter | Specification | Notes |
| :--- | :--- | :--- |
| **Input Voltage Range ($V_{\text{IN}}$)** | 7.5V – 25V DC | 7.5V – 12V recommended for passive cooling |
| **Output Voltage ($V_{\text{OUT}}$)** | +5.0V DC (±2%) | Fixed regulated output |
| **Dropout Voltage ($V_{\text{drop}}$)** | ~2.0V | $V_{\text{IN}} \ge V_{\text{OUT}} + V_{\text{drop}} + V_{F(\text{diode})}$ |
| **Max Output Current** | Up to 1.5A | Requires external TO-220 heatsink if $P_D > 1.5\text{W}$ |
| **Reverse Voltage Protection** | Up to 40V DC | Handled by series Schottky diode `D1` |
| **PCB Dimensions** | 26.0 mm × 15.0 mm | Compact dual-layer FR-4 |
| **Layer Stackup** | 2-Layer (1.6mm thickness, 1 oz Cu) | Top & Bottom Solid GND polygon pours with thermal reliefs |

---

## 📦 Bill of Materials (BOM)

| Item | Designator | Description | Footprint / Package | Quantity |
| :--- | :--- | :--- | :--- | :--- |
| 1 | **U2** | LM7805 5V 1.5A Linear Voltage Regulator | TO-220-3 | 1 |
| 2 | **D1** | 1N5819WS / SS34 40V Schottky Diode | SOD-323 / SMA | 1 |
| 3 | **P1, P2** | 2-Pin Screw Terminal Block (5.08mm) | KF301-2P (THT) | 2 |
| 4 | **C1** | Multilayer Ceramic Capacitor (10µF, ≥35V) | SMD 0805 | 1 |
| 5 | **C2** | Multilayer Ceramic Capacitor (1µF, ≥10V) | SMD 0805 | 1 |
| 6 | **R1** | Thick Film Chip Resistor (1kΩ, 5%) | SMD 0805 | 1 |
| 7 | **U1** | Red Surface Mount LED | SMD 0805 | 1 |

---

## 🌡️ Thermal & Operational Considerations

Linear regulators drop excess voltage as heat: 
$$P_D = (V_{\text{IN}} - V_{\text{OUT}}) \times I_{\text{OUT}}$$

* **At 9V–12V Input:** The board can supply up to **200mA – 300mA** without an external heatsink.
* **At 24V Input:** Operating at loads above **100mA** produces over 1.9W of heat. Bolt a standard clip-on aluminum heatsink to the TO-220 metal tab to prevent thermal shutdown.
