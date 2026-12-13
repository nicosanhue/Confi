# FM5b - Theory of Incompressible Turbulence, part B: closures, Kolmogorov theory, scalars, dispersion, intermittency (reference)

Course: S. Ji, *Fluid Mechanics: A Comprehensive Foundation*, Part Five (1265 slides), https://divelab.github.io/fluid/ (BibTeX `ji2027fluid`). Follows Monin and Yaglom, *Statistical Fluid Mechanics*, Vol. 2; equation labels such as (14.9), (15.16), (22.2) are the book's. The deck's own chapters are 1-18.

**Citation rule.** "(p. N)" = slide N of Part Five; cite as `[FM5 p.N]`. Tags (as defined in `SKILL.md`): untagged = checked against the slide text; [verified] = also re-derived or recomputed; [reconstructed] = garbled or wrong on the slide, standard / consistent form supplied; [slide-given] = quoted as printed, not independently checked.

**Self-test.** Questions with answers for this part are in `self-test.md` (section FM5).

**File split.** Part Five is split in two files. This file (FM5b) covers slides 591-1265 (deck chapters 10-18) plus the derivation notes and constants for the Kolmogorov-scale slides 561-590 (their equations are FM5a items 44-46): spectral-transfer and quasi-normal closures, compressible turbulence, Kolmogorov scales and hypotheses, acceleration / vorticity / pressure statistics, passive scalars, exact 4/5 and 4/3 laws, far dissipation range, dispersion, intermittency and refined similarity, unification. `FM5a-turbulence-statistics-decay.md` covers slides 1-590 (averaging, moments, spectra, isotropic tensors, KH / Lin equations, invariants, final period, self-preservation). Both files cite `[FM5 p.N]`.

**Notation.** u_L, u_N = velocity components parallel / normal to the separation r; B_LL = <u_L u_L'> (= F in chs. 14-15), B_NN; H = B_LL,L = <u_L^2 u_L'>; E(k) shell spectrum with int E dk = K = <u_i u_i>/2; eps = mean dissipation; D_LL = <(du_L)^2>, D_LLL = <(du_L)^3>; S_p = <(du_L)^p>; N or chi = scalar dissipation (three conventions, see S7).

**Use this file for:** Kolmogorov scales, 2/3, 5/3, 4/5 and 4/3 laws; spectral closures (Kovasznay, Leith, Obukhov, Heisenberg...); Millionshchikov quasi-normal closure and its failure; PDF hierarchies; compressible turbulence basics (invariants, Kovasznay modes, Lighthill, Proudman U^8 law); acceleration, vorticity and pressure statistics; passive scalars (Obukhov-Corrsin, Batchelor k^-1, k^-17/3); single-particle and pair dispersion (Taylor, Richardson); intermittency, refined similarity (K62), lognormal model, multifractal cascades; unification (2-D dual cascade, triads, sweeping, filtered/LES flux, Onsager, Favre, KHM, Q-R invariants, waves in random media).

**Most important caveat.** The slides use two different coefficients on the nonlinear term of the KH equation (factor 1 on pp. 383, 385, 907; factor 2 on pp. 440-461, 510, 688). With H = <u_L^2 u_L'> the correct coefficient is 1; consequences for the enstrophy balance are in `source-issues.md` (FM5 S2, S3). Taylor microscale has three normalizations (S4).

