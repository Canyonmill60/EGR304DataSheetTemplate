---
title: Gripper Component Selection
---
---

## Overview

### Component Selection Process

This page documents the final component selection process for the Gripper & Object Handling subsystem of Team 107's Simple Educational Robotic Arm.

The subsystem uses a PIC18F57Q43 Curiosity Nano microcontroller to control a servo-operated gripper and monitor relative gripping pressure through a Force Sensitive Resistor (FSR).

The final gripper mechanism is the CKK0016 robotic claw equipped with an MG996R metal-gear servo motor. This mechanism replaced the originally selected Kitronik Klaw Mk2 due to component availability.

The Interlink Electronics FSR 402 monitors relative gripping pressure. Its signal is converted into an analog voltage using a voltage-divider circuit and conditioned using an MCP6004 operational amplifier before being read by the microcontroller's analog-to-digital converter (ADC).

The subsystem PCB uses an external 9 V DC input, a 1 A fuse, and an L7805 voltage regulator to provide a nominal 5 V supply. The PIC18F57Q43 Curiosity Nano receives power from the PCB during standalone operation rather than through USB.

A separate regulated 5 V supply with sufficient current capacity is recommended for the MG996R servo to prevent excessive loading and heating of the L7805 regulator.

Communication between the robotic arm subsystems is implemented through a single eight-pin connector containing digital control signals, analog signals, status feedback, and a common ground.

The component selection process prioritizes affordability, compatibility, reliability, simplicity, and the ability to handle lightweight objects while monitoring gripping pressure.

The allocated budget for this subsystem is $60. The PIC18F57Q43 Curiosity Nano is already owned and is excluded from the purchasing budget.

The following sections compare the original component alternatives, document the final hardware selections, and explain how the selected components support the robotic arm's product requirements.

## Component Selection 1: Gripper Servo Motor

The gripper requires a servo motor that can open and close its fingers while remaining compact, affordable, and compatible with the PIC18F57Q43 microcontroller. Three TowerPro servo motors were compared.

### Table 1: Servo Motor Comparison

| Solution | Advantages | Disadvantages | Price |
|---|---|---|---|
| **TowerPro SG90** | Lightweight (9 g); inexpensive; PWM controlled; suitable for small grippers | Plastic gears can wear or strip; limited torque for heavier objects | $4.60 |
| **TowerPro MG90S** | Metal gears improve durability; compact (13.4 g); approximately 1.8 kg·cm stall torque at 4.8 V; PWM controlled | More expensive than SG90; limited torque for heavy objects | $9.00 estimated |
| **TowerPro MG996R** | Metal gears; approximately 9.4 kg·cm stall torque at 4.8 V; suitable for heavier gripping loads | Larger (55 g); requires more current; adds weight to the robotic arm | $11.20 |

### Servo Motor Pictures

| SG90 | MG90S | MG996R |
|:---:|:---:|:---:|
| ![TowerPro SG90](SG90.png) | ![TowerPro MG90S](MG90S.png) | ![TowerPro MG996R](MG996R.png) |

### Product Links

