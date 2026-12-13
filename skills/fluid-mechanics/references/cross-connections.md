# Cross-connections, glossary and notation

How the six parts of S. Ji, *Fluid Mechanics: A Comprehensive Foundation* (`ji2027fluid`) fit together. Citations `[FMx p.N]` refer to slide numbers; details are in the part files.

---

## 1. The backbone

```
                FM1  conservation laws, kinematics, transport, PDE types, acoustics
               /     |                 |                      \
 inviscid,rho=c   inviscid,compr.   viscous Newtonian     random solutions of NS
      FM2            FM3                FM4                   FM5
 Bernoulli,       shocks, nozzles,   NS, BL theory,      statistics, cascade,
 potential flow   characteristics    heating, closures   closures, scalars
                        \                                   /
                         '------------  FM6  -------------'
                         compressible turbulence (shocklets, dilatation,
                         Kovasznay modes, equipartition)
```

FM1 is the common language. FM2 and FM3 are its inviscid limits (constant density and variable density). FM4 adds the viscous stress and the boundary layer. FM5 treats solutions of the incompressible NS equations as random fields. FM6 merges FM3's thermodynamics and waves with FM5's statistics.

## 2. Concept chains

### 2.1 Vorticity: from kinematics to vortex stretching
1. Definition and meaning: curl V = 2 x angular velocity; L = D + W, W dx = (xi/2) x dx [FM1 pp.154-166]. Irrotational does not mean undeformed [FM1 p.157].
2. Circulation and Stokes: Gamma = -int xi.n dS; global circulation without local vorticity (potential vortex) [FM1 pp.173-177].
3. Bernoulli across streamlines: grad B = rho V x omega; irrotational -> one Bernoulli constant everywhere [FM2 p.8]; irrotational + incompressible -> Laplace [FM2 p.35].
4. Crocco: V x omega = grad h0 - T grad s; curved shocks give streamline-dependent entropy, hence vorticity downstream [FM3 pp.572-575]; vortical singularity on cones at incidence [FM3 pp.743-748]; weak shocks generate entropy only at O((M^2 - 1)^3), which justifies potential (irrotational) transonic models [FM3 pp.862-868].
5. Viscous generation and transport: D omega/Dt = (omega.grad)V + nu lap omega; walls are vorticity sources; viscous force = -mu curl omega [FM4 pp.65-66]. Baldwin-Lomax uses |omega| as the shear measure [FM4 p.263].
6. Turbulence: enstrophy balance (1/2) dW/dt = <omega S omega> - nu<|grad omega|^2>; production requires negative derivative skewness (vortex stretching) [FM5 pp.446-447, 623]; eps = nu<omega^2> [FM5 p.398]; Q-criterion and pressure Poisson source (|omega|^2/2 - S:S) [FM1 pp.230-231; FM5 p.1241].
7. Compressible turbulence: solenoidal dissipation D_s = mu<|omega|^2> [FM6 p.67]; vortical Kovasznay mode [FM6 p.85]; vorticity amplification / baroclinic torque near shocklets [FM6 pp.200-208]. In linear acoustics pressure does not create vorticity [FM1 p.282].

### 2.2 Energy, entropy and shocks
1. Total-energy equation, h = e + p/rho and h0 [FM1 pp.97-104].
2. Steady adiabatic inviscid: h0 constant along streamlines; unsteady pressure changes h0 (rho Dh0/Dt = d_t p) [FM3 pp.557-559, 599-600].
3. Stagnation and sonic reference states; isentropic relations valid only for reversible adiabatic paths [FM3 pp.37, 164-184].
4. Shocks: conservation laws hold across the jump for any gas; entropy rises, T0 conserved, p0 lost [FM3 pp.188-203]; entropy is produced inside the thin shock by viscosity and conduction [FM3 p.200], whose structure FM4's dissipation Phi and entropy production describe [FM4 pp.79-81].
5. Viscous heating: Phi >= 0, recovery temperature, aerodynamic heating, stagnation-point heating [FM4 pp.16, 79, 192-219].
6. Turbulent cascade: eps is the mean of Phi/rho; the 4/5 law is the exact statement of constant flux [FM5 pp.398, 907].
7. Compressible turbulence: two reservoirs K and internal energy E exchange by pressure-dilatation P (reversible) and dissipation D (irreversible) [FM6 pp.64-71]; dilatational dissipation (4/3) mu <theta^2> [FM6 p.67]; shocklets are FM3 shocks born inside turbulence and obey the same Rankine-Hugoniot relations [FM6 pp.196-203].

