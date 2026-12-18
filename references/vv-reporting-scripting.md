# Verification, validation, reporting, scripting

## Verification (solving the equations right)

Hand calculations for simple cases (beam, plate, Hertz contact), patch tests, reaction force =
applied load, symmetry checks, mesh convergence, energy balance, compare with an analytical
solution (e.g. Lamé, Kirsch hole, Hertz), unit checks.

## Validation (solving the right equations)

Compare to experiments (force–displacement, strain gauges, DIC, thermocouples) with uncertainty;
calibrate on one data set and validate on a different one; sensitivity analysis on uncertain
inputs (friction, material curves). References: ASME V&V 10 (solid mechanics), NAFEMS guidance.

## Reporting checklist

Objective · geometry and idealisation (with justification) · units · material data and sources ·
element types · mesh with convergence evidence · BCs/loads/steps · contact · solver settings
(stabilisation, mass scaling with % mass added) · verification checks · results with the quantity
of interest · comparison with theory/experiment · limitations · references. Plots with units and
labelled axes; contour plots with legend limits stated; avoid reporting singular peak stresses.

## Python scripting (Abaqus Scripting Interface)

- Every GUI action writes Python to `abaqus.rpy` — use it as a starting point; tidy into functions.
- Run: `abaqus cae noGUI=script.py` (build/solve), `abaqus python post.py` (post-process odb).
- Post-processing pattern:
```python
from odbAccess import openOdb
odb = openOdb('Job-1.odb')
step = odb.steps['Load']
rp = odb.rootAssembly.nodeSets['RP']          # set name in assembly
out = []
for fr in step.frames:
    rf = fr.fieldOutputs['RF'].getSubset(region=rp).values[0].data[1]
    u = fr.fieldOutputs['U'].getSubset(region=rp).values[0].data[1]
    out.append((u, rf))
odb.close()
```
- History output (e.g. ALLIE, ALLKE) via `step.historyRegions[...]`.
- Parametric studies: loop mesh size/material parameters, write CSV, plot outside Abaqus.

## Versions

Abaqus is released annually as SIMULIA Abaqus 202x with Feature Deliveries (FDs). Check the
installed version's documentation for keyword availability; university licences often lag.
