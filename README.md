# MachineX 8043HS Baler Simulator

An interactive operating guide for an 8043HS horizontal auto-tie baler. You work the control panel in your web browser and watch the machine respond. This is an unofficial learning tool, not made or approved by American Baler.

**This is for practice only.** It does not replace hands-on training, the real manual or your site's lockout procedure.

[Patch notes](PATCH_NOTES.md) · [All builds](builds) · [Source code](source)

![The baler pressing material, with every limit switch and infrared eye labelled, above the control panel and the lessons](images/simulator.png)

## Where to get everything

| What | Who needs it | Where to get it |
| --- | --- | --- |
| Baler simulator 1.0.0 | Everyone who wants to practise | [BalerSimulator-8043HS-1.0.0.zip](https://github.com/csdave420/MachineX-8043HS-Baler-Simulator/raw/main/builds/1.0.0/BalerSimulator-8043HS-1.0.0.zip) |
| An up-to-date web browser | Everyone | You probably have one already, such as Chrome or Edge |
| The operating manual, serial number 9204 | Anyone who wants to look up the page numbers in the lessons and fault drills | Your own copy. It is not in this repository |

## Open the simulator
1. Extract `BalerSimulator-8043HS-1.0.0.zip` into a folder.
2. Double-click `index.html`. It opens in your browser, with nothing to install.

It also works without internet. Only the lettering looks a little different then, because the fonts come from Google Fonts.

### Update the simulator
Extract the new zip and use the new `index.html` instead of the old one.

## Learn the baler
Start with **Start the baler** under Lessons. Each lesson resets the machine and lights up the next control.

| Lesson | What you practise |
| --- | --- |
| Start the baler | Key, Hand, Reset, Start, motors and conveyor |
| Make and tie a bale by hand | The whole tie cycle, switch by switch |
| Run in automatic | Handing over to the PLC, and ending a bale early |
| Change the tie length | Password, edit, save and send to the PLC |
| Lock out and tag out | What to do before any hand goes near the machine |
| Weekly safety check | Trying to start with each safety switch open |

### Fault drills
The baler is running in Auto when something goes wrong. Find the cause, fix it and get back to Auto. Pick one of the 13 faults yourself, or press **Give me a mystery fault**.

- **Doors, guards and E-stops:** hopper door left open, tier swung off its switch, offside tier guard open, E-stop pressed at the offside.
- **Limit switches:** LS1 stuck on, LS4 not making, LS23 out of adjustment.
- **Material:** needle slots blocked, a slug of dense material, chamber jammed solid, material bridged over the eye.
- **Oil:** heat exchangers packed with dust, hydraulic oil low.

## Work the panel

<img src="images/control-panel.png" width="420" alt="The control panel: the touchscreen, twenty switches and lights, and the E-stop">

- **Switches:** tap the left or right side of a switch to turn it. Plunger, tie, needles and twisters spring back, so press and hold them. Tick **Tap to hold** if holding two at once is awkward.
- **Touchscreen:** baler status, machine setup, alarm history and the PLC inputs and outputs. The supervisor password in the simulator is `100`.
- **Around the machine:** doors, guards, lockout, repairs, and a list of every limit switch and infrared eye.
- **Buttons at the top:** **Speed** goes from 1× to 3× and 10×, **Labels** hides or shows the names on the machine, and **Sound** turns the sound on.

| Key | Switch |
| --- | --- |
| A / R | Plunger advance / retract |
| T | Tie cycle |
| I / O | Needles in / out |
| F / V | Twisters forward / reverse |

## What is real and what is estimated
- **From the operating manual for serial number 9204:** what the switches do, the 15 second start warning, the tie sequence, anti-stall, the pressures, the 95 inch stroke, and the limit switch names and PLC addresses.
- **From photos of the actual panel:** the panel layout, the order of the stack light and the 50 inch tie length.
- **Estimated, because the manual gives no figures:** plunger and needle speed, how material falls and compresses, bale weight, oil temperature and the ranges you can type in.

Check wiring and addresses against the drawings for your own machine.

## Good to know
- This baler has no fluffers. Their switches and readouts are on the panel, as on the real one, but they do nothing.
- The simulator remembers which lessons you have done, in the browser you use.
- The manual shows where some of the limit switches sit and only names the others. Those are placed by what they do.
