# FM5a - Theory of Incompressible Turbulence, part A: statistics, exact equations, decay (reference)

Course: S. Ji, *Fluid Mechanics: A Comprehensive Foundation*, Part Five (1265 slides), https://divelab.github.io/fluid/ (BibTeX `ji2027fluid`). Follows Monin and Yaglom, *Statistical Fluid Mechanics*, Vol. 2; equation labels such as (14.9), (15.16), (22.2) are the book's. The deck's own chapters are 1-18.

**Citation rule.** "(p. N)" = slide N of Part Five; cite as `[FM5 p.N]`. Tags (as defined in `SKILL.md`): untagged = checked against the slide text; [verified] = also re-derived or recomputed; [reconstructed] = garbled or wrong on the slide, standard / consistent form supplied; [slide-given] = quoted as printed, not independently checked.

**Self-test.** Questions with answers for this part are in `self-test.md` (section FM5).

**File split.** Part Five is split in two files. This file (FM5a) covers slides 1-590: averaging, moments, spectra, isotropic tensors, structure functions, KH / Lin / Corrsin equations, local balances, invariants, final period, self-preservation and decay (deck chapters 1-9). `FM5b-turbulence-closures-small-scales.md` covers slides 591-1265 (closures, compressible turbulence, Kolmogorov scales and theory, acceleration / vorticity / pressure, passive scalars, exact 4/5 and 4/3 laws, dispersion, intermittency, unification) and holds the constants table (section 5). Both files cite `[FM5 p.N]`.

**Notation.** u_L, u_N = velocity components parallel / normal to the separation r; B_LL = <u_L u_L'> (= F in chs. 14-15), B_NN; H = B_LL,L = <u_L^2 u_L'>; E(k) shell spectrum with int E dk = K = <u_i u_i>/2; eps = mean dissipation; D_LL = <(du_L)^2>, D_LLL = <(du_L)^3>; S_p = <(du_L)^p>; N or chi = scalar dissipation (three conventions, see S7).

**Use this file for:** averaging and Reynolds conditions; random fields, moments, cumulants, Gaussian fields, ergodicity; spectral representation, Taylor hypothesis; isotropic tensors (second, third, fourth order, three-point), solenoidality, Betchov inequality; structure functions and local isotropy; von Karman-Howarth, Lin, Corrsin equations; Taylor microscale, enstrophy balance; Loitsyanskii and Corrsin invariants; final period of decay; self-preservation and decay laws.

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

## 1. Map of the part (slides 1-590; chapters 10-18 are mapped in FM5b)

| Slide-chapter | Topic | Pages | What it contains / role |
|---|---|---|---|
| Front matter | Purpose, AI-use statement, outline | 1-5 (outline repeats 33-34, 73-74, 150-151, 200-201, 298-299, 357-358, 436-437, 499-500, 591-592, 614-615, 646-647, 714-715, 770-771, 902-903, 947-948, 990-991, 1094-1095) | Navigation only |
| 1 Introduction | Nature of turbulence, Reynolds number, closure problem, Richardson cascade, Kolmogorov 1941, intermittency, Kraichnan/Malkus, Hopf | 6-32 | Roadmap of the whole part; states the "four kinds of conclusion" (p. 32) |
| 2 Averaging; fields as random fields | Reynolds conditions; time/space averages; probability averaging; ergodic hypothesis; the fundamental turbulence problem | 35-72 | Defines what "mean" means (35-44); ensemble/probability averaging (45-59); link to experiment and the statement of the problem (60-72) |
| 3 Moments of fields | Moments/cumulants of variables (75-85) and fields (86-98); Gaussian fields (99-112); stationary processes (113-125); homogeneous fields (126-136); ergodic theorem (137-149) | 75-149 | Statistical toolbox: realizability, cumulants, Gaussian closure target, ergodicity |
| 4 Spectral representation | Stationary processes (152-170); homogeneous fields (171-186); derivatives, div, curl (187-199) | 150-199 | Fourier-Stieltjes representation, Khinchin realizability, Taylor hypothesis (164), wave-vector triads (186) |
| 5 Isotropic random fields | Scalars (202-215); vectors (216-236); solenoidal and potential (237-258); gradient inequalities (259-282); three-point tensors (283-297) | 200-297 | Tensor forms, longitudinal/transverse functions, Betchov and Yaglom inequalities (263-265) |
| 6 Locally homogeneous / isotropic fields | Stationary increments, structure functions (300-318); homogeneous increments (319-334); local isotropy, scalars and vectors (335-356) | 298-356 | Structure-function formalism needed for the Kolmogorov theory |
| 7 Correlation and spectral equations | Grid turbulence idealization (359-369); von Karman-Howarth (370-387); spectral/Lin equation (388-404); pressure correlations (405-421); temperature, Corrsin eq. (422-435) | 357-435 | The exact (unclosed) dynamical equations |
| 8 Simplest consequences | Local balances at r=0 (437-453); Loitsyanskii and Corrsin invariants (454-467); final period of decay (468-483); experiment, anisotropic final period (484-498) | 436-498 | Exact consequences of chapter 7 without closure |
| 9 Self-preservation | Complete (500-515), correlation-based (516-530), spectral (531-545), tests (546-560); then Kolmogorov scales and quasi-equilibrium (561-590) | 499-590 | Similarity hypotheses closing the decay problem; second half introduces eta, five-thirds spectrum |

Dependencies between sections:
- 2 (averaging) -> 3 (moments) -> 4 (spectra) -> 5 (isotropic tensors) -> 7 (dynamical equations). Section 6 (increments, structure functions) feeds 14 and 15 (Kolmogorov theory), because the inertial range lives on increments whose mean may not exist.
- 7 (exact equations) -> 8 (balances and invariants) -> 9 (decay similarity). The same exact equations, in increment form (p. 385), become the 4/5 law in section 15 (p. 907).
- 7 contains the closure problem; sections 9 (similarity), 10 (spectral), 11-12 (cumulant/moment closure), 13 (compressible) are different responses to it.
- 11 uses 5 (isotropic fourth-order tensors) and 7 (pressure Poisson equation, p. 405-421).
- 14 is independent of the decay theory: it uses only eps, nu and local isotropy. 15 supplies the exact constants (4/5, 4/3) that dimensional analysis in 14 cannot. 16 applies the 14-type similarity to Lagrangian pairs. 17 repairs 14 by letting eps fluctuate. 18 re-derives and compares.
- 13 is mostly self-contained but reuses the two-point integral-invariant method (p. 720-728 mirrors p. 458-467).

