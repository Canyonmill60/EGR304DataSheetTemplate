

<div align="center">

<h1>Canyon Miller — Individual Datasheet</h1>

<h2>Simple Educational Robotic Arm</h2>

<h3>Gripper &amp; Object Handling Subsystem</h3>

<p>
<strong>EGR 304 — Embedded Systems Design</strong><br>
<strong>Team 107</strong><br>
<strong>Fall 2026</strong><br>
<strong>Submission: December 2, 2026</strong>
</p>

</div>

---


---


![Final Gripper and Object Handling Subsystem](final_gripper.png)

*Figure 1. Final Gripper and Object Handling Subsystem.*


## Introduction

This individual datasheet documents the design,
development, fabrication, programming, and testing
of the Gripper and Object Handling subsystem for
Team 107's Simple Educational Robotic Arm project.

The purpose of this datasheet is to provide a
technical reference for the subsystem and explain
the engineering decisions made throughout the
semester. It includes component selection, circuit
design, PCB development, embedded software,
hardware testing, and recommendations for future
improvements.

The project applies embedded systems concepts,
including analog signal conditioning, analog-to-digital
conversion, pulse-width modulation, digital
communication, and actuator control.

## Project Summary

The Simple Educational Robotic Arm is designed to
demonstrate the operation of an integrated robotic
system through an accessible educational platform.

The system combines multiple subsystems that work
together to control arm movement, positioning,
and object handling.

My subsystem is responsible for gripping, holding,
and releasing objects while monitoring the pressure
applied by the robotic claw.

The gripper uses a servo motor controlled by a
PIC18F57Q43 Curiosity Nano microcontroller.
An FSR 402 force-sensitive resistor measures
gripping pressure, while an MCP6004 operational
amplifier conditions the sensor signal before it
is processed by the microcontroller.

Force feedback allows the firmware to limit further
closing when a selected pressure threshold is reached.
This approach is intended to improve object handling
and reduce the risk of damaging fragile objects.

The subsystem also exchanges control and feedback
signals with the other team subsystems through an
eight-pin communication connector.

Additional information about the overall robotic arm,
team organization, product requirements, and system
design can be found on the team report website.

[Team 107 — Project Report](https://egr304-2026-f-107.github.io/)

## My Contribution

My primary responsibility for Team 107 was the design
and development of the Gripper and Object Handling
subsystem.

Throughout the semester, I was responsible for:

- Developing the individual subsystem block diagram.
- Selecting hardware components within a $60 budget.
- Designing the force-sensing circuit.
- Implementing analog signal conditioning using
  the MCP6004 operational amplifier.
- Designing the individual schematic using KiCad.
- Creating and routing a custom printed circuit board.
- Selecting and ordering hardware components.
- Soldering and assembling the PCB.
- Performing continuity and power verification.
- Developing embedded firmware using MPLAB X and MCC.
- Implementing PWM control for the servo motor.
- Implementing force-based gripping control.
- Developing communication interfaces for team
  subsystem integration.
- Testing and troubleshooting the hardware and software.
- Documenting the design and identifying potential
  improvements.

The final subsystem combines mechanical, electrical,
and software components to contribute to the overall
operation of the educational robotic arm.

## Subsystem Features

| Feature | Implementation |
| --- | --- |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Force sensor | Interlink FSR 402 |
| Signal conditioning | MCP6004 operational amplifier |
| Actuator | MG996R servo motor |
| Gripper | CKK0016 robotic claw |
| PCB power input | External 9 V supply |
| Voltage regulation | L7805 voltage regulator |
| Team interface | Eight-pin connector |
| Status indicators | PCB diode LED and Curiosity Nano user LED |
| PCB design software | KiCad |
| Firmware development | MPLAB X and MCC |

## Datasheet Navigation

The following sections provide detailed information
about the development of my subsystem.

| Section | Description |
| --- | --- |
| Individual Block Diagram | System architecture, signal flow, and subsystem connections. |
| Component Selection | Hardware selection and engineering decisions. |
| Power Budget | Estimated electrical power requirements. |
| Schematic Design | Electrical connections and circuit design. |
| PCB Design | Board layout, fabrication, assembly, and testing. |
| Bill of Materials | Components, quantities, and hardware costs. |
| Hardware V2.0 | Proposed improvements for future hardware revisions. |
| Resources | Final firmware and supporting project files. |

Use the website navigation menu to access each section.

---

## Team Project

**Team:** 107

**Project:** Simple Educational Robotic Arm

**Individual Subsystem:** Gripper and Object Handling

[Visit the Team 107 Website](https://egr304-2026-f-107.github.io/)

