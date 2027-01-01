<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=wave&height=260&color=0:0F2027,50:203A43,100:2C5364&text=Corentin%20Kervagoret&fontColor=FFFFFF&fontAlign=50&fontAlignY=40&fontSize=48&desc=Electronics%20Design%20%26%20Embedded%20Systems&descAlign=50&descAlignY=70&animation=fadeIn" alt="Corentin Kervagoret - Electronics Design & Embedded Systems Hero Banner" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&pause=1200&color=00D8FF&center=true&vCenter=true&width=750&lines=Electronics+Design+%7C+KiCad+PCB+%7C+CAN+FD;FPGA+Logic+in+VHDL+%7C+STM32+Firmware;Robotics+%26+Embedded+Systems+Enthusiast;Turning+ideas+into+moving+systems" alt="Typing introduction" />
</p>

<p align="center">
  Exploring • Tech Stack • Projects • Learning • Stats • Highlights
</p>

---

# Hi, I'm Corentin 👋

Electronics design & embedded systems enthusiast • **5th-year engineering student at EFREI Paris**, majoring in **Embedded Systems & Robotics**.

🎯 Currently seeking a **6-month final-year internship starting March–April 2027 in the Paris area**:
**#1 Electronics design** — schematics, **KiCad PCB** routing, component selection, board bring-up.
**#2 FPGA design** — **VHDL** IP development on Xilinx.
Also open to embedded systems roles combining board design, firmware and integration.

---

## 🔭 What I'm Exploring

- **Electronics design with KiCad** — custom PCBs, power stages, manufacturability (JLCPCB / LCSC)
- **CAN FD motor control** — daisy-chained stepper drivers, closed-loop control with magnetic encoders
- **FPGA logic in VHDL** — modular IPs (UART, SPI, I2C, Ethernet), testbenches, Vivado
- **Autonomous robotics** — distributed Raspberry Pi / STM32 architecture, odometry, strategy
- **Embedded Linux & ROS 2** — Buildroot, Yocto, node orchestration
- **Rapid prototyping in a FabLab** — laser cutter, CNC, 3D printing, PCB fabrication

---

## 🚀 Recent Projects

### 🦾 EduArm — CAN FD Stepper Motor Driver ⭐

My final-year team project: **EduArm**, an educational robotic arm. My part is the **motor driver board and its firmware**, designed end to end.

- **Custom PCB designed in KiCad** — 4 layers, **42.3 × 42.3 mm**, mounts directly on a **NEMA 17** stepper motor
- **STM32G431** (Cortex-M4F, FDCAN) + **TMC2209** stepper driver (up to 1/256 microstepping, StallGuard) + **AS5047P 14-bit** magnetic encoder over SPI
- **Daisy-chained CAN FD** up to **5 Mbit/s** and **24 V** power through XT30 connectors, DIP-selectable CAN address, switchable 120 Ω termination
- **Firmware in C**: closed-loop stepper control, homing, ramps, PID, and a custom CAN FD protocol (motion, status and error frames)

🔗 Board: https://github.com/EduArmProject/eduarm-motor-driver-pcb
🔗 Firmware: https://github.com/EduArmProject/eduarm-motor-driver-firmware
🔗 Organization: https://github.com/EduArmProject

**Stack:** KiCad • STM32G431 • C • CAN FD • SPI • UART • JLCPCB/LCSC

---

### 🤖 EFROBOT — French Robotics Cup Robot

