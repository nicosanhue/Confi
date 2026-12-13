# FM6 - Isotropic Compressible Turbulence (reference)

Course: S. Ji, *Fluid Mechanics: A Comprehensive Foundation*, Part Six (275 slides), https://divelab.github.io/fluid/ (BibTeX `ji2027fluid`). Follows D. A. Donzis, "Isotropic compressible turbulence", Ch. 10 of Larsson and Zhong (eds.), *Turbulence and Transition in Supersonic and Hypersonic Flows*; equation numbers (10.x) are the chapter's. Several slides explicitly correct the printed chapter ("corrected form of 10.18" etc.): the slide forms are the ones to use.

**Citation rule.** "(p. N)" = slide N of Part Six; cite as `[FM6 p.N]`. Conventions: <.> ensemble / periodic-volume average; theta = div u (dilatation); omega = curl u; s*_ij traceless strain; Stokes hypothesis (mu_b = 0) unless stated; subscripts s / d = solenoidal / dilatational. Tags (as defined in `SKILL.md`): untagged = checked against the slide text; [verified] = also re-derived or recomputed; [reconstructed] = garbled or wrong on the slide, standard / consistent form supplied; [slide-given] = quoted as printed, not independently checked.

**Self-test.** Questions with answers for this part are in `self-test.md` (section FM6).

**Use this file for:** compressible energy budgets (kinetic vs internal energy, pressure-dilatation, dissipation), the exact decomposition D = mu<omega^2> + (4/3)mu<theta^2>; turbulent Mach number M_t, delta, chi, M_d; Kovasznay modes; Helmholtz decomposition, density-weighted energy partition w = sqrt(rho) u, solenoidal/dilatational exchange; pressure split p_s + p_d; acoustic equipartition F = 1, spectral equipartition, pseudosound; Kraichnan statistical equilibrium (2:1:1) and RNG; K41 phenomenology and C_eps; shocklets (identification, strength PDFs, thickness); compressible Kolmogorov scales and spectra; thermodynamic fluctuations and polytropic behaviour; regime diagram in the (M_t, delta) plane.

**Extraction warning.** Stacked fractions were extracted denominator-first: "32", "34", "38" on pp. 27, 30, 66-69, 84, 129, 136 mean 2/3, 4/3, 8/3 (`source-issues.md`, FM6 extraction artifacts).

**Ten results to know cold**
1. dK/dt = P - D + F, dE/dt = -P + D - Lambda, P = <p'theta'> (pp. 64-71).
2. D = mu<|omega|^2> + (4/3) mu <theta^2> (constant mu, homogeneous; averaged identity) (p. 67).
3. M_t = sqrt(3) u_rms/<c>; delta = u_d,rms/u_s,rms; chi = K_d/K ~ delta^2/(1+delta^2); M_d = M_t delta/sqrt(1+delta^2) (pp. 56-60).
4. Kovasznay modes: vortical (decays nu k^2), entropy (alpha k^2), acoustic (Omega = +-c0 k, damping B = 4nu0/3 + (gamma-1)alpha0) (pp. 85-89).
5. <u_s.u_d> = 0 but <rho u_s.u_d> != 0; K = K_s + K_d exactly with w = sqrt(rho) u (pp. 100-108).
6. Acoustic equipartition <p_d^2> = rho0^2 c0^2 <|u_d|^2> (F = 1); p_d,rms/p0 ~ gamma M_d (pp. 152-156).
7. Kraichnan: K_d/K_s = 1/2, delta = 0.707; RNG: K_d/K_s = 1/3, delta = 0.577 (pp. 175, 179).
8. D_d/D_s ~ delta^2 (empirical; exact (4/3) delta^2 k_d^2/k_s^2) (pp. 136-138).
9. Pressure: <p'^2>/(rho^2 c^2 U_d^2/F) ~ 1 + B^2 F D^-2, D = delta sqrt(1+delta^2)/M_t, transition D ~ 0.5 (pp. 252-259).
10. Regime thresholds: D = 0.5 (pressure), M_t delta^2 = 0.03 (skewness), delta ~ 1 (equal dissipation) (pp. 262-263).

**Verification coverage.** Re-read in full: pp. 9-10, 16-18, 27-30, 34-40, 43, 45-46, 50-51, 54-57, 59-61, 66-69, 81-89, 91, 96, 101, 109, 111-118, 122-126, 128-129, 132-138, 141-179, 183-194, 196-227, 229-249, 251-273. Lower assurance (summarized, not re-read against the slide text): pp. 19-26, 31-33, 41-42, 44, 47-49, 52-53, 58, 62-65, 70-80, 90, 92-95, 97-100, 102-108, 119-121, 127, 130-131, 139, 181-182, 195.

## 1. Map of the part

Outline (p. 4, repeated at pp. 21, 79, 140, 180, 228, 250 as navigation slides): 1 Introduction; 2 Fundamental equations; 3 Decompositions; 4 Some theoretical results; 5 Basic phenomenology; 6 Thermodynamic variables; 7 Regimes and conceptualizations.

| Section | Pages | Content |
|---|---|---|
| Front matter | 1-4 | Title, purpose, AI-use disclosure, outline |
| 1 Introduction | 5-20 | Why isotropic turbulence (5-6); homogeneity/isotropy, R_ij, gradient statistics a,b (7-13); grid turbulence (13); KE decay and power law (14-18); DNS (19-20) |
| 2 Fundamental equations | 21-78 | Conservation laws, constitutive law, thermodynamics (22-40); KE equation and Reynolds budget (41-47); dissipation forms (48-51); similarity, Re, Mach numbers, time scales (52-57); dilatational parameters delta, chi, M_d and the scaling hypothesis (58-61); homogeneous-isotropic energy budgets, two reservoirs, pressure-dilatation, forced/decaying (62-78) |
| 3 Decompositions | 79-139 | Kovasznay linear modes (79-91); Helmholtz velocity decomposition and orthogonality (92-104); density-weighted energy partition (105-109); pressure split p_s + p_d (110-113); chi, delta, M_d, Re_lambda_d (114-121); projected energy budgets and exchange (122-131); DNS energy-exchange cases, mean/instantaneous pressure-dilatation (132-135); dissipation scaling D_d/D_s ~ delta^2 (136-139) |
| 4 Some theoretical results | 140-179 | Inviscid eqs, isentropic approx, acoustic truncation (141-148); pressure equipartition p-eq (149-156); spectral equipartition, pseudosound (157-165); Liouville/Kraichnan statistical mechanics, delta-equipartition (166-177); RNG prediction (178-179) |
| 5 Basic phenomenology | 180-227 | Incompressible K41 (181-195); shocklets (196-207); compressible Kolmogorov scales, dissipation, skewness, spectra, structure functions (208-227) |
| 6 Thermodynamic variables | 228-249 | Coupling (229); pressure in incompressible vs compressible flow (230-234); p_s, p_d statistics and PDFs (235-238); thermodynamic fluctuations, isentropic/polytropic closure, entropy departure beta (239-249) |
| 7 Regimes and conceptualizations | 250-272 | (Mt, delta) as two independent parameters; pressure law with D; dissipation; skewness; regime boundaries; trajectories; equilibrium; unified picture |
| End matter | 273-275 | Reference, acknowledgments, "Thank you" |

