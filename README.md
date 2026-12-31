# SN.AI.l motion-control PCB

**Matthew Sakhno · Robotics engineering internship · ISIR, Sorbonne Université · 2025**

I designed, assembled, and tested a four-layer ESP32 motion-control board for an educational robot. It drives four stepper motors, returns wheel odometry to a Jetson Orin Nano, and coordinates PCB startup and Linux shutdown.

[Engineering report](docs/engineering-report.pdf) · [Board bring-up and photos](https://matthewsakhno.com/building-the-pcb-and-electrical-system-for-sn-ai-l/) · [SN.AI.l demos](https://github.com/MatthewSak/snail-education-robot#in-the-demos)

<img src="https://matthewsakhno.com/wp-content/uploads/2026/06/snail-cover.webp" width="600" alt="Assembled purple SN.AI.l motion-control PCB between the stepper-driver heat sinks">

| Subsystem | Design |
|---|---|
| Motion | Four TMC2209 driver channels with separate STEP/DIR signals |
| Feedback | Wheel encoder data sent from the ESP32 to the Jetson over serial |
| Power | Fused 12 V input, battery sensing, and a button-triggered high-side latch |
| Application | ROS 2 navigation, 3D mapping, and browser-based robot control |

## Electrical architecture

![Block diagram connecting the motion-control PCB, stepper motors, Jetson, power button, and battery system](docs/control-system-architecture.webp)

The Jetson sends movement requests over isolated USB serial. The ESP32 handles wheel timing and encoder feedback. The diagram shows the Jetson’s DC feed and its power-button input as separate connections.

## What I designed

The Jetson processes the camera and LiDAR data, builds a map, and issues motion requests. The ESP32 supplies timing signals to the stepper drivers and reads the wheel encoders. I routed separate STEP/DIR pairs for individual wheel control and used a shared UART to configure the driver modules. The mounting and connector placement let the team reach the motor terminals inside the assembled chassis.

The first button press energizes the PCB rail in hardware. After boot, the ESP32 holds that rail on and pulses the Jetson’s power-button input through a MOSFET module. A later press requests Linux shutdown over isolated USB serial. The ESP32 holds the PCB rail through the sequence and releases the latch at the end. The Jetson’s DC jack remains connected to its separate feed from the battery path.

## Bring-up and integration

I tested the driver wiring, current settings, UART, and shutdown behavior on the bench before fabrication. The first assembled board exposed intermittent latch switching. Replacing the bipolar driver with an N-channel MOSFET resolved the switching issue while retaining the high-side power switch.

After installation, I checked the motion path from a Jetson command to the wheel drivers and back through encoder feedback. The board supported the wider SN.AI.l team project, where I also integrated RTAB-Map and built browser tools for driving, viewing the map, and programming the robot with Blockly or Python.

[Public control-board case study](https://matthewsakhno.com/building-the-pcb-and-electrical-system-for-sn-ai-l/) · [SN.AI.l system integration case](https://github.com/MatthewSak/snail-education-robot)

[All projects](https://github.com/MatthewSak/engineering-portfolio)

## Engineering report and project files

[Engineering report (PDF)](docs/engineering-report.pdf) · [LaTeX source](docs/engineering-report.tex)
