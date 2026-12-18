# Elements, meshing and solvers

## Element naming (Abaqus)

`C3D8R` = Continuum 3D 8-node Reduced integration; `C3D8I` incompatible modes; `C3D10` 10-node
quadratic tet; `C3D10M` modified tet (contact-friendly); `CPE4R` plane strain; `CPS4R` plane
stress; `CAX4R` axisymmetric; `S4R` shell; `SC8R` continuum shell; `COH2D4/COH3D8` cohesive;
suffix `H` hybrid (incompressible), `T` coupled temperature–displacement.

## Choosing elements

| Situation | Good choice | Avoid |
|---|---|---|
| Bending with coarse mesh | C3D8I / CPE4I, quadratic hex (C3D20R) | Linear full-integration (shear locking) |
| Large plastic strain, contact | Reduced linear hex (C3D8R/CAX4R) with hourglass control and fine mesh | Linear tets C3D4 |
| Complex geometry, must use tets | C3D10 / C3D10M | C3D4 (too stiff) |
| Nearly incompressible (rubber, plasticity) | Hybrid H or reduced integration | Full-integration linear |
| Thin structures | Shells S4R / continuum shells SC8R | Single solid element through thickness |
| Explicit | Linear elements (C3D8R, C3D10M) | Quadratic (except C3D10M) in Explicit |

## Locking and hourglassing

- **Shear locking**: fully integrated linear elements too stiff in bending → use I or quadratic.
- **Volumetric locking**: near-incompressible material → hybrid or reduced.
- **Hourglassing**: zero-energy modes in reduced elements → check artificial strain energy
  ALLAE vs internal ALLIE (keep ALLAE/ALLIE ≲ 5–10%), refine, ≥4 elements through thickness in
  bending, enhanced hourglass control.

## Mesh convergence procedure

1. Run ≥3 meshes with a constant refinement ratio (e.g. element size h, h/1.5, h/2.25).
2. Track the quantity of interest (not max stress at a singularity).
3. Plot vs element size/DOF; converged when change < your tolerance (e.g. <2–5%).
4. Optionally Richardson extrapolation and GCI (Roache) for an error estimate.
5. Report the table and chosen mesh.

## Abaqus/Standard vs Explicit

| Standard (implicit) | Explicit |
|---|---|
| Static/quasi-static, linear or moderately nonlinear | High-speed dynamics, severe contact, damage, large distortion |
| Unconditionally stable; Newton iterations; can fail to converge | Conditionally stable: Δt ≈ L_min/c_d; no convergence issues but many small increments |
| Cost grows with DOF² roughly | Cost ∝ DOF × number of increments |

**Quasi-static Explicit**: loading time ≫ lowest natural period; smooth-step amplitudes; check
kinetic energy ALLKE ≤ ~5–10% of ALLIE throughout and that results don't depend on loading rate.

**Mass scaling**: increases density (fixed or variable target Δt) to speed up — check ALLKE, mass
added (report %), and that dynamic effects stay negligible. Don't mass-scale rate-dependent
materials without thought; time scaling changes strain rate.

## Energy balance (Explicit)

ETOTAL should stay ~constant; check ALLIE, ALLKE, ALLAE, ALLFD (friction), ALLPD (plastic), ALLWK.
