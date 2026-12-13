# FM1 - Fundamental Principles and Equations (reference)

Course: S. Ji, *Fluid Mechanics: A Comprehensive Foundation*, Part One (302 slides), https://divelab.github.io/fluid/ (BibTeX `ji2027fluid`). The slides follow Anderson and Cadou, *Fundamentals of Aerodynamics*, 7th ed.

**Citation rule.** Inside this file "(p. N)" means slide N of Part One; cite it to the user as `[FM1 p.N]`. Tags (as defined in `SKILL.md`): untagged = checked against the slide text; [verified] = also re-derived or recomputed; [reconstructed] = garbled or wrong on the slide, standard / consistent form supplied; [slide-given] = quoted as printed, not independently checked.

**Self-test.** Questions with answers for this part are in `self-test.md` (section FM1).

**Use this file for:** vector calculus in curvilinear coordinates; control volumes and the meaning of div V; integral and differential continuity / momentum / energy equations (conservative and non-conservative); substantial derivative; path/stream/streak lines; rotation vs deformation (D, W, vorticity); circulation and its sign conventions; molecular transport (Fick, Newton, Fourier; Pr, Sc, Le, Pe); the Laplacian, PDE classification, pressure Poisson equation, Q-criterion, Green functions, projection / Biot-Savart; oscillators and waves; linear acoustics (c^2 = (dp/drho)_s, impedance, Riemann variables, acoustic energy), the incompressible limit and nonlinear steepening.

**Notation warnings (details in `source-issues.md` and `cross-connections.md`).** Velocity is V on pp. 1-182 and u from p. 184. omega means vorticity on pp. 22-25, 208, 230-242, 282 but angular velocity (= curl V / 2) on pp. 154-167, where vorticity is xi. Circulation is +closed-int V.dl on pp. 26, 30 but the Anderson convention Gamma = -closed-int V.ds (clockwise positive) on pp. 169-178. "Q_dot_viscous" in the energy equation is heat conduction, not viscous heating.

**Ten results to know cold**
1. div V = (1/dV) D(dV)/Dt (p. 45).
2. d rho/dt + div(rho V) = 0; D rho/Dt + rho div V = 0 (pp. 62, 123).
3. d(rho V)/dt + div(rho V V) = -grad p + rho f + F_viscous (p. 131); rho DV/Dt = -grad p + rho f + F_viscous (p. 127).
4. d(rho E)/dt + div[(rho E + p)V] = rho q_dot + rho f.V + Q'_visc + W'_visc, E = e + V^2/2, rho E + p = rho(h + V^2/2) (pp. 99-102).
5. D/Dt = d/dt + V.grad; d(rho f)/dt + div(rho f V) = rho Df/Dt (pp. 112, 128).
6. L = D + W; omega = curl V / 2; vorticity = curl V (pp. 155-166).
7. Laplacian p = -rho (d_i u_j)(d_j u_i) = rho(|omega|^2/2 - S:S) = 2 rho Q for incompressible flow (pp. 229-231).
8. p'_tt = c^2 lap p', c^2 = (dp/drho)_s = K_s/rho_0 = gamma R T (perfect gas) (pp. 271-278).
9. Acoustic energy E = rho_0|u'|^2/2 + p'^2/(2 rho_0 c^2), d_t E + div(p'u') = 0 (p. 287).
10. Steady linearized potential flow (1 - M^2) phi_xx + phi_yy = 0: elliptic M < 1, hyperbolic M > 1, sin mu = 1/M (p. 297).

**Verification coverage.** Essentially every equation-bearing slide was re-checked against the slide text (pp. 9-31, 34-50, 54-82, 85-106, 110-132, 137-178, 183-205, 207-249, 251-299). Outline repeats and a few mostly-prose slides were not re-read against the slide text (lower assurance).

## 1. Map of the part

Section list (slide ranges; each section begins after an "Outline" slide that repeats the 14-item list on p. 4):

| # | Section | Slides | Role |
|---|---|---|---|
| 1 | Vector Calculus | 5-32 | Tools: grad, div, curl in Cartesian/cylindrical/spherical; line/surface/volume integrals; divergence, Stokes, gradient theorems |
| 2 | Control Volumes and Fluid Elements | 34-51 | Models of the fluid (finite CV fixed/moving, infinitesimal element, molecular); div V = (1/dV) D(dV)/Dt; steady vs unsteady |
| 3 | Continuity Equation | 53-64 | Integral then differential mass conservation |
| 4 | Momentum Equation | 66-82 | Forces, momentum flux, integral and differential momentum; Euler equations |
| 5 | Energy Equation | 84-106 | First law on a fixed CV; total energy; enthalpy form; closure for perfect gas |
| 6 | Substantial Derivative | 108-119 | D/Dt = d/dt + V.grad, acceleration |
| 7 | Equations in Substantial Derivative form | 121-132 | Nonconservative forms of continuity, momentum, energy |
| 8 | Pathlines and Streamlines | 134-148 | Pathline, streamline, streakline, streamtube |
| 9 | Vorticity and Strain | 150-167 | Rotation and deformation of an element; velocity-gradient decomposition |
| 10 | Circulation | 169-178 | Gamma, Stokes link, irrotational flow with circulation |
| 11 | Molecular Transport Mechanisms | 180-205 | Fick, Newton, Fourier as one gradient-flux-imbalance framework; diffusion times; Pr, Sc, Le, Pe |
| 12 | Laplacian, PDEs, and Green's Functions | 207-249 | Laplacian as imbalance; Laplace/Poisson/heat/wave; pressure as nonlocal constraint; Green functions; Fourier view |
| 13 | Wave Dynamics | 251-263 (and the wave/diffusion comparison reused on 289-293) | Restoring force + inertia = oscillation; chain of masses; acceleration vs rate; fluid restoring mechanism |
| 14 | Acoustic Waves and Compressibility | 265-299 | Linearized Euler, closure, c^2 = (dp/drho)_s, wave equation, energy, characteristics, incompressible limit, nonlinear steepening |

Slides 300-302: reference, acknowledgments, thank-you. Slide 2: purpose; slide 3: AI-use statement (AI used for background explanations, supplementary math, expanding derivations, notation checks, language; the author reviewed and is responsible).