Dependencies.
- Section 2 supplies everything: mass/momentum/energy laws -> KE budget (p. 41-47) -> homogeneous budget dK/dt = P - D + F (pp. 47, 64) -> dissipation identity D = D_s + D_d (pp. 66-69).
- Sec. 3 (Helmholtz) defines delta, chi, M_d (needed by Secs. 4, 5, 7). The orthogonality theorem (pp. 100-104) is used again in p. 120, p. 220 (E = E_s + E_d), p. 251 (U^2 = Us^2 + Ud^2).
- Sec. 3's pressure split (p. 110-113) is re-derived in Sec. 6 (pp. 230-235) and consumed in Sec. 7 (pp. 253-259).
- Sec. 4 acoustic equipartition (F = 1) is used in Sec. 7 as F_inf in the dilatational-pressure law (p. 255). Kraichnan delta-equipartition (p. 175) is the reference state for the delta-Mt trajectories (p. 268).
- Sec. 5 K41 phenomenology is the baseline; the compressible versions (pp. 209-227) are re-stated with starred variables (nu*, eps*) and then re-normalized with solenoidal quantities.
- Sec. 7 combines: pressure (D = delta sqrt(1+delta^2)/Mt), dissipation (delta^2), skewness (Mt delta^2).

## 2. Core concepts and definitions

