# Automated Hydroponic Growing Unit

University of Huddersfield, 2023. SolidWorks 2019, ANSYS Mechanical 2022 R1, OSRAM horticulture lighting tool.

## The problem

Lettuce is hard to grow indoors in winter because there is too little light. The goal was a unit small enough for a window sill that supplies its own light and nutrients.

## Concept development

| Concept 1 | Concept 2 | Final design |
| --- | --- | --- |
| <img src="images/concept-1-honeycomb.png" width="260" alt="Honeycomb concept"> | <img src="images/concept-2-round.png" width="260" alt="Round concept"> | <img src="images/final-design.png" width="260" alt="Final design"> |
| Stackable cells. Rejected: bulky, and water and lighting shared one route. | Round, with a reservoir. Rejected: sharp edges and wasted space. | Compact tank, planting lid and telescopic LED support. |

## Final specification

| | |
| --- | --- |
| Size | 608 x 259 x 180 mm |
| Capacity | 14 plants at 70 mm spacing |
| LED height | Adjustable, up to 500 mm |
| Material | ABS |
| Lighting | 68 LEDs (38 red, 26 blue, 4 white), about 200 µmol/s |
| Automation | Digital timer, 16 hours of light a day |

<img src="images/lighting-simulation.png" width="450" alt="Lighting simulation over the plant area">

## FEA and redesign

I tested the LED cover under a single 10 N load and four 5 N loads, using a 1 mm mesh. Stress built up where the support rod meets the cover. I added ribs to the cover and a lofted joint at the top of the rod, then ran the same cases again.

| Load case | Stress before | Stress after | Deflection before | Deflection after |
| --- | --- | --- | --- | --- |
| 1 x 10 N | 14.99 MPa | 2.44 MPa | 0.0545 mm | 0.0441 mm |
| 4 x 5 N | 29.97 MPa | 4.87 MPa | 0.1091 mm | 0.0883 mm |

**Result:** peak stress down 84% and deflection down 19% in both cases.

| Before (peak 14.99 MPa) | After (peak 2.44 MPa) |
| --- | --- |
| <img src="images/stress-before.png" width="400" alt="Stress before redesign"> | <img src="images/stress-after.png" width="400" alt="Stress after redesign"> |

| Ribs on the cover | Lofted joint |
| --- | --- |
| <img src="images/ribs-added.png" width="400" alt="Ribs added to LED cover"> | <img src="images/lofted-support-joint.png" width="400" alt="Lofted joint at support rod"> |

## What I would do next

- Run a mesh convergence study at the joint, because peak stress at a sharp corner depends on mesh size.
- Add a pump to circulate the nutrient solution.
- Add humidity and nutrient sensors.