Dependencies:
- 1 (calculus) feeds everything. Divergence theorem: 3, 4, 5, 12. Gradient theorem used on p. 77. Stokes: 10.
- 2 gives the three models and the physical meaning of div V; 3-5 use the "fixed finite CV, then divergence theorem, then arbitrary-volume localization" route (3 -> 4 -> 5 follow an identical template: accumulation + net outward transport = sources).
- 6 is needed by 7 (the nonconservative forms are the conservative forms rewritten with D/Dt plus continuity), by 11 (p. 188 "rho Da/Dt"), and by 12-14 (p. 209, 265, 267).
- 8 needs 6 (trajectories dx/dt = V) and 3 (streamtube mass conservation).
- 9 needs 1 (curl, gradient) and 2 (div V as volume rate); 10 needs 9 (vorticity) and 1 (Stokes).
- 11 gives the diffusion operator that 12 generalizes; 12-14 reuse 9 (S, Omega decomposition, vorticity), 4 (pressure gradient force), 6 (D/Dt), and 3 (continuity) to get the pressure Poisson equation and acoustic waves.
- 14 uses 13's oscillator analogy and 12's classification (elliptic/parabolic/hyperbolic); the incompressible limit (p. 296) ties back to 12's pressure-constraint view (p. 228-229).

## 2. Core concepts and definitions

Fields and operators
- Scalar fields p, rho, T; vector field V = u i + v j + w k, each function of (x, y, z, t) (pp. 5, 11, 47). Fields are coordinate-independent; components are not (p. 11).
- Gradient: dp = grad p . dr; directional derivative dp/ds = grad p . n = |grad p| cos(alpha); grad p is normal to constant-p surfaces and points toward increase (pp. 13-14).
- Divergence: net outward flux per unit volume; dQnet = (div V) dV (pp. 17-18). Not the same as speed (p. 18).
- Curl: local circulation (p. 22).
- Basis vectors in cylindrical/spherical coordinates depend on position (d e_r/d theta = e_theta, d e_theta/d theta = -e_r, p. 9), hence the extra geometric factors in div/curl.

Models of the fluid (p. 34): finite control volume (fixed in space, p. 36; moving with the fluid, p. 37), infinitesimal fluid element (fixed or moving, p. 39; must still contain many molecules), molecular description (p. 41). The choice changes the form of the equations, not the physics (p. 40).

Material (substantial) derivative: rate of change following a fluid element; local term d/dt (fixed point) + convective term V.grad (motion through a spatially varying field) (pp. 108, 113).

Steady flow: d/dt = 0 at every fixed point; does not mean spatially uniform (p. 49) and does not mean zero particle acceleration (pp. 118-119).

Pathline / streamline / streakline (p. 134): trajectory of one element; curve tangent to V at one instant; locus of all elements that previously passed a given point. Equal in steady flow (p. 147).

Rotation vs deformation (pp. 150-167): relative velocity dV = (grad V) dx; L_ij = dV_i/dx_j = D_ij + W_ij; D symmetric (rate of deformation), W antisymmetric (rigid rotation). Local angular velocity omega = (1/2) curl V; vorticity xi = curl V = 2 omega (pp. 155-156, 167).

Irrotational: curl V = 0 in a region (p. 157). Zero rotation does not mean zero deformation.

Circulation (pp. 169-178): scalar line integral of tangential velocity around a closed curve; kinematic; units m^2/s.

Molecular transport (pp. 180-205): random molecular motion carries mass, momentum, energy across surfaces; gradient drives flux, flux imbalance (divergence) changes the stored quantity. Mass-average velocity u = sum m_i v_i / sum m_i; peculiar velocity c_i = v_i - u; <c>_m = 0 (p. 184). Molecular flux J_a = rho <a c>_m (p. 185).

Laplacian (pp. 210-214): divergence of gradient, local imbalance relative to neighbours, trace of Hessian, rotation-invariant, net outward gradient flux per unit volume.

Elliptic / parabolic / hyperbolic (pp. 223-225): global constraint / diffusive smoothing / finite-speed propagation.

Sound: restoring mechanism = pressure response to compression; inertia = rho_0; stiffness = isentropic bulk modulus K_s; speed c = sqrt(K_s/rho_0) = sqrt((dp/drho)_s) (pp. 262-280).

## 3. Key equations sheet (all verified unless tagged)

### 3.1 Vector calculus
- Gradient: Cartesian i dp/dx + j dp/dy + k dp/dz; cylindrical e_r dp/dr + e_theta (1/r) dp/dtheta + e_z dp/dz; spherical e_r dp/dr + e_theta (1/r) dp/dtheta + e_phi (1/(r sin theta)) dp/dphi (p. 15).
- Divergence: Cartesian du/dx + dv/dy + dw/dz (p. 17); cylindrical (1/r) d(r V_r)/dr + (1/r) dV_theta/dtheta + dV_z/dz (p. 19); spherical (1/r^2) d(r^2 V_r)/dr + (1/(r sin theta)) d(V_theta sin theta)/dtheta + (1/(r sin theta)) dV_phi/dphi (p. 20).
- Curl: Cartesian (dw/dy - dv/dz, du/dz - dw/dx, dv/dx - du/dy) (p. 22); cylindrical (1/r) dV_z/dtheta - dV_theta/dz; dV_r/dz - dV_z/dr; (1/r)[d(r V_theta)/dr - dV_r/dtheta] (p. 23); spherical r: (1/(r sin theta))[d(V_phi sin theta)/dtheta - dV_theta/dphi]; theta: (1/r)[(1/sin theta) dV_r/dphi - d(r V_phi)/dr]; phi: (1/r)[d(r V_theta)/dr - dV_r/dtheta] (p. 24). Note: on p. 24 the theta component is printed as (1/(r sin theta))[...] in the extraction with the 1/sin theta nested inside; the correct standard form is (1/r)[(1/sin theta) dV_r/dphi - d(r V_phi)/dr], identical to the printed nested form.
- Volume elements: dV = dx dy dz; r dr dtheta dz; r^2 sin theta dr dtheta dphi (p. 28). Spherical dl = e_r dr + e_theta r dtheta + e_phi r sin theta dphi (p. 10).
- Examples: V = U i: div 0, curl 0; V = a(x,y,z): div 3a; V = (ax, -ay): div 0 (p. 21); rigid rotation V = (-Omega y, Omega x): curl = 2 Omega k; simple shear V = gamma y i: curl = -gamma k (p. 25).
- Divergence theorem: closed int A.n dS = int div A dV (p. 29). Stokes: closed int_C A.dl = int_S (curl A).n dS, right-hand rule (p. 30). Gradient theorem: int_A^B grad phi . dl = phi(B) - phi(A) (p. 31). Identities: curl grad phi = 0; div curl A = 0 (p. 31). Needs smooth fields (equality of mixed partials).
- Pressure force on a small element = -grad p dV (p. 16); on a finite volume: -closed int p dS = -int grad p dV ("gradient theorem" as the slides name it, p. 77; this is the surface-to-volume form of the divergence theorem applied to a scalar).

