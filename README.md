# Scissor Jack Design Modification and FEA

**Course:** ME3070A - Design of Machine Elements, Problem 3
**CAD and analysis:** Autodesk Fusion 360
**Final study:** Static Stress, Study 2, 2 December 2026

This was a course project on modifying a scissor-jack design and checking it with Fusion 360 static structural analysis. The repository contains the Fusion files, the exported Study 2 report and selected screenshots.

## Design changes

Across the design iterations, I changed the link geometry, plate arrangement, pins and connection details. I also assigned materials to different component groups and reran the analysis.

## Final Study 2 results

| Quantity | Result |
|---|---:|
| Applied load | 4,448 N downward |
| Minimum factor of safety | 1.264 |
| Maximum von Mises stress | 263.037 MPa |
| Maximum displacement | 0.199 mm |
| Maximum contact pressure | 224.168 MPa |
| Mesh elements | 847,724 |

Fusion 360 flags the minimum factor of safety as below the target set for the study. Its Guided Results message warns that the design may bend permanently or break under the current analysis criteria. This design needs more work; the result should not be treated as proof that the jack is safe to use.

## Materials in the final study

| Component group | Material | Yield strength in Fusion report |
|---|---|---:|
| Links and cap pieces | ASTM A36 steel | 248.225 MPa |
| Base/top blocks, nut block, screw and trunnion | AISI 1022 steel | 360 MPa |
| Pins | AISI 1045 225 ANLD (annealed) | 516 MPa |

## Files

- `model/scissor_jack_REV_B.f3d` is the Fusion design file.
- `model/scissor_jack_REV_B.f3z` is the Fusion archive.
- `reports/Fusion_Study_2_2026-12-02.html` is the exported Study 2 report.
- `figures/` contains CAD views and selected result screenshots.
- `RESULTS_AND_ASSUMPTIONS.md` lists the dimensions, material data, study settings and limitations.

Open the `.f3d` or `.f3z` file in Fusion 360. The HTML report can be opened in a browser.

## Limitations

The final study used a 3.0 mm average element size, parabolic elements, two adaptive refinement steps and a 5% convergence-tolerance setting. A separate four-level mesh-convergence study was not completed. The total reaction force was also not independently checked against the 4,448 N applied load. No physical jack was built and tested as part of the evidence in this repository.

This is an academic CAD and FEA project, not a certified or manufacturing-ready lifting device.
