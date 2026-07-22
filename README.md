🚗Automotive Multi-ECU System via CAN Bus

A hardware-in-the-loop distributed Electronic Control Unit (ECU) network designed on a custom PCB, simulating real-time automotive communication using the Controller Area Network protocol.

📌Project Overview

This project demonstrates the design, PCB layout, and software implementation of a 3-node automotive ECU network using STM32F103C8T6 microcontrollers. The system communicates via the CAN Bus protocol to simulate a distributed vehicle control system, featuring real-time data transmission, hardware message filtering, threshold monitoring, and automated safety alerts.
<img width="842" height="487" alt="image" src="https://github.com/user-attachments/assets/18cabce4-3ac9-4528-8e03-86bf9d376543" />

⚙️Key Features & System Architecture

1. ECU 1 – Sensor / Telemetry Node
   
Reads simulated vehicle speed via an analog potentiometer using ADC.

Encapsulates data into standard CAN frames and transmits them across the bus at fixed intervals.

2. ECU 2 – Cluster Display & Logic Controller
   
Receives speed frames via Hardware CAN Acceptance Filters to minimize CPU overhead.

Renders real-time vehicle speed on an LCD display.

Monitors speed against a predefined safety threshold.

Sends an alarm trigger frame over the CAN bus if an overspeed condition is detected.

3. ECU 3 – Actuator & Safety Node
   
Filters and receives alarm trigger messages from ECU 2.

Activates a hardware buzzer alert immediately upon receiving overspeed signals.

🛠️ Hardware & Tools

Microcontrollers: 3× STM32F103C8T6 ("Blue Pill")

Transceivers: CAN Transceiver Modules (MCP2551)

Peripherals: Potentiometer, LCD Screen, Active Buzzer

PCB Design: Altium Designer

IDE & Toolchain: STM32CubeIDE, C/C++

Drivers/Libraries: STM32 Hardware Register Level & HAL Library

<img width="650" height="600" alt="image" src="https://github.com/user-attachments/assets/2fc9ec5b-65d4-4feb-bdc7-eaf4c0502f8a" />


🚀Getting Started

Prerequisites

STM32CubeIDE installed.

ST-Link V2 programmer.

Custom hardware board (or 3 Blue Pill boards wired via CAN transceivers with 120Ω termination resistors at both bus ends).

⚙️Installation & Flashing

Clone this repository:

git clone https://github.com/Vanchinh-k4/ECU-CanBus.git

Open STM32CubeIDE and import the firmware projects for ECU_1, ECU_2, and ECU_3.

Compile and flash each project to its respective STM32F103 board using ST-Link:

Load ECU_1_Sensor into ECU-1.

Load ECU_2_Display into ECU-2.

Load ECU_3_Actuator into ECU-3.

Power up the system and turn the potentiometer to simulate vehicle acceleration.
