# 9V Regulated Linear Power Supply

A **9V regulated linear power supply** designed to convert 220V AC mains into a stable low-voltage DC output. The design uses a step-down transformer, full-wave bridge rectifier, filter capacitor, and 7809 linear voltage regulator.

## Overview

The power supply follows the conventional AC-to-DC conversion stages:

```text
220V AC
   │
   ▼
Step-Down Transformer
   │
   ▼
Low-Voltage AC
   │
   ▼
Bridge Rectifier
(D1-D4: 1N4007)
   │
   ▼
Pulsating DC
   │
   ▼
Filter Capacitor
(C1: 470µF)
   │
   ▼
Filtered DC
   │
   ▼
7809 Linear Regulator
   │
   ▼
Regulated 9V DC
   │
   ├──────────► LED Power Indicator
   │             D5 + R1
   │
   ▼
   DC Output
```

## Features

* 220V AC input
* Transformer-based voltage step-down and electrical isolation
* Full-wave bridge rectification
* Capacitive filtering
* 9V linear voltage regulation
* LED power indicator
* PCB layout designed for the complete circuit
* Simple and low-cost linear power supply architecture

## Circuit Components

| Component | Value / Part          | Purpose                                   |
| --------- | --------------------- | ----------------------------------------- |
| TR1       | Step-down transformer | Reduces AC voltage and provides isolation |
| D1-D4     | 1N4007                | Full-wave bridge rectifier                |
| C1        | 470µF                 | Main DC smoothing/filter capacitor        |
| U1        | 7809                  | 9V linear voltage regulator               |
| C2        | 10nF                  | Input-side bypass/decoupling              |
| C3        | 10nF                  | Output-side bypass/decoupling             |
| D5        | Red LED               | Power/output indication                   |
| R1        | 470Ω                  | Limits LED current                        |

## Working Principle

### 1. AC Voltage Step-Down

The 220V AC input is applied to the primary side of the transformer. The transformer steps the voltage down to a lower AC voltage suitable for the rectifier and regulator stages.

The transformer also provides **galvanic isolation** between the mains side and the low-voltage side.

### 2. Full-Wave Rectification

The four 1N4007 diodes are connected as a **bridge rectifier**.

The bridge converts the AC waveform into full-wave pulsating DC. Both halves of the AC waveform are used, resulting in a ripple frequency that is twice the AC mains frequency.

For a 50Hz input:

```text
Ripple frequency = 2 × 50Hz = 100Hz
```

### 3. Filtering

The 470µF capacitor is connected after the bridge rectifier.

It charges near the peak of the rectified waveform and discharges into the load between peaks, thereby reducing the voltage ripple.

The approximate ripple relationship is:

[
V_{ripple} \approx \frac{I_{load}}{fC}
]

where:

* (I_{load}) = load current
* (f) = ripple frequency
* (C) = filter capacitance

### 4. Voltage Regulation

The filtered DC is applied to the **7809 linear voltage regulator**.

The 7809 regulates the input to approximately:

[
V_{out} \approx 9V
]

The regulator requires sufficient input voltage above its output voltage to maintain regulation.

### 5. Output Indication

D5 is a red LED connected with R1 (470Ω).

The resistor limits the current through the LED and prevents excessive current from damaging it.

The LED provides a visual indication that the regulated output is present.

## Power Dissipation

Since the 7809 is a linear regulator, the voltage difference between its input and output is dissipated as heat.

The approximate regulator power dissipation is:

[
P_{loss}=(V_{in}-V_{out})I_{load}
]

For example, if the regulator receives 15V and supplies 9V at 500mA:

[
P_{loss}=(15-9)(0.5)
]

[
P_{loss}=3W
]

Therefore, thermal management becomes important at higher load currents or larger input-output voltage differences.

## PCB Design

The second part of the project involves converting the circuit schematic into a physical PCB layout.

The PCB includes footprints and routing for:

* Bridge rectifier diodes
* Filter capacitor
* 7809 regulator
* Bypass capacitors
* LED indicator
* Current-limiting resistor
* Input/output connections

The PCB layout represents the physical implementation of the electrical connections defined by the schematic.

### Schematic vs PCB

**Schematic:**
Defines the electrical connections and circuit functionality.

**PCB Layout:**
Defines the physical placement of components and routing of copper traces.

## Design Considerations

The following factors were considered in the design:

* Transformer voltage and current requirements
* Diode forward voltage drop
* Bridge rectifier operation
* Filter capacitor selection
* Input voltage available to the regulator
* 7809 regulation requirements
* Regulator power dissipation
* LED current limiting
* PCB trace routing
* Electrical isolation and mains safety

## Testing and Verification

The circuit can be verified stage-by-stage:

1. Verify the transformer secondary AC voltage.
2. Check the bridge rectifier output.
3. Measure the filtered DC voltage across C1.
4. Check the regulated output of the 7809.
5. Verify that the LED indicator operates correctly.
6. Test the output under the intended load.
7. Monitor regulator temperature at higher load currents.

## Project Structure

```text
9V-Power-Supply/
│
├── README.md
│
├── Schematic/
│   └── 9V_Power_Supply_Schematic.png
│
├── PCB/
│   └── 9V_Power_Supply_PCB.png
│
└── Documentation/
    └── 9V_Power_Supply.pdf
```

## Key Concepts Demonstrated

This project demonstrates fundamental electronics and hardware concepts including:

* AC-to-DC power conversion
* Transformer operation
* Galvanic isolation
* Full-wave bridge rectification
* Capacitive filtering
* Ripple voltage
* Linear voltage regulation
* Voltage regulator power dissipation
* LED current limiting
* Schematic design
* PCB component placement
* PCB trace routing

## Possible Improvements

For a production-oriented design, additional considerations could include:

* Input fuse and protection
* Surge protection
* Reverse-polarity/output protection
* Thermal analysis and heatsinking for the 7809
* Datasheet-based selection of regulator bypass capacitors
* Improved PCB creepage and clearance for the mains section
* Consideration of a switching buck regulator where higher efficiency is required

## Safety Warning

**This circuit interfaces with 220V AC mains.**

Mains voltage can cause severe injury or death. Proper isolation, fusing, creepage, clearance, insulation, enclosure, connectors, and safe measurement procedures must be used when building or testing the circuit.

Do not handle or modify the mains side while the circuit is powered.

## Learning Outcomes

Through this project, I explored the complete process of converting AC mains into regulated DC power, from transformer-based voltage reduction and rectification to filtering, regulation, and PCB implementation.

The project helped strengthen my understanding of **analog electronics, power supplies, component selection, circuit analysis, and PCB design**.
