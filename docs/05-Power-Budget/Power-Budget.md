---
title: Power Budget
---

# Power Budget

## Overview

This page documents the electrical power budget for Team 107's Simple Educational Robotic Arm, focusing on the Gripper & Object Handling subsystem.

The purpose of the power budget is to estimate the operating and peak current requirements, determine electrical power consumption, and evaluate whether the selected power supplies and voltage regulator can support the connected components.

The final subsystem includes the following major electrical components:

- PIC18F57Q43 Curiosity Nano microcontroller
- CKK0016 robotic claw
- MG996R servo motor
- Interlink Electronics FSR 402 force sensor
- MCP6004 operational amplifier
- L7805 linear voltage regulator
- External and onboard status LEDs
- Analog voltage-divider circuitry
- Power connectors and supporting circuitry

The subsystem uses a nominal 9 V external power input, which passes through a 1 A glass fuse and an L7805 voltage regulator to produce a nominal 5 V rail.

The PIC18F57Q43 Curiosity Nano is intended to receive regulated power from the PCB during standalone operation rather than through USB.

Due to the increased current requirements of the replacement MG996R servo motor, a separate regulated 5 V servo power supply is recommended.

All current values that have not been measured are identified as engineering estimates.

---

## Electrical Component Power Requirements

### Table 1: Estimated Onboard Electronics Power Budget

| Component | Quantity | Supply Voltage | Estimated Current | Estimated Power |
|---|---:|---:|---:|---:|
| PIC18F57Q43 Curiosity Nano | 1 | 5 V | 25 mA | 125 mW |
| MCP6004 operational amplifier | 1 | 5 V | 1 mA | 5 mW |
| FSR 402 voltage-divider circuit | 1 | 5 V | 0.5 mA | 2.5 mW |
| External status LED | 1 | 5 V | 10 mA | 50 mW |
| Onboard status LED | 1 | 5 V | 5 mA | 25 mW |
| Supporting circuitry | 1 | 5 V | 5 mA | 25 mW |
| **Estimated Total** | | **5 V** | **46.5 mA** | **232.5 mW** |

The table uses conservative planning estimates for the onboard electronic components.

The supporting circuitry allowance includes additional resistor networks, analog feedback circuitry, and other connected electronic loads.

The microcontroller current estimate excludes the separately listed status LED loads.

The MG996R servo motor is excluded from the onboard electronics subtotal because a separate regulated servo power supply is recommended.

These estimates do not establish the measured or worst-case current consumption of the fabricated subsystem.

---

## Power Budget Calculations

### Equation 1: Electrical Power

Electrical power is calculated using:

$$P=VI$$

Where:

- P = Electrical power in watts
- V = Supply voltage in volts
- I = Current in amperes

For a nominal 5 V supply:

$$P=5I$$

For example, a component drawing 0.5 A at 5 V consumes:

$$P=5(0.5)=2.5\text{ W}$$

### Equation 2: Total Supply Current

The estimated onboard electronics current is calculated by adding the individual loads connected to the regulated 5 V rail.

$$I_{PCB}=I_{PIC}+I_{MCP6004}+I_{FSR}+I_{LEDs}+I_{support}$$

$$I_{PCB}=25+1+0.5+10+5+5$$

$$I_{PCB}=46.5\text{ mA}$$

The estimated PCB load power is:

$$P_{PCB}=5(0.0465)$$

$$P_{PCB}=0.2325\text{ W}$$

### Equation 3: Peak Current Requirement

The selected power supply must support the maximum expected simultaneous current draw.

$$I_{supply,rated}\geq I_{load,peak}$$

Additional current margin should be included to accommodate startup conditions, load variations, and transient current requirements.

The actual peak current must be verified before final power supply suitability can be confirmed.

---

## FSR 402 Voltage Divider Current

The FSR 402 is connected in a voltage-divider circuit with a 10 kΩ resistor and a nominal 5 V supply.

The divider current is calculated using:

$$I_{FSR}=\frac{V_{CC}}{R_1+R_{FSR}}$$

Assuming the FSR resistance approaches zero under maximum applied pressure:

$$I_{FSR,max}=\frac{5}{10000+0}$$

$$I_{FSR,max}=0.0005\text{ A}$$

$$I_{FSR,max}=0.5\text{ mA}$$

The maximum nominal divider power is:

$$P_{FSR,max}=VI$$

$$P_{FSR,max}=5(0.0005)$$

$$P_{FSR,max}=0.0025\text{ W}$$

$$P_{FSR,max}=2.5\text{ mW}$$

The force sensor voltage-divider circuit therefore draws no more than approximately 0.5 mA under the stated nominal supply and resistance assumptions.

