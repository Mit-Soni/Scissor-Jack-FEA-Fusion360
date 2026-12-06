# Study 2: results and assumptions

This file records the inputs and results shown in the exported Fusion 360 Study 2 report.

## 1. Problem dimensions and load

The course problem specifies a static load of 1,000 lb (4,448 N), a link pin-to-pin length of 152.4 mm, a link angle of 30 degrees to the horizontal, and a top/base gear-pivot spacing of 50.8 mm.

These dimensions were used as assumptions in the model notes rather than taken directly from the problem statement:

- Link plates: 25 mm wide and 3 mm thick
- Pin diameter: 8 mm
- Top block length: 76.2 mm
- Base block length: 152.4 mm
- Screw nominal diameter: 10 mm

## 2. Materials in the final Fusion report

| Component group | Material | Young's modulus | Poisson's ratio | Yield strength |
|---|---|---:|---:|---:|
| Links and cap pieces | ASTM A36 steel | 199,959 MPa | 0.30 | 248.225 MPa |
| Base/top blocks, nut block, screw and trunnion | AISI 1022 steel | 205,000 MPa | 0.29 | 360 MPa |
| Pins | AISI 1045 225 ANLD (annealed) | 207,000 MPa | 0.33 | 516 MPa |

## 3. Study settings

- Study type: Static Stress
- Design: `scissor_jack_REV_B`
- Report date: 2 December 2026, 17:29:54
- Applied force: 4,448 N in the negative Y direction
- Constraint: Fixed1, with X, Y and Z translations fixed
- General contact tolerance: 0.05 mm
- Average element size: 3.00 mm
- Element order: Parabolic
- Adaptive mesh refinement: 2 steps
- Results-convergence tolerance setting: 5%
- Mesh: 1,347,436 nodes and 847,724 elements

The report includes bonded, sliding and separation contact definitions across the assembly. The results apply to this model position and these boundary conditions.

## 4. Results

| Result | Minimum | Maximum |
|---|---:|---:|
| Safety factor | 1.264 | 1.562 x 10^9 |
| von Mises stress | 2.305 x 10^-7 MPa | 263.037 MPa |
| First principal stress | -34.926 MPa | 226.803 MPa |
| Third principal stress | -156.337 MPa | 43.671 MPa |
| Total displacement | 0 mm | 0.199 mm |
| Contact pressure | 0 MPa | 224.168 MPa |
| Contact force | 0 N | 206.982 N |

The minimum factor of safety is 1.264. Fusion 360's Guided Results message says this is below the target set in the study and warns that the design may bend permanently or break under the current criteria. Further design changes and checks are needed.

## 5. Checks not completed

- The four-level mesh study mentioned in the working notes was not completed. The report shows two adaptive refinement steps and a 5% convergence-tolerance setting. This is not the same as a separate four-level study comparing the same stress value at each mesh size.
- The total reaction force was not independently checked against the 4,448 N applied load. The report lists minimum and maximum nodal reaction values, not the resultant force over the full support.
- The screw tension from the hand calculation was not matched to a Fusion result in the report.
- The jack was not physically tested.

## 6. Figures

The `figures/` folder contains the CAD views, applied-load and fixed-constraint views, safety-factor result, displacement result and third-principal-stress result. A screenshot that had been named as a von Mises plot actually showed the safety-factor legend, so it is not included as a von Mises figure. The maximum von Mises value above comes from the numerical Result Summary in the Fusion HTML report.
