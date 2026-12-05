
# Hardware V2.0

## Overview

The first hardware revision of the Gripper & Object Handling subsystem for Team 107's Simple Educational Robotic Arm project was designed, fabricated, assembled, and individually tested during EGR 304: Embedded Systems Design.

The original hardware integrates the PIC18F57Q43 Curiosity Nano microcontroller, MCP6004 operational amplifier, FSR 402 force sensor, servo control interface, voltage regulation circuitry, and team communication connections.

The PCB successfully completed the individual power and PCB check-offs. However, several opportunities for improvement were identified during component selection, PCB assembly, electrical testing, and subsystem development.

Hardware V2.0 represents a proposed second revision of the subsystem that incorporates lessons learned from the original design.

The primary objectives of Hardware V2.0 are to improve electrical efficiency, reliability, manufacturability, force measurement, mechanical performance, and integration with the other robotic arm subsystems.

---

## Original Hardware Design

### Original Schematic

![Original Gripper Subsystem Schematic](../04-Schematic-Design/updated_schematics.png)

**Figure 1:** Original Gripper & Object Handling subsystem schematic used as the foundation for the proposed Hardware V2.0 improvements.

### Original Assembled PCB

![Original Assembled PCB](../06-PCB-Design/PCB_Assembled_Front.png)

**Figure 2:** Assembled first-generation Gripper & Object Handling subsystem PCB.

The original hardware provides the electrical foundation required for force sensing, servo control, and communication with the other robotic arm subsystems.

The proposed improvements described below address specific limitations identified during development of the original hardware.

---

## 1. Improved Power Regulation

### Original Design

The original PCB uses an L7805 linear voltage regulator to reduce the nominal 9 V external power input to 5 V.

Although the regulator provides a simple method of supplying power to the onboard electronics, linear voltage regulation produces heat and has limited electrical efficiency.

The approximate power dissipated by the regulator can be calculated using:

P_loss = (V_in - V_out) × I_load

For a 9 V input and 5 V output:

P_loss = (9 - 5) × I_load

At an estimated PCB load of 46.5 mA:

P_loss = 4 × 0.0465

P_loss = 0.186 W

The approximate ideal efficiency of the linear regulator is:

Efficiency = (5 / 9) × 100%

Efficiency = 55.6%

These calculations are preliminary estimates and do not include all regulator losses.

### Hardware V2.0 Improvement

The L7805 would be replaced with a suitable switching buck regulator.

The switching regulator would convert the nominal 9 V input to a regulated 5 V output with improved electrical efficiency.

The selected regulator would include the appropriate supporting capacitors, inductors, protection components, and PCB layout recommended by its manufacturer.

### Expected Benefits

- Improved electrical efficiency.
- Reduced power dissipation.
- Reduced regulator heating.
- Improved power supply reliability.
- Increased flexibility for future subsystem expansion.

---

## 2. Dedicated Servo Power Supply

### Original Design

The original PCB was designed to support the Kitronik Klaw Mk2 servo-operated gripper.

Due to component availability, the final mechanical design uses a CKK0016 robotic claw and MG996R servo motor.

The MG996R introduces increased current requirements compared with the original smaller servo.

The original L7805 power circuit is not an appropriate source for the full peak current requirements of the replacement servo.

### Hardware V2.0 Improvement

A dedicated high-current servo power circuit would be incorporated into the revised design.

The servo power circuit would provide a regulated voltage appropriate for the MG996R servo and would be sized according to measured operating and peak current requirements.

The microcontroller and analog circuitry would remain on a separate regulated supply.

The servo and control circuits would share a common electrical ground.

Additional bulk capacitance would be placed near the servo power connector to help reduce voltage fluctuations during motor movement.

The servo power traces and connectors would be selected according to the expected maximum current.

### Expected Benefits

- Reduced loading on the microcontroller power supply.
- Reduced voltage fluctuations during servo movement.
- Reduced likelihood of microcontroller resets.
- Improved servo operation under mechanical load.
- Improved electrical reliability.

---

## 3. Improved Force Sensor Circuit

### Original Design

The original hardware uses an Interlink FSR 402 force sensor and MCP6004 operational amplifier.

The force sensor produces a resistance change when pressure is applied to its sensing surface.

The voltage-divider and operational amplifier circuits convert this resistance change into an analog voltage that can be measured by the microcontroller.

