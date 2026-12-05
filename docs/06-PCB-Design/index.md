
# PCB Design

## Overview

This page documents the printed circuit board (PCB) design, fabrication, assembly, and electrical verification of the Gripper & Object Handling subsystem for Team 107's Simple Educational Robotic Arm project in EGR 304: Embedded Systems Design.

The PCB was designed using KiCad and incorporates the following major components:

- PIC18F57Q43 Curiosity Nano microcontroller
- MCP6004 operational amplifier
- Interlink FSR 402 force sensor
- CKK0016 robotic claw
- MG996R servo motor interface
- L7805 linear voltage regulator
- External 9 V power input
- 1 A glass fuse
- Eight-pin team communication connector
- External status LED
- Pushbutton
- Jumper connection
- Electrical test points
- Supporting resistors and capacitors

The PCB integrates the sensing, control, communication, and power regulation circuits required for the Gripper & Object Handling subsystem.

The original PCB design supported the Kitronik Klaw Mk2 servo-operated gripper. The final mechanical design uses a CKK0016 robotic claw and MG996R servo motor.

The replacement servo uses the existing servo control interface but has increased power requirements. A separate regulated 5 V servo power supply is recommended to reduce loading on the onboard voltage regulator.

---

## PCB Design Requirements

| Design Requirement | Implementation |
|---|---|
| Maximum PCB dimensions | Within 100 mm × 100 mm |
| Copper layers | Two-layer PCB |
| Microcontroller | PIC18F57Q43 Curiosity Nano |
| Force sensor conditioning | MCP6004 operational amplifier |
| Servo control | Three-pin servo interface |
| Team communication | Single eight-pin connector |
| External power input | Nominal 9 V DC |
| Regulated PCB voltage | Nominal 5 V DC |
| Input protection | 1 A glass fuse |
| Debugging features | LED, pushbutton, jumper, and test points |
| Component placement | Front-side component installation |
| Manufacturing files | Gerber and drill files |
| Design identification | Designer initials on PCB |

The PCB layout was developed to provide accessible electrical connections, organized component placement, and reliable signal routing.

---

## PCB Layout

The PCB uses a two-layer design with front and back copper routing.

The board was designed within the 100 mm × 100 mm size requirement.

Component placement was selected to provide access to the microcontroller, servo connector, force sensor connection, team communication connector, and debugging features.

The power supply circuitry is located near the external power input. The analog force sensor circuitry is positioned near the MCP6004 operational amplifier and microcontroller analog input.

The team communication connector is located near the edge of the PCB to simplify connections to the other robotic arm subsystems.

### Front PCB View

<!-- Retain the original Front PCB View image link here. -->

**Figure 1:** Front three-dimensional view of the Gripper & Object Handling subsystem PCB.

The front PCB view shows the component placement, microcontroller mounting connections, operational amplifier socket, voltage regulator, passive components, connectors, status LED, pushbutton, and test points.

Components are positioned on the front side of the PCB to simplify assembly, inspection, and troubleshooting.

Some components may not appear in the three-dimensional rendering because their footprints do not include associated 3D models.

### Back PCB View

<!-- Retain the original Back PCB View image link here. -->

**Figure 2:** Back three-dimensional view of the Gripper & Object Handling subsystem PCB.

The back PCB view shows the through-hole connections and portions of the copper routing.

The two-layer construction allows electrical connections to be distributed between the front and back copper layers.

### PCB Layout Overview

<!-- Retain the original PCB Layout Overview image link here. -->

**Figure 3:** Completed two-layer PCB layout in KiCad.

The PCB layout includes the component footprints, front and back copper traces, board outline, copper zones, and electrical connections.

Front copper routing is displayed in red, while back copper routing is displayed in blue in the KiCad layout.

The two-layer design provides additional routing flexibility and reduces conflicts between electrical connections.

---

## Front and Back Copper Routing

### Front Copper Layer

The front copper layer provides electrical connections between components located on the front side of the PCB.

The routing includes power distribution, analog signals, digital control signals, and connections to the microcontroller.

<!-- Add the separate front copper layout image here if available. -->

### Back Copper Layer

The back copper layer provides additional routing paths for connections that cannot be completed efficiently on the front copper layer.

The use of both copper layers allows the PCB to maintain a compact layout while satisfying electrical connectivity requirements.

<!-- Add the separate back copper layout image here if available. -->

---

## Component Placement and Routing

### Microcontroller Placement

The PIC18F57Q43 Curiosity Nano is mounted directly onto the PCB using header connections.

This arrangement allows the microcontroller board to be removed or replaced when necessary.