---

## MCP6004 Operational Amplifier Power Calculation

The MCP6004 is a quad operational amplifier used to buffer and condition the FSR 402 analog signal.

For the typical-current calculation, the supply current is estimated as 100 µA per amplifier.

The estimated total quiescent current is:

$$I_{MCP6004}=4(100\text{ µA})$$

$$I_{MCP6004}=400\text{ µA}$$

$$I_{MCP6004}=0.4\text{ mA}$$

The corresponding power consumption at 5 V is:

$$P_{MCP6004}=5(0.0004)$$

$$P_{MCP6004}=0.002\text{ W}$$

$$P_{MCP6004}=2\text{ mW}$$

A higher planning allowance of 1 mA is used in the final power budget table to account for additional current requirements and output loading.

The actual current depends on operating conditions and connected loads.

---

## External Status LED Current and Power

The external status LED uses a 330 Ω current-limiting resistor.

Assuming a nominal GPIO output voltage of 5 V and an LED forward voltage of 2 V:

$$I_{LED}=\frac{V_{GPIO}-V_F}{R_3}$$

$$I_{LED}=\frac{5-2}{330}$$

$$I_{LED}=0.00909\text{ A}$$

$$I_{LED}=9.09\text{ mA}$$

The estimated total LED circuit power is:

$$P_{LED}=5(0.00909)$$

$$P_{LED}=0.04545\text{ W}$$

$$P_{LED}\approx45.5\text{ mW}$$

A rounded planning estimate of 10 mA and 50 mW is included in the onboard power budget.

Actual current depends on the LED forward voltage, GPIO output voltage, and operating duty cycle.

---

## Analog GRIP_FORCE Feedback Circuit

The MCP6004 output is connected to a secondary voltage divider consisting of R5 and R6.

The nominal resistance values are:

| Component | Resistance |
|---|---:|
| R5 | 10 kΩ |
| R6 | 18 kΩ |

The maximum nominal unloaded divider current is:

$$I_{divider}=\frac{5}{10000+18000}$$

$$I_{divider}=0.0001786\text{ A}$$

$$I_{divider}\approx0.179\text{ mA}$$

The divider power consumption is:

$$P_{divider}=5(0.0001786)$$

$$P_{divider}\approx0.893\text{ mW}$$

The nominal maximum feedback voltage is:

$$V_{GRIP\_FORCE}=5\frac{18}{10+18}$$

$$V_{GRIP\_FORCE}\approx3.21\text{ V}$$

This circuit provides reduced analog gripping pressure feedback through J2 pin 7.

The divider current is covered by the planning allowances for the analog and supporting circuitry.

The actual output voltage and current depend on the installed resistor values and receiving circuit input impedance.

---

## MG996R Servo Motor Power Calculation

The original Kitronik Klaw Mk2 gripper was replaced with a CKK0016 robotic claw and MG996R servo motor.

The replacement servo has increased current requirements compared with the original smaller servo.

The MG996R represents the largest potential electrical load within the Gripper & Object Handling subsystem.

The following values are engineering planning assumptions rather than measured current specifications for the installed servo.

### Table 2: Estimated Servo Power Requirements

| Operating Condition | Supply Voltage | Assumed Current | Estimated Power |
|---|---:|---:|---:|
| Idle | 5 V | 100 mA | 0.5 W |
| Normal movement | 5 V | 500 mA | 2.5 W |
| Increased mechanical load | 5 V | 1 A | 5 W |
| Potential peak or stall condition | 5 V | 2.5 A | 12.5 W |

### Normal Operating Power

$$P_{servo,operating}=5(0.5)$$

$$P_{servo,operating}=2.5\text{ W}$$

### Assumed Peak Power

$$P_{servo,peak}=5(2.5)$$

$$P_{servo,peak}=12.5\text{ W}$$

The actual operating and peak currents must be verified using the installed servo and gripping mechanism.

Prolonged servo stall conditions should be avoided because they can cause excessive current consumption, heating, and mechanical damage.

---

## L7805 Voltage Regulator Power Dissipation

The L7805 linear voltage regulator converts the nominal 9 V input to a nominal 5 V output.

| Parameter | Value |
|---|---:|
| Input voltage | 9 V |
| Output voltage | 5 V |
| Voltage drop | 4 V |
| Estimated onboard load current | 46.5 mA |

The approximate regulator power dissipation is calculated using:

$$P_{regulator}=(V_{in}-V_{out})I_{load}$$

$$P_{regulator}=(9-5)(0.0465)$$

$$P_{regulator}=0.186\text{ W}$$

$$P_{regulator}=186\text{ mW}$$

