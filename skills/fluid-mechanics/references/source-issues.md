# Source-issue register (all parts)

Consolidated list of suspected errors, typos, inconsistencies and notation clashes in the slides of S. Ji, *Fluid Mechanics: A Comprehensive Foundation* (`ji2027fluid`), found while verifying the study guides against the slide text (and, where possible, by re-derivation or numerical recomputation). Within each part section below, "p. N" means slide N of that part (cite as `[FMx p.N]`). "Confidence" is the verifier's confidence in the diagnosis, not in the slide.

How to use it: before quoting an equation from a listed page, give the likely correct form and mention the discrepancy in one sentence. Many apparent errors are **text-extraction artifacts** (lost square-root signs, stacked fractions flattened, e.g. "34" for 4/3); the PDF slide is then fine. These are listed separately in each part.

## A. Priority list (genuine issues most likely to mislead)

| Part | Page | Issue | Use instead | Conf. |
|---|---|---|---|---|
| FM3 | 860 | Weak-shock entropy: second logarithm has the wrong sign/argument | s2 - s1 over R = (1/(gamma-1)) ln[1 + (2 gamma/(gamma+1))(M1^2 - 1)] + (gamma/(gamma-1)) ln[(2 + (gamma-1)M1^2)/((gamma+1)M1^2)]; p. 862 is correct | high |
| FM3 | 322 | Shock-polar denominator coefficient (gamma+1)/2 | Y^2 = (A - X)^2 (A X - 1)/[(2/(gamma+1)) A^2 - A X + 1] | high |
| FM3 | 466 | Nozzle exit parameter K multiplies by the square root | K = (1/Me)(2/(gamma+1))^((gamma+1)/(2(gamma-1)))/sqrt(1 + (gamma-1)Me^2/2) | high |
| FM3 | 598 | Induced Mach number closed forms inconsistent with stated limit 1.89 | Mp = (P - 1) sqrt(2/(gamma P[(gamma-1)P + gamma + 1])) | high |
| FM5 | 440-461, 510, 688 vs 383, 385, 907 | KH nonlinear term with factor 2 | With H = <u_L^2 u_L'> the factor is 1: dW/dt = -35 H3 - 70 nu F4; <omega S omega> = -(35/2)<(du1/dx1)^3>; dA/dt = lim R^4 H(R) | high (math) |
| FM5 | 688 | Z_dot = -70<a^3> | -35<a^3> (which reproduces the slide's own 49/90 and |s| = sqrt(30)/7) | high |
| FM5 | 381 | Intermediate step "(4/r)(a + b + c)" | (4/r)(a + b); final KH result is right | high |
| FM5 | 214, 441, 580 | Three Taylor-microscale normalizations | eps = 15 nu u'^2/lambda_T^2 with lambda_T^2 = u'^2/<(du1/dx1)^2> | high |
| FM5 | 916, 1124-1126, 1247 | Three scalar-dissipation conventions change Yaglom's coefficient | -(4/3) N r with N = kappa<|grad theta|^2> | high |
| FM5 | 871-872 vs 1123 | C_p = structure-function constant and B_p = spectral constant (pp. 871-872), but C_p = spectral constant on p. 1123 | Name the constant: E_p = B_p rho^2 eps^(4/3) k^(-7/3), D_pp = C_p rho^2 eps^(4/3) r^(4/3), B_p ~ 0.77 C_p | high |
| FM5 | 534-545 vs 580 | U is the energy v^2 in the decay laws (U ~ (t - t0)^(-10/7)), U' the rms velocity on p. 580 | Energy ~ t^(-10/7), rms velocity ~ t^(-5/7) | high |
| FM5 | 768 | "72 alpha K0 Ma0^5" | (2/7) alpha K0 Ma0^5 (flattened fraction); the quoted beta 18-24 remains unexplained | high / low |
| FM6 | 215 vs 216 | Eq. 10.121 inconsistent with 10.122 (crossover Reynolds number) | Use R'_cr = R^s_cr g(delta), g = (1+delta)^2/sqrt(1+delta^2) | high (slide admits it) |
| FM6 | 27, 30, 66-69, 84, 129, 136 | "32", "34", "38" | 2/3, 4/3, 8/3 (extraction artifact) | very high |
| FM4 | 117 | delta_T defined by T = 0.99 T_e | (T - T_w)/(T_e - T_w) = 0.99 | ~80% |
| FM4 | 265 | U_dif = sqrt(u^2 + v^2) (local) | max minus min of |V| across the profile | ~85% |
| FM4 | 213 | Sphere heating printed Pr^-0.65 vs cylinder Pr^-0.6 (checked on the raw slide) | Pr^-0.6 for both (Anderson's correlation); mention the discrepancy | ~80% |
| FM1 | 26, 30 vs 169-178 | Circulation sign convention changes | State the convention | high |
| FM1 | 285 | E_a undefined in I = +-c E_a | Acoustic energy density E of p. 287 | medium-high |

Minor numeric/rounding issues (FM3 pp. 162, 293, 294, 330-332, 338, 611) and notation clashes are listed in the part sections below. FM2 has no algebraic errors.

Each part section has: (1) a table of genuine errors, inconsistencies and notation clashes (row numbers are kept stable, so gaps mean a row was moved to the "checked and fine" list); (2) extraction artifacts, where the PDF slide is correct and only the text extraction looks wrong; (3) a short list of items that were checked and are fine.

## B. Issues by part

## FM1: Part One: Fundamental Principles and Equations

### FM1 issues

| # | Page(s) | What the slide says | Likely correct / comment | Confidence |
|---|---|---|---|---|
| S1 | 26, 30 vs 169-178 | Gamma = +closed int V.dl (p. 26) and Gamma = int omega.n dS (p. 30), no minus; later Gamma = -closed int V.ds, Gamma = -int xi.n dS (pp. 169-178) | Internal convention conflict. Not an algebra error; read pp. 26/30 as the "kinematic circulation" (counterclockwise positive) and 169+ as the textbook (clockwise-positive) one. | High |
| S2 | 22-24, 208, 230, 232, 240 vs 154-158, 166 | omega = curl V (vorticity) in some places; omega = (1/2) curl V (angular velocity) and xi = curl V in others | Symbol overload: omega = vorticity on pp. 22-25, 208, 230 ("|omega|^2/2" is vorticity magnitude), 232 ("omega_z = 2a"), 240-242, 282; omega = angular velocity on pp. 154-158, 166-167; omega = angular frequency on p. 246, 274 (mechanical). Context decides. | High |
| S3 | 199, 253 | zeta = bulk viscosity (p. 199) vs zeta = damping ratio (p. 253) | Symbol collision. Also kappa = thermal conductivity (pp. 187, 200), angle kappa(t) (p. 160), and isentropic compressibility kappa_s (p. 273); k = thermal conductivity (p. 218), wavenumber (p. 245), spring constant (p. 274); D = diffusivity (p. 191, 201) vs strain-rate tensor D (p. 164); Q = heat per volume (p. 200) vs Q criterion (p. 231) vs volume flow (p. 27); c = sound speed vs peculiar velocity c_i (p. 184); E = total energy per mass (p. 93), strain-rate tensor (p. 198), acoustic energy density (p. 287). | High |
| S4 | 285 | "I = p'u' = +-c E_a" | E_a (acoustic energy density) is not defined; p. 287 calls it E. For a plane wave I = c E holds. | Medium-high |
| S5 | 82 | "Section 2.6 applies the integral momentum equation to aerodynamic drag" | Refers to a section that is not in this part (and the deck's sections are numbered 1-14). Dangling cross-reference. | High |
| S6 | 88, 92, 101 | "Q_dot_viscous" for heat conduction/diffusion | Misleading name (it is not viscous). Not an error, but a terminology trap (following Anderson). | Medium |
| S7 | 163, 164 | grad V printed as matrix with rows (du/dx, du/dy, du/dz) | This is L_ij = dV_i/dx_j (component index row), the transpose of the usual dyadic (grad V)_ij = d_i V_j. With p. 167's dV = (grad V) dx this is consistent as used. Just a convention note. | High |
| S11 | 299 | u + c = c0 + (gamma + 1) u/2 | Correct for a right-running simple wave into a uniform quiescent region with sound speed c0 (from u - 2c/(gamma - 1) = -2 c0/(gamma - 1)), i.e. c = c0 + (gamma - 1) u/2. The reference state is not stated on the slide. | High (math); incompleteness real |

### FM1 extraction artifacts (slide correct; standard form given)
- p. 242: extraction shows "u_s^ = (I - 2 k k^T/|k|) u^"; the "2" is the displaced exponent of |k|^2. Use u_s^ = (I - k k^T/|k|^2) u^ (matches P_ij on p. 239). [reconstructed, high]
- p. 271 pt. 2: "de = 2 d rho" is the fraction split across lines: de = (p/rho^2) d rho (isentropic). [reconstructed, high]
- p. 276 pt. 2: "c/c_T = gamma" lost its radical: c/c_T = sqrt(gamma). [reconstructed, high]
- p. 210: phi_xx = (2/h^2){[phi(x+h) + phi(x-h)]/2 - phi(x)} + O(h^2) is legible and correct.
- p. 24: theta-component of curl in spherical coordinates is a nested fraction; standard form (1/r)[(1/sin theta) dV_r/dphi - d(r V_phi)/dr].

### FM1 checked and fine
- S8 (p. 105): "These two thermodynamic relations close the system for the six scalar unknowns" -- Counting is fine (5 conservation eqs + EOS = 6) provided e is eliminated by e = c_v T; that elimination is the second relation and e is not counted as unknown.
- S9 (p. 224, 290): "classical diffusion has infinite propagation speed" -- True mathematically; slides add the caveat of effective sqrt(alpha t) spread. Fine.
- S10 (p. 272): Figure labels "More compressible / Less compressible" with Delta p arrows -- Cannot verify from text; the printed statements (larger Delta p means larger c^2; less compressible communicates faster) are consistent with c^2 = dp/drho.
- S12 (p. 285): Right-running p' = Z u' -- Correct only for zero background perturbation (the slide notes this).
- S13 (p. 225): "wave: opposite signs in space and time" -- OK for second-order in the form phi_tt - c^2 phi_xx (with variables x and t).
- pp. 152-153: d theta2/dt = dv/dx and d theta1/dt = -du/dy, signs as in the standard derivation.

## FM2: Part Two: Inviscid and Incompressible Flow

FM2 has no algebraic or sign error (every equation of pp. 5-42 checked). The only defects are sentences cut off by the slide layout.

### FM2 issues

| # | Page | What it says | Likely correct / comment | Confidence |
|---|---|---|---|---|
| S1 | 9 item 5 | Last bullet cuts off: "remains constant along a streamline in ideal" | Presumably "...in ideal (inviscid, incompressible) flow." Truncation by the slide layout/extraction (text overflows the slide bottom). | High |
| S2 | 14 item 6 | Cuts off at "downstream, the diffuser" | Presumably "...the diffuser decelerates the flow and recovers pressure" [reconstructed]. Only layout overflow. | Medium-high |
| S3 | 15 item 6 | Cuts off at "so pressure" | Presumably "...so pressure recovery in the diffuser is incomplete / total pressure drops" [reconstructed]. | Medium-high |
| S4 | 28 item 6 | Cuts off at "valid only under the incompressible Bernoulli" | Presumably "...assumptions." [reconstructed]. | High |

### FM2 checked and fine (wording or caveats, not errors)
- S5 (p. 9, 21): Stagnation pressure defined as reached "isentropically" while Bernoulli is incompressible -- Thermodynamic wording imported from compressible flow; in incompressible inviscid flow, "brought to rest without loss" is enough. Not an error, just loose.
- S6 (p. 30 item 1): "alpha" in Cp = f(geometry, position, alpha, M, Re) not defined -- Angle of attack (standard).
- S7 (p. 19 item 4): Extraction shows "p <p" with subscripts 0,3 and 0,1 on separate lines -- Reads p0,3 < p0,1 (total pressure at the diffuser exit below that at the inlet). Legible once the subscripts are read.
- S8 (p. 6 item 5): "For constant density, integration yields d(p + 1/2 rho V^2) = 0" -- Wording: it is rewriting dp = -rho V dV as an exact differential, integration then gives the constant. Cosmetic.
- S9 (p. 7 item 4): -grad p = rho a stated without the assumption -- Requires no body forces and inviscid flow (consistent with p. 6).
- S10 (p. 13 item 1 / 32): "rho = constant" vs "D rho/Dt = 0" used interchangeably -- Fine for homogeneous incompressible flow; strictly D rho/Dt = 0 allows stratified density. Does not affect the results.
- S11 (p. 27 item 5): Cp definition applies to all flows including hypersonic -- True for the definition; placed near incompressible results (p. 28) it may confuse. Not an error.
- S12 (p. 30 items 2-3): Cp depends only on geometry/orientation/position; independent of V_inf, rho_inf -- Correct for ideal potential flow, but ignores circulation/Kutta (2D lifting flow) and multiply-connected domains; see pitfall 13.
- S13 (p. 35): Irrotational => V = grad phi -- Needs simply connected domain; not stated.
- S14 (p. 36): Spherical/cylindrical Laplace forms -- No error found; the extraction is clean enough (see below).
- p. 36: the Laplace forms in all three coordinate systems are complete and correct; the slide uses theta = polar angle and varphi = azimuth (clash with the potential phi).
- p. 46 is an empty extraction page (the deck has 45 slides).

## FM3: Part Three: Inviscid and Compressible Flow

### FM3 issues (ranked by importance)

| # | Page | What the slide says | Likely correct | Confidence |
|---|---|---|---|---|
| S1 | 860 | s2-s1 over R = (1/(gamma-1)) ln[1+(2 gamma/(gamma+1))(M1^2-1)] + (gamma/(gamma-1)) ln[(gamma+1)M1^2/(2+(gamma-1)M1^2)] | second logarithm must be ln(rho1/rho2) = ln[(2+(gamma-1)M1^2)/((gamma+1)M1^2)], i.e. minus the printed term. Check: M1 = 2 gives +0.327 with correct sign vs +7.19 printed. Slide 862 uses the correct form (1+Bm)/(1+m) | high (derivation, p. 862, numerics) |
| S2 | 322 | polar denominator printed "(gamma+1)/2 A^2 - A X + 1" | (2/(gamma+1)) A^2 - A X + 1. Numerically verified at M1 = 3, theta = 20 deg (X = 1.532, Y^2 = 0.3109 matches 2/(gamma+1); (gamma+1)/2 gives 0.1431). Extraction layout shows (gamma+1) over 2, so the slide appears to print the inverted coefficient | high on the correct form; medium-high that the slide prints the inverted coefficient |
| S3 | 466 | K = (1/Me)(2/(gamma+1))^((gamma+1)/(2(gamma-1))) x sqrt(1+((gamma-1)/2)Me^2) | divide by the square root. Exponent algebra: (gamma+1)/(2(gamma-1)) - gamma/(gamma-1) = -1/2. Check: Me = 1 gives p*/p0 = 0.528 with division, 0.634 with multiplication | high on correct form; medium-high on slide print |
| S4 | 598 | Mp closed forms (lines 3-4): (P-1)sqrt(2 gamma(gamma-1))/{sqrt(gamma [(gamma-1)P+gamma+1][(gamma+1)P+gamma-1]) } sqrt((gamma+1)/(gamma-1)) and sqrt(2)(P-1)/sqrt([(gamma-1)P+gamma+1][(gamma+1)P+gamma-1]) | from up and a2^2 = a1^2 T2/T1: Mp = (P-1) sqrt(2/(gamma P [(gamma-1)P+gamma+1])), tends to sqrt(2/(gamma(gamma-1))) = 1.89 as stated in line 5. Printed line 4 tends to sqrt(2/(gamma^2-1)) = 1.44 (air) and at P = 10 gives 1.02, line 3 gives 1.58, correct 1.345 | high |
| S5 | 293 | theta = 30 deg, M1 = 3: beta ~ 52 deg, Mn1 ~ 2.364, p2/p1 ~ 6.276, M2 ~ 1.41 | p2/p1 = 6.35 (computed 6.354 from Mn1 = 2.364; 6.356 from exact beta = 52.01 deg); beta, Mn1, M2 (1.406) are right. Slide value ~1.2% low | high; minor |
| S6 | 294 | M1 = 2.8, theta = 30 deg: S = 6.005 | computed 5.94 (about 1% low); other entries OK (2.672, 5.74, 15.84) | medium; minor |
| S7 | 162 | a = 340.9 m/s = 1117 ft/s | 340.9 m/s = 1118.4 ft/s; ISA value 340.3 m/s = 1116.4 ft/s | high; minor |
| S8 | 330-332, 338 | M1 = 2.8, beta ~ 35, Mn1 ~ 1.606 but p2/p1 = 2.82, T2/T1 = 1.388, Mn2 = 0.6684 | those numbers correspond to Mn1 = 1.600 (beta = 34.92 deg; p2/p1 = 2.83, Mn1 = 1.603 computed exactly). Mn1 = 1.606 gives 2.84. Cumulative effect p3/p1 = 6.54 printed vs ~6.6 computed; M3 1.45 vs 1.458; two-shock 0.843 vs 0.841 computed | medium; rounding (table-based textbook values) |
| S9 | 338 | single-shock theta = 27.7 deg gives p02/p01 = 0.6511 and Mf ~ 1.45 | computed 0.648 and M = 1.435 at 27.7 deg (0.6511 corresponds to ~27.5 deg). Qualitative conclusion unchanged | medium; rounding |
| S10 | 611 | T2 = 786.9 K -> T5 ~ 1393 K, no gamma/Mach given | consistent with gamma = 1.4, P = p2/p1 = 10 (Ms = 2.95): T2/T1 = 2.623 gives 786.9 K exactly. My reflected-shock calculation gives T5 ~ 1388 K (MR = 2.09). Difference 0.4% | medium; minor |
| S11 | 26 | "R = 8314 J/(kg-mol K)" and "R = R/M" | same symbol R used for universal and specific constant (subscript u lost or omitted) and M used for molecular weight (also Mach number); intended R_u/M_w. Unit conventionally kmol | medium; notation |
| S12 | 410 | delta = alpha + Phi | sign convention of Phi not defined on the slide; relies on the textbook figure (example Phi ~ 0.7 deg) | low; unresolved |
| S14 | 251 | Riemann attempted shock analysis in 1858 | widely dated 1859-1860 (Anderson); not verified here | low |
| S15 | 701, 753, 774, 827, 838 | refers to Chapter 9 (linearized flow), Chapter 12, Chapter 13, Section 13.3, Section 14.3, Section 7.8 | numbering follows Anderson; the Part outline numbers 3-D flow as 9 and transonic as 10; linearized theory and numerical chapters are not in these slides | high; navigational |
| S16 | 474 | "Since p02 ~ p_inf" | notation: it is the downstream total pressure p0d ~ p_inf after nearly isentropic diffusion (then p0 = (p0/p1)(p1/p2)(p2/p02) p_inf, p02/p2 = 1.17 for M2 = 0.475) | medium; notation |
| S17 | 236 | tau_w = (1/2) rho u^2 f, with 4 f dx/D | f is the Fanning friction coefficient (Darcy f_D = 4f). Convention not named | medium |

### FM3 extraction artifacts (slide correct as printed)
- pp. 395, 418: Prandtl-Meyer function has sqrt(M^2 - 1) (superscript displaced in extraction); nu(1.5) = 11.905 deg, nu_max = 130.454 deg. [verified]
- pp. 596, 673: the radical in Ms covers all of 1 + ((gamma+1)/(2 gamma))(P - 1).
- p. 610: MR = [((gamma+1)/2)K + sqrt((((gamma+1)/2)K)^2 + 4)]/2 is legible and correct.
- p. 50: p2/p1 = 1 + (2 gamma/(gamma+1))(M1^2 - 1) (subscript 1 shifted in extraction).

### FM3 checked and fine
- S13 (pp. 300-301): explicit theta-beta-M solution: delta = 0 strong, delta = 1 weak; chi uses 1 + ((gamma-1)/2)M1^2 + ((gamma+1)/4)M1^4. [verified numerically]
- S18 (pp. 534 vs 536): energy equation with q_dot on p. 534, adiabatic form on p. 536; consistent.
- pp. 156-158 (a = -rho da/d rho from a d rho + rho da = 0), p. 190 (Prandtl relation derivation), p. 239 (Fanno antiderivative, evaluated M to 1 gives p. 244), p. 450 ((A*/A)^2 form), p. 681 (a1/a4 small means hot light driver), p. 737 (V_max^2 = 2 h0): all correct.

### FM3 verified correct (no change needed)
Isentropic and stagnation relations; normal-shock set; Hugoniot; Rayleigh and Fanno formulas (all of pp. 217-230, 237-246); theta-beta-M, cubic, wedge/cone numbers, reflection M3 = 1.28 example; nu(M) and examples; area-Mach relation and A/A* = 6 example; choking relations; wind-tunnel diffuser 36.7/3.55/3.04 atm; moving-shock, reflected-shock, Riemann invariants, centered-expansion, steepening, shock-tube relations; potential equation; weak-shock entropy coefficients (C1 = C2 = 0, C3 = 2 gamma/(3(gamma+1)^2)); TSP scaling; Crocco; thrust examples.

## FM4: Part Four: Viscous Flow (boundary layers)

### FM4 issues

| # | Page | What it says | Likely correct or concern | Confidence |
|---|---|---|---|---|
| 1 | 117 | δ_T defined by T(x,δ_T)=0.99T_e | Conventional: (T−T_w)/(T_e−T_w)=0.99. As printed it does not work for a wall hotter than T_e, or when T overshoots (cold wall with dissipation maximum, p. 190). | High that it is imprecise (about 80%) |
| 2 | 264 vs 33, 36 | 2-D vorticity ω=∂u/∂y−∂v/∂x; elsewhere ω_z=v_x−u_y | Opposite sign; harmless because \|ω\| is used | High |
| 3 | 265 | U_dif=√(u²+v²) | In Baldwin-Lomax, U_dif is the max minus the min of the velocity magnitude \|V\| across the profile (for a wall BL, essentially its maximum). As printed, a local velocity would make F_wake depend on position. | About 85% |
| 4 | 47-48 vs 263 | κ used for eddy conductivity, and also for the von Kármán constant 0.4 | Symbol collision. p. 259 switches to μ_T, k_T. | Certain (notation only) |
| 5 | 73 vs 28, 74, 99 | q̇ is heat per unit mass (p. 73) and heat flux per unit area (p. 28, 74, 99) | Overloaded symbol. Context decides. | Certain |
| 6 | 234 | Reynolds analogy factor "C_H=c_f/(2s)", s undefined | [reconstructed] Reynolds analogy factor s; from p. 192 the laminar flat plate has s=Pr^(2/3) (so s≈0.8 for air, s=1 gives the classical Reynolds analogy). | About 75% |
| 7 | 213 | Sphere correlation printed with Pr^(−0.65); cylinder (p. 211) uses Pr^(−0.6) | Anderson's correlation uses Pr^(−0.6) for both cylinder and sphere (0.763 Pr^(−0.6) for the sphere), so the printed −0.65 is most likely a typo. Use −0.6 and mention the discrepancy. Raw slide checked: it does print −0.65. | About 80% (textbook value from memory, not re-checked against a copy) |
| 8 | 30 | k = 1.45 μ c_p; p. 92 gives Pr≈0.71, which implies k = μ c_p/Pr ≈ 1.41 μ c_p | About 3% inconsistency: 1.45 would give Pr≈0.69. Not an error in kind, only rounding or a different reference state. | Medium |
| 9 | 83, 85, 133 | "Simplified" x-momentum keeps only ∂/∂y[μ(v_x+u_y)], dropping ∂τ_xx/∂x | Full x-momentum also has ∂τ_xx/∂x. Dropping it is stated as the textbook's simplified form without justification (it is O(ε²) smaller under BL scaling, so harmless later). | High (it is a simplification, not an error) |
| 10 | 90 | Energy-term scales ρV c_vT, ρV³, kT/c, μV²/c | Each scale is the true scale multiplied by c: true scales are ρV c_vT/c, ρV³/c, kT/c², μV²/c². The printed set is uniformly off by c, so the ratios (and p. 91 coefficients) are unaffected. | High |
| 11 | 197 vs 203 | Sutherland form uses T_ref, μ_ref (undefined here) | Use p. 29 values (T0=288.16 K, μ0=1.7894e−5). p. 251 says only μ*=μ(T*). | High |
| 12 | 192 vs 203 | r=√Pr (p. 192, 201); r=√Pr* (p. 203) | Notational: the p. 203 form evaluates Pr at T*. | Certain |
| 13 | 215, 217 | q∞ not defined | Free-stream dynamic pressure ½ρ∞V∞², inferred from C_p=(p−p∞)/q∞ and C_p=2. | High |
| 14 | 4 vs textbook refs (57, 96, 145, 258) | Slide chapters 1-4 vs textbook "Section 15.3", "Chapter 16", "Chapters 18, 19" | Different numbering systems. | Certain |
| 15 | 34 | Last bullet ends "...do not necessarily imply viscous" | Truncated. Intended: "viscous stress" (cf. p. 34 item 5). | High |

### FM4 extraction artifacts (slide correct as printed)
- **p. 41: zeta = lambda + (2/3) mu is correct as printed**, with tau = 2 mu (S - theta I/3) + zeta theta I (no 2/3 on the zeta term). The extraction puts "2" and "3" on separate lines above mu, which can be misread as zeta = lambda + mu.
- p. 63: div tau = mu[lap V + grad(div V)] (bracket unambiguous).
- pp. 85, 87, 133, 137: the "simplified" x-momentum has only the y-derivative of mu(u_y + v_x) (see row 9).
- p. 140: the coefficient is 1/(gamma M_inf^2) (the "2" is the exponent of M).
- p. 182: xi = rho_e mu_e u_e x (no radical; consistent with xi = int rho_e mu_e u_e dx on pp. 208, 212); the radical enters eta and psi through sqrt(2 xi).
- p. 184: the term is C f' f'' (with primes).
- p. 217: Delta x/R^2; (du_e/dx)_s^2 = 4 q_inf/(rho_e R^2). [verified]
- p. 224: the term is f' du_e/dxi (prime on f).

### FM4 checked and fine / not checkable
- 16 (p. 125): δ*≈0.3δ "typical" -- Blasius (p. 173) gives 0.344. Consistent as a rough value.
- 18 (p. 262): Crossover "where outer μ_T becomes smaller than inner μ_T" -- Consistent with the standard rule (switch at the first y where the inner value reaches the outer value). Fine.
- 17 (pp. 202, 204, 255): example flow conditions not given, so the numbers (4976, 5008, 5026 N; 51,890, 56,140, 65,400 N) cannot be checked.
- 19 (p. 224): transformed energy equation legible but not re-derived.

## FM5: Part Five: Theory of Incompressible Turbulence

### FM5 issues

| # | Page | What it says | Likely correct | Conf |
|---|---|---|---|---|
| S1 | 381 | n_i n_j d_rk A_ijk = 2 d_r H + (4/r)(a + b + c); then "a + b + c = H - b" and result H' + 4H/r | The step as printed gives H' + 2H/r. The correct intermediate coefficient is (a + b), which equals H - rH'/4 [using b = H/2 + rH'/4, c = -H/2, a = H/2 - rH'/2]; then 2H' + (4/r)(H - rH'/4) = H' + 4H/r. The final result and p. 383 are right; the intermediate step has an error (or "a + b + c" is a mis-transcription). | H (verified by direct divergence of the isotropic tensor, consistent with p. 275-276) |
| S2 | 440, 445, 447, 460-461, 510, 688 vs 380-385, 907 | p. 440: d_t F = 2(H' + 4H/r) + 2 nu (F'' + 4F'/r); p. 460: d_t B = (2/r^4) d_r [r^4 (H + nu B')]; p. 510 also uses factor 2 on the nonlinear term; but p. 383 and p. 907 give d_t F = H' + 4H/r + 2 nu (...) = (1/r^4)(r^4 (H + 2 nu F'))' with the same H = B_LL,L = <u_L^2 u_L'>, and p. 385 (D_LLL = 6H) and the 4/5 law (p. 907) require factor 1. | With H = <u_L^2 u_L'> the nonlinear coefficient is 1. The factor-2 form is correct only if the slides' H in chapters 15-16 means half of that (then B_LL,L(15) = H/2). Consequences if you keep H3 = <(du1/dx1)^3> (p. 445): dW/dt = -35 H3 - 70 nu F4 (not -70 H3 - 70 nu F4); <omega_i S_ij omega_j> = -(35/2) <(du1/dx1)^3> (not -35 H3, p. 447); inviscid isotropic Z_dot = -35 <a^3> (not -70 <a^3>, p. 688); dA/dt = lim R^4 H(R) (not 2 lim, p. 461). Evidence: (i) Betchov: <omega S omega> = -(4/3)<S_ij S_jk S_ki> and <tr S^3> = (105/8)<a^3> (p. 263) give -(35/2)<a^3>; (ii) p. 688's own coefficient 49/90 (Z_ddot = (49/90) s^2 Z^2) is what you get from -35, not from -70 (-70 gives 98/45, see S3); (iii) p. 385's -(4/3) eps and the 4/5 law. The viscous coefficients (35 F4, 70 nu F4) are consistent either way. | H on the math; M on which slide is "wrong" (the book may use a factor-2 definition of B_LL,L in chapters 15-16) |
| S3 | 688 | Z_dot = -70 <a^3> = -70 s (Z/15)^(3/2), Z_ddot = (49/90) s^2 Z^2 and |s| = sqrt(30)/7 ~ 0.78 | Differentiating -70 gives (98/45) s^2 Z^2, |s| = sqrt(15/98) ~ 0.39. With the correct Z_dot = -35 <a^3> one gets (49/90) s^2 Z^2 and |s| = sqrt(30)/7 ~ 0.78, which is what the slide reports. So the printed "-70" is the typo (see S2); the comparison with the bound |s| <= 2/sqrt 7 ~ 0.756 is then right. | H |
| S4 | 214, 441, 580 | Three Taylor-scale normalizations: p. 214 lambda^2 = 3 M0/(2 M2) = B(0)/(2<(du/dx)^2>) (parabola 1 - r^2/(4 lambda^2), zero at 2 lambda; the slide itself says text and Fig. 4 suggest zero at lambda); p. 441 lambda^2 = q/<(du1/dx1)^2> (f = 1 - r^2/(2 lambda^2)); p. 580 lambda^2 = 2 U'^2/<(du1/dx1)^2> (B/U'^2 = 1 - r^2/lambda^2; lambda_T = lambda/sqrt 2) | Not an error per se but a notation clash: lambda(214)^2 = lambda_T^2/2, lambda(441) = lambda_T, lambda(580)^2 = 2 lambda_T^2. Use eps = 15 nu U'^2/lambda_T^2. | H |
| S5 | 277 vs 278 and 394 | p. 277: F_ij,l = -i F3 (m_i P_jl + m_j P_il); p. 278: "for the book's signed third spectrum use F_ij,l = +i F3 ... reverses the sign of the real amplitude"; p. 394, 395 use +i with T = -8 pi k^3 F3 | The slides state the switch themselves. Use +i (p. 278, 394) when quoting T = -8 pi k^3 F3 and A(r) = -16 pi int F3 j2(kr)/(kr) k^2 dk. | H |
| S6 | 537, 536, 511 | p. 537 item 3: "the printed (16.26) appears to omit a factor of two in the energy balance"; formula alpha = C/c1 - 1 | Self-flagged by the slide. The ODE c1 xi phi' + (c1 - C + xi^2) phi = 0 has solution phi = D xi^alpha exp(-xi^2/(2 c1)), alpha = C/c1 - 1: verified. alpha = 4 needs C = 5 c1 (final-period Loitsyanskii case); C = 2 c1 holds only for the generic nonlinear case (p. 511, 536) where alpha would be 1. These are different regimes; no contradiction. | H |
| S7 | 894, 916, 1124, 1126, 1247 | Scalar dissipation symbols: p. 894, 916 use N (and chi as diffusivity); p. 1124-1126 chi = 2 kappa <|grad theta|^2> (Yaglom coefficient -2/3); p. 1247 chi = kappa <|grad theta|^2> (coefficient -4/3); p. 916 gives eps_theta = 2N and -2 eps_theta r/3 | Notation clash; the three forms are mutually consistent: -(4/3) N r with N = kappa<|grad theta|^2> = chi/2 (1124 definition). | H |
| S8 | 768 | Ea = alpha Ma0^5 int (K/K0)^(5/2) dK = "72 alpha K0 Ma0^5"; and reported beta = Ea/(K0 Ma0^5) about 18-24 | The integral is (2/7) K0, so Ea = (2/7) alpha K0 Ma0^5 [reconstructed: stacked fraction 2/7 flattened to "72"]. With alpha = 38 or 13 (p. 767) this gives beta = 10.9 or 3.7, not 18-24; the quoted 18-24 must come from models where alpha is not constant or other assumptions. Unresolved. | H on 2/7; L on the 18-24 discrepancy |
| S9 | 895 | Integration by parts "int (1 - cos z) z^(-5/3) dz = (2/3) int z^(-2/3) sin z dz = (3/4) Gamma(1/3)" | The factor must be 3/2 for the stated result (int z^(-2/3) sin z dz = Gamma(1/3)/2). The extraction shows the stacked fraction as "2 over 3"; either the slide has it inverted or the extraction did. p. 830 gives the same integral as (3/4) Gamma(1/3) (consistent). | M (could be extraction) |
| S10 | 917 | F = D_L theta theta / (D_theta theta D_LL)^(1/2) with closed forms F = -4/(3 C_theta sqrt C), C_theta = -4/(3 F sqrt C) | As printed (exponent 1/2 on the product) F depends on r and N and the closed forms do not follow. If the 1/2 applies to D_LL only, F = D_L theta theta/(D_theta theta D_LL^(1/2)) is dimensionless (theta^2 u / (theta^2 u)), r- and N-independent, and gives exactly the printed closed forms. The extraction places the exponent ambiguously, so the slide is probably right and the exponent belongs on D_LL alone [reconstructed]. | M-H |
| S11 | 999 | Uniform model K_{2/3}(5/6): slide itself says the book reports 0.964, direct integration gives 0.971 | Self-flagged; 0.971 is correct (computed) | H |
| S12 | 1041, 1064 | "mu_q = mu q(q-1)/2" uses the same symbol mu for the exponent function and the constant | Notation overload: exponent mu_q = mu q (q-1)/2 with mu_1 = 0, mu_2 = mu, mu_3 = 3 mu, mu_4 = 6 mu | H |
| S13 | 1026 vs 1043 | b(r) ~ r^(-8/3) gives "shell spectrum k^(5/3)" and a flat projected 1D spectrum; p. 1043 gives E1 ~ k^(mu-1) = k^(5/3) for mu = 8/3 but the stated validity range is 0 < mu < 1 | Which spectrum (3D shell vs line) has k^(5/3) is ambiguous. For a 3D isotropic function b ~ r^(-8/3), F ~ k^(-1/3) and shell spectrum k^(5/3); the 1D projection is dominated by the cutoff and is flat; k^(mu-1) in p. 1043 applies for 0 < mu < 1, otherwise only after regularization. | M |
| S15 | 756 | s/c_p = gamma^-1 ln p - ln rho extracted as "gamma -1 ln p" | gamma^(-1) ln p: perfect gas s = c_v ln(p/rho^gamma) gives s/c_p = (1/gamma) ln p - ln rho. Extraction loss only. | H |
| S17 | 345 | H = D_LNN used for the increment tensor, while elsewhere H = B_LL,L | Notation clash within the part (H also used on p. 349). Keep: increment H = D_LNN = (S + rS')/6; correlation H = B_LL,L. | H |
| S18 | 871-872 vs 1123 | pp. 871-872: E_p = B_p rho^2 eps^(4/3) k^(-7/3), D_pp = C_p rho^2 eps^(4/3) r^(4/3), C_p = 2 B_p I, B_p = 7 C_p Gamma(7/3) sin(2 pi/3)/(3 pi) ~ 0.77 C_p, line spectrum (3/7) B_p ~ 0.33 C_p; p. 1123: E_p = C_p rho^2 eps^(4/3) k^(-7/3) | Notation clash: C_p is the structure-function constant on p. 872 and the spectral constant on p. 1123. Always say which constant (spectral or structure-function). The 0.77 ratio was recomputed (cosine integral = pi/[2 Gamma(7/3) sin(2 pi/3)] = 1.523). | H |
| S19 | 534-545 vs 580 | U denotes the energy v^2 in the self-preservation chapter (p. 545 item 1: "take v^2 ~ U"; U ~ (t - t0)^(-10/7)), while U' is the rms velocity on p. 580 | Kolmogorov decay: energy ~ (t - t0)^(-10/7), rms velocity ~ (t - t0)^(-5/7), l ~ (t - t0)^(2/7). Never write U^2 ~ t^(-10/7). | H |

### FM5 details on the factor-2 issue (S2), so it can be reproduced
- From p. 380: d_t B_ij = d_rk (B_ik,j + B_jk,i) + 2 nu Lap B_ij.
- Isotropic solenoidal B_ij,k = a n_i n_j n_k + b (n_i delta_jk + n_j delta_ik) + c n_k delta_ij; d_k B_ij,k = 0 gives a + c = -r H'/2, b = H/2 + rH'/4, c = -H/2, a = H/2 - rH'/2, with H = a + 2b + c = B_LL,L.
- n_i n_j d_k (B_ik,j + B_jk,i) = 2 H' + (4/r)(a + b) = H' + 4H/r.
- Hence F_t = H' + 4H/r + 2 nu (F'' + 4F'/r); quadratic coefficient in r: F2_dot/2 = (7/6) H3 + (7/3) nu F4; W = -15 F2 gives W_dot = -35 H3 - 70 nu F4.
- Check 1: enstrophy balance (p. 446) (1/2) W_dot = <omega S omega> - nu <|grad omega|^2>. Spectrally <|grad omega|^2> = 2 int k^4 E dk and F4 = (2/35) int k^4 E dk, so <|grad omega|^2> = 35 F4 (agrees with p. 447). Betchov: <omega S omega> = -(4/3) <tr S^3> = -(4/3)(105/8) <a^3> = -(35/2) <a^3>, and H3 = <a^3> (expansion of <u^2 u'> to r^3, with <u^2 u_xxx> = <u_x^3>). So (1/2) W_dot = -(35/2) H3 - 35 nu F4, matching the factor-1 equation.
- Check 2: D_LLL = 6H and D_LLL = -(4/5) eps r imply H = -(2/15) eps r; the viscous combination in p. 907 is D_LLL - 6 nu D_LL' = 6(H + 2 nu F'), the same grouping as p. 383, not p. 460.
- Check 3: scalar Corrsin equation (p. 426) has the factor 2 on M because advection acts at both points of a scalar; for velocity the same two advection terms are already included in A_ijk = B_ik,j + B_jk,i, so no extra factor 2.

### FM5 extraction artifacts (slide correct as printed)
- p. 84: b3^2 <= b2 b4 and |s| <= sqrt(delta) (sqrt glyph on a separate line).
- p. 162: triangular spectrum 4 C a sin^2(w/(2a))/(pi w^2); integrates to C.
- p. 177: peak at k = sqrt(2)/L.
- p. 211: f_2n = (-1)^n/(2 pi^2 (2n+1)!) int r^(2n+2) B dr (f0 = 1/(2 pi^2), f2 = -1/(12 pi^2)).
- p. 236: int B dr/B(0) = sqrt(pi) l.
- pp. 260-265: nested skewness bounds, all valid: sqrt(delta) (Cauchy-Schwarz, p. 260), sqrt(delta/3) (incompressibility, p. 261), 0.436 sqrt(delta) = (2/sqrt 21) sqrt(delta) (Betchov, p. 263); mixed sqrt(2 delta_theta/3) (p. 264), sharper (2/3) sqrt(delta_theta) (p. 265).
- p. 544: c1 = l_dot/(2v), c2 = l v_dot/v^2; l ~ tau^(2c1/(2c1 - c2)), v ~ tau^(c2/(2c1 - c2)). [verified]
- p. 571: 18/55 = 3/5 - 3/11. [verified]
- p. 817: D_LL' + 2(D_LL - D_NN)/r = 0 (single prime), so D_NN = D_LL + (r/2) D_LL'.
- p. 1000: flatness-type ratio S6/S2^3.
- p. 1031: (lambda/eta)^2 = sqrt(15) Re_lambda (radical on a separate line).

### FM5 checked and fine
- S14 (p. 25): "Richardson's four-thirds law" mentioned without formula -- The formula is given on p. 983: K = (1/2) g^(1/3) eps^(1/3) l^(4/3). Not an error, only a forward reference.
- S16 (p. 1241): Delta = Q^3 + (27/4) R^2 for lambda^3 + Q lambda + R = 0 -- Correct (positive: one real + complex pair; negative: three real); it is the discriminant -(4Q^3 + 27 R^2) divided by -4.
- pp. 671 vs 678: different truncations (moment discard vs cumulant discard), mutually consistent.
- p. 584: 313 -> 300 is the book's rounding.

### FM5 not independently verified
- p. 402-403 transform prefactors (third-order spectrum transform, "T = -8 pi k^3 F3" is consistent with p. 394-395 but the kernel bracket in p. 402 is garbled).
- p. 417-420 mixed pressure tensor integral solutions (garbled).
- p. 478-481 higher-moment decay prefactors beyond the leading Gaussian terms (the leading prefactors 1/(4 sqrt(2 pi)) and 1/(48 sqrt(2 pi)) are verified).
- p. 282 coefficient (15/(8 pi)) in the mixed spectral moment constraint, p. 355's E2 constant (4/3, verified from the 5/3 power law), p. 275-276 coefficients (verified).
- p. 709 Ulinich-Lyubimov closure results (qualitative only).
- Garbled integrals in p. 865 are consistent with the check C_L + 2 C_N = -I1.

## FM6: Part Six: Isotropic Compressible Turbulence

Type: "S" = inconsistency in the slide or the book as stated on the slide; "N" = note.

### FM6 issues

| # | Page | Text in extraction | Likely correct | Conf. | Type |
|---|---|---|---|---|---|
| 6 | 83, pt 5 | "The book uses coefficients 4 nu0/3, corresponding to Pr = 3/4, not 4/3." | Reading: in the book's (10.42)-(10.46) the thermal-diffusivity entry is alpha0 = 4 nu0/3 (Pr = 3/4), and the slide warns that a Pr = 4/3 (alpha0 = 3 nu0/4) reading would be wrong. Consistent with p. 88 pt 4 (B = 4 gamma nu0/3). Physical air Pr is ~0.7, so Pr = 3/4 is a convenient round value, not general. | medium | S/N: ambiguous wording; the actual book misprint is not visible in the slides |
| 7 | 96 pt 5 | "The direction of the longitudinal projection is k, not the original velocity vector (correction to Eqs. 10.52-10.53)" | stated correction of the book; formulas on the slide (u^_d = k(k.u^)/k^2) are the corrected form | high | S (in book), fixed on slide |
| 8 | 29, 43, 82, 147, 246, 248, 252, 256 | Slides explicitly say "physically consistent form of 10.6", "corrected form of 10.18", "corrected form of 10.42a", "differs from the printed 10.86b", "corrected form of 10.129", "corrected rms form of 10.131", "dimensionally consistent" for 10.132 and 10.138 | The slide forms are the corrected ones. When comparing with the printed chapter, expect differences in: (10.6) heat-source sign, (10.18) KE equation, (10.42a) mass equation, (10.86b) second coefficient (slide uses gamma/sigma), (10.129) polytropic form, (10.131), (10.132) missing rho, (10.138) | high | S in book; fixed on slides |
| 11 | 179 pt 1-2 | "K = K_s + O(M_t^8)" at low M_t, "K_s/K_d = 3" at finite M_t | The extraction preserves the slide: RNG gives negligible dilatational energy as M_t -> 0 (at the order shown) but the finite-M_t equilibrium ratio K_s/K_d = 3; the transition is not explained on the slide | medium (reading), the slide itself is incomplete | N |
| 13 | 215 vs 216 | Eq. 10.121 has (R^s_cr/R_lambda)^2 g inside the sqrt; 10.122 has R'_cr = R^s_cr g | Inconsistent: the literal crossover of 10.121 is R^s_cr sqrt(g); 10.122 (and Fig. 10.18 and the text) use R^s_cr g. Recovering 10.122 would need g^2 inside the sqrt. Slide p. 216 itself says this. 10.121 also uses R_lambda where R_lambda,s is intended (p. 214). | high (slide admits it) | S |
| 14 | 258 pt 5 | "The source writes A instead of B in (10.139)" | use B = A/3 in 1 + B^2 F_inf D^{-2}. Equation on slide is already in B. | high | S |

### FM6 extraction artifacts (slide correct; stacked fractions were extracted denominator-first)
| # | Page | Text in extraction | Likely correct | Conf. | Type |
|---|---|---|---|---|---|
| 1 | 27 | mu_b = lambda + "32" mu | lambda + (2/3) mu (consistent with Stokes lambda = -2mu/3 => mu_b = 0, same page) | very high | E: stacked fraction rendered denominator-first |
| 2 | 30 | Phi = 2mu s s - "32" mu theta^2 | (2/3) mu theta^2 (p. 48 and s s = s*s* + theta^2/3) | very high | E |
| 3 | 66, 67, 69, 129 | D_d = "34" mu <theta^2> | (4/3) mu <theta^2>; same page 69 states ratio 4<theta^2>/(3<omega^2>); p. 28, 50, 128, 212, 260 print 4/3 | very high | E. The same fraction is printed "numerator-first" elsewhere (p. 28 "43"); the extractor is inconsistent between display and inline fractions |
| 4 | 84 | d_t theta = ... + "34" nu0 lap theta | (4/3) nu0 lap theta; follows from div of p. 83 momentum and the same slide's b = 4 nu0/3 | very high | E |
| 5 | 136 | D_d = "38" mu int k^2 E_d dk | (8/3) mu int k^2 E_d dk; derived from (4/3) mu<theta^2> with <theta^2> = 2 int k^2 E_d dk | very high | E |
| 9 | 160 | E_d(k) = "E_p(k)/(rho0^2 c0^2)" with "2d" glyph | E_pd(k): spectrum of p_d; "2d" is a subscript-superscript run-together of "p_d" and "rho0^2" | high | E |
| 10 | 177 pt 5 | "Hence delta_inf^K is ..." rendered with the superscript K floating | delta_inf^Kraichnan (= 1/sqrt 2), contrasted with the RNG value on p. 179 | high | E |
| 17 | 230 pt 1 | "no body force with nonzero divergence" | Garbled phrase. Intended: "no body force; the velocity is divergence-free" (the equation list below states d_i u_i = 0). | medium-high | E (wording) |
| 19 | 55 pt 2 | C_eps = 15 nu L/(u_rms^2 ?) = 15 R_L/R_lambda^2 | The extraction cannot show exponent; the dimensionally correct form is 15 nu L/(u_rms lambda^2) [reconstructed, algebra checked] | high | E |
| 21 | 184 | Eq. (10.107) shown with the sqrt typeset oddly | Correct form C_eps = A[1 + sqrt(1 + (R_cr/R_lambda)^2)] reproduces printed numbers 0.483 and 0.404 | very high | E (layout only) |
- pp. 109, 118: sqrt(rho) is present (on a separate line): div(sqrt(rho) u_s) = u_s.grad sqrt(rho), curl(sqrt(rho) u_d) = grad sqrt(rho) x u_d.
- pp. 45, 179, 186, 190, 210, 249: legible and correct as printed.

### FM6 checked and fine
- 12 (p. 190 pt 3): u_eta^2 eta^{-2/3} = eps^{2/3} -- correct as printed (my check: (nu eps)^{1/2}(eps/nu^3)^{1/6}... gives eps^{2/3}, units L^{4/3}/T^2). Used to get f_K(x) = C_K x^{-5/3}.
- 15 (p. 259 pt 5 vs 252, 256): D_tr ~ 0.5, but equality of the two pressure contributions would be at D = B sqrt(F_inf) ~ 0.30 for A = 0.91, F = 1 -- Not a contradiction: D_tr is a data-based empirical boundary (p_d,rms/p_s,rms ~ 1.65 there), not the equal-contribution point. The slide says so ("not an exact universal constant"). Better read as two distinct definitions.
- 16 (p. 211 vs 251): delta = U_d/U_s with component rms (p. 211) vs total three-component rms (p. 251) -- Same ratio for isotropic fields since both scale by sqrt(3)
- 18 (p. 249 pt 2): "sqrt(beta'^2) ~ M_t^2, beta'^2 ~ M_t^4" -- correct as printed: I_p^2 ~ M_t^4 => rms ~ M_t^2, variance ~ M_t^4
- 20 (p. 172 pt 1): "-2nu0(3k^2 + k^2/3) = -20 nu0 k^2/3" -- correct: 3k^2 + k^2/3 = 10k^2/3; pair contribution -2nu0(10/3)k^2. Sum of k_alpha^2/3 over alpha = k^2/3
- 22 (p. 138 pt 4): k_d^2/k_s^2 ~ 3/4 -- Follows from D_d/D_s = delta^2 and (4/3) factor
- 23 (p. 202 pt 1-3): "Z = M_n - 1" notation -- z = M_n - 1 (excess normal Mach number); P(z) = 2 c1 z exp(-c1 z^2) is normalized
- 24 (p. 247 pt 3): beta = 1 only if reference on that isentrope -- fine