- [TowerPro SG90 Digital Servo](https://torqpro.com/product/sg90-digital/)
- [TowerPro MG90S Servo](https://towerpro.com.tw/product/mg90s-3/)
- [TowerPro MG996R Servo](https://torqpro.com/product/mg996r/)


### Selected Component: MG996R Servo Motor

**Servo Model:** MG996R

**Servo Type:** Metal-gear positional servo

**Nominal Supply Voltage:** 5 V

**Reference Stall Torque:** Approximately 9.4 kg·cm at 4.8 V

**Control Method:** Timer-based servo control pulses

**Microcontroller Output:** RB3

**Mechanical Gripper:** CKK0016 robotic claw

#### Selection Explanation

The MG996R servo motor was selected for the final Gripper & Object Handling subsystem of Team 107's Simple Educational Robotic Arm.

The original design used the Kitronik Klaw Mk2 Robotic Gripper Kit with its included servo motor. Due to component availability, the original gripper was replaced with the CKK0016 robotic claw equipped with an MG996R servo.

Compared with the SG90 and MG90S servo motors, the MG996R provides greater torque and metal gears for improved mechanical durability.

The PIC18F57Q43 microcontroller generates servo control pulses through pin RB3 to control the opening and closing of the gripper.

The Interlink FSR 402 force sensor provides feedback to the microcontroller, allowing the firmware to stop further closing movement when a selected gripping pressure threshold is reached.

This feedback-based approach is intended to reduce the risk of damaging lightweight or fragile objects.

#### Power Considerations

The MG996R requires more current than the smaller servo motors considered in the original design.

A separate regulated 5 V power supply with sufficient current capacity is recommended to avoid excessive current draw and heating of the PCB's L7805 voltage regulator.

The servo power supply and subsystem PCB must share a common electrical ground.

#### Product Requirement Support

The selected servo supports the following project objectives:

- Controlled opening and closing of the robotic gripper.
- Handling lightweight objects.
- Integration with force sensor feedback.
- Microcontroller-based position control.
- Improved mechanical durability.
- Compatibility with the robotic arm's subsystem control signals.

**Final Selection Status:** MG996R servo installed with the CKK0016 robotic claw, replacing the originally selected Kitronik gripper.


## Component Selection 2: Object Detection Sensor

The gripper requires an object detection sensor to determine when an object is positioned near the gripping fingers. Three sensors were compared based on cost, detection capability, circuit complexity, and compatibility with the PIC18F57Q43.

### Table 2: Object Sensor Comparison

| Solution | Advantages | Disadvantages | Reference Price |
|---|---|---|---|
| **Vishay TCRT5000** | Compact; low-cost reflective infrared sensing; compatible with a simple transistor interface; suitable for close-range object detection | Detection depends on object reflectivity and distance; requires resistors and signal conditioning | $3.39 (TCRT5000-based module) |
| **Vishay CNY70** | Very inexpensive; compact; simple phototransistor output; low component count | Very short sensing distance; sensitive to object surface and alignment | $0.95 |
| **ST VL53L0X with Adafruit breakout** | Measures distance rather than reflected intensity alone; longer detection range; digital I²C interface | More expensive; requires additional firmware; changes the interface used in the existing block diagram | $14.95 |

### Object Sensor Pictures

| TCRT5000 | CNY70 | VL53L0X |
|:---:|:---:|:---:|
| ![TCRT5000 Infrared Sensor](TCRT5000.png) | ![CNY70 Reflective Sensor](CNY70.png) | ![VL53L0X Distance Sensor](VL53L0X.png) |


### Product Links

- [TCRT5000 infrared sensor module](https://longan-labs.cc/products/2030007)
- [Vishay CNY70 reflective sensor](https://www.addicore.com/products/reflective-optical-sensor-cny70)
- [Adafruit VL53L0X distance sensor](https://www.adafruit.com/product/3317)


### Final Design Decision: Object Detection Sensor Removed

**Original Candidate:** Vishay TCRT5000

**Sensor Type:** Reflective infrared proximity sensor

**Final Selection:** Not included in the revised design

**Design Decision Explanation:**

The original Gripper & Object Handling subsystem
included an infrared object detection sensor to
identify objects positioned near the gripper.

Three sensor alternatives were evaluated:
the Vishay TCRT5000, Vishay CNY70, and
ST VL53L0X.

After revising the subsystem design, the
dedicated infrared object detection sensor
was removed to reduce circuit complexity,
component count, and cost.

The final design uses the Interlink FSR 402
force sensor to monitor gripping pressure
when the gripper contacts an object.

The PIC18F57Q43 receives the conditioned
FSR signal through its ADC input and can
use this information to monitor gripping
pressure.

The FSR does not provide non-contact
object detection. Instead, it provides
feedback when force is applied.

Removing the infrared sensor simplifies
the hardware while maintaining the
subsystem's primary gripping and
force-monitoring functions.

**Final Status:** Infrared object detection
sensor removed from the final schematic.

## Component Selection 3: Grip Force Sensor

The gripper requires a force sensor to monitor contact pressure and reduce the risk of damaging objects. Three sensor options were compared based on size, cost, circuit complexity, and compatibility with the PIC18F57Q43.

### Table 3: Grip Force Sensor Comparison

| Solution | Advantages | Disadvantages | Price |
|---|---|---|---|
| **Interlink FSR 402** | Thin and lightweight; simple voltage-divider interface; suitable for detecting grip pressure | Nonlinear output; not ideal for precise force measurement | $2.99 |
| **Interlink FSR 400** | Compact sensing area; lightweight; compatible with analog measurement | Small sensing area; nonlinear output; mounting alignment matters | $2.99 |
| **SparkFun TAL220 Load Cell** | Better suited to calibrated force measurements; useful for quantitative force feedback | Requires an amplifier or ADC interface; more complicated mechanical mounting | $12.95 |

### Grip Force Sensor Pictures

| FSR 402 | FSR 400 | TAL220 |
|:---:|:---:|:---:|
| ![Interlink FSR 402](FSR402.png) | ![Interlink FSR 400](FSR400.png) | ![TAL220 Load Cell](TAL220.png) |


### Product Links

- [Interlink FSR 402 — $2.99](https://buyinterlinkelectronics.com/products/fsr-model-402)
- [Interlink FSR 400 — $2.99](https://buyinterlinkelectronics.com/products/fsr-model-400)
- [SparkFun TAL220 10kg Load Cell — $12.95](https://www.sparkfun.com/sensors/weight.html)



### Selected Component: Interlink FSR 402

**Manufacturer:** Interlink Electronics

**Part Number:** FSR 402 (30-81794)

**Sensor Type:** Force-sensitive resistor

**Supply Voltage:** 5 V

**Signal Conditioning:** MCP6004 operational amplifier

**Microcontroller Input:** RA0/ANA0

**Team Interface Output:** GRIP_FORCE (J2, Pin 7)

#### Selection Explanation

The Interlink Electronics FSR 402 was selected because it provides a lightweight and affordable method of monitoring relative gripping pressure.

The FSR 402 decreases in resistance when force is applied to its sensing surface. This resistance change is converted into an analog voltage using a voltage-divider circuit with a 10 kΩ resistor.

A 0.1 µF capacitor provides signal filtering to reduce unwanted voltage fluctuations.

The MCP6004 operational amplifier is configured as a voltage follower to buffer the force sensor signal before it reaches the PIC18F57Q43 microcontroller.

The conditioned analog signal is connected to RA0/ANA0, allowing the microcontroller's ADC to monitor relative gripping pressure.

The firmware uses a selected pressure threshold to stop further closing movement of the MG996R servo when sufficient gripping pressure is detected.

Compared with the FSR 400 and TAL220 load cell, the FSR 402 offers a practical balance of cost, size, and circuit simplicity.

#### Team Interface

The conditioned force sensor signal is also connected to a voltage divider consisting of a 10 kΩ resistor and an 18 kΩ resistor.

This voltage divider reduces the nominal 0–5 V signal to approximately 0–3.2 V for the GRIP_FORCE output on pin 7 of connector J2.

This allows relative gripping pressure information to be shared with the other robotic arm subsystems.

The GRIP_FORCE signal is generated directly by the analog circuitry rather than by a microcontroller output pin.

#### Hardware Testing

The force sensor and signal-conditioning circuitry were tested during breadboard development and PCB verification.

The following functions were verified during subsystem testing:

- Force sensor response to applied pressure.
- MCP6004 analog output response.
- Microcontroller ADC-based pressure detection.
- LED response to applied and released pressure.
- Approximately 0–3.2 V output at the GRIP_FORCE interface.
- PCB power and continuity checks.

The FSR 402 provides relative pressure measurements rather than calibrated force measurements in Newtons.

#### Product Requirement Support

The selected force sensor supports the following project objectives:

- Monitoring gripping pressure.
- Providing feedback to the microcontroller.
- Reducing the risk of damaging fragile objects.
- Supporting automatic grip-force limiting.
- Providing analog feedback to other subsystems.
- Maintaining a low-cost and compact design.

#### Final Selected Components

| Parameter | Final Selection |
|---|---|
| Force Sensor | Interlink FSR 402 |
| Part Number | 30-81794 |
| Operational Amplifier | MCP6004 |
| Sensor Divider Resistor | 10 kΩ |
| Filter Capacitor | 0.1 µF |
| Microcontroller Input | RA0/ANA0 |
| Nominal Conditioned Signal | 0–5 V |
| Team Interface Divider | 10 kΩ and 18 kΩ |
| Team Interface Output | GRIP_FORCE |
| Team Connector Pin | J2, Pin 7 |
| Nominal Team Output Range | 0–3.2 V |

**Final Selection Status:** Retained in the final PCB design and verified through electrical subsystem testing.

## Component Selection 4: Gripper Mechanism

The gripper mechanism must open and close around lightweight objects while remaining compact and affordable. Three commercial mechanisms were compared.

### Table 4: Gripper Mechanism Comparison

| Solution | Advantages | Disadvantages | Reference Price |
|---|---|---|---|
| **Kitronik Klaw MK2** | Low cost; servo-operated design; educational assembly kit | Servo compatibility and mounting require verification; plastic construction | $11.94 |
| **Lynxmotion A Style Gripper Kit** | Mechanical gripper designed for robotics; larger jaw opening; separate servo selection | Requires a compatible servo and mounting hardware; larger mechanism | $13.08 |
| **Pololu Micro Gripper Kit with Position Feedback Servo** | Compact; parallel gripping jaws; included feedback servo | More expensive; included servo would replace the planned MG90S | $29.95 |

### Gripper Mechanism Pictures

| Kitronik Klaw MK2 | Lynxmotion A Style | Pololu Micro Gripper |
|:---:|:---:|:---:|
| ![Kitronik Klaw MK2](KlawMK2.png) | ![Lynxmotion A Style Gripper](LynxmotionGripper.png) | ![Pololu Micro Gripper](PololuGripper.png) |


### Product Links

- [Kitronik Klaw MK2](https://www.robotshop.com/products/kitronik-klaw-mk2-robotic-gripper-kit)
- [Lynxmotion A Style Gripper Kit](https://www.robotshop.com/products/lynxmotion-a-style-gripper-kit)
- [Pololu Micro Gripper Kit](https://www.robotshop.com/products/pololu-micro-gripper-kit-position-feedback-servo)



### Final Selected Component: CKK0016 Robotic Claw


#### Final Gripper Mechanism

![Final CKK0016 Robotic Claw](Final_Gripper_Mechanism.png)

*Figure: Final CKK0016 robotic claw equipped with the MG996R servo motor.*


**Product Model:** CKK0016

**Actuation:** MG996R metal-gear servo motor

**Control Method:** Timer-based servo control pulses

**Microcontroller Output:** RB3

**Force Feedback Sensor:** Interlink FSR 402

**PCB Connection:** J1 three-pin servo connector

#### Selection Explanation

The CKK0016 robotic claw was selected as the final gripping mechanism for Team 107's Simple Educational Robotic Arm.

The original design used the Kitronik Klaw Mk2 Robotic Gripper Kit. However, due to component availability, the original gripper was replaced with the CKK0016 robotic claw equipped with an MG996R servo motor.

The replacement gripper maintains the original servo-based design approach without requiring an external H-bridge motor driver.

The PIC18F57Q43 microcontroller controls the opening and closing of the gripper by generating servo control pulses through pin RB3.

The Interlink FSR 402 force sensor provides relative gripping pressure feedback. The firmware is designed to stop further closing movement when the selected pressure threshold is reached.

This approach is intended to reduce excessive gripping pressure when handling lightweight or fragile objects.

#### Mechanical and Electrical Integration

The MG996R servo uses three electrical connections for power, ground, and the servo control signal.

The PCB includes connector J1 to provide the servo interface.

| J1 Pin | Signal | Servo Wire Color |
|---|---|---|
| 1 | SERVO_PWM (RB3) | Orange |
| 2 | Regulated 5 V | Red |
| 3 | GND | Brown |

Due to the increased current requirements of the MG996R, a separate regulated 5 V servo power supply is recommended.

When using a separate servo power supply, the servo power wire must be disconnected from J1 pin 2 to prevent connecting two power supplies together. The servo and PCB must maintain a common ground.

#### Design Changes

| Original Design | Final Design |
|---|---|
| Kitronik Klaw Mk2 | CKK0016 robotic claw |
| Included mini servo | MG996R metal-gear servo |
| Dedicated object detection sensor | Removed |
| FSR 402 force sensor | Retained |
| Servo control signal | Retained on RB3 |
| H-bridge motor driver | Not required |
| Shared regulated servo power | Separate servo supply recommended |

#### Product Requirement Support

The selected gripper mechanism supports the following project objectives:

- Opening and closing under microcontroller control.
- Gripping and releasing lightweight objects.
- Integration with force sensor feedback.
- Adjustable gripping pressure thresholds.
- Mechanical integration with the robotic arm.
- Educational demonstration of embedded control systems.

#### Final Design Considerations

The replacement gripper maintains the intended functionality of the original subsystem design.

Servo position limits, mechanical alignment, current consumption, and gripping pressure thresholds must be verified to ensure reliable operation.

**Final Selection Status:** CKK0016 robotic claw with MG996R servo selected as the final gripping mechanism.



## Component Selection 5: Power Supply and Voltage Regulation

The Gripper & Object Handling subsystem requires regulated power for the PIC18F57Q43 microcontroller, object detection sensor, force sensor, and servo motor. The design uses a USB power source and must provide a stable supply voltage while maintaining a common ground between components.

Three voltage regulator options were compared based on cost, output current, efficiency, and ease of integration.

### Table 5: Voltage Regulator Comparison

| Solution | Advantages | Disadvantages | Reference Price |
|---|---|---|---|
| **ST L7805CV Linear Regulator** | Simple circuit; regulated 5 V output; widely available; low electrical noise | Requires sufficient input voltage above 5 V; dissipates heat; limited output current | Approximately $1–$2 |
| **Texas Instruments LM2940CT-5.0 Linear Regulator** | Regulated 5 V output; lower dropout than a traditional 7805; relatively simple circuit | Still requires input voltage above 5 V; dissipates heat; capacitor requirements must be followed | Approximately $2–$4 |
| **Pololu D24V22F5 Switching Regulator** | Regulated 5 V output; high efficiency; suitable for higher current loads | More expensive; switching noise; not a linear regulator | Approximately $10–$15 |

### Voltage Regulator Pictures

| ST L7805CV | TI LM2940 | Pololu D24V22F5 |
|:---:|:---:|:---:|
| ![ST L7805CV Linear Regulator](L7805CV.png) | ![TI LM2940 Linear Regulator](LM2940.png) | ![Pololu D24V22F5 Switching Regulator](D24V22F5.png) |


### Product Links

- [ST L7805CV regulator](https://www.st.com/en/power-management/l78.html)
- [Texas Instruments LM2940 regulator](https://www.ti.com/product/LM2940-N)
- [Pololu voltage regulator products](https://www.pololu.com/category/131/step-down-voltage-regulators)


### Selected Regulation Approach

**External Power Input:** 9 V DC

**Input Protection:** 1 A fuse

**Selected Voltage Regulator:** ST L7805CV

**Regulated Output:** Nominal 5 V DC

**Microcontroller Power:** USB connection

**Servo Power:** External regulated 5 V rail

### Selection Explanation

The Gripper & Object Handling subsystem uses an
external 9 V DC power supply to provide power
for the gripper and associated electronics.

The 9 V input passes through a 1 A fuse before
reaching the L7805 linear voltage regulator.

The L7805 converts the external 9 V input into
a nominal 5 V output for the servo and external
sensor circuitry.

The PIC18F57Q43 Curiosity Nano is powered
separately through its USB connection.

A common electrical ground is required between
the PIC and the externally powered circuitry
to provide a reference for control and
sensor signals.

The L7805 was selected because it provides
a straightforward method of obtaining a
regulated 5 V output from a higher DC input.

The LM2940 and Pololu switching regulator
were also considered as alternatives.

The L7805 has the disadvantage of dissipating
the voltage difference between its input and
output as heat.

### Voltage Regulator Power Calculation

Input Voltage = 9 V
Output Voltage = 5 V

Voltage Drop = 9 V - 5 V = 4 V

Approximate Regulator Power Dissipation:

P_regulator = (V_in - V_out) × I_load

P_regulator = 4 V × I_load

For example, at a 500 mA output current:

P_regulator = 4 V × 0.5 A = 2 W

This is an illustrative calculation, not a
measured servo operating current.

### Design Verification Requirements

Before finalizing the hardware, the following
items must be verified:

- Servo operating and stall current
- External 9 V supply current rating
- L7805 maximum output current
- Regulator temperature and heatsinking
- Compatibility of the 5 V servo control signal
  with the PIC's actual GPIO voltage
- Correct common-ground connections

The 1 A fuse provides input overcurrent
protection but does not replace thermal
protection or regulator current verification.

**Final Selection Status:** L7805 selected
for the revised schematic. Current capacity
and thermal suitability remain pending
verification.


## PIC18F57Q43 Pin Connections

The following table documents the connections
shown in the updated KiCad schematic.

| PIC Pin | Signal Name | Connected Component | Function |
|---|---|---|---|
| RA0 | RA0 | MCP6004 / FSR 402 | Analog force sensor input |
| RB3 | SERVO_PWM | Kitronik Klaw Mk2 | Servo control output |
| RB4 | UART_TX | J2 connector | UART transmit |
| RE2 | UART_RX | J2 connector | UART receive |
| RF0 | DEBUG_LED | Debug LED circuit | Digital output |
| ID (verify) | DEBUG_BUTTON | Pushbutton SW1 | Intended digital input |
| RD7 | EXP_IO1 | J4 connector | Expansion signal |
| RD6 | EXP_IO2 | J4 connector | Expansion signal |

**Note:** These assignments are taken from the
revised KiCad schematic. The actual microcontroller
pin capabilities, peripheral mappings, and debug
button connection must be verified against the
PIC18F57Q43 Curiosity Nano hardware documentation
and MCC configuration before implementation.


## Team Connector Interface

The Gripper & Object Handling subsystem includes
two 4-pin connectors for communication and
expansion connections.

### Connector J2 — Communication Interface

| Connector Pin | Signal | Function |
|---|---|---|
| 1 | UART_RX | Receives serial data |
| 2 | UART_TX | Transmits serial data |
| 3 | RA0 | Analog force sensor signal |
| 4 | GND | Common electrical ground |

J2 provides communication signals and access to
the analog force sensor signal.

### Connector J4 — Power and Expansion Interface

| Connector Pin | Signal | Function |
|---|---|---|
| 1 | +5V | Regulated 5 V supply |
| 2 | GND | Common electrical ground |
| 3 | EXP_IO1 | Expansion connection |
| 4 | EXP_IO2 | Expansion connection |

J4 provides connections for the regulated
5 V rail, ground, and two expansion signals.

### Design Considerations

The connector assignments reflect the updated
KiCad schematic.

UART signal direction, voltage compatibility,
common grounding, and connector current ratings
must be verified before connecting the subsystem
to other robotic arm electronics.

The 5 V connection must not be used to power
another subsystem unless the regulator and
wiring have sufficient current capacity.


**Design Note:** Signal directions, physical header pin numbering, analog voltage limits, and PIC peripheral pin assignments must be checked against the final team interface agreement and hardware documentation. The connectors must not carry servo motor power unless specifically designed and rated for that purpose.


## Preliminary Subsystem Budget

The allocated budget for the Gripper & Object
Handling subsystem is $60.

The PIC18F57Q43 Curiosity Nano is already owned
and is excluded from the purchasing budget.

The final design uses the Kitronik Klaw Mk2
Robotic Gripper Kit, which includes its servo
motor. A separate TowerPro MG90S is therefore
not required.

The TCRT5000 infrared object sensor has also
been removed from the final design.

### Selected Components

| Component | Selection |
|---|---|
| Kitronik Klaw Mk2 with servo | Part 25104 |
| Interlink FSR 402 | Part 30-81794 |
| MCP6004 operational amplifier | MCP6004-I/P |
| L7805 voltage regulator | L7805CV |
| Fuse and fuse holder | 1 A input protection |
| Resistors and capacitors | Supporting circuitry |
| Connectors and wiring | Subsystem interfaces |
| PIC18F57Q43 Curiosity Nano | Already owned |

### Budget Status

**Allocated Budget:** $60.00

**Latest BOM Subtotal:** $44.30

**Estimated Remaining Budget:** $15.70

The subtotal is based on the latest component
purchasing estimate and excludes shipping
and applicable taxes.

The component costs and remaining budget
must be confirmed against the final BOM
and purchase records.

The selected components support the gripper's
servo control, force sensing, power regulation,
and communication requirements while remaining
within the preliminary subsystem budget.


## MPLAB Code Configurator (MCC) Configuration

The Gripper & Object Handling subsystem uses the
PIC18F57Q43 Curiosity Nano microcontroller.

MPLAB Code Configurator (MCC) will be used to
configure the microcontroller peripherals required
for force sensing, servo control, communication,
and debugging.

### Planned Peripheral Configuration

| Peripheral | Planned Pin | Function |
|---|---|---|
| ADC | RA0 / ANA0 | Read conditioned FSR signal |
| PWM or Timer | RB3 | Generate servo control pulses |
| UART TX | RB4 | Transmit serial data |
| UART RX | RE2 | Receive serial data |
| GPIO Output | RF0 | Control debug LED |
| GPIO Input | TBD | Read debug pushbutton |
| GPIO / Expansion | RD7 | Expansion IO1 |
| GPIO / Expansion | RD6 | Expansion IO2 |

### ADC Configuration

The ADC will measure the analog voltage produced
by the FSR 402 sensing circuit and MCP6004
operational amplifier.

The intended analog input is RA0/ANA0.

The ADC reference voltage and input signal range
must be verified against the actual PIC supply
voltage before hardware testing.

### Servo Control Configuration

A PWM peripheral or timer-based pulse generation
method will control the Kitronik Klaw Mk2 servo.

The intended servo signal is SERVO_PWM on RB3.

The selected MCC peripheral and pin routing
must be verified to support this output.

### UART Configuration

The UART interface will allow communication
between the gripper subsystem and other robotic
arm subsystems.

Planned signals:

- UART_TX: RB4
- UART_RX: RE2

The UART peripheral selection, PPS configuration,
baud rate, and voltage compatibility must be
verified in MCC.

### GPIO Configuration

The debug LED will use an output signal on RF0.

The debug pushbutton will require a valid
digital input pin. Its connection must be
corrected or verified against the Curiosity
Nano hardware documentation.

RD7 and RD6 are reserved for expansion signals.

### Configuration Status

The pin assignments above reflect the current
KiCad schematic.

Final MCC settings, peripheral routing,
clock configuration, and successful firmware
operation remain pending verification.

Screenshots of the completed MCC configuration
will be added after the settings are confirmed.
