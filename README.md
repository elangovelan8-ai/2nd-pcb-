# 2nd-pcb-project
# 5V Linear Voltage Regulator Module (LM7805)

A compact, 2-layer DC-DC linear step-down power supply module based on the **LM7805** voltage regulator. It converts an unregulated DC input voltage ($7.5\text{V} - 25\text{V}$) into a stable, low-noise $+5.0\text{V}$ DC output rail.

---

## 📸 Design & 3D Previews

### 1. Circuit Schematic
<img width="2320" height="1635" alt="SCH_2nd_project_1-Sheet_1_2026-08-22" src="https://github.com/user-attachments/assets/3b8fb89d-9516-482d-9d98-fe2106dc48d3" />

### 2. 2D PCB Layout (Top & Bottom Layer Routing + Solid GND Plane)
<img width="2160" height="1324" alt="PCB_PCB1_2026-08-22" src="https://github.com/user-attachments/assets/cf4e81e7-56ba-4e2d-a50f-f034c638126f" />

### 3. 3D Board Rendering
<img width="2160" height="1536" alt="3D_PCB1_2026-08-22" src="https://github.com/user-attachments/assets/4fc79b4f-92cf-4048-9233-a01a1cb7991e" />
---

## 🔍 Component Functions & Working Principle

| Component | Designator | Value / Package | Detailed Functional Role |
| :--- | :--- | :--- | :--- |
| **LM7805 Linear Regulator** | `U2` | TO-220-3 | **Core Voltage Regulation:** Steps down the higher DC input voltage ($7.5\text{V} - 25\text{V}$) to a fixed $+5.0\text{V}$ output using internal reference and feedback circuits. Features internal thermal overload and short-circuit current-limiting protection. |
| **Input Screw Terminal** | `P1` | KF301-2P (5.08mm) | **DC Input Interface:** Provides a secure, mechanical screw-down connection for external unregulated DC power sources (Pin 1: $V_{\text{IN}}$, Pin 2: Ground). |
| **Output Screw Terminal** | `P2` | KF301-2P (5.08mm) | **Regulated DC Output Interface:** Supplies the stabilized $+5.0\text{V}$ rail to external loads, microcontrollers, or breadboards (Pin 1: $+5\text{V}$, Pin 2: Ground). |
| **Input Filter Capacitor** | `C1` | $10\,\mu\text{F}$ (SMD 0805) | **Input Filtering & Decoupling:** Absorbs input voltage spikes, counters lead inductance from long input wires, and prevents high-frequency oscillation at the regulator's input pin. |
| **Output Filter Capacitor** | `C2` | $1\,\mu\text{F}$ (SMD 0805) | **Transient Response & Stability:** Improves loop stability and transient load response, smoothing out rapid voltage drops during sudden load current spikes. |
| **Current Limiting Resistor** | `R1` | $1\,\text{k}\Omega$ (SMD 0805) | **LED Protection:** Limits forward current through `U1` to safe operational levels ($\approx 3\text{ mA}$ at $+5\text{V}$), protecting the LED from burning out. |
| **Power Indicator LED** | `U1` | Red (SMD 0805) | **Visual Diagnostics:** Illuminates when the $+5.0\text{V}$ output rail is active, giving immediate visual feedback that the board is powered and regulating. |

---

## ⚡ Technical Specifications

| Parameter | Value |
| :--- | :--- |
| **Input Voltage Range ($V_{\text{IN}}$)** | $7.5\text{V} - 25\text{V}$ DC |
| **Regulated Output Voltage ($V_{\text{OUT}}$)** | $+5.0\text{V} \pm 2\%$ |
| **Dropout Voltage ($V_{\text{drop}}$)** | $\approx 2.0\text{V}$ |
| **Max Output Current ($I_{\text{OUT}}$)** | Up to $1.5\text{A}$ (requires heatsink for high dissipation) |
| **PCB Dimensions** | $26.0\text{ mm} \times 15.0\text{ mm}$ |
| **PCB Layer Stackup** | 2-Layer FR-4, $1.6\text{ mm}$ thickness, $1\text{ oz}$ Copper |
| **Ground Plane** | Dual-sided Solid GND polygon pour with thermal reliefs |

---

## 📦 Bill of Materials (BOM)

| Designator | Description | Value / Part | Footprint / Package | Quantity |
| :--- | :--- | :--- | :--- | :--- |
| **U2** | Linear Voltage Regulator IC | `LM7805CT` / `L7805` | TO-220-3 (Through-Hole) | 1 |
| **P1** | 2-Pin Screw Terminal Block (Input) | `KF301-2P` / `WJ500V` | 5.08mm Pitch THT | 1 |
| **P2** | 2-Pin Screw Terminal Block (Output) | `KF301-2P` / `WJ500V` | 5.08mm Pitch THT | 1 |
| **C1** | Ceramic / Tantalum Capacitor | $10\,\mu\text{F}$ | SMD 0805 | 1 |
| **C2** | Ceramic Capacitor | $1\,\mu\text{F}$ | SMD 0805 | 1 |
| **R1** | Thick Film Chip Resistor | $1\,\text{k}\Omega \pm 5\%$ | SMD 0805 | 1 |
| **U1** | Surface Mount Indicator LED | Red LED | SMD 0805 | 1 |
---

## 🛠️ Fabrication & Thermal Notes

- **Manufacturing Compatibility:** JLCPCB standard 2-layer process with standard HASL finish.
