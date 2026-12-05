---
title: Schematic
---



# Schematic Design

## Overview

The Gripper & Object Handling subsystem was designed for Team 107's Simple Educational Robotic Arm project in EGR 304.

The subsystem controls the opening and closing of a robotic gripper while monitoring the relative gripping pressure applied to an object.

The final design uses a PIC18F57Q43 Curiosity Nano microcontroller, CKK0016 robotic claw, MG996R servo motor, Interlink FSR 402 force sensor, and MCP6004 operational amplifier.

The microcontroller generates servo control pulses, processes analog force sensor measurements, receives control signals from the other robotic arm subsystems, and provides object-held status feedback.

A 9 V external power supply, 1 A glass fuse, and L7805 voltage regulator provide power for the onboard electronics.

Additional circuit features include an eight-pin team communication connector, external status LED, pushbutton, jumper connection, analog voltage divider, and electrical test points.

---

## Updated Schematic

The following image shows the updated schematic for the Gripper & Object Handling subsystem.

![Updated Gripper Subsystem Schematic](updated_schematics.png)

**Figure 1:** Gripper & Object Handling subsystem schematic.

[Download Schematic Image (PNG)](updated_schematics.png)

[Download Updated KiCad Project ZIP](Gripper_Subsystem_Design_Updated.zip)

The schematic retains the original Klaw Mk2 servo connector label. The final mechanical component selection replaces the original gripper with the CKK0016 robotic claw and MG996R servo motor.

---

## Circuit Functionality

### Power Supply and Protection Circuit

The subsystem receives a nominal 9 V DC input through the J4 barrel jack.

The input voltage passes through the F1 fuse before reaching the L7805 linear voltage regulator.

The voltage regulator provides a nominal 5 V output for the onboard electronics.

| Component | Function |
|---|---|
| J4 | External DC power input |
| F1 | 1 A input overcurrent protection |
| U1 | L7805 voltage regulator |
| C3 | Regulator input bypass capacitor |
| C4 | Regulator output bypass capacitor |
| C1 | Additional power supply decoupling |
| C2 | Bulk power supply capacitance |

The input and output capacitors help maintain supply stability and reduce electrical noise.

The PIC18F57Q43 Curiosity Nano is intended to receive regulated power from the PCB during standalone operation.

The onboard target voltage regulator must be disabled when using an external target power supply.

### Voltage Regulator Efficiency

The ideal efficiency of the linear regulator is estimated using:

$$\eta=\frac{V_{out}}{V_{in}}\times100\%$$

$$\eta=\frac{5}{9}\times100\%$$

$$\eta\approx55.6\%$$

The voltage regulator dissipates electrical power as heat according to:

$$P_D=(V_{in}-V_{out})I_{load}$$

The increased current requirements of the MG996R servo could exceed the practical thermal and current limitations of the onboard regulator.

A separate regulated 5 V servo power supply is recommended.

Additional calculations are provided in the Component Selection power budget.

---

### Force Sensor Circuit

The Interlink FSR 402 force-sensitive resistor is identified as R2 in the schematic.

The force sensor changes resistance when pressure is applied to its sensing surface.

The FSR and R1 form a voltage divider that produces an analog voltage corresponding to the applied gripping pressure.

| Component | Value or Model | Function |
|---|---|---|
| R2 | Interlink FSR 402 | Relative force sensing |
| R1 | 10 kΩ | Voltage divider resistor |
| C5 | 0.1 µF | Analog signal filtering |

The voltage divider output is calculated using:

$$V_{sensor}=V_{CC}\frac{R_1}{R_{FSR}+R_1}$$

As pressure increases, the resistance of the FSR decreases.

The resulting sensor voltage increases, allowing the microcontroller to detect changes in gripping pressure.

The capacitor C5 helps reduce noise and rapid fluctuations in the sensor voltage.

The FSR provides relative pressure information. Accurate force measurements in newtons require additional calibration.

---

### Operational Amplifier Circuit

The MCP6004 operational amplifier buffers the force sensor voltage before it reaches the microcontroller.

The first amplifier channel is configured as a unity-gain voltage follower.

The voltage follower provides high input impedance and low output impedance, reducing loading on the force sensor voltage divider.

The voltage gain is approximately:

$$A_v=1$$

Therefore:

$$V_{out}\approx V_{in}$$

