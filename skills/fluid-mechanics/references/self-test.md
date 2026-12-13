# Self-test question bank

Questions with answers and slide citations for S. Ji, *Fluid Mechanics: A Comprehensive Foundation* (`ji2027fluid`). Within each part section, "p. N" = slide N of that part (cite as `[FMx p.N]`).

How to use in tutoring mode: every item has the same two-line form `N. [level] Q: ...` / `   A: ...`. Pick questions matching the user's topic, ask one at a time, show only the `Q:` line (hide everything from `A:` on), give a hint first, then reveal the answer with the citation. Levels: [basic] = definition or formula recall, [intermediate] = explanation, short derivation or one-step calculation, [advanced] = multi-step derivation, cross-part reasoning or subtle assumptions. The level tags are approximate. For the diagnostic, take one [basic], one [intermediate] and one [advanced] item from the user's topic. Mix in the cross-part questions (section 0, all advanced), the numeric problems at the end of FM3 and FM6, and "find the error" items from `source-issues.md`.

## 0. Cross-part questions

1. [advanced] Q: Trace vorticity from FM1 to FM5: where is it defined, when is Bernoulli's constant global, how do shocks create it, how is it transported by viscosity, and why must the derivative skewness be negative in turbulence?
   A: curl V = 2 x angular velocity [FM1 pp.154-156]; grad B = rho V x omega, so B is uniform only if omega = 0 [FM2 p.8]; Crocco V x omega = grad h0 - T grad s, curved shocks give grad s != 0 [FM3 pp.573-575]; D omega/Dt = (omega.grad)V + nu lap omega [FM4 p.66]; enstrophy production <omega S omega> is proportional to minus the derivative skewness, so stretching requires s < 0 [FM5 pp.446-447, 623].

2. [advanced] Q: Why is incompressible pressure "nonlocal" while compressible pressure travels at c, and how does FM6 combine both pictures?
   A: lap p = 2 rho Q inverted with G = 1/(4 pi r) [FM1 pp.229-237]; compressible pressure obeys a wave equation, the incompressible limit is singular with t_a/t_f = M [FM1 pp.278, 296]; FM6 splits p = p_s (Poisson, ~M_s^2) + p_d (acoustic, ~M_d, equipartition) and uses D = M_d/M_s^2 [FM6 pp.110-113, 152-156, 257].

3. [advanced] Q: Compare the three places where dissipation appears: viscous energy equation, Blasius/BL heating, turbulence.
   A: Phi = 2 mu S':S' + zeta theta^2 >= 0 [FM4 p.79]; mu u_y^2 term in the BL energy equation, recovery temperature [FM4 pp.141, 192]; eps = 2 nu<S:S> = nu<omega^2> [FM5 p.398]; compressible D = mu<omega^2> + (4/3) mu<theta^2> [FM6 p.67].