- **Homogeneity / isotropy** (p. 7): statistics invariant under translations / under rotations and reflections (Q^T Q = I). Distinct symmetries. Isotropy gives <u_i> = 0, <u_i u_j> = u_rms^2 delta_ij (p. 8). Equal component variances are necessary, not sufficient, for isotropy (p. 12).
- **Dilatation** theta = div u = A_ii. Fractional volume rate: D ln V/Dt = theta; D ln rho/Dt = -theta (pp. 23, 73). theta < 0 compression; theta = 0 volume-preserving (density only materially conserved).
- **Velocity gradient decomposition** A_ij = d_j u_i = s*_ij + theta delta_ij/3 + Omega_ij (p. 26).
- **Bulk viscosity** mu_b = lambda + (2/3) mu; Stokes: lambda = -2mu/3, mu_b = 0 (p. 27).
- **Viscous heating** Phi = sigma_ij s_ij = 2 mu s*_ij s*_ij + mu_b theta^2 >= 0 (p. 30). Rotation does no viscous work (p. 48).
- **Pressure-dilatation** P = <p theta> = <p' theta'> (since <theta> = 0): reversible exchange between kinetic and internal energy; no definite sign (pp. 72-74).
- **Two energy reservoirs** K = <rho|u|^2>/2 and E = <rho e>; Lambda = cooling, F = forcing (pp. 64-71).
- **Reynolds numbers**: external Re_e = U L_e/nu; internal R_L = <rho> u_rms L/<mu>; Taylor R_lambda = <rho> u_rms lambda/<mu>, lambda^2 = u_rms^2/<(d_1 u_1')^2> (pp. 52-54).
- **Mach numbers**: M = U/<c>; turbulent M_t = <|u'|^2>^{1/2}/<c> = sqrt(3) u_rms/<c>; T_a/T_E ~ u_rms/<c> = M_t/sqrt(3) (pp. 56-57).
- **Helmholtz decomposition** u = u_s + u_d, div u_s = 0, curl u_d = 0; Fourier: u^_d = k(k.u^)/k^2, u^_s = u^ - u^_d (pp. 92-96). Orthogonality <u_s . u_d> = 0 (pp. 100-104).
- **Density-weighted field** w = sqrt(rho) u; |w|^2 = rho|u|^2 = 2x local KE density (not momentum). K = K_s + K_d exactly with K_alpha = <|w_alpha|^2>/2 (pp. 107-108).
- **delta** = u_d,rms/u_s,rms (kinematic ratio; p. 58/116); **chi** = K_d/K (energy fraction; p. 115); **M_d** = <|u_d|^2>^{1/2}/<c> (p. 60/120). Relations chi ~ delta^2/(1+delta^2), M_d = M_t delta/sqrt(1+delta^2) (pp. 59-60, 117, 120).
- **Kovasznay modes** (p. 79-91): vortical, entropy, acoustic; linear about a uniform rest state.
- **Pressure split** p = p_s + p_d, p_s defined by lap p_s = -rho0 (d_j u_s,i)(d_i u_s,j) (pp. 110-113, 235). Definition-dependent, not a projection; p_d is not purely acoustic.
- **Acoustic equipartition function** F = rho0^2 c0^2 <|u_d|^2>/<p_d^2> = <K_a>/<W_a> -> 1 (p. 152).
- **Pseudosound**: compressible fluctuations slaved to vortical motion, not freely propagating (p. 163).
- **Shocklet**: transient shock-like compression front arising spontaneously (p. 196). Identified by theta' < -3 theta_rms and density-profile inflection (p. 197).
- **Starred dissipation variables** (p. 208): rho_bar = <rho>, mu_bar = <mu>, nu* = mu_bar/rho_bar, eps* = <D>/rho_bar. <D/rho> and <D>/<rho> differ when rho fluctuates.
- **Dissipative anomaly**: C_eps = eps L/U^3 -> finite constant as Re -> infinity (p. 183).
- **Kolmogorov scales** eta, u_eta, tau_eta (pp. 185, 209).
- **beta** = (p/p_bar)/(rho/rho_bar)^gamma, entropy-departure measure (p. 247). **gamma_t**: effective polytropic exponent (p. 246).
- **D (pressure parameter)** = M_d/M_s^2 = delta sqrt(1+delta^2)/M_t (p. 257).

## 3. Key equations sheet (verified)

### 3.1 Governing equations (Stokes, calorically perfect ideal gas unless stated)

1. Mass (p. 22-23): d_t rho + d_i(rho u_i) = 0; D rho/Dt = -rho theta; Dv/Dt = v theta.
   Along a trajectory: rho(X,t) = rho(a,0) exp(-int_0^t theta dtau); J = V/V0, rho J = rho0, DJ/Dt = J theta (p. 24).
2. Momentum (p. 25): d_t(rho u_i) + d_j(rho u_i u_j) = -d_i p + d_j sigma_ij + rho f_i.
3. Newtonian stress (p. 27): sigma_ij = 2 mu s_ij + lambda theta delta_ij = 2 mu s*_ij + mu_b theta delta_ij, mu_b = lambda + (2/3) mu. Mean normal stress -p + mu_b theta.
4. Constant coefficients (p. 28): d_j sigma_ij = mu lap u_i + (mu + lambda) d_i theta. Stokes: = mu lap u + (mu/3) grad theta = (4/3) mu grad theta - mu curl omega (using lap u = grad theta - curl omega).
5. Internal energy (p. 29): rho De/Dt = -p theta + d_j(kappa d_j T) + sigma_ij s_ij + Q.
6. Closure (pp. 32-34): p = rho R T; e = c_v T; c_p - c_v = R; c_v = R/(gamma-1); c_p = gamma R/(gamma-1); p = (gamma-1) rho e. Air: R = 287, gamma = 1.4, c_v ~ 718, c_p ~ 1005 J/(kg K).
7. Gibbs (p. 35): T ds = de + p dv; isentropic de = (p/rho^2) d rho.
8. Isentropic laws (pp. 36-37): T/T0 = (rho/rho0)^{gamma-1}; p/p0 = (rho/rho0)^gamma = (T/T0)^{gamma/(gamma-1)}. Requires reference state on the same isentrope. Doubling rho in air: T x 1.32, p x 2.64.
9. Isothermal vs isentropic (pp. 38-39): (dp/drho)_T = RT; c^2 = (dp/drho)_s = gamma p/rho = gamma R T; c_T^2 = c^2/gamma. Air 300 K: c ~ 347, c_T ~ 293 m/s.
10. Material rates, isentropic (p. 40): DT/Dt = -(gamma-1) T theta; Dp/Dt = -gamma p theta. General: D ln p/Dt = -gamma theta + (1/c_v) Ds/Dt.
11. Pressure equation, full (pp. 232-233, Eq. 10.125): d_t p = -u_j d_j p - gamma p theta + (gamma-1)[d_j(kappa d_j T) + tau_ij d_j u_i]. Inviscid: Dp/Dt = -gamma p theta (p. 142).

### 3.2 Energy budgets

12. Instantaneous KE (p. 43, "corrected form of 10.18"): d_t E + d_j(E u_j) = d_j(u_i sigma_ij - p u_j) + p theta - Phi + rho u_i f_i, E = rho u_i u_i/2.
13. Reynolds-fluctuation budget (p. 45; extraction is actually clean): d_t K + d_j(U_j K) = d_j J_j + p' theta' - sigma'_ij d_j u'_i + rho u'_i f_i - R_ij d_j U_i - a_i D_U U_i; J_j = u'_i sigma'_ij - p' u'_j - (1/2) rho u'_j u'_i u'_i; a_i = rho u'_i, R_ij = rho u'_i u'_j, D_U = d_t + U_j d_j.
14. Homogeneous unforced (p. 14, Eq. 10.1): dK/dt = -<D> + <p theta>.
15. Two-reservoir budgets (pp. 64-71, Eq. 10.33): dK/dt = P - D + F; dE/dt = -P + D - Lambda. P = <p'theta'>, D = <sigma_ij d_j u_i>, F = <rho f.u>. Total: d(K+E)/dt = F - Lambda. Stationary: F = Lambda, D = F + P (p. 76). Example F = 10, P = -2 -> D = 8, Lambda = 10 (p. 77).
16. Decay exponent (p. 17): K = C(t-t0)^{-n}; n = (t-t0)(<D> - <p theta>)/K = -d ln K/d ln(t-t0).
17. Incompressible decay (p. 16): <D> = 2mu<s_ij s_ij> = mu<omega^2>; dK/dt = -mu<omega_i omega_i>.

### 3.3 Dissipation identities

18. s_ij s_ij = s*_ij s*_ij + theta^2/3 (p. 49); s_ij s_ij = omega^2/2 + A_ij A_ji (pp. 50, 66).
19. Phi = mu omega_i omega_i + (4/3) mu theta^2 + 2 mu (A_ij A_ji - theta^2) (p. 50, 10.23).
20. A_ij A_ji - theta^2 = d_j(u_i d_i u_j) - d_i(u_i theta) (pp. 51, 67, Eq. 10.34). Homogeneous: <A_ij A_ji> = <theta^2>.
21. Constant mu, homogeneous/periodic (pp. 67, 69; Eqs. 10.36-38): D = D_s + D_d, D_s = mu<|omega|^2>, D_d = (4/3) mu <theta^2>. Exact averaged identity, not pointwise; isotropy not needed.
22. Variable mu (pp. 68, 129): D = <mu omega^2> + (4/3)<mu theta^2> + C, C = 2<mu(A_ij A_ji - theta^2)> = 2<u_i theta d_i mu - u_i (d_i u_j) d_j mu>. Strain-based form D = 2<mu s*s*> stays exact.
23. 1D compression: s* = diag(2theta/3, -theta/3, -theta/3), Phi = (4/3) mu theta^2 (p. 30).
24. Spectral form, constant mu (p. 136): D_s = 2 mu int k^2 E_s dk; D_d = (8/3) mu int k^2 E_d dk, with int E_alpha dk = <|u_alpha|^2>/2. [verified: <theta^2> = <|grad u_d|^2> = 2 int k^2 E_d dk.] Hence D_d/D_s = (4/3) delta^2 k_d^2/k_s^2 (p. 138).

### 3.4 Isotropy and similarity

25. R_ij(r) = R_N delta_ij + (R_L - R_N) r_i r_j/r^2 (p. 9). Incompressible only: R_N = R_L + (r/2) dR_L/dr.
26. a = <A_11^2> = (3<theta^2> + <omega^2>)/15; b = <A_12^2> = (2<omega^2> + <theta^2>)/15 (p. 10). [My check: 3a + 6b = <theta^2> + <omega^2> = <A_ij A_ij>.] Incompressible: b = 2a.
27. f(r) = 1 - r^2/(2 lambda^2) + o(r^2) (p. 54). Incompressible isotropic: eps = 15 nu <(d_1u_1)^2> = 15 nu u_rms^2/lambda^2 (pp. 55, 186). C_eps = 15 R_L/R_lambda^2 (p. 55).
28. M_t = sqrt(3) u_rms/<c>; T_a/T_E ~ M_t/sqrt(3) (pp. 56-57).
29. chi ~ delta^2/(1+delta^2); delta ~ sqrt(chi/(1-chi)) (pp. 59, 117). delta = 0.5, 1, 2 -> chi ~ 0.2, 0.5, 0.8.
30. M_d = M_t delta/sqrt(1+delta^2) ~ M_t sqrt(chi); M_t^2 = M_s^2 + M_d^2 (p. 60). M_t = 0.6: delta = 0.1 -> M_d ~ 0.060; delta = 1 -> 0.424 (also p. 121, chi ~ 0.0099).
31. Scaling hypothesis (p. 61, Eq. 10.32): Q* = f(R_lambda, M_t, delta).

### 3.5 Linear (Kovasznay) theory (about uniform rest state; pp. 81-91)

32. Linear mass d_t rho' + rho0 theta = 0; momentum d_t u' = -grad p'/rho0 + nu0(lap u' + (1/3) grad theta) + f (p. 81).
33. With P = p'/(rho0 c0^2), S = s'/c_p: T'/T0 = S + (gamma-1)P; rho'/rho0 = P - S; theta = -d_t P + d_t S (p. 82). [verified from ds = c_p dT/T - R dp/p.]
34. d_t S = alpha0 lap[S + (gamma-1)P] + f_S; d_t u' = -c0^2 grad P + nu0(lap u' + (1/3) grad theta) + f; alpha0 = kappa0/(rho0 c_p) = nu0/Pr (p. 83).
35. Curl: d_t omega - nu0 lap omega = curl f. Divergence: d_t theta = -c0^2 lap P + (4/3) nu0 lap theta + div f (p. 84). Longitudinal diffusivity b = 4 nu0/3, transverse nu0.
36. Vortical: u^_omega(t) = u^_omega(0) exp(-nu0 k^2 t) (p. 85). Entropy: S^_e(t) = S^_e(0) exp(-alpha0 k^2 t), T'/T0 = S, rho'/rho0 = -S, P = 0 (p. 86). Acoustic: P_tt - c0^2 lap P = 0, Omega^2 = c0^2 k^2, u^_p = c0^2 k P^/Omega (p. 87).
37. Damped acoustic: P_tt - c0^2 lap P - [b + (gamma-1) alpha0] lap P_t ~ 0 (p. 88); Fourier a'' + B k^2 a' + c0^2 k^2 a = 0, B = b + (gamma-1) alpha0; lambda_pm ~ -B k^2/2 +- i c0 k for B k << c0 (p. 89). Pr = 3/4: B = 4 gamma nu0/3. [verified algebraically.]