This calculation neglects regulator quiescent current.

### Table 3: Regulator Dissipation at Different Load Currents

| Load Current | Estimated Regulator Dissipation |
|---:|---:|
| 46.5 mA | 0.186 W |
| 100 mA | 0.4 W |
| 250 mA | 1.0 W |
| 500 mA | 2.0 W |
| 750 mA | 3.0 W |
| 1000 mA | 4.0 W |

The table illustrates how regulator power dissipation increases with load current.

These calculations do not establish that the regulator can safely operate at every listed current.

The regulator's thermal suitability depends on its package, ambient temperature, available heatsinking, and actual operating conditions.

---

## Voltage Regulator Efficiency

The ideal efficiency of the linear voltage regulator is calculated using:

$$\eta=\frac{V_{out}}{V_{in}}\times100\%$$

$$\eta=\frac{5}{9}\times100\%$$

$$\eta\approx55.6\%$$

Approximately 44.4% of the ideal input power is dissipated by the regulator as heat.

The actual efficiency will be slightly lower when regulator quiescent current is included.

A switching voltage regulator could provide improved efficiency in a future hardware revision.

---

## Total PCB Current and Power

The estimated onboard current is:

$$I_{PCB}=46.5\text{ mA}$$

The estimated regulated load power is:

$$P_{load}=5(0.0465)$$

$$P_{load}=0.2325\text{ W}$$

The estimated regulator dissipation is:

$$P_{regulator}=0.186\text{ W}$$

The approximate 9 V input power is:

$$P_{input}=9(0.0465)$$

$$P_{input}=0.4185\text{ W}$$

The input power can also be calculated by adding the regulated load power and regulator dissipation:

$$P_{input}=P_{load}+P_{regulator}$$

$$P_{input}=0.2325+0.186$$

$$P_{input}=0.4185\text{ W}$$

### Table 4: Final Estimated PCB Power Summary

| Parameter | Estimated Value |
|---|---:|
| External input voltage | 9 V |
| Regulated PCB voltage | 5 V |
| Onboard load current | 46.5 mA |
| Onboard load power | 232.5 mW |
| Regulator dissipation | 186 mW |
| Approximate input power | 418.5 mW |
| Ideal regulator efficiency | 55.6% |
| Input fuse rating | 1 A |

The servo motor is excluded from the PCB subtotal because the proposed power configuration uses a separate servo supply.

---

## Combined Subsystem Power Requirements

The total subsystem input power includes the estimated PCB input power and the power delivered by the separate servo supply.

### Normal Operating Condition

$$P_{system,operating}=P_{PCB,input}+P_{servo,operating}$$

$$P_{system,operating}=0.4185+2.5$$

$$P_{system,operating}=2.9185\text{ W}$$

### Assumed Peak Servo Condition

$$P_{system,peak}=P_{PCB,input}+P_{servo,peak}$$

$$P_{system,peak}=0.4185+12.5$$

$$P_{system,peak}=12.9185\text{ W}$$

### Table 5: Combined Estimated Power Requirements

| Operating Condition | PCB Input Power | Servo Power | Combined Power |
|---|---:|---:|---:|
| Servo idle | 0.4185 W | 0.5 W | 0.9185 W |
| Normal movement | 0.4185 W | 2.5 W | 2.9185 W |
| Increased mechanical load | 0.4185 W | 5 W | 5.4185 W |
| Assumed peak servo condition | 0.4185 W | 12.5 W | 12.9185 W |

These calculations represent estimated DC power delivered by the two supplies.

They exclude power supply conversion losses and regulator quiescent current.

The peak calculation assumes the estimated PCB load remains constant during the servo peak condition. It does not establish a verified worst-case subsystem power requirement.

---

## External Power Supply Selection

The subsystem uses a nominal 9 V external input for the PCB electronics.

The external input passes through a 1 A glass fuse before reaching the L7805 voltage regulator.

A separate regulated 5 V supply is recommended for the MG996R servo motor.

### Table 6: Recommended Power Supply Configuration

| Supply | Voltage | Candidate Current Rating | Purpose |
|---|---:|---:|---|
| PCB power supply | 9 V DC | 1 A | Onboard sensing and control electronics |
| Servo power supply | 5 V DC | 3 A | MG996R servo motor |

The listed supply ratings are recommendations and must be verified against the available hardware and actual load requirements.

### PCB Supply Capacity

For a candidate 9 V, 1 A power supply:

$$P_{PCB,supply}=9(1)$$

$$P_{PCB,supply}=9\text{ W}$$

### Servo Supply Capacity

For a candidate 5 V, 3 A power supply:

$$P_{servo,supply}=5(3)$$

