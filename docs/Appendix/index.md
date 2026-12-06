---

# Appendix - Final Project Resources

## Overview

This appendix contains the final project resources for the Gripper & Object Handling subsystem of Team 107's Simple Educational Robotic Arm project for EGR 304: Embedded Systems Design.

These resources provide the documentation, firmware, electronic design files, and manufacturing information required to reproduce, maintain, troubleshoot, and improve the subsystem.

---

## Final Microcontroller Firmware

The Gripper & Object Handling subsystem uses the PIC18F57Q43 Curiosity Nano microcontroller.

The firmware was developed using MPLAB X IDE, the XC8 compiler, and MPLAB Code Configurator (MCC).

The firmware was developed to support the following functions:

- Force sensor analog measurements.
- Servo motor position control.
- Gripping pressure threshold monitoring.
- Digital team communication inputs.
- Object-held status feedback.
- Analog gripping force feedback through the PCB circuitry.
- External status LED operation.
- Microcontroller onboard LED operation.
- Safety and operating control conditions.

The complete MPLAB X project is provided below.

[Download Final MPLAB X Firmware Project](Gripper_Final_Firmware.zip)

The project archive includes the application source code, MCC-generated files, and project configuration required for continued firmware development.

---

## Software Development Tools

| Software | Purpose |
|---|---|
| MPLAB X IDE | Microcontroller firmware development |
| XC8 Compiler | C programming language compilation |
| MPLAB Code Configurator | Microcontroller peripheral configuration |
| KiCad | Schematic and PCB design |
| Draw.io | System block diagram development |
| GitHub | Project documentation and file storage |
| JLCPCB | PCB manufacturing preparation |

---

## Electronic Design Files

### Complete KiCad Project

The complete KiCad project contains the electronic design files for the Gripper & Object Handling subsystem.

[Download Complete KiCad Project](../06-PCB-Design/Gripper_KiCad_Project.zip)

### Final Schematic

![Final Gripper Subsystem Schematic](../04-Schematic-Design/updated_schematics.png)

**Figure 1:** Final documented schematic of the Gripper & Object Handling subsystem.

### PCB Layout

![Final PCB Layout](../06-PCB-Design/Gripper_PCB_Layout.png)

**Figure 2:** Final two-layer PCB layout developed using KiCad.

---

## PCB Manufacturing Files

The Gerber and drill files provide the manufacturing information required to fabricate the subsystem PCB.

[Download PCB Manufacturing Files](../06-PCB-Design/Gripper_Subsystem_Gerbers.zip.zip)

The manufacturing archive contains the copper layers, solder mask layers, silkscreen layers, board outline, and drill information.

---

## PCB Verification

![Final DRC Results](../06-PCB-Design/DRC_check_off.png)

**Figure 3:** Final recorded PCB Design Rules Check results.

The recorded DRC results showed:

- Zero errors.
- Zero warnings.
- Zero unconnected items.
- Zero schematic parity errors.

These results apply to the enabled design rule checks.

---

## Final Hardware Photographs

### Front of Assembled PCB

![Assembled PCB Front](../06-PCB-Design/PCB_Assembled_Front.png)

**Figure 4:** Front side of the assembled Gripper & Object Handling subsystem PCB.

### Back of Assembled PCB

![Assembled PCB Back](../06-PCB-Design/PCB_Assembled_Back.png)

**Figure 5:** Back side of the assembled Gripper & Object Handling subsystem PCB.

The photographs document the physical implementation of the electronic design.

---

## Component References

| Component | Manufacturer or Model | Function |
|---|---|---|
| Microcontroller | Microchip PIC18F57Q43 Curiosity Nano | Subsystem control |
| Operational amplifier | MCP6004 | Analog signal conditioning |
| Force sensor | Interlink FSR 402 | Gripping pressure measurement |
| Robotic claw | CKK0016 | Mechanical object handling |
| Servo motor | MG996R | Gripper movement |
| Voltage regulator | L7805 | PCB voltage regulation |
| Fuse | 1 A glass fuse | Input overcurrent protection |

---

## Additional Project Documentation

Additional documentation is available through the main website navigation.

| Section | Description |
|---|---|
| Block Diagram | Subsystem architecture and electrical interfaces |
| Component Selection | Final component decisions and specifications |
| Bill of Materials | Component quantities and purchasing information |
| Schematic Design | Electrical circuit design and documentation |
| Power Budget | Estimated electrical power requirements |
| PCB Design | PCB layout, manufacturing, assembly, and testing |
| Hardware V2.0 | Proposed future hardware improvements |

---

## Team Project Resources

The complete team project documentation is available on the Team 107 project website.

[Team 107 - Simple Educational Robotic Arm](https://egr304-2026-f-107.github.io/)

The team documentation describes the overall robotic arm architecture, product requirements, design decisions, and subsystem coordination.

---

## Individual Project Repository

The individual GitHub repository contains the source files and documentation for the Gripper & Object Handling subsystem.

[Individual GitHub Repository](https://github.com/canyonmill60/EGR304DataSheetTemplate)

---

## Course Resources

The following course resources were used during the development of the subsystem.

- [EGR 304 Embedded Systems Design](https://embedded-systems-design.bitbucket.io/304/)
- [Microchip](https://www.microchip.com/)
- [KiCad](https://www.kicad.org/)
- [JLCPCB](https://jlcpcb.com/)

---

## Conclusion

The resources provided in this appendix document the development of the Gripper & Object Handling subsystem.

The electronic design files, manufacturing files, firmware project, and hardware photographs provide the foundation for reproducing and improving the subsystem.

The proposed Hardware V2.0 improvements are documented separately and have not yet been fabricated or experimentally verified.