### 3.2 Control volumes
- div V = (1/dV) D(dV)/Dt = D ln(dV)/Dt (pp. 42, 45). Derivation: signed volume change of surface element (V.n) Dt dS (p. 43); sum over surface gives DV/Dt = closed int V.dS = int div V dV (p. 44). Assumes small element so div V ~ uniform (p. 45). Units 1/s.
- Material CV: mass fixed, volume and shape change, no flux through boundary (p. 37).

### 3.3 Continuity
- Mass flow rate through area A: m_dot = rho V_n A; mass flux rho V.n (pp. 54-55). Signed element: d m_dot = rho V.dS with outward dS = n dS (p. 56).
- Integral (fixed CV) (p. 59): d/dt int_V rho dV + closed int_S rho V.dS = 0. Valid steady or unsteady, compressible or incompressible.
- Differential (p. 62): d rho/dt + div(rho V) = 0. Needs: fixed arbitrary V, smooth integrand.
- Substantial form (pp. 123-124): D rho/Dt + rho div V = 0; D ln rho/Dt = -div V (rho > 0).
- Steady streamtube (p. 143): m_dot1 = m_dot2, rho1 V1 A1 = rho2 V2 A2 (uniform sections).

### 3.4 Momentum
- Newton: F = d(mV)/dt (p. 66). Forces: F = F_body + F_pressure + F_viscous (p. 67); body force per unit mass f ([f] = N/kg), F_body = int rho f dV (p. 68); dF_p = -p dS, F_p = -closed int p dS (p. 69).
- Momentum flow through dS: (rho V.dS) V; net G = closed int (rho V.dS) V (pp. 71-72); accumulation H = d/dt int rho V dV (p. 73); F = G + H (p. 74).
- Integral (p. 75): d/dt int rho V dV + closed int (rho V.dS) V = -closed int p dS + int rho f dV + F_viscous. General: unsteady, 3D, compressible or incompressible.
- Differential, x-component, conservative (p. 79): d(rho u)/dt + div(rho u V) = -dp/dx + rho f_x + (F_x)_viscous; y, z analogous (p. 80). F_viscous here is per unit volume. Vector: d(rho V)/dt + div(rho V (x) V) = -grad p + rho f + F_viscous (p. 131).
- Steady, inviscid, f = 0 (p. 81): closed int (rho V.dS) V = -closed int p dS; div(rho u V) = -dp/dx etc. The slides call these "Euler momentum equations" (the inviscid momentum equations in general are the Euler equations, p. 82).
- Nonconservative (pp. 126-127): rho Du/Dt = -dp/dx + rho f_x + (F_x)_viscous; rho DV/Dt = -grad p + rho f + F_viscous. Needs continuity.

### 3.5 Energy
- First law, unit mass closed system: de = delta q + delta w, both positive into the system (p. 85).
- Fixed CV: B1 + B2 = B3 (p. 86). B1 = int rho q_dot dV + Q_dot_viscous (p. 88; "viscous" here means conduction/diffusion across the surface, deferred). B2 = -closed int p V.dS + int rho (f.V) dV + W_dot_viscous (p. 92); shaft work, if present, adds (p. 92). B3 = d/dt int rho E dV + closed int rho E V.dS (p. 96). Total energy E = e + V^2/2 (p. 93).
- Pressure work: dW_p = -p V.dS; positive at an inlet (V.dS < 0), negative at an outlet (p. 90). Body-force work rho (f.V) dV (p. 91). Gravity is handled as body-force work, not as potential energy (p. 93).
- Integral energy equation (p. 97): d/dt int rho E dV + closed int rho E V.dS = int rho q_dot dV + Q_dot_viscous - closed int p V.dS + int rho (f.V) dV + W_dot_viscous.
- Enthalpy h = e + p/rho; rho E + p = rho (h + V^2/2) (p. 99).
- Differential, conservative (pp. 101-102): d(rho E)/dt + div[(rho E + p) V] = rho q_dot + rho f.V + Q'_viscous + W'_viscous (primes = per unit volume rates). Nonconservative (p. 129): rho D(e + V^2/2)/Dt = rho q_dot - div(pV) + rho f.V + Q'_viscous + W'_viscous.
- Steady, inviscid, adiabatic, f = 0 (pp. 103-104): closed int (rho E + p) V.dS = 0; div[rho (h + V^2/2) V] = 0; h0 = h + V^2/2 is called the stagnation enthalpy. The slides do not derive constancy of h0 along streamlines in this part.
- Closure (p. 105): 5 scalar conservation equations (continuity, 3 momentum, energy) + p = rho R T, with e = c_v T (calorically perfect, c_v const) eliminating e: 6 equations for 6 unknowns rho, p, u, v, w, T.

### 3.6 Substantial derivative
- Derivation (pp. 109-111): Taylor expansion of rho(x,y,z,t) along the element path, divide by Delta t, take limit with dx/dt = u etc.
- D/Dt = d/dt + u d/dx + v d/dy + w d/dz = d/dt + V.grad; vector form coordinate-independent (p. 112).
- a = DV/Dt = dV/dt + (V.grad)V (p. 116); components p. 117.
- 1D steady: a_x = u du/dx (p. 118).
- General identity (p. 128): d(rho f)/dt + div(rho f V) = rho Df/Dt, using continuity; holds component-wise for vectors.
- Product rule used: div(rho V) = rho div V + V.grad rho (p. 122).

