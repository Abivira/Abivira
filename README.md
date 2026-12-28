# Hi, I'm Abiviraa K B

Robotics engineering student in Chennai, India. I design PCBs in KiCad and EasyEDA, and I also build robotics simulations.

I take small paid PCB design work: schematic and layout, PCB review and fixes.

**Open to freelance work** | abiviraakb@gmail.com | Chennai, India

## Tools I use

KiCad 10, EasyEDA, Proteus | ROS 2 Jazzy, Gazebo (gz sim), Nav2, RViz, URDF/xacro | ESP32, RP2040, STM32, Arduino | SolidWorks

## Projects

### RP2040 CAN-FD Industrial Edge Node (PCB design)
A controller board built around the RP2040 with CAN-FD, wide-input industrial power and on-board current/voltage telemetry.
What I built: the full schematic and PCB in KiCad 10, from part selection to fab files. RP2040 with QSPI flash, TCAN332 CAN-FD transceiver with termination, reverse-polarity protection, AP63203 buck plus AP2112 LDO rails, INA226 power monitor on a 10 mOhm shunt, screw-terminal IO. Delivered with BOM, schematic PDF, 3D renders and an engineering report.
Stack: KiCad 10, RP2040, CAN-FD, INA226

[RP2040 CAN-FD node](https://raw.githubusercontent.com/Abivira/PCB-Design-2/main/RP2040-CANFD-Industrial-Node-3D-Iso.png)

Repo: https://github.com/Abivira/PCB-Design-2

### ESP32 Alcohol Odor Detector Board (PCB design)
A single board that replaces the breadboard wiring of my diploma project: alcohol sensing, motor cutoff and GPS on one PCB.
What I built: schematic and layout of a 110 x 80 mm board in KiCad 10. ESP32-WROOM-32 with USB-C and CH340C programming, MQ-3 sensor with divider and calibration trimpot, L298N motor driver with flyback diodes, NEO-6M GPS socket, 12 V AC/DC input through bridge rectifier, buck converter and LDO, buzzer and hazard-light outputs. Pin map matches the firmware.
Stack: KiCad 10, ESP32, MQ-3, L298N, NEO-6M

[ESP32 alcohol detector](https://raw.githubusercontent.com/Abivira/PCB--Alcohol-Odor-Detector/main/ESP32-Alcohol-Odor-Detector-3D-Iso.png)

Repo: https://github.com/Abivira/PCB--Alcohol-Odor-Detector

### IoT Cemetery Management System (embedded)
ESP32 system that detects whether a burial plot is occupied, reads the grave's RFID tag and reports its GPS location.
What I built: the circuit and the Arduino firmware for ultrasonic occupancy sensing, RC522 RFID, NEO-6M GPS, buzzer alert and optional cloud dashboard.
Stack: ESP32, Arduino, RFID, GPS, IoT cloud

Repo: https://github.com/Abivira/IoT-Cemetery-Abiviraa

## Also on GitHub
PartsPilot, an AI hardware sourcing app built for the PayPal AI Hackathon 2026: https://github.com/Abivira/PartsPilot

## Get in touch
abiviraakb@gmail.com
