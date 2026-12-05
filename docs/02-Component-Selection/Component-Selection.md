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

The Gripper & Object Handling subsystem requires regulated power for the PIC18F57Q43 microcontroller, MCP6004 operational amplifier, FSR 402 force sensor, status LEDs, and servo motor.

The final PCB uses an external 9 V DC power source and an L7805 linear voltage regulator to provide a nominal 5 V supply for the onboard electronics.

Three voltage regulator options were compared based on cost, output current, efficiency, thermal performance, and ease of integration.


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

**Power Input Connector:** J4 barrel jack

**Input Protection:** 1 A glass fuse

**Selected Voltage Regulator:** ST L7805CV

**Regulated Output:** Nominal 5 V DC

**Microcontroller Power:** External regulated PCB supply through VTG

**Servo Power:** Separate regulated 5 V supply recommended

#### Selection Explanation

The Gripper & Object Handling subsystem uses an external 9 V DC power supply connected through the PCB barrel jack.

The input power passes through a 1 A fuse before reaching the L7805 linear voltage regulator.

The L7805 converts the external 9 V input into a nominal 5 V output for the onboard electronics.

Unlike the original design, the PIC18F57Q43 Curiosity Nano receives power from the PCB during standalone operation rather than through its USB connection.

The regulated 5 V rail supplies the microcontroller, MCP6004 operational amplifier, FSR 402 sensing circuit, and supporting electronics.

Bypass capacitors are included to improve supply stability and reduce electrical noise.

The L7805 was selected because of its low cost, availability, simple implementation, and compatibility with the subsystem's voltage requirements.

#### Microcontroller Power Configuration

| Connection | Function |
|---|---|
| VTG | External regulated 5 V supply |
| VOFF | Connected to ground to disable the onboard target regulator |
| GND | Common electrical ground |
| USB | Programming and debugging; disconnected during standalone operation |

#### Servo Power Considerations

The final MG996R servo has greater current requirements than the originally selected mini servo.

The existing L7805 regulator may not safely support the servo's peak current requirements without excessive heating or voltage fluctuations.

A separate regulated 5 V supply with sufficient current capacity is therefore recommended for the servo.

The servo supply and subsystem PCB must share a common electrical ground.

When using a separate servo power supply, the servo's positive power wire must be disconnected from the PCB's J1 pin 2 to prevent connecting two independent power supplies together.

#### Voltage Regulator Power Calculation

The approximate power dissipated by the linear voltage regulator is calculated using:

$$P_{regulator} = (V_{in} - V_{out})I_{load}$$

For the selected voltage regulator:

$$V_{in} = 9\text{ V}$$

$$V_{out} = 5\text{ V}$$

$$P_{regulator} = (9-5)I_{load}$$

$$P_{regulator} = 4I_{load}$$

| Example Load Current | Estimated Regulator Dissipation |
|---|---|
| 25 mA | 0.10 W |
| 50 mA | 0.20 W |
| 100 mA | 0.40 W |
| 250 mA | 1.00 W |
| 500 mA | 2.00 W |
| 1 A | 4.00 W |

These calculations represent illustrative load conditions rather than measured subsystem current consumption.

The calculations demonstrate that increasing the load current significantly increases the heat dissipated by the L7805 regulator.

#### Regulator Efficiency

The approximate ideal efficiency of the linear regulator, neglecting its quiescent current, is:

$$\eta = \frac{V_{out}}{V_{in}}\times100\%$$

$$\eta = \frac{5}{9}\times100\%$$

$$\eta \approx 55.6\%$$

A switching voltage regulator could improve efficiency and reduce heat dissipation in a future hardware revision.

#### Input Protection

A 1 A glass fuse provides input overcurrent protection for the PCB.

The fuse does not replace regulator thermal protection, current-capacity verification, or appropriate servo power supply sizing.

#### Hardware Verification

The assembled PCB successfully completed the following subsystem checks:

