# Method guides (teach the method; the user builds and interprets their own model)

## 1. Indentation / hardness (e.g. heterogeneous metal-matrix composite)

- Geometry: 2D axisymmetric (CAX4R) if indenter is spherical/conical and material response is
  axisymmetric; a heterogeneous microstructure (particles/fibres) is generally **not** axisymmetric
  — discuss the idealisation (e.g. particle on axis, or 3D/RVE) and its limitation.
- Indenter: analytical rigid (cone/sphere); Berkovich equivalent cone half-angle 70.3°.
- Domain ≥ 10–20× contact radius/depth to avoid boundary effects; fine mesh under the indenter
  (≥10–20 elements across contact radius), coarse far field.
- Displacement-controlled loading and unloading; output reaction force at the indenter RP.
- Post-process: load–depth (P–h) curve; Oliver–Pharr: S = dP/dh at unloading start,
  h_c = h_max − ε P_max/S (ε = 0.75 for Berkovich/paraboloid), H = P_max/A(h_c), reduced modulus
  E_r = (√π/2) S/√A. Check sensitivity to friction (μ = 0–0.2) and mesh.
- Pile-up/sink-in affects contact area — compare FE true contact area vs Oliver–Pharr estimate.

## 2. Fracture and SENB (single-edge notched bend)

- Standards: ASTM E399 (K_IC, linear elastic), ASTM E1820 (J, CTOD for elastic–plastic). Check
  validity criteria (specimen size, crack length a/W ≈ 0.45–0.55 for E399).
- 2D plane strain (CPE8R/CPE4R) or 3D; symmetric half model with symmetry BC on the uncracked
  ligament only.
- **Stationary crack (J/K)**: seam crack; focused (spider-web) mesh at the tip; for LEFM use
  collapsed quadratic elements with mid-side nodes at ¼ (1/√r singularity); for plasticity use
  collapsed nodes with duplicate nodes (1/r). Request contour integrals (≥5 contours; first
  contour usually inaccurate; check path independence).
- Compare with handbook K for SENB: K = (P S / (B W^1.5)) · f(a/W) (ASTM E399 equation).
- **Crack growth**: XFEM (mesh-independent path; Standard), cohesive zone elements/surfaces
  (known path; traction–separation: stiffness, strength, fracture energy; mode mixity BK law),
  VCCT. Calibrate parameters; check mesh sensitivity of cohesive length (≥3–5 elements in
  cohesive zone).

## 3. Composite laminates

- Shells (S4R with composite layup) or continuum shells (SC8R) or solids per ply for through-
  thickness stresses/delamination; define plies (material, thickness, orientation) and the
  layup orientation system carefully — plot ply orientations to check.
- Intralaminar damage: **Hashin** initiation (fibre/matrix tension/compression) with energy-based
  evolution (needs fracture energies) — available for plane-stress elements; viscous
  regularisation helps convergence but must be small and reported.
- Delamination: cohesive elements/surfaces between plies; mode I/II properties (G_IC, G_IIC,
  strengths); fine mesh along interface.
- Verify with classical lamination theory (ABD matrix) for stiffness.

## 4. RVE homogenisation with periodic boundary conditions

- Build a representative volume (fibres/particles at correct volume fraction); periodic mesh
  (matching nodes on opposite faces).
- Apply PBCs via equations (*EQUATION) linking node pairs: u(x+L) − u(x) = ε̄·L through
  reference/dummy nodes; or use plugins (e.g. EasyPBC, Micromechanics plugin).
- Apply 6 independent strain states; compute averaged stress (volume-weighted) to get the effective
  stiffness matrix; check symmetry and compare with rule of mixtures/Halpin–Tsai bounds.
- RVE size study: increase size until properties stabilise.

## 5. Friction stir welding (FSW)

- Heat sources: friction at tool–workpiece interface + plastic dissipation. Approaches:
  (a) thermal-only with an analytical moving heat source (fast, for temperature fields and
  residual stresses), (b) coupled thermo-mechanical Lagrangian with ALE adaptive meshing,
  (c) **CEL** (Coupled Eulerian–Lagrangian) in Explicit for material flow and defect prediction.
- Material: temperature- and rate-dependent flow stress (Johnson–Cook), thermal properties vs
  temperature, inelastic heat fraction (~0.9). Friction: Coulomb with temperature dependence or
  sticking/sliding fraction.
- Mass/time scaling is common in CEL — justify and check energies; validate against
  thermocouple data and macrographs.
- Hybrid metal–nonmetal (e.g. metal–polymer) joints: polymer properties change sharply with
  temperature; interface bonding/mechanical interlocking modelling is an open research area —
  keep claims modest.
