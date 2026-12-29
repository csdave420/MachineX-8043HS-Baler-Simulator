# Patch notes

Newest version first. All versions are kept in the [builds](builds) folder.

## Simulator 1.0.0 (24 December 2026)

First version in this repository.

**Works with:** an up-to-date web browser. It is based on the operating manual for serial number 9204.

### New
- **Control panel** with 20 switches and lights, the E-stop, the stack light and the touchscreen, laid out like the real panel.
- **Side view of the machine** with the plunger, hopper, tier and bales. Every limit switch and infrared eye is labelled, and the Labels button hides or shows the names.
- **Six lessons:** start the baler, make and tie a bale by hand, run in automatic, change the tie length, lock out and tag out, and the weekly safety check.
- **13 fault drills,** and a mystery fault to find and repair.
- **PLC inputs and outputs,** live, with the addresses from the schematic.

### Good to know
- Speeds, material, bale weight and oil temperature are estimates, because the manual gives no figures for them.
- The fluffer switches and readouts do nothing, because this baler has no fluffers.
- The supervisor password in the simulator is `100`.

### Files
| File | SHA-256 |
| --- | --- |
| [BalerSimulator-8043HS-1.0.0.zip](builds/1.0.0/BalerSimulator-8043HS-1.0.0.zip) | `cadce70d480f6a5daad67860612c5405f8ec5ce373c412d8ead83bb5e75fe83f` |
| index.html (inside the zip) | `b476017db9808d95766733b7a4e8aec82bec626bf5a65a0ce31b70a223bb94f8` |