### 2.3 Waves, characteristics and steepening
1. Oscillator -> chain of masses -> wave equation; c^2 = stiffness/inertia = K_s/rho0 [FM1 pp.251-273].
2. Linear acoustics, Riemann variables, impedance, acoustic energy [FM1 pp.277-288] = FM3 linear theory [FM3 pp.618-631].
3. Nonlinear: q_t + a(q) q_x = 0, u + c = c0 + (gamma+1)u/2 [FM1 p.299] -> finite waves, J+-, centered expansions, shock formation time [FM3 pp.632-690] -> shocklets in turbulence (same simple-wave argument) [FM6 p.196].
4. PDE type: elliptic / parabolic / hyperbolic [FM1 pp.223-225]; steady flow switches type at M = 1 [FM1 p.297; FM3 pp.513, 838]; Mach cone and zone of influence [FM3 pp.265-272].
5. Kovasznay decomposition into vortical, entropy and acoustic modes [FM5 pp.734-745; FM6 pp.79-91]; acoustic damping by viscosity and conduction B = 4nu/3 + (gamma-1)alpha [FM6 p.88].
6. Sound generated by turbulence: Lighthill analogy, U^8 law, efficiency ~ Ma^5 [FM5 pp.757-767]; acoustic vs pseudosound crossover k_c eta ~ M_t^3 [FM6 p.164].

### 2.4 Pressure: constraint versus thermodynamic variable
1. Incompressible: pressure is a Lagrange-multiplier-like constraint, lap p = 2 rho Q, nonlocal via G = 1/(4 pi r) [FM1 pp.228-238]; projection P = I - kk^T/k^2 [FM1 p.239].
2. Bernoulli recovers pressure from velocity in potential flow [FM2 pp.10, 42].
3. Compressible: pressure is a state variable carried by waves; the incompressible limit is singular, t_acoustic/t_flow = M [FM1 p.296].
4. BL: pressure imposed by the outer inviscid flow, dp/dy = 0 [FM4 pp.139-140].
5. Turbulence: pressure-velocity correlations vanish under isotropy; pressure statistics need a fourth-order closure (Millionshchikov / Batchelor) [FM5 pp.380, 405-421, 635-639]; pressure spectrum k^(-7/3) [FM5 p.1123].
6. Compressible turbulence: p = p_s (Poisson part, scales as M_s^2) + p_d (acoustic part, scales as M_d); equipartition F = 1; parameter D = M_d/M_s^2 [FM6 pp.110-113, 149-156, 252-259].

### 2.5 Decompositions (Helmholtz and friends)
- Velocity gradient: L = D + W [FM1 p.164] = S + Omega [FM4 p.32]; S = S' + (theta/3) I splits shear and bulk viscosity [FM4 pp.38-41; FM6 p.26].
- Velocity field: u = u_s + u_d, Fourier projectors; Biot-Savart reconstructs u_s from vorticity [FM1 pp.240-242] -> FM6 makes it the main tool (delta, chi, M_d, energy exchange) [FM6 pp.92-131].
- Isotropic tensors: longitudinal / transverse functions; solenoidal vs potential fields [FM5 pp.220-240]; FM6 uses the same R_L, R_N and notes the incompressible relation fails [FM6 p.9].
- Linear modes: Kovasznay vortical / entropy / acoustic [FM5 p.745; FM6 pp.79-91].
- Reynolds decomposition f = <f> + f' [FM5 p.41]; FM6 uses Reynolds fluctuation budgets [FM6 p.45].

