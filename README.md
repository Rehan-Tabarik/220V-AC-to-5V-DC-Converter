# 220V-AC-to-5V-DC-Converter
# 220V AC to 5.5V DC Converter

## Overview

This project focuses on designing and simulating a power supply circuit that converts a 220V AC input into a stable 5.5V DC output. The circuit is designed for low-voltage electronic applications and demonstrates the practical implementation of AC to DC conversion.

## Circuit Design

The complete circuit consists of a step-down transformer, rectifier diodes, filtering capacitor, and voltage regulation components to ensure a stable DC output.

![Circuit Design](Images/circuit_design.png)

## Working Principle

1. The input supply of 220V AC is stepped down to a lower AC voltage using a transformer.
2. A bridge rectifier (1N4007 diodes) converts the AC signal into pulsating DC.
3. The capacitor smooths the waveform by reducing ripples.
4. The Zener diode stabilizes the voltage to achieve a constant 5.5V DC output.

## Components Used

* Transformer (220V AC step-down)
* Diodes (1N4007) × 4
* Capacitor (330µF)
* Zener Diode (STZ5.6N)
* Resistors:

  * R1 = 530Ω
  * R2 = 1000Ω
  * R3 = 18.2Ω

## Output

* Input Voltage: 220V AC
* Output Voltage: 5.5V DC

## Applications

* Mobile charging circuits
* Microcontroller power supply
* Embedded systems
* Small electronic devices

## Future Improvements

* Add overload protection
* Improve efficiency with switching regulation
* Compact PCB implementation
