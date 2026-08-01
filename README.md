# PulseLoop

### Three-Stage CMOS Ring Oscillator in Sky130 (180 nm Equivalent PDK Flow)

PulseLoop is a simple three-stage CMOS ring oscillator designed and simulated using the Sky130 PDK. The project demonstrates the operation of an odd-stage inverter loop where propagation delay through each inverter creates a continuous oscillation.

The design was created as part of my analog IC design practice to understand CMOS inverter behavior, transient response, oscillation startup, and basic analog simulation using ngspice.

---

## Block Diagram

<p align="center">
<img src="Block_Diagram.png" width="650">
</p>

---

## Circuit Diagram

<p align="center">
<img src="Circuit_Diagram.png" width="650">
</p>

---

## Schematic

The complete schematic consists of three CMOS inverter stages connected in a feedback loop. Each inverter is implemented using PMOS and NMOS transistors from the Sky130 standard device library with capacitive loading at every stage.

<p align="center">
<img src="Schematic.png" width="850">
</p>

---

## Simulation Results

### Oscillation Across All Three Stages

The waveform below shows the outputs of all three inverter stages. Each stage is phase shifted because of the propagation delay introduced by the previous inverter.

<p align="center">
<img src="Output1.png" width="800">
</p>

---

### Output Waveform

The final output node reaches a stable oscillation after startup and continues oscillating with nearly rail-to-rail voltage swing.

<p align="center">
<img src="Output2.png" width="800">
</p>

---

## Design Summary

- Three-stage CMOS ring oscillator
- Odd number of inverter stages
- Sky130 transistor models
- Capacitive load at every stage
- Feedback loop for self-oscillation
- Transient simulation using ngspice

---

## Tools Used

- xschem
- ngspice
- Sky130 PDK
- Magic VLSI (layout verification)
- Git
- GitHub

---

## Files Included

- Schematic
- Block Diagram
- Circuit Diagram
- Simulation Waveforms
- Design Files

---

## Future Work

- Layout implementation
- LVS and DRC verification
- Frequency measurement
- Power analysis
- Monte Carlo simulation
- Parameter sweep for transistor sizing

---

This project was built to understand the working of CMOS ring oscillators and to gain hands-on experience with analog circuit simulation using the Sky130 open-source PDK.