### 2.6 Boundary layers to turbulence closures
1. Laminar BL: order-of-magnitude reduction, Blasius [FM4 pp.130-174].
2. Transition and turbulent BL: fuller profile, larger friction and heating, Re^(-1/5) correlations [FM4 pp.17-24, 245-257].
3. Eddy viscosity mu_T and mixing length (Prandtl), Baldwin-Lomax two-layer algebraic model, Pr_T = 1 [FM4 pp.47-48, 258-268].
4. FM5 explains why closures are needed: the unclosed moment hierarchy [FM5 pp.17, 649-664]; spectral eddy viscosities (Heisenberg), quasi-normal closures and their failure [FM5 pp.597-692]. The algebraic mu_T of FM4 is the engineering end of the same idea; FM5's local isotropy explains why small scales are universal but the eddy viscosity (set by large scales) is a flow property [FM4 p.47; FM5 pp.782, 797].
5. FM6's scaling hypothesis Q* = f(R_lambda, M_t, delta) is the compressible analogue of a closure parameterization [FM6 p.61].

### 2.7 Diffusion, Laplacian and scales
- Molecular diffusion time L^2/chi, Pr, Sc, Le [FM1 pp.201-203] -> thermal vs momentum BL thickness by Pr [FM4 p.118] -> turbulent scalar ranges by Pr (Batchelor scale eta Pr^(-1/2)) [FM5 pp.894, 937-945].
- Heat kernel and Fourier decay exp(-alpha k^2 t) [FM1 pp.243-246] -> final period of decay exp(-2 nu k^2 t) and 5-D radial heat equation [FM5 pp.470-483] -> Kovasznay vortical/entropy mode decay [FM6 pp.85-86].
- "Turbulence stretches and folds to create steep gradients where diffusion can act" [FM1 p.205] -> cascade [FM5 pp.21, 774-778].

### 2.8 Dimensionless groups across the course
| Group | Where | Role |
|---|---|---|
| Re | FM1 p.203; FM4 pp.82-93; FM5 pp.12, 570 | inertia/viscous; BL thickness ~ Re^(-1/2); scale separation L/eta ~ Re^(3/4) |
| M | FM1 p.296; FM3 throughout; FM4 p.86 | compressibility; PDE type; heating |
| M_t, M_d, delta | FM6 pp.56-60 | compressible turbulence state |
| Pr, Sc, Le, Pe | FM1 p.203; FM4 p.92; FM5 p.877 | diffusivity ratios; thermal BL; scalar ranges |
| gamma | FM3; FM4 p.87; FM6 | thermodynamics enters every compressible result |
| Cp | FM2 p.27; FM3 pp.309, 843 | pressure normalization |
| Re_lambda | FM5 p.580; FM6 p.54 | turbulence intensity of scale separation |

## 3. Glossary (short definitions; first-use page)