---

## 2. Core concepts and definitions


Averaging and statistics
- Reynolds conditions (p. 39): linearity, a_bar = a for constants, commutation with d/dx_i and d/dt, and the product rule (f g_bar)_bar = f_bar g_bar when one factor is already a mean. Consequences: idempotence, f'_bar = 0, (f h')_bar = 0 (p. 40), (fg)_bar = f_bar g_bar + (f'g')_bar (p. 41).
- A finite-window time or space average does NOT satisfy the product rule (p. 43): for f = cos(wt), f_T = A cos(wt), A = sin(wT/2)/(wT/2); (f_T)_T = A^2 cos(wt) != f_T. The definition of the mean is part of the formulation (p. 36).
- Probability (ensemble) averaging is exactly a Reynolds operator (p. 59). The practical question is whether time or space averages in one realization estimate it: ergodicity (p. 62, 138-149). Stationarity alone does not imply ergodicity (p. 63); homogeneity alone does not either (p. 136).
- The fundamental turbulence problem (p. 15, 71): the probability distribution of the initial velocity field is given; find the distribution at later times. Reduced descriptions (moments) are needed (p. 72) and they do not close (p. 17).
- Moment of order K, type N (p. 87): K = number of factors, N = number of distinct points. Space moment: common time; time moment: common point (p. 90).
- Central moments b_k, skewness s = b3/b2^(3/2), flatness delta = b4/b2^2, excess delta - 3 (p. 78-80). Cumulants S1 = B1, S2 = b2, S3 = b3, S4 = b4 - 3 b2^2 (p. 81). Joint fourth cumulant S_abcd = <abcd> - <ab><cd> - <ac><bd> - <ad><bc> (p. 82, 97). Cumulants vanish when argument groups separate; ordinary central moments need not (p. 96-98).
- Gaussian field: all finite-point distributions normal; fully specified by mean and covariance; all cumulants above 2 vanish (p. 100-112). A normal one-point histogram does not imply Gaussian increments, gradients or multi-point statistics (p. 100, 623-627).
- Realizability: any candidate moment set must come from a nonnegative measure: positive semidefiniteness of correlation matrices (p. 91-93), inequalities such as B3^2 <= B2 B4 (p. 84).


Spectral representation
- Stationary process: u(t) = int e^{iwt} dZ(w), orthogonal increments, <|dZ|^2> = F dw (p. 156-158). Correlation and spectrum are Fourier pairs (p. 159). Khinchin: realizable iff spectrum nonnegative (p. 160).
- Homogeneous field: u(x) = int e^{ik.x} dZ(k) (p. 172); B(r) = int e^{ik.r} F(k) d^3k, F = (2 pi)^(-3) int e^{-ik.r} B d^3r (p. 174). Orthogonality is second-order only (p. 173).
- Wave-vector triads p + k + q = 0 are the support of third-order spectra and the origin of nonlinear transfer (p. 186).
- Mean-square derivatives exist iff spectral moments converge (p. 165, 191). High wave numbers dominate gradients (p. 191, 624).


Isotropy
- Isotropic solenoidal velocity: B_ij = B_NN delta_ij + (B_LL - B_NN) n_i n_j, with B_NN = B_LL + (r/2) B_LL' (p. 220, 239). Spectral tensor F_ij = F(k)(delta_ij - m_i m_j), E = 4 pi k^2 F (p. 390).
- Local homogeneity and local isotropy are statements about increments (p. 320, 336, 343, 788-789): the field may be non-stationary and inhomogeneous; only increments over small separations are statistically homogeneous and isotropic. Relative velocity is Galilean invariant (p. 786-787).
- Potential field: curl-free, B_LL = B_NN + r B_NN' (p. 240); solenoidal and potential parts have vanishing cross statistics under isotropy (p. 348).


---

## 3. Key equations sheet (verified)

Each line: equation (p. N) [assumptions]. Unless stated, the setting is homogeneous isotropic incompressible turbulence with zero mean flow, unforced.

### 3.1 Averaging, moments, cumulants (pp. 39-112)
1. (fg)_bar = f_bar g_bar + (f'g')_bar; (u_i u_j)_bar = U_i U_j + (u_i'u_j')_bar (p. 41). [Reynolds operator: ensemble average, not a finite window.]
2. Finite-window failure: f = cos wt, f_T = A cos wt, A = sin(wT/2)/(wT/2); (f_T)_T = A^2 cos wt (p. 43). [verified]
3. Central moments: b3 = B3 - 3 B1 B2 + 2 B1^3; b4 = B4 - 4 B1 B3 + 6 B1^2 B2 - 3 B1^4 (p. 78). Cumulants S4 = b4 - 3 b2^2, S5 = b5 - 10 b2 b3 (p. 81).
4. Moment inequalities (p. 84): B3^2 <= B2 B4; applied to the centered variable b3^2 <= b2 b4; dividing by b2^3 gives s^2 <= delta, i.e. |s| <= sqrt(delta) [reconstructed: the sqrt sign is lost in extraction, see `source-issues.md`]. Stronger: b3^2 <= b2 (b4 - b2^2), i.e. delta >= 1 + s^2 (p. 84). Jensen: delta >= 1 (p. 260).
5. Gaussian: s = 0, delta = 3; <X1X2X3X4> = C12 C34 + C13 C24 + C14 C23 (p. 80, 618). Gaussian one-point: <u_i^4> = 3 sigma^4, <u_i^2 u_j^2> = sigma^4 (i != j), <|u|^4> = 15 sigma^4 (p. 622).
6. Correlation bound |B_uu(M1,M2)| <= sqrt(B_uu(M1,M1) B_uu(M2,M2)) (p. 92); cross-correlation analog (p. 93).
7. Ergodic accuracy: the time-average variance is controlled by the integral time scale T_int (p. 142-143); for T >> T_int, var ~ 2 sigma^2 T_int / T. [Textbook form; slide gives it qualitatively.]