- PCB continuity testing.
- Power supply verification.
- Microcontroller operation.
- Force sensor circuit operation.
- Status LED operation.
- Individual PCB power check-off.

The servo's peak current consumption and the regulator's thermal performance under sustained loading require additional verification.

#### Product Requirement Support

The selected power regulation approach supports the following project objectives:

- Stable power for the embedded control electronics.
- Standalone operation without USB power.
- Input overcurrent protection.
- Reliable analog sensor measurements.
- Affordable subsystem implementation.
- Integration with the other robotic arm subsystems.

**Final Selection Status:** L7805CV retained in the fabricated PCB. Electrical power verification completed, with a separate servo power supply recommended for higher-current operation.




## PIC18F57Q43 Pin Connections

The Gripper & Object Handling subsystem uses the PIC18F57Q43 Curiosity Nano microcontroller to process analog sensor information, control the servo motor, communicate with other subsystems, and provide visual status feedback.

The final pin assignments reflect the revised schematic, fabricated PCB, and subsystem firmware design.

### Final Microcontroller Pin Assignments

| PIC Pin | Signal Name | Direction | Connected Component | Function |
|---|---|---|---|---|
| RA0 | GRIP_SENSOR | Analog Input | MCP6004 | Read conditioned FSR signal |
| RA1 | SPEED_SET | Analog Input | J2 Pin 6 | Receive speed setting |
| RB3 | SERVO_PWM | Digital Output | J1 Pin 1 | Control MG996R servo |
| RD0 | SAFE_OK | Digital Input | J2 Pin 1 | Receive safety status |
| RD1 | RUN_REQ | Digital Input | J2 Pin 2 | Receive run request |
| RD2 | GRIP_CMD | Digital Input | J2 Pin 3 | Receive gripper command |
| RD3 | OBJ_HELD | Digital Output | J2 Pin 4 | Transmit object-held status |
| RD4 | ARM_IN_POS | Digital Input | J2 Pin 5 | Receive arm position status |
| RF0 | DEBUG_LED | Digital Output | D1 | Control external PCB LED |
| RF1 | DEBUG_BUTTON | Digital Input | SW1 | Read pushbutton |
| RF3 | ONBOARD_LED | Digital Output | Curiosity Nano LED | Provide additional status feedback |

### Microcontroller Power Connections

| Connection | Function |
|---|---|
| VTG | External regulated 5 V supply |
| VOFF | Disable onboard target voltage regulator |
| GND | Common electrical ground |
| USB | Programming and debugging |

During standalone operation, the PIC18F57Q43 Curiosity Nano receives regulated power from the PCB rather than through USB.

### Analog Signal Connections

The RA0 analog input receives the conditioned force sensor signal from the MCP6004 operational amplifier.

The RA1 analog input receives the SPEED_SET signal from the team interface.

The GRIP_FORCE output on J2 pin 7 is generated directly by the analog voltage-divider circuitry and does not require a separate microcontroller output pin.

### Digital Signal Connections

Digital inputs allow the gripper subsystem to receive safety information, run requests, gripping commands, and arm position information.

The OBJ_HELD digital output provides gripping status information to the other robotic arm subsystems.

The external PCB LED and onboard Curiosity Nano LED provide visual indications of subsystem activity.

The external pushbutton provides a local input for subsystem testing and control.

### Changes from the Original Design

- Removed UART transmit and receive assignments.
- Removed unused expansion signal assignments.
- Replaced the original communication interface with a single eight-pin team connector.
- Assigned RF1 to the external pushbutton.
- Retained RB3 for servo control.
- Retained RA0 for force sensor measurements.
- Added RA1 for the analog speed setting.
- Added dedicated digital control and feedback signals.
- Added onboard LED status indication.
- Updated microcontroller power connections for standalone operation.

### Electrical Compatibility

The gripper subsystem operates using a nominal 5 V supply, while the other robotic arm subsystems may operate at 3.3 V.

Digital signal voltage levels, input thresholds, and level-shifting requirements must be verified before connecting the subsystems.