The microcontroller provides analog measurement, digital control, servo control, and communication functions.

### Power Supply Circuit Placement

The power supply circuitry includes the external power connector, fuse, L7805 voltage regulator, and supporting capacitors.

The components are positioned to provide organized power distribution throughout the PCB.

Power traces were made wider where practical to accommodate higher current requirements than ordinary signal traces.

The L7805 provides a nominal 5 V supply for the onboard electronics.

The increased current requirements of the MG996R servo make a separate regulated servo power supply preferable.

### Analog Circuit Placement

The MCP6004 operational amplifier and force sensor voltage-divider components provide a signal path between the FSR 402 and the microcontroller analog input.

The additional analog feedback voltage divider provides a reduced GRIP_FORCE signal for communication with the other robotic arm subsystems.

### Connector Placement

The external connectors provide access to the power supply, servo motor, force sensor, and team communication signals.

Connector placement was revised to improve wiring accessibility and reduce interference between external wires and installed components.

### Debugging Component Placement

The external status LED, pushbutton, jumper, and test points are positioned to remain accessible during testing and operation.

These components provide visual feedback, manual input, and electrical measurement access.

---

## PCB Connector and Interface Description

### Major PCB Connections

| Reference | Component or Connection | Function |
|---|---|---|
| J1 | Three-pin servo connector | Servo control and power interface |
| J2 | Eight-pin team connector | Team control and feedback signals |
| J4 | Barrel jack | External 9 V DC input |
| JP1 | Jumper connection | External status LED circuit connection |
| R2 | FSR 402 interface | Force sensor connection |
| TP1 | Analog test point | Conditioned force sensor measurement |
| TP2 | Servo test point | Servo control signal measurement |
| SW1 | Pushbutton | Local debugging and manual input |
| D1 | External LED | Visual status indication |
| F1 | Glass fuse | Input overcurrent protection |

### Servo Connector

| J1 Pin | Signal | Function |
|---|---|---|
| 1 | SERVO_PWM | Servo control signal |
| 2 | +5V | Onboard regulated supply connection |
| 3 | GND | Common electrical ground |

The existing connector supports the servo control signal required by the MG996R motor.

When a separate servo power supply is used, the servo positive power wire must remain disconnected from the onboard regulated supply at J1 pin 2.

The PCB and servo power supply must share a common electrical ground.

### Team Communication Connector

| J2 Pin | Signal | Direction |
|---|---|---|
| 1 | SAFE_OK | Input |
| 2 | RUN_REQ | Input |
| 3 | GRIP_CMD | Input |
| 4 | OBJ_HELD | Output |
| 5 | ARM_IN_POS | Input |
| 6 | SPEED_SET | Analog Input |
| 7 | GRIP_FORCE | Analog Output |
| 8 | GND | Common Ground |

Signal directions are defined relative to the Gripper & Object Handling subsystem.

The single eight-pin connector replaces the original two-connector arrangement.

Digital voltage compatibility between the connected subsystems must be verified before complete team integration.

---

## PCB Design Changes

Several PCB design changes were implemented throughout the development process.

| Original Design | Final Design | Reason for Change |
|---|---|---|
| Two four-pin team connectors | Single eight-pin connector | Simplified team wiring |
| UART communication connections | Dedicated digital and analog signals | Revised team interface |
| Original blade fuse arrangement | Glass fuse holder | Updated component selection |
| Original servo gripper | CKK0016 claw and MG996R servo | Component availability |
| USB-powered microcontroller | External regulated PCB power | Standalone operation |
| Original analog interface | Additional feedback voltage divider | Reduced analog feedback voltage |
| Initial component placement | Revised component arrangement | Improved wiring accessibility |
| Initial silkscreen arrangement | Revised reference labels and identification | Improved readability |
| Initial power routing | Wider power traces where practical | Improved power distribution |

The revisions were made in response to component availability, instructor feedback, electrical requirements, and PCB manufacturing considerations.

The final PCB retains the original force sensing and servo control functionality while supporting the updated team communication interface.

---

## Design Verification

The completed PCB was checked using KiCad's Design Rules Checker (DRC).

The DRC process evaluates electrical connectivity, routing clearances, manufacturing constraints, and consistency between the schematic and PCB layout.

![Final PCB Design Rules Check](DRC_check_off.png)

**Figure 4:** Final KiCad Design Rules Checker results.

### Final DRC Results

| Verification Item | Result |
|---|---:|
| Errors | 0 |
| Warnings | 0 |
| Unconnected items | 0 |
| Schematic parity errors | 0 |
| Ignored tests | 3 |

