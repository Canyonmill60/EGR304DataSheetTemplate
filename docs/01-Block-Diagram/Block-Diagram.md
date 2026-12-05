---
## title: Individual Block Diagram

tags:
- Block Diagram
- Gripper
- Object Handling
- PIC18F57Q43
- Robotic Arm

## Overview
The block diagram below is the block diagram showing the Gripper and Object Handling subsystem of the Simple Educational Robotic Arm. In this subsystem, the Gripper servo and the sensors’ input signals are controlled by the PIC18F57Q43 Curiosity Nano microcontroller. The block diagram includes the power supply lines, signal conditioning, microcontroller I/O ports, and other interfaces of the subsystem with the Arm Motion Control and User Controls & Safety subsystems.




## Block Diagram 


![Final Individual Block Diagram](Final_Block_Diagram.png)

*Figure 1. Final Gripper and Object Handling Subsystem Block Diagram — Team 107.*


## Block Diagram Design Explanation

The Gripper and Object Handling subsystem is
responsible for controlling the robotic claw,
monitoring gripping pressure, and exchanging
information with the other subsystems of Team 107's
Simple Educational Robotic Arm.

The design separates power distribution, force sensing,
signal conditioning, microcontroller processing,
actuator control, and subsystem communication.

### Power Distribution

The PCB receives power from an external 9 V DC
power supply through a barrel jack. A 1 A fuse
provides overcurrent protection, while an L7805
linear voltage regulator produces a nominal 5 V
supply for the PCB electronics.

A separate regulated servo power supply is
recommended for the MG996R servo because of its
higher current requirements. The servo and PCB
must share a common ground.

This supports the product requirements for reliable
operation and electrical protection.

### Force Sensing

The Interlink FSR 402 force-sensitive resistor
changes resistance when pressure is applied to
the gripper.

A voltage divider converts this resistance change
into a measurable analog voltage.

The force sensor supports controlled object handling
by allowing the system to monitor the pressure
applied to an object.

### Signal Conditioning

The MCP6004 operational amplifier buffers the
analog voltage produced by the force-sensing circuit.

A capacitor provides filtering to help reduce
unwanted variations in the sensor signal.

The conditioned voltage is connected to the RA0
analog input of the PIC18F57Q43 microcontroller.

This supports reliable force measurements and
provides feedback for controlling the gripper.

### Microcontroller

The PIC18F57Q43 Curiosity Nano serves as the
central processing unit of the subsystem.

The microcontroller reads the force sensor using
its analog-to-digital converter, processes incoming
team commands, generates servo control signals,
and provides feedback to the other subsystems.

The microcontroller allows the subsystem to
coordinate gripping operations with the movement
and control of the robotic arm.

### Gripper and Servo Control

The final gripper design uses a CKK0016 robotic
claw operated by an MG996R servo motor.

The microcontroller generates a pulse-width
modulated control signal through pin RB3 to
adjust the servo position.

The firmware is designed to limit further closing
when the force sensor reaches a selected threshold.

This supports controlled gripping, holding, and
releasing of objects while reducing the risk
of excessive gripping pressure.

### Team Communication

A single eight-pin connector provides the
communication interface between the Gripper and
Object Handling subsystem and the other two
subsystems.

The interface uses digital and analog signals
instead of the UART connections proposed in
the original design.

The incoming signals provide operating permission,
gripping commands, arm positioning status, and
a speed-setting value.

The outgoing signals provide object-held status
and an analog representation of gripping force.

| Pin | Signal | Direction |
| --- | --- | --- |
| 1 | SAFE_OK | Input |
| 2 | RUN_REQ | Input |
| 3 | GRIP_CMD | Input |
| 4 | OBJ_HELD | Output |
| 5 | ARM_IN_POS | Input |
| 6 | SPEED_SET | Analog input |
| 7 | GRIP_FORCE | Analog output |
| 8 | GND | Common ground |

This communication interface supports coordinated
operation between the three subsystems.

### Debugging and Status Indicators

The PCB diode LED is connected to RF0 through
jumper JP1.

The Curiosity Nano also provides an onboard
programmable user LED.

The firmware is designed to blink these LEDs
independently according to active signals from
the two other subsystems.

A pushbutton connected to RF1 provides an
additional interface for independent subsystem
testing.

These features support troubleshooting, testing,
and the educational purpose of the robotic arm.

## Design Decisions and Product Requirements

| Block | Contribution to Product Requirements |
| --- | --- |
| External power supply | Provides electrical power for subsystem operation. |
| Fuse | Provides overcurrent protection. |
| Voltage regulator | Provides a nominal 5 V supply for PCB electronics. |
| FSR 402 | Enables gripping pressure monitoring. |
| MCP6004 | Buffers the analog force sensor signal. |
| PIC18F57Q43 | Processes sensor measurements and coordinates subsystem operation. |
| MG996R servo and claw | Enables controlled gripping and releasing of objects. |
| Eight-pin connector | Supports communication between team subsystems. |
| Status LEDs | Provide visual indications of active team signals. |
| Pushbutton | Supports independent hardware and software testing. |

## Changes from the Original Design

Several changes were made throughout the semester
to improve the subsystem design:

1. The original gripper was replaced with a
   CKK0016 claw using an MG996R servo motor.

2. The two originally proposed UART connectors
   were replaced with a single eight-pin
   digital and analog communication interface.

3. The microcontroller pin assignments were
   updated to reflect the final PCB design.

4. Force-based gripping control was incorporated
   into the embedded firmware.

5. Two independent LED indicators were incorporated
   into the firmware to indicate active signals
   from the other team subsystems.

6. Separate servo power was identified as a
   potential improvement to accommodate the
   current requirements of the replacement servo.

These changes reflect the evolution of the
subsystem through component selection, PCB design,
hardware assembly, and software development.


## Block Diagram Source Files

The editable source file for the final individual
block diagram is available below.

[Download Final Block Diagram Source Files (ZIP)](Final_Block_Diagram.zip)