The GRIP_FORCE analog output includes a voltage divider to reduce its nominal maximum voltage to approximately 3.2 V.

All connected subsystems must share a common electrical ground.

### Verification Status

Individual PCB power, continuity, force sensor, LED, and interface signal tests were completed.

Complete team integration and electrical compatibility must be verified before final system operation.




## Team Connector Interface

The Gripper & Object Handling subsystem communicates with the other two subsystems of Team 107's Simple Educational Robotic Arm through a single eight-pin connector.

The original design included two four-pin connectors and UART communication. The final design replaces these connectors with a single eight-pin interface containing dedicated digital control signals, analog signals, status feedback, and a common electrical ground.

### Connector J2 — Team Communication Interface

| J2 Pin | Signal | PIC Pin | Direction | Function |
|---|---|---|---|---|
| 1 | SAFE_OK | RD0 | Input | Receive safety status |
| 2 | RUN_REQ | RD1 | Input | Receive run request |
| 3 | GRIP_CMD | RD2 | Input | Receive gripper command |
| 4 | OBJ_HELD | RD3 | Output | Report object-held status |
| 5 | ARM_IN_POS | RD4 | Input | Receive arm position status |
| 6 | SPEED_SET | RA1 | Analog Input | Receive speed setting |
| 7 | GRIP_FORCE | N/A | Analog Output | Provide relative gripping pressure |
| 8 | GND | GND | Common Ground | Shared electrical reference |

Signal directions are defined relative to the Gripper & Object Handling subsystem.

### User Controls & Safety Subsystem Interface

The User Controls & Safety subsystem provides the following signals:

- SAFE_OK: Indicates whether the system is permitted to operate.
- RUN_REQ: Requests system operation.
- SPEED_SET: Provides an analog speed setting.

The Gripper & Object Handling subsystem provides gripping pressure and object-held status feedback to the User Controls & Safety subsystem.

### Arm Motion Control Subsystem Interface

The Arm Motion Control subsystem provides the following signals:

- GRIP_CMD: Requests gripper operation.
- ARM_IN_POS: Indicates that the robotic arm has reached its intended position.

The Gripper & Object Handling subsystem provides the OBJ_HELD signal to indicate whether the gripping pressure threshold has been reached.

### Analog Force Feedback

The GRIP_FORCE signal is generated directly by the MCP6004 signal-conditioning circuit and a voltage divider consisting of a 10 kΩ resistor and an 18 kΩ resistor.

The nominal maximum output voltage is calculated using:

$$V_{out}=V_{in}\frac{R_2}{R_1+R_2}$$

$$V_{out}=5\frac{18}{10+18}$$

$$V_{out}\approx3.21\text{ V}$$

This voltage divider reduces the nominal 0–5 V conditioned force sensor signal to approximately 0–3.2 V for the team interface.

### Connector J1 — Servo Interface

| J1 Pin | Signal | Function |
|---|---|---|
| 1 | SERVO_PWM | Servo control signal from RB3 |
| 2 | +5V | PCB regulated power connection |
| 3 | GND | Common electrical ground |

A separate regulated 5 V power supply is recommended for the MG996R servo due to its increased current requirements.

When using a separate servo power supply, J1 pin 2 must not be connected to the servo's positive power wire. The servo and PCB must maintain a common ground.

### Connector J4 — External Power Input

J4 is the barrel jack used to connect the external 9 V DC power supply.

The input passes through the 1 A fuse and L7805 voltage regulator to provide a nominal 5 V supply for the onboard electronics.

### Electrical Compatibility

The Gripper & Object Handling subsystem operates at a nominal 5 V supply voltage.

The other robotic arm subsystems operate using lower-voltage electronics. Digital input thresholds and output voltage compatibility must be verified before connecting the team interface.

Appropriate level shifting and fail-safe input biasing must be implemented where required.

All connected subsystems must share a common electrical ground.

The J2 team connector is intended for control and feedback signals rather than servo motor power distribution.

### Hardware Verification

Individual subsystem testing included:

- Connector continuity testing.
- Digital input response testing.
- Digital output voltage testing.
- Analog input testing.
- GRIP_FORCE analog output testing.
- External PCB LED operation.
- PCB power verification.

The individual electrical interface tests were completed successfully. Full team integration and coordinated robotic arm operation require additional verification.

### Final Design Improvements

The revised connector interface provides several improvements over the original design:

- Combines two connectors into one eight-pin connector.
- Eliminates unnecessary UART communication.
- Provides dedicated control and feedback signals.
- Simplifies wiring between team subsystems.
- Provides scaled analog gripping pressure feedback.
- Supports coordinated robotic arm operation.
- Separates communication signals from motor power.

**Final Selection Status:** Single eight-pin J2 team interface implemented on the fabricated PCB.




## Subsystem Budget

The allocated budget for the Gripper & Object Handling subsystem of Team 107's Simple Educational Robotic Arm is $60.00.

The PIC18F57Q43 Curiosity Nano microcontroller was already owned and is excluded from the component purchasing budget.

### Final Selected Components

| Component | Final Selection | Purpose |
|---|---|---|
| Microcontroller | PIC18F57Q43 Curiosity Nano | Embedded control |
| Gripper Mechanism | CKK0016 robotic claw | Object handling |
| Servo Motor | MG996R | Gripper actuation |
| Force Sensor | Interlink FSR 402 | Grip pressure feedback |
| Operational Amplifier | MCP6004-I/P | Analog signal conditioning |
| Voltage Regulator | L7805CV | 5 V power regulation |
| Fuse and Fuse Holder | 1 A glass fuse | Input protection |
| Resistors and Capacitors | Supporting circuitry | Filtering and voltage division |
| Connectors and Wiring | PCB interfaces | Power and signal connections |
| Custom PCB | Fabricated subsystem PCB | Hardware integration |

### Original Budget Estimate

| Budget Item | Amount |
|---|---:|
| Allocated Subsystem Budget | $60.00 |
| Original BOM Subtotal | $44.30 |
| Original Estimated Remaining Budget | $15.70 |

The original BOM estimate was developed using the Kitronik Klaw Mk2 Robotic Gripper Kit and the supporting electronic components.

The replacement of the Kitronik gripper with the CKK0016 robotic claw and MG996R servo requires an updated final cost calculation.

The original estimate excludes shipping and applicable taxes and does not represent the confirmed final purchasing total.

### Cost Reduction Decisions

Several design decisions were implemented to reduce component costs and circuit complexity:

- Reused the previously owned PIC18F57Q43 Curiosity Nano.
- Removed the dedicated infrared object detection sensor.
- Eliminated the need for an external H-bridge motor driver.
- Used an affordable FSR-based force sensing circuit.
- Combined two communication connectors into one eight-pin connector.
- Retained the existing L7805 voltage regulator.
- Used readily available electronic components.

### Final Budget Considerations

The final design prioritizes affordability while maintaining the required sensing, actuation, power regulation, and subsystem communication functions.

The replacement gripper and servo preserve the original servo-based control approach without requiring a complete redesign of the fabricated PCB.

The final purchasing total must account for the replacement gripper, servo motor, PCB fabrication, and any additional purchased hardware.

The final Bill of Materials documents the component quantities, part numbers, and purchasing costs associated with the completed subsystem.




## MPLAB Code Configurator (MCC) Configuration

The Gripper & Object Handling subsystem uses the PIC18F57Q43 Curiosity Nano microcontroller.

MPLAB X IDE and MPLAB Code Configurator (MCC) were used during firmware development to configure the microcontroller and its peripherals.

The final firmware design incorporates analog force sensing, timer-based servo control, digital subsystem communication, pushbutton control, and LED status indications.

### Final Peripheral and GPIO Assignments

