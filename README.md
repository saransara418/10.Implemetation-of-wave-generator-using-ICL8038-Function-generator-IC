# Experiment No. 10 – Implementation of Wave Generator Using ICL8038 Function Generator IC

## Aim
To design and simulate a function generator circuit using the ICL8038 function generator IC and obtain sine, square, and triangular waveforms.

## Components Required
1. ICL8038 Function Generator IC
2. Resistors
3. Capacitors
4. DC Power Supply
5. Digital Storage Oscilloscope (DSO)
6. Connecting Wires
7. Proteus 8 Simulation Software

## Theory
The ICL8038 is a precision waveform generator IC capable of producing sine, square, and triangular waveforms simultaneously. It uses an internal current-controlled oscillator to generate these waveforms.

The frequency of oscillation is determined by the external timing resistors and capacitor connected to the IC.

The ICL8038 consists of internal current sources, comparators, a flip-flop, and a waveform-shaping circuit. The timing capacitor charges and discharges linearly, producing a triangular waveform. The internal comparator and flip-flop generate a square wave, while the sine-wave shaping circuit converts the triangular waveform into a sine wave.

The three waveforms are available simultaneously at different output pins.

## Pin Configuration

| Pin Number | Function |
|:---:|---|
| 2 | Sine Wave Output |
| 3 | Triangular Wave Output |
| 9 | Square Wave Output |
| 4 | Duty Cycle Adjustment |
| 5 | Duty Cycle Adjustment |
| 10 | Timing Capacitor |
| 6 | Positive Supply |
| 11 | Negative Supply |

## Procedure

1. Open Proteus 8 simulation software.
2. Create a new project and open the schematic capture window.
3. Place the ICL8038 function generator IC.
4. Select and place the required resistors and capacitors.
5. Connect the external timing components to the appropriate pins of the IC.
6. Provide the required DC power supply connections.
7. Connect the oscilloscope to the sine, triangular, and square wave output pins.
8. Run the simulation.
9. Observe the three waveforms on the digital oscilloscope.
10. Verify the generated waveforms.

## Circuit Diagram
<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/d5fd37fd-7145-4df6-b0c3-15457c6a4347" />


## Output Waveforms
The following waveforms are obtained:

- **Sine Wave:** Pin 2
- **Triangular Wave:** Pin 3
- **Square Wave:** Pin 9

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/6902b7d3-dd6d-4f89-a01b-f12d334df68e" />

## Result

Thus, the function generator circuit using the ICL8038 IC was successfully designed and simulated using Proteus 8. The sine, square, and triangular waveforms were obtained and verified.
