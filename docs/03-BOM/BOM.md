---

# Bill of Materials

## Overview

This Bill of Materials (BOM) documents the final components required for the Gripper & Object Handling subsystem of Team 107's Simple Educational Robotic Arm.

The final subsystem uses a CKK0016 robotic claw, an MG996R servo motor, an Interlink FSR 402 force sensor, an MCP6004 operational amplifier, and a PIC18F57Q43 Curiosity Nano microcontroller.

The fabricated PCB receives a 9 V external power input through a barrel jack and a 1 A glass fuse. An L7805 voltage regulator provides a nominal 5 V supply for the onboard electronics.

A separate regulated 5 V power supply is recommended for the MG996R servo motor due to its increased current requirements.

The final design uses a single eight-pin team connector for digital control signals, analog signals, subsystem feedback, and common electrical grounding.

The Bill of Materials includes component quantities, specifications, manufacturer information, supplier details, purchasing costs, and components already owned.

The allocated budget for the Gripper & Object Handling subsystem is USD 60.00. The PIC18F57Q43 Curiosity Nano was previously owned and is excluded from the purchasing cost.

The original purchasing estimate was USD 44.30, excluding shipping and taxes. The final purchasing total must account for the replacement gripper, servo motor, revised PCB components, and additional purchased hardware.

---

## Gripper Subsystem Bill of Materials

The Bill of Materials includes the electronic components, mechanical components, connectors, protection circuitry, and supporting hardware associated with the final subsystem.

### Downloadable Bill of Materials

[Download Gripper Subsystem BOM (Excel)](Final_BOM.xlsx)

### Gripper Subsystem Component List

| Reference | Component | Quantity | Status |
|---|---|---:|---|
| C1 | 0.1 µF capacitor | 1 | Previously owned |
| C2 | 10 µF capacitor | 1 | Previously owned |
| C3 | 0.33 µF capacitor | 1 | Verify installed component |
| C4, C5 | 0.1 µF capacitors | 2 | Previously owned |
| D1 | External status LED | 1 | Previously owned |
| F1 | 1 A glass fuse, 5 × 20 mm | 1 | Selected |
| FH1 | 5 × 20 mm glass fuse holder | 1 | Selected |
| J1 | Three-pin servo connector | 1 | Installed |
| J2 | Eight-pin team connector | 1 | Installed |
| J3 | Two-pin connector | 1 | Verify final schematic |
| J4 | DC barrel jack | 1 | Installed |
| JP1 | Two-pin jumper header | 1 | Installed |
| PIC18F57Q43 | Curiosity Nano microcontroller | 1 | Previously owned |
| U1-CM1 | MCP6004-I/P operational amplifier | 1 | Purchased |
| R1 | 10 kΩ resistor | 1 | Previously owned |
| R2 | Interlink FSR 402 force sensor | 1 | Purchased |
| R3 | 330 Ω resistor | 1 | Previously owned |
| R4 | 10 kΩ resistor | 1 | Previously owned |
| R5 | 10 kΩ resistor | 1 | Selected |
| R6 | 18 kΩ resistor | 1 | Selected |
| SW1 | Pushbutton | 1 | Previously owned |
| TP1, TP2 | PCB test pads | 2 | Fabricated on PCB |
| U1 | L7805CV voltage regulator | 1 | Purchased |
| SK1 | 14-pin DIP IC socket | 1 | Verify installed component |
| External | CKK0016 robotic claw | 1 | Final selection |
| External | MG996R servo motor | 1 | Final selection |
| External | 9 V DC power supply | 1 | Required for standalone operation |
| External | Regulated 5 V servo power supply | 1 | Recommended |
| External | Connecting wires and jumper shunt | As required | Supporting hardware |
| PCB | Custom fabricated printed circuit board | 1 | Fabricated |

---

## Major Component Specifications

| Component | Manufacturer | Model / Part Number | Function |
|---|---|---|---|
| Microcontroller | Microchip Technology | PIC18F57Q43 Curiosity Nano | Embedded subsystem control |
| Robotic claw | Supplier to be confirmed | CKK0016 | Mechanical object handling |
| Servo motor | Supplier to be confirmed | MG996R | Gripper actuation |
| Force sensor | Interlink Electronics | FSR 402 | Relative gripping pressure measurement |
| Operational amplifier | Microchip Technology | MCP6004-I/P | Analog signal conditioning |
| Voltage regulator | STMicroelectronics | L7805CV | Regulated 5 V PCB supply |
| Fuse | Supplier to be confirmed | 1 A, 5 × 20 mm | Input overcurrent protection |
| Team connector | Generic | Eight-pin header | Subsystem communication |

---

## Changes from the Original Bill of Materials

Several component changes were implemented during the development and fabrication of the Gripper & Object Handling subsystem.

| Original Selection | Final Selection | Reason for Change |
|---|---|---|
| Kitronik Klaw Mk2 | CKK0016 robotic claw | Component availability |
| Original kit servo | MG996R servo motor | Compatibility with replacement gripper |
| 1 A blade fuse | 1 A glass fuse | Revised PCB protection design |
| Blade fuse holder | 5 × 20 mm glass fuse holder | PCB mounting requirements |
| Two four-pin team connectors | Single eight-pin team connector | Simplified team communication |
| UART communication | Dedicated digital and analog signals | Revised subsystem interface |
| USB microcontroller power | External regulated PCB power | Standalone subsystem operation |
| Original analog interface | Additional 10 kΩ and 18 kΩ resistors | Scaled GRIP_FORCE feedback |

