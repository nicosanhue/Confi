# FM3 - Inviscid and Compressible Flow (reference)

Course: S. Ji, *Fluid Mechanics: A Comprehensive Foundation*, Part Three (895 slides), https://divelab.github.io/fluid/ (BibTeX `ji2027fluid`). Follows J. D. Anderson, *Modern Compressible Flow*, 4th ed.

**Citation rule.** "(p. N)" = slide N of Part Three; cite as `[FM3 p.N]`. Unless stated, equations assume steady, inviscid, adiabatic flow of a calorically perfect gas (constant gamma, p = rho R T, h = c_p T); subscripts 1/2 = upstream/downstream, * = sonic, 0 = stagnation. Numbers were recomputed with gamma = 1.4, R = 287 J/(kg K). Chapter numbers quoted inside the slides ("Chapter 13", "Section 14.3") are Anderson's, not the deck's 1-10. Tags (as defined in `SKILL.md`): untagged = checked against the slide text; [verified] = also re-derived or recomputed; [reconstructed] = garbled or wrong on the slide, standard / consistent form supplied; [slide-given] = quoted as printed, not independently checked.

**Self-test.** Questions with answers for this part are in `self-test.md` (section FM3).

**Use this file for:** compressibility, flow regimes, thermodynamics review and gas models; integral laws and thrust; 1D flow, speed of sound, stagnation and sonic states; normal shocks, Hugoniot, Rayleigh and Fanno flow; oblique shocks (theta-beta-M, cubic, explicit solution), wedges and cones, shock polars, reflections and interactions, Mach reflection; Prandtl-Meyer expansions and shock-expansion theory; quasi-1D nozzles, choking, back-pressure regimes, supersonic wind tunnels and diffusers; differential equations, entropy equation, Crocco's theorem; moving and reflected shocks, acoustics, characteristics and Riemann invariants, centered expansions, shock tube, steepening; full potential equation; conical flow and Taylor-Maccoll, 3-D marching methods; transonic flow, critical Mach / critical Cp, weak-shock entropy, transonic small-perturbation equation and similarity.

**Known slide errors you must not repeat** (details in `source-issues.md`): weak-shock entropy p. 860 (sign of the second log), shock-polar denominator p. 322 (2/(gamma+1), not (gamma+1)/2), nozzle K p. 466 (divide by the square root), induced Mach number p. 598.

**Benchmark numbers (gamma = 1.4)**
- T*/T0 = 0.8333, p*/p0 = 0.5283, rho*/rho0 = 0.6339; M* -> 2.449; strong-shock M2 -> 0.378, rho2/rho1 -> 6; nu_max = 130.45 deg.
- Normal shock M1 = 3: p2/p1 = 10.33, M2 = 0.475, p02/p01 = 0.328.
- Oblique M1 = 3, theta = 20 deg: beta = 37.76 deg (weak), 82.15 deg (strong); p2/p1 = 3.78, M2 = 1.99, p02/p01 = 0.795.
- Nozzle A/A* = 6: M = 0.097 (subsonic) or 3.368 (supersonic); M = 3: A/A* = 4.23, p0/p = 36.7.
- Prandtl-Meyer: nu(1.5) = 11.91 deg; M1 = 1.5 turned 20 deg -> M2 = 2.207.

## 1. Map of the part (page ranges and dependencies)

| Ch. | Pages | Content |
|---|---|---|
| 1 History and introduction | 5-75 | 6-12 definition of compressible flow (tau, M < 0.3, 5% density change); 13-21 flow regimes (subsonic/transonic/supersonic/hypersonic); 22-47 thermodynamics review (perfect gas, e, h, c_p, c_v, first/second law, entropy, isentropic relations); 48-57 four gas models; 58-66 aerodynamic forces (pressure vs shear, lift, drag, wave drag); 67-71 "modern" compressible flow (high-T gas dynamics, CFD); 72-75 summary |
| 2 Integral conservation equations | 76-135 | 77-83 philosophy (finite CV / infinitesimal element / molecular); 84-89 continuity; 90-100 momentum (+viscous extension p. 98); 101-112 energy (inviscid p. 110, generalized p. 111, enthalpy form p. 112); 113-116 summary and closure; 117-131 application: jet-engine thrust (turbojet, rocket); 132-135 restatement |
| 3 One-dimensional flow | 136-261 | 137-152 1D model and equations (p. 151); 153-163 speed of sound, Mach number; 164-168 reference states (static, sonic, stagnation); 169-184 energy forms, T0, p0, M*; 185-203 normal shock; 204-213 Hugoniot; 214-230 Rayleigh flow (heat addition); 231-247 Fanno flow (friction); 248-253 history; 254-261 summary |
| 4 Oblique shocks and expansion waves | 262-419 | 263-274 Mach waves, mu; 275-303 oblique-shock relations, theta-beta-M, cubic, explicit solution; 304-313 wedge and cone; 314-323 shock polar; 324-334 regular reflection; 335-340 multiple shocks; 341-348 p-theta diagrams; 349-357 opposite-family intersection; 358-366 same-family intersection; 367-373 Mach reflection; 374-381 detached bow shock; 382-387 3-D shock surfaces; 388-400 Prandtl-Meyer; 401-412 shock-expansion theory; 413-419 history/summary |
| 5 Quasi-1D flow | 420-521 | 421-435 governing equations; 436-445 area-velocity; 446-469 isentropic nozzles, choking, backpressure regimes; 470-483 diffusers, wind-tunnel throats and starting; 484-491 free-boundary reflection; 492-501 summary; 502-521 incompressible vs compressible comparison tables |
| 6 Differential conservation equations | 522-585 | conservation form, substantial derivative, non-conservation forms, entropy equation, Crocco's theorem, summary |
| 7 Unsteady wave motion | 586-697 | 587-600 moving normal shocks; 601-611 reflected shock; 612-617 wave-propagation picture; 618-631 acoustic theory; 632-644 finite waves, characteristics, Riemann invariants; 645-669 expansion waves; 670-682 shock tube; 683-691 finite compression waves; 692-697 summary |
| 8 Velocity potential equation | 698-728 | irrotational flow, potential equation (p. 719), incompressible limit, history |
| 9 Three-dimensional flow (slides cite it as "Chapter 13") | 729-832 | conical flow, Taylor-Maccoll, cone at angle of attack, vortical singularity, Moretti / Kutler-Lomax / Fletcher marching, blunt-body time marching, stagnation vs maximum-entropy streamline |
| 10 Transonic flow (slides cite "Chapter 14") | 833-892 | physical aspects (835-855), theory (856-887: weak-shock entropy, potential eq., small-perturbation eq., similarity), summary (888-892) |
| Refs | 893-895 | Anderson 2021; acknowledgments |

Dependencies:
- Ch.1 thermodynamics (isentropic relations, entropy) feeds everything; Ch.2 integral laws are specialized to algebraic form in Ch.3 (explicit statement p. 142, 266).
- Ch.3 sonic/stagnation reference states (pp. 164-184) and normal-shock relations feed Ch.4 (oblique shock = normal shock with M1 -> Mn1, pp. 281, 303), Ch.5 (nozzle shock location, diffusers) and Ch.10 (weak-shock entropy, critical Cp).
- Ch.4 Mach angle (p. 270) -> oblique shock (276) -> theta-beta-M (287) -> polars, reflections, interactions; expansion fan (389) is the isentropic counterpart.
- Ch.6 differential forms and Crocco (573) -> rotational flow behind curved shocks (575) -> Ch.9 vortical singularity (743-747) and Ch.10 justification of potential flow (868). Ch.6 -> Ch.7 (moving shocks, characteristics) -> Ch.8 potential equation -> Ch.10 TSP equation.
- Numbering caveat: the Part outline numbers chapters 1-10, but cross-references inside the slides use Anderson's numbering (Chapter 9 = linearized flow, Chapter 12 = numerical technique, Chapter 13 = 3-D flow, Section 14.3, Section 7.8; pp. 701, 753, 774, 827, 838). Linearized subsonic/supersonic theory and the numerical-techniques chapter are referred to but not part of these slides.