| Peripheral | PIC Pin | Configuration | Function |
|---|---|---|---|
| ADC | RA0 / ANA0 | Analog Input | Read conditioned FSR signal |
| ADC | RA1 / ANA1 | Analog Input | Read SPEED_SET signal |
| Timer-Based Servo Control | RB3 | Digital Output | Generate servo control pulses |
| GPIO | RD0 | Digital Input | Receive SAFE_OK |
| GPIO | RD1 | Digital Input | Receive RUN_REQ |
| GPIO | RD2 | Digital Input | Receive GRIP_CMD |
| GPIO | RD3 | Digital Output | Generate OBJ_HELD |
| GPIO | RD4 | Digital Input | Receive ARM_IN_POS |
| GPIO | RF0 | Digital Output | Control external PCB LED |
| GPIO | RF1 | Digital Input | Read external pushbutton |
| GPIO | RF3 | Digital Output | Control onboard LED |
| Timer1 | Internal | Timer | Servo timing and firmware timing |

### ADC Configuration

The analog-to-digital converter measures the conditioned voltage produced by the FSR 402 force sensor and MCP6004 operational amplifier.

RA0 is assigned to the gripping pressure measurement.

RA1 is assigned to the analog SPEED_SET signal received through the team interface.

The firmware compares the force sensor measurement against a selected pressure threshold to determine when further servo closing movement should stop.

The force sensor threshold can be adjusted in the firmware to accommodate different objects.

### Servo Control Configuration

The MG996R servo motor receives its control signal through RB3.

Timer-based pulse generation provides a nominal 20 ms servo control period, corresponding to a frequency of approximately 50 Hz.

The servo position is controlled by adjusting the pulse width.

The firmware is designed to gradually close the gripper while monitoring the force sensor measurement.

When the selected gripping pressure threshold is reached, further closing movement is stopped.

Servo pulse-width limits and gripping pressure thresholds require mechanical testing and calibration.

### Team Communication Configuration

The final design uses dedicated digital and analog signals instead of UART communication.

The microcontroller receives safety, run request, gripper command, and arm position signals through the J2 connector.

The OBJ_HELD signal provides digital feedback to the other robotic arm subsystems.

The GRIP_FORCE analog feedback signal is generated directly by the external signal-conditioning circuitry.

### Pushbutton Configuration

The external pushbutton is connected to RF1.

The pushbutton provides an active-low digital input for local subsystem testing and control.

A pull-up resistor maintains a defined input voltage when the pushbutton is released.

### LED Configuration

The subsystem includes two visual status indicators.

| Indicator | PIC Pin | Active State |
|---|---|---|
| External PCB LED (D1) | RF0 | Active High |
| Curiosity Nano Onboard LED | RF3 | Active Low |

The firmware uses these LEDs to provide visual indications of incoming subsystem control activity.

The LEDs are intended to blink when their associated control signals are active and remain off when those signals are inactive.

### Firmware Design

The final firmware design incorporates the following functions:

- Initialize the microcontroller and required peripherals.
- Monitor incoming team control signals.
- Read the FSR 402 force sensor.
- Read the analog speed setting.
- Generate servo control pulses.
- Monitor gripping pressure during closing.
- Stop further closing when the pressure threshold is reached.
- Generate object-held status feedback.
- Provide visual subsystem status indications.
- Support local pushbutton testing.

### Firmware and Hardware Verification

The following development and electrical tests were completed:

- Successful firmware compilation in MPLAB X IDE.
- Microcontroller programming.
- Force sensor ADC testing.
- External LED testing.
- Digital input testing.
- Digital output testing.
- Analog interface testing.
- PCB power verification.

The final firmware project will be provided in the Resources section of the individual datasheet.

Complete mechanical calibration, final servo current measurements, and coordinated team operation require additional verification.

### Changes from the Original MCC Configuration

| Original Configuration | Final Configuration |
|---|---|
| UART transmit and receive | Dedicated digital control signals |
| Unused expansion pins | Assigned team interface signals |
| Unassigned pushbutton input | RF1 digital input |
| Single debug LED | External and onboard status LEDs |
| Single analog sensor input | Force sensor and speed setting inputs |
| Original mini servo | MG996R servo |
| USB-powered operation | External PCB-powered operation |

