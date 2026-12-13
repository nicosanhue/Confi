# FM2 - Inviscid and Incompressible Flow (reference)

Course: S. Ji, *Fluid Mechanics: A Comprehensive Foundation*, Part Two (45 slides), https://divelab.github.io/fluid/ (BibTeX `ji2027fluid`). Follows Anderson and Cadou, *Fundamentals of Aerodynamics*, 7th ed.

**Citation rule.** "(p. N)" here = slide N of Part Two; cite as `[FM2 p.N]`. No algebraic or sign error was found in any equation of this part (pp. 5-42); the only issues are truncated sentences and loose wording. Tags (as defined in `SKILL.md`): untagged = checked against the slide text; [verified] = also re-derived or recomputed; [reconstructed] = garbled or wrong on the slide, standard / consistent form supplied; [slide-given] = quoted as printed, not independently checked.

**Self-test.** Questions with answers for this part are in `self-test.md` (section FM2).

**Use this file for:** Bernoulli (derivation, validity along vs across streamlines, rotational generalization grad B = rho V x omega); static, dynamic and stagnation pressure; quasi-1D duct flow, Venturi meter, low-speed wind tunnel and manometer; Pitot and Pitot-static probes, equivalent airspeed; pressure coefficient Cp; div V = 0; velocity potential, stream function, Laplace equation, superposition, boundary conditions and the potential-flow boundary-value problem.

**Scope note.** The slides stop at the formulation of potential flow: elementary flows (source, doublet, vortex), cylinder flow, Kutta-Joukowski, Kutta condition and thin-airfoil theory are NOT in these slides. If asked, answer from general knowledge and say so.

**Ten results to know cold**
1. p + rho V^2/2 = const along a streamline (steady, inviscid, incompressible, no body force) (p. 5).
2. grad B = rho V x omega, B = p + rho V^2/2: constant along streamlines; uniform if irrotational (p. 8).
3. p0 = p + q, q = rho V^2/2; V = sqrt(2(p0 - p)/rho) (pp. 9, 22).
4. dV/V = -dA/A and dp = rho V^2 dA/A (incompressible duct) (p. 13).
5. Venturi Q = A2 sqrt(2(p1 - p2)/(rho(1 - beta^2))), beta = A2/A1 (p. 15).
6. Ve = V sqrt(rho/rho_SL) (p. 24).
7. Cp = (p - p_inf)/q_inf (any flow); Cp = 1 - (V/V_inf)^2 (incompressible, irrotational); Cp,stag = 1 (pp. 27-29).
8. div V = 0 from D rho/Dt = 0 (p. 32).
9. u = dphi/dx = dpsi/dy, v = dphi/dy = -dpsi/dx; omega_z = -lap psi (pp. 37-38).
10. BVP: lap phi = 0, dphi/dn = 0 on body, grad phi -> V_inf; then p from Bernoulli (p. 42).

## 1. Map of the part

| Pages | Section | Content |
|---|---|---|
| 1-4 | Front matter | Title, purpose/audience (p. 2), AI-use statement (p. 3), outline (p. 4) |
| 5-10 | 1. Bernoulli's equation | Statement (5), derivation from Euler (6), pressure gradients (7), Bernoulli function and vorticity (8), static/dynamic/stagnation pressure (9), applicability (10) |
| 12-19 | 2. Incompressible flow in a duct | Quasi-1D continuity (12), area-velocity-pressure relations (13), Venturi (14-15), wind tunnel (16-19) |
| 21-25 | 3. Pitot tube | Static vs stagnation pressure (21), Pitot tube (22), dynamic pressure and Pitot-static probe (23), true vs equivalent airspeed (24), limitations (25) |
| 27-30 | 4. Pressure coefficient | Definition (27), Cp vs velocity (28), stagnation Cp (29), similarity and limits (30) |
| 32-33 | 5. Condition on velocity for incompressible flow | div V = 0 (32), its meaning (33) |
| 35-42 | 6. Laplace's equation / potential flow | Governing eq (35), coordinate forms (36), stream function (37), phi vs psi (38), superposition (39), far-field BC (40), wall BC (41), full BVP (42) |
| 43-46 | References / acknowledgments / closing | Anderson and Cadou, Fundamentals of Aerodynamics, 7th ed., 2024 (43); funding (44); feedback URL (45) |

Outline slides (identical, six items) at pp. 4, 11, 20, 26, 31, 34.