### 3.6 Helmholtz machinery

38. Fourier projections (pp. 96, 100): Q_ij = k_i k_j/k^2, P_ij = delta_ij - Q_ij; u^_d = Q u^, u^_s = P u^; P_s P_d = 0. Example u^ = (3,1,2), k = (1,1,0) -> u^_d = (2,2,0), u^_s = (1,-1,2) (p. 98).
39. <u_s . u_d> = sum_k u^_s* . u^_d = 0 (pp. 101-103). Physical space: u_d = grad phi, <u_s.grad phi> = <div(phi u_s)> = 0. Generalization <r.q> = <r_s.q_s> + <r_d.q_d> (p. 104).
40. Variable density: <rho u_s . u_d> need not vanish (p. 106). Use w = sqrt(rho) u: K = (1/2)<|w|^2> = K_s + K_d (Eq. 10.63, p. 108). P_alpha(sqrt(rho) u) != sqrt(rho) P_alpha u (p. 109).
41. Pressure: lap p_s = -rho0 (d_j u_s,i)(d_i u_s,j) = rho0[(1/2)|omega|^2 - S_ij S_ij] (pp. 111-112, 231); p_d = p - p_s (p. 113).
42. Dynamics of w (p. 122, Eq. 10.76): Dw_i/Dt = -(1/2) w_i theta - d_i p/sqrt(rho) + d_j sigma_ij/sqrt(rho) + sqrt(rho) f_i.
43. Projected budgets (pp. 123-124, 10.77-78): dK_alpha/dt = A_alpha + Pi_alpha + V_alpha + F_alpha with A = -<w_alpha,i(u_j d_j w_i + w_i theta/2)>, Pi = -<(w_alpha,i/sqrt(rho)) d_i p>, V = <(w_alpha,i/sqrt(rho)) d_j sigma_ij>, F = <w_alpha,i sqrt(rho) f_i>.
44. A_s + A_d = -<d_j(u_j |w|^2/2)> = 0 (p. 125); Pi_s + Pi_d = <p theta> (p. 126); V_s + V_d = -D (p. 127). Constant coefficients: V_s = -mu<|omega|^2>, V_d = -(4/3) mu<theta^2> (p. 128). F_s + F_d = <rho f.u> (p. 130).
45. Full system (p. 131, Fig. 10.5): dK_s/dt = A_s + Pi_s + V_s + F_s; dK_d/dt = -A_s + Pi_d + V_d + F_d; dI/dt = -Pi_s - Pi_d - V_s - V_d - C.

### 3.7 Equipartition results (Sec. 4; assumptions in Sec. 5 of this guide)

46. Acoustic truncation, dimensional (p. 147): d_t u_d = -grad p_d/rho0; d_t p_d = -rho0 c0^2 theta. Wave eq. d_t^2 p_d = c0^2 lap p_d (p. 148).
47. Mode solution (p. 149): p^_d(t) = p^_d0 cos(w_k t) - (rho0 c0/k) theta^_0 sin(w_k t); theta^(t) = theta^_0 cos(w_k t) + (k/(rho0 c0)) p^_d0 sin(w_k t); w_k = c0 k; |theta^|^2 = k^2 |u^_d|^2.
48. Acoustic energy: K_a = rho0 |u_d|^2/2, W_a = p_d^2/(2 rho0 c0^2); d_t(K_a + W_a) + div(p_d u_d) = 0 (p. 150).
49. Phase-averaged (p. 151, 10.88): <p_d^2>_inf = (1/2)(<p_d0^2> + rho0^2 c0^2<|u_d0|^2>); <|u_d|^2>_inf = (1/2)(<|u_d0|^2> + <p_d0^2>/(rho0^2 c0^2)). F_inf = F0(1 + 1/F0)/(1+F0) = 1 (p. 152). Main result <p_d^2> = rho0^2 c0^2 <|u_d|^2> (10.93, p. 153). Example K_a = 4, W_a = 0 -> both 2 J/m^3.
50. Prediction (p. 156): p_d,rms/p0 ~ gamma M_d (F = 1).
51. Spectral eq. (p. 160, 10.94): E_d(k) = E_{p_d}(k)/(rho0^2 c0^2) [reconstructed: slide shows "E_p(k)/(...) with p_d as a subscript/superscript '2d' garble"]. Inverse statement is weaker (p. 161).
52. Crossover (p. 164): k_c eta ~ M_t^3; l_c/eta ~ M_t^-3 (Wang et al. 2017).
53. Kraichnan model (pp. 169-176): barotropic p = c^2 rho; zeta = ln(rho/rho0); d_t zeta + u.grad zeta = -theta; d_t u + u.grad u = -c^2 grad zeta + nu0(lap u + (1/3) grad theta). Phase-space divergence (pp. 171-172): pair contribution -2 nu0(k^2 + k_alpha^2/3) per velocity component, sum -2nu0(3k^2 + k^2/3) = -(20/3) nu0 k^2; Omega = 0 inviscid, < 0 viscous. Quadratic energy E_2 = (rho0/2) sum_k(|u^|^2 + c^2 |zeta^|^2) (p. 173). DOF count solenoidal : dilatational : potential = 2:1:1 (p. 174). Result K_d/K_s = 1/2, delta_inf = 1/sqrt(2) ~ 0.707, chi = 1/3 (p. 175). Spectral p-equipartition recovered: rho0^2 c^2 <|u^_d|^2> ~ <|p^'|^2> (p. 176).
54. RNG (pp. 178-179, Staroselsky 1990): forcing <f_i f_j> = D k^{-y} P_ij delta delta, y > 2; finite-Mach K_s/K_d = 3, delta_inf = 1/sqrt(3) ~ 0.577, chi = 1/4; low-Mach limit K = K_s + O(M_t^8).

### 3.8 Incompressible phenomenology and shocklets

