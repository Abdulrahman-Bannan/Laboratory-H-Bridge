# Laboratory H-Bridge

**48V / 5A — Power Electronics Laboratory Module**

**Project Status:** Under Development  
**Design Revision:** 0.1  
**Author:** Abdulrahman Bannan  
**Project Start:** December 2026

## 1. Project Overview

The objective of this project is to design and develop a versatile H-Bridge module for laboratory experiments in power electronics.

The module is intended to provide a reusable power stage for different applications without requiring a new bridge circuit for each experiment.

## 2. Intended Applications

- DC motor speed and direction control.
- DC-AC inverter experiments.
- Bipolar and unipolar PWM techniques.
- Resistive and inductive load control.
- Switching behavior and dead-time analysis.
- Open-loop and closed-loop control experiments.

## 3. Preliminary Design Specifications

| Parameter | Design Target |
|---|---|
| Input voltage | 12–48 V DC |
| Continuous load current | 5 A |
| Maximum nominal power | 240 W |
| Output voltage | -Vin to +Vin |
| Maximum switching frequency | 50 kHz |
| Duty cycle | 0–100% |
| Power topology | Full H-Bridge |
| Power switches | 4 N-channel MOSFETs |
| Proposed MOSFET | IRFB4110 |
| Gate drivers | 2 × IR2110 |
| Gate drive voltage | 12–15 V |
| High-side supply | Bootstrap + Charge Pump |
| Auxiliary power supply | Internally generated |
| Control method | External control |
| Logic compatibility | 3.3 V and 5 V |
| Cooling | Passive cooling |

All specifications are preliminary design targets and remain subject to calculation, simulation, and experimental validation.

## 4. Gate Driver Architecture

The proposed gate driver architecture consists of two IR2110 half-bridge drivers.

A conventional bootstrap circuit will be combined with an auxiliary charge pump to support continuous high-side MOSFET operation, including 100% duty cycle.

The charge pump topology and component values will be determined during the detailed design stage.

## 5. External Control Interface

The module will use external control signals without an onboard microcontroller or display.

| Signal | Function |
|---|---|
| HIN_A | High-side control, leg A |
| LIN_A | Low-side control, leg A |
| HIN_B | High-side control, leg B |
| LIN_B | Low-side control, leg B |
| ENABLE | Module enable |
| RESET | Fault reset |
| FAULT | Fault indication |
| I_SENSE | Analog current measurement |
| V_SENSE | Analog input voltage measurement |
| GND | Common signal ground |

The final interface will be confirmed during circuit development.

## 6. Planned Protection Features

- [ ] Overcurrent protection.
- [ ] Short-circuit protection.
- [ ] Hardware shoot-through prevention.
- [ ] Hardware dead-time generation.
- [ ] Undervoltage lockout.
- [ ] DC bus overvoltage protection.
- [ ] Overtemperature protection.
- [ ] Reverse polarity protection.
- [ ] Fault latching and manual reset.

The preliminary overcurrent threshold is 7 A.

Regenerative energy management will also be evaluated for inductive and motor loads.

Protection methods, thresholds, and implementation feasibility will be evaluated during development.

No protection feature is considered operational until it has been experimentally verified.

## 7. Measurement and Diagnostics

The planned measurement and diagnostic features include:

- Bidirectional load current sensing.
- DC bus voltage sensing.
- Power status LED.
- Fault indication LED.
- PWM signal test points.
- Gate-source voltage test points.
- Auxiliary supply test points.
- Switching node test points.

## 8. Development Roadmap

- [x] Define preliminary design specifications.
- [x] Select the proposed system architecture.
- [ ] Design the power stage.
- [ ] Design the auxiliary power supply.
- [ ] Study and design the charge pump.
- [ ] Design the gate driver circuits.
- [ ] Design protection and sensing circuits.
- [ ] Perform engineering calculations.
- [ ] Simulate and review the complete circuit.
- [ ] Design the PCB.
- [ ] Manufacture and assemble the prototype.
- [ ] Perform experimental testing.
- [ ] Evaluate performance and document results.

## 9. Engineering References

- Nexperia TN90002 — H-Bridge Motor Controller Design.
- Infineon AN-978 — HV Floating MOS-Gate Driver ICs.
- IR2110 Datasheet.
- IRFB4110 Datasheet.

Reference designs will be studied and adapted according to the project requirements.

## 10. Development Tools

| Task | Tool |
|---|---|
| Circuit simulation | LTspice |
| Schematic design | KiCad |
| PCB layout | KiCad |
| Experimental measurements | Oscilloscope and multimeter |
| Documentation and version control | GitHub |

## 11. Design Constraints

- Use locally available components whenever possible.
- Keep the circuit practical and maintainable.
- Avoid unnecessary design complexity.
- Generate auxiliary power internally.
- Use external control instead of an onboard controller.
- Avoid isolated flyback power supplies in the initial design.
- Test individual circuit blocks before system integration.

## 12. Revision History

| Revision | Date | Description |
|---|---|---|
| 0.1 | 2026-12-12 | Initial design specifications and proposed architecture |

## Development Note

This repository documents an engineering project in progress, not a validated hardware design.

Design specifications, components, and circuit architecture may change as a result of calculations, simulations, component availability, and experimental testing.

Significant changes and their engineering justification will be documented throughout development.

---

Designed and documented by Abdulrahman Bannan.

Power Electronics Engineering Project.