Dependencies:
- Sec. 1 (Bernoulli) is the engine for Secs. 2, 3, 4 and for the pressure recovery step in Sec. 6 (p. 42, p. 10).
- Sec. 2 combines Sec. 1 with mass conservation (p. 12-13). Sec. 5 gives the differential (local) form of the same mass conservation (div V = 0), which Sec. 6 needs.
- Sec. 3 uses only p + 1/2 rho V^2 = p0 (pp. 9, 21).
- Sec. 4 uses Sec. 1 (and the stagnation result of Sec. 3).
- Sec. 6 = Sec. 5 (div V = 0) + irrotationality (the condition under which Sec. 1's constant is global, p. 8) -> Laplace. Then Bernoulli returns pressure (p. 10, p. 42). Logical order of a full solution: Sec. 5 -> Sec. 6 (find V) -> Sec. 1/4 (find p, Cp) -> Sec. 3 (how to measure it).

## 2. Core concepts and definitions

- Streamline coordinate s, tangent t = V/V (p. 6).
- Inviscid, incompressible, steady, no body forces: assumptions of classical Bernoulli (p. 5).
- Static pressure p: local thermodynamic pressure, associated with random molecular motion relative to local fluid velocity; what an observer moving with the fluid feels; measured by a flush static tap (p. 21).
- Dynamic pressure q = 1/2 rho V^2: kinetic energy per unit volume; the definition holds for any flow (p. 23, p. 9).
- Stagnation (total) pressure p0 = p + q: pressure attained when the fluid is brought to rest (slides say "isentropically", pp. 9, 21); at a stagnation point V = 0 so p = p0.
- Bernoulli function B = p + 1/2 rho V^2 (p. 8).
- Vorticity omega = curl V (p. 8). Irrotational: omega = 0.
- Quasi-one-dimensional flow: properties uniform over each cross section, A(x), V(x), p(x), rho(x) (p. 12).
- Mass flow rate mdot = rho A V; volumetric flow rate Q = A V (pp. 12-13).
- Venturi: converging section, minimum-area throat, diverging section (p. 14).
- Wind-tunnel stations: 1 settling chamber, 2 test section, 3 diffuser exit; components: settling chamber, converging nozzle, test section, diffuser, fan (p. 16).
- Pitot tube: forward-facing opening measuring p0; Pitot-static probe adds side openings measuring p (pp. 22-23).
- True airspeed V; equivalent airspeed Ve defined by 1/2 rho V^2 = 1/2 rho_SL Ve^2 (p. 24).
- Pressure coefficient Cp = (p - p_inf)/q_inf (p. 27).
- Incompressible flow: D rho/Dt = 0 (density constant following a fluid element), implying div V = 0 (p. 32). Not the same as "rho constant everywhere", though the slide moves between the two (p. 13 uses rho = constant).
- Divergence = fractional rate of volume change of a material element (p. 33).
- Velocity potential phi (V = grad phi), harmonic function = solution of Laplace's equation (p. 35); stream function psi (2D) (p. 37); equipotential lines (phi = const) and streamlines (psi = const) (p. 38).
- Flow tangency (impermeability) condition (p. 41); far-field/freestream condition (p. 40).

## 3. Key equations sheet (verified)

Each entry: equation, page, assumptions.

### Bernoulli and pressure
1. p + 1/2 rho V^2 = C along a streamline; p1 + 1/2 rho V1^2 = p2 + 1/2 rho V2^2 (p. 5). Assumptions: steady, inviscid, incompressible, no body forces.
2. Euler: rho DV/Dt = -grad p (p. 6). Steady: rho (V.grad)V = -grad p. Streamline projection: rho V dV/ds = -dp/ds, so dp = -rho V dV (p. 6). Assumptions: inviscid, no body forces; steady for the convective form.
3. dp/ds = -rho V dV/ds (p. 7); p2 - p1 = 1/2 rho (V1^2 - V2^2) (p. 7). Verified: algebraically identical to eq. 1 (this is correct; see register).
4. -grad p = rho a, [grad p] = N/m^3 (p. 7). Assumption: no body forces, inviscid.
5. B = p + 1/2 rho V^2; identity (V.grad)V = grad(V^2/2) - V x omega; grad B = rho V x omega (p. 8). V.grad B = 0, so B constant along streamlines even if rotational; if omega = 0, grad B = 0 (B uniform in a connected region). Assumptions: steady Euler, constant density, no body forces. Verified by substitution: rho[grad(V^2/2) - V x omega] = -grad p -> grad B = rho V x omega.
6. q = 1/2 rho V^2, p0 = p + q (p. 9); V = sqrt(2(p0 - p)/rho) (p. 9, p. 22, p. 25). Incompressible, steady, inviscid.
7. p(x) = p_inf + 1/2 rho (V_inf^2 - V^2(x)) (p. 10, p. 42). Requires the same Bernoulli constant at infinity and at x (irrotational flow, or x on a streamline coming from the freestream).

### Duct, Venturi, wind tunnel
8. mdot = rho A V = const; rho1 A1 V1 = rho2 A2 V2 (p. 12). Steady, quasi-1D, impermeable walls; valid compressible or incompressible.
9. A V = Q = const; dV/V = -dA/A (p. 13). Incompressible.
10. dp = rho V^2 dA/A (p. 13). Incompressible, steady, inviscid. Derivation check: dp = -rho V dV = -rho V (-V dA/A). Converging (dA<0): dV>0, dp<0; diverging: dV<0, dp>0.
11. Venturi: V2 = (A1/A2) V1; p1 - p2 = 1/2 rho V1^2 [(A1/A2)^2 - 1]; V1 = sqrt{2(p1-p2)/(rho[(A1/A2)^2 - 1])} (p. 14). Checked.
12. Venturi flow rate, beta = A2/A1: Q = A2 sqrt{2(p1-p2)/(rho(1 - beta^2))} (p. 15). Checked: p1-p2 = 1/2 rho V2^2 (1 - beta^2).
13. Wind tunnel: A1 V1 = A2 V2 = A3 V3; V2 = (A1/A2)V1, V3 = (A2/A3)V2; p1 + 1/2 rho V1^2 = p2 + 1/2 rho V2^2 = p3 + 1/2 rho V3^2 (p. 16). Ideal, along a streamline.
14. p1 - p2 = 1/2 rho (V2^2 - V1^2); V2 = sqrt{2(p1-p2)/(rho[1 - (A2/A1)^2])} (p. 17). For A1/A2 >> 1: V1 << V2, p1 - p2 ~ 1/2 rho V2^2.
15. U-tube manometer: p1 - p2 = (rho_m - rho) g Delta h ~ rho_m g Delta h if rho_m >> rho (p. 18); V2 ~ sqrt{2 rho_m g Dh/(rho[1-(A2/A1)^2])}; large contraction: V2 ~ sqrt{2 rho_m g Dh/rho} (p. 18). Delta h is not defined on the slide (it is the liquid-level difference).
16. Ideal tunnel: p0 = p + 1/2 rho V^2 = const; A1 = A3 => V1 = V3 => p1 = p3 (p. 19). Real: p0,3 < p0,1 hence p3 < p1 (for V1 = V3) (p. 19).

### Pitot / airspeed
17. p + 1/2 rho V^2 = p0; V = sqrt{2(p0-p)/rho} (pp. 21-22). Incompressible, steady, inviscid, along stagnation streamline.
18. q = p0 - p (incompressible only); p0 = p + q (p. 23).
19. Ve = V sqrt(rho/rho_SL) (p. 24), from 1/2 rho V^2 = 1/2 rho_SL Ve^2. Checked.

### Cp
20. Cp = (p - p_inf)/q_inf, q_inf = 1/2 rho_inf V_inf^2; p = p_inf + q_inf Cp (p. 27). General (any flow).
21. Cp = 1 - (V/V_inf)^2; V/V_inf = sqrt(1 - Cp) (p. 28). Steady, inviscid, incompressible, irrotational (Bernoulli constant same as freestream). Checked.
22. Cp,stag = (p0 - p_inf)/q_inf = 1 (incompressible); Cp <= 1; Cp < 0 iff V > V_inf (p. 29).
23. Cp = f(geometry, position, alpha, M_inf, Re_inf) (p. 30); p - p_inf = Cp 1/2 rho_inf V_inf^2; V = V_inf sqrt(1 - Cp) (p. 30).

### Kinematics and potential flow
24. D rho/Dt + rho div V = 0 -> div V = 0 for D rho/Dt = 0; du/dx + dv/dy + dw/dz = 0 (p. 32).
25. div V = (1/dV) D(dV)/Dt (p. 33). Note the slide uses "delta V" (volume) with the same letter V as velocity; read as the element volume.
26. curl V = 0, V = grad phi, div grad phi = 0 -> nabla^2 phi = 0 (p. 35).
27. Laplace in Cartesian, cylindrical (1/r) d/dr (r dphi/dr) + (1/r^2) d^2phi/dtheta^2 + d^2phi/dz^2 = 0, spherical (1/r^2) d/dr(r^2 dphi/dr) + (1/(r^2 sin theta)) d/dtheta (sin theta dphi/dtheta) + (1/(r^2 sin^2 theta)) d^2phi/dvarphi^2 = 0 (p. 36). Checked: the slide text is fully legible and correct (see register; no reconstruction required). In spherical coordinates the azimuth is written phi-like (varphi) while the potential is varphi-like phi; the symbols are almost identical on the slide.
28. Stream function: u = dpsi/dy, v = -dpsi/dx; continuity automatic; omega_z = dv/dx - du/dy = -(d^2psi/dx^2 + d^2psi/dy^2); irrotational -> nabla^2 psi = 0 (p. 37). Checked.
29. Cauchy-Riemann pair: u = dphi/dx = dpsi/dy, v = dphi/dy = -dpsi/dx (p. 38). Orthogonality check [standard]: grad phi . grad psi = phi_x psi_x + phi_y psi_y = -phi_x phi_y + phi_y phi_x = 0.
30. Superposition: phi = sum a_i phi_i, V = sum a_i grad phi_i (p. 39).
31. Far field: V -> V_inf e_x; dphi/dx -> V_inf, dphi/dy -> 0; dpsi/dy -> V_inf, dpsi/dx -> 0 (p. 40).
32. Tangency: V.n = 0, dphi/dn = 0; 2D psi_surface = const, dpsi/ds = 0; v = u dy_b/dx for y_b = f(x) (p. 41). Checked: slope of surface y_b' = v/u.
33. BVP (p. 42): nabla^2 phi = 0 in fluid; dphi/dn = 0 on body; grad phi -> V_inf at infinity; V = grad phi; p = p_inf + 1/2 rho (V_inf^2 - V^2).

## 4. Derivation logic

**D1. Bernoulli from Euler (pp. 6-8).**
Euler (momentum, no viscosity/body force) -> steady removes d/dt -> take the component along t = V/V (since (V.grad)V = V dV_vec/ds and t . dt/ds = 0, only the speed change survives: V dV/ds) -> dp = -rho V dV -> if rho constant, V dV = d(V^2/2), so d(p + 1/2 rho V^2) = 0. Insight: pressure force per volume accelerates the fluid along the path; Bernoulli is the integrated work-energy statement. Rotational generalization (p. 8): use (V.grad)V = grad(V^2/2) - V x omega; since V x omega is perpendicular to V, B changes only across streamlines (the term rho V x omega is the force mismatch across streamlines). Irrotational => B uniform. The slide stresses that vorticity decides whether the constant varies across streamlines.

**D2. Area-velocity-pressure in a duct (p. 13).**
Continuity A V = const -> differentiate -> dV/V = -dA/A. Bernoulli -> dp = -rho V dV. Eliminate dV: dp = rho V^2 dA/A. Insight: area change forces velocity change (kinematic), and a pressure gradient is then required dynamically; contraction = favorable (falling) pressure gradient, expansion = adverse (rising) gradient.

**D3. Venturi (pp. 14-15).**
Continuity gives V2 = (A1/A2)V1; substitute in Bernoulli: p1 - p2 = 1/2 rho (V2^2 - V1^2) = 1/2 rho V1^2 [(A1/A2)^2 - 1]; invert for V1 or Q. Insight: a measured pressure difference is a flow meter; throat = max V, min p; the diffuser recovers pressure in ideal flow but only partially in real flow (p. 15; sentence truncated).

**D4. Wind tunnel (pp. 16-19).**
Same Venturi algebra with roles: p1 - p2 = 1/2 rho V2^2 [1 - (A2/A1)^2] -> large contraction => p1 - p2 ~ q_test. Manometer converts to height. Ideal tunnel would need no fan (p1 = p3 when A1 = A3); real loss in p0 (friction, separation, model drag) is what the fan supplies; the diffuser lowers V before the fan/exhaust so the dynamic pressure is partly recovered and fan power reduced.

**D5. Pitot (pp. 21-25).**
Freestream -> stagnation streamline -> decelerate to V = 0 where p = p0. Bernoulli gives q = p0 - p. A second, flush static tap gives p. Invert for V. Equivalent airspeed rescales q by density.

**D6. Cp (pp. 27-30).**
Define Cp as p - p_inf in units of q_inf. Insert Bernoulli with the freestream constant: p - p_inf = 1/2 rho (V_inf^2 - V^2) -> Cp = 1 - (V/V_inf)^2. Stagnation: V = 0 -> Cp = 1; upper bound is 1 because V^2 >= 0; no lower bound. Insight: Cp is a geometry-only function in the ideal limit, so one computation scales to all V_inf, rho_inf; yet V = V_inf sqrt(1-Cp) shows where incompressible assumption will fail (large negative Cp).

**D7. div V = 0 (pp. 32-33).**
Continuity in conservation form -> expand divergence of (rho V) -> recognize substantial derivative -> set D rho/Dt = 0. Physical content: divergence equals fractional volume growth rate; so zero divergence = volume-preserving deformation (not uniform flow).

**D8. Laplace (pp. 35-39).**
curl V = 0 => V = grad phi (path-independent line integral) => substitute into div V = 0 => nabla^2 phi = 0. In 2D, div V = 0 allows psi, and irrotationality gives nabla^2 psi = 0. phi and psi are conjugates (Cauchy-Riemann). Linear => superposition.

**D9. Potential-flow problem (pp. 40-42).**
PDE + (i) wall: normal velocity zero (the body surface is a streamline), tangential slip allowed; (ii) far field: freestream. Solve for phi -> V -> Bernoulli -> p and Cp. Key insight (p. 10, p. 42): kinematics (a linear scalar problem) decouples from dynamics (pressure by algebraic Bernoulli).

## 5. Dimensionless groups, regimes, scaling, constants

- Pressure coefficient Cp (p. 27). Values: stagnation 1 (p. 29); freestream-speed point 0; bounded above by 1 (incompressible, p. 29); unbounded below.
- Contraction ratio A1/A2 and beta = A2/A1 (pp. 15, 17): large contraction => V1 << V2, p1 - p2 ~ 1/2 rho V2^2.
- Mach number M_inf and Reynolds number Re_inf appear only in the general form of Cp (p. 30); no values or thresholds are given on the slides. For ideal incompressible flow, Cp is independent of V_inf and rho_inf.
- Density ratio rho/rho_SL in Ve (p. 24). rho_SL value not stated in the slides.
- Scaling: pressure differences scale as q = 1/2 rho V^2 (pp. 17, 24, 30); V ~ sqrt(Delta p / rho) (pp. 9, 22).
- No numerical constants (g, rho, etc.) are given anywhere in this part; no numerical worked examples exist.
- Regime of validity: no numerical Mach limit is stated; the slides only say compressibility matters when local V is high (p. 30) and p0 - p != 1/2 rho V^2 in compressible flow (p. 25). Compressible Cp,stag > 1 (p. 29).

## 6. Pitfalls and subtle points emphasized by the slides

1. Bernoulli's constant: along a streamline only (rotational), global only if irrotational (pp. 8, 10).
2. Pressure gradient causes acceleration; Bernoulli only quantifies the exchange; do not read Bernoulli as "causing" pressure (p. 7).
3. q = 1/2 rho V^2 is always the definition; q = p0 - p is only incompressible (p. 23, p. 25).
4. Pitot velocity formula is incompressible; compressible needs different treatment (p. 25). Alignment, flush taps, probe disturbance (p. 25).
5. Ideal tunnel would have p1 = p3 for A1 = A3; real tunnel loses total pressure, fan makes up the loss (p. 19).
6. Cp definition is general; the Cp = 1 - (V/V_inf)^2 relation is incompressible/irrotational only (pp. 27-28). Cp <= 1 holds only in ideal incompressible flow connected to the freestream; in compressible flow Cp,stag > 1 (p. 29).
7. Small M_inf does not guarantee incompressibility where Cp is strongly negative (p. 30).
8. Zero divergence does not mean zero velocity gradients (p. 33).
9. Laplace's equation alone is not enough; boundary conditions needed (p. 40). Tangential slip is allowed at an inviscid wall (p. 41).
10. Superposition: result must still meet the boundary conditions (p. 39).
11. psi and phi satisfy Laplace's equation only for irrotational flow (psi needs omega_z = 0, p. 37); psi alone satisfies continuity identically, phi alone irrotationality (p. 38).
12. Notation clash: the slide uses V for velocity magnitude/vector and dV (delta V) for volume (p. 33); in spherical coordinates varphi for azimuth vs phi for potential (p. 36); Delta h undefined (p. 18).
13. [standard, not on slides] The existence of a single-valued phi from curl V = 0 assumes a simply connected region; around a 2D body with circulation phi is multivalued, and Cp/Bernoulli results need the circulation fixed (e.g. Kutta condition). The slides state "Cp depends only on geometry, orientation, position" without this caveat.
14. [standard, not on slides] With conservative body forces, Bernoulli gains a potential term (e.g. + rho g z); p. 10 only says "potential-energy contributions".

## 7. Source issues (pointer)

The full register for this part (errors, notation clashes, extraction artifacts, items checked and fine) is in `source-issues.md`, section FM2. Row labels such as S2 or #7 in this file refer to that section.

**Known slide errors you must not repeat:** no algebraic or sign errors; four sentences are cut off by the slide layout (pp. 9, 14, 15, 28). Cp depends only on geometry and position only for ideal potential flow without circulation, and V = grad phi needs a simply connected domain (caveats not on the slides).