The conditioned analog signal is connected to the RA0 analog input of the PIC18F57Q43.

The remaining unused operational amplifier channels are configured with feedback connections and defined input voltages rather than leaving their inputs floating.

---

### Analog Grip Force Feedback Circuit

The conditioned force sensor signal is also connected to a secondary voltage divider consisting of R5 and R6.

This circuit reduces the maximum analog feedback voltage before it is transmitted to the other robotic arm subsystems.

| Component | Resistance |
|---|---:|
| R5 | 10 kΩ |
| R6 | 18 kΩ |

The output voltage is calculated using:

$$V_{GRIP\_FORCE}=V_{buffer}\frac{R_6}{R_5+R_6}$$

For a nominal maximum buffer output of 5 V:

$$V_{GRIP\_FORCE}=5\frac{18}{10+18}$$

$$V_{GRIP\_FORCE}\approx3.21\text{ V}$$

The nominal GRIP_FORCE output range is approximately 0–3.2 V.

This signal is transmitted through J2 pin 7.

The GRIP_FORCE signal is generated directly by the analog circuitry and does not require an additional microcontroller output pin.

The receiving circuit's input impedance and voltage limits must be considered when connecting the analog feedback signal.

---

### Microcontroller Circuit

The PIC18F57Q43 Curiosity Nano serves as the primary controller for the Gripper & Object Handling subsystem.

The microcontroller performs analog measurements, generates servo control pulses, processes incoming control signals, and provides subsystem status feedback.

| PIC Pin | Signal | Function |
|---|---|---|
| RA0 | GRIP_SENSOR | Read conditioned force sensor voltage |
| RA1 | SPEED_SET | Receive analog speed setting |
| RB3 | SERVO_PWM | Generate servo control pulses |
| RD0 | SAFE_OK | Receive safety status |
| RD1 | RUN_REQ | Receive run request |
| RD2 | GRIP_CMD | Receive gripper command |
| RD3 | OBJ_HELD | Transmit object-held status |
| RD4 | ARM_IN_POS | Receive arm position status |
| RF0 | DEBUG_LED | Control external status LED |
| RF1 | DEBUG_BUTTON | Read external pushbutton |
| RF3 | ONBOARD_LED | Control onboard status LED |

The microcontroller is programmed using MPLAB X IDE.

The firmware is designed to monitor gripping pressure while controlling the servo position.

When the selected gripping pressure threshold is reached, the firmware stops further closing movement.

This approach is intended to reduce excessive gripping pressure and improve object-handling reliability.

---

### Servo Motor and Gripper Circuit

The final mechanical design uses a CKK0016 robotic claw operated by an MG996R servo motor.

The servo control signal is generated by the PIC18F57Q43 through RB3.

The servo uses a nominal 20 ms control period, corresponding to approximately 50 Hz.

$$f=\frac{1}{T}$$

$$f=\frac{1}{0.020}=50\text{ Hz}$$

The servo position is adjusted by changing the control pulse width.

#### J1 Servo Connector

| Pin | Signal | Function |
|---|---|---|
| 1 | SERVO_PWM | Servo control signal |
| 2 | +5V | Onboard regulated supply connection |
| 3 | GND | Common electrical ground |

#### Servo Wiring

| Wire Color | Function |
|---|---|
| Orange | Servo control signal |
| Red | Positive power supply |
| Brown | Ground |

The wire assignments must be confirmed for the installed servo.

The original schematic was developed for a smaller Kitronik servo. The replacement MG996R uses the same general servo control approach but has increased current requirements.

A separate regulated 5 V power supply is recommended for the MG996R servo.

When using a separate servo supply, the servo positive power wire must not be connected to the onboard regulated 5 V output at J1 pin 2.

The servo power supply and subsystem PCB must share a common electrical ground.

The final servo pulse-width limits and gripping pressure thresholds require mechanical calibration.

---

### Team Communication Interface

The final subsystem uses a single eight-pin connector identified as J2.

The original UART-based communication interface was replaced with dedicated digital and analog signals.

| J2 Pin | Signal | Direction | Function |
|---|---|---|---|
| 1 | SAFE_OK | Input | Receive safety status |
| 2 | RUN_REQ | Input | Receive run request |
| 3 | GRIP_CMD | Input | Receive gripper command |
| 4 | OBJ_HELD | Output | Report object-held status |
| 5 | ARM_IN_POS | Input | Receive arm position status |
| 6 | SPEED_SET | Analog Input | Receive speed setting |
| 7 | GRIP_FORCE | Analog Output | Transmit relative gripping pressure |
| 8 | GND | Common Ground | Shared electrical reference |