The original design also includes an additional voltage divider to provide the GRIP_FORCE analog feedback signal to the other robotic arm subsystems.

The sensor successfully demonstrated a pressure-dependent voltage response during individual testing.

However, the force sensor response is nonlinear and requires calibration to determine the relationship between measured voltage and applied force.

### Hardware V2.0 Improvement

The revised hardware would retain the FSR 402 sensor while improving its calibration and mechanical mounting.

Known loads would be applied to the sensor to establish a relationship between the measured analog voltage and applied force.

Additional testing would evaluate sensor repeatability, hysteresis, and sensitivity.

The analog filtering components would also be evaluated to reduce electrical noise without introducing excessive response delay.

The sensor would be mounted in a consistent position on the gripper to improve the repeatability of object contact.

### Expected Benefits

- Improved gripping pressure measurement.
- More repeatable force thresholds.
- Reduced sensitivity to electrical noise.
- Improved handling of fragile objects.
- Improved feedback to the other robotic arm subsystems.

---

## 4. Improved Team Communication Interface

### Original Design

The original PCB uses a single eight-pin connector to communicate with the other robotic arm subsystems.

The connector provides the following signals:

| Pin | Signal | Direction |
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

The original design includes an analog voltage divider to reduce the GRIP_FORCE feedback voltage.

However, digital voltage compatibility between the gripper subsystem and the other robotic arm subsystems must also be considered.

### Hardware V2.0 Improvement

The revised hardware would include appropriate voltage-level translation for digital signals where required.

The electrical specifications of each connected subsystem would be reviewed to determine the correct input and output voltage requirements.

Pull-up or pull-down resistors would be incorporated where necessary to establish predictable signal states when connectors are disconnected or other subsystems are not powered.

The SAFE_OK and other control signals would be designed to default to a safe inactive state when communication is interrupted.

A keyed connector and improved silkscreen labels would also be considered to reduce incorrect wiring.

### Expected Benefits

- Improved electrical compatibility.
- Reduced risk of damage to connected microcontrollers.
- Improved signal reliability.
- Reduced likelihood of unintended gripper movement.
- Simplified team subsystem integration.

---

## 5. Improved Component Footprints

### Original Design

During PCB assembly, a capacitor footprint compatibility issue was identified.

Although the electronic component value was appropriate for the circuit, the physical component dimensions did not fully match the selected PCB footprint.

This demonstrated the importance of verifying both electrical specifications and physical component dimensions before manufacturing.

### Hardware V2.0 Improvement

All component footprints would be reviewed using manufacturer datasheets and physical component measurements.

Particular attention would be given to:

- Capacitor lead spacing.
- Fuse holder dimensions.
- Connector pin spacing.
- Voltage regulator package dimensions.
- Operational amplifier socket dimensions.
- Microcontroller mounting headers.
- Component height and clearance.

A full-scale PCB layout printout would be generated before manufacturing.

Physical components would be placed over their corresponding printed footprints to verify mechanical compatibility.

### Expected Benefits

- Improved component fit.
- Simplified soldering and assembly.
- Reduced mechanical stress on component leads.
- Reduced need for assembly modifications.
- Reduced risk of manufacturing another incompatible PCB.

---

## 6. Improved PCB Layout

### Original Design

The original PCB uses a two-layer layout with front and back copper routing.

The design was revised throughout development to improve component placement, power trace widths, connector accessibility, and silkscreen identification.

Although the original PCB successfully passed its enabled design rule checks, additional layout improvements could be implemented in a second revision.

### Hardware V2.0 Improvement

The revised PCB would provide more clearly defined areas for power regulation, servo power distribution, analog sensing, and digital control.

High-current servo traces would be separated from sensitive analog sensor connections where practical.

Additional attention would be given to ground return paths to reduce the effects of servo current fluctuations on analog measurements.

Decoupling capacitors would be positioned close to the corresponding integrated circuit power pins.

Additional test points would be included for important electrical signals.

The revised PCB would also include clearly labeled connectors and mounting holes where required.

### Expected Benefits

- Improved power distribution.
- Reduced electrical noise.
- Improved analog measurement stability.
- Improved troubleshooting accessibility.
- Improved mechanical mounting.
- Improved assembly and maintenance.

---

## 7. Improved Debugging and Status Indicators

### Original Design