## 2. Core concepts and definitions

- Compressibility tau = -(1/v)(dv/dp), so d rho/rho = tau dp (pp. 7-9); isothermal tau_T (p. 8) vs isentropic tau_s (p. 8). Water tau_T ~ 5e-10 Pa^-1, air ~ 1e-5 Pa^-1, ">four orders of magnitude" (p. 10; ratio 2e4).
- Compressible flow = density varies appreciably. Criteria: M < ~0.3 negligible effect (p. 11); |Delta rho/rho| >~ 0.05 (p. 12); both "guidelines, not boundaries".
- Regimes (pp. 14-21): subsonic M < 1 everywhere (upstream influence, smooth streamlines); transonic mixed, approx 0.8 <~ M_inf <~ 1.2 (p. 18); supersonic M > 1 everywhere (shocks/expansions, no upstream influence); hypersonic M_inf > 5 rule of thumb (p. 21), dissociation/ionization in thin shock layer.
- Perfect gas p = rho R T = n k T (pp. 24-25). R = R_u/M_w; R_u = 8314 J/(kmol K) (printed "kg-mol"), R(air) ~ 287, k = 1.38e-23 J/K (p. 26). van der Waals (p + a/v^2)(v - b) = RT (p. 27).
- Internal energy e, enthalpy h = e + pv; thermally perfect: e = e(T), h = h(T), c_v(T), c_p(T); calorically perfect: constant c_p, c_v, e = c_v T, h = c_p T; slide says valid for air below ~1000 K (p. 30).
- c_p - c_v = R, gamma = c_p/c_v (1.4 air), c_v = R/(gamma-1), c_p = gamma R/(gamma-1) (pp. 31-32).
- First law delta q + delta w = de (p. 33); adiabatic, reversible, isentropic (p. 34); adiabatic does not imply isentropic (p. 37); second law ds >= delta q/T (p. 36).
- Four gas models (pp. 49-57): calorically perfect; thermally perfect (gamma = gamma(T), a^2 = gamma(T) R T); chemically reacting mixture of perfect gases (R_m = sum Y_k R_k, frozen/equilibrium/finite-rate, a_f != a_eq, p. 53); real gas (Z = p/(rho R T), p = p(rho,T), p. 54). Conservation laws and Rankine-Hugoniot jump relations are model independent (p. 55); only the thermodynamic closure changes (p. 56).
- Aerodynamic force: F = -integral p dS + integral tau m dS; lift/drag defined relative to freestream (pp. 59-64); pressure drag vs skin friction; wave drag = pressure drag from shocks (p. 65). Example: D_w = 1269 lb, D_f = 77.1 lb, D = 1346 lb, D_f/D ~ 5.7% (p. 66; checked 77.1/1346 = 5.73%).
- Control-volume philosophy (pp. 80-83): finite CV -> integral equations; infinitesimal element -> differential equations; molecular -> Boltzmann equation. Mass flux rho V.n; momentum flux (rho V.dS) V; E = e + V^2/2.
- 1D flow: properties depend only on x, constant area (p. 140); quasi-1D: A(x) varies slowly (p. 141).
- Speed of sound a^2 = (dp/d rho)_s (p. 159); a = sqrt(gamma R T) (p. 161). Mach number M = V/a measures directed vs random molecular energy: (V^2/2)/e = gamma(gamma-1) M^2/2 (p. 163; [verified]). Kinetic-theory a/c_bar = sqrt(gamma pi/8) = 0.74 (p. 162).
- Reference states (pp. 165-168): static; sonic (adiabatic to M = 1; a*, T*); stagnation (isentropic to rest; T0, p0, rho0). M* = V/a*.
- Entropy generation, stagnation-pressure loss, irreversibility: s2 - s1 = -R ln(p02/p01) when T02 = T01 (p. 202).
- Mach wave: infinitesimal disturbance envelope, sin mu = 1/M (p. 270). Oblique shock: finite compression, beta > mu (p. 272); weak/strong branches; theta_max; detachment (p. 288).
- Shock polar (hodograph), sonic circle (p. 318), p-theta diagram (p. 342), slip line (contact discontinuity) with p and flow direction continuous (pp. 351-352).
- Prandtl-Meyer function nu(M) (p. 395); shock-expansion theory (p. 402); wave drag (pp. 311, 405-406).
- Choking, area ratio A/A*, backpressure regimes, overexpanded/underexpanded jets (pp. 447-468); first/second throats, starting, diffuser efficiency eta_D (pp. 478-483).
- Substantial derivative D/Dt = d/dt + V.grad (p. 540); conservation vs non-conservation form (p. 561); homentropic flow (p. 566); Crocco's theorem (p. 573).
- Wave velocity w vs particle velocity u (p. 617); acoustic vs finite waves (p. 636); characteristics C+/C-; Riemann invariants; simple wave vs non-simple wave (p. 652); centered expansion; steepening (p. 686).
- Potential flow: irrotational V = grad Phi (p. 711); full potential equation (p. 719); perturbation potential, transonic small-perturbation (TSP) equation, similarity parameter K (pp. 873-880).
- Conical flow dq/dr = 0 (p. 735); Taylor-Maccoll (p. 737); cross-flow stagnation point, vortical singularity, entropy layer (pp. 745-748); embedded shocks (p. 749); stagnation streamline vs maximum-entropy streamline (pp. 821-825).
- Transonic: critical Mach number, critical Cp, drag divergence, shock-boundary-layer interaction (pp. 842-852).

## 3. Key equations sheet (verified)

### 3.1 Thermodynamics (pp. 24-47)
| Equation | Page | Assumptions |
|---|---|---|
| p = rho R T | 24 | perfect gas |
| c_p - c_v = R; c_v = R/(gamma-1); c_p = gamma R/(gamma-1) | 31-32 | thermally/calorically perfect |
| T ds = de + p dv = dh - v dp | 38-39 | reversible path between equilibrium states; valid as state relation |
| s2 - s1 = c_p ln(T2/T1) - R ln(p2/p1) = c_v ln(T2/T1) + R ln(v2/v1) | 41 | calorically perfect |
| p2/p1 = (rho2/rho1)^gamma = (T2/T1)^(gamma/(gamma-1)) | 46 | isentropic, calorically perfect (never across a shock) |
| Thermally perfect: s2-s1 = integral c_p(T)/T dT - R ln(p2/p1) | 40 | |
| Reacting mix: p = rho R_m T, R_m = R_u/W; dh = c_p,f dT + sum h_k dY_k | 52 | |
| Real gas: Z = p/(rho R T) | 54 | |

### 3.2 Integral conservation laws (pp. 89, 97, 110-112, 114-115)
- Mass: integral_V (d rho/dt) dV + integral_S rho V.dS = 0 (p. 89).
- Momentum (inviscid, fixed CV): integral_V d(rho V)/dt dV + integral_S (rho V.dS) V = integral_V rho f dV - integral_S p dS (p. 97). Viscous extension adds integral_S tau.n dS (p. 98).
- Energy (inviscid): d/dt integral rho(e+V^2/2) dV + integral rho(e+V^2/2) V.dS = integral rho q_dot dV - integral p V.dS + integral rho f.V dV (p. 110); enthalpy form: surface term rho(h+V^2/2)V.dS (p. 112).
- Thrust: T = m_e V_e - m_i V_inf + (p_e - p_inf) A_e (p. 126). Turbojet m_e = (1+f) m_i (p. 128). Examples: T = 5.24e4 N (p. 129, [verified] 52 380 N); rocket T = m_e V_e + (p_e - p_inf)A_e = 4.074e5 N (p. 131, [verified]).