- **Adiabatic wall temperature T_aw**: wall temperature with zero heat flux [FM4 p.101].
- **Baldwin-Lomax**: two-layer algebraic eddy-viscosity model [FM4 pp.262-266].
- **Betchov inequality**: kinematic bound on derivative skewness vs flatness [FM5 p.263].
- **Bulk viscosity zeta (mu_b)**: resistance to volume change; Stokes hypothesis sets it to zero [FM4 p.41; FM6 p.27].
- **Choking**: mass flow fixed once the throat is sonic [FM3 pp.455-459].
- **Circulation**: line integral of tangential velocity [FM1 p.169].
- **Contact surface / slip line**: p and flow direction continuous; density, T, entropy jump [FM3 pp.351-352, 675].
- **Crocco's theorem**: links vorticity to entropy and h0 gradients [FM3 p.573].
- **Cumulant**: "connected" moment, vanishes when groups of points separate [FM5 pp.81, 96].
- **delta (compressible turbulence)**: u_d,rms/u_s,rms [FM6 p.58]. Not the BL thickness or flatness.
- **Dilatation theta**: div u [FM6 p.23; FM4 p.37].
- **Displacement thickness delta***: outward displacement of external streamlines [FM4 p.120].
- **Dissipation anomaly**: eps stays finite as nu -> 0 [FM5 p.1159; FM6 p.183].
- **Equipartition (acoustic)**: equal mean kinetic and potential acoustic energy, F = 1 [FM6 p.152].
- **Ergodicity**: time/space averages equal ensemble averages [FM5 pp.62, 138].
- **Fanno / Rayleigh flow**: constant-area flow with friction / heat addition [FM3 pp.214-247].
- **Hugoniot curve**: locus of downstream states for a given upstream state [FM3 p.207].
- **Inertial subrange**: L^-1 << k << eta^-1 [FM5 p.569].
- **Intermittency**: spatial/temporal burstiness of dissipation, anomalous exponents [FM5 pp.993-1093].
- **Kovasznay modes**: vortical, entropy, acoustic linear modes [FM5 p.734; FM6 p.79].
- **Loitsyanskii integral**: int r^4 B_LL dr, conserved only if R^4 H(R) -> 0 [FM5 pp.458-461].
- **Mach reflection**: irregular reflection when the reflected shock cannot turn the flow [FM3 pp.367-373].
- **Momentum thickness theta**: momentum-flux deficit; C_f = 2 theta(c)/c [FM4 pp.126, 174].
- **Pressure-dilatation**: <p'theta'>, reversible K-E exchange [FM6 pp.72-74].
- **Pseudosound**: compressible fluctuations slaved to vortical motion [FM6 p.163].
- **Q-criterion**: Q = (||Omega||^2 - ||S||^2)/2 [FM1 p.231].
- **Quasi-normal (Millionshchikov) closure**: zero fourth cumulant [FM5 pp.618-621].
- **Recovery factor r**: (T_aw - T_e)/(T0 - T_e) [FM4 p.201].
- **Reference temperature T***: property temperature that lets incompressible formulas approximate compressible BLs [FM4 p.194].
- **Reynolds conditions**: algebraic rules an averaging operator must satisfy [FM5 p.39].
- **Self-preservation**: statistics keep shape under time-dependent scales [FM5 p.502].
- **Shocklet**: transient small shock in turbulence [FM6 p.196].
- **Shock polar**: hodograph locus of downstream velocities [FM3 pp.314-323].
- **Streakline**: locus of particles that passed a point [FM1 p.145].
- **Substantial derivative**: rate following a fluid element [FM1 p.108].
- **Taylor hypothesis**: frozen turbulence, k1 = omega/U [FM5 pp.164, 841].
- **TSP equation**: transonic small-perturbation equation [FM3 p.873].

## 4. Notation table and conflicts