### 3.2 Spectral representations (pp. 152-199)
8. B(tau) = int_0^inf E(w) cos(w tau) dw; E(w) = (2/pi) int_0^inf B cos(w tau) dtau; B(0) = int E dw (p. 159). Exponential B = C e^{-a|tau|}, E = 2Ca/[pi(a^2 + w^2)]; Gaussian B = C e^{-a tau^2}, E = C e^{-w^2/4a}/sqrt(pi a); triangular B = C max(1 - a|tau|, 0), E = 4 C a sin^2(w/2a)/(pi w^2) (p. 161-162). [verified; all three integrate to C]
9. Mean-square derivative: spectrum w^2 E; <udot^2> = -B''(0) = int w^2 E dw (p. 165-166). Power tail E ~ w^-p has finite 2n-th moment iff p > 2n + 1 (p. 166).
10. Taylor frozen hypothesis: u(x,t) ~ u(x - Ut, 0); omega ~ U k1; E_t(w) ~ E_x(w/U)/U (p. 164, 841-848). [needs u_rms/U << 1, slow evolution, p. 845]
11. 3D scalar transform: F(k) = (2 pi)^(-3) int e^{-ik.r} B d^3r; isotropic: F(k) = (2 pi^2 k)^(-1) int_0^inf r B(r) sin(kr) dr (p. 206); E(k) = 4 pi k^2 F (p. 176); small-k expansion F = sum f_2n k^2n with f_2n = (-1)^n/(2 pi^2 (2n+1)!) int r^(2n+2) B dr, f_0 = (2 pi^2)^(-1) int r^2 B dr, f_2 = -(12 pi^2)^(-1) int r^4 B dr (p. 211). [verified]
12. M_p = int k^p E dk; B(r) = M0 - M2 r^2/6 + M4 r^4/120 - ... ; B''(0) = -M2/3; <|grad u|^2> = M2 (p. 212).
13. Integral scale L = B(0)^(-1) int_0^inf B dr = (pi/2) M_{-1}/M_0 (p. 213). Examples: exponential L = 1/a; Gaussian B = C e^{-a r^2}: L = sqrt(pi)/(2 sqrt a), "lambda" = 1/(2 sqrt a), L/lambda = sqrt(pi) (p. 215). Gaussian B = sigma^2 e^{-r^2/2L^2} has F = sigma^2 L^3 e^{-L^2k^2/2}/(2 pi)^(3/2) and radial peak k = sqrt(2)/L (p. 177). [verified]
14. Exponential 3D: F(k) = C a/[pi^2 (a^2 + k^2)^2], E ~ k^-2 at large k, infinite gradient variance (p. 206). Bessel family B = C (ar)^nu K_nu(ar): F = 2^(nu-1) C Gamma(nu + 3/2) a^(2 nu)/[pi^(3/2)(a^2 + k^2)^(nu + 3/2)], derivative of order m exists iff m < nu (p. 207).