### 3.3 1D constant-area flow (pp. 144-152)
rho1 u1 = rho2 u2; p1 + rho1 u1^2 = p2 + rho2 u2^2; h1 + u1^2/2 + q = h2 + u2^2/2 (p. 151). Assumptions: steady, 1D, constant area, negligible body force/friction/shaft work; heat only through q.

### 3.4 Sound, Mach, reference relations (pp. 154-184)
- Weak wave: a d rho + rho da = 0 (p. 156, legibly printed "a = -rho da/d rho"), dp = -2 rho a da - a^2 d rho (p. 157) => a^2 = dp/d rho (p. 158); isentropic => a = sqrt(gamma R T) (p. 161).
- a*^2 = [2 a^2 + (gamma-1) u^2]/(gamma+1) (p. 172). a*^2/a0^2 = 2/(gamma+1).
- T0 = T + u^2/(2c_p); T0/T = 1 + ((gamma-1)/2) M^2 (p. 175); p0/p = [1+((gamma-1)/2)M^2]^(gamma/(gamma-1)); rho0/rho = [..]^(1/(gamma-1)) (p. 176-177). T0 relation needs only adiabatic; p0, rho0 need isentropic reference process. They are defined locally and do not require the actual flow to be isentropic (p. 177).
- Sonic/stagnation: T*/T0 = 2/(gamma+1) = 0.8333; p*/p0 = [2/(gamma+1)]^(gamma/(gamma-1)) = 0.528; rho*/rho0 = [2/(gamma+1)]^(1/(gamma-1)) = 0.634 (p. 179, [verified]).
- M*^2 = (gamma+1) M^2/[2+(gamma-1)M^2] (p. 181); M* -> sqrt((gamma+1)/(gamma-1)) = 2.449 (air) as M -> inf.

### 3.5 Normal shock (pp. 188-203, 256-257), calorically perfect
- Prandtl: u1 u2 = a*^2, so M1* M2* = 1 (pp. 190-191). The printed derivation (p. 190) is legible and correct [verified].
- M2^2 = [1+((gamma-1)/2)M1^2]/[gamma M1^2 - (gamma-1)/2] (p. 192); M2 -> sqrt((gamma-1)/(2 gamma)) = 0.378 (p. 193).
- rho2/rho1 = u1/u2 = (gamma+1)M1^2/[2+(gamma-1)M1^2] (p. 194); max (gamma+1)/(gamma-1) = 6 (p. 198).
- p2/p1 = 1 + (2 gamma/(gamma+1))(M1^2 - 1) (p. 195). T2/T1 = (p2/p1)(rho1/rho2) (p. 196).
- T02 = T01 (p. 201); p02/p01 = exp[-(s2-s1)/R] < 1 (p. 202). Example M1 = 3: p2/p1 = 10.33, M2 = 0.475, p02/p01 = 0.328 (pp. 473-475, [verified]).
- Valid for any gas (pp. 188, 208): Hugoniot e2 - e1 = (p1+p2)(v1-v2)/2 (p. 207); Rayleigh line (p2-p1)/(v2-v1) = -G^2 = -(u1/v1)^2 (p. 210); perfect-gas Hugoniot p2/p1 = [(gamma+1)v1 - (gamma-1)v2]/[(gamma+1)v2 - (gamma-1)v1] (p. 212) and v2/v1 = [(gamma-1)p2+(gamma+1)p1]/[(gamma+1)p2+(gamma-1)p1] (p. 213).
- Weak limit M1 -> 1: Mach wave; Hugoniot and isentrope tangent at upstream state (p. 211).

### 3.6 Rayleigh flow, constant area with heat addition (pp. 215-230)
q = c_p(T02 - T01) (p. 217). p2/p1 = (1+gamma M1^2)/(1+gamma M2^2) (p. 218). T2/T1 = [(1+gamma M1^2)/(1+gamma M2^2)]^2 (M2/M1)^2 (p. 219). rho2/rho1 = (1+gamma M2^2)M1^2/[(1+gamma M1^2)M2^2] (p. 220). p02/p01 (p. 221), T02/T01 (p. 222).
Sonic reference (p. 225-226): p/p* = (1+gamma)/(1+gamma M^2); T/T* = M^2[(1+gamma)/(1+gamma M^2)]^2; rho/rho* = (1+gamma M^2)/((1+gamma)M^2); p0/p0* = [(1+gamma)/(1+gamma M^2)] [(2+(gamma-1)M^2)/(gamma+1)]^(gamma/(gamma-1)); T0/T0* = (gamma+1)M^2[2+(gamma-1)M^2]/(1+gamma M^2)^2. q_max = c_p(T0* - T01) (p. 230). T maximum at M = 1/sqrt(gamma) (p. 227). Assumptions: steady, 1D, constant area, no friction.

### 3.7 Fanno flow, adiabatic constant area with friction (pp. 232-247)
- Differential: dp + rho u du = -(4 tau_w/D) dx; tau_w = (1/2) rho u^2 f (p. 236) [Fanning convention: the factor 4 f/D is the Darcy-type term 4 f dx/D = f_Darcy dx/D].
- (M^2-1) du/u = -(gamma M^2/2)(4 f dx/D) (p. 238); 4 f dx/D = 4(1-M^2) dM/[gamma M^3 (2+(gamma-1)M^2)] (p. 238).
- Integrated (p. 239): integral (4f/D)dx = [-1/(gamma M^2) - ((gamma+1)/(2 gamma)) ln(M^2/(1+((gamma-1)/2)M^2))] from M1 to M2. [verified by differentiation; it is correct as printed.]
- T2/T1 = [2+(gamma-1)M1^2]/[2+(gamma-1)M2^2] (p. 240); p1/p2 = (M2/M1)[(2+(gamma-1)M2^2)/(2+(gamma-1)M1^2)]^(1/2) (p. 240); p01/p02 (p. 241).
- Sonic reference (pp. 242-243): T/T* = (gamma+1)/(2+(gamma-1)M^2); p/p* = (1/M)[(gamma+1)/(2+(gamma-1)M^2)]^(1/2); rho/rho* = (1/M)[(2+(gamma-1)M^2)/(gamma+1)]^(1/2); p0/p0* = (1/M)[(2+(gamma-1)M^2)/(gamma+1)]^((gamma+1)/(2(gamma-1))) >= 1.
- 4 f_bar L*/D = (1-M^2)/(gamma M^2) + ((gamma+1)/(2 gamma)) ln[(gamma+1)M^2/(2+(gamma-1)M^2)] (p. 244). Friction drives M -> 1 (pp. 245-246), T0 constant, p0 falls.