### 3.7 Streamlines etc.
- Pathline: dx/dt = V(x, t), x(t0) = x0 (p. 135).
- Streamline: ds x V = 0, i.e. w dy - v dz = 0, u dz - w dx = 0, v dx - u dy = 0 (p. 138); dx/u = dy/v = dz/w (p. 139); 2D: dy/dx = v/u (u != 0), time held fixed (p. 140).
- Example (p. 141): u = -y, v = x gives x^2 + y^2 = C1; through (0,5): x^2 + y^2 = 25.
- Streakline (p. 145): {X(t0; x0, tau): tau <= t0}, with X solving dx/dt = V, x(tau) = x0.
- Steady flow: pathline = streamline = streakline (p. 147; assumes regular steady field).

### 3.8 Rotation, deformation
- 2D element: d theta2/dt = dv/dx (horizontal side, p. 152); d theta1/dt = -du/dy (vertical side, counterclockwise positive, p. 153). omega_z = (1/2)(dtheta1/dt + dtheta2/dt) = (1/2)(dv/dx - du/dy) (p. 154). 3D: omega = (1/2) curl V (p. 155).
- Vorticity xi = 2 omega = curl V (p. 156); [xi] = 1/s. 2D irrotational: dv/dx = du/dy (p. 157).
- Solid body (p. 158): u = -Omega y, v = Omega x: xi_z = 2 Omega, omega_z = Omega. Simple shear u = gamma y (p. 159): xi_z = -gamma, omega_z = -gamma/2; also deforms.
- Angular strain rate eps_xy = -d kappa/dt = dv/dx + du/dy (p. 160); eps_yz, eps_zx analogous (p. 161). Newtonian: tau_xy = mu eps_xy (p. 161).
- Normal strain rates D_xx = du/dx, etc.; sum = div V (p. 162).
- L_ij = dV_i/dx_j = D_ij + W_ij, D = (L + L^T)/2, W = (L - L^T)/2 (p. 164); 2 D_xy = eps_xy; tr D = div V (p. 165); W dx = omega x dx with omega = xi/2 (p. 166), W = (1/2)[[0, -xi_z, xi_y],[xi_z, 0, -xi_x],[-xi_y, xi_x, 0]].

### 3.9 Circulation
- Textbook definition (pp. 169, 171): Gamma = -closed int_C V.ds with counterclockwise orientation; positive Gamma = clockwise flow. Circle: Gamma = -int_0^{2 pi} R V_theta dtheta; constant V_theta gives -2 pi R V_theta (p. 172).
- Stokes link (p. 173): Gamma = -int_S xi.n dS; locally xi.n = -lim dGamma/dS (p. 174).
- Irrotational and regular on a spanning surface implies Gamma = 0 (p. 175). Potential vortex V_r = 0, V_theta = -K/r: xi_z = 0 for r > 0 but Gamma = 2 pi K (p. 176). Simply connected, smooth, irrotational: Gamma = 0 for every closed curve; multiply connected: not necessarily (p. 177).
- Warning: earlier slides (pp. 26, 30) define Gamma = +closed int V.dl = +int omega.n dS with no minus sign (see register).

### 3.10 Molecular transport
- Mass-average velocity, peculiar velocity, <c>_m = 0 (p. 184); J_a = rho <a c>_m (p. 185); J_mass = 0 (p. 190).
- Fourier: q = -kappa grad T; local heating -div q = kappa laplacian T (constant kappa) (pp. 187, 200).
- Generic framework (p. 188): J_a = -K grad a; rho Da/Dt = -div J_a + r_a; rho Da/Dt = K laplacian a + r_a; chi = K/rho for constant rho: d_t a = chi laplacian a (no sources/advection).
- Species (p. 191): u = sum Y_k u_k; J_k = rho Y_k (u_k - u); rho DY_k/Dt = -div J_k + omega_dot_k; binary Fick J_1 = -rho D grad Y_1, J_2 = -J_1; sum J_k = 0.
- Momentum (pp. 194, 196-199): J_ij = flux of momentum component i in direction j; viscous part -tau_ij; force density d_j tau_ij. Dilute gas rho <c_i c_j>_m = p delta_ij - tau_ij. Newton: tau_xy = mu du/dy; J_xy = -tau_xy; viscous force mu d^2u/dy^2 (const mu). Couette (p. 197): u = U y/H, tau = mu U/H, force zero, dissipation mu (U/H)^2. Grad u = E + W; E = E' + theta I/3; theta = div u. tau = 2 mu E' + zeta theta I; div tau = mu laplacian u + (mu/3 + zeta) grad theta (constant coefficients); longitudinal 1D force (4 mu/3 + zeta) d_x^2 u (p. 199). Checked by hand: consistent.
- Temperature (p. 200): rho c_v DT/Dt = -p theta + Phi + div(kappa grad T) + Q, Phi = tau:grad u. Perfect gas, calorically perfect.
- Three diffusion equations (p. 201): d_t Y = D d_x^2 Y; d_t u = nu d_y^2 u (nu = mu/rho); d_t T = alpha d_x^2 T (alpha = kappa/(rho c_p)). Assumptions: constant properties, no advection along the transport direction, no sources.
- Random walk (p. 202): l_rms ~ lambda sqrt(N), chi ~ c_bar lambda, t_diff ~ L^2/chi.
- Entropy from conduction (p. 204): delta Q (1/T_c - 1/T_h) > 0.

