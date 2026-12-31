# Non-Ideal DC-DC Buck and Boost Converters (Closed-Loop PI Control)

Simulation, component sizing, and closed-loop voltage regulation of non-ideal 12 V to 5 V Buck and 12 V to 24 V Boost converters at 100 kHz using Simulink and Simscape Electrical.

## Overview

Textbook DC-DC converter equations assume ideal switches and zero-loss components, where a fixed duty cycle holds the exact output voltage. In practice, parasitic resistances (MOSFET Rds(on), inductor DCR, capacitor ESR), body diode voltage drops, and sudden load changes cause output voltage sag and transient ringing.

This project models both a step-down (Buck) and a step-up (Boost) converter with realistic component parasitics, regulated by closed-loop PI controllers (Kd = 0 to avoid amplifying 100 kHz switching ripple). Both circuits are tested under dynamic load-step pulses to compare open-loop and closed-loop recovery.

## Design and Performance Summary

| Specification | Buck Converter | Boost Converter |
| :--- | :--- | :--- |
| Input / Output Voltage | 12 V to 5.0 V | 12 V to 24.0 V |
| Switching Frequency | 100 kHz | 100 kHz |
| Nominal Load and Power | 2.5 Ohm (2 A, 10 W) | 24 Ohm (1 A, 24 W) |
| Inductor (L / DCR) | 47 uH / 0.08 Ohm | 470 uH / 0.08 Ohm |
| Capacitor (C / ESR) | 100 uF / 0.05 Ohm | 22 uF / 0.05 Ohm |
| MOSFET Rds(on) / Gate Drive | 0.05 Ohm / 10 V (Vth = 2 V) | 0.05 Ohm / 10 V (Vth = 2 V) |
| PI Controller Gains | Kp = 0.005, Ki = 60, Kd = 0 | Kp = 0.002, Ki = 20, Kd = 0 |
| Open-Loop Steady Output | ~4.40 V (at D = 0.417) | ~22.9 V (at D = 0.50) |
| Closed-Loop Output and Startup | 5.00 V (~8 ms, no overshoot) | 24.0 V (~6 ms, no overshoot) |
| Load-Step Response | 1 A pulses, recovers in ~1.5 ms | 0.15 A pulses, within +/-1.1 V |

## Non-Ideal Buck Converter (12 V to 5 V)

- Power Stage: Sized for continuous conduction mode (CCM) using a 47 uH inductor (~0.62 A ripple) and a 100 uF capacitor (~38.8 mV total ripple including ESR), with non-ideal Rds(on), DCR, and ESR values.
- Control Loop: Closed-loop PI controller (Kp = 0.005, Ki = 60) with [0.03, 0.97] duty-cycle limits, 10 V gate-drive amplification, a 10 MHz feedback filter to prevent algebraic loops, and a manual switch to toggle between open-loop and closed-loop operation.
- Results: Fixed open-loop operation (D = 0.417) dropped to ~4.40 V with a startup spike above 6.1 V. Closed-loop PI control removed startup overshoot, held 5.00 V steady state, and recovered from 1 A (2 A to 3 A) load pulses in ~1.5 ms.

## Non-Ideal Boost Converter (12 V to 24 V)

- Power Stage: Sized for deep CCM (Lcrit = 15 uH; selected 470 uH for ~6.4% inductor current ripple) and a 22 uF output capacitor (~1.38% total voltage ripple including ESR).
- Control Loop: Bounded PI controller (Kp = 0.002, Ki = 20) tuned to compensate for internal conduction and body diode drops without triggering LC resonance oscillations.
- Results: Fixed open-loop operation (D = 0.50) overshot to ~34 V at startup and settled near ~22.9 V. Closed-loop PI control settled smoothly to 24.0 V in ~6 ms with zero overshoot and held 0.15 A (15%) load-step pulses within +/-1.1 V.

## Repository Structure

- `Buck_Converter/` - Simulink model (.slx), technical documentation (.pdf), and Scope plots
- `Boost_Converter/` - Simulink model (.slx), technical documentation (.pdf), and Scope plots

## Tools Used

- Simulink (PID/PI Controller, PWM Generator, Saturation, Manual Switch, Pulse Generator, Scope)
- Simscape Electrical (Switching MOSFETs, Inductor, Capacitor, Resistor, Controlled Current Source, Voltage Sensor)

## Next Steps

- Route the complementary NOT gate to the PWM output with dead-time protection for active synchronous switching to reduce body diode conduction losses.
- Validate both circuits in LTspice using manufacturer MOSFET models to measure switching losses and full-load efficiency.

## Author

Sukrit Das  
B.Tech in Electrical Engineering, NIT Rourkela