The recorded DRC results showed zero errors, zero warnings, zero unconnected items, and zero schematic parity errors.

Three tests were configured as ignored in the recorded DRC settings.

The results demonstrate that the PCB passed the enabled design rule checks.

The DRC results do not independently establish correct component operation, thermal performance, or complete manufacturing suitability.

The Gerber and drill files were also generated and reviewed using JLCPCB's Design for Manufacturing (DFM) checking tool.

---

## PCB Manufacturing Files

The Gerber and drill files for the Gripper & Object Handling subsystem PCB were generated using KiCad.

The manufacturing files provide the layer information and drilling instructions required to fabricate the PCB.

The generated manufacturing information includes:

- Front copper layer
- Back copper layer
- Front solder mask
- Back solder mask
- Front silkscreen
- Back silkscreen
- Board outline
- Drill files

The files were packaged into a ZIP archive for manufacturing and documentation.

[Download PCB Gerber Files](Gripper_Subsystem_Gerbers.zip.zip)

---

## PCB Fabrication

Following completion of the PCB layout and design verification, the manufacturing files were prepared for fabrication.

The fabricated PCB provides the physical implementation of the electrical schematic.

The board includes through-hole component connections, copper traces, solder mask, silkscreen identification, and mounting connections for the PIC18F57Q43 Curiosity Nano.

Before assembly, the PCB was prepared for component installation and electrical inspection.

The fabricated board was used to complete the Gripper & Object Handling subsystem hardware.

---

## Unassembled PCB Photographs

The following photographs document the actual fabricated PCB before electronic component installation.

### Front of Unassembled PCB

![Front of Unassembled PCB](PCB_Raw_Front.png)

**Figure 5:** Front side of the fabricated Gripper & Object Handling subsystem PCB before component installation.

The front side provides the component footprints, solder pads, silkscreen labels, and electrical connection locations required for assembly.

### Back of Unassembled PCB

![Back of Unassembled PCB](PCB_Raw_Back.png)

**Figure 6:** Back side of the fabricated Gripper & Object Handling subsystem PCB before component installation.

The back side provides additional copper routing and through-hole solder connections.

These photographs document the physical PCB produced from the electronic design and manufacturing files.

---

## PCB Assembly

The PCB was assembled by installing and soldering the selected electronic components.

The assembly included supporting resistors, capacitors, connectors, fuse holder, voltage regulator, operational amplifier socket, status LED, pushbutton, and microcontroller mounting connections.

The PIC18F57Q43 Curiosity Nano was installed using header connections.

The force sensor and servo motor connect to their corresponding PCB interfaces.

### Assembly Procedure

The general assembly and verification procedure consisted of the following steps:

1. Inspect the fabricated PCB for visible damage.
2. Identify the component footprints and reference designators.
3. Install the resistors and other low-profile components.
4. Install the supporting capacitors.
5. Install the operational amplifier socket.
6. Install the status LED and pushbutton.
7. Install the jumper and test points.
8. Install the servo and team communication connectors.
9. Install the power connector, fuse holder, and voltage regulator.
10. Install the microcontroller mounting connections.
11. Inspect solder joints and component orientation.
12. Perform continuity testing before applying power.
13. Verify the regulated supply voltage.
14. Install and program the microcontroller.
15. Connect the force sensor and servo interface for functional testing.

### Assembly Considerations

During assembly, component orientation, solder joint quality, footprint compatibility, and connector accessibility were important considerations.

A capacitor footprint compatibility issue was identified during assembly.

This issue demonstrated the importance of comparing physical component dimensions with the selected KiCad footprints before manufacturing.

The removable microcontroller arrangement improves accessibility for programming, troubleshooting, and component replacement.

---

## Fully Assembled PCB Photographs

The following photographs document the actual assembled Gripper & Object Handling subsystem PCB after component installation and soldering.

### Front of Assembled PCB

![Front of Assembled PCB](PCB_Assembled_Front.png)

**Figure 7:** Front side of the assembled Gripper & Object Handling subsystem PCB.

The front photograph documents the physical component installation and final PCB assembly.

The assembled PCB provides the electrical hardware required for force sensing, servo control, power regulation, and team communication.

### Back of Assembled PCB

![Back of Assembled PCB](PCB_Assembled_Back.png)

**Figure 8:** Back side of the assembled Gripper & Object Handling subsystem PCB.

The back photograph documents the soldered through-hole connections and physical assembly of the electronic components.

The assembled PCB was inspected and electrically tested before subsystem operation.

The physical photographs provide documentation of the completed hardware in addition to the original KiCad design renderings.

