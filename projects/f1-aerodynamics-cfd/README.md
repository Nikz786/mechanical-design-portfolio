# F1 Car Aerodynamics (CFD)

Advanced Thermofluids module, University of Huddersfield, 2023. SolidWorks 2019, ANSYS Fluent 2022.

<img src="images/f1-model.jpg" width="600" alt="SolidWorks model of the F1 car">

## Aim

Find which parts of the car cause the most drag, see how wind angle changes it, and reduce it.

## Setup

- 75 m/s inlet air with a moving road at the same speed
- k-omega SST turbulence model, 500 iterations
- Multizone mesh: 0.2 m outer box, 0.1 m inner box, 0.05 m on the car edges

<img src="images/mesh.jpg" width="600" alt="Mesh around the car">

## Results

<img src="images/pressure-original.jpg" width="600" alt="Pressure on the original car">

| Part | Original | Modified diffuser | Change |
| --- | --- | --- | --- |
| Sidepods | 0.0330 | 0.0250 | -24% |
| Rear wing | 0.0234 | 0.0129 | -45% |
| Front wing | 0.0125 | 0.0105 | -16% |
| Diffuser | 0.0107 | 0.0090 | -16% |
| **Whole car** | **0.0794** | **0.0574** | **-27%** |

These are drag coefficients with the wind directly against the car. On the original car, drag also rose with wind angle, from 0.0884 at 30° to 0.114 at 50°.

## Design change

I added two sections to the diffuser, giving four, and ran the simulation again. The overall drag coefficient fell from 0.0794 to 0.0574, a **27% reduction**. The rear wing saw the biggest drop.

| Original | Four-section diffuser |
| --- | --- |
| <img src="images/diffuser-original.jpg" width="400" alt="Original diffuser"> | <img src="images/diffuser-modified.jpg" width="400" alt="Modified diffuser"> |
| <img src="images/velocity-original.jpg" width="400" alt="Velocity, original car"> | <img src="images/velocity-modified.jpg" width="400" alt="Velocity, modified car"> |

The velocity plots use slightly different colour scales.

## Limits

- The coefficients are low for an F1 car, probably because of the reference area setting. They are best used to compare the two designs.
- Maximum mesh skewness was high (0.99). Next time I would refine the mesh and run a mesh independence study.
