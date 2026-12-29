# SN.AI.l motion-control engineering report

Matthew Sakhno · Robotics engineering internship at ISIR, 2025

## Engineering objective

SN.AI.l needed to move from a bench prototype with loose driver modules and temporary wiring to a battery-powered educational robot. I designed, assembled, and tested a four-layer control board to consolidate wheel actuation, encoder feedback, and startup and shutdown. It connects a Jetson Orin Nano, which runs the robot’s higher-level software, to the electrical loads and feedback devices in the chassis.

![Published SN.AI.l electrical architecture](control-system-architecture.webp)

The diagram traces power from the battery system and motion from the Jetson through the ESP32 to the wheels. The ESP32 returns encoder-derived wheel feedback to the Jetson, which can combine it with observations from the LiDAR and camera.

## Functional architecture

| Function | Implementation |
|---|---|
| High-level motion | The Jetson handles navigation, sensor processing, and the browser interface. It sends movement requests over serial. |
| Wheel timing | The ESP32 generates separate STEP and DIR signals for the four TMC2209 channels. A shared UART carries driver configuration such as current settings. |
| Feedback | The ESP32 reads wheel encoders and returns motion information over serial. It also handles the head servo and battery sensing. |
| Power | The fused 12 V input feeds the motor side. The 3.3 V logic is routed away from motor-current paths. The latch uses a P-channel high-side switch and lets the ESP32 keep the Jetson powered during shutdown. |

Independent pulse timing lets the four wheels follow different velocity commands. Configuration can use a shared serial connection because it does not need to deliver time-critical wheel pulses. That division kept direct timing control on the microcontroller and made the Jetson interface about requested motion and reported feedback.

## Startup and shutdown

1. A button press starts the switched rail and gives the ESP32 time to boot.
2. The ESP32 takes over the hold signal. The supply stays on when the button is released, and the Jetson can boot.
3. A later button press requests an orderly Linux shutdown. The ESP32 keeps the supply on while the Jetson shuts down.
4. The ESP32 releases the latch after the sequence so the system can power off.

## Bring-up results

| Stage | What I checked |
|---|---|
| Bench prototype | Driver wiring, current settings, UART communication, and the shutdown sequence were checked separately with the driver boards accessible for changes. |
| First assembled board | The direction and serial interfaces could work while the power latch still switched intermittently. Replacing the bipolar driver with an N-channel MOSFET resolved the switching problem observed on the assembled board. The high-side power switch stayed in the design. |
| Integrated robot | I checked the end-to-end loop in the chassis. A motion request from the Jetson reached the ESP32 and wheel drivers, and encoder feedback returned to the Jetson for navigation. |

These are functional bring-up results. The public case documents the observed latch fix and end-to-end motion path. It does not publish quantitative wheel-speed error, load margins, or shutdown reliability over repeated cycles.

## Repeatable checks for a future revision

- Check each driver independently. Request motion in both directions and compare the direction of the returned encoder count with the request.
- Exercise startup and shutdown with the Jetson connected. Confirm the switched rail remains present until Linux has finished its shutdown sequence.
- Run the end-to-end serial loop with the chassis assembled. Check whether wheel motion reports remain consistent with the direction commanded by the Jetson.

[Public motion-control case study and assembled-board photos](https://matthewsakhno.com/building-the-pcb-and-electrical-system-for-sn-ai-l/) · [System integration and teaching interface](https://github.com/MatthewSak/snail-education-robot)