4. [advanced] Q: Steepening of nonlinear waves appears in FM1, FM3 and FM6. Give the common equation and each use.
   A: u + c = c0 + (gamma+1)u/2 for a right-running simple wave [FM1 p.299; FM6 p.196]; shock formation time t_s = -2/[(gamma+1) min u0'] [FM3 p.688]; shocklets in turbulence [FM6 pp.196-203].

5. [advanced] Q: The Kovasznay decomposition appears in FM5 and FM6. What are the modes and their decay/propagation rates?
   A: vortical (nu k^2 decay), entropy (alpha k^2 decay, T' and rho' opposite at fixed p), acoustic (+-i c k with damping [4nu/3 + (gamma-1)alpha] k^2/2) [FM5 p.745; FM6 pp.85-89].

6. [advanced] Q: Helmholtz decomposition: give the Fourier projector, where it is used in FM1, and what goes wrong with variable density in FM6.
   A: P_ij = delta_ij - k_i k_j/k^2 [FM1 p.239]; projection of the incompressible momentum equation and Biot-Savart [FM1 pp.239-242]; <u_s.u_d> = 0 but <rho u_s.u_d> != 0, fixed by w = sqrt(rho) u [FM6 pp.100-108].

7. [advanced] Q: What do the mixing-length model of FM4 and the Heisenberg closure of FM5 have in common, and what does FM5 say about why closures are unavoidable?
   A: both model the effect of unresolved motion as an eddy viscosity (mu_T = rho l^2|du/dy| [FM4 p.48]; W = 2 K(k) H(k) with K from E(q) at q > k [FM5 pp.602-603]); the moment hierarchy never closes because of the quadratic nonlinearity and nonlocal pressure [FM5 pp.17, 649-664].

8. [advanced] Q: Classify the steady potential-flow equation and explain the consequences for numerical marching (FM1, FM3).
   A: (1 - M^2) phi_xx + phi_yy = 0: elliptic for M < 1 (whole-field solve), hyperbolic for M > 1 (marching along characteristics, Mach cone) [FM1 p.297; FM3 pp.265-272, 767-784].

9. [advanced] Q: Which turbulence results in the course are exact and which are dimensional or empirical?
   A: Exact: KH, Lin, 4/5 and 4/3 laws, Betchov, Yaglom [FM5 pp.383, 395, 907, 263, 916]; D = mu<omega^2> + (4/3)mu<theta^2> [FM6 p.67]. Dimensional: 2/3, 5/3, Richardson [FM5 pp.822, 569, 972]. Empirical: C_K ~ 1.6, D_d/D_s ~ delta^2, thresholds D = 0.5, M_t delta^2 = 0.03 [FM6 pp.189, 137, 259-263].

10. [advanced] Q: Stagnation quantities: compare their role in FM2 (Pitot), FM3 (shocks, nozzles) and FM4 (stagnation-point heating).
   A: p0 = p + rho V^2/2 incompressible [FM2 p.9]; T0 conserved across shocks, p0 lost [FM3 pp.201-202]; A_t2/A_t1 = p01/p02 [FM3 p.480]; stagnation-point heating q_w ~ R^(-1/2), maximal heating with zero wall shear [FM4 pp.206, 218-219].

## FM1: Part One: Fundamental Principles and Equations

Page citations below are [FM1 p.N].

1. [basic] Q: What does div V mean for a material fluid element, and what is the formula? (p. 42, 45)
   A: the fractional rate of change of the element's volume, div V = (1/dV) D(dV)/Dt = D ln(dV)/Dt; units 1/s.

2. [intermediate] Q: Can a flow with nonzero velocity have zero divergence and still deform an element? (pp. 21, 46)
   A: yes; u = ax, v = -ay has div V = 0 but stretches in x and contracts in y; volume preserved, shape not.

3. [basic] Q: State the integral continuity equation and the assumptions. (p. 59)
   A: d/dt int_V rho dV + closed int_S rho V.dS = 0; fixed CV, any flow (steady/unsteady, compressible/incompressible).

4. [intermediate] Q: How does one get the differential continuity equation from the integral one? (pp. 61-62)
   A: fixed V lets d/dt enter the integral; divergence theorem converts the surface integral; V is arbitrary and the integrand is smooth, so d rho/dt + div(rho V) = 0.

5. [basic] Q: What is the momentum carried across a surface element, and why is it a vector equation? (pp. 71-74)
   A: (rho V.dS) V; momentum equals mass flow times V, so F = d/dt int rho V dV + closed int (rho V.dS) V is vectorial and the transported momentum need not be normal to the surface.

6. [intermediate] Q: Why is the pressure force on a fluid element -grad p dV? (pp. 16, 77)
   A: net x-force [p(x) - p(x + dx)] dy dz = -(dp/dx) dV; on a finite volume -closed int p dS = -int grad p dV.

7. [intermediate] Q: What combines to give (rho E + p) V in the energy flux, and why does enthalpy appear? (pp. 99, 102)
   A: transported total energy rho E V and the pressure work p V; rho E + p = rho (h + V^2/2) with h = e + p/rho.

8. [intermediate] Q: What assumptions give div[rho (h + V^2/2) V] = 0, and what is h0? (pp. 103-104)
   A: steady, inviscid, adiabatic (q_dot = 0), no body force; h0 = h + V^2/2 is the stagnation enthalpy.

9. [intermediate] Q: How many scalar unknowns and equations close compressible flow for a calorically perfect gas? (p. 105)
   A: unknowns rho, p, u, v, w, T; five conservation equations plus p = rho R T, with e = c_v T.

10. [intermediate] Q: Derive D/Dt = d/dt + V.grad. (pp. 109-112)
   A: Taylor-expand rho(x, y, z, t) along the particle path, divide by Delta t, use dx/dt = u etc.

11. [basic] Q: In a steady 1D flow V = u(x) i, what is the acceleration and when does the fluid decelerate? (p. 118)
   A: a_x = u du/dx; decelerates if u > 0 and du/dx < 0.

12. [intermediate] Q: How does the continuity equation look in nonconservative form and what does it say about density of a fixed-mass element? (pp. 123-124)
   A: D rho/Dt = -rho div V; expansion lowers density, contraction raises it; density and volume change oppositely.

13. [basic] Q: Give the identity that turns conservation form into nonconservative form. (p. 128)
   A: d(rho f)/dt + div(rho f V) = rho Df/Dt (using continuity).

14. [basic] Q: What are pathlines, streamlines, streaklines, and when do they coincide? (pp. 134, 147)
   A: trajectory of one element; instantaneous tangent curves; locus of elements through a point; equal in steady flow.

15. [basic] Q: For u = -y, v = x, find the streamline through (0,5). (p. 141)
   A: dy/dx = -x/y; x^2 + y^2 = 25.

16. [basic] Q: What are the angular rates of the two sides of a 2D element and the resulting omega_z? What is the relation to vorticity? (pp. 152-156)
   A: dtheta2/dt = dv/dx, dtheta1/dt = -du/dy; omega_z = (1/2)(dv/dx - du/dy); vorticity xi = 2 omega = curl V.

17. [basic] Q: Compute vorticity, angular velocity, and shear strain rate for u = gamma y, v = 0. (pp. 159-160)
   A: xi_z = -gamma; omega_z = -gamma/2; eps_xy = dv/dx + du/dy = gamma (nonzero, so it deforms).

18. [intermediate] Q: Under the textbook convention, what is the circulation around a circle of radius R with constant V_theta, and for the potential vortex V_theta = -K/r? (pp. 172, 176)
   A: Gamma = -2 pi R V_theta; for V_theta = -K/r, Gamma = 2 pi K even though xi_z = 0 for r > 0 (singular at origin; Stokes needs regular spanning surface).

19. [basic] Q: What is the general diffusion equation d_t a = chi laplacian a, and what are the three diffusivities? Which dimensionless groups link them? (pp. 188, 201, 203)
   A: chi = D, nu = mu/rho, alpha = kappa/(rho c_p); Pr = nu/alpha, Sc = nu/D, Le = alpha/D = Sc/Pr, Pe_T = Re Pr, Pe_m = Re Sc.

20. [intermediate] Q: Why is momentum flux a tensor, and what are the first, second, third moments of the molecular flux? (pp. 194-195)
   A: it needs two indices (component and direction); rho <c>_m = 0 (mass), rho <c (x) c>_m (momentum, pressure plus viscous stress), (1/2) rho <|c|^2 c>_m (heat).

21. [basic] Q: What is the diffusion time over L = 10 cm for momentum in air (chi = 1.5e-5)? (p. 202)
   A: t ~ L^2/chi = 0.01/1.5e-5 ~ 11 min.

22. [basic] Q: What does the Laplacian measure, in discrete form? (pp. 210-212)
   A: neighbour average minus centre: laplacian_h phi = (4/h^2)(phi_bar - phi_C) in 2D; examples -40/h^2, +40/h^2, 0.

23. [advanced] Q: Derive the pressure Poisson equation for incompressible flow, and express it with S and the vorticity. (pp. 228-232)
   A: div of momentum with div u = 0 gives laplacian p = -rho (d_i u_j)(d_j u_i) = rho[(1/2)|omega|^2 - S_ij S_ij] = 2 rho Q.

24. [intermediate] Q: Why is pressure nonlocal while the pressure Laplacian is local? (pp. 236-238)
   A: inverting the Laplacian (Green function 1/(4 pi r)) integrates the source over all space, plus boundary conditions; distant vortices influence p.

25. [basic] Q: Give the three free-space Green functions. (p. 243)
   A: G_E = 1/(4 pi r); G_D = (4 pi alpha t)^(-3/2) exp(-r^2/(4 alpha t)); G_W = delta(t - r/c)/(4 pi c^2 r).

26. [intermediate] Q: How does the Fourier representation distinguish Poisson, diffusion, and wave? (pp. 246, 291-292)
   A: phi^ = f^/k^2; decay at rate alpha k^2 (exp(-alpha k^2 t)); oscillation at omega = ck (cos(ckt)).

27. [intermediate] Q: Why is the wave equation second order in time while diffusion is first order? (pp. 258, 281)
   A: the imbalance determines the rate of change in diffusion but the acceleration (change of the rate) in waves, because inertia lets existing motion persist; coupling two first-order equations (rho'_t = -rho_0 div u', u'_t = -grad p'/rho_0) gives rho'_tt.

28. [intermediate] Q: Derive p'_tt = c^2 laplacian p' and state c in terms of K_s. (pp. 277-278)
   A: p'_t = -K_s div u'; differentiate and use u'_t = -grad p'/rho_0: p'_tt = (K_s/rho_0) laplacian p'; c^2 = K_s/rho_0.

29. [intermediate] Q: Why is acoustic compression treated as isentropic, and what is c for a perfect gas? (pp. 271, 275)
   A: smooth inviscid, non-conducting flow has Ds/Dt = 0; c^2 = (dp/drho)_s = gamma p/rho = gamma R T; K_s = gamma p.

30. [basic] Q: Compare sound speeds in air and water with the numbers. (p. 295)
   A: air 343 m/s (K_s 0.142 MPa, rho 1.2), water 1480 m/s (K_s 2190 MPa, rho 998): density ~830x, stiffness ~15,000x, speed ~4.3x.

31. [basic] Q: What are the Riemann variables and impedance of 1D linear acoustics? (pp. 284-285)
   A: w_+- = p' +- rho_0 c u', (d_t +- c d_x) w_+- = 0; right-running p' = rho_0 c u' (Z = rho_0 c), left-running p' = -Z u'.

32. [basic] Q: State the acoustic energy conservation law. (p. 287)
   A: E = (rho_0/2)|u'|^2 + p'^2/(2 rho_0 c^2); d_t E + div(p' u') = 0; flux p' u'.

33. [basic] Q: What is the Mach-number meaning of the incompressible limit, and the type of the steady linearized potential equation? (pp. 296-297)
   A: t_a/t_f = U/c = M; low M means fast acoustic adjustment (singular limit); (1 - M^2) phi_xx + phi_yy = 0 is elliptic for M < 1, hyperbolic for M > 1, sin mu = 1/M.

34. [intermediate] Q: Why do nonlinear waves steepen? (p. 299)
   A: dx/dt = a(q) with q constant along characteristics, so larger-amplitude parts move faster (u + c = c0 + (gamma + 1) u/2); characteristic convergence steepens, viscosity (Burgers) regularizes.  (34 questions are given, which includes the 20 requested; the first 20 plus any 14 for extra practice.)

## FM2: Part Two: Inviscid and Incompressible Flow

Page citations below are [FM2 p.N].

1. [basic] Q: State Bernoulli's equation and its four assumptions.
   A: p + 1/2 rho V^2 = C along a streamline; steady, inviscid, incompressible, no body forces (p. 5).

2. [basic] Q: How is dp = -rho V dV obtained from Euler's equation?
   A: Steady convective form, project on t = V/V to get rho V dV/ds = -dp/ds (p. 6).

3. [basic] Q: Is B = p + 1/2 rho V^2 constant across streamlines?
   A: Only if omega = 0; in general grad B = rho V x omega, B constant along each streamline (p. 8).

4. [basic] Q: What does V . grad B = 0 imply?
   A: B constant along streamlines because V x omega is perpendicular to V (p. 8).

5. [basic] Q: Define static, dynamic, and stagnation pressure and the relation among them.
   A: p, q = 1/2 rho V^2, p0 = p + q (p. 9, p. 23).

6. [basic] Q: Write the mass conservation for quasi-1D duct flow and its incompressible form.
   A: rho A V = const; A V = Q = const (pp. 12-13).

7. [intermediate] Q: Derive dp = rho V^2 dA/A.
   A: From dV/V = -dA/A and dp = -rho V dV (p. 13).

8. [basic] Q: What happens to V and p in a converging and in a diverging duct (incompressible)?
   A: Converging: V up, p down; diverging: V down, p up (p. 13).

9. [basic] Q: Give the Venturi pressure difference in terms of V1 and area ratio.
   A: p1 - p2 = 1/2 rho V1^2 [(A1/A2)^2 - 1] (p. 14).

10. [basic] Q: Give the Venturi volumetric flow rate with beta = A2/A1.
   A: Q = A2 sqrt(2 (p1 - p2) / (rho (1 - beta^2))) (p. 15).

11. [basic] Q: Where are velocity maximum and static pressure minimum in a Venturi?
   A: At the throat (p. 14, p. 15).

12. [basic] Q: What does the pressure drop across a large-contraction tunnel nozzle approximate?
   A: The test-section dynamic pressure 1/2 rho V2^2 (p. 17).

13. [intermediate] Q: With a U-tube manometer, what is V2 for a large contraction?
   A: V2 ~ sqrt(2 rho_m g Delta h / rho) (p. 18).

14. [intermediate] Q: In an ideal tunnel with A1 = A3, what would p3 equal; why is it lower in reality, and what does the fan do?
   A: p3 = p1; total pressure is lost to friction, separation and model drag; the fan restores the lost mechanical energy (p. 19).

15. [intermediate] Q: How does a Pitot-static probe give airspeed?
   A: Forward opening measures p0, side openings measure p; V = sqrt(2 (p0 - p) / rho) (pp. 22-23).

16. [basic] Q: When is q = p0 - p valid?
   A: Only for incompressible flow; q = 1/2 rho V^2 is the definition for any flow (p. 23).

17. [basic] Q: Define equivalent airspeed and give the formula.
   A: Ve = V sqrt(rho/rho_SL), from 1/2 rho V^2 = 1/2 rho_SL Ve^2 (p. 24).

18. [basic] Q: Express Cp in terms of V/V_inf; what is Cp at a stagnation point; bounds?
   A: Cp = 1 - (V/V_inf)^2; Cp = 1; Cp <= 1 with no lower bound (pp. 28-29).

19. [intermediate] Q: Why can small M_inf still lead to compressibility effects?
   A: V = V_inf sqrt(1 - Cp), so local V can be much larger where Cp is strongly negative (p. 30).

20. [basic] Q: State the full boundary-value problem for potential flow around a body and how pressure is recovered.
   A: nabla^2 phi = 0; dphi/dn = 0 on body; grad phi -> V_inf at infinity; then p = p_inf + 1/2 rho (V_inf^2 - V^2) (p. 42). (Related: why does phi/psi satisfy Laplace? -> div V = 0 plus curl V = 0 (p. 35); psi: pp. 37-38; wall BC in 2D: psi = const on body (p. 41).)

## FM3: Part Three: Inviscid and Compressible Flow

Page citations below are [FM3 p.N].

1. [basic] Q: Define compressibility tau and state how d rho/rho relates to dp; what are the typical values for air and water?
   A: tau = -(1/v)(dv/dp); d rho/rho = tau dp; air ~1e-5, water ~5e-10 Pa^-1 (pp. 7-10).

2. [basic] Q: What two rules of thumb mark the onset of compressibility effects?
   A: M >~ 0.3; |Delta rho/rho| >~ 5% (pp. 11-12).

3. [intermediate] Q: Why is "adiabatic" not equivalent to "isentropic", and where do isentropic relations fail?
   A: irreversibility (shocks, boundary layers) generates entropy even without heat transfer; invalid across shocks and in boundary layers (pp. 37, 47).

4. [intermediate] Q: Derive a^2 = gamma R T from the weak-wave analysis.
   A: continuity a d rho = -rho da, momentum dp = -2 rho a da - a^2 d rho => a^2 = dp/d rho; isentropic p/rho^gamma = const => gamma p/rho = gamma R T (pp. 156-161).

5. [basic] Q: Give T0/T, p0/p, rho0/rho and the air values of T*/T0, p*/p0.
   A: 1+((gamma-1)/2)M^2 and its powers gamma/(gamma-1), 1/(gamma-1); 0.833, 0.528 (pp. 175-179).

6. [basic] Q: What is the Prandtl relation and what follows from it?
   A: u1 u2 = a*^2, M1* M2* = 1, so supersonic upstream gives subsonic downstream (pp. 190-191).

7. [basic] Q: Write the normal-shock p2/p1, rho2/rho1, M2^2 and the strong-shock limits (air).
   A: p2/p1 = 1 + (2 gamma/(gamma+1))(M1^2-1); rho2/rho1 = (gamma+1)M1^2/(2+(gamma-1)M1^2) -> 6; M2 -> 0.378 (pp. 192-198).

8. [basic] Q: What stays constant across a normal shock and what is lost?
   A: h0 and T0 conserved; p0 decreases, p02/p01 = exp[-(s2-s1)/R] (pp. 201-202).

9. [advanced] Q: State the Hugoniot relation and compare the Hugoniot curve with the isentrope.
   A: e2 - e1 = (p1+p2)(v1-v2)/2; tangent at the upstream state, Hugoniot above the isentrope for finite compression (pp. 207, 211).

10. [basic] Q: Describe the effect of heating on subsonic and supersonic Rayleigh flow and the choked condition.
   A: M -> 1 from both sides, T0 rises, p0 falls; sonic state = maximum entropy; q_max = c_p(T0* - T01); T maximum at M = 1/sqrt(gamma) (pp. 227-230).

11. [basic] Q: What does friction do in Fanno flow, and how is the maximum length defined?
   A: drives M -> 1, T0 constant, p0 decreases; 4 f L*/D formula; L* = 0 at M = 1 (pp. 244-246).

12. [intermediate] Q: Derive the Mach angle and state the geometric relation of mu, beta.
   A: source outruns waves; sin mu = a t/(V t) = 1/M; beta > mu for finite shocks (pp. 270-272).

13. [intermediate] Q: What do w1 = w2 and Mn1 = M1 sin beta imply for oblique shocks, and why are there two solutions?
   A: tangential velocity conserved, normal-shock relations apply with Mn1; theta-beta-M relation has weak and strong branches up to theta_max (pp. 278-289).

14. [intermediate] Q: For M1 = 3, theta = 20 deg give beta, p2/p1, M2.
   A: 37.8 deg, 3.78, 1.99 (pp. 291-292).

15. [advanced] Q: What is the 3-D relieving effect?
   A: a cone has a weaker shock (smaller beta) than a wedge of the same half-angle; M = 2, 20 deg: 53 vs 37 deg (p. 307).

16. [intermediate] Q: Why are several weak shocks better than one strong shock?
   A: p0 loss is highly nonlinear in Mn1; e.g. 0.843 vs 0.651 (pp. 337-339).

17. [basic] Q: Write dtheta in a Prandtl-Meyer fan and nu(M); compute the maximum turning in air.
   A: dtheta = sqrt(M^2-1) dV/V; nu(M) as on p. 395; 130.45 deg (pp. 392-398).

18. [basic] Q: State the area-velocity relation and explain choking and the two roots of A/A*.
   A: dA/A = (M^2-1)du/u; M = 1 only at minimum area; mass flux maximum at M = 1; subsonic and supersonic roots (pp. 439, 442, 451, 459).

19. [advanced] Q: How is the second-throat area of a supersonic tunnel determined and why does it exceed the first?
   A: A_t2/A_t1 = p01/p02 > 1 (pp. 479-481).

20. [intermediate] Q: Explain why compression waves steepen and give the shock-formation time.
   A: w = a_inf + ((gamma+1)/2)u increases with u; t_s = -2/[(gamma+1) min u0'] (pp. 686-688).  Extra practice (beyond 20):

21. [basic] Q: What is a slip line, and which quantities are continuous across it?
   A: a contact discontinuity with p and flow direction continuous; density, T, entropy, speed may jump (pp. 351-352).

22. [intermediate] Q: Why is flow behind a curved shock rotational?
   A: unequal entropy on different streamlines, grad s != 0, Crocco V x omega = grad h0 - T grad s (pp. 573-576).

23. [advanced] Q: State the transonic similarity parameter and the Cp scaling.
   A: K = (1-M_inf^2)/tau^(2/3); Cp/tau^(2/3) = -2 phi_bar_x (pp. 879, 882).

24. [advanced] Q: Why is entropy generation in weak shocks third order in M1^2 - 1?
   A: coefficients of m and m^2 in the series of Delta s/R cancel, third is 2 gamma/(3(gamma+1)^2) (pp. 864-866).

25. [intermediate] Q: Shock-tube matching condition: what two quantities are equal at the contact surface?
   A: p2 = p3 and u2 = u3 (p. 675).

### FM3 numeric problems (gamma = 1.4, R = 287 J/(kg K); all answers recomputed)

21n. [intermediate] Q: Normal shock at M1 = 3: find p2/p1, rho2/rho1, T2/T1, M2 and p02/p01.
   A: p2/p1 = 1 + (2.8/2.4)(9 - 1) = 10.33; rho2/rho1 = 2.4(9)/(2 + 0.4(9)) = 3.857; T2/T1 = 10.33/3.857 = 2.679; M2^2 = (1 + 0.2(9))/(1.4(9) - 0.2) = 0.2258, M2 = 0.475; p02/p01 = 0.328 (pp. 192-202).
22n. [intermediate] Q: Isentropic flow at M = 2: T0/T, p0/p, rho0/rho.
   A: T0/T = 1 + 0.2(4) = 1.8; p0/p = 1.8^3.5 = 7.824; rho0/rho = 1.8^2.5 = 4.347 (pp. 175-179).
23n. [advanced] Q: Oblique shock, M1 = 3, theta = 20 deg: weak and strong beta, Mn1, p2/p1, M2, p02/p01.
   A: Solve theta-beta-M: beta = 37.76 deg (weak), 82.15 deg (strong); Mn1 = 3 sin 37.76 = 1.837; p2/p1 = 3.77; Mn2 = 0.6078, M2 = Mn2/sin(beta - theta) = 1.994; p02/p01 = 0.796 (pp. 280-291).
24n. [intermediate] Q: Prandtl-Meyer expansion: M1 = 1.5 turned by 20 deg. Find M2, and the maximum turning angle for air.
   A: nu(1.5) = 11.905 deg; nu2 = 31.905 deg gives M2 = 2.207; nu_max = (pi/2)(sqrt 6 - 1) = 130.45 deg (pp. 395-399, 418).
25n. [intermediate] Q: Nozzle with A/A* = 6, p0 = 10 atm, T0 = 300 K: both Mach numbers, and p and T on the supersonic branch.
   A: M = 0.097 (subsonic), 3.368 (supersonic); supersonic p = 10/(1 + 0.2 M^2)^3.5 = 0.158 atm, T = 300/(1 + 0.2 M^2) = 91.8 K (p. 454).
26n. [basic] Q: Choked mass flow through a throat A_t = 1 cm^2 with p0 = 10 atm, T0 = 300 K.
   A: m_max = p0 A_t sqrt(gamma/(R T0)) (2/(gamma+1))^((gamma+1)/(2(gamma-1))) = 1.013e6 x 1e-4 x 0.0040 x 0.5787 = 0.236 kg/s (p. 457).
27n. [intermediate] Q: A subsonic Pitot tube reads p0/p = 1.3. Find M. What changes if the flow is supersonic?
   A: M^2 = (2/(gamma-1))[(p0/p)^((gamma-1)/gamma) - 1] gives M = 0.624. Supersonic: a bow shock stands ahead of the probe, so the probe reads the total pressure behind a normal shock (Rayleigh Pitot formula, standard knowledge: p02/p1 = 5.64 at M1 = 2) (p. 512).
28n. [intermediate] Q: Fanno flow: 4 f L*/D at M = 2 (f Fanning).
   A: 4 f L*/D = (1 - M^2)/(gamma M^2) + ((gamma+1)/(2 gamma)) ln[(gamma+1)M^2/(2 + (gamma-1)M^2)] = -0.5357 + 0.8571 ln 2.667 = 0.305 (pp. 239-244).
29n. [advanced] Q: Shock tube with pressure ratio P = p2/p1 = 10 across the incident shock: Ms, T2/T1 and the induced Mach number of the gas behind the shock.
   A: Ms = sqrt(1 + ((gamma+1)/(2 gamma))(P - 1)) = 2.95; T2/T1 = P[(gamma+1)/(gamma-1) + P]/[1 + ((gamma+1)/(gamma-1))P] = 2.623; Mp = (P - 1) sqrt(2/(gamma P[(gamma-1)P + gamma + 1])) = 1.345 (pp. 596-598; the slide's closed forms on p. 598 are wrong, see `source-issues.md`).
30n. [advanced] Q: Entropy jump across a normal shock at M1 = 2, and why the weak-shock formula on p. 860 must not be copied.
   A: Delta s/R = -ln(p02/p01) = -ln 0.7209 = 0.327; the second logarithm on p. 860 has the wrong sign (it gives 7.19); p. 862 is correct (pp. 202, 860-862).

## FM4: Part Four: Viscous Flow (boundary layers)

Page citations below are [FM4 p.N].

1. [intermediate] Q: What condition defines the separation point, and what does it imply for τ_w? (p. 13)
   A: (∂V/∂n)_w = 0, so τ_w = 0. Reversed flow then gives a negative gradient.

2. [intermediate] Q: Why can a turbulent BL reduce pressure drag but increase total friction? (p. 19)
   A: Mixing brings outer momentum to the wall, which delays separation (smaller D_p) but steepens the wall gradient (larger D_f and heating).

3. [intermediate] Q: Which body types favor laminar and turbulent flow, and why? (p. 20)
   A: Slender bodies (D_f >> D_p) favor laminar. Blunt bodies (D_p >> D_f) can favor turbulent, since it delays separation.

4. [intermediate] Q: How does x_cr scale with V∞ for fixed fluid properties and Re_cr? (p. 24)
   A: x_cr = Re_cr μ∞/(ρ∞V∞) ∝ 1/V∞.

5. [intermediate] Q: Decompose G and say which part produces viscous stress. (p. 32)
   A: G = S + Ω (symmetric + antisymmetric). Only S does.

6. [basic] Q: Write the Newtonian stress tensor in two forms, and relate ζ to λ. (p. 41)
   A: τ = 2μS + λθI = 2μ(S−θI/3) + ζθI; ζ = λ + 2μ/3.

7. [intermediate] Q: For V=(ax,−ay,0), what are θ and the normal viscous stresses? (p. 39)
   A: θ=0; τ_xx = 2μa, τ_yy = −2μa, τ_zz = 0; shear stresses are 0.

8. [basic] Q: What are p_m and the Stokes hypothesis? (p. 45, 41)
   A: p_m = p − ζθ. Stokes: ζ=0 (λ=−2μ/3), so p_m=p.

9. [basic] Q: What is ∇·τ for incompressible constant-μ flow, and in terms of vorticity? (p. 63, 65)
   A: μ∇²V = −μ∇×ω.

10. [basic] Q: State the vorticity transport equation and what happens in 2-D. (p. 66)
   A: Dω/Dt = (ω·∇)V + ν∇²ω; in 2-D stretching vanishes, so Dω_z/Dt = ν∇²ω_z.

11. [basic] Q: What is Φ in terms of μ and ζ, and why is it ≥ 0? (p. 79)
   A: Φ = 2μS':S' + ζθ², both terms are non-negative for μ, ζ ≥ 0.

12. [basic] Q: Give the entropy production rate and the thermodynamic constraints. (p. 81)
   A: σ_s = Φ/T + k|∇T|²/T² ≥ 0; requires μ, ζ, k ≥ 0.

13. [intermediate] Q: Which dimensionless numbers govern viscous compressible flow, and what do the momentum and energy equations each contribute? (p. 87, 91, 93)
   A: γ, M∞, Re∞ (from momentum) and Pr∞ (from energy).

14. [intermediate] Q: Why is ρ v ∂u/∂y retained in the BL equation although v<<u? (p. 134)
   A: v'~ε and ∂u'/∂y'~ε⁻¹ so the product is O(1), same order as ρu ∂u/∂x.

15. [intermediate] Q: What scaling of 1/Re is needed, and what is dropped? (p. 136)
   A: 1/Re = O(ε²); (1/Re)∂/∂y'(μ'∂v'/∂x') = O(ε²) is dropped, and (1/Re)∂/∂y'(μ'∂u'/∂y') stays O(1).

16. [advanced] Q: Derive the Blasius equation's key steps and quote f''(0) and the three Blasius numbers. (p. 160-174)
   A: η=y√(V∞/νx), ψ=√(νxV∞)f; substitution yields 2f'''+ff''=0 with f(0)=f'(0)=0, f'(∞)=1; f''(0)≈0.332; δ=5x/√Re_x, δ*=1.72x/√Re_x, θ=0.664x/√Re_x.

17. [basic] Q: What are c_f and C_f for the laminar plate, and how are C_f and θ related? (p. 171-174)
   A: c_f = 0.664/√Re_x, C_f = 1.328/√Re_c = 2θ(c)/c.

18. [basic] Q: Give the reference-temperature formula and what it is used for. (p. 196, 197-200)
   A: T*/T_e = 1 + 0.032M_e² + 0.58(T_w/T_e−1); then ρ*=p_e/(RT*), μ* (Sutherland), Re_x*, c_f* = 0.664/√Re_x*, C_H* = 0.332(Pr*)^(−2/3)/√Re_x*.

19. [intermediate] Q: Why does stagnation-point heating scale as R^(−1/2)? (p. 215-219)
   A: Newtonian pressure plus Euler give (du_e/dx)_s = (1/R)√(2(p_e−p∞)/ρ_e); q̇_w ∝ √(du_e/dx) so q̇_w ∝ R^(−1/2). A 4× larger nose radius halves the heating.

20. [intermediate] Q: Compare laminar and turbulent flat-plate thickness and C_f scalings, and list the Baldwin-Lomax inner-layer formula. (p. 246-249, 263)
   A: δ_turb = 0.37x/Re_x^(1/5) ∝ x^(4/5) vs δ_lam ∝ x^(1/2); C_f,turb = 0.074/Re_c^(1/5), ratio 0.0557Re_c^(3/10); inner μ_T = ρl²|ω|, l = κy[1−exp(−y⁺/A⁺)], κ=0.4, A⁺=26.0.

## FM5: Part Five: Theory of Incompressible Turbulence

Page citations below are [FM5 p.N].

1. [intermediate] Q: Why do finite-window time averages fail the Reynolds conditions, and what is the fix?
   A: They are linear and commute with derivatives but not idempotent: for cos(wt) the double window gives A^2 cos(wt) with A = sin(wT/2)/(wT/2), so (f_T)_T != f_T and the fluctuation has nonzero mean. Use probability (ensemble) averaging, which satisfies all conditions exactly. (p. 43, 59)

2. [basic] Q: State the product identity and name the term that carries turbulent transport.
   A: (fg)_bar = f_bar g_bar + (f'g')_bar; the fluctuation correlation (f'g')_bar, e.g. the Reynolds stress. (p. 41)

3. [advanced] Q: Give the realizability inequality linking skewness and flatness, and the Gaussian values.
   A: B3^2 <= B2 B4 gives s^2 <= delta; stronger delta >= 1 + s^2; Gaussian s = 0, delta = 3. (p. 80, 84)

4. [advanced] Q: Why are cumulants preferred to central moments for the decay of correlations?
   A: Cumulants tend to zero when argument groups separate, whereas central moments such as <u'^2(M1) u'^2(M2)> tend to products of nonzero second-order moments. (p. 96-98)

5. [intermediate] Q: What spectral condition makes a stationary process mean-square differentiable, and what is the exponential correlation's fate?
   A: int w^2 E dw < infinity; for B = C e^{-a|tau|}, E ~ w^-2 at large w, so the derivative variance diverges (cusp), whereas for the Gaussian it is finite, 2aC. (p. 165-167)

6. [intermediate] Q: For a solenoidal isotropic field, how is B_NN related to B_LL?
   A: B_NN = B_LL + (r/2) B_LL'; consequently D_NN = D_LL + (r/2) D_LL', and D_NN/D_LL = 4/3 for r^(2/3). (p. 239, 347, 822)

7. [advanced] Q: What does Betchov's inequality state, and how is its constant obtained?
   A: |s| <= (2/sqrt 21) sqrt(delta) ~ 0.436 sqrt(delta); from <a^2> = 2<I2>/15, <a^3> = 8<I3>/105, <a^4> = 8<I4>/105 and 3 I3^2 <= I2 I4 for the traceless strain. (p. 263)

8. [basic] Q: Write the von Karman-Howarth equation and say which term gives the energy decay at r = 0.
   A: d_t F = H' + 4H/r + 2 nu (F'' + 4F'/r) = (1/r^4) d_r [r^4 (H + 2 nu F')]; near r = 0, H = O(r^3), so dq/dt = 10 nu F''(0) and dK/dt = -eps with eps = 15 nu <(du1/dx1)^2>. (p. 383-384)

9. [basic] Q: Write the Lin spectral equation and its two exact sum rules.
   A: d_t E = T - 2 nu k^2 E; int T dk = 0 (nonlinear transfer conserves energy) and dK/dt = -2 nu int k^2 E dk = -eps. (p. 395-398)

10. [basic] Q: What are the Taylor microscale and eps in terms of it (standard form)?
   A: lambda^2 = q/<(du1/dx1)^2> = -1/f''(0), eps = 15 nu q/lambda^2; longitudinal parabola zero at sqrt(2) lambda, transverse at lambda. Warning: p. 580 uses lambda^2 twice as large. (p. 441-442, 580)

11. [advanced] Q: What is the Loitsyanskii integral, what spectral property does it represent, and when is it conserved?
   A: A = int_0^inf r^4 B_LL dr; E(k) = A k^4/(3 pi) at small k, F = A k^2/(12 pi^2); conserved only if R^4 B_LL,L(R) -> 0 (third-order correlation decays faster than r^-4). (p. 458-461)

12. [intermediate] Q: In the final period of decay how do velocity and temperature variance decay, and why do the exponents differ?
   A: Velocity: tau^(-5/2) (E ~ k^4, solenoidal; 5D radial heat equation); scalar with nonzero Corrsin integral: tau^(-3/2) (E_theta ~ k^2; 3D heat equation). General E ~ k^m gives tau^(-(m+1)/2). (p. 477, 480, 482)

13. [advanced] Q: Why is complete self-preservation (generic case) incompatible with a conserved Loitsyanskii integral?
   A: Self-preservation with nonlinear transfer gives l ~ tau^(1/2), Re_l constant, v^2 ~ tau^-1, so A = I_f v^2 l^5 ~ tau^(3/2), not constant. (p. 511-513)

14. [intermediate] Q: What decay law results from outer similarity at high Re with v^2 l^5 constant?
   A: U ~ (t - t0)^(-10/7) (U = energy, v^2; rms velocity ~ (t - t0)^(-5/7)), l ~ (t - t0)^(2/7) (c2 = -5 c1 in l ~ tau^(2c1/(2c1 - c2))). (p. 544-545)

15. [intermediate] Q: Derive the Kolmogorov scales and the local Reynolds number there.
   A: eta = (nu^3/eps)^(1/4), v_eta = (nu eps)^(1/4), tau_eta = (nu/eps)^(1/2); v_eta eta/nu = 1. With eps = A U^3/L: L/eta = A^(1/4) Re_L^(3/4). (p. 566, 579)

16. [basic] Q: Give the relation between the shell constant C1 and the 1D longitudinal/transverse constants and the structure-function constant.
   A: C2 = (18/55) C1, C2' = (24/55) C1 = (4/3) C2, C = (3/2) Gamma(1/3) C2 ~ 4.02 C2 ~ 1.32 C1. (p. 829-830)

17. [intermediate] Q: Which of 2/3, 5/3, 4/5 laws are exact, and why?
   A: Only the 4/5 law (and the 4/3 mixed law) follow from the exact KHM equation with isotropy and incompressibility; 2/3 and 5/3 are similarity predictions with undetermined constants. (p. 823, 907, 1182-1183, 1246)

18. [advanced] Q: Derive the 4/5 law from the increment equation.
   A: Set d_t D_LL negligible: -(2/3) eps = (1/(6 r^4)) d_r (r^4 D_LLL) - (nu/r^4) d_r (r^4 D_LL'); multiply by 6 r^4 and integrate from 0: D_LLL - 6 nu D_LL' = -(4/5) eps r; inertial range drops the viscous term. (p. 907)

19. [advanced] Q: What does the Batchelor spectrum say and where does it hold?
   A: E_theta = 2 a N tau_eta k^-1 exp[-a (k eta_B)^2] for Pr >> 1, k^-1 in eta^-1 << k << eta_B^-1, eta_B = eta Pr^(-1/2); variance in that range a N tau_eta ln Pr. (p. 937-940)

20. [advanced] Q: How does refined similarity yield anomalous exponents but preserve the 4/5 law?
   A: Condition on eps_r: <|du|^p | eps_r> = C_p (r eps_r)^(p/3); averaging gives S_p ~ r^(p/3) <eps_r^(p/3)> ~ r^(p/3 + tau(p/3)). The third moment is linear in eps_r, so S3 = -(4/5) eps r, tau(1) = 0, zeta_3 = 1; lognormal: zeta_p = p/3 - mu p (p - 3)/18. (p. 1015-1020, 1067)  (Additional compressible quick-checks: the four isotropic invariants (p. 722-723); Lighthill/eighth power law W ~ U^8/(a0^5 L), W/eps ~ Ma^5 (p. 757, 763-764); Richardson-Obukhov law <l^2> = g eps tau^3 (p. 972) and K = (1/2) g^(1/3) eps^(1/3) l^(4/3) (p. 983).)

## FM6: Part Six: Isotropic Compressible Turbulence

Page citations below are [FM6 p.N].

1. [intermediate] Q: What distinguishes statistical homogeneity from isotropy, and what do they imply for <u_i u_j>?
   A: Homogeneity = translation invariance; isotropy = rotation/reflection invariance. Together <u_i> = 0 and <u_i u_j> = u_rms^2 delta_ij; R_ij reduces to R_L, R_N (pp. 7-9).

2. [basic] Q: Give the exact isotropic gradient variances a and b and their incompressible limit.
   A: a = (3<theta^2> + <omega^2>)/15, b = (2<omega^2> + <theta^2>)/15; b = 2a when theta = 0 (p. 10).

3. [basic] Q: Write the homogeneous unforced KE budget and say which term can change sign.
   A: dK/dt = -<D> + <p theta> (Eq. 10.1); pressure-dilatation <p'theta'> has no fixed sign; D >= 0 (pp. 14, 72-75).

4. [intermediate] Q: Derive/state n for K ~ (t - t0)^-n.
   A: n = (t-t0)(<D> - <p theta>)/K = -d ln K/d ln(t-t0) (p. 17).

5. [intermediate] Q: Why is Phi = (4/3) mu theta^2 for 1D compression though mu_b = 0?
   A: s* = diag(2theta/3, -theta/3, -theta/3), s*s* = 2theta^2/3, Phi = 2 mu s*s* (p. 30).

6. [advanced] Q: Constant mu, homogeneous flow: state the exact dissipation decomposition and why the correction vanishes.
   A: D = mu<|omega|^2> + (4/3) mu <theta^2>; A_ij A_ji - theta^2 is a pure divergence, whose average is zero (pp. 66-69).

7. [basic] Q: What are the isentropic T-rho and p-rho laws and sound speed? How do they differ from isothermal?
   A: T ~ rho^{gamma-1}, p ~ rho^gamma, c^2 = gamma p/rho = gamma R T; isothermal p ~ rho, c_T^2 = c^2/gamma (pp. 36-39).

8. [basic] Q: Define M_t and the acoustic/eddy time ratio.
   A: M_t = <|u'|^2>^{1/2}/<c> = sqrt(3) u_rms/<c>; T_a/T_E ~ u_rms/<c> = M_t/sqrt(3) (pp. 56-57, 135).

9. [basic] Q: Define delta, chi, M_d and relate them.
   A: delta = u_d,rms/u_s,rms; chi = K_d/K; chi ~ delta^2/(1+delta^2); M_d = M_t delta/sqrt(1+delta^2) ~ M_t sqrt(chi) (pp. 59-60, 115-117, 120).

10. [intermediate] Q: For M_t = 0.6, compute M_d at delta = 0.1 and 1.
   A: 0.060 and 0.424 (pp. 60, 121).

11. [basic] Q: What are the three Kovasznay modes and their signatures?
   A: vortical (vorticity only, diffusive, decays exp(-nu0 k^2 t)); entropy (T' and rho' opposite at fixed p, u = 0, decays exp(-alpha0 k^2 t)); acoustic (p and theta, propagating at c0, Omega^2 = c0^2 k^2) (pp. 85-90).

12. [basic] Q: What is the acoustic damping coefficient and its value at Pr = 3/4?
   A: B = b + (gamma-1) alpha0 with b = 4nu0/3; at Pr = 3/4, 4 gamma nu0/3 (pp. 88-89).

13. [advanced] Q: Why does <u_s.u_d> = 0 but <rho u_s.u_d> != 0 matter, and what is the fix?
   A: Orthogonality is Parseval (periodic, global); density weight breaks it. Use w = sqrt(rho) u: K = K_s + K_d exactly (pp. 100-108).

14. [advanced] Q: What does A_s = -A_d say, and what do Pi_s + Pi_d and V_s + V_d sum to?
   A: Nonlinear terms only exchange energy between K_s and K_d; Pi_s + Pi_d = <p theta>; V_s + V_d = -D (pp. 125-127).

15. [basic] Q: State the empirical dissipation partition law and its spectral meaning.
   A: D_d/D_s ~ delta^2; exact form (4/3) delta^2 k_d^2/k_s^2, implying k_d^2/k_s^2 ~ 3/4 (pp. 136-138, 212, 260).

16. [advanced] Q: Derive pressure equipartition and say what it predicts for p_d,rms.
   A: Mode oscillators with w_k = c0 k; phase averaging gives <K_a> = <W_a>, F_inf = 1, <p_d^2> = rho0^2 c0^2<|u_d|^2>; p_d,rms/p0 ~ gamma M_d (pp. 149-156).

17. [advanced] Q: Why 2:1:1 and what is delta_inf for Kraichnan vs RNG?
   A: Four quadratic DOF per mode (2 transverse, 1 longitudinal, 1 density); K_d/K_s = 1/2, delta = 0.707, chi = 1/3; RNG K_d/K_s = 1/3, delta = 0.577, chi = 1/4 (pp. 174-179).

18. [advanced] Q: What does Liouville/phase-space divergence say about viscosity?
   A: Inviscid truncated system has Omega = 0; viscosity gives -(20/3) nu0 k^2 per conjugate pair; high-k modes are damped, so inviscid equilibrium does not hold at dissipative scales (pp. 171-172).

19. [advanced] Q: Give the Rankine-Hugoniot density jump and the example for p_r = 1.5, gamma = 1.4.
   A: rho_r = [(gamma+1)p_r + (gamma-1)]/[(gamma-1)p_r + (gamma+1)] = 4/3; M_n ~ 1.195 (pp. 199-200).

20. [basic] Q: Define D, the pressure transition and the other two regime thresholds; compute delta_DDE and delta_S at M_t = 0.3.
   A: D = M_d/M_s^2 = delta sqrt(1+delta^2)/M_t, D_tr ~ 0.5 -> delta_DDE = [(sqrt(1+M_t^2) - 1)/2]^{1/2} = 0.148; skewness M_t delta^2 ~ 0.03 -> delta_S = 0.316; dissipation ratio ~ delta^2 (pp. 257-264).

Extra items for further drill (not counted): (a) why the C_eps fit needs solenoidal normalization (p. 213); (b) dilatational structure-function saturation (p. 226); (c) pressure skewness sign change (p. 238); (d) the beta scaling example 0.0100 (p. 249); (e) relation between 10.121 and 10.122 (pp. 215-216); (f) shock thickness l_s ~ nu1/(c1(M_n-1)) (p. 203).

### FM6 numeric problems (all answers recomputed from the formulas cited)

21n. [basic] Q: Air at 300 K with u_rms = 50 m/s (one component). Find c and M_t.
   A: c = sqrt(1.4 x 287 x 300) = 347 m/s; M_t = sqrt(3) u_rms/c = 0.249 (pp. 56-57).
22n. [intermediate] Q: M_t = 0.3, delta = 0.2: find M_d, chi and the dissipation ratio D_d/D_s.
   A: M_d = M_t delta/sqrt(1 + delta^2) = 0.0588; chi = delta^2/(1 + delta^2) = 0.0385; D_d/D_s ~ delta^2 = 0.04 (pp. 59-60, 136-138).
23n. [intermediate] Q: Shocklet with pressure ratio p_r = 2 (gamma = 1.4): density ratio and normal Mach number.
   A: rho_r = [(gamma+1)p_r + (gamma-1)]/[(gamma-1)p_r + (gamma+1)] = 5.2/3.2 = 1.625; M_n^2 = 1 + (p_r - 1)(gamma+1)/(2 gamma) = 1.857, M_n = 1.363 (pp. 199-200).
24n. [advanced] Q: Regime thresholds at M_t = 0.5: delta_DDE (D = 0.5) and delta_S (M_t delta^2 ~ 0.03).
   A: D = delta sqrt(1 + delta^2)/M_t = 0.5 gives delta^2 = [sqrt(1 + M_t^2) - 1]/2, delta_DDE = 0.243; delta_S = sqrt(0.03/0.5) = 0.245 (pp. 257-264; at M_t = 0.3 the same formulas give 0.148 and 0.316).
25n. [basic] Q: Kraichnan equipartition: K_d/K_s, delta_inf and chi. Compare RNG.
   A: Kraichnan K_d/K_s = 1/2, delta = 1/sqrt 2 = 0.707, chi = 1/3; RNG K_d/K_s = 1/3, delta = 0.577, chi = 1/4 (pp. 174-179).
26n. [intermediate] Q: Scale separation at R_lambda = 100: lambda/eta. By how much does L/eta grow if R_lambda is multiplied by 4?
   A: lambda/eta = 15^(1/4) R_lambda^(1/2) = 19.7 (lambda = lambda_T convention); L/eta ~ R_lambda^(3/2) grows by 8 (p. 186).
27n. [basic] Q: Acoustic damping coefficient B for Pr = 3/4, gamma = 1.4, in units of nu0.
   A: B = 4 nu0/3 + (gamma - 1) alpha0 with alpha0 = nu0/Pr = 4 nu0/3, so B = 4 gamma nu0/3 = 1.87 nu0 (pp. 88-89).
