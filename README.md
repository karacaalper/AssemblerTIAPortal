# TIA Portal & Factory I/O Assembler System

This repository is a comprehensive automation project covering PLC control algorithms, HMI interface designs developed in **Siemens TIA Portal V20**, and how to test and simulate this system with **S7-PLCSIM** and **Factory I/O** without physical hardware.

---

## 📋 Table of Contents
1. [Project Overview and System Architecture](#-project-overview-and-system-architecture)
2. [Requirements and Software Versions](#-requirements-and-software-versions)
3. [Installation and Opening the Project](#-installation-and-opening-the-project)
4. [Virtual Simulation Steps with PLCSIM](#-virtual-simulation-steps-with-plcsim)
5. [HMI Simulation and Communication Settings](#-hmi-simulation-and-communication-settings)
6. [I/O List and Memory (Tag) Map](#-io-list-and-memory-tag-map)
7. [Safety, Emergency Stop, and Fault Scenarios](#-safety-emergency-stop-and-fault-scenarios)
8. [Common Errors and Solutions](#-common-errors-and-solutions)
9. [Future Improvements and Contributing](#-future-improvements-and-contributing)

---

## 🏗️ Project Overview and System Architecture

This project is designed to manage industrial automation and assembly processes in a safe, modular, and traceable structure.

- **Controller (PLC):** Siemens SIMATIC S7-1200 Series (e.g., `CPU 1215C DC/DC/DC`)
- **Operator Panel (HMI):** Siemens SIMATIC TP700 Comfort / KTP Series
- **3D Virtual Factory Environment:** Factory I/O (Assembler Scene)
- **Programming Languages:** Ladder Logic (LAD), Function Block Diagram (FBD), and Structured Control Language (SCL)
- **Communication Protocol:** PROFINET / Industrial Ethernet (TCP/IP)

### Core Functions
- **Automatic and Manual Operating Modes:** The system can operate step-by-step with operator intervention (**Manual**) or continuously based on sensor feedback (**Automatic**).
- **Edge Triggering and Memory Management:** Sensor transitions are stabilized using rising/falling edge (`P` / `N`) triggers and `SR` / `RS` flip-flop blocks.
- **Timer and Counter Controls:** Process delays (`TON`, `TOF`) and part/assembly counts (`CTU`) are stored in retentive data blocks (`DB`).

---

## 💻 Requirements and Software Versions

To open and simulate the project smoothly, make sure the following software components are installed on your system:

| Software / Component | Recommended Version | Description |
| :--- | :--- | :--- |
| **TIA Portal (STEP 7 Professional)** | V20 (or compatible newer version) | Required to open, edit, and compile the PLC program. |
| **WinCC Comfort / Advanced** | V20 | Required to view and simulate HMI screens. |
| **S7-PLCSIM** | V20 | Required to run a virtual PLC CPU without physical hardware. |
| **Factory I/O** | Latest compatible version | Used for 3D virtual plant and assembler process simulation. |
| **Operating System** | Windows 10 / 11 Pro (64-bit) | At least 16 GB RAM and an SSD are recommended. |

---

## 🚀 Installation and Opening the Project

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)[YOUR_USERNAME]/[YOUR_REPOSITORY].git
   ```
   *(Alternatively, click **Code > Download ZIP** on GitHub and extract the archive to a local folder.)*
2. **Launch TIA Portal:**
   - Double-click the `.ap20` project file inside the extracted folder to open it.
   - If the project is shared as an archive (`.zap20`), open TIA Portal and select **Project > Retrieve** to unpack it into your target directory.
3. **Compile Hardware and Software:**
   - Right-click the PLC device in the **Project Tree**.
   - Select **Compile > Hardware and software (only changes)** and verify that there are no errors.

---

## 🧪 Virtual Simulation Steps with PLCSIM

Follow these steps to test the full control logic without a physical PLC:

### 1. Start the Simulation
1. Select **PLC_1** in the TIA Portal **Project Tree**.
2. Click the **Start simulation** icon on the top toolbar or navigate to **Online > Simulation > Start**.
3. Confirm (**OK**) in the warning dialog that other online interfaces will be disabled.
4. **S7-PLCSIM** opens automatically and initializes a virtual controller.

### 2. Download the Program to the Virtual PLC
1. In the **Extended download to device** dialog:
   - **Type of the PG/PC interface:** `PN/IE`
   - **PG/PC interface:** `PLCSIM`
2. Click **Start search**. Once the virtual PLC appears in the list, select it and click **Load**.
3. Review the **Load preview** dialog, check **Start module** on the final step, and click **Finish**.
4. Confirm that the **RUN** LED on S7-PLCSIM turns solid green.

### 3. Simulate Sensors and Inputs (SIM Table)
1. Expand the S7-PLCSIM interface (*Switch to project view* / SIM Table view).
2. Open a new table under **SIM Tables** and click **Load project tags** to import input/output tags from TIA Portal.
3. Check boxes in the **Modify value** column to simulate button presses or sensor triggers.
4. Open `OB1` or the relevant `FC`/`FB` blocks in TIA Portal and click **Monitoring on/off** (glasses icon) to observe live power flow (green lines).

> **💡 Tip (Factory I/O 3D Simulation):** When testing with **Factory I/O**, ensure the communication block/template for S7-1200 is enabled in your project, map Factory I/O inputs and outputs to the matching PLC addresses (`%I` / `%Q`), and set the Factory I/O driver to **Siemens S7-1200/S7-1500** (`PLCSIM`).

---

## 🖥️ HMI Simulation and Communication Settings

You can test the operator panel alongside the PLC simulation:

1. **Check the PG/PC Interface:**
   - Open Windows Control Panel > **Set PG/PC Interface (32-bit)**.
   - With `S7ONLINE (STEP 7)` selected as the Access Point, set the interface parameter assignment to **`PLCSIM.TCPIP.1`**. *(If skipped, the HMI cannot communicate with the virtual PLC and displays `###` on fields.)*
2. **Start HMI Runtime:**
   - Select **HMI_1** in the TIA Portal **Project Tree**.
   - Click **Start simulation** on the toolbar.
   - Use the **WinCC Runtime** window to test buttons, monitor alarms, and inspect process values.

---

## 🔌 I/O List and Memory (Tag) Map

Use this reference table when triggering inputs or mapping tags during simulation:

| Symbolic Name | Address | Data Type | Description |
| :--- | :--- | :--- | :--- |
| `I_Start_Button` | `%I0.0` | `Bool` | Pushbutton to start automatic mode |
| `I_Stop_Button` | `%I0.1` | `Bool` | Normal stop pushbutton (NC) |
| `I_Emergency_Stop` | `%I0.2` | `Bool` | Emergency stop mushroom button (NC) |
| `I_Sensor_Entry` | `%I0.3` | `Bool` | Entry zone part detection sensor |
| `I_Sensor_Exit` | `%I0.4` | `Bool` | Exit zone part detection sensor |
| `Q_Conveyor_Motor` | `%Q0.0` | `Bool` | Main conveyor motor contactor |
| `Q_Alarm_Beacon` | `%Q0.1` | `Bool` | Fault and warning stack light |
| `M_System_Ready` | `%M0.0` | `Bool` | System ready status flag |

*(Note: Update this table to match the exact addresses used in your project.)*

---

## 🛡️ Safety, Emergency Stop, and Fault Scenarios

- **Fail-Safe Logic:** Emergency Stop (`E-Stop`) and Stop pushbuttons are programmed with a **Normally Closed (NC)** philosophy to protect against wire breaks. Set `%I0.1` and `%I0.2` to `TRUE` (`1`) in simulation before starting the sequence.
- **Timeout Protection:** If an actuator or conveyor runs and does not reach the expected sensor feedback within the configured timeout, the system stops safely and raises a corresponding fault code on the HMI.
- **Alarm Reset:** After clearing the fault condition, trigger a **Reset** signal from the HMI or control input before resuming operation.

---

## 🔧 Common Errors and Solutions

- **Issue:** *"Failed to start simulation"* when launching PLCSIM.
  - **Solution:** A leftover background PLCSIM process may be running. End `Siemens.Simatic.PlcSim...` tasks in Task Manager and try again.
- **Issue:** Numeric fields on the HMI show `###`.
  - **Solution:** The HMI is not connected to PLCSIM. Verify **Set PG/PC Interface** is set to `PLCSIM.TCPIP.1` and the HMI **Connections** access point is `S7ONLINE`.
- **Issue:** Outputs do not energize when pressing `Start`.
  - **Solution:** Confirm that NC safety/stop inputs (`%I0.1`, `%I0.2`) are set to `TRUE` (`1`) in the simulation table and no active fault latch is blocking start.

---

## 🤝 Future Improvements and Contributing

- [ ] Add SCADA data logging and SQL database integration.
- [ ] Add remote monitoring and diagnostics documentation.
- [ ] Add cycle time and throughput analytics screens on the HMI.

Contributions are welcome via **Pull Requests**, and bug reports or suggestions can be submitted through **Issues**.
