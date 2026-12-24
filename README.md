# MachineX 8043HS Baler Simulator

An interactive operating guide for an 8043HS horizontal auto-tie baler. You work the control panel and watch the machine respond.

## Open it

Open `index.html` in any modern browser. It is one self-contained page with nothing to install. Fonts load from Google Fonts when you are online.

## What is in it

- **Control panel:** the 20 switches and lights, E-stop, stack light and touchscreen, laid out like the real panel
- **Machine view:** plunger, hopper, tier and bales, with every limit switch and infrared eye labelled. The Labels button hides or shows the labels.
- **Six lessons:** start-up, tying a bale by hand, automatic, changing tie length, lockout and tagout, weekly safety check
- **13 fault drills:** plus a mystery fault to diagnose and repair
- **PLC inputs and outputs:** live, with the addresses from the schematic

The supervisor password in the simulator is `100`.

## Keyboard

| Key | Switch |
| --- | --- |
| A / R | Plunger advance / retract |
| T | Tie cycle |
| I / O | Needles in / out |
| F / V | Twisters forward / reverse |

## Limits

Switch logic, pressures, limit switch names and PLC addresses come from the operating manual for serial number 9204. Plunger speed, material behaviour, bale weight and oil temperature are estimates. Check wiring and addresses against the drawings for your own machine.

This is an unofficial learning tool. It does not replace hands-on training, the real manual or your site's lockout procedure.