55. eps = 2 nu<s_ij s_ij> = nu<|omega|^2>; d k_t/dt = <u.f> - eps (p. 182). C_eps = eps L/U^3 (p. 183). Fit (p. 184, 10.107): C_eps = A[1 + sqrt(1 + (R_cr/R_lambda)^2)], A ~ 0.2, R_cr ~ 92; limit 2A ~ 0.4; R_lambda = 92 -> 0.483, 460 -> 0.404. [verified.]
56. eta = (nu^3/eps)^{1/4}, u_eta = (nu eps)^{1/4}, tau_eta = (nu/eps)^{1/2} (p. 185); u_eta eta/nu = 1, eta/u_eta = tau_eta.
57. R_L = C_eps R_lambda^2/15; L/eta = C_eps^{1/4} R_L^{3/4}; lambda/eta = 15^{1/4} R_lambda^{1/2}; U/u_eta = R_lambda^{1/2}/15^{1/4} (p. 186) [verified]. Scalings L/eta ~ R_lambda^{3/2}, lambda/eta ~ R_lambda^{1/2}, U/u_eta ~ R_lambda^{1/2}. Factor 4 in R_lambda -> factor 8 in L/eta.
58. S_2 = C_2 (eps r)^{2/3} (p. 187); S_2 = 2U^2[1 - f(r)], ~ U^2 r^2/lambda^2 for small r, -> 2U^2 at large r (p. 188). E(k) = C_K eps^{2/3} k^{-5/3}, C_K ~ 1.6 (p. 189). eps = 2 nu int k^2 E dk. Universal form E/(u_eta^2 eta) = f_K(k eta) with u_eta^2 eta^{-2/3} = eps^{2/3} [verified dimensionally] (p. 190).
59. Four-fifths: S_3(r) = -(4/5) eps r (p. 191); eps = -5 S_3/(4r). K41: S_n = C_n (eps r)^{n/3} (p. 192); gradient skewness S ~ -0.5 (p. 193); intermittency xi_n < n/3 at high n (p. 194).
60. Simple wave: c = c0 + (gamma-1)u/2, u + c = c0 + (gamma+1)u/2 (p. 196). Shock criterion theta' < -3 theta_rms (p. 197).
61. Rankine-Hugoniot (pp. 198-199): m = rho1 w1 = rho2 w2; p2 - p1 = m^2(v1 - v2); e2 - e1 = (1/2)(p1+p2)(v1-v2); rho_r = [(gamma+1)p_r + (gamma-1)]/[(gamma-1)p_r + (gamma+1)] (10.118). Weak: rho_r - 1 ~ (p_r-1)/gamma; strong: rho_r -> (gamma+1)/(gamma-1).
62. Normal Mach (p. 200): M_n = w1/c1; p_r = 1 + 2gamma(M_n^2 - 1)/(gamma+1); rho_r = (gamma+1)M_n^2/[2 + (gamma-1)M_n^2]; M_n = sqrt(1 + (gamma+1)(p_r-1)/(2gamma)). gamma = 1.4, p_r = 1.5 -> M_n = 1.195, rho_r = 1.333 [verified; consistent with 10.118].
63. Shock strength PDFs (p. 202): z = M_n - 1; Samtaney: P(z) = 2 c1 z exp(-c1 z^2), mode (2c1)^{-1/2}; Wang et al. 2011: P(z) = c2 exp(-c2 z), mean 1/c2. Thickness (p. 203, 10.119): l_s ~ mu1/(rho1 c1 (M_n-1)) = nu1/(c1(M_n-1)). Most probable l_s,mp/eta ~ 15^{1/4} sqrt(8 alpha/(gamma+1)); alpha = 1.5, gamma = 1.4 -> 4.4 eta [verified numerically: 1.968 x 2.236 = 4.40] (p. 204).

### 3.9 Compressible phenomenology (starred variables)

64. eta = (mu_bar^3/(<D> rho_bar^2))^{1/4} = (nu*^3/eps*)^{1/4}; u_eta = (mu_bar<D>/rho_bar^2)^{1/4}; tau_eta = (mu_bar/<D>)^{1/2} (p. 209, 10.120).
65. L/eta = C_eps^{1/4} R_L^{3/4}; U/u_eta = C_eps^{-1/4} R_L^{1/4}; same scalings with R_lambda (p. 210) [verified].
66. <D> = <D_s> + <D_d>, eps_d/eps_s ~ delta^2 (pp. 212, 260, Eq. 10.142); eps* ~ eps_s(1+delta^2); dilatational fraction delta^2/(1+delta^2) (delta = 0.1: 1%; 1: 50%; 3: 90%; p. 139).
67. C_eps,s = A[1 + sqrt(1 + (R^s_cr/R_lambda,s)^2)] (p. 214); high-Re limit eps* L_s/U_s^3 -> 2A(1+delta^2).
68. Crossover model: R'_cr = R^s_cr g(delta), g = (1+delta)^2/sqrt(1+delta^2) (Eq. 10.122); g ~ 1 + 2 delta (small), ~ delta (large). R^s_cr = 92: R'_cr ~ 94 (delta = 0.01), 260 (delta = 1), 1108 (delta = 10) [verified]. Eq. 10.121 as printed is inconsistent with it (see register).
69. Compensated spectrum: if E_s = C_K eps_s^{2/3} k^{-5/3} then E_s k^{5/3}/eps*^{2/3} ~ C_K (1+delta^2)^{-2/3} (p. 221). eta_s = (nu*^3/eps_s)^{1/4}; eta_s/eta ~ (1+delta^2)^{1/4} (p. 222). E_d: M_t^4 k^{-3} model above crossover (p. 223).
70. Dilatational structure functions: xi_n^d = min(n, alpha) in the front model (p. 226).
71. Pressure statistics (pp. 239-241): p_bar = R(rho_bar T_bar + <rho'T'>); p'/p_bar = (a + b + ab - C)/(1 + C), a = rho'/rho_bar, b = T'/T_bar, C = <ab>; weak: p'/p ~ a + b; I_p^2 ~ I_rho^2 + I_T^2 + 2 r_rhoT I_rho I_T.
72. Isentropic tests (pp. 243-248): p'/p ~ gamma rho'/rho + s'/c_v; gamma_rms = sqrt(<p'^2>)/p_bar over sqrt(<rho'^2>)/rho_bar; isentropic ~ gamma, isothermal 1, measured 1-1.4. Polytropic p/p_bar = (rho/rho_bar)^{gamma_t}, T ~ rho^{gamma_t-1}. beta = B(1+a)^{gamma_t-gamma}; sqrt(<beta'^2>) ~ (|gamma - gamma_t|/gamma_t) sqrt(<p'^2>)/p_bar; example gamma = 1.4, gamma_t = 1.2, I_p = 0.06 -> 0.01 [verified]. Low Mt: I_p^2 ~ M_t^4, so rms(beta') ~ M_t^2 and variance ~ M_t^4 (p. 249).
73. Pressure scaling (pp. 252-258): Batchelor p_rms ~ A rho_bar u_rms^2, A ~ 0.91; <p_s'^2>/p_bar^2 ~ (A^2 gamma^2/9) M_t^4 (10.134); <p_d'^2> = rho_bar^2 c_bar^2 U_d^2/F_inf, <p_d'^2>/p_bar^2 ~ gamma^2 M_d^2/F_inf; <p'^2> ~ B^2 rho_bar^2 U_s^4 + rho_bar^2 c_bar^2 U_d^2/F_inf, B = A/3; normalized: F_inf <p'^2>/(p_bar^2 gamma^2 M_d^2) ~ 1 + B^2 F_inf D^{-2}; D = delta sqrt(1+delta^2)/M_t; D_tr ~ 0.5. [all verified algebraically.]
74. Skewness: S_g = <g^3>/<g^2>^{3/2}, incompressible -0.5; departures set by M_t delta^2 ~ 0.03 (pp. 261, 219).
75. Boundaries (p. 262): D = 0.5 <=> M_t = 2 delta sqrt(1+delta^2) -> delta_DDE = [(sqrt(1+M_t^2) - 1)/2]^{1/2} ~ M_t/2 (small M_t); delta_S = sqrt(0.03/M_t) ~ M_t^{-1/2}. M_t = 0.3: 0.148, 0.316; M_t = 0.8: 0.375, 0.194 [verified]. Examples (pp. 264-265) check: delta = 0.05, 0.20, 0.50 at M_t = 0.3 -> D = 0.167, 0.680, 1.86; X = 0.00075, 0.012, 0.075.

