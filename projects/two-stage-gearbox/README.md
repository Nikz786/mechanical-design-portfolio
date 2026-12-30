# Two-Stage Gearbox for an Airport Baggage Conveyor

University of Huddersfield, 2024. SolidWorks and hand calculations.

<img src="images/assembly.png" width="480" alt="SolidWorks assembly of the gearbox">

## Brief

Reduce a high-speed motor to the speed and torque needed to drive a baggage conveyor belt.

| | Input | Output |
| --- | --- | --- |
| Speed | 3600 rpm | 120 rpm |
| Torque | 5.85 Nm | 175.5 Nm |

Motor power is 2206 W. Output torque is the ideal value, before gear losses.

## Gear design

| | Stage 1 | Stage 2 |
| --- | --- | --- |
| Ratio | 5:1 | 6:1 |
| Teeth (pinion / gear) | 18 / 90 | 20 / 120 |
| Module | 2 mm | 2.5 mm |
| Face width | 20.66 mm | 28.32 mm |
| Centre distance | 108 mm | 175 mm |
| Contact ratio | 1.68 | 1.71 |

- **Material:** high-carbon steel, chosen on strength, wear and cost
- **Face width:** checked against the usual range of 3 to 5 times the circular pitch
- **Contact ratio:** both stages are above the 1.2 minimum used
- **Bearings:** SKF deep groove bearings, chosen to suit the shaft diameters

## Assembly

<img src="images/exploded-view.png" width="700" alt="Exploded view with bill of materials">

## Drawings

[Assembly](drawings/assembly.pdf) | [Exploded view and BOM](drawings/exploded-view.pdf) | [Stage 1 pinion](drawings/pinion-stage-1.pdf) | [Stage 1 gear](drawings/gear-stage-1.pdf) | [Stage 2 pinion](drawings/pinion-stage-2.pdf) | [Stage 2 gear](drawings/gear-stage-2.pdf) | [Input shaft](drawings/input-shaft.pdf) | [Middle shaft](drawings/middle-shaft.pdf)