### 3.8 Oblique shocks (pp. 276-303)
- u1 = V1 sin beta, w1 = V1 cos beta; w1 = w2 (p. 278); u2 = V2 sin(beta - theta); Mn1 = M1 sin beta (p. 281); normal-shock relations with Mn1: rho2/rho1, p2/p1 (p. 282), T2/T1 = [2 gamma Mn1^2 - (gamma-1)][(gamma-1)Mn1^2+2]/[(gamma+1)^2 Mn1^2] (p. 283), Mn2^2 = [1+((gamma-1)/2)Mn1^2]/[gamma Mn1^2 - (gamma-1)/2], M2 = Mn2/sin(beta-theta).
- tan(beta-theta)/tan beta = rho1/rho2 (p. 285).
- theta-beta-M: tan theta = 2 cot beta (M1^2 sin^2 beta - 1)/[M1^2(gamma + cos 2 beta) + 2] (p. 287) [verified]. Range mu < beta <= 90 deg; theta = 0 at both ends; theta_max in between (p. 288).
- Cubic (p. 298): A t x^3 - (M1^2-1) x^2 + B t x + 1 = 0, x = tan beta, t = tan theta, A = 1+((gamma-1)/2)M1^2, B = 1+((gamma+1)/2)M1^2 [verified]. Three real roots for theta < theta_max; one negative (product of roots = -1/(A t) < 0); smaller positive root weak, larger strong (p. 299).
- Explicit solution (pp. 300-301): tan beta = [M1^2 - 1 + 2 lambda cos((4 pi delta + arccos chi)/3)]/(3 A tan theta), lambda = sqrt((M1^2-1)^2 - 3 A B tan^2 theta), chi = [(M1^2-1)^3 - 9 A (1 + ((gamma-1)/2) M1^2 + ((gamma+1)/4) M1^4) tan^2 theta]/lambda^3; delta = 0 strong, delta = 1 weak. [verified: M1 = 3, theta = 20 deg gives 82.15 deg (delta = 0) and 37.76 deg (delta = 1).] The slide's text (p. 301) prints the (gamma+1)/4 M1^4 term fully; the third factor is not B.
- Examples verified (p. 291): M1 = 3, theta = 20 deg, beta = 37.8 deg (exact 37.76), Mn1 = 1.839, p2/p1 ~ 3.78 (printed 3.783), M2 = 1.988, p02/p01 = 0.7948, T02 = 806.4 K.

### 3.9 Wedge, cone, polar, reflection, multiple shocks (pp. 305-340)
- Wedge: uniform downstream flow; surface pressure = post-shock p2 (p. 305). Cone: nonuniform downstream, surface p_s != p2 (p. 306); 3-D relieving effect: M = 2, half-angle 20 deg: wedge beta ~ 53 deg, cone ~ 37 deg (p. 307; wedge 53.4 deg [verified]).
- Cp = (p - p_inf)/q_inf; q_inf = (gamma/2) p_inf M^2; wedge Cp = [2/(gamma M1^2)](p2/p1 - 1) (p. 309); M1 = 3, theta = 15 deg: beta 32.2 deg, p2/p1 = 2.82, Cp = 0.289 (p. 310, [verified]).
- Wedge wave drag D' = 2c(p2-p1) tan theta; cd = 2 Cp tan theta = [4/(gamma M1^2)](p2/p1-1) tan theta = 0.155 (pp. 311-312, [verified]); with base pressure cd = [4/(gamma M1^2)](p2/p1 - pB/p1) tan eps (p. 412; pB/p1 = 0.639 gives 0.186 [verified]).
- Hodograph: V_x, V_y; normalized by a*; characteristic Mach number conserved a* across shock (p. 317). Sonic circle (Vx/a*)^2 + (Vy/a*)^2 = 1 (p. 318). Polar (p. 322) **[reconstructed]**: Y^2 = (A - X)^2 (A X - 1) / [ (2/(gamma+1)) A^2 - A X + 1 ], X = Vx/a*, Y = Vy/a*, A = M1* (the slide prints the coefficient as (gamma+1)/2; see `source-issues.md`). Verified numerically at M1 = 3, theta = 20 deg. Intersections with a ray at angle theta: weak (smaller beta), strong; tangency = theta_max (pp. 319-320). Point A: Mach wave, beta = mu; point E: normal shock (p. 321). M* max = sqrt((gamma+1)/(gamma-1)) (p. 323).
- Regular reflection: wall condition V.n_w = 0; second shock turns flow by theta again; Phi = beta2 - theta != beta1 (p. 329). Example M1 = 2.8, theta = 16 deg: beta1 ~ 35 deg, Mn1 ~ 1.6, M2 = 2.053, beta2 = 45.5 deg, M3 = 1.45, p3/p1 = 6.54 (printed; recomputed 6.6), T3 = 932 R (pp. 330-332). Extra wall corner: theta_r = theta1 + theta2; M1 = 3, 14 deg + 10 deg: beta2 = 52.5 deg, M3 = 1.28 (p. 333, [verified 52.4 deg, 1.284]).
- Multiple shocks: p0N+1/p01 = product of p0,i+1/p0,i; Delta s = -R ln(p0 ratio) (p. 337). Example M1 = 2.8 -> 1.45: two 16 deg shocks p03/p01 = 0.8952 x 0.9420 = 0.843; single shock theta = 27.7 deg, 0.6511 (p. 338; recomputed single ~0.648 at M3 = 1.435).
- Mach reflection when theta_max(M2) < theta < theta_max(M1) (p. 369).

### 3.10 Prandtl-Meyer and shock-expansion (pp. 389-412)
- dtheta = sqrt(M^2-1) dV/V (p. 392; from tan mu = 1/sqrt(M^2-1) and dV/V = tan mu dtheta).
- dV/V = dM/M /(1+((gamma-1)/2)M^2) => dnu/dM = sqrt(M^2-1)/(M[1+((gamma-1)/2)M^2]) (p. 395).
- nu(M) = sqrt((gamma+1)/(gamma-1)) arctan sqrt(((gamma-1)/(gamma+1))(M^2-1)) - arctan sqrt(M^2-1), nu(1) = 0 (p. 395, [verified]; the argument is M^2 - 1).
- theta2 - theta1 = nu(M2) - nu(M1) (p. 396). Isentropic T2/T1 = F(M1)/F(M2), p2/p1 = [F(M1)/F(M2)]^(gamma/(gamma-1)), rho2/rho1 = [..]^(1/(gamma-1)), F = 1+((gamma-1)/2)M^2 (p. 397).
- nu_max = (pi/2)[sqrt((gamma+1)/(gamma-1)) - 1] = 130.45 deg (air) (p. 398, [verified]).
- Example (p. 399): M1 = 1.5, p1 = 1700 lb/ft^2, T1 = 460 R, 20 deg: nu1 = 11.91 deg [verified 11.905], nu2 = 31.91 deg, M2 = 2.207 [verified], p2 = 577.3, T2 = 337.9 R, p0 = 6241, T0 = 667.
- Diamond airfoil: D' = 2(p2-p3) l sin eps = (p2 - p3) t, L = 0 (pp. 404-405). Flat plate at angle alpha: L' = (pl - pu) c cos alpha, D' = (pl - pu) c sin alpha, cd/cl = tan alpha (pp. 407-408). Trailing edge: p4(Phi) = p5(Phi), delta = alpha + Phi, example M = 3, alpha = 20 deg, Phi ~ 0.7 deg (p. 410).

