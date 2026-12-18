# Contact, materials and convergence

## Contact setup

- General contact (easy, robust, esp. Explicit) vs contact pairs (control). Surface-to-surface
  discretisation; finer, stiffer surface as master/main; avoid initial overclosures (adjust or
  use interference fit deliberately).
- Normal behaviour: "hard" contact; penalty (default in many cases) vs augmented Lagrange;
  softened contact for numerical help.
- Tangential: frictionless, penalty friction μ; rough for no slip.
- Rigid indenters: analytical rigid or discrete rigid surfaces with reference point; drive with
  displacement; output RF at reference point.
- Troubleshooting: chattering (change in contact status every iteration) → refine contact mesh,
  smooth surfaces, small initial increment, contact stabilisation with small damping (check
  ALLSD), adjust penalty stiffness.

## Materials

- **Elastic**: E, ν (units!). Orthotropic via engineering constants (E1,E2,E3,ν12,ν13,ν23,G12,G13,
  G23) with a local material orientation.
- **Plasticity**: input **true stress vs true plastic strain**, first row plastic strain = 0 at
  yield. Convert engineering data: σ_true = σ_eng(1+ε_eng), ε_true = ln(1+ε_eng),
  ε_pl = ε_true − σ_true/E (valid until necking). Hardening: isotropic/kinematic/combined.
- **Ductile damage**: damage initiation (fracture strain vs triaxiality) + evolution (displacement
  or energy) — mesh-dependent; regularise with characteristic length.
- **Rate dependence**: Johnson–Cook (Explicit), check strain-rate units.
- **Temperature-dependent data** needed for thermal–mechanical problems (e.g. welding).

## Convergence aids (Standard)

Initial increment small (e.g. 0.01 of step), max increments raised, nlgeom on for large rotations,
automatic stabilisation (report dissipated energy ALLSD ≪ ALLIE), line search, unsymmetric solver
for friction-dominated problems, displacement control instead of force for unstable responses,
Riks for snap-through/buckling.

## Message catalogue

| Message | Usual meaning |
|---|---|
| "Zero pivot" / "numerical singularity" | Unconstrained DOF, rigid-body mode |
| "Too many attempts made for this increment" | Nonlinearity not converging: contact, material, step size |
| "Excessively distorted elements" | Mesh too coarse or large deformation — refine, ALE, Explicit |
| "Negative eigenvalues" | Instability/buckling, softening, contact — may be physical |
| "Overclosure" warnings | Initial interference between contact surfaces |
| Large residual force / displacement correction | Rapid changes; reduce increment |
