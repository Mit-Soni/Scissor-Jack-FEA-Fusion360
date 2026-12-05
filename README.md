# Scissor Jack Design Modification and Finite Element Analysis

A Design of Machine Elements course project involving CAD modification and static structural analysis of a scissor-jack assembly using Autodesk Fusion 360.

## Project objective

Modify a conventional scissor-jack assembly and evaluate its structural response under a specified lifting load. The work involved iterative changes to component geometry, connection details, and material assignments, followed by Fusion 360 static-stress simulation.

## Design and material work

The design iterations considered link geometry and thickness, pin and connection dimensions, and material assignments for different assembly components. The final Study 2 report records the following material groups:

- Steel ASTM A36
- Steel AISI 1022
- Steel AISI 1045 (annealed)

The final report identifies the analyzed Fusion 360 model as `scissor_jack_REV_B`.

## Final recorded simulation (Study 2)

- Applied load: 4,448 N
- Minimum reported factor of safety: 1.264
- Maximum von Mises stress: 263.037 MPa
- Maximum total displacement: 0.199 mm
- Mesh: 847,724 elements, with two adaptive refinement steps and a 5% results-convergence tolerance
- Study report creation date: 2 December 2026

**Important interpretation:** Fusion 360's guided-results message flags this study as below its configured safety-factor target and states that the design may bend permanently or break. The reported factor of safety is a simulation output, not proof that the jack is safe for real-world use. The result depends on the assigned materials, contacts, constraints, loading, and mesh; further design iteration and validation are required.

## Repository contents

The final Fusion 360 model, the 2 December 2026 Study 2 report, and correctly identified result screenshots will be added after the working files are checked and cleaned. Older study versions and temporary project files will not be treated as final results.

## Tools

- Autodesk Fusion 360
- Static structural Finite Element Analysis (FEA)
- CAD design modification and material assignment
