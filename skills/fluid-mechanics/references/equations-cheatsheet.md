# Equations cheatsheet (all six parts)

Most-used equations of S. Ji, *Fluid Mechanics: A Comprehensive Foundation* (https://divelab.github.io/fluid/, `ji2027fluid`). Each entry: equation; assumptions in brackets; slide citation `[FMx p.N]`. Plain-text math: d_t = partial time derivative, D/Dt = material derivative, lap = Laplacian, <.> = ensemble average. For derivations and pitfalls open the part file. Items marked (!) touch a known slide issue: see `source-issues.md`.

---

## 1. Kinematics and vector identities

- div V = (1/dV) D(dV)/Dt = D ln(dV)/Dt: fractional volume rate [FM1 p.45]
- D/Dt = d_t + V.grad; a = DV/Dt = d_t V + (V.grad)V [FM1 pp.112, 116]
- (V.grad)V = grad(V^2/2) - V x omega [FM2 p.8]
- L_ij = dV_i/dx_j = D_ij + W_ij; D symmetric (strain rate), W antisymmetric (rotation); tr D = div V [FM1 pp.164-165]; same as G = S + Omega [FM4 pp.31-32]
- Angular velocity = (1/2) curl V; vorticity xi (or omega) = curl V [FM1 pp.155-156]
- Engineering shear rate eps_xy = du/dy + dv/dx = 2 D_xy [FM1 pp.160, 165]
- Deviatoric strain S' = S - (theta/3) I, theta = div V [FM4 p.38]
- lap u = grad(div u) - curl(curl u) [FM1 p.240; FM4 p.65]
- Biot-Savart (incompressible): u(x) = (1/4pi) int omega(y) x (x - y)/|x - y|^3 dy [FM1 p.240]
- Helmholtz / projection: u = u_s + u_d; in Fourier u^_d = k(k.u^)/k^2, P_ij = delta_ij - k_i k_j/k^2 [FM1 pp.239, 242; FM6 pp.96, 100]; <u_s.u_d> = 0 (periodic/homogeneous) [FM6 pp.101-103]
- Circulation (Anderson): Gamma = -closed-int V.ds = -int xi.n dS (clockwise positive) [FM1 pp.169-174]; early slides use +closed-int V.dl [FM1 pp.26, 30] (!)
- Stream function (2D incompr.): u = dpsi/dy, v = -dpsi/dx; omega_z = -lap psi [FM2 p.37]
- Streamline: dx/u = dy/v = dz/w (fixed t) [FM1 p.139]

## 2. Conservation laws (fixed control volume / differential)

- Continuity: d_t int rho dV + closed-int rho V.dS = 0 [FM1 p.59]; d_t rho + div(rho V) = 0 [FM1 p.62]; D rho/Dt = -rho div V [FM1 p.123]
- Momentum, integral: d_t int rho V dV + closed-int (rho V.dS) V = -closed-int p dS + int rho f dV + F_visc [FM1 p.75]
- Momentum, differential: d_t(rho V) + div(rho V V + p I) = rho f + div tau [FM1 p.131; FM3 p.532]; rho DV/Dt = -grad p + rho f + div tau [FM4 pp.56-61]
- Energy: d_t(rho E) + div[(rho E + p)V] = rho q_dot + rho f.V + div(k grad T) + div(tau.V), E = e + V^2/2 [FM1 pp.101-102; FM4 pp.77-78]
- Enthalpy: h = e + p/rho; rho E + p = rho(h + V^2/2); h0 = h + V^2/2 [FM1 p.99; FM3 p.557]
- rho Dh0/Dt = d_t p + rho q_dot + rho f.V [inviscid] -> h0 constant along streamlines if steady, adiabatic [FM3 pp.557-559]
- Generic identity: d_t(rho f) + div(rho f V) = rho Df/Dt (uses continuity) [FM1 p.128]
- Entropy: Ds/Dt = 0 [smooth, inviscid, adiabatic] [FM3 p.564]; rho Ds/Dt = -div(q/T) + Phi/T + k|grad T|^2/T^2 [FM4 p.81]
- Crocco: T grad s = grad h0 - V x omega + d_t V; steady: V x omega = grad h0 - T grad s [FM3 pp.572-573]
- Closure (calorically perfect gas): p = rho R T, e = c_v T, p = (gamma - 1)(rho E - rho V^2/2) [FM1 p.105; FM3 p.536]

## 3. Constitutive laws and transport

- Newtonian: tau = 2 mu S + lambda theta I = 2 mu S' + zeta theta I, zeta = lambda + (2/3) mu (bulk viscosity) [FM4 p.41; FM6 p.27]; Stokes: zeta = 0 [FM4 pp.41-42]
- Mechanical pressure p_m = -tr(sigma)/3 = p - zeta theta [FM4 p.45]
- div tau = mu lap V + (mu + lambda) grad theta [const coeff.] [FM6 p.28]; incompressible: mu lap V = -mu curl omega [FM4 pp.63-65]
- Dissipation Phi = tau:S = 2 mu S':S' + zeta theta^2 >= 0 [FM4 p.79]; 1D compression Phi = (4/3) mu theta^2 [FM6 p.30]
- Fourier q = -k grad T; Fick J = -rho D grad Y; Newton tau_xy = mu du/dy [FM1 pp.187-196; FM4 pp.26-28]
- Diffusivities: nu = mu/rho, alpha = k/(rho c_p), D; Pr = nu/alpha, Sc = nu/D, Le = alpha/D = Sc/Pr; Pe_T = Re Pr [FM1 p.203]
- Diffusion time t ~ L^2/chi, chi ~ c_bar lambda (gas) [FM1 p.202]
- Sutherland (air): mu/mu0 = (T/T0)^(3/2)(T0 + 110)/(T + 110), T0 = 288.16 K, mu0 = 1.7894e-5 kg/(m s) [FM4 p.29]

## 4. Incompressible flow

- NS: d_t u + (u.grad)u = -grad p/rho + nu lap u, div u = 0 [FM1 p.229; FM4 p.62]
- Vorticity: D omega/Dt = (omega.grad)u + nu lap omega; 2D: D omega_z/Dt = nu lap omega_z [FM4 p.66]
- Pressure Poisson: lap p = -rho (d_i u_j)(d_j u_i) = rho(|omega|^2/2 - S:S) = 2 rho Q, Q = (||Omega||^2 - ||S||^2)/2 [FM1 pp.229-231]
- Green function: -lap G = delta, G = 1/(4 pi r); p nonlocal [FM1 pp.234-237]
- Bernoulli: p + rho V^2/2 = const along streamline [steady, inviscid, incompressible, no body force]; everywhere if irrotational; grad B = rho V x omega [FM2 pp.5-8]
- p0 = p + rho V^2/2; V = sqrt(2(p0 - p)/rho) [FM2 pp.9, 22]
- Duct: A V = const; dV/V = -dA/A; dp = rho V^2 dA/A [FM2 p.13]
- Venturi: p1 - p2 = (rho V1^2/2)[(A1/A2)^2 - 1]; Q = A2 sqrt(2(p1 - p2)/(rho(1 - beta^2))), beta = A2/A1 [FM2 pp.14-15]
- Equivalent airspeed Ve = V sqrt(rho/rho_SL) [FM2 p.24]
- Cp = (p - p_inf)/q_inf [any flow]; Cp = 1 - (V/V_inf)^2 [incompr., irrotational]; Cp,stag = 1 [FM2 pp.27-29]
- Potential flow BVP: lap phi = 0; dphi/dn = 0 on body; grad phi -> V_inf [FM2 p.42]

## 5. Acoustics and waves (linear)

- c^2 = (dp/drho)_s = K_s/rho0 = gamma p/rho = gamma R T; isothermal c_T^2 = RT = c^2/gamma [FM1 pp.271-276; FM3 p.161; FM6 p.39]
- Wave equation p'_tt = c^2 lap p' [FM1 p.278]; d'Alembert f(x - ct) + g(x + ct) [FM1 p.261]
- Riemann variables w_+- = p' +- rho0 c u'; impedance Z = rho0 c; right-running p' = Z u' [FM1 pp.284-285]; Delta u = +- Delta p/(rho a) [FM3 p.631]
- Acoustic energy E = rho0|u'|^2/2 + p'^2/(2 rho0 c^2); d_t E + div(p' u') = 0 [FM1 p.287; FM6 p.150]
- Air 343 m/s (20 C), water 1480 m/s [FM1 p.295]; c = 340.9 m/s quoted at sea level [FM3 p.162] (!)
- Linearized steady potential: (1 - M^2) phi_xx + phi_yy = 0 [FM1 p.297]; Mach angle sin mu = 1/M [FM1 p.297; FM3 p.270]
- Kovasznay modes (linear, rest state): vortical decays exp(-nu k^2 t); entropy exp(-alpha k^2 t); acoustic Omega = +- i c k - (1/2)[4nu/3 + (gamma - 1)alpha] k^2 [FM5 p.745; FM6 pp.85-89]
- Lighthill: (d_t^2 - a0^2 lap) rho' = d_i d_j T_ij, T_ij = rho u_i u_j + (p - a0^2 rho) delta_ij - tau_ij; Proudman W ~ U^8/(a0^5 L) [FM5 pp.757-767]

## 6. Compressible flow: 1D, isentropic, shocks (gamma = const)

- T ds = dh - v dp; s2 - s1 = c_p ln(T2/T1) - R ln(p2/p1) [FM3 pp.38-41]
- Isentropic: p2/p1 = (rho2/rho1)^gamma = (T2/T1)^(gamma/(gamma-1)) [FM3 p.46]
- c_p - c_v = R; c_p = gamma R/(gamma - 1); air R = 287 J/(kg K), gamma = 1.4 [FM3 pp.26-32]
- T0/T = 1 + (gamma-1)M^2/2; p0/p = (T0/T)^(gamma/(gamma-1)); rho0/rho = (T0/T)^(1/(gamma-1)) [FM3 pp.175-177]
- Sonic (air): T*/T0 = 0.833, p*/p0 = 0.528, rho*/rho0 = 0.634 [FM3 p.179]; M*^2 = (gamma+1)M^2/[2 + (gamma-1)M^2] [FM3 p.181]
- 1D jump: rho1 u1 = rho2 u2; p1 + rho1 u1^2 = p2 + rho2 u2^2; h1 + u1^2/2 + q = h2 + u2^2/2 [FM3 p.151]
- Normal shock: u1 u2 = a*^2 (Prandtl) [FM3 p.190]
  - M2^2 = [1 + (gamma-1)M1^2/2]/[gamma M1^2 - (gamma-1)/2] [FM3 p.192]
  - rho2/rho1 = (gamma+1)M1^2/[2 + (gamma-1)M1^2] (max 6) [FM3 p.194]
  - p2/p1 = 1 + [2 gamma/(gamma+1)](M1^2 - 1) [FM3 p.195]
  - T02 = T01; p02/p01 = exp(-(s2 - s1)/R) [FM3 pp.201-202]
- Hugoniot: e2 - e1 = (p1 + p2)(v1 - v2)/2 [any gas] [FM3 p.207; FM6 p.198]
- Weak shock entropy: Delta s/R ~ [2 gamma/(3(gamma+1)^2)](M1^2 - 1)^3 [FM3 p.866] (p.860 has a sign error (!))
- Rayleigh (heat, const area): q = c_p(T02 - T01); p2/p1 = (1 + gamma M1^2)/(1 + gamma M2^2); drives M -> 1 [FM3 pp.217-230]
- Fanno (friction, adiabatic): 4 f L*/D = (1 - M^2)/(gamma M^2) + [(gamma+1)/(2 gamma)] ln{(gamma+1)M^2/[2 + (gamma-1)M^2]} (f = Fanning) [FM3 p.244]
- Moving shock: Ms = sqrt(1 + [(gamma+1)/(2 gamma)](P - 1)), P = p2/p1 [FM3 p.596]; induced Mach (!) [FM3 p.598]
- Characteristics: C+- dx/dt = u +- a; J+- = u +- 2a/(gamma - 1) constant [FM3 p.643]
- Centered expansion: u = 2(a4 + x/t)/(gamma + 1), a = a4 - (gamma-1)u/2 [FM3 pp.653-659]
- Shock formation time t_s = -2/[(gamma + 1) min u0'] [FM3 p.688]

## 7. Oblique waves, nozzles, potential and transonic

- Mach angle mu = arcsin(1/M) [FM3 p.270]
- theta-beta-M: tan theta = 2 cot beta (M1^2 sin^2 beta - 1)/[M1^2(gamma + cos 2 beta) + 2] [FM3 p.287]; Mn1 = M1 sin beta, M2 = Mn2/sin(beta - theta) [FM3 pp.281-283]
- Prandtl-Meyer: nu(M) = sqrt((gamma+1)/(gamma-1)) arctan sqrt((gamma-1)(M^2-1)/(gamma+1)) - arctan sqrt(M^2 - 1); theta2 - theta1 = nu(M2) - nu(M1); nu_max = 130.45 deg [FM3 pp.395-398]
- Area-velocity: dA/A = (M^2 - 1) du/u [FM3 p.439]
- A/A* = (1/M){[2/(gamma+1)][1 + (gamma-1)M^2/2]}^((gamma+1)/(2(gamma-1))) [FM3 p.450]
- Choked mass flow m_max = p0 A_t sqrt(gamma/(R T0)) [2/(gamma+1)]^((gamma+1)/(2(gamma-1))) [FM3 p.457]
- Shock in nozzle: A*2/A*1 = p01/p02; second throat A_t2/A_t1 = p01/p02 [FM3 pp.463, 480]; exit-pressure parameter K (!) [FM3 p.466]
- Thrust T = m_e V_e - m_i V_inf + (p_e - p_inf) A_e [FM3 p.126]
- Full potential (steady, isentropic, irrotational): (a^2 - Phi_x^2)Phi_xx + ... - 2 Phi_x Phi_y Phi_xy - ... = 0, a^2 = a0^2 - (gamma-1)|grad Phi|^2/2 [FM3 pp.718-719]
- Prandtl-Glauert Cp = Cp0/sqrt(1 - M^2); supersonic Cp = 2 theta/sqrt(M^2 - 1) [FM3 p.837]
- Critical Cp: Cp,cr = [2/(gamma M^2)]{[(1 + (gamma-1)M^2/2)/((gamma+1)/2)]^(gamma/(gamma-1)) - 1} [FM3 p.843]
- TSP: (1 - M^2) phi_xx + phi_yy + phi_zz = [(gamma+1)M^2/V_inf] phi_x phi_xx; K = (1 - M^2)/tau^(2/3) [FM3 pp.873-879]
- Taylor-Maccoll for cones at zero incidence [FM3 p.737]

## 8. Boundary layers and viscous similarity

- Similarity parameters: gamma, M_inf, Re_inf, Pr_inf; p_inf/(rho V^2) = 1/(gamma M^2) [FM4 pp.86-93]
- delta*: int (1 - rho u/(rho_e u_e)) dy; theta: int (rho u/(rho_e u_e))(1 - u/u_e) dy [FM4 pp.120, 126]
- BL equations: d(rho u)/dx + d(rho v)/dy = 0; rho u u_x + rho v u_y = -dp_e/dx + d_y(mu u_y); dp/dy = 0; rho u h_x + rho v h_y = d_y(k T_y) + u dp_e/dx + mu u_y^2 [requires 1/Re = O((delta/c)^2)] [FM4 pp.136-142]
- Blasius: 2f''' + f f'' = 0, f(0) = f'(0) = 0, f'(inf) = 1, f''(0) = 0.332; eta = y sqrt(V/(nu x)) [FM4 pp.160-169]
- Laminar plate: c_f = 0.664/sqrt(Re_x); C_f = 1.328/sqrt(Re_c); delta = 5.0x/sqrt(Re_x); delta* = 1.72x/sqrt(Re_x); theta = 0.664x/sqrt(Re_x) [FM4 pp.171-174]
- Turbulent plate: delta = 0.37x/Re_x^(1/5); C_f = 0.074/Re_c^(1/5) [FM4 pp.246-248]
- Separation: tau_w = 0 [FM4 p.13]; Re_cr ~ 5e5 [FM4 p.23]
- Recovery: T_aw = T_e + r(T0 - T_e), r = sqrt(Pr) lam., Pr^(1/3) turb. [FM4 pp.192, 201, 253]; Reynolds analogy C_H/c_f = Pr^(-2/3)/2 [FM4 p.192]
- Reference temperature: T*/T_e = 1 + 0.032 M_e^2 + 0.58(T_w/T_e - 1) [FM4 p.196]; Meador-Smart lam. T*/T_e = 0.45 + 0.55 T_w/T_e + 0.16 r (gamma-1)M_e^2/2 [FM4 p.203]
- Stagnation heating: q_w = 0.57 Pr^-0.6 (rho_e mu_e)^(1/2) (du_e/dx)^(1/2)(h_aw - h_w) (cylinder); sphere 0.763 Pr^-0.6 (the slide prints Pr^-0.65; Anderson's correlation uses -0.6 for both cylinder and sphere, so use -0.6 and mention the discrepancy, ~80%) [FM4 pp.211-213]; (du_e/dx)_s = (1/R) sqrt(2(p_e - p_inf)/rho_e) -> q_w ~ R^(-1/2) [FM4 pp.217-219]
- Mixing length: mu_T = rho l^2 |du/dy| [FM4 p.48]; Baldwin-Lomax inner mu_T = rho l^2 |omega|, l = kappa y[1 - exp(-y+/A+)]; outer rho K C_cp F_wake F_Kleb; kappa = 0.4, A+ = 26, C_cp = 1.6, C_Kleb = 0.3, C_wk = 0.25, K = 0.0168; Pr_T = 1 [FM4 pp.263-267]

## 9. Incompressible turbulence

- Reynolds decomposition: <fg> = <f><g> + <f'g'> [FM5 p.41]
- Skewness s = b3/b2^(3/2), flatness delta = b4/b2^2; Gaussian 0, 3; s^2 <= delta, delta >= 1 + s^2 [FM5 pp.78-84]
- Isotropic: B_ij = B_NN delta_ij + (B_LL - B_NN) n_i n_j; solenoidal B_NN = B_LL + (r/2) B_LL' [FM5 pp.220, 239]
- E(k) = 4 pi k^2 F(k); K = int E dk = <u_i u_i>/2 [FM5 pp.176, 390]
- KH: d_t F = (1/r^4) d_r[r^4(H + 2 nu F')], F = B_LL, H = <u_L^2 u_L'> [FM5 p.383] (factor-2 variant on pp.440-461 (!))
- Lin: d_t E = T - 2 nu k^2 E; int T dk = 0; eps = 2 nu int k^2 E dk = nu<omega^2> [FM5 pp.395-398]
- eps = 15 nu <(du1/dx1)^2> (isotropic) [FM5 p.384]; = 15 nu u'^2/lambda^2 with lambda^2 = u'^2/<(du1/dx1)^2> [FM5 p.441] (three lambda conventions (!))
- Enstrophy: (1/2) dW/dt = <omega_i S_ij omega_j> - nu<|grad omega|^2> [FM5 p.446]
- Betchov: |s| <= (2/sqrt 21) sqrt(delta) ~ 0.436 sqrt(delta) [FM5 p.263]
- Kolmogorov: eta = (nu^3/eps)^(1/4), v_eta = (nu eps)^(1/4), tau_eta = (nu/eps)^(1/2) [FM5 p.566]; L/eta ~ Re_L^(3/4), lambda/eta = 15^(1/4) Re_lambda^(1/2) with lambda = lambda_T (eps = 15 nu u'^2/lambda^2) [FM6 p.186]; FM5 uses the book convention lambda = sqrt(2) lambda_T and writes lambda/eta = 30^(1/4) Re_lambda^(1/2) [FM5 pp.580-581]
- E(k) = C_K eps^(2/3) k^(-5/3), C_K ~ 1.6 [FM5 p.569; FM6 p.189]; E1 = (18/55) C_K eps^(2/3) k1^(-5/3) [FM5 p.571]
- D_LL = C (eps r)^(2/3), C ~ 1.32 C_K; D_NN = (4/3) D_LL [FM5 pp.822, 829]; viscous range D_LL = eps r^2/(15 nu) [FM5 p.820]
- 4/5 law: D_LLL - 6 nu D_LL' = -(4/5) eps r [exact, quasi-steady, isotropic] [FM5 p.907]; 4/3 law <du_L|du|^2> = -(4/3) eps r [FM5 p.1117]
- Yaglom: <du_L (d theta)^2> = -(4/3) N r, N = kappa<|grad theta|^2> [FM5 p.916]
- Scalar: E_theta = B_theta N eps^(-1/3) k^(-5/3); Batchelor E_theta ~ k^-1 (Pr >> 1), eta_B = eta Pr^(-1/2); k^(-17/3) (Pr << 1) [FM5 pp.894, 937-945]
- Loitsyanskii A = int r^4 B_LL dr, E ~ A k^4/(3 pi) [FM5 pp.458-459]; final period K ~ t^(-5/2); Kolmogorov decay: energy u'^2 ~ (t - t0)^(-10/7), l ~ (t - t0)^(2/7) (the slide writes U for the energy v^2) [FM5 pp.480, 545]
- Dispersion: Taylor <X^2> ~ u'^2 t^2 (short), 2 u'^2 T_L t (long) [FM5 p.953]; Richardson <l^2> = g eps t^3, K = (1/2) g^(1/3) eps^(1/3) l^(4/3) [FM5 pp.972, 983]; Lagrangian D_L = C0 eps tau [FM5 p.1121]
- Refined similarity: S_p ~ r^(zeta_p), zeta_p = p/3 + tau(p/3); lognormal zeta_p = p/3 - mu p(p - 3)/18 [FM5 pp.1019-1069]
- Dissipation anomaly C_eps = eps L/U^3 -> const; fit C_eps = A[1 + sqrt(1 + (R_cr/R_lambda)^2)], A ~ 0.2, R_cr ~ 92 [FM6 pp.183-184]

## 10. Compressible turbulence

- dK/dt = P - D + F; dE/dt = -P + D - Lambda; P = <p'theta'> [FM6 pp.64-71]
- D = mu<|omega|^2> + (4/3) mu<theta^2> [const mu, homogeneous; averaged] [FM6 p.67]; spectral D_d = (8/3) mu int k^2 E_d dk [FM6 p.136]
- M_t = <|u'|^2>^(1/2)/<c> = sqrt(3) u_rms/<c> [FM6 p.56]; delta = u_d,rms/u_s,rms; chi = K_d/K ~ delta^2/(1 + delta^2); M_d = M_t delta/sqrt(1 + delta^2) [FM6 pp.58-60]
- Density-weighted: w = sqrt(rho) u, K = <|w|^2>/2 = K_s + K_d [FM6 p.108]
- Isentropic: Dp/Dt = -gamma p theta; D ln rho/Dt = -theta [FM6 pp.23, 40]
- Pressure: lap p_s = rho0(|omega|^2/2 - S:S) (solenoidal part); p_d = p - p_s [FM6 pp.111-113]
- Acoustic equipartition: <p_d^2> = rho0^2 c0^2 <|u_d|^2> (F = 1); p_d,rms/p0 ~ gamma M_d [FM6 pp.152-156]
- Kraichnan equilibrium K_d/K_s = 1/2 (delta = 0.707); RNG K_d/K_s = 1/3 (delta = 0.577) [FM6 pp.175, 179]
- D_d/D_s ~ delta^2 [empirical] [FM6 pp.137-138]
- Shocklet criterion theta' < -3 theta_rms; thickness l_s ~ nu1/(c1(M_n - 1)) [FM6 pp.197, 203]
- Pressure law: F<p'^2>/(p^2 gamma^2 M_d^2) ~ 1 + B^2 F D^-2, D = delta sqrt(1 + delta^2)/M_t, B = A/3, A ~ 0.91 [FM6 pp.252-258]
- Regimes: D = 0.5 (pressure), M_t delta^2 = 0.03 (skewness), delta ~ 1 (dissipation) [FM6 pp.259-263]

## 11. Constants and benchmark numbers (gamma = 1.4 unless stated)

| Quantity | Value | Source |
|---|---|---|
| R air, R_u | 287 J/(kg K), 8314 J/(kmol K) | [FM3 p.26] |
| c_v, c_p air | 718, 1005 J/(kg K) | [FM6 p.34] |
| Pr air | 0.71 | [FM4 p.92] |
| Incompressibility rule | M < 0.3 (~5% density change) | [FM3 pp.11-12] |
| Normal shock M1 = 3 | p2/p1 = 10.33, M2 = 0.475, p02/p01 = 0.328 | [FM3 pp.473-475] |
| Oblique M1 = 3, theta = 20 deg | beta = 37.8 deg, p2/p1 = 3.78, M2 = 1.99 | [FM3 p.291] |
| Strong-shock limits | rho2/rho1 -> 6, M2 -> 0.378 | [FM3 pp.193, 198] |
| Mach angle | M = 2: 30 deg; M = 3: 19.5 deg | [FM3 p.271] |
| A/A* = 6 | M = 0.097 or 3.368 | [FM3 p.454] |
| Blasius | f''(0) = 0.332 | [FM4 p.169] |
| Kolmogorov constant | C_K ~ 1.6 | [FM6 p.189] |
| Derivative skewness | about -0.4 to -0.5 | [FM5 p.623; FM6 p.193] |
| Lognormal mu (historical) | 0.4-0.5 | [FM5 p.1065] |
| Batchelor pressure constant A | 0.91 | [FM6 p.252] |