### 3.3 Isotropic tensors (pp. 217-297)
15. B_ij = B_NN delta_ij + (B_LL - B_NN) n_i n_j, trace B_ii = B_LL + 2 B_NN (p. 220). F_ij = F_LL m_i m_j + F_NN (delta_ij - m_i m_j) (p. 221).
16. Solenoidal: B_NN = B_LL + (r/2) B_LL'; B_LL = (2/r^2) int_0^r x B_NN dx; F_LL = 0 (p. 239). Potential: B_LL = B_NN + r B_NN'; F_NN = 0 (p. 240).
17. Solenoidal line spectra: E1(q) = int_q^inf (1 - q^2/k^2) E(k)/k dk; E2 = (1/2) int_q^inf (1 + q^2/k^2) E/k dk; E2 = (E1 - q E1')/2; E = (q^2 E1'' - q E1')/2 (pp. 355, 826-827). E1 ~ q^-5/3 gives E2/E1 = 4/3 (p. 355).
18. Third-order solenoidal tensor: B_ij,l = [(A - rA')/2] n_i n_j n_l + [(2A + rA')/4](delta_il n_j + delta_jl n_i) - (A/2) delta_ij n_l, A = B_LL,L; i.e. (a, b, c) = (H/2 - rH'/2, H/2 + rH'/4, -H/2) (p. 275-276). [verified by direct divergence calculation]
19. Gradient inequalities, a = d u1/dx1 (p. 260-265): |s| <= sqrt(delta) (Cauchy-Schwarz); |s| <= sqrt(delta/3) from a1 + a2 + a3 = 0, 3 I3^2 <= I2 I4 (p. 261); Betchov: <a^2> = 2<I2>/15, <a^3> = 8<I3>/105, <a^4> = 8<I4>/105 with I_m = tr S^m, giving |s| <= (2/sqrt 21) sqrt(delta) ~ 0.436 sqrt(delta) (p. 263). Mixed: |s_theta| <= sqrt(2 delta_theta/3) (p. 264), improved by Yaglom to |s_theta| <= (2/3) sqrt(delta_theta) (p. 265). All [verified]; they are nested, not contradictory.
20. Structure function in terms of correlation: D(tau) = 2[B(0) - B(tau)] (p. 306); isotropic: D_LL = 2[B_LL(0) - B_LL(r)]. Power law D = A|tau|^gamma, 0 < gamma < 2, has spectrum E = C w^(-1-gamma), C = A Gamma(1+gamma) sin(pi gamma/2)/pi (p. 313). [verified]
21. Locally isotropic third-order increment tensor: D_ijk = (S - 3H) n_i n_j n_k + H (n_i delta_jk + n_j delta_ik + n_k delta_ij), S = D_LLL, H = D_LNN (p. 345); solenoidal: H = (S + rS')/6; <du_L |du|^2> = (4S + rS')/3 (p. 349). S = a r gives 5ar/3.
22. Solenoidal increments: D_NN = D_LL + (r/2) D_LL' (p. 347, 817); D_LL ~ r^gamma gives D_NN/D_LL = 1 + gamma/2 (4/3 for gamma = 2/3, 2 for gamma = 2).
22a. Additional isotropic-tensor results (pp. 255-297) [slide-given; algebra spot-checked]:
   - Cross-correlations (pp. 255-258): two jointly isotropic fields have the same two-function cross-tensor form, but cross-spectral coefficients may be negative. Solenoidal x potential pair: B^uv_jl = 0 at every r. A scalar jointly isotropic with a solenoidal velocity has B_Ltheta' + 2 B_Ltheta/r = 0, so B_Ltheta = C r^(-2) and boundedness forces C = 0: a scalar can correlate only with the potential part (higher-order scalar-velocity moments are not excluded).
   - Third-order two-point tensor (pp. 266-268): B_ij,l = <u_i u_j u_l'> = (A - C - 2D) n_i n_j n_l + D(delta_il n_j + delta_jl n_i) + C delta_ij n_l with A = B_LL,L, C = B_NN,L, D = B_LN,N (valid also for compressible isotropic fields, before solenoidality is used); all odd in r; A(r) = r^3 <a^3>/6 + O(r^5), a = du1/dx1 (p. 268).
   - Third-order spectrum (p. 269): F_ij,l = -i{(A_k - C_k - 2D_k) m_i m_j m_l + D_k(delta_il m_j + delta_jl m_i) + C_k delta_ij m_l}; third-order spectra are signed.
   - Fourth-order tensor B_ij,kl = <u_i u_j u_k' u_l'> (pp. 271-272): five isotropic structures c1...c5; components B_LL,LL = c1 + 2c2 + 4c3 + 2c4 + c5, B_LL,NN = c2 + c5, B_LN,LN = c3 + c4, B_NN,NN = 2c4 + c5, B_NN,MM = c5, B_NM,NM = c4, hence the exact (isotropy-only, not Gaussian) identity B_NN,NN = 2 B_NM,NM + B_NN,MM (p. 272).
   - Scalar contraction (p. 279): K(r) = d_rj B_ij,i = (r/2) A'' + (7/2) A' + 4A/r; Gamma(k) = i k_j F_ij,i = -2k F3, T(k) = 4 pi k^2 Gamma = -8 pi k^3 F3; K(r) = int T(k) j0(kr) dk; A(r) = 2 int T(k) j2(kr)/(k^2 r) dk.
   - Spectral moments (p. 280): F3 ~ -(k^3/(120 pi^2)) int A r^5 dr at small k; matching A = r^3<a^3>/6 gives int F3 k^3 dk = 0 and int F3 k^5 dk = 35<a^3>/(16 pi), i.e. int T dk = 0 and int k^2 T dk = -(35/2)<a^3> (consistent with the factor-1 enstrophy production of `source-issues.md` FM5 S2: <a^3> < 0 gives int k^2 T dk > 0; the sign convention of F3 differs between pp. 269/277 and pp. 278/394, see FM5 S5, so quote T and A rather than F3).
   - Mixed scalar moments (p. 281): for H(r) = <u1 theta theta'>, H'(0) = -<a theta^2>/2 = 0.
   - Three-point third-order spectrum (pp. 290-296): 14 reflection-invariant terms (8 cubic, 6 vector-delta) reduce, after transverse projection of each index, to four coefficients (Phi, Phi1, Phi2, Psi), and permutation symmetry leaves two scalar functions Phi(a, b, c), Psi(a, b, c) of the triad sides (p. 295); the energy-transfer contraction Gamma(k, k', mu) = i k_i F_ijj is antisymmetric in (k, k') and integrates to the two-point Gamma(k) = -2k F3(k) (p. 296).