The original PCB includes an external status LED, the Curiosity Nano onboard LED, a pushbutton, jumper connection, and electrical test points.

These components were used during individual testing to verify electrical signals and microcontroller operation.

The original debugging features provided useful information but could be expanded to provide more detailed subsystem status information.

### Hardware V2.0 Improvement

Additional status indicators would be incorporated to distinguish between different operating conditions.

The revised hardware could include separate indicators for:

- Power supply status.
- User Controls & Safety subsystem activity.
- Arm Motion Control subsystem activity.
- Object detection and gripping status.
- Fault or safety shutdown conditions.

The indicators would be controlled using appropriate current-limiting resistors and available microcontroller outputs.

Additional test points would provide access to the regulated power supply, force sensor output, servo control signal, and important communication signals.

### Expected Benefits

- Improved troubleshooting.
- Easier identification of electrical faults.
- Improved visibility of subsystem operation.
- Simplified team demonstrations.
- Reduced time required for hardware testing.

---

## 8. Improved Mechanical Gripper Integration

### Original Design

The original subsystem was designed around the Kitronik Klaw Mk2 gripper.

The final mechanical design uses a CKK0016 robotic claw and MG996R servo motor.

The replacement gripper requires different mechanical positioning, servo calibration, and power considerations.

The force sensor must also be positioned so that it consistently detects contact between the gripper and the object being handled.

### Hardware V2.0 Improvement

The revised subsystem would include a dedicated mounting arrangement for the replacement servo and robotic claw.

The servo opening and closing positions would be calibrated before operation.

Mechanical limits would be established to prevent the servo from applying excessive force against the gripper structure.

The force sensor mounting position would be improved to provide consistent contact with objects of different sizes.

Soft gripping pads could also be incorporated to improve object contact and distribute gripping pressure.

### Expected Benefits

- Improved mechanical reliability.
- Reduced risk of servo stalling.
- Improved object handling.
- Improved handling of fragile objects.
- Reduced mechanical stress on the gripper assembly.

---

## Proposed Schematic Changes

The following table identifies the major changes that would be incorporated into a revised schematic.

| Original Circuit | Proposed Hardware V2.0 Change |
|---|---|
| L7805 voltage regulator | Replace with an appropriately rated switching buck regulator |
| Shared servo power connection | Add dedicated high-current servo power circuitry |
| Existing power supply capacitors | Add appropriately sized bulk and decoupling capacitors |
| Existing FSR voltage divider | Optimize component values following sensor calibration |
| MCP6004 analog circuit | Retain and evaluate filtering performance |
| Existing J1 servo connector | Provide a dedicated servo power and control interface |
| Existing J2 team connector | Add appropriate digital voltage-level translation |
| Existing digital inputs | Add defined safe-state bias resistors where required |
| Existing status LED circuit | Add dedicated subsystem status indicators |
| Existing test points | Add power and communication test points |
| Existing capacitor footprints | Verify and correct physical dimensions |
| Existing PCB layout | Improve power routing, grounding, and component separation |

The PIC18F57Q43 Curiosity Nano would remain the primary microcontroller because it provides the analog inputs, digital input/output connections, and timing functions required by the subsystem.

The MCP6004 operational amplifier and FSR 402 force sensor would also be retained because the original hardware demonstrated a functional analog sensing response.

---

## Hardware Revision Comparison

| Design Feature | Hardware V1.0 | Proposed Hardware V2.0 |
|---|---|---|
| Microcontroller | PIC18F57Q43 | PIC18F57Q43 |
| Voltage regulation | L7805 linear regulator | Switching buck regulator |
| Servo power | Original shared power architecture | Dedicated high-current supply |
| Force sensor | FSR 402 | Calibrated FSR 402 |
| Analog conditioning | MCP6004 | MCP6004 with optimized filtering |
| Team communication | Eight-pin connector | Eight-pin connector with voltage compatibility improvements |
| Digital safety | Existing control signals | Defined safe-state inputs |
| Status indicators | External and onboard LEDs | Expanded status indicators |
| PCB construction | Two-layer PCB | Improved two-layer PCB |
| Component footprints | Original selected footprints | Physically verified footprints |
| Mechanical gripper | CKK0016 and MG996R | Improved mounting and calibration |
| Test points | Basic electrical test points | Expanded diagnostic access |
| Power efficiency | Limited by linear regulation | Improved through switching regulation |