### 3.11 Laplacian, PDEs, Green functions
- Laplacian: phi_xx + phi_yy + phi_zz; Taylor average [phi(x+h)+phi(x-h)]/2 = phi + h^2 phi_xx/2 + O(h^4); phi_xx = (2/h^2){[phi(x+h)+phi(x-h)]/2 - phi(x)} + O(h^2) (p. 210). 2D 5-point stencil (phi_E + phi_W + phi_N + phi_S - 4 phi_C)/h^2 = (4/h^2)(phi_bar - phi_C) (p. 212); d dimensions: neighbour average - centre = h^2 laplacian phi/(2d) + O(h^4) (p. 211). laplacian phi = tr H = sum of eigenvalues, R-invariant (pp. 213-214); laplacian phi(x) = lim (1/|V|) closed int grad phi . n dS (p. 214).
- General conservation: q_t + div F = S; advection flux q u, diffusion flux -D grad q; q_t + u.grad q = D laplacian q + S for constant D and div u = 0 (p. 215).
- Model equations (p. 219): Laplace laplacian phi = 0; Poisson laplacian phi = f; diffusion phi_t = alpha laplacian phi; wave phi_tt = c^2 laplacian phi.
- Gaussian g = exp(-x^2/(2 sigma^2)): advection g(x - U t); diffusion width sqrt(sigma^2 + 2 alpha t); wave [g(x - ct) + g(x + ct)]/2 (p. 216). Fourier exponents -iUk, -alpha k^2, +-ick (p. 217). Combined: phi_t + U phi_x = alpha phi_xx; sound in uniform flow (d_t + U d_x)^2 p' = c^2 p'_xx, speeds U +- c (p. 217).
- Rod with uniform heating: -k T'' = Q, T = T0 + Q x (L - x)/(2k) (p. 221).
- Potential flow: curl u = 0, u = grad phi, div u = 0 gives laplacian phi = 0; wall d phi/dn = 0 (p. 222).
- Classification A phi_xx + 2B phi_xy + C phi_yy + ... = 0: B^2 - AC < 0 elliptic, = 0 parabolic, > 0 hyperbolic (p. 225). Only for scalar 2nd-order, two independent variables.
- Incompressible momentum: u_t + (u.grad) u = -rho^-1 grad p + nu laplacian u, div u = 0 (p. 229). Pressure Poisson: laplacian p = -rho div[(u.grad)u] = -rho (d_i u_j)(d_j u_i) (pp. 228-229) = rho[(1/2)|omega|^2 - S_ij S_ij] (p. 230) = 2 rho Q, Q = -(1/2) tr(A^2) = (1/2)(||Omega||^2 - ||S||^2) (p. 231). Here omega denotes vorticity (see register: symbol overload). Examples p. 232: rigid rotation u = (-ay, ax, 0): laplacian p = 2 rho a^2, p = p0 + rho a^2 (x^2+y^2)/2; planar strain u = (ax, -ay, 0): laplacian p = -2 rho a^2, p = p0 - rho a^2 (x^2+y^2)/2.
- Point heater (pp. 233-234): 4 pi r^2 q_r = P, T - T_inf = P/(4 pi k r); G = 1/(4 pi |x|) solves -laplacian G = delta. Distributed source: phi(x) = int f(y)/(4 pi |x - y|) dy (p. 235). Nonlocal pressure: p(x) = (rho/(4 pi)) int A_ij(y) A_ji(y)/|x - y| dy (p. 237).
- Projection (p. 239): u_t = a - grad p/rho_0 with a = -(u.grad)u + nu laplacian u; laplacian p = rho_0 div a; u_t = P a, P = I - grad(laplacian)^-1 div; Fourier P_ij = delta_ij - k_i k_j/|k|^2.
- Velocity from vorticity (pp. 240-242): curl omega = grad(div u) - laplacian u; incompressible -laplacian u = curl omega; Biot-Savart u(x) = (1/(4 pi)) int omega(y) x (x - y)/|x - y|^3 dy. Compressible: -laplacian u = curl omega - grad theta; u = u_s + u_d; u_d^ = (k k^T/|k|^2) u^, u_s^ = (I - k k^T/|k|^2) u^ [reconstructed; see register].
- Green functions (pp. 243-244): G_E = 1/(4 pi r); G_D = (4 pi alpha t)^(-3/2) exp(-r^2/(4 alpha t)); G_W = delta(t - r/c)/(4 pi c^2 r); all causal for t. Forced solution phi = int_0^t int G(x - y, t - tau) f(y, tau) dy dtau.
- Fourier (pp. 245-246): laplacian -> -|k|^2; Poisson phi^ = f^/k^2; diffusion phi^(t) = phi^(0) exp(-alpha k^2 t); wave omega = c k.
- Energy-like norm for diffusion: d/dt int phi^2/2 dV = -alpha int |grad phi|^2 dV <= 0 (p. 289).