---

## PCB Electrical Testing

Electrical testing was performed following PCB assembly.

The testing process was used to verify electrical connectivity, power distribution, analog signal conditioning, digital inputs, digital outputs, and microcontroller operation.

### Continuity Testing

Continuity testing was performed using a digital multimeter.

The purpose of continuity testing was to verify that intended electrical connections were present before applying power to the PCB.

The completed PCB passed the reported continuity verification.

### Power Supply Testing

The external power input and regulated power supply circuitry were tested during PCB bring-up.

The power supply verification was used to confirm that the PCB could receive external power and provide the required regulated voltage for the onboard electronics.

The PCB successfully completed the individual power check-off.

### Force Sensor Testing

The FSR 402 force sensor was tested by applying and releasing pressure on the sensing surface.

The conditioned analog voltage changed in response to the applied pressure.

The MCP6004 operational amplifier provided the buffered force sensor signal for the microcontroller analog input.

The reduced GRIP_FORCE feedback signal demonstrated an approximate voltage range of 0–3.2 V during individual testing.

These results verified relative force sensor response rather than calibrated force measurements in newtons.

### External LED Testing

The external status LED was tested using the programmed microcontroller.

The LED successfully responded to the configured digital control conditions.

The jumper connection was used to complete the external LED circuit when required.

### Team Interface Testing

Individual digital and analog team interface tests were performed using the PCB connections.

The tests verified the ability of the subsystem to respond to incoming electrical signals and provide outgoing status and feedback signals.

The individual interface tests passed.

Complete simultaneous operation with the other team subsystems requires separate integration verification.

### Microcontroller Programming

The PIC18F57Q43 Curiosity Nano was programmed using MPLAB X IDE.

The firmware was compiled successfully and uploaded to the microcontroller during individual testing.

The programmed microcontroller was used to verify sensor response, digital input behavior, status LED operation, and electrical interface functionality.

### Servo Control Testing

The servo control interface was developed to provide position-control pulses for the robotic gripper.

The servo control signal was examined during individual development and testing.

The replacement MG996R servo requires verification of its mechanical opening and closing limits, operating current, and force threshold settings.

---

## Hardware Verification Results

| Test | Purpose | Result |
|---|---|---|
| Design Rules Check | Verify enabled PCB design rules | Passed |
| Continuity testing | Verify intended electrical connections | Passed |
| PCB power check | Verify PCB power operation | Passed |
| PCB check-off | Verify individual PCB requirements | Passed |
| FSR response | Verify pressure-dependent voltage | Passed |
| MCP6004 output | Verify analog signal conditioning | Passed |
| GRIP_FORCE feedback | Verify reduced analog output | Passed |
| External status LED | Verify visual status indication | Passed |
| Digital team inputs | Verify incoming control signals | Passed |
| Digital team output | Verify outgoing status signal | Passed |
| Analog team interface | Verify analog signal operation | Passed |
| Firmware compilation | Verify successful software build | Passed |
| Microcontroller programming | Verify firmware upload | Passed |
| Servo mechanical calibration | Verify final mechanical limits | Additional verification required |
| Servo peak current | Verify power supply requirements | Additional verification required |
| Regulator thermal performance | Verify sustained operation | Additional verification required |
| Full team integration | Verify coordinated robotic arm operation | Additional verification required |

The individual PCB and power check-offs were completed successfully.

The completed electrical tests demonstrate the operation of the tested PCB functions.

Additional mechanical, thermal, and team integration testing is required to establish complete subsystem performance.

---

## Instructor Feedback and Design Improvements

Instructor feedback was incorporated throughout the PCB development process.

The PCB design was revised to improve component placement, connector accessibility, power routing, and manufacturing documentation.

Major improvements included:

- Combining the original team connectors into a single eight-pin connector.
- Updating the fuse holder footprint.
- Revising component placement to improve wiring accessibility.
- Locating installed components on the front side of the PCB.
- Increasing power trace widths where practical.
- Improving silkscreen reference designators.
- Revising designer identification markings.
- Correcting PCB design rule violations.
- Updating the schematic and PCB documentation.

The final design incorporates these changes to improve the usability and manufacturability of the subsystem.

---

## Relationship to Product Requirements

The PCB provides the electrical hardware required to support the robotic gripper subsystem.

