# Railway Bracing Element (FEA)

University of Huddersfield, 2023. Abaqus.

<img src="images/assembly.png" width="300" alt="Section through the tube and fitting">

## Aim

Find the inner radius and crimping pressure that give a crimped tube and fitting joint the most strength for the least material, without the parts failing.

## Method

1. Apply crimping pressure to the tube.
2. Remove the pressure.
3. Pull the joint apart and record the reaction force.

| | Tube | Fitting |
| --- | --- | --- |
| Young's modulus | 69 GPa | 200 GPa |
| Yield strength | 74 MPa | 138 MPa |
| Behaviour after yield | Work hardening | Perfect plasticity |
| Mesh size | 1 mm | 3 mm |

## Results

Pull-out force in newtons. A larger inner radius means a lighter fitting.

| Inner radius | 16 MPa | 17 MPa | 18 MPa | 20.5 MPa | 30 MPa |
| --- | --- | --- | --- | --- | --- |
| 10 mm | 2195 | 2887 | 3641 | 5894 | 13257 |
| 11.5 mm | 2185 | 2879 | 3639 | 5895 | 13263 |
| 13 mm | 2200 | 2885 | 3633 | 5792 | **13237** |
| 15 mm | 2193 | 2886 | 3638 | Failed | Failed |

**Selected design:** 13 mm radius at 30 MPa. It holds about 13.2 kN, almost the same as the heavier 10 mm version. At 15 mm the fitting reaches its 138 MPa yield strength.

| 13 mm, 30 MPa (selected) | 15 mm, 30 MPa (failed) |
| --- | --- |
| <img src="images/stress-radius-13.png" width="200" alt="Stress at 13 mm radius"> | <img src="images/stress-radius-15.png" width="230" alt="Stress at 15 mm radius"> |

<img src="images/pareto-plot.png" width="520" alt="Pareto plot of radius against reaction force">

## Limits

- Contact was modelled as frictionless because no friction data was available.
- Across seven mesh sizes, peak stress changed by under 2%, but pull-out force varied by up to 10%. I would refine the mesh further before relying on the exact force.