The revised configuration supports the final fabricated PCB and the updated Gripper & Object Handling subsystem design.


## Final Major Component Selection

The following table summarizes the major components selected for the final Gripper & Object Handling subsystem of Team 107's Simple Educational Robotic Arm.

These components provide the primary embedded control, mechanical actuation, force sensing, signal conditioning, and power regulation functions.

| Component | Manufacturer | Model / Part Number | Primary Function | Selection Justification |
|---|---|---|---|---|
| Microcontroller | Microchip Technology | PIC18F57Q43 Curiosity Nano | Embedded subsystem control | Provides ADC, timers, and digital I/O required for subsystem operation |
| Robotic Gripper | CKK0016 product supplier | CKK0016 | Mechanical object handling | Replacement gripping mechanism compatible with servo-based control |
| Servo Motor | MG996R product supplier | MG996R | Gripper actuation | Metal gears and increased torque compared with smaller servo alternatives |
| Force Sensor | Interlink Electronics | FSR 402 | Relative gripping pressure measurement | Compact, affordable, and compatible with analog sensing |
| Operational Amplifier | Microchip Technology | MCP6004-I/P | Analog signal conditioning | Single-supply operation and voltage buffering |
| Voltage Regulator | STMicroelectronics | L7805CV | Regulated 5 V PCB supply | Low cost, availability, and simple implementation |

### Major Component Integration

The PIC18F57Q43 Curiosity Nano serves as the central controller for the subsystem.

The MG996R servo motor operates the CKK0016 robotic claw in response to microcontroller-generated control pulses.

The FSR 402 measures relative gripping pressure, while the MCP6004 operational amplifier buffers the analog sensor signal before it reaches the microcontroller.

The L7805 voltage regulator provides nominal 5 V power for the onboard electronics.

A separate regulated 5 V servo power supply is recommended to accommodate the increased current requirements of the MG996R.

### Relationship to Product Requirements

| Product Objective | Supporting Components |
|---|---|
| Controlled gripper movement | PIC18F57Q43, MG996R, CKK0016 |
| Lightweight object handling | CKK0016, MG996R |
| Grip pressure monitoring | FSR 402, MCP6004 |
| Automatic grip-force limiting | PIC18F57Q43, FSR 402, MG996R |
| Subsystem communication | PIC18F57Q43, MCP6004 |
| Standalone operation | L7805CV, PIC18F57Q43 |
| Affordable implementation | All selected major components |
| Educational demonstration | Integrated sensing, control, and actuation hardware |

### Final Component Selection Conclusion

The final component selection maintains the original objectives of the Gripper & Object Handling subsystem while accommodating changes in component availability and team interface requirements.

The replacement gripper and servo retain the original servo-based control approach. The FSR 402 and MCP6004 provide analog force feedback, while the PIC18F57Q43 coordinates sensing, actuation, and communication.

The fabricated PCB integrates these functions into a single subsystem designed to operate as part of Team 107's Simple Educational Robotic Arm.

Individual electrical subsystem testing was completed successfully. Mechanical calibration, servo power verification, and complete team integration remain areas for further validation.


## Final Power Budget

### Power Supply Overview

The Gripper & Object Handling subsystem uses an external 9 V DC power supply connected through the J4 barrel jack.

The input passes through a 1 A glass fuse and an L7805 linear voltage regulator to provide a nominal 5 V supply for the onboard electronics.

Due to the increased current requirements of the MG996R servo, a separate regulated 5 V servo power supply is recommended.

### Estimated Onboard Power Consumption

| Component | Operating Voltage | Estimated Current | Estimated Power |
|---|---:|---:|---:|
| PIC18F57Q43 Curiosity Nano | 5 V | 25 mA | 125 mW |
| MCP6004 Operational Amplifier | 5 V | 1 mA | 5 mW |
| FSR 402 Sensing Circuit | 5 V | 0.5 mA | 2.5 mW |
| External Status LED | 5 V | 10 mA | 50 mW |
| Onboard Status LED | 5 V | 5 mA | 25 mW |
| Supporting Circuitry | 5 V | 5 mA | 25 mW |
| **Estimated Total** | **5 V** | **46.5 mA** | **232.5 mW** |

