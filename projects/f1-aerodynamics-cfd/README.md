# F1 Car Aerodynamics (CFD)

Advanced Thermofluids module, University of Huddersfield, 2023. SolidWorks 2019, ANSYS Fluent 2022.

## Aim

Find which parts of the car cause the most drag, see how wind angle changes it, and reduce it.

## Setup

- 75 m/s inlet air with a moving road at the same speed
- k-omega SST turbulence model, 500 iterations
- Multizone mesh: 0.2 m outer box, 0.1 m inner box, 0.05 m on the car edges

## Results

| Part | Drag coefficient |
| --- | --- |
| Sidepods | 0.0330 |
| Rear wing | 0.0234 |
| Front wing | 0.0125 |
| Diffuser | 0.0107 |
| **Whole car** | **0.0794** |

Drag also rose with wind angle, from 0.0884 at 30° to 0.114 at 50°.

## Design change

I added two sections to the diffuser, giving four, and ran the simulation again. The overall drag coefficient fell from 0.0794 to 0.0574, a **27% reduction**. The rear wing saw the biggest drop.

## Limits

- The coefficients are low for an F1 car, probably because of the reference area setting. They are best used to compare the two designs.
- Maximum mesh skewness was high (0.99). Next time I would refine the mesh and run a mesh independence study.