Signal directions are defined relative to the Gripper & Object Handling subsystem.

#### User Controls & Safety Subsystem

The User Controls & Safety subsystem provides:

- SAFE_OK
- RUN_REQ
- SPEED_SET

The gripper subsystem provides object-held status and analog gripping pressure feedback.

#### Arm Motion Control Subsystem

The Arm Motion Control subsystem provides:

- GRIP_CMD
- ARM_IN_POS

The gripper subsystem provides the OBJ_HELD status signal.

#### Electrical Compatibility

The Gripper & Object Handling subsystem uses nominal 5 V electronics.

The other robotic arm subsystems use lower-voltage electronics.

Digital signal voltage levels, input thresholds, and level-shifting requirements must be verified before connecting the subsystems.

The GRIP_FORCE voltage divider provides a reduced analog output of approximately 0–3.2 V.

All connected subsystems must share a common electrical ground.

---

### External Status LED Circuit

The external status LED is identified as D1.

The LED is controlled by RF0 through the DEBUG_LED signal.

The circuit includes R3, a 330 Ω current-limiting resistor, and JP1, a jumper connection.

The LED current can be estimated using:

$$I_{LED}=\frac{V_{GPIO}-V_F}{R_3}$$

Assuming a nominal GPIO voltage of 5 V and an LED forward voltage of 2 V:

$$I_{LED}=\frac{5-2}{330}$$

$$I_{LED}\approx9.1\text{ mA}$$

The actual LED current depends on the GPIO output voltage and LED forward voltage.

JP1 allows the external LED circuit to be connected or disconnected.

The external LED provides visual feedback during subsystem testing and operation.

The Curiosity Nano onboard LED provides an additional visual status indication.

The firmware is intended to blink the LEDs when their associated team control signals are active and turn them off when those signals are inactive.

---

### Pushbutton Circuit

The external pushbutton is identified as SW1.

The pushbutton is connected to the DEBUG_BUTTON signal and the RF1 digital input.

R4 is a 10 kΩ pull-up resistor that maintains a defined logic-high input when the button is released.

When the button is pressed, the input is connected to ground.

| Pushbutton Condition | Input State |
|---|---|
| Released | Logic High |
| Pressed | Logic Low |

The pushbutton provides a local control input for subsystem testing and standalone demonstrations.

---

### Test Points

The schematic includes electrical test points to support circuit verification and troubleshooting.

| Test Point | Signal | Purpose |
|---|---|---|
| TP1 | RA0 | Measure conditioned force sensor voltage |
| TP2 | SERVO_PWM | Measure servo control pulse timing |

The test points allow measurements using a digital multimeter or oscilloscope.

Additional measurements can be performed through the team connector and power supply connections.

---

## Relationship to Product Requirements

The schematic was developed to support the functional objectives of Team 107's Simple Educational Robotic Arm.

| Product Objective | Supporting Circuit | Design Contribution |
|---|---|---|
| Open and close the gripper | PIC18F57Q43 and servo interface | Provides controlled mechanical actuation |
| Handle lightweight objects | CKK0016 claw and MG996R servo | Provides mechanical gripping capability |
| Monitor gripping pressure | FSR 402 and MCP6004 | Provides analog pressure feedback |
| Limit excessive gripping pressure | ADC and servo control firmware | Stops additional closing movement at a selected threshold |
| Coordinate with other subsystems | J2 eight-pin connector | Provides control and status signals |
| Provide visual status feedback | External and onboard LEDs | Displays subsystem activity |
| Support local testing | Pushbutton and test points | Provides manual input and measurement access |
| Support standalone operation | Barrel jack, fuse, and regulator | Provides external PCB power |
| Maintain affordability | Selected electronic components | Reduces unnecessary hardware complexity |

The schematic supports these design objectives through integrated sensing, actuation, communication, and power regulation.

Complete product requirement compliance requires final mechanical testing and coordinated team operation.

---

## Changes from the Original Schematic

Several design changes were implemented throughout the semester.