| Product Objective | PCB Implementation |
|---|---|
| Controlled gripper movement | Microcontroller and servo interface |
| Relative gripping pressure measurement | FSR 402 and MCP6004 circuitry |
| Reduced excessive gripping pressure | Analog sensing and firmware-controlled servo movement |
| Team subsystem coordination | Eight-pin communication connector |
| Visual status indication | External and onboard LEDs |
| Standalone electrical operation | External power input and voltage regulator |
| Accessible testing | Pushbutton, jumper, and test points |
| Compact hardware implementation | Two-layer PCB within the specified size requirement |
| Maintainability | Accessible components and removable microcontroller |

The PCB provides the electrical foundation for these objectives.

Complete compliance with the team product requirements depends on final mechanical testing, firmware verification, and coordinated subsystem operation.

---

## PCB Design Limitations

The completed PCB has several limitations that could be addressed in a future hardware revision.

### Linear Voltage Regulator

The L7805 linear voltage regulator has limited efficiency when reducing the nominal 9 V input to 5 V.

The regulator dissipates the voltage difference as heat.

A switching regulator could improve electrical efficiency and reduce heating.

### Servo Power Distribution

The replacement MG996R servo has increased current requirements compared with the original servo.

The existing PCB power circuit was developed for the original smaller gripper.

A dedicated high-current servo power connection would improve the power distribution architecture.

### Component Footprint Compatibility

A capacitor footprint compatibility issue was identified during assembly.

Future PCB revisions should include additional physical footprint verification before manufacturing.

### Team Voltage Compatibility

The gripper subsystem and other robotic arm subsystems may use different digital operating voltages.

Appropriate signal voltage compatibility and level shifting must be verified.

### Force Sensor Calibration

The FSR 402 provides relative gripping pressure measurements.

Additional calibration is required to establish accurate force measurements and repeatable gripping thresholds.

### Mechanical Integration

The replacement gripper and servo require final mechanical calibration.

The opening and closing limits must be verified to prevent excessive mechanical loading.

These limitations provide opportunities for future improvements discussed in the Hardware V2.0 section.

---

## KiCad Project Files

The complete KiCad design project includes the schematic, PCB layout, and associated design resources.

The project files provide the electronic design information required for troubleshooting, modification, reproduction, and future hardware development.

[Download Complete KiCad Project](Gripper_KiCad_Project.zip)

---

## PCB Layout PDF

The PCB layout PDF provides an additional documentation format for reviewing the front and back PCB layers.

<!-- Insert the PCB layout PDF download link when available. -->

---

## PCB Design Resources

The following downloadable files provide the electronic design and manufacturing resources for the Gripper & Object Handling subsystem.

| Resource | Download |
|---|---|
| Gerber and drill files | [Download Gerber ZIP](Gripper_Subsystem_Gerbers.zip.zip) |
| Complete KiCad project | [Download KiCad Project ZIP](Gripper_KiCad_Project.zip) |
| Unassembled PCB front photograph | [View Photograph](PCB_Raw_Front.png) |
| Unassembled PCB back photograph | [View Photograph](PCB_Raw_Back.png) |
| Assembled PCB front photograph | [View Photograph](PCB_Assembled_Front.png) |
| Assembled PCB back photograph | [View Photograph](PCB_Assembled_Back.png) |
| Final DRC results | [View DRC Results](DRC_check_off.png) |

The manufacturing archive contains the files prepared for PCB fabrication.

The KiCad project archive provides the editable electronic design files for future development.

The physical PCB photographs document the fabrication and assembly of the subsystem hardware.

---

## Conclusions

The Gripper & Object Handling subsystem PCB was designed, fabricated, assembled, and individually tested for Team 107's Simple Educational Robotic Arm project.

The two-layer PCB integrates the PIC18F57Q43 Curiosity Nano, MCP6004 operational amplifier, FSR 402 force sensor interface, servo control interface, power regulation circuitry, and team communication connections.

The final recorded KiCad Design Rules Check showed zero errors, zero warnings, zero unconnected items, and zero schematic parity errors for the enabled checks.

The physical PCB was documented before and after component installation.

The PCB successfully completed the individual power and PCB check-offs.

Electrical testing verified force sensor response, analog signal conditioning, status LED operation, microcontroller programming, and individual team interface functions.

The replacement MG996R servo introduces additional power distribution and mechanical calibration requirements.

A separate regulated servo power supply is recommended to reduce loading on the onboard linear voltage regulator.

The completed PCB provides a functional electrical foundation for the robotic gripper subsystem.

Future improvements include more efficient power regulation, dedicated servo power distribution, improved component footprint verification, force sensor calibration, and complete team integration testing.

**Final Status:** PCB design, fabrication, assembly, and individual electrical verification completed. Physical PCB photographs included. Additional mechanical calibration, power measurements, and full team integration verification remain outstanding.