### 3.11 Quasi-1D flow (pp. 421-521)
- rho u A = const (p. 425); momentum p1 A1 + rho1 u1^2 A1 + integral p dA = p2 A2 + rho2 u2^2 A2 (p. 426); h + u^2/2 = h0 (p. 428); differential: d rho/rho + du/u + dA/A = 0, dp + rho u du = 0, dh + u du = 0, ds = 0 for smooth flow (p. 435).
- Area-velocity dA/A = (M^2 - 1) du/u (p. 439); general gases if a is the local isentropic sound speed (p. 445). Throat at M = 1 requires dA/dx = 0 (p. 442).
- A/A* = (1/M)[(2/(gamma+1))(1+((gamma-1)/2)M^2)]^((gamma+1)/(2(gamma-1))) (p. 450); equivalent (A*/A)^2 = M^2/[..]^((gamma+1)/(gamma-1)) (p. 450, printed correctly). Two roots for A/A* > 1 (p. 451).
- T/T0, p/p0, rho/rho0 = F^-1, F^(-gamma/(gamma-1)), F^(-1/(gamma-1)) (p. 453).
- Example: gamma = 1.4, p0 = 10 atm, T0 = 300 K, A/A* = 6: subsonic M = 0.097, p = 9.94 atm, T = 299.4 K, u = 33.6 m/s; supersonic M = 3.368, p = 0.158 atm, T = 91.8 K, u = 646 m/s (p. 454; [verified] with R = 287).
- m_max = rho* a* A_t = p0 A_t sqrt(gamma/(R T0)) (2/(gamma+1))^((gamma+1)/(2(gamma-1))) (p. 457); mass-flux function maximal at M = 1 (p. 459); p*/p0 = 0.528 (p. 458).
- Shock in nozzle: p01 A*1 = p02 A*2, A*2/A*1 = p01/p02 > 1 (p. 463); K = p_e A_e/(p01 A_t) (p. 466) **[reconstructed]**: K = (1/Me)(2/(gamma+1))^((gamma+1)/(2(gamma-1))) / sqrt(1+((gamma-1)/2) Me^2) (slide prints the square root multiplying; see `source-issues.md`).
- Wind tunnel (pp. 472-475): Me = 3: A/A* = 4.23, p0/pe = 36.7 -> p0 = 36.7 atm without diffuser; 3.55 atm with exit normal shock; 3.04 atm with subsonic diffuser (p02/p2 = 1.17 at M2 = 0.475). eta_D = (p0d/p0)_actual/(p02/p01)_NS (p. 478). A_t2/A_t1 = p01/p02 (p. 480); starting needs larger second throat (pp. 482-483).
- Free boundary: p_jet = p_inf; shock reflects as expansion, expansion as compression (pp. 486-489); solid wall: compression -> compression.

### 3.11b Pitot measurement and incompressible-vs-compressible comparison (pp. 502-521)
- Model classes (p. 502): 1-D constant area (A const), quasi-1-D (A = A(x)), multidimensional. Constant-area steady smooth flow: (1 - M^2) du/u = 0, so the smooth solution is uniform (a uniform sonic solution is also possible) (p. 503).
- Area-velocity: dA/A = -du/u - d rho/rho = (M^2 - 1) du/u, with d rho/rho = -M^2 du/u; M -> 0 recovers dA/A = -du/u (p. 505). Subsonic: velocity change dominates density change; supersonic: density change dominates; balance at M = 1 (p. 506). Smooth acceleration always has dp = -rho u du < 0 (p. 506).
- Diffusers (p. 510): subsonic diffuser diverges, supersonic diffuser converges; real deceleration through M = 1 usually involves a shock and total-pressure loss.
- Low-speed tunnel: u2 = sqrt(2(p1 - p2)/(rho[1 - (A2/A1)^2])) (p. 511); supersonic tunnel needs a sonic throat and a diffuser with p0,out < p0,in (p. 511).
- **Pitot (p. 512).** Incompressible: p0 = p + rho u^2/2, u = sqrt(2(p0 - p)/rho). Compressible isentropic: p0/p = (1 + ((gamma-1)/2) M^2)^(gamma/(gamma-1)), hence M^2 = (2/(gamma-1))[(p0/p)^((gamma-1)/gamma) - 1] (subsonic only); p0 - p ~ rho u^2/2 at low M. Supersonic: a bow shock stands ahead of the probe, so the measured pressure is the total pressure behind a normal shock and must be related to the upstream state by shock relations (p. 512). [Not on the slide, standard Rayleigh Pitot formula: p02/p1 = [(gamma+1)^2 M1^2/(4 gamma M1^2 - 2(gamma-1))]^(gamma/(gamma-1)) (1 - gamma + 2 gamma M1^2)/(gamma+1); 5.640 at M1 = 2, 12.06 at M1 = 3, gamma = 1.4, recomputed.]
- Potential flow (p. 513): incompressible lap phi = 0 (linear, elliptic, superposition); compressible steady div(rho grad phi) = 0 is nonlinear and changes type: elliptic (subsonic), hyperbolic (supersonic), degenerate (sonic).
- Comparison tables (pp. 514-521), useful for tutoring: 1-D steady (p. 514): incompressible u const, compressible rho u const, energy p + rho u^2/2 vs h + u^2/2 = h0, neither can accelerate smoothly in a constant-area duct. 1-D unsteady (p. 515): only the compressible model carries acoustic waves at u +- a, steepening, shocks and shock entropy. Physical summary (p. 516): characteristic speeds u - a, u, u + a; pressure enforces incompressibility vs drives acoustic motion. Quasi-1-D (pp. 517-519): converging duct accelerates incompressible and subsonic flow but decelerates supersonic flow; in a supersonic converging duct p, rho, T rise; throat = maximum u on the subsonic branch, minimum u on the supersonic branch. Choking (p. 520): m_max = rho* a* A_t fixed for given p0, T0, A_t; two branches for A/A* > 1; shock gives p, rho, T up, s2 > s1, p02 < p01. Mechanisms (p. 521): subsonic density response small relative to du/u, supersonic large.

### 3.12 Differential forms (pp. 524-585)
- d rho/dt + div(rho V) = 0; d(rho V)/dt + div(rho V (x) V + p I) = rho f; d(rho E)/dt + div[(rho E + p)V] = rho q_dot + rho f.V (pp. 527, 532, 534). Closure calorically perfect: p = (gamma-1)[rho E - rho|V|^2/2] (p. 536).
- Non-conservation: D rho/Dt + rho div V = 0; rho DV/Dt = -grad p + rho f; rho De/Dt = -p div V + rho q_dot (pp. 547-554); rho Dh/Dt = Dp/Dt + rho q_dot; rho Dh0/Dt = dp/dt + rho q_dot + rho f.V (p. 557). Steady adiabatic: h0 constant along streamlines (p. 559).
- Ds/Dt = 0 (smooth inviscid adiabatic) (p. 564); steady: V.grad s = 0 (p. 565).
- Crocco: T grad s = grad h0 - V x omega + dV/dt (p. 572); steady: V x omega = grad h0 - T grad s (p. 573). Entropy gradients (curved shocks) => vorticity (p. 575).

