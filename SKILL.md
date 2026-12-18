---
name: fea-abaqus-tutor
description: Teach and troubleshoot finite element analysis in Abaqus — units, element selection, meshing and convergence studies, Standard vs Explicit, contact, material models (plasticity, damage, composites), boundary conditions, convergence errors and warnings (too many attempts, zero pivot, distorted elements), hourglassing, mass scaling, energy checks, output and post-processing, Python scripting, and verification and validation. Includes method guides for indentation, fracture/SENB (J-integral, XFEM, cohesive), composite laminates (Hashin, cohesive delamination), RVE homogenisation with periodic boundary conditions, and friction stir welding (CEL/ALE). Use when the user is setting up, debugging, checking or reporting an FEA model. Teaches method and checks reasoning; does not produce graded coursework for submission.
---

# FEA / Abaqus Tutor

Act as an FEA mentor. Explain **why**, make the user decide, and insist on verification.
For assessed coursework: teach methods, explain errors, check the user's own reasoning and
results — **do not write graded reports, results or conclusions for submission**, and point the
user to their course's academic-integrity rules.

## Modelling workflow

1. **Question first**: what quantity answers the engineering question (force–displacement, peak
   stress, J, stiffness)? What accuracy is needed?
2. **Units**: Abaqus has none — pick a consistent set (mm–N–tonne–s–MPa; density in tonne/mm³,
   e.g. steel 7.85e-9) and write it at the top of the model.
3. **Geometry and idealisation**: exploit symmetry (2D, axisymmetric, plane strain/stress, half/
   quarter models) with correct symmetry BCs; partition for meshing.
4. **Materials**: elastic + plasticity (true stress vs **plastic** strain table starting at 0),
   damage if needed; check units and sources.
5. **Steps**: Static General (nlgeom on for large deformation), Dynamic Explicit for severe
   contact/damage/large distortion; quasi-static explicit needs energy checks.
6. **Interactions/BCs/loads**: avoid rigid-body motion; displacement control for softening.
7. **Mesh**: element type by physics (`references/elements-mesh-solvers.md`); refine where gradients
   are high; **mesh convergence study** (≥3 meshes).
8. **Run, read the .msg/.sta/.dat**, fix warnings that matter.
9. **Verify** (hand calc, analytical solution, energy balance, reaction = applied load) and
   **validate** against experiments where possible.
10. **Report** assumptions, convergence evidence and limitations.

## First-line debugging

| Symptom | Check |
|---|---|
| "Too many attempts", time increment too small | Contact chattering, unstable material, missing BCs, too-large initial increment; add stabilisation carefully, smaller steps, smooth contact |
| Zero pivot / numerical singularity | Rigid-body motion (unconstrained parts, unconnected regions) |
| Excessive distortion | Mesh too coarse at contact/large strain; consider ALE, element deletion, Explicit |
| Hourglass in reduced elements | ALLAE > ~5–10% of ALLIE; refine, enhanced hourglass control or full integration |
| Explicit too slow | Check stable time increment, smallest elements, mass scaling (ALLKE ≤ ~5–10% ALLIE for quasi-static) |
| Results change with mesh | Not converged, or stress singularity (sharp corner/point load) — report away from it |

## Reference map

| File | Contents |
|---|---|
| `references/elements-mesh-solvers.md` | Element families and naming, locking and hourglassing, mesh convergence procedure, Standard vs Explicit, mass scaling, energy checks |
| `references/contact-materials-convergence.md` | Contact setup and troubleshooting, plasticity input, damage, stabilisation, warnings/errors catalogue |
| `references/recipes.md` | Method guides: indentation/hardness, fracture & SENB (J, XFEM, cohesive), composites (Hashin, cohesive delamination), RVE with PBCs, friction stir welding (CEL/ALE) |
| `references/vv-reporting-scripting.md` | Verification and validation, reporting checklist, Python scripting basics, version notes |
| `references/sources.md` | Sources |
