# Thermocouple Temperature Controller

**Status:** built and tested in lab as coursework, September 2026.

Designed a closed-loop analog controller to regulate an enclosure at an 85 °F setpoint.

## Circuit architecture

```text
K-type thermocouple → two non-inverting gain stages → hysteretic comparator
                                                              ↓
                                                     MOSFET → heater
```

The design uses two amplifier stages with nominal gain 100 each, comparator positive feedback to reduce rapid switching, and an N-channel power MOSFET controlling a 10 Ω heater from a 12 V supply. The amplifier rails are ±12 V. At 12 V, the nominal heater load is 1.2 A and 14.4 W.

## Work performed

- Calculated amplifier gains and comparator hysteresis.
- Sized the heater switching stage.
- Simulated the design in LTspice.
- Built, calibrated with a digital multimeter, and tested the circuit in lab.

## Engineering focus

Low-level signal amplification, comparator hysteresis, MOSFET switching, analog simulation, bench calibration, and validation.

## Available artifacts

Project writeup only. Several LTspice files were recovered, but none has been confidently matched to this controller, so they are not included here. Final schematic values, thermocouple reference-junction treatment, and measured results should be documented from the original lab artifacts before treating this as a reproducible design.