### 3.13 Unsteady waves (pp. 587-697)
- Moving shock (shock frame): rho1 W = rho2 (W - up); p1 + rho1 W^2 = p2 + rho2 (W-up)^2; h1 + W^2/2 = h2 + (W-up)^2/2 (p. 591). Ms = W/a1 = sqrt(1 + ((gamma+1)/(2 gamma))(P-1)), P = p2/p1 (p. 596; the radical covers the whole "1 + ..."). rho2/rho1 = [(gamma+1)P+(gamma-1)]/[(gamma-1)P+(gamma+1)], T2/T1 = P[(gamma-1)P+(gamma+1)]/[(gamma+1)P+(gamma-1)] (p. 595). up = W(1-rho1/rho2) = (a1/gamma)(P-1) sqrt(2 gamma/[(gamma+1)P+(gamma-1)]) (p. 597). h02 - h01 = W up: h0 not conserved in lab frame (p. 599; dp/dt != 0, p. 600).
- Induced Mach number Mp = up/a2 **[reconstructed]**: Mp = (P-1) sqrt(2)/sqrt(gamma P [(gamma-1)P+gamma+1]) -> sqrt(2/(gamma(gamma-1))) = 1.89 (air) as P -> inf (limit as printed on p. 598; the slide's closed forms are inconsistent, see `source-issues.md`).
- Reflected shock (pp. 607-610): rho2(WR+up) = rho5 WR, etc.; up/a2 = (2/(gamma+1))(MR - 1/MR); MR^2 - ((gamma+1)/2) K MR - 1 = 0, K = up/a2; WR = MR a2 - up. Example (p. 611): T1 = 300 K -> T2 = 786.9 K (corresponds to P = 10, gamma = 1.4) -> T5 ~ 1393 K (recomputed 1388 K); reflected rise exceeds incident.
- Linearized acoustics (pp. 625-631): d(Delta rho)/dt + rho_inf d(Delta u)/dx = 0; rho_inf d(Delta u)/dt + a_inf^2 d(Delta rho)/dx = 0; wave equation d2/dt2 = a_inf^2 d2/dx2; Delta rho = F(x - a t) + G(x + a t); Delta u = +/- Delta p/(rho a) for right/left running. Assumptions |Delta rho/rho| << 1, |Delta u/a| << 1 (p. 624).
- Finite waves (pp. 634-644): w = u +/- a; C+: dx/dt = u + a, du + dp/(rho a) = 0; C-: dx/dt = u - a, du - dp/(rho a) = 0; J+/- = u +/- 2a/(gamma-1) constant on C+/- (p. 643); u = (J+ + J-)/2, a = ((gamma-1)/4)(J+ - J-) (p. 644).
- Centered expansion (pp. 653-659): a = a4 - ((gamma-1)/2)u; x/t = ((gamma+1)/2) u - a4; u = 2(a4 + x/t)/(gamma+1); a = (2 a4 - (gamma-1)x/t)/(gamma+1); T/T4 = (a/a4)^2, p/p4 = (a/a4)^(2 gamma/(gamma-1)), rho/rho4 = (a/a4)^(2/(gamma-1)); valid -a4 <= x/t <= u3 - a3.
- Shock tube (pp. 671-681): contact surface p2 = p3, u2 = u3; u3 = (2 a4/(gamma4-1))[1 - (p3/p4)^((gamma4-1)/(2 gamma4))] (p. 674); implicit relation for P with D = p4/p1: (a1/gamma1)(P-1) sqrt(2 gamma1/[(gamma1+1)P+gamma1-1]) = (2 a4/(gamma4-1))[1-(P/D)^((gamma4-1)/(2 gamma4))] (p. 676); D = P[1 - (gamma4-1) a1 (P-1)/(a4 sqrt(2 gamma1[(gamma1+1)P+gamma1-1]))]^(-2 gamma4/(gamma4-1)) (p. 676, [verified]). Bracket 1 < P < D with F(1) < 0, F(D) > 0 (p. 677). Region 3: T3/T4 = (P/D)^((gamma4-1)/gamma4) etc. (p. 679). High a4 (light, hot driver) gives stronger shock (p. 681).
- Steepening (pp. 686-688): simple right-running wave a = a_inf + ((gamma-1)/2)u, w = a_inf + ((gamma+1)/2)u, du/dx = u0'/(1 + ((gamma+1)/2) u0' t), t_s = -2/[(gamma+1) min u0'] [verified].

### 3.14 Potential flow (pp. 698-728)
- Steady inviscid irrotational: dp = -rho V dV (p. 707, 709). div(rho grad Phi) = 0 (p. 712). With a^2 = (dp/d rho)_s: (a^2 - Phi_x^2)Phi_xx + (a^2 - Phi_y^2)Phi_yy + (a^2 - Phi_z^2)Phi_zz - 2Phi_x Phi_y Phi_xy - 2 Phi_x Phi_z Phi_xz - 2 Phi_y Phi_z Phi_yz = 0 (p. 719), a^2 = a0^2 - ((gamma-1)/2)|grad Phi|^2 (p. 718). a -> infinity gives Laplace (p. 721). Exact for smooth, steady, isentropic, irrotational flow; no small-disturbance assumption.

### 3.15 Conical and 3-D flow (pp. 730-832)
- Taylor-Maccoll (p. 737): ((gamma-1)/2)(V_max^2 - V_r^2 - V_theta^2)(2 V_r + V_theta cot theta + dV_theta/d theta) - V_theta (V_r V_theta + V_theta dV_theta/d theta) = 0, V_theta = dV_r/d theta, V_max^2 = 2 h0, V_theta(theta_c) = 0 (axisymmetric, alpha = 0 only).
- Conical entropy relation V_theta (ds/d theta) + (V_phi/sin theta)(ds/d phi) = 0; projected streamline d phi/d theta = V_phi/(V_theta sin theta) (pp. 757-759).
- Cross-flow Mach number M_cf = sqrt(V_theta^2+V_phi^2)/a; M_cf > 1 allows embedded shocks (p. 749).
- Marching numerics (pp. 767-784): Moretti radial marching, MacCormack predictor-corrector (p. 770), eta = (theta - theta_c)/(theta_s - theta_c) (p. 772); Kutler-Lomax conservation form (shock capturing); blunt-body time marching with zeta = (z - b(r))/delta (p. 795), P = ln p, R = ln rho, psi = P - gamma R (p. 798).

### 3.16 Transonic (pp. 833-892)
- Linear theory: Prandtl-Glauert Cp = Cp0/sqrt(1-M^2), supersonic Cp = 2 theta/sqrt(M^2-1); both singular at M = 1 (p. 837).
- Critical Cp: Cp,cr = (2/(gamma M_inf^2)){[(1+((gamma-1)/2)M_inf^2)/((gamma+1)/2)]^(gamma/(gamma-1)) - 1} (p. 843; consistent with Cp,cr(M_inf = 1) = 0).
- Weak-shock entropy (pp. 860-866): with m = M1^2 - 1, A = 2 gamma/(gamma+1), B = (gamma-1)/(gamma+1): Delta s/R = (1/(gamma-1)) ln(1+Am) + (gamma/(gamma-1)) ln(1+Bm) - (gamma/(gamma-1)) ln(1+m) (p. 862, correct); first- and second-order coefficients vanish; Delta s/R = [2 gamma/(3(gamma+1)^2)] m^3 + O(m^4) (p. 866, [verified]).
- TSP: (1 - M_inf^2) phi_xx + phi_yy + phi_zz = ((gamma+1) M_inf^2 / V_inf) phi_x phi_xx (p. 873). Scaling tau = b/c, y,z ~ c tau^(-1/3), phi_x/V_inf ~ tau^(2/3) (p. 875); K = (1-M_inf^2)/tau^(2/3); [K - (gamma+1) phi_bar_x] phi_bar_xx + phi_bar_yy + phi_bar_zz = 0 (p. 879); Cp ~ -2 phi_x/V_inf so Cp/tau^(2/3) = -2 phi_bar_x (p. 882). Similarity: equal K => same nondimensional solutions (p. 881). Limits: tau << 1, small alpha, |M-1| << 1, weak shocks (p. 883).

## 4. Derivation logic and physical insight

1. Compressibility to Mach number (pp. 7-12). d rho/rho = tau dp; the relevant pressure change is of order rho V^2, so d rho/rho ~ M^2 (slide gives the M < 0.3 criterion, ~5% density change). Insight: Mach number is the control parameter, not speed.
2. Isentropic relations (pp. 40-47). T ds = dh - v dp with v = RT/p gives ds = c_p dT/T - R dp/p; setting ds = 0 and c_p/R = gamma/(gamma-1) yields p/p^ratio laws. Insight: valid only where adiabatic and reversible (outside boundary layers, away from shocks).
3. Integral laws to 1D algebra (pp. 144-151). Apply mass, momentum, energy to a CV between stations with zero side-wall flux and area A1 = A2; the common area cancels. Insight: the three relations hold for any gas, so shocks and heating are treated without internal detail.
4. Speed of sound (pp. 154-163). Stationary weak wave: continuity gives a d rho = -rho da, momentum dp = -2 rho a da - a^2 d rho; eliminating da gives a^2 = dp/d rho. The process is adiabatic reversible (weak, no dissipation), so derivative at constant s; Newton's isothermal assumption gave 979 ft/s (too low), Laplace corrected with isentropic (p. 249-250).
5. Stagnation and sonic references (pp. 164-184). Energy h + u^2/2 = const; set u = 0 -> T0; set u = a -> a*. T0 needs an adiabatic path only, p0 needs an isentropic one. M* is bounded (sqrt 6 in air), useful for shock polars.
6. Normal shock (pp. 186-203). Three conservation laws; subtract/eliminate to get Prandtl u1 u2 = a*^2; then the density jump = M1*^2 (p. 194); pressure from momentum; T from p = rho R T. Second law selects M1 > 1 (p. 199). Entropy is produced inside the shock by steep gradients activating viscosity and conduction (p. 200) even though the jump relations contain neither. T0 constant but p0 drops.
7. Hugoniot (pp. 205-213). Eliminate u1, u2 using continuity and momentum from the energy equation: e2 - e1 = mean pressure x (v1 - v2). Intersect with the Rayleigh line to find the downstream state; Hugoniot lies above the isentrope for finite compression (p. 211): same pressure rise needs less compression; shock compression is irreversible.
8. Rayleigh flow (pp. 215-230). Heat changes T0; momentum written with rho u^2 = gamma p M^2 gives p2/p1 depending only on M1, M2; energy gives T0 ratio; heat drives M -> 1 from both sides; maximum entropy at sonic point = thermal choking, q_max = c_p(T0* - T01).
9. Fanno flow (pp. 232-247). Friction term from wall shear enters momentum; adiabatic means T0 constant; differential relations give (M^2 - 1) du/u = -(gamma M^2/2)(4 f dx/D); integrate to get 4 f L*/D; friction drives M -> 1; maximum entropy at the sonic point.
10. Oblique shock (pp. 276-299). Resolve into normal and tangential components; pressure acts only normal to the shock, so w1 = w2; normal components obey normal-shock equations; geometry (velocity triangles, tan(beta - theta)/tan beta = rho1/rho2) links turning to compression; eliminating produces theta-beta-M; setting x = tan beta gives a cubic that explains two branches and a merge at theta_max.
11. Why Mach waves, expansions and shocks differ (pp. 265-274, 389-400). A supersonic source outruns its own disturbances, so influence is confined to the Mach cone. Compression: disturbances converge, beta > mu, coalesce into a shock. Expansion: disturbances spread into a fan of Mach waves; each wave turns the flow by dtheta = sqrt(M^2-1) dV/V (velocity triangle at the Mach angle); integrating with dV/V in terms of M gives nu(M); isentropic so T0, p0 unchanged.
12. Reflection and interaction (pp. 324-373). Boundary conditions: wall requires direction fixed (V.n = 0), free boundary requires pressure fixed (p = p_inf); slip lines require p and flow direction continuous, not entropy. Each wave solved locally with oblique-shock or P-M relations; p-theta diagrams convert it to curve intersections. Mach reflection arises when the reflected shock cannot supply the turning because M2 < M1 and theta_max falls with M.
13. Area-velocity (pp. 437-445). Continuity dA/A = -du/u - d rho/rho; isentropic momentum gives d rho/rho = -M^2 du/u; hence dA/A = (M^2-1) du/u. Subsonic: velocity change dominates density change; supersonic: density change dominates; smooth sonic transition needs a minimum area. Integrating with isentropic relations gives the A/A* relation.
14. Choking and regimes (pp. 455-468). Mass flux maximal at M = 1, so once the throat is sonic the flow rate is fixed at p0, T0, A_t; backpressure only changes downstream: subsonic, choked, internal shock (shock moves out as p_B falls), exit shock, overexpanded, perfectly expanded, underexpanded.
15. Diffuser throat (pp. 479-481). Same mass flow and same T0 at the two sonic throats => A_t2/A_t1 = p01/p02; because total pressure falls (shock/viscous), A_t2 > A_t1.
16. Differential forms and entropy (pp. 524-568). Divergence theorem + arbitrary-volume argument gives local conservation laws; subtracting V.Euler from total energy gives the internal-energy equation; combining with T ds = de + p dv gives Ds/Dt = 0 => entropy constant along streamlines.
17. Crocco (pp. 570-577). T grad s = grad h - grad p/rho; use Euler and (V.grad)V = grad(V^2/2) - V x omega. Insight: a curved shock produces different entropy on different streamlines, so grad s is nonzero downstream even for uniform h0, therefore flow behind curved shocks is rotational.
18. Moving shocks (pp. 588-599). Change frame to shock-fixed; jump conditions identical to stationary shocks with relative velocities u1 = W, u2 = W - up. Induced velocity from the density ratio. Lab-frame stagnation enthalpy changes by W up because dp/dt != 0 (unsteady pressure work).
19. Acoustic wave equation (pp. 619-631). Linearize about rest; eliminate u: wave equation with speed a_inf; Delta u = +/- Delta p/(rho a).
20. Characteristics (pp. 634-644). Multiply pressure equation by 1/(rho a) and add/subtract momentum: combinations along u +/- a reduce PDEs to ODEs; for isentropic perfect gas d p/(rho a) = 2 da/(gamma-1) giving invariants J+/-.
21. Centered expansion (pp. 645-659). Left-running fan into uniform region: J+ uniform, so a = a4 - ((gamma-1)/2)u; C- are straight rays x/t = u - a, hence self-similarity and u = 2(a4 + x/t)/(gamma+1). Reflection from a wall overlaps C+ and C- -> non-simple region needing a characteristic grid (pp. 660-667).
22. Shock tube (pp. 670-681). Wave pattern: shock into driven gas, fan into driver, contact surface; match p and u at the contact; one nonlinear equation for P.
23. Steepening (pp. 683-690). Right-running simple wave: J- uniform => w = a_inf + ((gamma+1)/2)u increases with u; characteristics converge, gradient blows up at t_s; expansion characteristics diverge.
24. Potential equation (pp. 700-721). Irrotational => V = grad Phi; isentropic Euler gives d rho = -(rho/a^2) d(V^2/2) so density gradients expressed through Phi derivatives; energy gives a(Phi). Insight: type changes with M (elliptic subsonic, hyperbolic supersonic, p. 513 / p. 838).
25. Conical flow at angle of attack (pp. 735-760). Conical similarity removes r; alpha != 0 breaks axisymmetry; shock strength varies with phi; entropy gradients (Crocco) give vorticity; streamlines converge on leeward ray; entropy equation degenerates at cross-flow stagnation points => vortical singularity.
26. Transonic scaling (pp. 872-882). Near M = 1 the linear term (1 - M^2) phi_xx is comparable to the nonlinear term, so both retained; stretch y,z by tau^(-1/3), scale phi by tau^(2/3); equations depend only on K.
27. Weak-shock entropy (pp. 859-868). Expand Delta s(m) about m = 0; first-order term (A + gamma B - gamma = 0) and second-order term cancel; third-order remains; justifies isentropic irrotational (potential) transonic models for weak shocks.

## 5. Dimensionless groups, regimes, scaling laws, constants (as given)

- Mach number M = V/a; regimes subsonic < 1 < supersonic; transonic ~0.8-1.2; hypersonic > 5; incompressible criterion M < 0.3 (pp. 11, 18, 21).
- Density change criterion 5% (p. 12).
- gamma = 1.4 (air); R = 287 J/(kg K); R_u = 8314 J/(kmol K); k = 1.38e-23 J/K; a(sea level) = 340.9 m/s = "1117 ft/s" (p. 162); tau_T(air) = 1e-5, tau_T(water) = 5e-10 Pa^-1; calorically perfect air below ~1000 K.
- Mach angle: M = 1.5, 2, 3, 5 -> 41.8, 30, 19.5, 11.5 deg (p. 271).
- Critical ratios (air): T*/T0 = 0.833, p*/p0 = 0.528, rho*/rho0 = 0.634; M*_max = 2.449; M2 (strong shock) -> 0.378; rho2/rho1 -> 6; nu_max = 130.45 deg.
- Rayleigh: T_max at M = 1/sqrt(gamma); Fanno friction parameter 4 f L/D; Fanno/Rayleigh sonic references.
- Oblique shock: Mn1 = M1 sin beta; strength S = p2/p1.
- Pressure coefficient Cp = (p-p_inf)/q_inf; q_inf = (gamma/2) p_inf M^2; cd = [4/(gamma M^2)](p2/p1 - 1) tan theta.
- Wave-drag Cp scaling (transonic): Cp ~ tau^(2/3); K = (1 - M_inf^2)/tau^(2/3); transverse scaling tau^(-1/3).
- Weak shock: Delta s/R ~ [2 gamma/(3(gamma+1)^2)](M1^2 - 1)^3 (third order in shock strength).
- Cross-flow Mach number M_cf; conical similarity variable theta, phi; shock-tube parameters D = p4/p1, P = p2/p1, a1/a4.
- Worked benchmark numbers: M1 = 3, theta = 20 deg: beta = 37.8, p2/p1 = 3.78, M2 = 1.99, p02/p01 = 0.795 (pp. 291-292); M1 = 3 normal shock p2/p1 = 10.33, p02/p01 = 0.328, M2 = 0.475; M = 3 nozzle A/A* = 4.23, p0/p = 36.7; A/A* = 6: M = 0.097 / 3.368; T1 = 300 K reflected shock example.

## 6. Common pitfalls and subtle points emphasized

1. Adiabatic does not imply isentropic (p. 37); isentropic relations cannot cross a shock (pp. 37, 567); entropy rises, p0 falls, T0 conserved (pp. 201-202).
2. Stagnation relations are local references; do not need isentropic flow between points (p. 177). T0 needs only adiabatic, p0 needs isentropic reference. Stagnation temperature is not conserved in Rayleigh flow (p. 217); p0 always decreases in Rayleigh and Fanno flow.
3. Sonic reference quantities for Rayleigh (p. 224) and Fanno (p. 242) differ from the adiabatic sonic state of Section 3.4; each is fixed along its own curve.
4. Normal shock requires M1 > 1; algebra admits M1 < 1 expansion shocks that violate the second law (p. 199).
5. Oblique shock: tangential velocity unchanged (p. 278); Mn2 < 1 but M2 may be supersonic (p. 283); weak solution usually supersonic downstream, strong subsonic (p. 289); no attached solution above theta_max (p. 288); "weak" branch is the one normally seen in external flow (p. 289).
6. Wedge: uniform post-shock flow; cone: curved streamlines, surface pressure != post-shock pressure (p. 306).
7. Reflection is not specular (p. 329): Phi = beta2 - theta != beta1; the second shock sees different M and thermodynamic state.
8. Slip line: p and flow direction are continuous; density, T, entropy, speed jump (pp. 352, 372).
9. Mach reflection arises when theta_max(M2) < theta < theta_max(M1) (p. 369): both shocks individually admissible but regular reflection impossible.
10. Compression shock steepening vs expansion spreading; expansion fans are isentropic (p. 389).
11. dA/A = (M^2-1) du/u reverses at M = 1; subsonic converging accelerates, supersonic diverging accelerates (p. 439). The slide's p. 514 "acceleration not possible" refers to constant area only (p. 514).
12. A/A* has two roots; which one is realized depends on boundary conditions, not geometry alone (p. 451).
13. Choking backpressure is generally not p*; depends on the area ratio (p. 458). After choking, lowering backpressure does not change m (p. 459).
14. Sonic reference area changes across a shock: A*2 = A*1 p01/p02 (p. 463).
15. Diffuser efficiency eta_D can exceed 1 because the reference (normal shock) is lossy, but p0d/p0 <= 1 (p. 478). Starting requires a larger second throat than steady running (pp. 482-483).
16. Free boundary prescribes pressure, solid wall prescribes direction: reflection types differ (p. 489).
17. Steady does not mean D/Dt = 0 (p. 541); adiabatic does not mean h0 conserved if p is unsteady: rho Dh0/Dt = dp/dt (p. 557, 600). Stagnation enthalpy jumps across a moving shock in the lab frame by W up (p. 599).
18. Entropy equation Ds/Dt = 0 does not imply uniform entropy (homentropic needs same reservoir entropy, p. 566).
19. Crocco: irrotationality is not implied by uniform h0 and uniform s unless V x omega = 0 (p. 573); curved shocks produce rotational flow (p. 575). The potential-flow approximation across shocks is only good for weak shocks (p. 868); the full potential equation is exact only for smooth isentropic irrotational flow (p. 871).
20. "Left-running" refers to propagation relative to local gas: the tail of a left-running fan can move right if u3 > a3 (p. 648).
21. Wave velocity w differs from particle velocity u (p. 617). Linear theory keeps shape; finite waves distort (p. 636).
22. Compression characteristics converge only if u0' < 0; t_s uses min u0' (p. 688).
23. Cone at alpha: shock strength varies with phi; vortical singularity location depends on alpha < theta_c vs alpha > theta_c (p. 747); cross-flow stagnation point is not a true 3-D stagnation point (p. 748); Taylor-Maccoll is only valid at alpha = 0 and for circular cones (pp. 736, 750).
24. Stagnation streamline = maximum-entropy streamline only for symmetric alpha = 0 flow (pp. 822-825).
25. Transonic: linear theory fails at M = 1 (singular Cp); nonlinear term must be kept (p. 874); K governs similarity; the approximation needs thin body, weak shocks and |M - 1| << 1 (p. 883). Shock-boundary-layer interaction needs a viscous model (pp. 850, 854).
26. The thrust formula uses pressure forces only and neglects shear (p. 118); the 1D energy equation neglects shaft work, viscous work, conduction, potential energy (p. 152).
27. Lift is approximately inviscid; drag may need viscous effects (pp. 63-65).

## 7. Source issues (pointer)

The full register for this part (errors, notation clashes, extraction artifacts, items checked and fine) is in `source-issues.md`, section FM3. Row labels such as S2 or #7 in this file refer to that section.

**Known slide errors you must not repeat:** weak-shock entropy p. 860 (sign of the second log), shock-polar denominator p. 322 (2/(gamma+1), not (gamma+1)/2), nozzle K p. 466 (divide by the square root), induced Mach number p. 598 (Mp = (P-1) sqrt(2/(gamma P[(gamma-1)P+gamma+1]))); small rounding errors in worked examples pp. 162, 293, 294, 330-332, 338, 611; f on p. 236 is the Fanning friction coefficient.