## 4. Derivation logic

**4.1 Energy budget -> role of pressure and viscosity (pp. 41-51, 64-78).** Dot momentum with u. Pressure work -u.grad p = -div(pu) + p theta; viscous work u_i d_j sigma_ij = d_j(u_i sigma_ij) - Phi. Periodic/homogeneous averaging kills the divergences. Result dK/dt = P - D + F. Internal energy gets the opposite P and D. Insight: kinetic energy is lost only through the strain part of the gradient (Phi >= 0); P is a reversible exchange whose mean can be small while instantaneous values are large (p. 135).

**4.2 Dissipation = rotational + dilatational (pp. 48-51, 66-69).** s_ij s_ij = omega^2/2 + A_ij A_ji; the leftover A_ij A_ji - theta^2 is a pure divergence, so its average vanishes for constant mu. Hence D = mu<omega^2> + (4/3) mu <theta^2>. The 4/3 arises as 2mu x (theta^2 - theta^2/3 [Stokes subtraction]) = (4/3) mu theta^2. Insight: omega and theta give an exact decomposition of dissipation, but the identity is averaged and needs constant mu.

**4.3 Isentropic thermodynamics (pp. 35-40).** Gibbs + ideal gas + e = c_v T -> dT/T = (gamma-1) d rho/rho -> T ~ rho^{gamma-1}, p ~ rho^gamma. With D ln rho/Dt = -theta: Dp/Dt = -gamma p theta. Pressure is slaved to dilatation when entropy is conserved; entropy sources (viscous, conduction, shocks) add (1/c_v) Ds/Dt.

**4.4 Kovasznay modes (pp. 80-91).** Linearize about uniform rest. Choose (u, P, S) as variables (T and rho follow). The curl equation decouples vorticity (diffusive); div + mass + entropy give the coupled (P, S) system. Eigenmodes: P = S = 0 vortical; u = 0, P = 0 entropy (density and temperature opposite at fixed pressure); S = 0, curl u = 0 acoustic (propagating). Viscosity + conduction damp acoustic waves with B = 4nu0/3 + (gamma-1) alpha0. Insight: each mode has a unique thermodynamic fingerprint (p. 90); this linear picture is for weak disturbances and shock interaction, not nonlinear turbulence (p. 91).