### 3.4 Exact dynamical equations (pp. 371-435)
23. Two-point equation (homogeneous): d_t B_ij = d_rk (B_ik,j - B_i,jk) + rho^-1 (d_ri B_pj - d_rj B_ip) + 2 nu Lap_r B_ij (p. 391). Under isotropy the pressure terms vanish (p. 380): d_t B_ij = d_rk (B_ik,j + B_jk,i) + 2 nu Lap B_ij.
24. von Karman-Howarth (p. 383, eq. (14.9)): d_t F = (1/r^4) d_r [ r^4 (H + 2 nu d_r F) ] = H' + 4H/r + 2 nu (F'' + 4F'/r), with F = B_LL, H = B_LL,L = <u_L^2(x) u_L(x+r)>. Used with this normalization also at p. 907. [verified; see `source-issues.md` (FM5 S2) for the factor-2 convention on pp. 440, 460, 510]
25. Small-r limit: F = q + F2 r^2/2 + ..., H = O(r^3), dq/dt = 10 nu F''(0); F''(0) = -<(du1/dx1)^2>; K = 3q/2, dK/dt = -eps, eps = 15 nu <(du1/dx1)^2> (p. 384). [verified]
26. Increment form (p. 385): D_LL = 2(q - F), D_LLL = 6H; d_t D_LL = -(4/3) eps - (1/(3 r^4)) d_r (r^4 D_LLL) + (2 nu/r^4) d_r (r^4 d_r D_LL). Exact for decaying homogeneous isotropic flow. [verified]
27. Spectral two-point equation: d_t F_ij = Gamma_ij + Pi_ij - 2 nu k^2 F_ij, Gamma_ij = i k_l [F_il,j(k) - F_jl,i(-k)] (p. 392); Pi_ii = 0 (p. 393).
28. Lin equation (p. 395, eq. (14.15)): d_t E = T - 2 nu k^2 E, T = 4 pi k^2 Gamma = -8 pi k^3 F3, with F_ij,l = i F3 (n_i P_jl + n_j P_il) (p. 394; the sign convention changes on p. 277, see `source-issues.md` S5). int_0^inf T dk = 0 (p. 397); dK/dt = -eps, eps = 2 nu int k^2 E dk = 2 nu <S_ij S_ij> = nu <omega^2> (p. 398).
29. Flux: P(kappa) = -int_0^kappa T dk = int_kappa^inf T dk; T = -dP/dkappa (p. 400); with W = flux: d_t E_< = -W - eps_<, d_t E_> = W - eps_> (p. 595).
30. Viscous-only mode: E(k,t) = E(k,0) exp(-2 nu k^2 t); e-folding time (2 nu k^2)^-1 (p. 396).
31. Passive scalar (Corrsin) (p. 426, 448): d_t B_theta = 2 (1/r^2) d_r [ r^2 (M_L + chi d_r B) ] = 2 (M' + 2M/r) + 2 chi (B'' + 2B'/r), M = B_L theta,theta. Variance: dQ/dt = 6 chi B2 = -2 chi <|grad theta|^2> (p. 448) with chi the diffusivity here.
32. Pressure (isotropic, p. 405-421): Poisson eq. Lap p = -rho d_i u_j d_j u_i; pressure-velocity cross correlations vanish in isotropy (p. 380). Under the zero-fourth-cumulant closure: <p'(x)|u(x+r)|^2> = P3, P3 = -rho int_r^inf y [b'(y)]^2 dy (p. 635); C_p(r) = 2 rho^2 int_r^inf (y - r^2/y)[b'(y)]^2 dy (Batchelor, p. 638); <p^2> = 2 rho^2 int_0^inf y b'^2 dy; <|grad p|^2> = 12 rho^2 int_0^inf b'^2/y dy (p. 639); b = B_LL. C_L/rho = 7H/(15 r^3) + 4r^2 I_-1/5 - I_1/3, C_N/rho = -7H/(30 r^3) - 2 r^2 I_-1/5 - I_1/3 with H(r) = int_0^r y^4 b'^2 dy and I_a = int_r^inf y^a b'^2 dy (p. 636). [verified: C_L + 2 C_N = -I_1]

### 3.5 Local and integral balances (pp. 437-483)
33. Taylor microscale lambda (p. 441): f(r) = F/q = 1 - r^2/(2 lambda^2); lambda^2 = -q/F2 = q/<(du1/dx1)^2>; transverse g = 1 - r^2/lambda^2; <(du1/dx1)^2> = q/lambda^2, <(du2/dx1)^2> = 2q/lambda^2 (p. 442); eps = 15 nu q/lambda^2 = 2 nu <S_ij S_ij> = nu <omega^2> (p. 441, 444). Zero of the longitudinal parabola: r = sqrt(2) lambda; transverse: r = lambda (p. 442). Decay q = C (t - t0)^-n gives lambda^2 = 10 nu (t - t0)/n (p. 443).
34. Enstrophy balance (exact, any homogeneous incompressible flow): (1/2) dW/dt = <omega_i S_ij omega_j> - nu <|grad omega|^2>, W = <|omega|^2> (p. 446, 686). Isotropic closed forms in terms of F-expansion coefficients: W = -15 F2, F4 = <(d^2 u1/dx1^2)^2>, H3 = <(du1/dx1)^3> (p. 445). Corrected result [reconstructed, see `source-issues.md` FM5 S2]: dW/dt = -35 H3 - 70 nu F4, i.e. <omega S omega> = -(35/2) H3, <|grad omega|^2> = 35 F4 (the latter agrees with p. 447). The slides (pp. 445, 447, 688) print -70 H3 and -35 H3 respectively.
35. Temperature balances (p. 448-451): lambda_theta^2 = -2Q/B2, B/Q = 1 - r^2/lambda_theta^2, dQ/dt = -12 chi Q/lambda_theta^2; (1/2) dG_theta/dt = -5 M3 - 5 chi B4 = -<b S b> - chi <|grad b|^2>, b = grad theta, G_theta = <|grad theta|^2> = -3 B2; <b S b> = 5 M3, <|grad b|^2> = 5 B4 (p. 451).
36. Spectral moments (p. 452): dK/dt = -2 nu int k^2 E dk; dW/dt = 2 int k^2 T dk - 4 nu int k^4 E dk; dG_theta/dt = int k^2 T_theta dk - 2 chi int k^4 E_theta dk. Zeroth moments are conserved by T; second moments are not.
37. Loitsyanskii integral A = int_0^inf r^4 B_LL dr (p. 458, eq. (15.16)): near k = 0, F(k) = A k^2/(12 pi^2), E(k) = A k^4/(3 pi) (p. 459) [verified]. Spectral conservation: f2_dot = 0 (p. 457). Finite-radius balance: d/dt int_0^R r^4 B dr = 2 R^4 H(R) + 2 nu R^4 B'(R) in the slides' normalization (p. 460); dA/dt = 2 lim R^4 H(R) (p. 461). With the correct normalization H = <u_L^2 u_L'> the factor 2 should be 1 (`source-issues.md` FM5 S2). If H ~ c(t) r^-4, A can stay finite but vary (p. 461). Dimension [A] = L^7 T^-2.
38. Corrsin integral K = int_0^inf r^2 B_theta dr; F_theta(0) = K/(2 pi^2); shell spectrum leading coefficient 2K/pi k^2 (p. 462); dK/dt = 2 lim R^2 M(R) (p. 464); <Q_V^2>/V -> int C d^3r = 4 pi K (p. 465).
39. Final period (Re_L << 1, Pe << 1; p. 469-483): d_t B_LL = 2 nu (B'' + 4B'/r), d_t B_theta = 2 chi (B'' + 2B'/r) (p. 471). Spectral: F(k,t) = F(k,t0) e^{-2 nu k^2 tau}. Radial heat equations in 5 (velocity) and 3 (scalar) dimensions, kernel G_d = (8 pi D tau)^(-d/2) e^{-r^2/(8 D tau)} (p. 475). Results (all [verified] numerically):
   - Scalar: B_theta ~ K/[4 sqrt(2 pi) (chi tau)^(3/2)] e^{-r^2/(8 chi tau)}, <theta^2> ~ tau^(-3/2) (p. 477); if K = 0, tau^(-5/2) with K1 < 0 (p. 478).
   - Velocity: B_LL ~ A/[48 sqrt(2 pi) (nu tau)^(5/2)] e^{-r^2/(8 nu tau)}, u^2 ~ tau^(-5/2), K = 3u^2/2 (p. 480). Energy for E ~ C k^m: K(t) ~ C Gamma((m+1)/2)/[2 (2 nu tau)^((m+1)/2)]; m = 4 gives tau^(-5/2); m = 2 gives tau^(-3/2) (p. 482). Re_L ~ tau^((1-n)/2) so Re_L ~ tau^(-3/4) for n = 5/2 (p. 483).
   - Longitudinal correlation profile e^{-z} L_s^{3/2}(z)/L_s^{3/2}(0), z = r^2/(8 nu tau) (p. 481).

### 3.6 Self-preservation (pp. 503-545)
40. Complete self-preservation (p. 503): B_LL = v^2(t) f(xi), B_LL,L = v^3(t) h(xi), xi = r/l(t). Final period: f'' + 4f'/xi + C f + (l l_dot/2 nu) xi f' = 0 (p. 507), C = -5 f''(0) (p. 506; C = 5 if l = lambda); with c1 = l l_dot/(2 nu): l^2 = 4 nu c1 (t - t0), v^2 = D (t - t0)^(-alpha), alpha = C/(2 c1) (p. 508). Loitsyanskii invariance v^2 l^5 = const requires alpha = 5/2, i.e. C = 5 c1, Gaussian f = exp(-c1 xi^2/2), B_LL = D (t - t0)^(-5/2) exp[-r^2/(8 nu (t - t0))] (p. 508-509). General alpha: f = 1F1(alpha; 5/2; -c1 xi^2/2) (p. 509). [verified]
41. Generic complete self-preservation with nonlinear transfer (p. 510-513): f'' + 4f'/xi + C f + a xi f' + b (h' + 4h/xi) = 0, a = l l_dot/(2 nu), b = v l/nu (slides use the factor-2 convention); a, b constant implies l^2 = 4 nu c1 (t - t0), Re_l = v l/nu = const, v^2 ~ (t - t0)^(-1), C = 2 c1 (p. 511). Then A = I_f v^2 l^5 ~ (t - t0)^(3/2), not constant (p. 513): conflict with a conserved nonzero Loitsyanskii integral. Therefore complete self-preservation either fails or requires A = 0 / exceptional solutions (p. 514, Sedov).
42. Spectral form (p. 531-545): E = v^2 l phi(xi, t) with xi = k l; U_dot = -2 nu C v^2/l^2, C = (2/3) int xi^2 phi dxi, eps = 3 nu C v^2/l^2, lambda^2 = 5 l^2/C (p. 534); spectral similarity equation (16.27) (p. 535); final viscous decay phi = D xi^alpha exp(-beta xi^2), alpha = C/c1 - 1, beta = 1/(2 c1), U ~ tau^(-(alpha+1)/2) (p. 537); alpha = 4 gives tau^(-5/2). Generic nonlinear: U ~ tau^-1, l ~ tau^(1/2), A ~ tau^(3/2), b psi ~ (5 c1 - C) a xi^4 = 3 c1 a xi^4 at small xi (p. 538).
43. Outer similarity at high Re (viscosity dropped from the energy range, p. 544-545): psi = 2 c2 phi + 2 c1 (phi + xi phi'), c1 = l_dot/(2v), c2 = l v_dot/v^2; l ~ tau^(2c1/(2c1 - c2)), v ~ tau^(c2/(2c1 - c2)). With v^2 l^5 = const: c2 = -5 c1, U ~ (t - t0)^(-10/7) (U = energy, v^2; rms velocity v ~ (t - t0)^(-5/7)), l ~ (t - t0)^(2/7) (Kolmogorov decay law). [verified]
44. Kolmogorov scales (p. 566): eta = (nu^3/eps)^(1/4), v_eta = (nu eps)^(1/4), tau_eta = (nu/eps)^(1/2); v_eta eta = nu; v_eta^3/eta = eps; E = v_eta^2 eta phi(k eta) with v_eta^2 eta = nu^(5/4) eps^(1/4) (p. 567). Dissipation spectrum D(k) = 2 nu k^2 E = 2 eps eta xi^2 phi(xi) (p. 568).
45. Five-thirds law: E = C1 eps^(2/3) k^(-5/3) (p. 569). Local Re ~ (k eta)^(-4/3), tau_k/tau_nu,k ~ (k eta)^(4/3) (p. 570). One-dimensional longitudinal: E1 = C2 eps^(2/3) q^(-5/3), C2 = (3/5 - 3/11) C1 = (18/55) C1 (p. 571, 829); transverse C2' = (24/55) C1 = (4/3) C2 (p. 829). [verified]
46. Scale separation (p. 579-584): L/eta = A^(1/4) Re_L^(3/4); with the slides' lambda^2 = -2 B_LL(0)/B_LL''(0) (eps = 30 nu U'^2/lambda^2): L/lambda = (A/30) Re_lambda, Re_L = (A/30) Re_lambda^2, lambda/eta = 30^(1/4) Re_lambda^(1/2) (p. 580-581). Inertial interval of width factor q on each side needs L/eta >= q^2, i.e. Re_L >= A^(-1/3) q^(8/3); q = 10 gives Re_L >= 464, one full decade needs L/eta >= 1000 (p. 583). Grid: Re_L1 ~ Re_M/134 for rod diameter M/5.3; Re_M = 42000 gives 313 ("300" in the book), 300^(3/4) = 72, 300^(3/8) = 8.5 (p. 584). [verified]

---

## 4. Derivation logic and physical insight

### 4.1 Why averaging, why random fields (pp. 35-72)
1. Chain: repeated "identical" experiments give different fields -> define an averaging operation that makes the governing equations average to equations for means -> require the Reynolds conditions -> finite-window averages fail the product rule (p. 43) -> probability averaging satisfies them exactly (p. 59) -> link to data by ergodicity (p. 62, 138-149) -> statement of the fundamental problem: initial probability measure on solenoidal fields propagated by Navier-Stokes (p. 66-71).
2. Insight: the closure problem is already latent here: (u_i u_j)_bar = U_i U_j + (u_i' u_j')_bar introduces new unknowns (p. 41, 17).

### 4.2 Moments, cumulants, Gaussian reference (pp. 75-112)
1. Moments are what one can measure; realizability constrains them (psd matrices, B3^2 <= B2 B4).
2. Cumulants are "connected" moments: they subtract disconnected products, so they vanish when the field decorrelates in groups, while central moments may not (p. 96-98). This is why the Millionshchikov closure sets the fourth cumulant, not the fourth moment, to zero.
3. Gaussianity is a property of the whole joint law, and Gaussian fields are special: second moments fix everything (p. 100, 111). Turbulence is near-Gaussian in one-point velocity, not in gradients (p. 622-627).

### 4.3 Spectra and smoothness (pp. 152-199)
1. Stationary process -> orthogonal-increment spectral measure -> correlation = Fourier transform of spectrum -> Khinchin positivity (p. 156-160).
2. Differentiability is a statement about spectral tails; the rate of decay of correlation at large separation controls spectral smoothness at k = 0 (p. 188-190). Gradient energy diverges for an exponential correlation, finite for a Gaussian (p. 206-207).
3. Moments of E link small-r and large-r behaviour: B''(0) = -M2/3 (small scales), L = (pi/2) M_{-1}/M0 (large scales) (p. 212-213).

### 4.4 Isotropic tensors and the role of solenoidality (pp. 216-297)
1. Isotropy plus reflection reduces a rank-2 tensor from 9 components to 2 scalar functions B_LL, B_NN (p. 220); solenoidality reduces to 1: B_NN = B_LL + r B_LL'/2 (derive: d_rl B_jl = 0 using d_rl n_j = (delta_jl - n_j n_l)/r and d_rl n_l = 2/r, p. 239).
2. Third-order tensor: general isotropic form has 3 scalars (A, C, D); d_rl B_ij,l = 0 gives C = -A/2 and D = A/2 + r A'/4, hence one function (p. 275). All components start as r^3.
3. Gradient statistics follow kinematically: Betchov (p. 263): angular averaging of (n S n)^m gives the 2/15, 8/105 coefficients; I_3 constraint for traceless S gives |s| <= (2/sqrt 21) sqrt(delta) ~ 0.436 sqrt(delta). Insight: even with no dynamics, incompressibility restricts the derivative skewness relative to the flatness. [verified by independent integration]

### 4.5 Local homogeneity and structure functions (pp. 300-356)
1. Increments exist when the field itself is not stationary (p. 301-306): D(tau) = 2[B(0) - B(tau)] when B exists; D is more general (an independent random constant changes B, not D).
2. Spectrum of a process with stationary increments: E ~ w^(-1-gamma) iff D ~ tau^gamma, 0 < gamma < 2 (p. 313).
3. Insight: the Kolmogorov theory is a theory of D(r), not of B(r), because large scales are inhomogeneous.

### 4.6 The correlation equations (pp. 371-435)
1. Start from Navier-Stokes for u_i(x) and u_j(x'), multiply, average with homogeneity (d/dx = -d/dr at the first point). Triple correlations arise from the nonlinear term (p. 378-379).
2. Pressure: Poisson equation gives <p u> cross-correlations that vanish in isotropy because p is a scalar and the only vector/tensor candidates of the right parity cannot be built (p. 380, 377).
3. KH equation: project the tensor equation on n_i n_j. Write A_ijk = B_ik,j + B_jk,i; its isotropic form 2a nnn + (b + c)(n_i delta_jk + n_j delta_ik) + 2b n_k delta_ij (p. 381); the divergence-contracted projection is 2H' + (4/r)(a + b), and the solenoidal relations (b = H/2 + rH'/4, c = -H/2, a = H/2 - rH'/2) give H' + 4H/r. Viscous term: n_i n_j Lap(B_ij) = F'' + 2F'/r - 4(F - G)/r^2 = F'' + 4F'/r using F - G = -rF'/2 (p. 382). Result (14.9): d_t F = (1/r^4) d_r[r^4 (H + 2 nu F')] (p. 383). Insight: the "4" is geometric, not a dimension (p. 381).
4. At r -> 0: H = O(r^3), so the nonlinear term does not touch q; dq/dt = 10 nu F''(0); energy decays only by viscous dissipation (p. 384). Same equation in increments (D_LL = 2(q - F), D_LLL = 6H) is the Kolmogorov-Monin equation (p. 385), with -(4/3) eps appearing as the r -> 0 consequence of the energy balance.
5. Spectral version: Fourier transform, F_ij,l has the isotropic form i F3 (n_i P_jl + n_j P_il); the trace gives Gamma = -2kF3 and Lin's equation d_t E = T - 2 nu k^2 E, sum rule int T dk = 0 (p. 394-397). Insight: conservation by the nonlinearity (-<u_l d_l(u_i u_j)> = 0 by incompressibility and homogeneity) means T only redistributes.
6. Energy flux P(kappa) = -int_0^kappa T dk; positive flux can coexist with small local T (p. 400).
7. Scalar analog: Corrsin equation (p. 426) with M_j(r) = M_L r_j/r; the 2 in front of (1/r^2) d_r[...] arises because advection acts at both points.

### 4.7 Local balances, invariants, final period (pp. 437-498)
1. Expand the KH equation near r = 0 using parity and incompressibility (F even, H odd with H = O(r^3)): constant term gives the energy balance; r^2 term gives the vorticity (enstrophy) balance. Define H3 = H'''(0) and use H = <u_1^2 u_1'> to identify H3 = <(du1/dx1)^3> (p. 445). Combine with the direct enstrophy equation (p. 446) to identify <|grad omega|^2> = 35 F4 and <omega S omega> in terms of the velocity-derivative skewness (p. 447; correct coefficient in `source-issues.md` FM5 S2). Physical insight: derivative skewness is vortex stretching; it must be negative (s ~ -0.4 to -0.5, p. 623) for production of enstrophy.
2. Same for scalar: Corrsin equation expansions give variance decay and gradient-variance balance with <b S b> = 5 M3 (p. 448-451). Compression amplifies scalar gradients (p. 265), extension amplifies vorticity (p. 453).
3. Expansion near k = 0 (p. 456-457): Fij(0) = 0 for solenoidal; isotropy and parity give F = f2 k^2 + f4 k^4; F3 = g3 k^3 + ...; so f2 is conserved: f2_dot = 0, f_{2n}_dot = -2 g_{2n-1} - 2 nu f_{2n-2}. In r-space this is A = int r^4 B_LL dr (p. 458-459); the proof that A is constant requires R^4 H(R) -> 0 (p. 461). Insight: A is conserved only if third-order correlation decays faster than r^-4; nonlinear evolution can generate H ~ r^-4 tails (p. 461, 689). The scalar analog has r^2 and K (p. 462-464).
4. Final period: linearize; each Fourier mode decays independently; low-k modes survive; sums give algebraic decay exponents (n + 1)/2 for E ~ k^n; velocity solenoidality gives the extra k^2, hence k^4 and tau^(-5/2) (p. 470-483). The 5-D heat-kernel picture (p. 475) is a mathematical device explaining why the velocity correlation obeys a 5D radial heat equation.
5. Anisotropic final period (p. 490-496): even without isotropy, a regular spectral tensor gives the same tau^(-5/2) energy decay but persistent component anisotropy.

### 4.8 Self-preservation (pp. 499-560)
1. Hypothesis: f and h are time-independent functions of xi = r/l(t). Insert in KH: three terms with time-dependent coefficients; unless the three shape functions are linearly dependent, each coefficient must be constant (p. 511).
2. Result: l ~ (t - t0)^(1/2), Re_l = v l/nu constant, v^2 ~ (t - t0)^(-1) -> Loitsyanskii integral grows as (t - t0)^(3/2); contradiction with conservation (p. 513).
3. Escape routes: restrict similarity to the energy-containing interval (p. 517-519), Lin's structure-function hypothesis (p. 520-530), or spectral similarity valid for a limited k-interval (p. 539-545). At high Re the outer similarity plus v^2 l^5 = const gives U ~ t^(-10/7) (U = energy, v^2), l ~ t^(2/7) (p. 545).
4. Experiments (p. 546-560): collapse near the origin is insufficient; dissipation spectra collapse more readily than energy spectra (p. 553); decay exponents scatter between experiments (p. 556); decay need not obey a single power law.

---

## 5. Dimensionless groups, regimes, scaling laws, constants

In `FM5b-turbulence-closures-small-scales.md`, section 5 (including the Taylor-microscale conventions and Gaussian / Betchov constants).

---

## 6. Common pitfalls and subtle points the slides emphasize

1. Averages are not unique and finite-window averages are not Reynolds averages (p. 36, 43). A fluctuation defined by subtraction of a windowed mean has nonzero mean (p. 43).
2. Stationarity != ergodicity and homogeneity != ergodicity (p. 63, 136). Ergodicity is a physical assumption for experimental practice.
3. Zero correlation does not imply independence (p. 79, 94); orthogonality of spectral increments is not independence (p. 173); a Gaussian one-point PDF does not imply Gaussian multipoint statistics (p. 100, 627).
4. Centered correlations decay at large separation by physical assumption; uncentered ones tend to products of means; higher central moments need not decay (p. 95-96). Use cumulants.
5. Vanishing fourth cumulant does not mean Gaussian or vanishing third cumulant (p. 620); matching fourth moments does not establish Gaussianity (example with probabilities 1/6, 2/3, 1/6, p. 620).
6. Kinetic energy per unit mass is <u^2>/2, spectra E(k) normalized to K, not <u^2> (p. 158, 181). One-sided vs two-sided spectra, line vs shell spectra differ in constants (p. 826-832).
7. Line (1D) spectra mix all k >= q; do not compare constants of E1, E2 and E without the 18/55, 24/55 factors (p. 826, 829). Inversion E from E1 needs two derivatives, noise-sensitive (p. 827).
8. Isotropic correlation functions are even; B_LL and B_NN at nonzero r differ because the separation picks a direction (p. 219). Isotropy alone does not enforce solenoidality (p. 236).
9. Increments, not correlations, are the right inertial-range object because the large scales are not homogeneous (p. 300-306).
10. Loitsyanskii integral: finiteness does not imply conservation; conservation needs R^4 H(R) -> 0 (p. 461). Not energy conservation (p. 458).
11. The k^4 low-wavenumber energy spectrum is conditional on analytic spectral tensor; a directional discontinuity at k = 0 can change it (p. 456). Final-period results (tau^(-5/2)) do not apply to high Re (p. 483, 1208).
12. Self-preservation is a hypothesis, not a consequence of the NS equations (p. 503); complete self-preservation conflicts with a conserved Loitsyanskii integral (p. 513); collapse near the origin of the correlation does not prove similarity of increments (p. 550).
13. Taylor microscale has three different normalizations in the slides (`source-issues.md` FM5 S4). Always check which definition before using eps = 15 nu u'^2/lambda^2 versus 30 nu u'^2/lambda^2.

---

## 7. Source issues (pointer)

The full register for this part (errors, notation clashes, extraction artifacts, items checked and fine) is in `source-issues.md`, section FM5. Row labels such as S2 or #7 in this file refer to that section.

**Known slide errors you must not repeat:** KH nonlinear term has factor 1 with H = <u_L^2 u_L'> (not 2 as on pp. 440-461, 510): dW/dt = -35 H3 - 70 nu F4, Z_dot = -35<a^3> (p. 688 prints -70); intermediate step on p. 381 needs (a + b); three Taylor-microscale normalizations (pp. 214, 441, 580): use eps = 15 nu u'^2/lambda_T^2; three scalar-dissipation conventions (pp. 916, 1124, 1247): Yaglom -(4/3) N r with N = kappa<|grad theta|^2>; p. 768 prefactor is 2/7 (not 72); p. 895 factor is 3/2; p. 917 exponent 1/2 applies to D_LL only; C_p is the structure-function constant on p. 872 but the spectral constant on p. 1123; U on pp. 534-545 is the energy v^2 (energy ~ t^(-10/7), rms velocity ~ t^(-5/7)).