### 3.12 Oscillators and waves
- m q'' = -K q; relaxation q = q0 exp(-K t/b) (b q' = -K q); wave q = q0 cos(sqrt(K/m) t) (pp. 251-252). Damped: m q'' + b q' + K q = 0, omega0 = sqrt(K/m), zeta = b/(2 sqrt(mK)) (p. 253).
- Chain: F_j = K (q_{j+1} - 2 q_j + q_{j-1}); m q_j'' = F_j gives q_tt = c^2 q_xx with c^2 = K h^2/m; overdamped b q_j' = F_j gives q_t = alpha q_xx with alpha = K h^2/b (pp. 255-256).
- d'Alembert: phi = f(x - ct) + g(x + ct); zero initial rate: (1/2)[F(x - ct) + F(x + ct)] (p. 261).
- Example: phi_t = 5, phi_tt = -2 at an instant: field still rising, rate falling (p. 258).

### 3.13 Acoustics
- Inviscid compressible: rho_t + div(rho u) = 0; rho (u_t + (u.grad)u) = -grad p; p = p(rho, s), Ds/Dt = 0 (p. 265).
- Velocity gradient: A_ij = d_j u_i = S*_ij + (theta/3) delta_ij + Omega_ij (p. 266).
- D ln rho/Dt = -theta; Dp/Dt = c^2 D rho/Dt + (dp/ds)_rho Ds/Dt = -rho c^2 theta + ...; smooth isentropic: Dp/Dt = -K_s theta, K_s = rho c^2 (p. 267).
- Linearization about uniform rest (pp. 268-270): rho'_t = -rho_0 div u'; rho_0 u'_t = -grad p'; p' = (dp/drho)_s rho' + (dp/ds)_rho s'; isentropic s' = 0 so p' = c^2 rho', c^2 = (dp/drho)_{s,0} (p. 271).
- K_s = -V (dp/dV)_{s,m} = rho (dp/drho)_s; c = sqrt(K_s/rho_0) = 1/sqrt(rho_0 kappa_s) (p. 273).
- Perfect gas (p. 275): along an isentrope de = (p/rho^2) d rho [reconstructed form of the garbled "de = 2 d rho"], dT/T = (gamma - 1) d rho/rho, p rho^-gamma = const, c^2 = gamma p/rho = gamma R T, K_s = gamma p. Isothermal: c_T = sqrt(RT) (p. 276); c/c_T = sqrt(gamma) [reconstructed, see register].
- Wave equations (pp. 277-278): rho'_tt = laplacian p'; p'_tt = c^2 laplacian p'; also p'_t = -K_s div u', p'_tt = (K_s/rho_0) laplacian p'. Traveling-wave ansatz F(x - V t): (V^2 - c^2) F'' = 0 so V = +-c (p. 279).
- Velocity: u'_tt = c^2 grad(div u'); grad(div u') = laplacian u' + curl(curl u'); linear homogeneous inviscid model: d_t curl u' = 0 (p. 282). Displacement: rho_0 xi_tt = K_s grad(div xi); rho' = -rho_0 div xi; p' = -K_s div xi (p. 283).
- Characteristics: q = (p', u')^T, q_t + A q_x = 0, A = [[0, rho_0 c^2],[1/rho_0, 0]], lambda = +-c; Riemann variables w_+- = p' +- rho_0 c u', (d_t +- c d_x) w_+- = 0 (p. 284). Impedance Z = rho_0 c; right-running p' = Z u'; left-running p' = -Z u' (p. 285). Intensity I = p' u' = +-c E_a (E_a undefined on slide).
- Acoustic energy: E = (rho_0/2)|u'|^2 + p'^2/(2 rho_0 c^2); d_t E + div(p' u') = 0 (p. 287); E_k = rho_0 |u'|^2/2, E_c = p'^2/(2 K_s): d_t E_k = -div(p' u') + p' div u', d_t E_c = -p' div u' (p. 288).
- Sound speed numbers (p. 295): air rho = 1.2, K_s = 0.142 MPa, c = 343 m/s; water rho = 998, K_s = 2190 MPa, c = 1480 m/s; ratios ~830 (density), ~15,000 (stiffness), ~4.3 (speed). Temperature (p. 294): c = sqrt(gamma R T), dc/dT = c/(2T); dry air gamma ~ 1.4, R ~ 287 J/(kg K).
- Incompressible limit (p. 296): t_a/t_f = U/c = M; "singular, not simply substitution of c = infinity".
- Steady linearized potential flow (p. 297): (1 - M_inf^2) phi_xx + phi_yy = 0; elliptic for M_inf < 1, hyperbolic for M_inf > 1; sin(mu) = 1/M_inf.
- Nonlinear (p. 299): q_t + a(q) q_x = 0; dx/dt = a(q), dq/dt = 0; right-running isentropic simple wave in a perfect gas: u + c = c0 + (gamma + 1) u/2; viscous model u_t + u u_x = nu u_xx.

## 4. Derivation logic (chains and insight)

### 4.1 div V = (1/dV) D(dV)/Dt (pp. 42-46)
1. Material CV: fixed mass, boundary moves with V.
2. Surface element dS moves normal distance (V.n) Dt, adds signed volume (V.n) Dt dS.
3. Sum over S: Delta V = Dt closed int V.dS; divide by Dt: DV/Dt = closed int V.dS.
4. Divergence theorem: = int div V dV.
5. Shrink to dV: div V ~ uniform, so div V = (1/dV) D(dV)/Dt.
Insight: divergence is the rate of fractional volume change of a material element. Zero divergence preserves volume but not shape (u = ax, v = -ay).

### 4.2 Continuity (pp. 53-64)
Template used for mass, momentum, energy: [accumulation in fixed CV] + [net outward transport through S] = [sources]. Mass: no sources. Steps: stored mass int rho dV; outflow closed int rho V.dS; equate outflow to the rate of decrease; fixed V lets d/dt pass into the integrand; divergence theorem converts the surface term; arbitrary V (smooth integrand) forces the integrand to vanish pointwise. Insight: integral form is valid even when the interior flow is unknown; differential form is its local, pointwise equivalent.

### 4.3 Momentum (pp. 66-82)
Newton's law on a fixed CV: F = G + H (transport + accumulation). Momentum carried by mass flow rho V.dS is that mass flow times V, so it is a vector and need not be normal to the surface. Pressure acts on the fluid as -p dS (opposite to outward normal) so even a fluid at rest has nonzero surface pressure forces; converting -closed int p dS to -int grad p dV (p. 77) is the key to reaching the differential form. Insight: result is the pointwise force balance; "Euler" for inviscid, "Navier-Stokes" when viscous terms are modelled (not developed in this part until the molecular-transport section).

### 4.4 Energy (pp. 84-106)
First law B1 + B2 = B3. Heat enters volumetrically (rho q_dot) or across the surface (conduction/diffusion, lumped in Q_dot_viscous). Work comes from pressure (-p V.dS), body force (rho f.V) and viscous stress. Energy carried by flow is rho E V.dS with E = e + V^2/2. Pressure-work and energy-transport surface integrals combine into (rho E + p) V.dS, which is why enthalpy h = e + p/rho appears: rho E + p = rho (h + V^2/2). Insight: in compressible flow, density variation requires the energy equation to close the system (p. 84), and the flux-form is the basis for flux-based numerical schemes (p. 102).

### 4.5 Substantial derivative (pp. 108-119)
Follow a particle: dx/dt = u etc.; chain rule on rho(x(t), t) gives D/Dt = d/dt + V.grad. Local plus convective. Insight: acceleration a = DV/Dt includes (V.grad)V, nonzero in steady flow whenever velocity varies in space (e.g. a nozzle: a_x = u du/dx).

### 4.6 Conservative to nonconservative (pp. 121-132)
Product rule (div(rho V) = rho div V + V.grad rho), then generic identity d(rho f)/dt + div(rho f V) = rho Df/Dt after cancelling f times the continuity expression. Density terms in the momentum equation cancel using continuity; the same step transforms the energy equation (only the left side changes). Insight: same physics; conservative form emphasizes accumulation and flux (CFD), nonconservative emphasizes the moving element (Newton: mass times acceleration per unit volume).

### 4.7 Rotation and deformation (pp. 150-167)
Neighbouring particles: dV = (grad V) dx. Two perpendicular sides of an element rotate at dv/dx and -du/dy; their average is the rigid rotation omega_z = (1/2)(dv/dx - du/dy), their difference is the shear (dv/dx + du/dy). Generalizing: L = D + W, with D (symmetric) carrying strain (diagonal = extension, trace = div V, off-diagonal = half of engineering shear rate) and W (antisymmetric) carrying rotation (W dx = omega x dx). Examples show vorticity alone does not describe deformation (simple shear has both).

### 4.8 Circulation (pp. 169-178)
Circulation is a kinematic line integral. Stokes converts it into vorticity flux through any spanning surface, giving "circulation per area = normal vorticity" locally. Irrotational plus regular spanning surface gives Gamma = 0; but if the region is multiply connected, or has a singularity (potential vortex), the surface cannot lie in the irrotational region and Gamma can be nonzero. Insight: global circulation can exist without local vorticity: needed for lift on bodies.

### 4.9 Molecular transport (pp. 180-205)
Random molecular motion with equal mass exchange but unequal carried property (momentum, energy, species mass) yields net flux down the gradient (examples: p. 192 net 8 kg m/s; p. 193 net 60 J). Flux (vector or tensor) = -coefficient x gradient; divergence of flux = net outflow; storage changes by the imbalance. Combining gives d_t a = chi laplacian a. Mass has no relative flux in a mass-average frame because <c>_m = 0 by construction (p. 190), while momentum (second moment) and energy (third moment) do (p. 195). Random-walk argument gives chi ~ c_bar lambda and t ~ L^2/chi, so molecular diffusion is slow at large scales; turbulence stretches and folds to create steep small-scale gradients where diffusion can act (p. 205).

### 4.10 Laplacian view (pp. 207-249)
Laplacian = neighbour average minus centre (up to h^2/(2d)), trace of Hessian, net outward gradient flux per volume. One operator, three time behaviours: equilibrium (imbalance fixed by sources), diffusion (imbalance sets phi_t), waves (imbalance sets phi_tt). Pressure: take the divergence of the incompressible momentum equation: time and viscous terms vanish (div u = 0), leaving laplacian p = -rho (d_i u_j)(d_j u_i); using S and Omega gives rho(|omega|^2/2 - S:S) = 2 rho Q. Inversion through G = 1/(4 pi r) makes pressure nonlocal and boundary-dependent while its Laplacian is local. Velocity reconstruction from vorticity and the Helmholtz/projection pictures are the same elliptic-inversion idea. Green functions give causal point-response kernels for the three PDE types.

### 4.11 Waves from oscillators (pp. 251-263)
Single mass: restoring force gives acceleration, not velocity; inertia lets it overshoot. Coupling neighbours with springs gives the discrete Laplacian; inertial dynamics gives q_tt = c^2 q_xx, overdamped dynamics gives q_t = alpha q_xx. In a fluid, the "spring" is the pressure response to compression, "mass" is fluid density; feedback: compression, pressure increase, force -grad p', acceleration, new compression (p. 263).

### 4.12 Acoustic wave equation and speed (pp. 265-285)
Chain: (i) linearize continuity: rho'_t = -rho_0 div u'; (ii) linearize momentum: rho_0 u'_t = -grad p'; (iii) close with p' = c^2 rho' (isentropic, s' = 0; reasons: ideal inviscid smooth flow, T ds = de - (p/rho^2) d rho, Ds/Dt = 0; p. 271); (iv) differentiate (i) in time and use (ii): rho'_tt = laplacian p', hence p'_tt = c^2 laplacian p'; (v) travelling-wave substitution shows propagation speed is exactly +-c. Interpretation c^2 = K_s/rho_0 = stiffness/inertia. Perfect gas: c^2 = gamma R T (isentropic) vs RT (isothermal). Characteristic form (p. 284) gives right/left-running Riemann variables and impedance Z = rho_0 c.

### 4.13 Acoustic energy (pp. 286-288)
Analogue of oscillator energy: multiply momentum by u' and pressure equation by p'/(rho_0 c^2); add: d_t E + div(p' u') = 0. Energy flux p' u'; exchange between E_k and E_c via p' div u'. Insight: wave equation conserves an energy (hyperbolic), diffusion only dissipates a norm (p. 289).

### 4.14 Incompressible limit and nonlinear waves (pp. 296-299)
t_a/t_f = M. Low M means pressure adjusts essentially instantaneously (elliptic constraint, p. 296); at M_inf > 1 the steady potential equation turns hyperbolic (p. 297). Nonlinear transport q_t + a(q) q_x = 0 carries q along characteristics dx/dt = a(q): larger amplitudes move faster (steepening), viscosity regularizes (Burgers).

## 5. Dimensionless groups, regimes, scaling laws, constants (as given)

- Re = U L/nu (inertia vs viscous transport); Pe_T = U L/alpha; Pe_m = U L/D; Pr = nu/alpha; Sc = nu/D; Le = alpha/D; Pe_T = Re Pr; Pe_m = Re Sc; Le = Sc/Pr (p. 203). (Verified algebraically.)
- Diffusion time / advection time = U L/chi (p. 203).
- Diffusion length ~ sqrt(chi t) (p. 183) and, for heat, sqrt(alpha t) (pp. 216, 226); advection length U t; wave length c t (p. 217).
- chi ~ c_bar lambda (dilute gas); t_diff ~ L^2/chi (p. 202). Table: air momentum chi = 1.5e-5 m^2/s: 7 s (1 cm), 11 min (10 cm); air heat chi = 2.2e-5: 5 s, 8 min; water solute chi = 1e-9: 28 h, 116 days (checked: L^2/chi gives 6.7 s, 11.1 min, 4.5 s, 7.6 min, 27.8 h, 115.7 days).
- Mach number M = U/c = t_a/t_f (p. 296); Mach angle sin mu = 1/M_inf (p. 297).
- gamma = c_p/c_v; dry air gamma ~ 1.4, R ~ 287 J/(kg K) (p. 294); c = 343 m/s at room temperature (p. 294, marker near 20 C; consistent: sqrt(1.4 x 287 x 293) = 343).
- Air: rho 1.2 kg/m^3, K_s 0.142 MPa, c 343 m/s; water: rho 998, K_s 2190 MPa, c 1480 m/s (p. 295). Checks: sqrt(0.142e6/1.2) = 344; sqrt(2.19e9/998) = 1481; ratios 831, 15,400, 4.31.
- Isentropic: p rho^-gamma = const; K_s = gamma p (= 0.142 MPa for p = 1.013e5 Pa, gamma = 1.4: consistent). Isothermal c_T = sqrt(RT), isentropic c = sqrt(gamma R T), ratio sqrt(gamma).
- dc/dT = c/(2T) (p. 294).
- Damping ratio zeta = b/(2 sqrt(mK)); omega0 = sqrt(K/m) (p. 253). Wave period 2 pi/(c|k|) (p. 292).
- Diffusion Fourier mode time scale 1/(alpha k^2); wave 1/(c|k|) (p. 292).
- Gaussian: diffusion width sqrt(sigma^2 + 2 alpha t) (p. 216).
- Point heater: T - T_inf = P/(4 pi k r); G = 1/(4 pi r) (pp. 233-234).
- Pressure examples (p. 232): laplacian p = +-2 rho a^2.
- Regimes: diffusion (parabolic, dissipative, infinite formal speed but length sqrt(alpha t), pp. 224, 226, 290); waves (hyperbolic, finite speed c, ideal energy conserved); Poisson/Laplace (elliptic, global). Steady linearized potential flow: elliptic for M_inf < 1, hyperbolic for M_inf > 1, degenerate at M_inf = 1 (p. 297). The full Navier-Stokes system is not a single scalar PDE type (pp. 247-248).
- No Knudsen number or continuum-validity criterion is given in this part (p. 41 only says the molecular approach is needed when the continuum assumption fails).

## 6. Common pitfalls and subtle points the slides emphasize

1. Divergence is not speed; zero divergence does not mean no deformation (pp. 18, 21, 46).
2. Steady does not mean spatially uniform and does not mean zero acceleration (pp. 49, 113, 118-119). A steady field can still give DT/Dt = V.grad T != 0 (p. 115).
3. Streamlines use V at one fixed instant; pathlines integrate in time; streaklines connect different particles. They coincide only for steady flow (pp. 137, 140, 146-147).
4. Streamtube lateral surface: V.n = 0 "at the instant defined" (p. 142).
5. Only the normal velocity component carries mass across a surface; momentum carried by the flow need not be normal to the surface (pp. 54, 71).
6. Sign conventions: dS is the outward area vector; inflow contributes negatively; pressure force is -p dS; pressure work is positive at inlets (pp. 56, 69, 90).
7. Pressure forces can exist at zero velocity (p. 69); only the gradient of pressure matters for net force (p. 16, 77).
8. "Q_dot_viscous" in the energy equation represents heat crossing the boundary by conduction/diffusion, not viscous heating; viscous work is the separate W_dot_viscous (pp. 88, 92).
9. Gravity enters energy via body-force work, not as potential energy (p. 93).
10. The integral energy equation is total energy conservation, not separate kinetic or internal energy (p. 98).
11. Conservative vs nonconservative forms are equivalent only for smooth fields satisfying continuity (p. 131).
12. The factor 1/2 in omega = (1/2) curl V matters: vorticity = 2 omega (pp. 154, 158).
13. Irrotational does not mean undeformed (p. 157). Simple shear is rotational and deforming (p. 159). Vorticity alone does not describe deformation.
14. engineering shear strain rate eps_xy = 2 D_xy (p. 165).
15. Circulation sign: the textbook (Anderson) convention is clockwise positive, Gamma = -closed int V.ds, with a counterclockwise-oriented line integral (pp. 169-172); other texts omit the minus; stay consistent (p. 171). Earlier slides use no minus (pp. 26, 30).
16. Nonzero circulation does not mean closed circular particle paths (p. 170) and does not require local vorticity (p. 176-177).
17. Total mass has no molecular flux in the mass-average frame (p. 190). Species diffusion fluxes sum to zero (p. 191).
18. Viscous stress can exist without viscous acceleration (Couette flow: stress mu U/H, force zero) (p. 197). Newtonian viscous stress responds to deformation, not rigid rotation (p. 198).
19. A gradient can exist without local accumulation: linear T profile conducts but does not heat (pp. 189, 220). Steady state means zero net accumulation, not zero transport (p. 220).
20. The Laplacian measures imbalance relative to neighbours, not gradient magnitude; zero Laplacian does not mean zero Hessian (p. 213); a local max implies laplacian <= 0 but not conversely in several dimensions (p. 211).
21. The L^2 quantity decaying under diffusion is not necessarily physical energy (p. 289).
22. Pressure Laplacian is local, pressure is nonlocal; positive Laplacian does not imply a minimum (pp. 231, 236-238). Constant-density pressure is a constraint variable (p. 228). Periodic Poisson needs zero-mean source (p. 236).
23. Local vorticity cannot determine local velocity (p. 241).
24. Waves: the profile determines acceleration, so the field can still rise while its rate falls (p. 258); initial data needed: field and rate (p. 259).
25. The oscillator analogy 'dissipative vs inertial': same restoring force, different governing law (p. 254); coupled-drag model on p. 253 is only an analogy.
26. c^2 = (dp/drho)_s is first a thermodynamic derivative; it becomes the wave speed via the wave equation / travelling-wave substitution (pp. 271, 279).
27. Acoustic impedance relates p' to particle velocity, not to wave speed (p. 285). Particles move locally; disturbance travels (p. 257, 263).
28. Linear acoustics: pressure gradients do not generate vorticity (p. 282).
29. The incompressible limit is singular (p. 296). Not every hyperbolic PDE is second-order in time (p. 293).
30. Sound speed depends on temperature only for a perfect gas (p. 294).
31. Classification theorem (B^2 - AC) applies only to scalar second-order equations in two variables (p. 225); table entries "Boundary data required" etc. are for standard prototypes (p. 224 footnote).

## 7. Source issues (pointer)

The full register for this part (errors, notation clashes, extraction artifacts, items checked and fine) is in `source-issues.md`, section FM1. Row labels such as S2 or #7 in this file refer to that section.

**Known slide errors you must not repeat:** circulation sign changes between pp. 26, 30 (+closed-int V.dl) and pp. 169-178 (Gamma = -closed-int V.ds, clockwise positive): state the convention; omega means vorticity on some pages and angular velocity curl V/2 on pp. 154-167; E_a on p. 285 is the acoustic energy density E of p. 287; the solenoidal projector on p. 242 is u_s^ = (I - k k^T/|k|^2) u^ (extraction shows a stray 2).