**4.5 Helmholtz orthogonality and the density problem (pp. 92-109).** In Fourier space, project with Q_ij = k_i k_j/k^2. Parseval gives <u_s.u_d> = 0 (no isotropy needed). With variable density the weight rho spoils this (<rho u_s.u_d> = <rho' u_s.u_d> != 0). Fix: apply the decomposition to w = sqrt(rho) u so that K = (1/2)<|w|^2> = K_s + K_d exactly. Caveat: P_alpha(sqrt(rho) u) != sqrt(rho) P_alpha(u), because div(sqrt(rho) u_s) = u_s.grad sqrt(rho) != 0; hence chi (weighted) and delta (unweighted) are distinct, and their agreement chi ~ delta^2/(1+delta^2) is empirical (Fig. 10.4, even for delta ~ 10; p. 117).

**4.6 Energy exchange between modes (pp. 122-131).** Product rule on w = sqrt(rho) u with D sqrt(rho)/Dt = -sqrt(rho) theta/2 gives Eq. 10.76. Project and average. The advection terms sum to a divergence (A_s = -A_d: pure exchange). Pressure terms sum to <p theta>; viscous terms to -D. Insight: nonlinear coupling moves energy between K_s and K_d; pressure and viscosity connect each to internal energy. DNS (pp. 132-133) shows that amount of dilatation (delta) and strength of coupling (A_s) are separate: case (c) with delta ~ 9.9 and M_t = 0.17 has weaker coupling than case (b) with delta = 0.26, M_t = 0.88.

**4.7 D_d/D_s ~ delta^2 (pp. 136-139).** Spectral weighting: D_alpha ~ k^2-weighted energy, giving exact D_d/D_s = (4/3) delta^2 (k_d^2/k_s^2). Empirical collapse D_d/D_s ~ delta^2 then implies k_d^2/k_s^2 ~ 3/4. Mach-number-only closures D_d/D_s ~ M_t^alpha (alpha = 2, 4, 5) scatter heavily (p. 137) because M_t does not fix delta.

**4.8 Acoustic equipartition (pp. 142-156).** Isentropic + weak perturbation -> acoustic system d_t u_d = -grad p_d/rho0, d_t p_d = -rho0 c0^2 theta (valid when T_a << T_E, i.e. low M_0, so P ~ 1 and slow nonlinear terms are dropped; p. 147). Each Fourier mode is an oscillator of frequency c0 k exchanging K_a and W_a with K_a + W_a conserved. Phase averaging (cos^2 -> 1/2, sin cos -> 0) over 1 << tau << 1/M_0 gives F_inf = 1 irrespective of F0. Insight: equipartition is a time-averaged property of oscillators; says nothing about solenoidal energy.

**4.9 Spectral equipartition (pp. 157-165).** The same per-mode argument summed over a shell gives E_d(k) = E_pd(k)/(rho0^2 c0^2), strictly stronger than the integrated version (p. 161 illustrative table 9+1 vs 8+2). DNS: range of agreement widens with M_t (p. 162). Acoustic vs pseudosound crossover k_c eta ~ M_t^3 (p. 164).

**4.10 Kraichnan statistical mechanics (pp. 166-177).** Liouville: Hamiltonian flows have zero phase-space divergence; Df/Dt = 0; the microcanonical measure is stationary; equal energy per quadratic DOF. Apply to the inviscid truncated barotropic model: the nonlinear terms and pressure coupling are divergence-free in phase space (off-diagonal), viscosity contributes -(20/3) nu0 k^2 per pair, so the argument applies only for inviscid, weakly forced, well-mixed modes. Energy E_2 = sum(|u^|^2 + c^2|zeta^|^2) has 4 quadratic coordinates per k (2 transverse, 1 longitudinal, 1 density): ratio 2:1:1, so K_d/K_s = 1/2, delta_inf = 0.707, chi = 1/3. Longitudinal = potential also reproduces p-equipartition. RNG instead gives K_d/K_s = 1/3 (delta_inf = 0.577). Both are reference states, not universal laws (p. 177).

**4.11 Classical phenomenology (pp. 181-195).** Energy injected at L, U; turnover T_L ~ L/U; eps ~ U^3/L (Taylor; dissipative anomaly). Dimensional analysis with only (nu, eps) gives eta, u_eta, tau_eta; with only (eps, r) gives S_2 ~ (eps r)^{2/3} and E ~ eps^{2/3} k^{-5/3}. Four-fifths is the one exact result (from the two-point NS energy balance). Constant-skewness assumption links it to S_2 (p. 192).

**4.12 Shocklets (pp. 196-207).** Nonlinear steepening: characteristic speed u + c = c0 + (gamma+1)u/2 increases with u, compressions steepen; viscosity/conduction regularize with thickness l_s ~ nu1/(c1(M_n - 1)) from balancing (Delta w)^2/l_s ~ nu1 Delta w/l_s^2 with Delta w ~ c1(M_n-1). Identified by theta' < -3 theta_rms plus matching the R-H jump (10.118). Local M_n can exceed 1 even if M_t < 1 (p. 200). Shocklets occupy a few percent of the volume yet affect high-order moments (p. 207).

**4.13 Compressible dissipation scaling and the crossover (pp. 208-217).** Replace (nu, eps) by (nu*, eps*). Total C_eps shows scatter (Fig. 10.17a); with solenoidal quantities it collapses (10.17b). Combining with eps* ~ eps_s(1+delta^2) gives the total-dissipation model; the crossover Reynolds number grows with delta (p. 217).

**4.14 Pressure laws (pp. 229-259).** Incompressible: take div of momentum -> Poisson, lap p = rho0(omega^2/2 - S:S). Dimensional analysis -> p_rms ~ A rho u_rms^2. Compressible: pressure evolves via 10.125 (advection, -gamma p theta, heating). Linearized: wave eq. -> acoustic speed. Split pressure into inertial (p_s ~ M_s^2) and acoustic (p_d ~ M_d via equipartition). Neglect covariance, add variances, normalize -> 1 + B^2 F_inf D^{-2}. D is the ratio of the two pressure scales: D = M_d/M_s^2.

**4.15 Thermodynamic closure (pp. 239-249).** From p = rho R T instantaneous: p'/p_bar ~ a + b (weak). Isentropic: b = (gamma-1) a; isothermal: b = 0; isobaric b = -a. Polytropic gamma_t between 1 and gamma; entropy fluctuations make p'/p = gamma rho'/rho + s'/c_v.

**4.16 Regimes (pp. 251-272).** Two independent parameters (M_t, delta). Pressure regime from D = 0.5; skewness from M_t delta^2 = 0.03; dissipation partition from delta alone. Combine in the (M_t, delta) plane (four regimes; p. 263). Trajectories of flows (pp. 266-267, 270): delta can fall as M_t increases for dilatationally forced flow because intermodal exchange strengthens.

## 5. Dimensionless groups, regimes, scaling laws, constants (as given on the slides)

| Quantity | Value / law | Page | Status |
|---|---|---|---|
| Air gas constant, gamma | R = 287 J/(kg K); gamma = 1.4; c_v ~ 718; c_p ~ 1005 | 34 | exact thermodynamics |
| Air sound speed at 300 K | c ~ 347 m/s; c_T ~ 293 m/s | 39 | |
| K41 constant | C_K ~ 1.6 | 189, 220 | empirical |
| Four-fifths | -4/5 | 191 | exact (ideal limit) |
| Gradient skewness (incompressible) | ~ -0.5 | 193, 218, 261 | empirical |
| C_eps fit | A ~ 0.2; R_cr ~ 92; C_eps -> 2A ~ 0.4; C_eps(92) = 0.483; C_eps(460) = 0.404 | 184 | empirical fit |
| Solenoidal analogue | A ~ 0.2, R^s_cr ~ 92 | 214 | "reference values, not universal" |
| Isotropic eps | eps = 15 nu u_rms^2/lambda^2 | 55, 186 | incompressible isotropic |
| T_a/T_E | M_t/sqrt(3) (also written ~ M_t) | 57, 135 | |
| Acoustic-equilibrium window | 1 << tau << M_0^{-1} | 151 | |
| F_inf | 1 | 152 | derived (inviscid, weak) |
| p_d,rms/p0 | gamma M_d | 156 | at F = 1 |
| Crossover k_c eta | ~ M_t^3 | 164 | Wang et al. 2017 |
| Kraichnan | K_d/K_s = 1/2; delta = 0.707; chi = 1/3 | 175 | |
| RNG | K_s/K_d = 3; delta = 0.577; chi = 1/4 | 179 | |
| Phase-space contraction | -(20/3) nu0 k^2 per pair | 172 | |
| Shocklet threshold | theta' < -3 theta_rms | 197 | operational |
| M_t of Fig 10.14 | M_t ~ 0.612, R_lambda ~ 50 | 196 | |
| Samtaney decaying case | R_lambda ~ 175, M_t ~ 0.5 | 201 | |
| Shocklet thickness | l_s,mp ~ 4.4 eta (alpha = 1.5, gamma = 1.4) | 204 | |
| "Low-moderate" Mach regime | M_t <~ 0.4: sub-Kolmogorov shocklets rare | 205 | cited study |
| Shocklet volume fraction | a few percent | 207 | |
| E_d spectrum model | ~ M_t^4 k^-3 (above crossover) | 223 | prefactor implicit |
| Dilatational spectral from shocks | k^-2 (jump) | 206 | idealized |
| Dissipation ratio | E_d/E_s ~ delta^2 (alpha exponents for M_t alone: 2, 4, 5) | 137-138, 260 | empirical (Donzis-John) |
| Dilatational structure functions | xi_n^d = min(n, alpha); data at R_lambda ~ 254, M_t ~ 1, delta ~ 0.22 | 225-226 | model |
| Pressure skewness sign change | ~ M_t ~ 0.3 | 238 | empirical |
| Pressure transition | r_p ~ 1 near M_t ~ 0.3 | 236 | forcing-specific |
| Pressure-dilatation mean | more negative above M_t ~ 0.4 | 134 | R_lambda 38-450 |
| Batchelor A | ~ 0.91 | 252 | stochastic forcing |
| B | A/3 ~ 0.30 | 256 | |
| D_tr | ~ 0.5 | 259 | empirical |
| Skewness threshold | M_t delta^2 ~ 0.03 | 219, 261 | empirical |
| I_p^2 | ~ M_t^4 (low Mt, solenoidal forcing) | 249 | |
| gamma_rms | 1-1.4 (diatomic) | 244 | |
| gamma_t | 1 < gamma_t < gamma | 246 | |
| Trajectories | delta ~ M_t^2.6 (low), M_t^1.3 (high) [Wang Ia, Ib]; delta ~ M_t^3 shear; delta ~ M_t^-0.67 (case V) | 266-267 | observed |
| Regime thresholds | D = 0.5; X = M_t delta^2 = 0.03; equal dissipation at delta ~ 1 | 262-263 | |

Reynolds-number scaling summary: R_L = C_eps R_lambda^2/15; L/eta ~ R_lambda^{3/2}; lambda/eta ~ R_lambda^{1/2}; U/u_eta ~ R_lambda^{1/2} (pp. 186, 210). Fig. 10.16 supports this in solenoidally forced DNS at M_t ~ 0.1-0.6 (p. 211).

Parametric guide for the regime diagram (p. 263). Pressure: D < 0.5 inertial, D > 0.5 acoustic (dilatationally dominated). Skewness: X < 0.03 classical, X > 0.03 modified. Dissipation: delta^2/(1+delta^2) dilatational share.

## 6. Common pitfalls / subtle points the slides emphasize

1. Homogeneity and isotropy are separate; equal component variances do not imply isotropy (pp. 7, 12). Isotropy does not remove dilatation or the incompressible R_N relation does not hold in compressible flow (p. 9).
2. theta = 0 does not mean uniform density (p. 23). Divergence-free flow still stretches, shears, rotates elements (p. 24).
3. Stokes' hypothesis mu_b = 0 does not mean zero dilatational dissipation: 1D compression gives Phi = (4/3) mu theta^2 (p. 30). Pure isotropic compression (s* = 0) gives Phi = 0 under Stokes yet still heats by pressure work. Stokes is not a thermodynamic identity (p. 27).
4. Adiabatic != isentropic (viscosity, shocks). Isentropic relations require a reference on the same isentrope (pp. 35-37).
5. Isothermal sound speed c_T^2 = c^2/gamma: p = c_T^2 rho, not c^2 rho (p. 39).
6. Vorticity is not a local heating mechanism; the omega^2 form is an averaged identity and fails for variable viscosity (pp. 50-51, 68, 129).
7. Constant-mu identity D = mu<omega^2> + (4/3) mu <theta^2> is exact, averaged, not pointwise, and needs no isotropy (p. 67). With mu(T) a correction C appears (p. 68); the strain-based form stays exact.
8. Small mean P does not imply weak instantaneous exchange: excursions ~10x mean dissipation with 70% dilatational forcing (p. 135).
9. <u_s.u_d> = 0 is global, not local, and not statistical independence (p. 102). It does not extend to <rho u_s.u_d>; use w = sqrt(rho) u (pp. 106-108).
10. Fields v_alpha = w_alpha/sqrt(rho) are not solenoidal/irrotational; do not confuse with u_s, u_d (p. 109).
11. Pressure split p_s + p_d is definition-dependent; p_d is not purely acoustic; covariance <p_s' p_d'> does not vanish by any identity (pp. 113, 236, 256).
12. chi (energy, weighted) vs delta (velocity, unweighted) vs M_d: agreement chi ~ delta^2/(1+delta^2) is exact only at constant density (p. 117-118).
13. M_t alone cannot characterize compressible turbulence (pp. 61, 121, 137, 251, 254): same M_t, very different delta, M_d, pressure regime.
14. M_t = sqrt(3) u_rms/<c>; the three-component vs one-component rms factor appears repeatedly (pp. 56, 120, 252-253). Define carefully: u_rms (one component) vs U (three-component rms).
15. Linear modes: the longitudinal Fourier polarization does not prove a propagating sound mode (p. 97); the Kovasznay decomposition is a linear reference model only (p. 91).
16. Zero net nonlinear transfer A_s + A_d = 0 does not mean zero spectral transfer (p. 125).
17. Equipartition (F = 1) is an averaged, intermediate-time result (p. 151, "not a literal infinite-time limit") and does not constrain solenoidal energy (p. 153). Equal integrated variances can hide scale-dependent differences (p. 161). Spectral equipartition does not predict a slope (p. 165).
18. Equal energy per DOF does not mean equal energy in the two velocity sectors (2:1:1 gives K_d/K_s = 1/2) (pp. 174-175). Viscosity breaks phase-space volume conservation (p. 172). delta_inf values are references, not universal limits (pp. 177, 179, 268).
19. Shock criterion theta' < -3 theta_rms does not by itself prove shock jump conditions (p. 197); agreement with the Hugoniot relation is stronger evidence (p. 201). Local M_n > 1 is possible with M_t < 1 (p. 200). Not all dilatational motion is shocklets (p. 207). Shocklet-thickness law is only for weak shocks (p. 203).
20. Mean dissipation: <D/rho> != <D>/<rho>; <mu/rho> != <mu>/<rho> (p. 208). The book defines eps* = <D>/rho_bar.
21. Total statistics hide solenoidal universality; normalize with solenoidal scales (pp. 213, 221-222, 227). The compensated plateau shifts by (1+delta^2)^{-2/3} without changing the solenoidal cascade (p. 221). High-k spectral uptick = aliasing (p. 221).
22. Dilatational structure functions saturate (xi_n^d = min(n, alpha)); front-model is illustrative, not a fit (p. 226).
23. Longitudinal gradient is not dilatation (p. 218). In incompressible flow a negative longitudinal gradient does not imply compression (p. 193).
24. p-law: neglecting covariance is a modelling approximation, not a consequence of Helmholtz orthogonality (p. 256). D arises from competing pressure mechanisms (p. 257).
25. Pressure Poisson equation fixes curvature, not pressure; sign of laplacian does not locate extrema (pp. 112, 231).
26. A single isentropic law cannot describe all scales (shocklets generate entropy; p. 243). rms-ratio gamma_rms equal to gamma does not establish a pointwise law (p. 244). Alignment test cos alpha = 1 needs both gradients nonzero (p. 245).
27. Thresholds (D = 0.5, M_t delta^2 = 0.03, M_t ~ 0.3, delta equilibrium) are data-derived, not conservation-law consequences (p. 272). R_lambda still matters (p. 272).
28. Strongly dilatationally forced flows can show delta falling with rising M_t (pp. 267, 270).

## 7. Source issues (pointer)

The full register for this part (errors, notation clashes, extraction artifacts, items checked and fine) is in `source-issues.md`, section FM6. Row labels such as S2 or #7 in this file refer to that section.

**Known slide errors you must not repeat:** stacked fractions extracted as "32", "34", "38" (pp. 27, 30, 66-69, 84, 129, 136) mean 2/3, 4/3, 8/3; Eq. 10.121 is inconsistent with 10.122 (pp. 215-216): use R'_cr = R^s_cr g(delta); p. 258: use B = A/3 in (10.139); C_eps on p. 55 is 15 nu L/(u_rms lambda^2) = 15 R_L/R_lambda^2; the slide forms marked "corrected form" (pp. 29, 43, 82, 147, 246, 248, 252, 256) differ from the printed book on purpose.