| Symbol | Meanings (part, page) | Advice |
|---|---|---|
| V, u | velocity: V in FM1 pp.1-182, FM2, FM3 parts, FM4; u from FM1 p.184 and in FM5/FM6; u also = x-velocity or normal velocity across a shock (FM3) | state which |
| omega | vorticity (FM1 pp.22-25, 208-242, 282; FM2 p.8; FM4 p.33; FM5; FM6); angular velocity = curl V/2 (FM1 pp.154-167, where vorticity is xi); angular frequency (FM1 pp.246, 274; FM5 spectra) | say "vorticity" explicitly |
| Gamma | circulation, +closed-int V.dl (FM1 pp.26, 30) vs -closed-int V.ds clockwise positive (FM1 pp.169-178); Gamma_ij spectral transfer (FM5 p.392); Gamma function | pick one sign and say it |
| theta | dilatation div u (FM4, FM6); momentum thickness (FM4 p.126); flow deflection angle (FM3); polar angle; temperature/scalar fluctuation (FM5); theta-scheme weight written vartheta (FM4 p.228) | context |
| delta | BL thickness (FM4); flatness (FM5 p.80); u_d/u_s ratio (FM6); Kronecker; shock-root selector in explicit theta-beta-M (FM3 p.300) | context |
| zeta | bulk viscosity (FM1 p.199, FM4); damping ratio (FM1 p.253); TSP/blunt-body coordinate (FM3 p.795); anomalous exponent zeta_p (FM5) | |
| lambda | second viscosity coefficient (FM4, FM6); Taylor microscale with three normalizations (FM5 pp.214, 441, 580); mean free path (FM1 p.202); eigenvalue | for lambda_Taylor use eps = 15 nu u'^2/lambda^2 |
| mu | dynamic viscosity; Mach angle (FM3); intermittency exponent (FM5) | |
| kappa | thermal conductivity (FM1 pp.187, 200; FM6); von Karman constant 0.4 (FM4 p.263); eddy conductivity (FM4 p.47); compressibility kappa_s (FM1 p.273) | |
| k | conductivity (FM1 p.218, FM4); wavenumber; spring constant (FM1 p.274); Boltzmann constant (FM3 p.26) | |
| K | kinetic energy (FM5, FM6); bulk modulus K_s (FM1); Corrsin integral (FM5 p.462); Clauser constant 0.0168 (FM4); transonic similarity parameter (FM3 p.879); exit-pressure parameter (FM3 p.466) | |
| D | strain-rate tensor (FM1 p.164); diffusivity (FM1 pp.191, 201); structure functions D_LL (FM5); dissipation <D> (FM6); pressure parameter D = M_d/M_s^2 (FM6 p.257); diaphragm ratio p4/p1 (FM3 p.676); drag | |
| E | total energy per mass (FM1 p.93); strain tensor (FM1 p.198); acoustic energy density (FM1 p.287); energy spectrum E(k) (FM5/FM6); internal-energy reservoir (FM6) | |
| e | internal energy per mass; local dissipation e (FM5 p.995) | |
| Q | heat per volume (FM1 p.200); Q-criterion (FM1 p.231; FM5 p.1241); volume flow rate (FM2) | |
| q | heat per mass (q_dot), heat flux (FM4 inconsistent, p.73 vs 28), dynamic pressure q_inf, B_LL(0) (FM5 p.384) | |
| q_dot | heat per unit mass per time (FM4 p.73) vs heat flux per area (FM4 pp.28, 74, 99) | |
| H | B_LL,L = <u_L^2 u_L'> (FM5) vs D_LNN increment function (FM5 p.345); total enthalpy elsewhere | |
| chi | scalar diffusivity (FM5 p.426); scalar dissipation 2 kappa<|grad theta|^2> (FM5 p.1124) or kappa<|grad theta|^2> (FM5 p.1247); dilatational energy fraction K_d/K (FM6); chi in explicit theta-beta-M (FM3 p.300) | check which before using Yaglom's coefficient |
| N | scalar dissipation kappa<|grad theta|^2> (FM5 p.916) | |
| R | specific gas constant; also universal constant (FM3 p.26, subscript lost); nose radius (FM4); correlation R_ij (FM6) | |
| M | Mach number; molecular weight (FM3 p.26); spectral moments M_p (FM5) | |
| c | sound speed (FM1, FM6) = a (FM3, FM5 section 13); chord length (FM4); peculiar velocity c_i (FM1 p.184) | a and c are the same physical quantity |
| f | body force per mass (FM1); friction coefficient (Fanning, FM3 p.236); Blasius function (FM4); longitudinal correlation f(r) (FM5, FM6) | Fanning f = Darcy/4 |
| alpha | thermal diffusivity; angle of attack (FM2 p.30, FM3); Novikov parameter (FM5 p.929); shock-PDF parameter (FM6) | |
| s | entropy; arc length; skewness (FM5); Reynolds-analogy factor (FM4 p.234, undefined) | |
| p0 | stagnation pressure (FM2, FM3) vs reference/background pressure (FM1, FM6) | |
| U | kinetic energy v^2 in the FM5 decay laws (FM5 pp.534-545: U ~ (t - t0)^(-10/7) is energy, rms velocity ~ (t - t0)^(-5/7)); rms velocity U' (FM5 p.580); velocity scale in Lighthill's U^8 law (FM5 pp.757-767); free-stream speed (FM4, FM6 R_L = UL/nu) | say whether a decay exponent refers to energy or rms velocity |
| C_p, B_p | pressure coefficient (FM2, FM3); FM5 pp.871-872: B_p = spectral constant (E_p = B_p rho^2 eps^(4/3) k^(-7/3)), C_p = structure-function constant (D_pp = C_p rho^2 eps^(4/3) r^(4/3)), B_p ~ 0.77 C_p; FM5 p.1123: C_p = spectral constant | name the constant (spectral or structure-function) |