---

## Improvement Priorities

The proposed improvements would be implemented according to their importance to subsystem reliability and performance.

| Priority | Improvement | Reason |
|---|---|---|
| High | Dedicated servo power supply | Address increased servo current requirements |
| High | Improved voltage regulation | Reduce heating and improve efficiency |
| High | Team voltage compatibility | Protect connected electronic components |
| High | Safe-state digital inputs | Reduce unintended movement |
| High | Servo mechanical calibration | Prevent excessive mechanical loading |
| Medium | Force sensor calibration | Improve gripping pressure control |
| Medium | Component footprint verification | Improve assembly reliability |
| Medium | Improved PCB routing | Reduce noise and improve power distribution |
| Medium | Improved sensor mounting | Improve measurement repeatability |
| Low | Additional status indicators | Improve troubleshooting |
| Low | Expanded test points | Improve diagnostic accessibility |

---

## Proposed Hardware V2.0 Verification Plan

The revised hardware would be evaluated using the following tests.

| Test | Verification Objective |
|---|---|
| Continuity test | Verify intended electrical connections |
| Power supply test | Verify regulated output voltages |
| Current consumption test | Measure actual subsystem current |
| Servo peak current test | Verify servo power supply capacity |
| Thermal test | Verify regulator operating temperature |
| Force sensor calibration | Establish voltage-to-force relationship |
| Analog noise test | Evaluate force measurement stability |
| Digital voltage test | Verify team interface compatibility |
| Safety signal test | Verify safe operation when control signals are inactive |
| Servo calibration test | Establish safe mechanical movement limits |
| Fragile object test | Evaluate controlled gripping pressure |
| Team integration test | Verify coordinated subsystem operation |
| Extended operation test | Evaluate subsystem reliability over time |

The results of these tests would be compared with the original hardware performance to determine whether the proposed improvements were successful.

---

## Budget Considerations

The original individual subsystem was developed using a $60 component budget.

Hardware V2.0 would prioritize improvements that provide the greatest increase in electrical reliability and subsystem performance while minimizing additional component costs.

The most important additional expenses would include the switching voltage regulator, dedicated servo power circuitry, voltage-level translation components, and improved connectors.

Existing components such as the PIC18F57Q43 Curiosity Nano, MCP6004 operational amplifier, FSR 402 force sensor, and robotic claw could be reused where appropriate.

A revised Bill of Materials would be generated before purchasing components for Hardware V2.0.

The final cost of the proposed revision would depend on the selected components and PCB manufacturing requirements.

---

## Lessons Learned

The development of the original Gripper & Object Handling subsystem provided practical experience in electronic design, PCB fabrication, component selection, soldering, microcontroller programming, and electrical testing.

One important lesson was that electrical component selection must account for both electrical specifications and physical dimensions.

The capacitor footprint compatibility issue demonstrated that a successful design rule check does not guarantee that every physical component will fit correctly.

Another important lesson was that changes to mechanical components can affect the electrical requirements of the entire subsystem.

Replacing the original servo gripper with the MG996R servo introduced additional power supply and mechanical calibration considerations.

The development process also demonstrated the importance of establishing communication requirements between team members early in the design process.

Combining the team communication connections into a single eight-pin connector simplified the interface, but voltage compatibility and safe operating conditions remain important considerations.

Finally, the individual PCB testing process demonstrated the value of accessible test points, status indicators, continuity testing, and incremental hardware verification.

These lessons would be incorporated into the proposed Hardware V2.0 design.

---

## Conclusion

The first hardware revision of the Gripper & Object Handling subsystem successfully completed the individual PCB and power check-offs and demonstrated functional analog sensing, digital control, status indication, and individual team interface operation.

The development process identified several opportunities to improve electrical efficiency, power distribution, mechanical integration, component compatibility, and communication reliability.

Hardware V2.0 would address these limitations through improved switching voltage regulation, dedicated servo power circuitry, force sensor calibration, digital voltage-level translation, verified component footprints, and improved PCB routing.

The revised hardware would retain the successful elements of the original design while addressing limitations identified during fabrication, assembly, and testing.

The proposed improvements would provide a more reliable, efficient, maintainable, and mechanically consistent Gripper & Object Handling subsystem.

Hardware V2.0 represents a proposed future design revision. The improvements described on this page have not yet been fabricated or experimentally verified.
