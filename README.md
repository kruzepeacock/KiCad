# KiCad Instrumentation Coursework

KiCad design files and lab reports from a biomedical instrumentation course (BME4503L), covering op-amp circuit design, active filters, biosensor interfacing, and timer-based digital logic — developed using KiCad's schematic editor and integrated SPICE simulator.

## Repository Structure

```
KiCad/
├── Lab0-Voltage-Divider/
├── Lab1-Op-Amp-Configurations/
├── Lab1_1-Differential-Amplifier/
├── Lab2Quiz-Inverting-Amplifier/
├── Prelab2-Inverting-Amplifier/
├── Prelab3-Active-Filter/
├── 555-Timer-Pacemaker-Subsystem/
└── Reports/
    ├── Module_1_Report.docx
    ├── Module_2_Report.pdf
    ├── Module_3_Report.pdf
    └── Module_4_Report.pdf
```

Each project folder contains a `.kicad_pro` project file, a `.kicad_sch` schematic, and a `.kicad_pcb` board file. The PCB files in the Lab/Prelab projects are unrouted (no footprints placed); these projects were developed and validated at the schematic/simulation level using KiCad's built-in SPICE simulator.

## Projects

### Lab0 — Voltage Divider
A basic resistive voltage divider (two 10kΩ resistors) with a DC source, used as an introductory SPICE simulation exercise.

### Lab1 — Op-Amp Configurations
An op-amp circuit (modeled with a generic SPICE OPAMP and an LM741) with 2kΩ and 4kΩ resistors, a DC source, and an AC (VSIN) source — used to characterize op-amp gain and frequency response.

### Lab1_1 — Differential Amplifier
An LM741-based amplifier stage with 10kΩ and 20kΩ resistors, DC and AC sources — building on Lab1 to explore differential/gain configurations.

### Lab2Quiz — Inverting Amplifier
An LM741 inverting amplifier with 5kΩ and 100kΩ resistors (gain ≈ -20), DC and AC sources.

### Prelab2 — Inverting Amplifier
An LM741 inverting amplifier using 20kΩ and 100kΩ resistors (gain ≈ -5), with DC sources for simulation.

### Prelab3 — Active Filter
An LM741-based active filter stage with a 330kΩ resistor, 3.3MΩ resistor, and 4.7nF capacitor, plus DC and AC sources — consistent with an active low-pass/bandpass filter design.

### 555 Timer Subsystem
A schematic built around an LM555 timer IC, with a 2N3904 BJT switching stage, two LED indicators, a 3V battery pack, and a slide switch. Supporting passives include resistors (100Ω, 10kΩ, 22kΩ, 330kΩ) and capacitors (10µF, 100µF). Relates to the timer-based circuits (monostable and astable 555 configurations) developed for the cardiac pacemaker timing subsystem covered in Module 3/4.

## Reports

- **Module 1** — coursework report (`.docx`)
- **Module 2** — Basics of Sensors: thermistor Wheatstone bridge with an AD620 instrumentation amplifier, and a flex-sensor/potentiometer circuit with Arduino integration
- **Module 3 & 4** — ECG amplifier (AD620 + bandpass filter) and cardiac pacemaker circuit (311 comparator, monostable 555 timer, astable 555 timer, 4-bit counter, NAND gate)

## Tools

- KiCad EDA (schematic capture, SPICE simulation, PCB layout)
- LTspice
- MATLAB
- Arduino