## 5. Convention checklist before answering
1. Circulation sign (FM1).
2. omega = vorticity or angular velocity (FM1).
3. Fanning vs Darcy friction (FM3 Fanno flow).
4. Taylor microscale normalization (FM5 S4) and eps = 15 nu u'^2/lambda^2 (one-component u').
5. Scalar dissipation convention for Yaglom's law (FM5 S7): -(4/3) N r, -(2/3) chi r, or -(2/3) eps_theta r.
6. KH nonlinear-term factor (FM5 S2): use the factor-1 form with H = <u_L^2 u_L'>.
7. M_t three-component vs one-component rms (FM6: M_t = sqrt(3) u_rms/<c>).
8. Stokes hypothesis assumed or not (FM4, FM6).
9. Chapter numbers inside slides are the textbooks' (FM3 Anderson, FM4 Anderson-Cadou, FM5 Monin-Yaglom, FM6 Donzis Ch. 10).
10. Decay exponents: in FM5 pp. 534-545 U is the energy v^2 (U ~ (t - t0)^(-10/7)); the rms velocity decays as (t - t0)^(-5/7).
11. Pressure-spectrum constants: B_p (spectral) vs C_p (structure function) on FM5 pp. 871-872, but C_p (spectral) on FM5 p. 1123.

## 6. Glosario EN-ES (terminología para responder en español)

Usa estos términos en español y da el término inglés una vez entre paréntesis la primera vez que aparezca.

| English | Español |
|---|---|
| shock wave / normal shock / oblique shock | onda de choque / choque normal / choque oblicuo |
| expansion wave (Prandtl-Meyer) | onda de expansión (de Prandtl-Meyer) |
| boundary layer | capa límite |
| displacement / momentum thickness | espesor de desplazamiento / de cantidad de movimiento |
| skin friction (coefficient) | fricción superficial (coeficiente de fricción) |
| wall shear stress | esfuerzo cortante en la pared |
| bulk viscosity | viscosidad volumétrica (segunda viscosidad) |
| eddy viscosity / mixing length | viscosidad turbulenta / longitud de mezcla |
| stagnation (total) pressure / temperature | presión / temperatura de remanso (total) |
| stagnation point | punto de remanso |
| speed of sound | velocidad del sonido |
| nozzle / diffuser / throat | tobera / difusor / garganta |
| choked flow | flujo bloqueado (choked) |
| wind tunnel | túnel de viento |
| streamline / pathline / streakline | línea de corriente / trayectoria / línea de traza |
| substantial (material) derivative | derivada sustancial (material) |
| vorticity / circulation | vorticidad / circulación |
| strain-rate tensor | tensor de velocidad de deformación |
| velocity potential / stream function | potencial de velocidad / función de corriente |
| lift / drag | sustentación / resistencia (arrastre) |
| heat flux / heat transfer | flujo de calor / transferencia de calor |
| adiabatic wall temperature / recovery factor | temperatura de pared adiabática / factor de recuperación |
| aerodynamic heating | calentamiento aerodinámico |
| Reynolds analogy | analogía de Reynolds |
| contact surface / slip line | superficie de contacto / línea de deslizamiento |
| shock tube | tubo de choque |
| characteristics / Riemann invariants | características / invariantes de Riemann |
| small-perturbation equation | ecuación de pequeñas perturbaciones |
| ensemble average | promedio de conjunto (estadístico) |
| correlation / structure function | correlación / función de estructura |
| energy spectrum | espectro de energía |
| dissipation rate | tasa de disipación |
| energy cascade / inertial range | cascada de energía / rango inercial |
| Taylor microscale / Kolmogorov scale | microescala de Taylor / escala de Kolmogorov |
| closure (problem) | (problema de) cierre |
| self-preservation / self-similarity | autopreservación / autosemejanza |
| decay (of turbulence) | decaimiento (de la turbulencia) |
| passive scalar | escalar pasivo |
| pair dispersion | dispersión de pares |
| intermittency | intermitencia |
| dilatation / dilatational dissipation | dilatación / disipación dilatacional |
| solenoidal / dilatational component | componente solenoidal / dilatacional |
| pressure-dilatation | correlación presión-dilatación |
| turbulent Mach number | número de Mach turbulento |
| shocklet | *shocklet* (microchoque); se suele dejar en inglés |
| pseudosound | pseudosonido |