The current values are preliminary engineering estimates rather than measured component currents. Actual consumption depends on firmware activity, LED operation, sensor pressure, and connected loads.

The servo motor is excluded from this table because a separate power supply is recommended.

### Power Calculation

Electrical power is calculated using:

$$P=VI$$

The estimated total onboard current is:

$$I_{total}=46.5\text{ mA}$$

The estimated onboard power consumption is:

$$P_{load}=5(0.0465)$$

$$P_{load}=0.2325\text{ W}$$

### Voltage Regulator Power Dissipation

The estimated power dissipated by the L7805 regulator is:

$$P_{regulator}=(V_{in}-V_{out})I_{load}$$

$$P_{regulator}=(9-5)(0.0465)$$

$$P_{regulator}=0.186\text{ W}$$

The estimated input power, neglecting regulator quiescent current, is:

$$P_{input}=9(0.0465)$$

$$P_{input}=0.4185\text{ W}$$

### Estimated PCB Power Summary

| Parameter | Estimated Value |
|---|---:|
| Input Voltage | 9 V |
| Regulated Output Voltage | 5 V |
| Onboard Load Current | 46.5 mA |
| Onboard Load Power | 232.5 mW |
| Regulator Power Dissipation | 186 mW |
| Total Input Power | 418.5 mW |
| Ideal Linear Regulator Efficiency | 55.6% |
| Input Fuse Rating | 1 A |

### Servo Motor Power Budget

The MG996R servo requires significantly more current than the onboard sensing and control electronics.

The following values are illustrative planning estimates for evaluating the servo power supply requirements.

| Servo Operating Condition | Assumed Current | Estimated Power at 5 V |
|---|---:|---:|
| Idle | 100 mA | 0.5 W |
| Normal Movement | 500 mA | 2.5 W |
| Increased Mechanical Load | 1 A | 5 W |
| Potential Peak or Stall Condition | 2.5 A | 12.5 W |

Actual servo current must be verified using the installed motor and gripping mechanism.

### Recommended Power Supply Configuration

| Power Supply | Voltage | Recommended Capacity | Purpose |
|---|---:|---:|---|
| PCB Power Supply | 9 V DC | 1 A | Microcontroller and onboard electronics |
| Separate Servo Power Supply | 5 V DC | At least 3 A, subject to verification | MG996R servo motor |

The separate servo power supply must share a common electrical ground with the subsystem PCB.

The positive output of the separate servo supply must not be connected directly to the PCB's regulated 5 V output.

### Power Budget Design Considerations

The following factors were considered when evaluating the subsystem power requirements:

- Current consumption of the microcontroller.
- Current consumption of the analog sensing circuitry.
- Status LED current consumption.
- Servo operating and stall current.
- Voltage regulator power dissipation.
- Input overcurrent protection.
- Common electrical grounding.
- Supply voltage stability.
- Compatibility with the other robotic arm subsystems.

### Power Budget Verification

The fabricated PCB successfully completed individual power and continuity verification.

The force sensor, microcontroller, status LED, and team interface circuits were electrically tested.

Actual total current consumption, servo peak current, and regulator temperature under sustained loading require additional measurements.

### Power Budget Conclusion

The estimated onboard power consumption is approximately 232.5 mW, excluding the servo motor.

The estimated L7805 regulator power dissipation is approximately 186 mW under the assumed onboard load conditions.

The MG996R servo represents the largest potential electrical load within the subsystem.

A separate regulated servo power supply is recommended to reduce loading on the L7805 regulator, minimize voltage fluctuations, and improve power supply reliability.

A future hardware revision could incorporate a higher-current switching regulator and improved power distribution to support the servo motor more efficiently.