**Ten results to know cold**
1. KH: d_t F = (1/r^4) d_r[r^4 (H + 2 nu F')] (p. 383); eps = 15 nu <(du1/dx1)^2> (p. 384).
2. Lin: d_t E = T - 2 nu k^2 E, int T dk = 0, eps = 2 nu int k^2 E dk (pp. 395-398).
3. Kolmogorov scales eta = (nu^3/eps)^(1/4), v_eta = (nu eps)^(1/4), tau_eta = (nu/eps)^(1/2) (p. 566).
4. E = C1 eps^(2/3) k^(-5/3); D_LL = C (eps r)^(2/3), D_NN = (4/3) D_LL; C2 = (18/55) C1 (pp. 569-571, 822).
5. D_LLL - 6 nu D_LL' = -(4/5) eps r (exact) (p. 907); <du_L |du|^2> = -(4/3) eps r.
6. Yaglom <du_L (dtheta)^2> = -(4/3) N r with N = kappa <|grad theta|^2> (p. 916).
7. Loitsyanskii A = int r^4 B_LL dr, E ~ A k^4/(3 pi); final period K ~ tau^(-5/2) (pp. 458-482); Kolmogorov decay: energy u'^2 ~ (t - t0)^(-10/7), l ~ (t - t0)^(2/7) (the slide writes U for the energy v^2) (p. 545).
8. Betchov |s| <= (2/sqrt 21) sqrt(delta) (p. 263); measured derivative skewness about -0.4 to -0.5 (p. 623).
9. Richardson <l^2> = g eps tau^3, K ~ eps^(1/3) l^(4/3) (pp. 972, 983).
10. Lognormal K62: zeta_p = p/3 - mu p(p - 3)/18, mu = 0.4-0.5 as quoted on the slides (pp. 1065-1069; modern estimates of about 0.2-0.3 are general knowledge, not slide content).

---

## 1. Map of this file (slides 591-1265; chapters 1-9 are mapped in FM5a)

| Slide-chapter | Topic | Pages | What it contains / role |
|---|---|---|---|
| 10 Spectral energy-transfer hypotheses | Kovasznay, Leith, Obukhov, Heisenberg, von Karman, Goldstein, Kraichnan-Spiegel, Hasselmann | 591-613 | Spectral closures for the flux W(k) |
| 11 Millionshchikov hypothesis | Zero-fourth-cumulant; tests; pressure and acceleration fluctuations | 614-645 | Quasi-normal closure of fourth moments, Batchelor pressure formulas |
| 12 Higher-order moment equations and closure | Hierarchy, three-point equations, moment/cumulant discard, quasi-normal approximation, PDF hierarchy | 646-713 | Why the hierarchy does not close; formal accuracy; negative-spectrum failure (692); PDF closures (Ievlev, Fox, Lundgren) |
| 13 Compressible turbulence | Conservation invariants (716-731); linear theory (732-752); acoustic analogy, Proudman (753-769) | 714-769 | Extension: four invariants, final decay t^(-3/2), Lighthill and U^8 law |
| 14 Small-scale structure at large Re | Richardson picture and local isotropy (772-797); Kolmogorov hypotheses (798-813); structure functions, spectra, Lagrangian, Taylor (814-848); acceleration, vorticity, pressure (849-874); passive scalars (875-901) | 770-901 | Core of the Kolmogorov-Obukhov-Corrsin similarity theory |
| 15 Dynamic theory of local structure | Kolmogorov equation 4/5 and Yaglom 4/3 (904-919); far dissipation range of velocity (920-932) and of scalars (933-946) | 902-946 | Exact flux laws; Townsend and Novikov spectral tails; Batchelor and BHT scalar spectra |
| 16 Diffusion in locally isotropic turbulence | Single particle (949-962); pair dispersion (963-976); clouds, Richardson 4/3 (977-989) | 947-989 | Lagrangian similarity; Taylor and Richardson-Obukhov laws |
| 17 Refined treatment (intermittency) | Landau objection, regional models (992-1008); refined similarity (1009-1022); dissipation as random field and cascades (1023-1061); predictions (1062-1081); generalized refined similarity (1082-1093) | 990-1093 | Kolmogorov-Obukhov 1962, lognormal, anomalous exponents |
| 18 Theoretical and physical unification | Mean-field restrictions (1096-1111); catalog of laws (1112-1137); unified physical pictures (1138-1167); principles (1168-1198); summary of key arguments (1199-1231); geometry, exact laws, probability (1232-1262) | 1094-1262 | Summary and cross-links; the law catalog p. 1113-1137 is the best one-stop reference |
| Back matter | References, acknowledgments | 1263-1265 | |

Dependencies between sections:
- 2 (averaging) -> 3 (moments) -> 4 (spectra) -> 5 (isotropic tensors) -> 7 (dynamical equations). Section 6 (increments, structure functions) feeds 14 and 15 (Kolmogorov theory), because the inertial range lives on increments whose mean may not exist.
- 7 (exact equations) -> 8 (balances and invariants) -> 9 (decay similarity). The same exact equations, in increment form (p. 385), become the 4/5 law in section 15 (p. 907).
- 7 contains the closure problem; sections 9 (similarity), 10 (spectral), 11-12 (cumulant/moment closure), 13 (compressible) are different responses to it.
- 11 uses 5 (isotropic fourth-order tensors) and 7 (pressure Poisson equation, p. 405-421).
- 14 is independent of the decay theory: it uses only eps, nu and local isotropy. 15 supplies the exact constants (4/5, 4/3) that dimensional analysis in 14 cannot. 16 applies the 14-type similarity to Lagrangian pairs. 17 repairs 14 by letting eps fluctuate. 18 re-derives and compares.
- 13 is mostly self-contained but reuses the two-point integral-invariant method (p. 720-728 mirrors p. 458-467).

---

## 2. Core concepts and definitions (averaging, spectra and isotropy are in FM5a section 2)

Dynamics and cascade
- Unclosed hierarchy (p. 17, 596, 649-664): every moment equation contains the next moment because of the quadratic nonlinearity and the nonlocal pressure.
- Richardson cascade (p. 21, 774-778): energy enters at large scales, is passed down by nonlinear interaction, dissipated where the local Reynolds number is O(1).
- Quasi-equilibrium range (p. 564, 790, 993): small scales evolve fast compared with the large scales and are statistically in balance with the instantaneous flux.
- Energy range and dissipation range (p. 399): the ranges containing 80-90 percent of K and of eps; they overlap; the k^2 weighting in eps separates them.
- Spectral transfer T(k) and flux W(k) or Pi(k) (p. 400, 594-595): T = -dW/dk, W(k) = int_k^inf T dq positive forward.
- Inertial subrange (p. 569, 582): L^-1 << k << eta^-1; the stricter Batchelor condition (p. 582) requires both Re_L^(3/8) >> 1 and Re_lambda^(3/4) >> 1.
- Intermittency (p. 27, 993-1061): strong spatial and temporal fluctuation of the local dissipation; it changes anomalous exponents but, under refined similarity, not the exact 4/5 law (p. 1018).
- Self-preservation (p. 502-515): the statistics keep a fixed shape under time-dependent scales (v(t), l(t)).
- Final period of decay (p. 469-483): Re_L << 1; nonlinear transfer negligible; modes decay independently as exp(-2 nu k^2 t); the longest waves survive.
- Passive scalar (p. 423, 876): advected without feedback; variance chi (or N) plays the role of eps.


Compressible turbulence (section 13)
- Five conserved fields: rho, U_i = rho u_i, E = rho(e + u^2/2); two-point divergence equation d_t B_ab = d_rj (B_{C_j b} - B_{a D_j}) (p. 717-720).
- Four isotropic integral invariants (p. 722-723); Kovasznay modes: vorticity, acoustic (two), entropy (p. 734-745); Lighthill analogy and Proudman's law W ~ U^8/(a0^5 L) (p. 757-767).

---

## 3. Key equations sheet (verified)

Each line: equation (p. N) [assumptions]. Unless stated, the setting is homogeneous isotropic incompressible turbulence with zero mean flow, unforced.

Equations 1-46 (sections 3.1-3.6) are in FM5a; the Kolmogorov-scale and Taylor-scale relations of slides 561-590 are items 44-46 of FM5a and section 5 here.

### 3.7 Closures (pp. 591-713)
47. Spectral flux closures W(k) [dimension L^2 T^-3] (p. 597-612):
   - Kovasznay: W = 2 gamma_K k^(5/2) E^(3/2); constant flux gives E = (eps/2 gamma_K)^(2/3) k^(-5/3) (p. 597).
   - Leith: W = -2 gamma_L k^(13/2) d_k (k^-3 E^(3/2)); E = C k^-p gives W = 2 gamma_L (3 + 3p/2) C^(3/2) k^((5-3p)/2): constant for p = 5/3, W = 11 gamma_L C^(3/2); zero for p = -2 (equipartition E ~ k^2) (p. 598-599). [verified]
   - Obukhov: W = 2 gamma_O H^(1/2) J, H = int_0^k q^2 E dq, J = int_k^inf E dq (p. 600); Ellison: W = 2 gamma_E k E H^(1/2) (p. 601); for E = C q^(-5/3): H = 3 C k^(4/3)/4, J = 3 C k^(-2/3)/2.
   - Eddy viscosity: W = 2 K(k) H(k); Heisenberg K = gamma_H int_k^inf sqrt(E/q^3) dq (p. 602-603); Stewart-Townsend family c (Heisenberg c = 1) (p. 604).
   - Pairwise (von Karman, Goldstein, Kraichnan-Spiegel) kernels with P(p,q) = -P(q,p), triad conservation P(p,q,s) + P(q,s,p) + P(s,p,q) = 0 (p. 605-611). Hasselmann closes the KH equation in r-space: H' + 4H/r = 2 K(r)(F'' + 4F'/r), K = gamma v^2(r) tau (p. 612).
48. Millionshchikov (zero fourth cumulant) (p. 618-621): <u_i u_j u_m' u_n'> ~ B_ij(0) B_mn(0) + B_im(r) B_jn(r) + B_in(r) B_jm(r); spectral: F_ij,mn(k) ~ int [F_im(k - q) F_jn(q) + F_in(k - q) F_jm(q)] d^3q. Does not require vanishing third cumulants (p. 620).
49. Gradient non-Gaussianity (p. 623-626): <(d1^n u1)^2> = 2/[(2n+1)(2n+3)] int k^(2n) E dk, so <a^2> = eps/(15 nu); Var(a^2) = (2 + b1) <a^2>^2 with b1 = delta - 3 (b1 = 0.9 gives 45 percent more than Gaussian); increment flatness D4 ~ 3 D2^2 under closure (p. 626).
50. Quasi-normal failure: Gaussian initial data give Gamma(t0) = 0 and d^2F/dt^2 > 0 type growth; E(k) becomes negative at large Re (p. 690-692). Inviscid quasi-normal vorticity: d^2 Z/dt^2 = Z^2/3 (p. 686) with first integral Zdot^2 = Zdot0^2 + (2/9)(Z^3 - Z0^3), blow-up Z ~ 18/(t* - t)^2 (p. 687). [verified]
51. Truncation accuracy (p. 670-678): moment discard at order n: M_m correct through Re^(n-m), second moment through Re^(n-2) (p. 671). Cumulant discard: M_n through Re^(n-2), M_2 through Re^(2n-4) (p. 678). They refer to different truncations and are consistent.
52. PDF hierarchy (p. 695-712): equal-time density equation d_t f_n + sum_k [d_{x_k} (v_k f_n) + d_{v_k} (C_k f_n)] = 0, with conditional acceleration C_k = Lap^-1 d d <u u>_n + nu Lap <u>_n (p. 703-704); Fox three-point closure p123 = p1 p23 + p2 p13 + p3 p12 - 2 p1 p2 p3 (p. 710); Lundgren adds the Gaussian residual (p. 712).

### 3.8 Compressible turbulence (pp. 716-769)
53. Two-point conservation: d_t B_ab = d_rj (B_{C_j b} - B_{a D_j}); integral invariants A_ab = int B_ab d^3r conserved if correlations decay faster than r^-3 (p. 720-721). Fifteen entries reduce to four isotropic invariants: A1 = int B_rho'rho' r^2 dr, A2 = int (B_LL^U + 2 B_NN^U) r^2 dr, A3 = int B_E'E' r^2 dr, A4 = int B_rho'E' r^2 dr, with A1, A2, A3 >= 0, |A4| <= sqrt(A1 A3) (p. 722-725). For incompressible flow A1 = A4 = 0 and A2 = 0 for rapidly decaying B_LL (p. 728).
54. Linear theory (p. 733-752): P' = p'/(gamma p0), S' = P' - rho'/rho0; d_t u = -a0^2 grad P' + nu Lap u + (nu/3 + eta) grad D; d_t P' = -D + chi Lap[(gamma-1)P' + S']; nu1 = 4 nu/3 + eta. Modes: vorticity decays nu k^2; entropy Omega3 = -chi k^2; acoustic Omega = +- i a0 k - (1/2)[nu1 + (gamma-1) chi] k^2 (p. 745). Variances decay as t^(-3/2) (p. 751).
55. Lighthill: (d_t^2 - a0^2 Lap) rho' = d_i d_j T_ij, T_ij = rho u_i u_j + (p - a0^2 rho) delta_ij - tau_ij (p. 757); low Mach: T_ij ~ u_i u_j (p. 758); source d_i d_j(u_i u_j) = tr(A^2) = S:S - |omega|^2/2 (p. 759); far field P' ~ n_i n_j/(4 pi a0^4 r) int T_ij_ddot d^3y (p. 761); I = rho a0^3 <P'^2> (p. 762); W ~ U^8/(a0^5 L), W/eps ~ Ma^5 (p. 763-764). Proudman: W = alpha U^8/(a0^5 L), alpha = 38 for Heisenberg self-preserving spectrum, 13 for phi = exp(-pi x^2/4) [slide-given] (p. 767).

### 3.9 Kolmogorov theory (pp. 770-901) and exact flux laws (pp. 902-946)
56. Kolmogorov hypotheses (p. 799-813): H1: statistics of increments over r << L (in a quasi-equilibrium range) depend only on eps and nu; H2: for eta << r << L only eps. Increments are Galilean invariant (p. 787).
57. Two-thirds: D_LL = C (eps r)^(2/3), D_NN = (4/3) D_LL (p. 822, 1114). Derivation: D_LL = C v_eta^2 (r/eta)^p; viscosity exponent 1/2 - 3p/4 must vanish, p = 2/3 (p. 822). Third order: D_LLL = D eps r by independence of nu (3/4 - 3p/4 = 0, p = 1) (p. 823).
58. Viscous range (r << eta): D_LL = eps r^2/(15 nu), D_NN = 2 D_LL (p. 820-821, 1118, 968).
59. Spectrum constants (p. 828-830): D_LL = 2 C2 (eps r)^(2/3) int (1 - cos y) y^(-5/3) dy = (3/2) Gamma(1/3) C2 ... so C = (3/2) Gamma(1/3) C2 ~ 4.02 C2 = (27/55) Gamma(1/3) C1 ~ 1.32 C1. [verified; the slide's I = (3/4) Gamma(1/3) uses the integration by parts with factor 3/2]
60. Lagrangian (p. 833-840): D_L(tau) = <|v(t + tau) - v(t)|^2> = C0 eps tau for tau_eta << tau << T_L; frequency spectrum ~ omega^-2.
61. Acceleration, vorticity, pressure (pp. 850-874) [slide-given; constants recomputed where noted]:
   - Acceleration scale a_eta = v_eta/tau_eta = eps^(3/4) nu^(-1/4); <A_i A_j> = a0 a_eta^2 delta_ij, <|A|^2> = 3 a0 eps^(3/2) nu^(-1/2) (p. 851); A_rms ~ (U^2/L) Re^(1/4) (p. 854); inertial-range a_l ~ eps^(2/3) l^(-1/3): smaller eddies, larger accelerations (p. 854).
   - Lagrangian acceleration correlation (pp. 852-856): B0(tau) = (1/2) D^(L)''(tau); short time alpha(x) ~ a0(1 - a1 x^2), x = tau/tau_eta; inertial time B0 ~ D0 eps/|tau| (coefficient and sign not fixed by dimensional analysis, because D^(L) = C0 eps |tau| has zero curvature); acceleration spectrum Phi_A = omega^2 E^(L)(omega) = B0* eps, flat up to 1/tau_eta (p. 856).
   - Spatial acceleration correlations (pp. 857-862): B_L = K1 eps^(4/3) r^(-2/3), B_N = K2 eps^(4/3) r^(-2/3) for eta << r << L. A = -grad p/rho + nu lap u (pressure part potential, viscous part solenoidal, p. 859); for the potential part B_L = B_N + r B_N', so K1 = K2/3 and B1 = 3 B2; with int q^(-4/3) sin q dq = (3/2) Gamma(2/3): K1 + 2 K2 = 3 Theta Gamma(2/3), K1 = 3 Theta Gamma(2/3)/7 (p. 862). Spectra: viscous E_NN^(A) = nu^2 k^4 E ~ k^(7/3), pressure E_LL^(A) = Theta eps^(4/3) k^(-1/3); viscous/pressure ~ (k eta)^(8/3) (p. 860).
   - Fixed-probe acceleration (pp. 863-864): Taylor hypothesis gives ~ eps^(4/3) (U|tau|)^(-2/3), spectrum ~ eps^(4/3) U^(-2/3) omega^(-1/3); Eulerian local acceleration a = d_t u: B_LL^(a) = -(1/9) C (eps U)^(2/3) |tau|^(-4/3) (negative from the concavity of the 2/3 law), spectrum ~ (eps U)^(2/3) omega^(1/3).
   - Vorticity (pp. 865-868): eps = 2 nu <S_ij S_ij> = nu <|omega|^2>; B_L^(omega)(0) = B_N^(omega)(0) = eps/(3 nu) = 5 <(du1/dx1)^2>; B_L^(omega) = (1/2)(D_L'' + 4 D_L'/r); inertial range B_L^(omega) = (11/9) C eps^(2/3) r^(-4/3), B_N^(omega) = (11/27) C eps^(2/3) r^(-4/3) [verified]; E^(omega)(k) = k^2 E(k) = C_K eps^(2/3) k^(1/3).
   - Pressure (pp. 869-873): D_pp = r^2 <|grad p|^2>/3 for r << eta, rho^-2 <|grad p|^2> = 3 c_p eps^(3/2) nu^(-1/2); inertial D_pp = C_p rho^2 eps^(4/3) r^(4/3) = (C_p/C^2) rho^2 D_L^2 (p. 870). Spectrum (pp. 871-872): E_p = B_p rho^2 eps^(4/3) k^(-7/3) (E_p integrates to <p'^2>), E_p = 2 rho^2 k^(-2) E_LL^(A), C_p = 2 B_p I, B_p = 7 C_p Gamma(7/3) sin(2 pi/3)/(3 pi) ~ 0.77 C_p [verified], line-spectrum constant (3/7) B_p ~ 0.33 C_p. Notation clash: p. 1123 writes the spectral constant as C_p (E_p = C_p rho^2 eps^(4/3) k^(-7/3)); there C_p is not the structure-function constant of p. 872. Mixed: <d_r p d_r u_i> = 0 under local isotropy (not independence); D_ppL ~ rho^2 eps^(5/3) r^(5/3), coefficient not fixed (p. 873).
   - Comparison (p. 874): velocity k^(-5/3), vorticity k^(1/3), pressure k^(-7/3), pressure acceleration k^(-1/3); classical similarity predictions, altered by intermittency and finite Re.
62. Passive scalar (p. 876-901): local scalar Kolmogorov scales; first and second similarity hypotheses; D_theta = C_theta N eps^(-1/3) r^(2/3) (Obukhov-Corrsin), E_theta = B_theta N eps^(-1/3) k^(-5/3), B_theta,1 = (3/5) B_theta (p. 894), B_theta,1 = 2 C_theta/[3 Gamma(1/3)] ~ 0.249 C_theta, B_theta ~ 0.415 C_theta (p. 895). Prandtl scales: eta_theta = (chi^3/eps)^(1/4) = eta Pr^(-3/4); eta_B = eta Pr^(-1/2) = (nu chi^2/eps)^(1/4).
63. Exact flux laws (pp. 907-919, 1116-1117, 1244-1247):
   - Kolmogorov equation: D_LLL - 6 nu D_LL' = -(4/5) eps r (p. 907) [verified], so D_LLL = -(4/5) eps r in the inertial range, and <du_L |du|^2> = -(4/3) eps r = (5/3) D_LLL (p. 1117, 1246).
   - KHM: d_t D_ii + div_r <du |du|^2> = 2 nu Lap_r D_ii - 4 eps + 2<du . df> (p. 1244).
   - Yaglom: div_r <du (d theta)^2> = -2 chi with chi = 2 kappa <|grad theta|^2> gives <du_L (d theta)^2> = -(2/3) chi r (p. 1126); with N = chi_theta = kappa <|grad theta|^2>: -(4/3) N r (p. 916, 1247); smooth range D_theta = N r^2/(3 chi) (p. 916). Full-variance convention eps_theta = 2N: -2 eps_theta r/3. [verified]
64. Far dissipation range, velocity: Townsend sheets nu f'' + s x f' + s f = 0, f ~ exp(-s x^2/(2 nu)) (p. 925); Novikov: E = C eps^(2/3) k^(-5/3) (k eta)^(2 alpha - 4/3) exp[-beta (k eta)^2], alpha = <a1/(-a3)> in [1/2, 2], beta = tau_eta^-1 <1/(-a3)> (p. 929-931). Wave vector evolves k_j(t) = k_j(0) e^{-a_j t}; amplitude b_i evolves exp(a_i t - nu int k^2 ds) (p. 927-928).
65. Scalar far range: Batchelor E_theta = 2 a N tau_eta k^(-1) exp[-a (k eta_B)^2] for Pr >> 1; viscous-convective range eta^-1 << k << eta_B^-1 holds scalar variance a N tau_eta ln Pr (p. 937-940); BHT for Pr << 1: E_theta = (2 N/(3 chi^3 k^4)) E(k) = (2 C_K/3) N chi^-3 eps^(2/3) k^(-17/3) (p. 944-945); for chi > nu tails: E_theta = 2cN E/(3 chi (chi - nu)^2 k^4) (p. 943).

### 3.10 Diffusion (pp. 949-989)
66. Taylor: D_ij(tau) = int_0^tau (tau - s)[B_ij(s) + B_ji(s)] ds; isotropic D = 2 int (tau - s) B(s) ds, D' = 2 int B, D'' = 2 B(tau) (p. 951); D = 4 int E(w) sin^2(w tau/2)/w^2 dw (p. 952). Ballistic D ~ u'^2 tau^2; diffusive D ~ 2 u'^2 T_L tau = 2 K_L tau (p. 953); exponential model D = 2 u'^2 T_L [tau - T_L(1 - e^{-tau/T_L})] (p. 954).
67. Relative motion about the initial point (p. 959-960): tau << tau_eta: <v v> = A^2 tau^2/3, <y y> = A^2 tau^4/12, A^2 = <|A|^2> = 3 a0 eps^(3/2) nu^(-1/2); inertial: <v v> = C0 eps tau, <y v> = C0 eps tau^2/2, <y y> = C0 eps tau^3/3, correlation coefficient sqrt(3)/2 ~ 0.866. [verified]
68. Pair dispersion (p. 967-976): ballistic <M^2> = tau^2 (D_LL + 2 D_NN) = (11/3) C eps^(2/3) l0^(2/3) tau^2 (inertial), tau_b ~ (l0^2/eps)^(1/3); Richardson-Obukhov: <l^2> = g eps tau^3 (g not fixed by dimensional analysis) (p. 972); d<l^2>/dtau = 3 g^(1/3) eps^(1/3) <l^2>^(2/3) (p. 973).
69. Cloud: K = (1/6) d l*^2/dtau = (1/2) g^(1/3) eps^(1/3) l*^(4/3) (p. 983); with K = a eps^(1/3) l*^(4/3), g = 8 a^3 (p. 984).

### 3.11 Intermittency and refined similarity (pp. 990-1093)
70. Two-state model: e = (1 +- v) eps, K_{2/3}(v) = (1/2)[(1 - v)^(2/3) + (1 + v)^(2/3)]; v = 2/3 gives 0.943, v = 0.9 gives 0.875 (p. 995-996). Correction factors K_n = <(e/eps)^n>: K0 = K1 = 1, Jensen K_n <= 1 for 0 < n < 1, >= 1 otherwise (p. 998); uniform: K_n = [(1+v)^(n+1) - (1-v)^(n+1)]/[2 v (n+1)], K_2 = 1 + v^2/3 (p. 999).
71. Refined similarity (p. 1010-1019): eps_r = (6/(pi r^3)) int_{|y|<r/2} e d^3y; U_r = (r eps_r)^(1/3); T_r = r^(2/3) eps_r^(-1/3); Re_r = r U_r/nu = (r/eta_r)^(4/3); H1: conditional law of du/U_r depends only on Re_r; H2: independent of Re_r when Re_r >> 1; <|du|^p | eps_r> = C_p (r eps_r)^(p/3); D_LLL = D r <eps_r> = -(4/5) eps r (linear, hence unaffected by intermittency) (p. 1018); S_p ~ r^(zeta_p), zeta_p = p/3 + tau(p/3), where M_q = <(eps_r/eps)^q> ~ (r/L)^(tau(q)), tau(0) = tau(1) = 0 (p. 1019).
72. Lognormal (p. 1020, 1064-1069, 1041): Var(ln eps_r) = mu ln(L/r) + b; <eps_r^q> = eps^q (L/r)^(mu q(q-1)/2); zeta_p = p/3 - mu p (p - 3)/18; zeta_2 = 2/3 + mu/9, zeta_3 = 1, zeta_4 = 4/3 - 2 mu/9, zeta_6 = 2 - mu; E ~ eps^(2/3) k^(-5/3) (k L)^(-mu/9) (p. 1066); skewness S(r) ~ (L/r)^(mu/6), flatness F(r) ~ (L/r)^(4 mu/9) (p. 1068); mu = 0.5 gives zeta = .722, 1, 1.222, 1.389, 1.5, 1.5 for p = 2, 3, 4, 5, 6, 9 (p. 1069); zeta_p < 0 for p > 3 + 6/mu. Historical mu = 0.4-0.5 [slide-given]; Novikov model mu_2 ~ 0.41, zeta_2 ~ 0.737, zeta_4 ~ 1.223 (p. 1070). Bounded cascade (p. 1052): mu_q = q - log2(q+1): mu_2 = 0.415, mu_3 = 1, mu_4 = 1.678.
73. Generalized refined similarity (p. 1084-1093): reference increment du0, ratios of increments, local Reynolds number R0 = r0 U0/nu with U0 random; H1, H2 (independent of R0 for R0 >> 1), H3 (independence of widely separated scales); multiplicative cascade delta u(r_n) = delta u(L) prod M_j, zeta_p = -ln<|M|^p>/ln lambda, concave in p (p. 1089-1090).

### 3.12 Catalog of laws (pp. 1112-1137) — one-line forms
Kolmogorov scales (1113); 2/3 (1114); 5/3 (1115); 4/5 (1116); 4/3 mixed third order (1117); viscous range D_LL = eps r^2/15 nu (1118); S_p ~ (eps r)^(p/3) classically (1119); tau_r ~ eps^(-1/3) r^(2/3) (1120); Lagrangian D_L = C0 eps tau (1121); pressure D_p ~ rho^2 eps^(4/3) r^(4/3) (1122) and E_p = C_p rho^2 eps^(4/3) k^(-7/3) (1123); Obukhov-Corrsin 2/3 and 5/3 (1124-1125) with chi = 2 kappa <|grad theta|^2>; Yaglom 4/3 (1126); Batchelor k^-1 (1127); Taylor ballistic and long-time diffusion (1128-1129); Richardson K ~ eps^(1/3) l^(4/3) and l^2 ~ eps tau^3 (1130-1131); Saffman-type and Loitsyanskii-type decay (1132-1133) and low-wavenumber scalings (1134); refined similarity and lognormal scaling (1135-1136).

---

## 4. Derivation logic and physical insight

### 4.9 Kolmogorov scales and small-scale theory (pp. 561-590, 770-848)
1. Quasi-equilibrium: eddy turnover time at scale r (r^(2/3) eps^(-1/3)) is short compared with large-scale evolution -> small scales see a steady flux eps (p. 563-564, 781).
2. Dimensional analysis with eps and nu gives eta, v_eta, tau_eta; with only eps (second hypothesis) gives 2/3, 5/3, 4/5 (the 4/5 coefficient is NOT dimensional; it needs the exact equation, p. 823, 907).
3. Why D_NN = 4/3 D_LL: incompressibility (p. 817, 822, 1114).
4. Why E and D_LL are equivalent: D_LL = 2 int(1 - cos qr) E1 dq (p. 825); the exponents match; the constants are related by Gamma-function integrals (p. 829-830). The two laws agree well inside the inertial range, not at its edges (p. 831).
5. Taylor hypothesis maps temporal to spatial increments if mean shear and turbulence intensity are small (p. 841-848): the criterion is u_rms/U << 1 (p. 845) and the effect of mean shear enters through the frequency condition (p. 847).

### 4.10 Exact flux laws (pp. 904-919)
1. Take KH in increment form (p. 385), drop d_t D_LL relative to eps in the quasi-equilibrium range, multiply by 6 r^4 and integrate from 0: D_LLL - 6 nu D_LL' = -(4/5) eps r (p. 907). Insight: in the inertial range viscous term is negligible, giving -(4/5) eps r; in the viscous range D_LLL << 6 nu D_LL' and D_LL = eps r^2/(15 nu) (p. 909).
2. Vector form: div_r <du |du|^2> = -4 eps; isotropy makes the flux radial: (1/r^2) d_r(r^2 F_L) = -4 eps -> F_L = -(4/3) eps r; relation to the longitudinal moment: <du_L |du|^2> = (5/3) D_LLL -> -4/5 (p. 1245-1246).
3. Passive scalar analogue: div <du (d theta)^2> = -4 N (convention N = kappa <|grad theta|^2>) -> -(4/3) N r (p. 916, 1247).

### 4.11 Far dissipation range (pp. 920-946)
1. Linearized vorticity in a random strain field: wave vector contracts k_j(t) = k_j(0) e^{-a_j t}, amplitude b_i grows e^{a_i t} and decays e^{-nu int k^2 ds} (p. 927-928). Energy density of a narrow band: d ln E/dt = 2 a1 + 3 a3 - 2 nu k^2 (p. 929).
2. Closing with stationary strain statistics gives d ln E/dk = (2 alpha - 3)/k - 2 beta eta^2 k and hence the Novikov spectrum with a Gaussian cut-off in k eta (p. 930-931). Insight: algebraic prefactor depends on strain statistics; Gaussian cut-off dominates.
3. Scalars: for Pr >> 1 the scalar at k >> eta^-1 sees a smooth strain; d ln E_theta/dk = -1/k - 2 a chi tau_eta k -> Batchelor k^-1 range ending at eta_B (p. 937-939). For Pr << 1, scalar diffusion balances forcing by the smooth gradient: theta_hat = -beta.u_hat/(chi k^2) -> k^(-17/3) (p. 944-945).

### 4.12 Dispersion (pp. 949-989)
1. Taylor: displacement = integral of velocity; covariance reduces to a weighted integral of the Lagrangian correlation: (tau - s) weighting (p. 951). Short times ballistic tau^2; long times diffusive tau with K_L = u'^2 T_L.
2. Relative motion: separation carries only the difference of velocities; the Lagrangian structure function C0 eps tau yields <y y> = C0 eps tau^3/3 for one particle relative to its initial frame (p. 960). For pairs after initial memory is lost, only eps and tau remain: <l^2> = g eps tau^3 (p. 972). Differentiating gives the 4/3 scaling of the effective diffusivity K ~ l^(4/3) (p. 973, 983).
3. Insight: Richardson's law corresponds to relative velocity at separation l scaling as (eps l)^(1/3) (p. 984).

### 4.13 Intermittency (pp. 990-1093)
1. Landau: eps(x,t) = 2 nu S_ij S_ij is a random field; the mean eps does not fix the variance of the local transfer; dimensional arguments in 1941 theory are therefore incomplete (p. 993).
2. Two-state/regional models show that exponents of second order survive averaging but coefficients change (p. 996); K_n correction factors reflect Jensen.
3. Refined similarity replaces eps by the coarse-grained eps_r conditioned on a ball of diameter r (p. 1010-1011); conditional laws are 1941-like; averaging over the PDF of eps_r gives zeta_p = p/3 + tau(p/3). Since D_LLL is linear in eps_r the 4/5 law survives (p. 1018). Insight: refined similarity does not determine tau(q); a dissipation model (lognormal, cascade) is needed (p. 1019).
4. Lognormal: Gaussian ln eps_r with mean -s^2/2 so that <eps_r> = eps; tau(q) = -mu q(q-1)/2 (p. 1020). Exact bounds on tau(q) from Jensen/convexity (p. 1019, 1048). A bounded-multiplier counterexample shows Gaussian log moments need not be exact (p. 1051-1054).
5. Gradients: a Gaussian velocity-gradient model predicts b(r) ~ r^(-8/3) for the dissipation correlation, which the experiments contradict (p. 1026); sheets, tubes, Novikov-Stewart sparse cascade give the Re-dependence of derivative flatness (p. 1030-1038, 1072-1073): vortex sheets sigma_eps/eps ~ Re_L^(3/8) (p. 1030); tubes flatness ~ Re_lambda (p. 1031).

### 4.14 Unification (pp. 1094-1262)
1. Three organizing principles (p. 1169): symmetry (homogeneity, isotropy, incompressibility reduce statistical freedom), scale (similarity), conservation (energy, scalar variance, invariants).
2. The same cascade appears in three representations: spectral flux Pi(k), increment <du |du|^2> = -(4/3) eps r, and filtered flux Pi_l = -tau_ij S_ij ~ (du_l)^3/l (p. 1157-1158). Onsager: h = 1/3 is the critical Holder exponent for finite flux; Kolmogorov scaling gives h = 1/3 (p. 1160-1161). The dissipation anomaly lim_{nu -> 0} eps > 0 (p. 1159).
2a. Two-dimensional turbulence (pp. 1145-1148): in 2-D, (omega.grad)u = 0, so D omega/Dt = nu lap omega and vorticity is materially conserved when inviscid. Energy E = (1/2) int |u|^2 dA = int E(k) dk and enstrophy Z = (1/2) int omega^2 dA = int k^2 E(k) dk are both conserved; for a triad k1 < k2 < k3, Delta E1 + Delta E2 + Delta E3 = 0 and k1^2 Delta E1 + k2^2 Delta E2 + k3^2 Delta E3 = 0 force both outer wavenumbers to gain if k2 loses (p. 1147). Dual cascade: inverse energy cascade E ~ C_inv eps_inv^(2/3) k^(-5/3), forward enstrophy cascade E ~ C_Z eta_Z^(2/3) k^(-3) (eta_Z = enstrophy flux, possible log corrections) (p. 1148). The triad argument constrains but does not prove cascade directions.
2b. Triads, locality, sweeping (pp. 1149-1153): Fourier advection term i q_j u^_j(p) u^_i(q) delta(k - p - q), so interacting wave vectors satisfy k = p + q; each triad conserves energy (p. 1149). Local (k ~ p ~ q) vs nonlocal triads; locality of the net cascade concerns cumulative transfer (p. 1150). Increments and equal-time structure functions are Galilean invariant (p. 1151). Sweeping time tau_sweep ~ r/U_L vs eddy turnover tau_eddy ~ r/du_r ~ eps^(-1/3) r^(2/3): sweeping controls Eulerian temporal correlations, turnover the nonlinear evolution; Eulerian vs Lagrangian time statistics differ (pp. 1152-1153).
2c. Coarse-graining (pp. 1154-1158, 1162): filter u_bar = int G_l(r) u(x + r) d^3r; subfilter stress tau_ij = bar(u_i u_j) - u_bar_i u_bar_j; filtered equation d_t u_bar_i + u_bar_j d_j u_bar_i = -rho^-1 d_i p_bar + nu lap u_bar_i - d_j tau_ij (LES closure problem, p. 1155); resolved energy d_t(|u_bar|^2/2) + div J_l = -Pi_l - nu |grad u_bar|^2 with Pi_l = -tau_ij S_bar_ij (Pi_l > 0 forward transfer, < 0 backscatter, p. 1156); tau_ij = bar(du_i du_j) - bar(du_i) bar(du_j) [overbars lost in extraction, reconstructed], so Pi_l ~ (du_l)^3/l (p. 1157). Spectral Pi(k) = -int_0^k T dq, increment <du_L |du|^2> = -(4/3) eps r and Pi_l are three views of one cascade (p. 1158). <Pi_l> ~ eps while Pi_l(x) fluctuates in size and sign: intermittency (p. 1162).
2d. Scalars and compressibility (pp. 1164-1166, 1224-1227): d_t E_u = T_u - 2 nu k^2 E_u + F_u and d_t E_theta = T_theta - 2 kappa k^2 E_theta + F_theta, int T dk = 0 for both (p. 1164). Compressible kinetic energy d_t(rho u^2/2) + div[(rho u^2/2 + p) u - tau.u] = p div u - tau:grad u; internal energy rho De/Dt = -p div u + tau:grad u - div q; pressure-dilatation P_d = p div u exchanges kinetic and internal energy, total energy conserved (pp. 1165-1166, 1225). Favre average u~_i = bar(rho u_i)/rho_bar, u''_i = u_i - u~_i, R^F_ij = bar(rho u''_i u''_j) (p. 1226). Favre-filtered scale-by-scale budget (schematic, a modern extension): d_t K_l + div J_l = -Pi_l - Lambda_l + p_bar_l div u_bar_l - D_l + I_l, K_l = (1/2) rho_bar_l |u~_l|^2, Pi_l = deformation work, Lambda_l = baropycnal transfer (p. 1227). Links to FM6.
2e. Waves through turbulence (pp. 1197, 1228-1231): lap psi + k0^2 n^2(x) psi = 0, n = n0 + dn; straight-ray phase phi(x_perp) = k0 int_0^L dn dz; phase structure function D_phi(r_perp) = k0^2 int int <dn_r(z) dn_r(z')> dz dz' (same double integral as particle dispersion); for Gaussian phase differences the coherence is gamma(r) = exp[-D_phi(r)/2] (p. 1230); acoustics: dc/c ~ dT/(2T) (p. 1231).
3. Geometry (p. 1232-1262): Lagrangian flow map, Kelvin's theorem, Cauchy formula, velocity-gradient invariants Q and R and the Q-R discriminant Delta = Q^3 + (27/4) R^2 (p. 1241), Betchov identities (p. 1242), KHM equation (p. 1244), Hopf characteristic functional (p. 1252), helicity and 2D enstrophy (p. 1255-1256), finite-time Lyapunov exponents and scalar gradient amplification (p. 1259-1261).

---

## 5. Dimensionless groups, regimes, scaling laws, constants

Dimensionless groups
- Re = UL/nu (p. 12); Re_L = U'L/nu; Re_lambda = U' lambda/nu; Re_M = U M/nu (grid) (p. 584); local Re_k ~ (k eta)^(-4/3) (p. 570); Re_r = r U_r/nu = (r/eta_r)^(4/3) (p. 1013).
- Pe = UL/chi (p. 469); Pr = nu/chi, Sc (p. 877, 1127).
- Mach number Ma = U/a0 (p. 764); gamma = c_p/c_v (p. 734).
- Skewness s, flatness delta, excess b1 = delta - 3 (p. 80, 623).
- Intermittency parameter mu (lognormal), v (two-state).

Regimes
- Re_L << 1: final period of decay; nonlinear transfer negligible (p. 469).
- L >> lambda >> eta at high Re; L/eta = A^(1/4) Re_L^(3/4) (p. 579); inertial range L^-1 << k << eta^-1; strict criterion Re_L^(3/8) >> 1 and Re_lambda^(3/4) >> 1 (p. 582).
- Viscous range r << eta: D_LL = eps r^2/(15 nu); the correlation is analytic; for tau << tau_eta relative motion is smooth, <y y> ~ tau^4 (p. 959).
- Pr >> 1: inertial-convective, viscous-convective (k^-1), viscous-diffusive ranges; Pr << 1: inertial-convective, inertial-diffusive (k^(-17/3)) (p. 939, 944-945).
- Lagrangian time regimes: ballistic (tau << tau_eta or tau << T_L), inertial tau_eta << tau << T_L (D_L ~ eps tau), diffusive tau >> T_L (p. 953, 960). Pair dispersion: ballistic tau < tau_b ~ (l0^2/eps)^(1/3), quasi-asymptotic Richardson (p. 969, 972).
- Final-period regimes by low-k exponent: E ~ k^4 gives K ~ tau^(-5/2); E ~ k^2 gives K ~ tau^(-3/2) (p. 482).

Scaling laws (all dimensional unless noted)
- E ~ eps^(2/3) k^(-5/3); D_LL ~ (eps r)^(2/3); D_LLL = -(4/5) eps r (exact); <du_L |du|^2> = -(4/3) eps r (exact); D_L = C0 eps tau; D_p ~ rho^2 (eps r)^(4/3); E_p ~ rho^2 eps^(4/3) k^(-7/3); scalar D_theta ~ N eps^(-1/3) r^(2/3); E_theta ~ N eps^(-1/3) k^(-5/3); <du_L (dtheta)^2> = -(4/3) N r (exact); Batchelor E_theta ~ k^-1; BHT k^(-17/3); Richardson <l^2> = g eps tau^3, K ~ eps^(1/3) l^(4/3); Taylor <x^2> ~ 2 u'^2 T_L tau; acoustic power W ~ U^8/(a0^5 L), W/eps ~ Ma^5.
- Decay: Loitsyanskii-type tau^(-5/2) (final period), Kolmogorov-type U ~ t^(-10/7) (U = energy, v^2), l ~ t^(2/7) (outer similarity with v^2 l^5 = const), generic complete self-preservation U ~ t^-1 (inconsistent with A conserved).
- Anomalous: zeta_p = p/3 - mu p(p-3)/18 (lognormal), skewness (L/r)^(mu/6), flatness (L/r)^(4 mu/9).

Constants given by the slides (all "as given", not independently authoritative)
- Gaussian: s = 0, delta = 3. Betchov: |s| <= 0.436 sqrt(delta) (= 2/sqrt 21); zero-fourth-cumulant realizability bound |s| <= 2/sqrt 7 ~ 0.756 (p. 688). Measured derivative skewness -0.4 to -0.5, excess around 0.3 or 0.9; higher derivative excess b2 ~ 1.9, b3 ~ 2.9 (p. 623).
- Relations: C2 = (18/55) C1, C2' = (24/55) C1 = (4/3) C2, C = (3/2) Gamma(1/3) C2 ~ 4.02 C2 ~ 1.32 C1 (p. 829-830); B_p ~ 0.77 C_p (p. 872; here B_p = spectral, C_p = structure-function constant; p. 1123 uses C_p for the spectral constant); B_theta,1 = 0.249 C_theta, B_theta = 0.415 C_theta (p. 895); B_theta,1 = (3/5) B_theta (p. 894).
- Taylor-scale conventions: eps = 15 nu q/lambda^2 (p. 441), eps = 30 nu U'^2/lambda^2 (p. 580), lambda_T = lambda/sqrt 2 (p. 580); p. 214 lambda^2 = B(0)/(2<(du/dx)^2>).
- Scale separation: lambda/eta = 30^(1/4) Re_lambda^(1/2) (p. 581); (lambda/eta)^2 = sqrt(15) Re_lambda with u'^2-based Taylor scale lambda^2 = 15 nu u'^2/eps (p. 1031) [reconstructed: sqrt lost in extraction].
- Grid: x/M >= 30-40 for approximate isotropy (p. 368); Re_L1 ~ Re_M/134 (p. 584); 80 and 9 as reported.
- Proudman: alpha = 38 and 13; beta = E_a/(K0 Ma0^5) about 18-24 (p. 767-768) [slide-given; see `source-issues.md` FM5 S8].
- Richardson: g = 8 a^3, K = a eps^(1/3) l^(4/3), a = g^(1/3)/2 (p. 983-984); g not predicted by theory.
- mu = 0.4-0.5 (historical), Novikov: mu_2 ~ 0.41 (p. 1065, 1070).
- Rounding example: 0.943 (v = 2/3), 0.875 (v = 0.9), 0.971 (v = 5/6; slide says the book's 0.964 is not reproduced) (p. 996, 999).
- Kovasznay, Leith, Obukhov and others carry empirical constants gamma_K, gamma_L, gamma_O, gamma_H ... : none given numerically on the pages cited.
- Constant flux Leith: C = (eps/(11 gamma_L))^(2/3) (p. 599).

---

## 6. Common pitfalls and subtle points the slides emphasize

1. Local isotropy is not global isotropy (p. 797, 1219): mean shear may break it at the scales where it acts (p. 782); local isotropy does not imply universality (p. 1186).
2. The 4/5 law is exact, not a similarity prediction; the 2/3 and 5/3 laws and the constants are not; the 4/3 mixed law has coefficient fixed by the energy equation (p. 823, 1182-1183). Do not conflate Richardson's 4/3 diffusivity law with the 4/3 flux law (p. 1117).
3. Exponents of the five-thirds and two-thirds laws are equivalent only in an ideal infinite range; edge effects at (k1 r)^(4/3) and (k2 r)^(-2/3) matter (p. 831).
4. Passive scalar dissipation has several conventions (N, chi_theta, chi = 2 kappa<|grad theta|^2>, eps_theta = 2N) and the Yaglom coefficient changes -2/3, -4/3, -2 eps_theta/3 accordingly (p. 916, 1126, 1247). Check which.
5. Skewness vs absolute moments: signed odd moments (D_LLL) differ from absolute ones; the 4/5 law is linear in eps and so survives intermittency; |du|^p do not (p. 1000, 1015, 1018).
6. Jensen: <eps^(2/3)> <= <eps>^(2/3) (p. 1065). Fluctuations reduce second-order coefficients modestly; their effect on higher orders is large.
7. Lognormality: Gaussian log eps_r cannot be exact (conservation bound, bounded multiplier counterexample, p. 1051-1059); the quadratic formula for zeta_p becomes unphysical beyond p = 3 + 6/mu (p. 1069).
8. Pressure is nonlocal and its statistics inherit the closure used for fourth-order velocity moments (p. 421, 645); the pressure-trace identity Pi_ii = 0 holds at each k (p. 393).
9. Quasi-normal closure conserves energy but not positivity (p. 692); inviscid closure blows up in finite time (p. 687), not a property of Euler.
10. Closure and moment-discard are formal expansions with no convergence guarantee (p. 670-675); higher moments are not always more accurate (p. 671).
11. Fox's superposition approximation fails to be realizable (p. 710-711).
12. Compressible: kinetic energy is not conserved by pressure-dilatation (p. 393, 719); isotropic invariants are conditional on r^-3 decay; incompressible A2 = 0 only for rapidly decaying correlations (p. 728).
13. Acoustic: Lighthill is exact; the low-Mach reduction and eighth-power scaling are separate approximations (p. 769). Efficiency is tiny: Ma = 0.1 gives 1e-5 times a coefficient (p. 764).
14. Taylor frozen hypothesis requires u_rms/U << 1 and slow evolution (p. 164, 845); mean shear modifies it (p. 846-847).
15. Dispersion limits depend on large-scale statistics: ballistic and diffusive regimes are not determined by the universal spectrum (p. 953); Richardson's law is a similarity prediction with undetermined g (p. 972) and measurement bias in short-time puff data (p. 986-987).
16. Conditional similarity at each k separately is a construction, not the Fourier transform of a single conditioned field (p. 1017).
17. Different conclusions have different status: exact (KH, Lin, 4/5, Betchov), dimensional (2/3, 5/3), closure-dependent (Heisenberg etc.), empirical (constants). Keep them separated (p. 32, 1184).

---

## 7. Source issues (pointer)

The full register for this part (errors, notation clashes, extraction artifacts, items checked and fine) is in `source-issues.md`, section FM5. Row labels such as S2 or #7 in this file refer to that section.

**Known slide errors you must not repeat:** KH nonlinear term has factor 1 with H = <u_L^2 u_L'> (not 2 as on pp. 440-461, 510): dW/dt = -35 H3 - 70 nu F4, Z_dot = -35<a^3> (p. 688 prints -70); intermediate step on p. 381 needs (a + b); three Taylor-microscale normalizations (pp. 214, 441, 580): use eps = 15 nu u'^2/lambda_T^2; three scalar-dissipation conventions (pp. 916, 1124, 1247): Yaglom -(4/3) N r with N = kappa<|grad theta|^2>; p. 768 prefactor is 2/7 (not 72); p. 895 factor is 3/2; p. 917 exponent 1/2 applies to D_LL only; C_p is the structure-function constant on p. 872 but the spectral constant on p. 1123; U on pp. 534-545 is the energy v^2 (energy ~ t^(-10/7), rms velocity ~ t^(-5/7)).
