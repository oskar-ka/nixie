# Intro
## Device for testing and measuring Nixie tubes
In this document, the challenges and design choices of the nixie tube tester will be explained. This device will attach a single IN-8 nixie tube, in order to test this and also measure many of its properties which are not given in the datasheets. It will also be able to measure the NE-2 neon bulbs, which will likely be used as colons.


# Specifications

## Features
- Regulated tube current, adjustable by MCU.
- Regulated supply voltage, adjustable by MCU.
- Cycle through numerals.
- PWM-dimming of the tube.
- Use similar but enhanced version of the current regulator planned for the clock.
- Measuring of tube properties while running.


## Power supply
The device will feature an on-board flyback converter, creating an adjustable 150-200V+ from an external supply of 12Vdc.


## Current regulation



## Tube control


## Sensing
### Following properties of the tube shall be measured:
- Tube current vs. maintaining voltage for each numeral.
- Tube ignition time vs. striking voltage for each numeral.
- Tube extinguishing time vs. operating current for each numeral.
- Tube voltage waveform during PWM for each numeral.
- Tube current waveform during PWM for each numeral. 
- Ambient light.



# Design - hardware selection











