# Discrete Logic Clock

A 24-hour clock built from logic ICs, with no microcontroller. Designed in KiCad 10 for a university project and built on a hand-etched, single-sided PCB.

![Finished clock running](photos/09-finished-clock.webp)

## Known issue: PCB footprint mismatch

**The schematic works, but the PCB needs manual jumper wires.**

U13 and U16 (SN74LS11) are 14-pin chips, but the PCB uses a 16-pin DIP footprint for them. With pin 1 lined up, pins 8–14 land on the wrong pads and have to be wired by hand.

To fix it, change both footprints to `Package_DIP:DIP-14_W7.62mm` and re-route the traces around them. The gerbers have the same problem, so don't order boards from them as they are.

## How it works

| Part | Job |
| --- | --- |
| LM555 | Generates the clock pulse; adjust the speed with potentiometer R9 |
| 6 × CD4033B | Count the seconds, minutes and hours, and drive the displays |
| 6 × 7-segment displays | Show HH MM SS |
| 2 × SN74LS11 (AND gates) | Detect 60 s, 60 min and 24 h, to reset the counters and carry into the next ones |
| 2 × push buttons | Set the hours and minutes |
| HLK-5M05 | Converts mains AC to 5 V |

The 0 Ω resistors are links that carry signals over other traces, since the board has copper on one side only.

> **Warning:** the board connects directly to mains voltage. Don't touch it while it is plugged in.

## Files

- `discrete-logic-clock.kicad_pro`: open this in KiCad
- `discrete-logic-clock-pcb-layers.pdf`: printable PCB layers
- `gerbers/`: fabrication files
- `library/`: custom symbols, footprints and 3D models
- `photos/`: schematic, layout and build photos

## 3D renders

| Top | Bottom |
| --- | --- |
| ![3D render of the top of the board](photos/04-3d-render-top.webp) | ![3D render of the bottom of the board](photos/05-3d-render-bottom.webp) |

## Build photos

| Etch resist applied | Etched and drilled | Soldered, with jumpers |
| --- | --- | --- |
| ![Etch resist on copper](photos/06-etch-resist.webp) | ![Etched and drilled board](photos/07-etched-and-drilled.webp) | ![Soldered underside](photos/08-soldered-bottom.webp) |