Autonomous competition robot built with the EFREI robotics club, in the [EFROBOT](https://github.com/EFROBOT) organization. My part includes the **robot's main PCB**, which I designed.

- **Robot PCB designed in KiCad** around a **Nucleo-L476RG**: **TMC2209** stepper drivers, H-bridge, encoder inputs, 12 V power stage with 5 V / 3.3 V rails, fuses and emergency stop — schematic, routing, assembly and bring-up on the real robot
- **Low-level code in C** on **STM32L476**: motor control, odometry, sensors and actuators
- **Main unit in Python** on **Raspberry Pi**: strategy, lidar, camera, communication with the STM32
- Distributed Raspberry Pi / STM32 architecture, integrated and tested on the real robot

🔗 Robot PCB: https://github.com/EFROBOT/efrobot-pcb/tree/main/pcb-robot
🔗 Low-level: https://github.com/EFROBOT/STM32_EFROBOT
🔗 Main unit: https://github.com/EFROBOT/robot-main

**Stack:** KiCad • C • Python • STM32 • Raspberry Pi • Lidar • Computer Vision

---

## 🧰 Tech Stack & Tools

### Languages

![C](https://img.shields.io/badge/C-00599C?logo=c&logoColor=white&style=for-the-badge)
![C++](https://img.shields.io/badge/C++-00599C?logo=c%2B%2B&logoColor=white&style=for-the-badge)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white&style=for-the-badge)
![VHDL](https://img.shields.io/badge/VHDL-783CBD?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-007396?logo=openjdk&logoColor=white&style=for-the-badge)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white&style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black&style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white&style=for-the-badge)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white&style=for-the-badge)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white&style=for-the-badge)

### Frameworks & Libraries

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white&style=for-the-badge)
![Vue.js](https://img.shields.io/badge/Vue.js-4FC08D?logo=vuedotjs&logoColor=white&style=for-the-badge)

### Embedded / Platforms

![Raspberry Pi](https://img.shields.io/badge/Raspberry%20Pi-A22846?logo=raspberrypi&logoColor=white&style=for-the-badge)
![STM32](https://img.shields.io/badge/STM32-03234B?logo=STMicroelectronics&logoColor=white&style=for-the-badge)
![ESP32](https://img.shields.io/badge/ESP32-000000?style=for-the-badge)
![Arduino](https://img.shields.io/badge/Arduino-00979D?logo=arduino&logoColor=white&style=for-the-badge)
![FPGA Xilinx](https://img.shields.io/badge/FPGA%20Xilinx-880000?style=for-the-badge)
![ROS 2](https://img.shields.io/badge/ROS%202-22314E?logo=ros&logoColor=white&style=for-the-badge)
![BuildRoot](https://img.shields.io/badge/BuildRoot-023B61?logo=buildroot&logoColor=white&style=for-the-badge)
![Yocto](https://img.shields.io/badge/Yocto-2B2D42?style=for-the-badge)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black&style=for-the-badge)

### Protocols & Communication

![CAN FD](https://img.shields.io/badge/CAN%20FD-005A9C?style=for-the-badge)
![UART](https://img.shields.io/badge/UART-4A90D9?style=for-the-badge)
![SPI](https://img.shields.io/badge/SPI-6C63FF?style=for-the-badge)
![I2C](https://img.shields.io/badge/I2C-00B4D8?style=for-the-badge)
![Ethernet](https://img.shields.io/badge/Ethernet-005F73?style=for-the-badge)

### Tools & Workflow

![Git](https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white&style=for-the-badge)
![GitHub](https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white&style=for-the-badge)
![KiCad](https://img.shields.io/badge/KiCad-314CB0?logo=kicad&logoColor=white&style=for-the-badge)
![Vivado](https://img.shields.io/badge/Xilinx%20Vivado-880000?style=for-the-badge)
![STM32CubeMX](https://img.shields.io/badge/STM32%20CubeMX-03234B?logo=STMicroelectronics&logoColor=white&style=for-the-badge)
![STM32CubeIDE](https://img.shields.io/badge/STM32%20CubeIDE-03234B?logo=STMicroelectronics&logoColor=white&style=for-the-badge)
![PlatformIO](https://img.shields.io/badge/PlatformIO-FF8F00?logo=platformio&logoColor=white&style=for-the-badge)
![UML](https://img.shields.io/badge/UML-6E4C13?style=for-the-badge)
![3D Printing](https://img.shields.io/badge/3D%20Printing-FF6F00?style=for-the-badge)
![Laser Cutting](https://img.shields.io/badge/Laser%20Cutting-FFB300?style=for-the-badge)
![CNC](https://img.shields.io/badge/CNC-005A9C?style=for-the-badge)
![Prototyping](https://img.shields.io/badge/Rapid%20Prototyping-2E8B57?style=for-the-badge)

### Currently Leveling Up

![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white&style=for-the-badge)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-415A77?style=for-the-badge)
![Control Systems](https://img.shields.io/badge/Control%20Systems-778DA9?style=for-the-badge)
![Real-Time Systems](https://img.shields.io/badge/Real--Time%20Systems-444444?style=for-the-badge)
![Low-Level Drivers](https://img.shields.io/badge/Low--Level%20Drivers-222222?style=for-the-badge)
![3D Vision / LiDAR](https://img.shields.io/badge/3D%20Vision%20%2F%20LiDAR-7209B7?style=for-the-badge)
![Industrial Robotics](https://img.shields.io/badge/Industrial%20Robotics-4361EE?style=for-the-badge)

---

## 🚀 Featured Projects

| Project | What it is | My contribution | Stack |
| --- | --- | --- | --- |
| ⭐ [EduArm — Motor Driver PCB](https://github.com/EduArmProject/eduarm-motor-driver-pcb) | Daisy-chained CAN FD stepper driver board for an educational robotic arm | **Full board design**: schematic, 4-layer routing, component selection, manufacturing files | KiCad, STM32G431, TMC2209, AS5047P, CAN FD |
| [EduArm — Motor Driver Firmware](https://github.com/EduArmProject/eduarm-motor-driver-firmware) | Firmware running on the board above | Closed-loop control, homing, custom CAN FD protocol | C, STM32CubeIDE, CAN FD, SPI, UART |
| [VHDL-LogiGame](https://github.com/Corentin-k/Project-M1-VHDL-LogiGame) | Modular logic / game system on FPGA | ALU, instruction memory, FSM, testbenches for every core entity | VHDL, Vivado, GHDL, GTKWave, Arty A7 |
| [EFROBOT — Robot PCB](https://github.com/EFROBOT/efrobot-pcb/tree/main/pcb-robot) | Main board of our French Robotics Cup robot | **Robot PCB design**: schematic, routing, power stage, assembly and bring-up (the PAMI boards in the same repository are not mine) | KiCad, Nucleo-L476RG, TMC2209, H-bridge, encoders |
| [EFROBOT — STM32](https://github.com/EFROBOT/STM32_EFROBOT) | Low-level code of our French Robotics Cup robot | Motor control, odometry, sensors & actuators | C, STM32L476 |
| [EFROBOT — Main Unit](https://github.com/EFROBOT/robot-main) | Main unit of the same robot | Strategy, lidar, camera, STM32 communication | Python, Raspberry Pi |
| [Home-Vue](https://github.com/Corentin-k/Home-Vue) | Home automation dashboard controlling an ESP32 | Full project: Vue.js interface + ESP32 firmware (DHT11, WS2812B LED strip) | Vue.js, TypeScript, ESP32, C++ |

---

## 🌱 Learning Path

- **Current Semester (S9):** RF Transmission Security, AI & Reinforcement Learning, 3D Vision / LiDAR, Industrial Robotics.
- **Acquired:** Control Systems, Robotic Vision, Signal Theory, Project Management, VHDL IP design, KiCad PCB design.
- **Personal Focus:** Deeper KiCad board design, FPGA IP development, ROS 2 node orchestration, Buildroot/Yocto customization, and learning Rust.

---

## ✨ Highlights

- 🎯 Seeking a **6-month final-year internship from March–April 2027** (Paris area) — electronics design first, FPGA second
- Designed & validated **VHDL IPs (UART, SPI, I2C, Ethernet)** on Xilinx FPGA at **Belem Technologies**, with testbenches and a real-time Python / Flutter supervision HMI
- Designed the **EduArm CAN FD motor driver PCB in KiCad** (STM32G431, TMC2209, AS5047P) and its **C firmware** — board and firmware in the [EduArmProject](https://github.com/EduArmProject) organization
- Built FPGA components (ALU, instruction memory, FSM) on **Arty A7**, each with its own testbench
- **FabLab Supervisor** at EFREI Innovation Lab — training peers on 3D printer, laser cutter, CNC and PCB fabrication
- Vice-President of **ICE & Crobotic**, the EFREI robotics club (2022–2026)
- Semester abroad at **Concordia University** (Montréal, Canada) — courses in English
- Designed the **EFROBOT robot PCB in KiCad** (Nucleo-L476RG, TMC2209 drivers, H-bridge, encoders, 12 V power stage) for the **French Robotics Cup**, plus low-level STM32 code in the distributed Raspberry Pi + STM32 architecture

---

## 📊 GitHub Snapshot

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=Corentin-k&show_icons=true&theme=transparent&rank_icon=github" alt="Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=Corentin-k&layout=compact&theme=transparent&exclude_repo=Corentin-k" alt="Top Languages" />
  <img src="https://streak-stats.demolab.com?user=Corentin-k&theme=transparent" alt="Streak" />
</p>