| Original Design | Final Design | Reason for Change |
|---|---|---|
| Kitronik Klaw Mk2 | CKK0016 robotic claw | Component availability |
| Original kit servo | MG996R servo | Replacement gripper compatibility |
| Dedicated object detection sensor | Removed | Simplified sensing circuitry |
| External H-bridge motor driver | Removed | Servo includes internal motor control |
| UART communication | Dedicated digital and analog signals | Revised team interface |
| Two four-pin team connectors | Single eight-pin J2 connector | Simplified wiring |
| USB-powered microcontroller | External regulated PCB power | Standalone operation |
| Original blade fuse | Glass fuse and compatible holder | Revised PCB implementation |
| Original force sensor interface | Additional R5 and R6 voltage divider | Reduced analog feedback voltage |
| Single status LED | External and onboard LEDs | Additional visual feedback |

These changes were implemented to address component availability, instructor feedback, PCB fabrication requirements, and team communication requirements.

The final design retains the original force-sensing and servo-control approach while improving subsystem integration.

---

## Schematic Design Verification

The schematic was developed using KiCad.

The design process included component selection, electrical connection verification, footprint assignment, and schematic review.

Electrical Rules Check (ERC) was performed during schematic development.

The schematic was used to develop the custom PCB for the Gripper & Object Handling subsystem.

The schematic, PCB layout, and firmware pin assignments must remain consistent.

---

## Hardware Testing and Verification

Individual hardware testing was performed during breadboard development, PCB assembly, and subsystem bring-up.

| Test | Purpose | Result |
|---|---|---|
| PCB continuity test | Verify electrical connections | Passed |
| PCB power check | Verify regulated supply operation | Passed |
| Force sensor response | Verify voltage changes with applied pressure | Passed |
| Operational amplifier output | Verify conditioned analog signal | Passed |
| External LED test | Verify visual status output | Passed |
| Digital team input test | Verify incoming control signal response | Passed |
| Digital team output test | Verify outgoing status signal | Passed |
| Analog interface test | Verify analog signal operation | Passed |
| Microcontroller programming | Verify firmware upload | Passed |
| Firmware compilation | Verify successful MPLAB X build | Passed |
| Servo mechanical calibration | Verify final opening and closing limits | Additional verification required |
| Servo current measurement | Verify supply requirements | Additional verification required |
| Full team integration | Verify coordinated subsystem operation | Additional verification required |

The PCB successfully completed individual power and PCB check-offs.

The analog GRIP_FORCE feedback signal was tested and demonstrated a reduced voltage range of approximately 0–3.2 V.

Additional testing is required to establish final mechanical gripping performance and complete electrical compatibility between the team subsystems.

---

## Design Limitations

The following limitations were identified during development:

- The L7805 linear regulator has limited efficiency when reducing 9 V to 5 V.
- The MG996R servo has increased current requirements compared with the original servo.
- The FSR requires calibration for accurate force measurements.
- Digital voltage compatibility between the team subsystems requires verification.
- Servo position limits require mechanical calibration.
- The analog force feedback signal depends on the receiving circuit's input impedance.
- Active control signals do not independently confirm that new communication data has been received.

These limitations provide opportunities for future hardware and firmware improvements.

Potential improvements are discussed in the Hardware V2.0 section of this datasheet.

---

## Resources

The following files provide the schematic and associated electronic design resources for the Gripper & Object Handling subsystem.

- [Schematic Download (PNG)](updated_schematics.png)
- [Download Updated KiCad Project ZIP](Gripper_Subsystem_Design_Updated.zip)

The KiCad project archive provides the electronic design files associated with the gripper subsystem.

The downloadable resources support circuit reproduction, troubleshooting, maintenance, and future hardware revisions.

---

## Conclusion

The final Gripper & Object Handling schematic integrates force sensing, analog signal conditioning, embedded control, servo actuation, power regulation, and team communication.

The PIC18F57Q43 Curiosity Nano coordinates the subsystem operation, while the FSR 402 and MCP6004 provide relative gripping pressure feedback.

The CKK0016 robotic claw and MG996R servo provide the mechanical gripping function.

The revised eight-pin team connector supports communication with the User Controls & Safety and Arm Motion Control subsystems.

Individual electrical testing and PCB verification were completed successfully.

The final design provides a foundation for coordinated robotic arm operation and future improvements in power distribution, mechanical calibration, force measurement, and subsystem communication.


The ZIP archive contains the KiCad project files for the gripper subsystem.