$$P_{servo,supply}=15\text{ W}$$

The rated power capacity is not the same as the actual operating power consumption.

The candidate servo supply provides an assumed current margin of:

$$I_{margin}=3-2.5$$

$$I_{margin}=0.5\text{ A}$$

Relative to the assumed peak servo current:

$$Margin=\frac{0.5}{2.5}\times100\%$$

$$Margin=20\%$$

The adequacy of this margin depends on the actual servo peak current and power supply transient response.

---

## Power Distribution and Protection

The onboard PCB and recommended separate servo supply must share a common electrical ground.

The positive output of the separate servo supply must not be connected directly to the PCB's regulated 5 V output.

When using a separate servo power supply:

- The servo signal wire connects to J1 pin 1.
- The servo positive power wire connects to the separate regulated 5 V supply.
- The servo ground connects to the common electrical ground.
- The servo positive power wire remains disconnected from J1 pin 2.

The 1 A input fuse provides overcurrent protection for the PCB input circuit.

The fuse does not guarantee protection against all regulator overheating conditions or servo faults.

The separate servo power circuit requires appropriate current protection and wiring capacity.

The team communication connector is intended for control and feedback signals rather than servo power distribution.

---

## Hardware Verification

Individual PCB power and continuity testing were completed during subsystem assembly and bring-up.

| Verification Item | Status |
|---|---|
| PCB continuity testing | Passed |
| PCB power check | Passed |
| Regulated supply operation | Passed individual power check |
| Force sensor response | Passed |
| MCP6004 signal conditioning | Passed |
| External LED operation | Passed |
| Team interface electrical testing | Passed individual tests |
| Total PCB current measurement | Additional verification required |
| Servo operating current measurement | Additional verification required |
| Servo peak current measurement | Additional verification required |
| Regulator temperature measurement | Additional verification required |
| Separate servo supply verification | Additional verification required |
| Full team power integration | Additional verification required |

The individual electrical check-offs demonstrate that the fabricated PCB passed its reported initial electrical verification.

They do not establish the actual maximum current consumption or long-term thermal performance of the complete subsystem.

---

## Power Budget Excel File

The updated power budget spreadsheet contains the component current estimates, power calculations, regulator power dissipation, and recommended servo supply requirements.

[Download Gripper Power Budget Excel File](Team107_Gripper_Power_Budget_Preliminary.xlsx)

The original spreadsheet filename is retained to maintain compatibility with the existing datasheet download link.

The spreadsheet documents the updated subsystem design and identifies unverified electrical values as estimates.

---

## Future Power System Improvements

Several potential improvements were identified during the development and testing of the subsystem.

- Replace the L7805 linear regulator with a higher-efficiency switching regulator.
- Provide a dedicated high-current servo power rail.
- Add appropriate servo power circuit protection.
- Improve power distribution and grounding.
- Add bulk capacitance near the servo power connection where required.
- Measure actual operating and peak current consumption.
- Verify regulator temperature during sustained operation.
- Verify voltage stability during servo startup and movement.
- Improve electrical compatibility between the team subsystems.

These improvements could increase power efficiency, reduce regulator heating, and improve subsystem reliability.

Additional design improvements are discussed in the Hardware V2.0 section of this datasheet.

---

## Conclusions

The updated power budget documents the electrical requirements of Team 107's Gripper & Object Handling subsystem.

The final design uses a nominal 9 V external PCB input and an L7805 linear voltage regulator to provide a nominal 5 V rail for the onboard electronics.

The original Kitronik Klaw Mk2 gripper was replaced with a CKK0016 robotic claw and MG996R servo motor.

The estimated electrical requirements are summarized below.

| Parameter | Estimated Result |
|---|---:|
| Onboard electronics current | 46.5 mA |
| Onboard electronics power | 232.5 mW |
| Regulator power dissipation | 186 mW |
| Approximate PCB input power | 418.5 mW |
| Ideal regulator efficiency | 55.6% |
| Assumed normal servo power | 2.5 W |
| Assumed peak servo power | 12.5 W |
| Combined normal operating power | 2.92 W |
| Combined assumed peak power | 12.92 W |

The MG996R servo represents the largest potential electrical load in the subsystem.

A separate regulated 5 V servo power supply is recommended to reduce loading on the L7805 voltage regulator and improve power distribution reliability.

Individual PCB power and electrical testing were completed successfully.

Actual total current consumption, servo peak current, regulator thermal performance, and complete team power integration require additional verification.

**Final Status:** Updated power budget calculations completed. Individual PCB electrical verification completed. Final current measurements and power supply suitability remain subject to verification.
upply selection remain pending.