The dedicated object detection sensor and external H-bridge motor driver were removed during the design process.

The final design uses force sensor feedback to monitor gripping pressure and a servo motor to operate the robotic claw.

These changes reduced unnecessary circuit complexity while maintaining the primary functionality of the subsystem.

---

## Purchasing Summary

### Original Purchasing Estimate

The original hardware purchasing estimate was developed using the initial component selection and the Kitronik Klaw Mk2 robotic gripper.

| Supplier | Original Estimated Cost |
|---|---:|
| DigiKey | USD 12.56 |
| RobotShop USA | USD 31.74 |
| **Original Estimated Total** | **USD 44.30** |

### Original Budget Comparison

| Budget Item | Amount |
|---|---:|
| Allocated subsystem budget | USD 60.00 |
| Original purchasing estimate | USD 44.30 |
| Original estimated remaining budget | USD 15.70 |
| Original estimated budget utilization | 73.83% |

The original purchasing estimate excluded shipping and applicable taxes.

### Final Purchasing Summary

The final purchasing total must reflect the components purchased during the complete design, fabrication, and assembly process.

| Purchasing Category | Final Cost |
|---|---:|
| Electronic components | Pending verification |
| Replacement CKK0016 robotic claw | Pending verification |
| MG996R servo motor | Pending verification |
| Fuse and fuse holder | Pending verification |
| Additional connectors and hardware | Pending verification |
| PCB fabrication | Pending verification |
| Previously owned PIC18F57Q43 | USD 0.00 |
| Shipping and taxes | Pending verification |
| **Final Purchasing Total** | **Pending verification** |

The final purchasing total will be calculated using the updated Bill of Materials and available purchasing records.

Previously owned components are included in the hardware inventory but do not contribute to the new purchasing cost.

The original USD 44.30 estimate is retained for comparison and does not represent the confirmed final subsystem cost.

---

## Cost Reduction Strategies

Several design decisions were implemented to minimize subsystem costs:

- Reused the previously owned PIC18F57Q43 Curiosity Nano.
- Reused available resistors, capacitors, LEDs, and pushbuttons.
- Removed the dedicated infrared object detection sensor.
- Eliminated the need for an external H-bridge motor driver.
- Used a low-cost FSR-based gripping pressure measurement circuit.
- Combined two team communication connectors into one eight-pin connector.
- Retained the existing MCP6004 operational amplifier and L7805 voltage regulator.
- Integrated the electronic components onto a single custom PCB.

These decisions were intended to maintain subsystem functionality while minimizing unnecessary component purchases.

---

## PCB Fabrication and Assembly

The custom PCB integrates the sensing, signal conditioning, embedded control, power regulation, and team communication circuitry.

The fabricated PCB includes:

- PIC18F57Q43 Curiosity Nano mounting connections.
- MCP6004 analog signal-conditioning circuitry.
- FSR 402 force sensor connections.
- L7805 voltage regulator.
- DC barrel jack.
- Input fuse and fuse holder.
- Servo motor connector.
- Eight-pin team communication connector.
- External status LED.
- Pushbutton and jumper connections.
- Supporting resistors and capacitors.
- Electrical test points.

Individual PCB power, continuity, sensor, LED, and interface signal testing were completed.

The replacement servo motor requires additional power supply verification and mechanical calibration.

---

## Power Supply Considerations

The onboard electronics receive regulated 5 V power from the L7805 voltage regulator.

The MG996R servo motor represents the largest potential electrical load in the subsystem.

A separate regulated 5 V servo power supply is recommended to prevent excessive loading of the onboard linear regulator.

The servo power supply and subsystem PCB must share a common electrical ground.

The positive outputs of the separate servo supply and onboard voltage regulator must not be connected directly together.

The recommended separate servo supply is not included as a confirmed purchase until its availability and cost have been verified.

Additional power consumption calculations are provided in the Component Selection section of this datasheet.

---

## Complete Bill of Materials

The following image presents the final Bill of Materials for the Gripper & Object Handling subsystem.

![Final Gripper Subsystem Bill of Materials](Final_BOM.png)

[Download Complete Bill of Materials (Excel)](Final_BOM.xlsx)

The downloadable spreadsheet provides the detailed component references, quantities, specifications, supplier information, unit prices, purchasing quantities, and total costs.

---

## Conclusion

The final Bill of Materials documents the revised hardware associated with the Gripper & Object Handling subsystem of Team 107's Simple Educational Robotic Arm.

The final design incorporates the CKK0016 robotic claw, MG996R servo motor, FSR 402 force sensor, MCP6004 operational amplifier, PIC18F57Q43 Curiosity Nano, and supporting power and communication circuitry.

The subsystem design was revised throughout the semester to address component availability, PCB fabrication requirements, electrical testing, and team communication requirements.

Individual PCB electrical testing was completed successfully.

The final purchasing total, mechanical calibration, servo power consumption, and complete team integration remain subject to final verification.

The completed Bill of Materials serves as a reference for subsystem reproduction, maintenance, troubleshooting, and future hardware improvements.


### Downloadable Power Budget

The following spreadsheet contains the updated subsystem power budget, including estimated component current consumption, voltage regulator power dissipation, and separate servo power supply requirements.

[Download Final Power Budget (Excel)](Final_Power_Budget.xlsx)



