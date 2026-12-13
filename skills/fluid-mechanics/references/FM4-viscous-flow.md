# FM4 - Viscous Flow and Boundary Layers (reference)

Course: S. Ji, *Fluid Mechanics: A Comprehensive Foundation*, Part Four (273 slides), https://divelab.github.io/fluid/ (BibTeX `ji2027fluid`). Follows Anderson and Cadou, *Fundamentals of Aerodynamics*, 7th ed. (viscous chapters; "Section 15.3", "Chapter 18" etc. inside the slides are textbook numbers).

**Citation rule.** "(p. N)" = slide N of Part Four; cite as `[FM4 p.N]`. "slide-given" = empirical constant quoted from the slides. Tags (as defined in `SKILL.md`): untagged = checked against the slide text; [verified] = also re-derived or recomputed; [reconstructed] = garbled or wrong on the slide, standard / consistent form supplied; [slide-given] = quoted as printed, not independently checked.

**Self-test.** Questions with answers for this part are in `self-test.md` (section FM4).

**Use this file for:** no-slip, wall shear, separation, skin-friction vs pressure drag, laminar vs turbulent, transition; Newtonian stress tensor (mu, lambda, bulk viscosity zeta, Stokes hypothesis, mechanical vs thermodynamic pressure); Navier-Stokes derivation, vorticity form and vorticity transport; viscous energy equation, dissipation Phi, entropy production; similarity parameters (gamma, M, Re, Pr); boundary-layer thicknesses (delta, delta*, theta), order-of-magnitude derivation of the BL equations; Blasius; compressible flat plate, recovery factor, Reynolds analogy; reference-temperature and Meador-Smart methods; stagnation-point heating (q_w ~ R^-1/2); nonsimilar finite-difference marching; turbulent flat-plate correlations; eddy viscosity, mixing length and the Baldwin-Lomax model.

**Ten results to know cold**
1. tau = 2 mu S + lambda theta I = 2 mu (S - theta I/3) + zeta theta I, zeta = lambda + 2mu/3; Stokes zeta = 0 (p. 41).
2. Incompressible NS: dV/dt + (V.grad)V = -grad p/rho + nu lap V; div tau = -mu curl omega (pp. 62-65).
3. D omega/Dt = (omega.grad)V + nu lap omega (p. 66).
4. Phi = 2 mu S':S' + zeta theta^2 >= 0; entropy production Phi/T + k|grad T|^2/T^2 >= 0 (pp. 79-81).
5. BL equations: d(rho u)/dx + d(rho v)/dy = 0; rho u u_x + rho v u_y = -dp_e/dx + d/dy(mu u_y); dp/dy = 0 (p. 142).
6. Blasius 2f''' + f f'' = 0, f''(0) = 0.332; c_f = 0.664/sqrt(Re_x), C_f = 1.328/sqrt(Re_c) (pp. 167-172).
7. delta = 5.0x/sqrt(Re_x), delta* = 1.72x/sqrt(Re_x), theta = 0.664x/sqrt(Re_x) (pp. 173-174).
8. Recovery factor r = sqrt(Pr) (laminar), Pr^(1/3) (turbulent); Reynolds analogy C_H/c_f = Pr^(-2/3)/2 (pp. 192, 201).
9. Turbulent plate: delta = 0.37x/Re_x^(1/5), C_f = 0.074/Re_c^(1/5) (pp. 246-248).
10. Baldwin-Lomax inner mu_T = rho l^2 |omega|, l = kappa y [1 - exp(-y+/A+)], kappa = 0.4, A+ = 26 (p. 263).

## 1. Map of the part

| Slide-chapter | Section | Pages | Content |
|---|---|---|---|
| Front matter | Purpose, AI disclosure, outline | 1-4 | Not technical |
| Ch 1 Fundamental principles | Introduction (inviscid to viscous) | 5-7 | d'Alembert paradox; what viscosity adds |
| | Qualitative aspects | 8-24 | Shear and no-slip (9-10); adverse pressure gradient and separation (11-14); D_f, D_p (15); dissipation and heating (16); laminar vs turbulent (17-20); transition and Re_cr (21-24) |
| | Viscosity and thermal conduction | 25-48 | Transport origin (25-30); kinematics of G, S, Omega (31-40); Newtonian stress tensor (41-46); eddy viscosity and mixing length (47-48) |
| | Navier-Stokes equations | 49-66 | Element derivation (49-57); stress substitution (58-61); incompressible NS (62-64); vorticity form (65-66) |
| | Viscous flow energy equation | 67-81 | Element first law (67-78); dissipation Phi (79-80); entropy (81) |
| | Similarity parameters | 82-93 | Nondimensionalization: gamma, M, Re, Pr |
| | Solutions: preliminary discussion | 94-102 | Three solution routes; rotational flow; no-slip; thermal BCs |
| | Summary | 103-109 | Recap |
| Ch 2 Intro to boundary layers | Outline and Introduction | 110-114 | Prandtl 1904 |
| | BL properties | 115-129 | delta, delta_T, tau_w, q_w, delta*, theta, effective body |
| | BL equations | 130-143 | Order-of-magnitude derivation (130-140); energy (141); closed system (142-143) |
| | How to solve; Summary | 144-152 | Classical vs numerical; recap |
| Ch 3 Laminar BLs | Outline; Intro | 153-157 | |
| | Incompressible flat plate (Blasius) | 158-174 | Similarity, f''(0)=0.332, c_f, C_f, delta, delta*, theta |
| | Compressible flat plate | 175-193 | Total enthalpy, (Cf'')'+ff''=0, coupled g equation, Mach/wall effects, recovery factor, Reynolds analogy |
| | Reference temperature method | 194-204 | T*, Meador-Smart, heat transfer |
| | Stagnation-point heating | 205-219 | Similarity ODEs, cylinder/sphere correlations, q_w ∝ R^(-1/2) |
| | Arbitrary bodies: finite difference | 220-234 | Nonsimilar transform, theta-weighted FD, marching |
| | Summary | 235-239 | |
| Ch 4 Turbulent BLs | Outline; Intro | 240-244 | |
| | Flat-plate results | 245-257 | delta, C_f, compressibility, reference T*, drag comparisons, transition importance |
| | Turbulence modeling | 258-268 | Eddy viscosity, algebraic models, Baldwin-Lomax, Pr_T |
| | Final comments | 269-270 | Hydrogen-bubble visualization |
| End | References, thanks | 271-273 | |

Dependencies:
- Kinematics (31-40) leads to the Newtonian stress tensor (41-42), then to NS (49-66), where the energy equation (67-81) and Phi (79) build on the same stress tensor.
- NS plus energy (78) are nondimensionalized (82-93) to give the similarity parameters. The same nondimensional x-momentum equation (87) is the starting point of the BL scaling (130-137).
- The BL equations (142) are the basis of all of Ch 3. Blasius (158-174) is the incompressible special case. The compressible flat plate (175-193) adds energy coupling. The reference temperature method (194-204) is a shortcut that reuses Blasius with T*. Stagnation-point flow (205-219) is the second similarity case. Nonsimilar flow (220-234) generalizes both by keeping the xi-dependence.
- Ch 4 (245-257) reuses the Blasius forms with different exponents and the T* method (251-255). The eddy-viscosity idea (47-48, 259) enters through mu -> mu + mu_T in the BL momentum equation (260).
- Displacement thickness (120-125) feeds the effective-body iteration (123-124). Momentum thickness (126-129) links to drag through C_f = 2 theta(c)/c (174).

---

## 2. Core concepts and definitions

- **No-slip** (p. 9, 98): velocity of fluid at a solid wall equals the wall velocity (u=v=w=0 on a stationary wall). Inviscid flow only needs flow tangency (v_n=0). T = T_w at the wall (p. 99).
- **Wall shear stress** (p. 10, 13): tau_w = mu (dV/dn)|_w. Separation point: (dV/dn)_w = 0, so tau_w = 0 (p. 13). Reversed flow gives a negative gradient.
- **Adverse pressure gradient** (p. 11-12): dp/ds > 0 in the flow direction. It decelerates low-momentum near-wall fluid and can reverse it, which causes separation.
- **Skin-friction drag D_f** is the streamwise component of integrated wall shear. **Pressure (form) drag D_p** comes from the separation-modified pressure distribution. 2D: profile drag = D_f + D_p. 3D: parasite drag = D_f + D_p (p. 15).
- **Viscous dissipation** (p. 16, 79-80): irreversible conversion of mechanical energy to internal energy. It is the cause of aerodynamic heating.
- **Laminar vs turbulent** (p. 17-20): turbulent mixing brings outer momentum to the wall. The mean profile is fuller, tau_w and q_w are larger, and the BL resists separation better. Slender bodies (D_f >> D_p) prefer laminar flow. Blunt bodies (D_p >> D_f) may prefer turbulent flow.
- **Transition** (p. 21-24): modeled as a single point x_cr, with Re_cr ≈ 5×10^5 (slide-given, approximate, non-universal).
- **Newton's law of viscosity** (p. 26): tau_yx = mu du/dy. **Fourier's law** (p. 28): q_y = -k dT/dy, 3D q = -k grad T.
- **Velocity gradient tensor** G_ij = dV_i/dx_j (p. 31). G = S + Omega (p. 32). S = strain rate (symmetric), Omega = rotation (antisymmetric). Vorticity omega = curl V, local angular velocity = omega/2 (p. 33).
- **Volumetric strain rate** theta = tr S = div V (p. 35, 37). **Deviatoric strain** S' = S - (theta/3) I (p. 38).
- **Shear viscosity mu** governs shape change. **Bulk viscosity zeta** governs volume change (p. 41). **Second coefficient lambda**, with zeta = lambda + (2/3) mu (p. 41). **Stokes' hypothesis**: zeta = 0, i.e. lambda = -2mu/3 (p. 41, 42).
- **Thermodynamic vs mechanical pressure** (p. 45): p_m = -tr(sigma)/3 = p - zeta theta.
- **Eddy viscosity** (p. 47-48, 259): mu_eff = mu + mu_T, k_eff = k + k_T. These are flow properties, not fluid properties.
- **Material derivative** D/Dt = d/dt + V·grad (p. 55, 61, 76).
- **Dynamic similarity** (p. 82, 88, 93): same nondimensional solution in geometrically similar flows when gamma, M∞, Re∞, Pr∞ match.
- **Prandtl number** Pr = mu c_p/k = nu/alpha (p. 92).
- **Boundary layer** (p. 111-112): thin viscous region of thickness delta << c at high Re. **delta**: u = 0.99 u_e (p. 116). **delta_T**: T = 0.99 T_e as printed (p. 117; see source-issue register).
- **Displacement thickness** delta* = ∫(1 - rho u/(rho_e u_e)) dy (p. 120). **Momentum thickness** theta = ∫(rho u/(rho_e u_e))(1 - u/u_e) dy (p. 126). **Effective body** = body + delta* (p. 123).
- **Self-similar solution** (p. 170): profiles collapse onto one curve in the similarity variable.
- **Recovery factor** r = (T_aw - T_e)/(T_0 - T_e) (p. 201). **Adiabatic wall temperature** T_aw: the wall temperature at which dT/dy|_w = 0 (p. 101).
- **Reference temperature T*** (p. 194): temperature at which properties are evaluated so that incompressible formulas approximate the compressible result.
- **Newtonian impact theory** (p. 215): C_p = 2 cos²(phi).

---

## 3. Key equations sheet (verified)

### 3.1 Kinematics and stress

| # | Equation | Assumptions | Page |
|---|---|---|---|
| E1 | G = ∇V, G_ij = ∂V_i/∂x_j; S = (G+G^T)/2; Ω = (G−G^T)/2 | none | 31-32 |
| E2 | Ω = ½[[0, u_y−v_x, u_z−w_x],[v_x−u_y, 0, v_z−w_y],[w_x−u_z, w_y−v_z, 0]]; ω = (w_y−v_z, u_z−w_x, v_x−u_y); Ω = ½[[0,−ω_z,ω_y],[ω_z,0,−ω_x],[−ω_y,ω_x,0]] | | 33 |
| E3 | S_ij = ½(∂V_i/∂x_j + ∂V_j/∂x_i); θ = tr S = ∇·V = (1/dV) D(dV)/Dt | | 35, 37 |
| E4 | S = S' + (θ/3)I, S' = S − (θ/3)I, tr S' = 0 | | 38 |
| E5 | **τ = 2μS + λθI** | isotropic Newtonian | 41 |
| E6 | **τ = 2μ(S − θI/3) + ζθI, ζ = λ + (2/3)μ** | same | 41 |
| E7 | τ_xx = 2μ(u_x − θ/3) + ζθ (similarly yy, zz) | | 41 |
| E8 | Explicit τ: normal 2μu_x + λθ etc.; shear τ_xy = τ_yx = μ(u_y+v_x), τ_yz = τ_zy = μ(v_z+w_y), τ_xz = τ_zx = μ(u_z+w_x) | | 36, 42, 107 |
| E9 | Stokes' hypothesis ζ = 0, λ = −(2/3)μ; incompressible θ=0: τ = 2μS = μ(G+G^T) | | 41-42 |
| E10 | σ = −pI + τ; traction t = σn; t_n = (nᵀσn)n; t_s = σn − t_n | | 42-44 |
| E11 | p_m = −tr(σ)/3 = p − ζθ (uses tr τ = 3ζθ) | | 45 |
| E12 | Worked examples: rigid rotation V=(−ay,ax,0) gives S=0, ω=(0,0,2a), no viscous stress. Planar extension V=(ax,−ay,0) gives θ=0, τ_xx=2μa, τ_yy=−2μa, τ_zz=0. Uniform expansion V=a(x,y,z) gives θ=3a, S'=0, τ=3ζaI | | 34, 39, 40 |
| E13 | Eddy: μ_eff=μ+ε, k_eff=k+κ; Prandtl: ε = ρl²\|∂u/∂y\|; κ = ε c_p | slide notation; BL-dominated shear | 47-48 |

### 3.2 Governing equations (3-D, no body force)

| # | Equation | Page |
|---|---|---|
| G1 Continuity | ∂ρ/∂t + ∇·(ρV) = 0 | 78 |
| G2 Momentum | ρ DV/Dt = −∇p + ∇·τ. Component form ρDu/Dt = −∂p/∂x + ∂τ_xx/∂x + ∂τ_yx/∂y + ∂τ_zx/∂z, etc. | 56-59, 61, 106 |
| G2' With constitutive law | ρ DV/Dt = −∇p + ∇·{μ[∇V+(∇V)^T] + λ(∇·V)I} | 59 |
| G3 Incompressible, const μ | ∂V/∂t + (V·∇)V = −∇p/ρ + ν∇²V, ∇·V = 0 (uses ∇·τ = μ[∇²V + ∇(∇·V)], p. 63) | 62-64 |
| G4 Vorticity form of viscous force | ∇·τ = −μ∇×ω (incompressible, const μ) | 65 |
| G5 Vorticity transport | Dω/Dt = (ω·∇)V + ν∇²ω; 2-D: Dω_z/Dt = ν∇²ω_z | 66 |
| G6 Energy | ρ D/Dt(e + V²/2) = ρq̇ + ∇·(k∇T) − ∇·(pV) + ∇·(τ·V) | 77-78, 108 |
| G7 Dissipation | Φ = τ:∇V = τ:S = 2μ S':S' + ζθ² ≥ 0 (μ, ζ ≥ 0); τ:Ω = 0 | 79 |
| G8 Work split | ∇·(τ·V) = V·(∇·τ) + Φ; KE equation gets −Φ, internal-energy equation +Φ | 80 |
| G9 Entropy | ρDs/Dt = −∇·(q/T) + σ_s, σ_s = Φ/T + k\|∇T\|²/T² ≥ 0; requires μ, ζ, k ≥ 0 | 81 |

Note: q̇ is "heat per unit mass per unit time" in G6 (p. 73). The same symbol is a heat flux per area on pp. 28, 74, 99 (see register).

### 3.3 Similarity (steady 2-D compressible)

| # | Equation | Page |
|---|---|---|
| S1 | Dimensionless x-momentum: ρ'u'∂u'/∂x' + ρ'v'∂u'/∂y' = −(1/(γM∞²))∂p'/∂x' + (1/Re∞)∂/∂y'[μ'(∂u'/∂y'+∂v'/∂x')] (the slide uses the "simplified" form with only the y-derivative viscous term) | 83-87 |
| S2 | p∞/(ρ∞V∞²) = 1/(γM∞²) (from a∞² = γp∞/ρ∞); μ∞/(ρ∞V∞c) = 1/Re∞ | 86 |
| S3 | V∞²/(c_vT∞) = γ(γ−1)M∞²; p∞/(ρ∞c_vT∞) = γ−1; μ∞V∞/(ρ∞c c_vT∞) = γ(γ−1)M∞²/Re∞; k∞/(ρ∞V∞c c_v) = γ/(Pr∞Re∞). I checked these algebraically: all correct. | 91 |
| S4 | Pr = μc_p/k = ν/α; air ≈ 0.71 (nearly constant to about 600 K) | 92 |

### 3.4 Boundary-layer definitions and equations

| # | Equation | Assumptions | Page |
|---|---|---|---|
| B1 | δ: u(x,δ)=0.99u_e; δ_T: T(x,δ_T)=0.99T_e (as printed) | | 116-117 |
| B2 | Pr=1: δ_T=δ; Pr>1: δ_T<δ; Pr<1: δ_T>δ (air: δ_T>δ) | laminar, qualitative | 118 |
| B3 | δ* = ∫₀^∞ (1−ρu/(ρ_eu_e)) dy; ρ_eu_eδ* = ∫(ρ_eu_e−ρu)dy | | 120-122 |
| B4 | θ = ∫₀^∞ (ρu/(ρ_eu_e))(1−u/u_e) dy; ρ_eu_e²θ = ∫ρu(u_e−u)dy | | 126-128 |
| B5 | Scalings: ∂/∂x~1/c, ∂/∂y~1/δ; ε=δ/c; continuity gives v'=O(ε); both convective terms O(1); ∂/∂y'(μ'∂u'/∂y') = O(ε⁻²); needs 1/Re = O(ε²) | steady 2-D, δ<<c, Re>>1 | 130-136 |
| B6 | Continuity: ∂(ρu)/∂x + ∂(ρv)/∂y = 0 | | 142 |
| B7 | x-momentum: ρu u_x + ρv u_y = −dp_e/dx + ∂/∂y(μ u_y) | thin BL | 137, 142 |
| B8 | y-momentum: ∂p/∂y = 0, so p = p_e(x) | γM∞² = O(1); "not always valid at extreme hypersonic M" | 139-140 |
| B9 | Energy: ρu h_x + ρv h_y = ∂/∂y(k T_y) + u dp_e/dx + μ u_y² | | 141-142 |
| B10 | Closure: p=ρRT, h=c_pT, μ(T), k(T). BCs: u=v=0, T=T_w at y=0; u→u_e, T→T_e at ∞ | calorically perfect gas | 143, 152 |
| B11 | c_f = τ_w/(½ρ_eu_e²) | | 148 |

### 3.5 Blasius (incompressible laminar flat plate)

| # | Equation | Page |
|---|---|---|
| L1 | u u_x + v u_y = ν u_yy; dp_e/dx=0, u_e=V∞ | 158 |
| L2 | η = y√(V∞/(νx)); ψ = √(νxV∞) f(η); u = V∞f'; v = ½√(νV∞/x)(ηf'−f) | 160-164 |
| L3 | u_x = −V∞ηf''/(2x); u_y = V∞√(V∞/(νx)) f''; u_yy = (V∞²/(νx)) f''' | 165 |
| L4 | **2f''' + ff'' = 0**; f(0)=f'(0)=0, f'(∞)=1; shooting gives **f''(0) ≈ 0.332** | 167-169 |
| L5 | c_f = 2f''(0)/√Re_x = **0.664/√Re_x** | 171, 236 |
| L6 | C_f = (1/c)∫c_f dx = **1.328/√Re_c** (verified: ∫x^(-1/2) dx = 2√c) | 172 |
| L7 | **δ = 5.0x/√Re_x** (f'≈0.99 at η≈5); **δ* = 1.72x/√Re_x**; **θ = 0.664x/√Re_x** | 173-174, 237 |
| L8 | δ*≈0.34δ; θ≈0.39δ*; θ≈0.13δ; C_f = 2θ(c)/c | 173-174 |

### 3.6 Compressible laminar flat plate

| # | Equation | Page |
|---|---|---|
| C1 | Total enthalpy h_0 = h + u²/2 (v<<u). Total-enthalpy equation: ρu ∂h_0/∂x + ρv ∂h_0/∂y = ∂/∂y[(μ/Pr)∂h_0/∂y + (1−1/Pr)μu ∂u/∂y]; for Pr=1 the second term vanishes. Zero pressure gradient, calorically perfect gas | 178-181 |
| C2 | Similarity (as printed): ξ = ρ_eμ_eu_e x (no radical); η = (u_e/√(2ξ))∫₀^y ρ dy; ψ = √(2ξ) f; f'=u/u_e; g=h_0/(h_0)_e | 182 |
| C3 | (Cf'')' + ff'' = 0, C = ρμ/(ρ_eμ_e) | 183 |
| C4 | (Cg'/Pr)' + fg' + (u_e²/(h_0)_e)[(1−1/Pr)Cf'f'']' = 0 | 184 |
| C5 | u_e²/(h_0)_e = 2(γ−1)M_e²/(2+(γ−1)M_e²) [verified] | 185 |
| C6 | BCs: f(0)=f'(0)=0, f'(∞)=1; g(0)=g_w=c_pT_w/(h_0)_e, g(∞)=1; adiabatic: T_y\|_w=0 (g'(0)=0 in the later form, p. 225) | 186 |
| C7 | h_aw = h_e + r u_e²/2; laminar r=√Pr; T_aw = T_e + r(T_0−T_e); turbulent r≈Pr^(1/3) | 192, 201, 253 |
| C8 | C_H = q̇_w/(ρ_eu_e(h_aw−h_w)); Reynolds analogy C_H/c_f = ½Pr^(−2/3) (laminar flat plate) | 192 |
| C9 | Compressibility corrections: C_f = (1.328/√Re_c)F(M_e,Pr,T_w/T_e); δ = (5x/√Re_x)G(...); F, G not given on the slides | 191, 238 |

### 3.7 Reference temperature

| # | Equation | Page |
|---|---|---|
| R1 | T*/T_e = 1 + 0.032M_e² + 0.58(T_w/T_e−1) (Rubesin-Johnson / Eckert; slide-given) | 196 |
| R2 | ρ* = p_e/(RT*); μ* from Sutherland (μ*/μ_ref = (T*/T_ref)^(3/2)(T_ref+110)/(T*+110)); Re_x* = ρ*u_e x/μ* | 197 |
| R3 | c_f* = 0.664/√Re_x*; C_f* = 1.328/√Re_c*; D_f = ½ρ*u_e²S C_f* per side | 195, 198 |
| R4 | C_H* = 0.332(Pr*)^(−2/3)/√Re_x*; q̇_w = 0.332ρ*u_e c_p(T_aw−T_w)/(√Re_x*(Pr*)^(2/3)) | 199-200 |
| R5 | Meador-Smart laminar: T*/T_e = 0.45 + 0.55T_w/T_e + 0.16 r((γ−1)/2)M_e², r=√Pr* | 203 |
| R6 | Turbulent Meador-Smart: T*/T_e = ½(1+T_w/T_e) + 0.16r((γ−1)/2)M_e², r≈Pr^(1/3) | 253 |
| R7 | Example numbers, laminar supersonic plate: numerical 5026 N, T* method 4976 N (about 1%), Meador-Smart 5008 N (about 0.4%) | 202, 204 |

### 3.8 Stagnation-point heating

| # | Equation | Page |
|---|---|---|
| H1 | u_e=0, T_e=T_0; τ_w=0 at the stagnation point | 205-206 |
| H2 | 2-D similarity: ξ=∫₀^x ρ_eμ_eu_e dx; η=(u_e/√(2ξ))∫ρ dy; g=h/h_e | 208 |
| H3 | 2-D: (Cf'')' + ff'' = (f')² − g; (Cg'/Pr)' + fg' = 0 | 209 |
| H4 | Axisymmetric: ξ=∫ρ_eμ_eu_e r² dx; η=(u_e r/√(2ξ))∫ρ dy; (Cf'')'+ff'' = ½[(f')²−g]; energy unchanged | 212 |
| H5 | Cylinder: q̇_w = 0.57 Pr^(−0.6)(ρ_eμ_e)^(1/2)(du_e/dx)^(1/2)(h_aw−h_w) | 211 |
| H6 | Sphere: q̇_w = 0.763 Pr^(−0.6)(ρ_eμ_e)^(1/2)(du_e/dx)^(1/2)(h_aw−h_w). The slide prints Pr^(−0.65); Anderson's correlation uses −0.6 for both cylinder and sphere, so use −0.6 and mention the discrepancy (about 80%, see `source-issues.md`) | 213 |
| H7 | Newtonian: C_p=2cos²φ; p_e = p∞ + 2q∞cos²φ; Euler dp_e = −ρ_eu_e du_e | 215 |
| H8 | (du_e/dx)_s² = 4q∞/(ρ_eR²); with q∞=(p_e−p∞)/2 at the stagnation point: (du_e/dx)_s = (1/R)√(2(p_e−p∞)/ρ_e) [verified] | 217-218 |
| H9 | **q̇_w ∝ R^(−1/2)**: 4× nose radius gives half the heating | 218-219 |

### 3.9 Nonsimilar and numerical (p. 220-233)

- ξ, η as in H2. f and g depend on (ξ,η) (p. 221-222).
- Transformed momentum [reconstructed from the legible print on p. 223]: (Cf'')' + ff'' = (2ξ/u_e)[(f')² − ρ_e/ρ] du_e/dξ + 2ξ[f' ∂f'/∂ξ − f'' ∂f/∂ξ]. At the stagnation point (2ξ/u_e)du_e/dξ = 1 and ρ_e/ρ = g, which gives H3 [consistency check mine].
- Transformed energy (p. 224, as printed): (Cg'/Pr)' + fg' = 2ξ[f' ∂g/∂ξ + (f'g/h_e)∂h_e/∂ξ − g' ∂f/∂ξ] + (ρ_eu_e/(ρh_e)) f' du_e/dξ − C(u_e²/h_e)(f'')². I did not re-derive this one. It is internally consistent with the sign of the dissipation term.
- Grid ξ_i = iΔξ, η_j = jΔη; forward difference in ξ (p. 226-227). Weighted θ-scheme (ϑ in the slides, unrelated to the momentum thickness θ) (p. 228-229): ϑ=0 explicit; 0<ϑ≤1 implicit; ϑ=½ Crank-Nicolson; ϑ=1 fully implicit; block-tridiagonal systems (p. 230-231).
- Wall gradient, second-order one-sided: (∂u/∂y)_w ≈ (−3u₁ + 4u₂ − u₃)/(2Δy) (p. 233).

### 3.10 Turbulent flat plate and Baldwin-Lomax

| # | Equation | Page |
|---|---|---|
| T1 | δ_turb = 0.37x/Re_x^(1/5) (∝x^(4/5)); δ_lam ∝ x^(1/2) | 246-247 |
| T2 | C_f,turb = 0.074/Re_c^(1/5); C_f,lam = 1.328/Re_c^(1/2); ratio = (0.074/1.328)Re_c^(3/10) = 0.0557Re_c^(3/10) [verified; I get ≈7 at Re_c=10⁷, my illustration] | 248-249 |
| T3 | Turbulent T* method: same T* as R1, μ*=μ(T*), C_f* = 0.074/(Re_c*)^(1/5); about 20% off compressible BL result | 251-252 |
| T4 | Meador-Smart local c_f = 0.02296/Re_x^0.139; average C_f = 0.02296/(1−0.139)/Re_c^0.139 = 0.02667/Re_c^0.139 [verified] | 254 |
| T5 | Supersonic example: compressible BL 65,400 N; original T* 51,890 N (−20.7%); Meador-Smart 56,140 N (−14.2%) (my percentages) | 255 |
| T6 | D_turb/D_lam ≈ 7.7 (lower velocity), ≈ 13 (supersonic) | 256 |
| T7 | BL momentum with eddy viscosity: ρuu_x + ρvu_y = −dp/dx + ∂/∂y[(μ+μ_T)u_y] | 260 |
| T8 | Baldwin-Lomax inner: (μ_T)_inner = ρl²\|ω\|, l = κy[1−exp(−y⁺/A⁺)], y⁺ = y√(ρ_wτ_w)/μ_w; κ=0.4, A⁺=26.0 | 263 |
| T9 | Outer: (μ_T)_outer = ρKC_cp F_wake F_Kleb. F(y) = y\|ω\|[1−exp(−y⁺/A⁺)]. F_wake = min(y_maxF_max, C_wk y_max U_dif²/F_max). F_Kleb = [1+5.5(C_Kleb y/y_max)⁶]⁻¹ | 265-266 |
| T10 | Constants: A⁺=26.0, C_cp=1.6, C_Kleb=0.3, C_wk=0.25, κ=0.4, K=0.0168 | 266 |
| T11 | Crossover: μ_T=(μ_T)_inner for y≤y_c, (μ_T)_outer for y≥y_c, where the outer value first falls below the inner value | 262 |
| T12 | k_T = μ_T c_p/Pr_T, Pr_T = 1 (slide-given) | 267 |
| T13 | 2-D vorticity as printed: ω = ∂u/∂y − ∂v/∂x (opposite sign to p. 33; magnitude used) | 264 |

---

## 4. Derivation logic and physical insight

**D1. Why only S matters for viscous stress (p. 31-36).**
- Chain: G = S + Ω. Ω is a rigid rotation (no deformation). Isotropy and linearity mean τ is a linear isotropic function of S alone.
- Rigid rotation has vorticity but zero stress (p. 34), and shear stress is μ(u_y+v_x), not μ u_y.
- Insight: friction depends on relative stretching and shearing, not rotation.

**D2. Two viscosities (p. 37-41).**
- Chain: split S = S' + (θ/3)I. S' carries shape change (shear viscosity μ). (θ/3)I carries volume change (bulk viscosity ζ). So τ = 2μS' + ζθI, which equals 2μS + λθI with λ = ζ − 2μ/3.
- Examples: planar extension (θ=0) still gives τ_xx=2μa, τ_yy=−2μa, so normal viscous stresses exist even when incompressible (p. 39). Pure expansion gives only ζθ (p. 40).
- Insight: Stokes' hypothesis ζ=0 is a modeling approximation (p. 46, 81) that makes p_m = p. The second law only requires ζ ≥ 0.

**D3. Navier-Stokes from a fluid element (p. 49-59).**
- Chain: Newton's second law F = dm Du/Dt. Net pressure force −p_x dxdydz (p. 51). Net viscous force (∂τ_xx/∂x + ∂τ_yx/∂y + ∂τ_zx/∂z)dxdydz (pp. 52-53). Divide by volume to get the x-equation (p. 56). Repeat for y and z, then substitute the Newtonian τ (p. 58) to get the vector form (p. 59).
- Incompressible const-μ reduction (p. 62-64): ∇·τ_i = μ∂/∂x_j(∂V_i/∂x_j + ∂V_j/∂x_i) = μ[∇²V_i + ∂_i(∇·V)], so ∇·τ = μ∇²V when ∇·V=0.
- Vorticity link (p. 65): ∇²V = ∇(∇·V) − ∇×(∇×V), so ∇·τ = −μ∇×ω. Viscous force depends on vorticity curl, not on vorticity itself.
- Vorticity equation (p. 66): taking the curl removes pressure. Stretching/tilting is (ω·∇)V. Diffusion is ν∇²ω. In 2-D, stretching vanishes. Walls source vorticity, and viscosity diffuses it into the flow.

**D4. Energy equation (p. 67-78).**
- Chain: first law A = B + C. A = ρD(e+V²/2)/Dt dV. B = ρq̇ dV + ∇·(k∇T) dV (Fourier, p. 74). C = −∇·(pV)dV + ∇·(τ·V)dV (face-by-face work rate = force × velocity, pp. 69-72).
- Insight (p. 79-80): ∇·(τ·V) = V·(∇·τ) + Φ. The first term is reversible redistribution of mechanical energy. Φ is the irreversible sink of KE and source of internal energy. Φ ≥ 0 requires μ, ζ ≥ 0 (p. 81).

**D5. Dimensionless parameters (p. 82-93).**
- Chain: scale with free-stream values and c. Divide the momentum equation by ρ∞V∞²/c. The pressure coefficient becomes p∞/(ρ∞V∞²) = 1/(γM∞²). The viscous coefficient becomes μ∞/(ρ∞V∞c) = 1/Re∞. The energy equation adds γ(γ−1)M∞² (kinetic/internal), γ−1 (pressure work), γ(γ−1)M∞²/Re (viscous work), and γ/(Pr Re) (conduction). Thus the parameter set is γ, M∞, Re∞, Pr∞.
- Insight: matching these gives dynamic similarity (wind-tunnel to flight), with geometric similarity and matching BCs.

**D6. Boundary-layer equations by order of magnitude (p. 130-142).**
- Chain: set ε=δ/c. Continuity with u'~1, x'~1, y'~ε gives v'~ε. Convective terms: ρ'u'u'_x' ~ 1 and ρ'v'u'_y' ~ ε·ε⁻¹ ~ 1, so both stay. Viscous: ∂/∂y'(μ'u'_y') ~ ε⁻², and ∂/∂y'(μ'v'_x') ~ 1. Choosing 1/Re = O(ε²) keeps the first at O(1) and makes the cross-term O(ε²), so it is dropped. y-momentum has all terms O(ε), so ∂p/∂y ≈ 0 and p=p_e(x). Energy keeps conduction in y, u dp_e/dx, and μu_y².
- Insight: v is small yet its convection matters. Pressure is imposed by the outer inviscid flow. The tradeoff is Re >> 1, with caution at extreme M (p. 140).

**D7. Displacement and momentum thickness (p. 120-129).**
- Missing mass flow B−A = ρ_eu_eδ*. Missing momentum flux ΔJ = ρ_eu_e²θ.
- Insight: δ* shifts the external streamlines, so the effective body is body + δ*, which makes the inviscid and BL problems coupled and iterative (p. 123-124). θ gives drag (C_f = 2θ(c)/c for the flat plate, p. 174).

**D8. Blasius (p. 158-174).**
- Chain: introduce η=y√(V∞/νx) (so d/dy, d/dx become d/dη and −η/(2x) d/dη). Use ψ=√(νxV∞)f(η) so continuity is automatic. Compute u, v, u_x, u_y, u_yy. Substitute in the BL momentum equation. The ηf'f'' terms cancel, leaving f'''+½ff''=0.
- BCs: f(0)=0 (v=0), f'(0)=0, f'(∞)=1. A third-order ODE has two conditions at η=0, so shoot on f''(0) until f'(∞)=1: f''(0)≈0.332. Then c_f=2f''(0)/√Re_x, integrate to get C_f=2c_f(c) (since ∫x^(−1/2)=2√c), δ from f'=0.99 at η≈5, and δ*, θ by numerical quadrature.
- Insight: the PDE becomes one ODE because the only length scale is √(νx/V∞). Friction scales as Re^(−1/2), and C_f = 2c_f(c).

**D9. Compressible plate (p. 175-187).**
- Chain: the energy equation is needed. Multiply the momentum equation by u and add it to the static-enthalpy equation to get the h_0 equation, where the viscous terms combine into ∂/∂y(μ u u_y) (p. 179). With k T_y = (μ/Pr)(∂h_0/∂y − u u_y), the equation takes the form of p. 181. The density-weighted similarity (p. 182) gives (Cf'')'+ff''=0 coupled to the g equation through C=ρμ/(ρ_eμ_e). The Mach number enters through u_e²/(h_0)_e.
- Pr=1 and adiabatic walls give a simple relation between h_0 and u (inferred from the Pr=1 equation).
- Insight: Mach and wall cooling act through density and viscosity. Cooling thins the BL (p. 189). Dissipation heats the interior, possibly producing a temperature maximum inside the BL for a cold wall (p. 190).

**D10. Reference temperature (p. 194-204).**
- Idea: use the Blasius forms with (ρ*, μ*) evaluated at T*, where T* captures the average temperature (Mach through dissipation, wall temperature through T_w/T_e). Heat transfer uses the Reynolds analogy with Pr*.
- Insight: engineering shortcut with about 1% laminar accuracy in one example (p. 202, 204), but poorer for turbulent flow (about 14-21%, p. 252, 255).

**D11. Stagnation heating (p. 205-219).**
- Chain: similarity transform leads to ODEs (H3, H4). Numerical solutions give the correlations (H5, H6). Then Newtonian pressure p_e=p∞+2q∞cos²φ, Euler dp_e=−ρ_eu_e du_e, φ≈Δx/R, dφ/dx≈1/R, and u_e≈(du_e/dx)_sΔx lead to (du_e/dx)_s² = 4q∞/(ρ_eR²). Because q̇_w ∝ √(du_e/dx), q̇_w ∝ R^(−1/2).
- Insight: a blunt nose lowers the velocity gradient and thickens the BL, which reduces the wall temperature gradient.
- The sphere is hotter than the cylinder because of the 3-D relieving effect (thinner BL) (p. 214).

**D12. Turbulent closure (p. 258-268).**
- Replace μ by μ+μ_T in the BL equations. Baldwin-Lomax is a two-layer algebraic model. The inner layer uses Prandtl mixing length with van Driest damping and vorticity in place of |∂u/∂y|. The outer layer uses wake and Klebanoff factors. Heat transfer uses k_T = μ_T c_p/Pr_T.

---

## 5. Dimensionless groups, regimes, scaling laws, and constants

**Groups**
- Re_x = ρ∞V∞x/μ∞; Re_c with the chord or plate length (p. 23, 172)
- M∞ = V∞/a∞; a∞² = γp∞/ρ∞ (p. 86)
- Pr = μc_p/k (air ≈ 0.71, nearly constant to about 600 K, p. 92); Pr_T = 1 (p. 267)
- Stanton or heat-transfer coefficient C_H; Reynolds analogy factor s (p. 234; see the register)
- Dimensionless energy coefficients: γ(γ−1)M²; γ−1; γ(γ−1)M²/Re; γ/(Pr Re) (p. 91)

**Regimes and thresholds**
- Re_cr ≈ 5×10⁵ (p. 23). x_cr = Re_cr μ∞/(ρ∞V∞) ∝ 1/V∞ (p. 24).
- BL approximation validity: δ<<c, Re>>1, M not inordinately large (p. 152). Needs 1/Re = O(ε²) (p. 136). Pressure uniformity is questionable at very large M (p. 140).
- Promote transition: roughness, free-stream turbulence, adverse pressure gradient, warmer wall. Preserve laminar: smooth, quiet, favorable gradient. Cooling can delay (p. 22).

**Scaling laws**
- Laminar: δ, δ*, θ ∝ x^(1/2) (p. 237); c_f ∝ Re_x^(−1/2); C_f ∝ Re_c^(−1/2).
- Turbulent: δ ∝ x^(4/5) (p. 246-247); C_f ∝ Re_c^(−1/5) (p. 248); local c_f ∝ Re_x^(−0.139) (p. 254).
- C_f,turb/C_f,lam = 0.0557 Re_c^(3/10) (p. 249).
- Stagnation heating ∝ R^(−1/2) (p. 219).
- Drag D = ½ρ∞V∞²S C_D with C_D = f(Re, M); thus D ∝ V² only if C_D is constant (p. 193).
- Compressible friction decreases with M and δ increases with M (p. 191, 238). Cooling thins the BL, heating thickens it (p. 189).
- Turbulent skin friction falls by nearly an order of magnitude from M=0 to about 10 at high Re (adiabatic plate, Pr=0.75; textbook Fig 19.1, p. 250).

**Ratios** δ*/δ ≈ 0.34 (slide says typically ≈ 0.3, p. 125); θ/δ* ≈ 0.39; θ/δ ≈ 0.13 (p. 173-174).

**Constants (slide-given)**
- Sutherland (air): μ/μ0 = (T/T0)^(3/2)(T0+110)/(T+110), T in K; T0=288.16 K; μ0=1.7894×10⁻⁵ kg/(m·s) (p. 29)
- k = 1.45 μ c_p for air at standard conditions; c_p ≈ 1000 J/(kg·K) (p. 30)
- Blasius f''(0)=0.332; η_edge≈5; δ*: 1.72; θ: 0.664 (p. 169-174)
- T* constants 0.032, 0.58; Meador-Smart laminar 0.45, 0.55, 0.16; turbulent ½, ½, 0.16 (p. 196, 203, 253)
- Stagnation: 0.57 Pr^(−0.6) (cylinder); 0.763 Pr^(−0.6) (sphere; slide prints −0.65, likely typo) (p. 211, 213)
- Turbulent flat plate: 0.37, 0.074, 0.02296/0.139, 0.02667 (p. 246-254)
- Baldwin-Lomax: κ=0.4, A⁺=26.0, C_cp=1.6, C_Kleb=0.3, C_wk=0.25, K=0.0168 (p. 263, 266)
- Example numbers: 4976/5008/5026 N (laminar); 51,890/56,140/65,400 N (turbulent); D_turb/D_lam = 7.7 and 13 (p. 202, 204, 255-256)
- Hydrogen-bubble demo: V∞=0.6 m/s, plate thickness 0.5 mm, δ~1 mm (p. 269)

---

## 6. Common pitfalls and subtle points the slides emphasize

1. Vorticity is not viscous stress: rigid rotation has ω≠0 and τ=0 (p. 34, 65).
2. Incompressible does not mean irrotational, and does not mean zero normal viscous stress (p. 39, 62).
3. Stokes' hypothesis is an approximation, not a law. The second law requires ζ ≥ 0, not ζ=0 (p. 46, 81). p_m=p only if ζ=0 or θ=0 (p. 45).
4. The pressure-work and viscous-work terms are ∇·(pV) and ∇·(τ·V): divergences of the product, not p∇·V. Dissipation Φ is only part of the viscous work (p. 80).
5. D_f vs D_p tradeoff: turbulence raises D_f but may cut D_p. There is no universal winner (p. 19-20).
6. Separation is defined here by τ_w=0, i.e. (dV/dn)_w=0 (p. 13).
7. Although v<<u, the term ρv u_y is the same order as ρu u_x and must be kept (p. 134).
8. Only the term ∂/∂y(μ ∂v/∂x) is dropped, and only under 1/Re=O(ε²) (p. 135-136).
9. dp/dy=0 means p=p_e(x), so the BL pressure gradient is imposed by the outer inviscid flow (p. 139-140). Not safe at very high Mach.
10. δ (0.99 u_e) is conventional. δ*<δ. δ* is the outward streamline displacement (p. 116, 122).
11. For Pr≠1, total enthalpy is not simply related to velocity (p. 181).
12. T* methods reuse incompressible formulas. They are not exact (p. 194, 202). Turbulent accuracy is poor, about 14-21% (p. 252, 255).
13. Re_cr ≈ 5×10⁵ is approximate. Transition is actually a finite region (p. 21, 23).
14. Turbulent drag is much larger than laminar, so locating transition matters (p. 256).
15. Stagnation point: τ_w=0 yet heating is maximal. q̇_w ∝ R^(−1/2) (p. 206, 218-219).
16. Laminar correlations (1.328/√Re) assume laminar flow over the entire plate (p. 249).
17. In the θ-scheme, explicit (ϑ=0) is conditionally stable, while implicit costs a block-tridiagonal solve per station (p. 230-231).
18. Eddy viscosity is a flow property, not a material property (p. 47, 259, 264, 268).
19. Viscous drag does not scale exactly as V² because C_f depends on Re and M (p. 193).
20. The 2-D incompressible stream function u=ψ_y, v=−ψ_x still works for viscous (rotational) flow, even though a potential does not (p. 97).

## 7. Source issues (pointer)

The full register for this part (errors, notation clashes, extraction artifacts, items checked and fine) is in `source-issues.md`, section FM4. Row labels such as S2 or #7 in this file refer to that section.

**Known slide errors you must not repeat:** thermal BL thickness on p. 117 should be (T - T_w)/(T_e - T_w) = 0.99; U_dif on p. 265 is max minus min of |V| across the profile; sphere stagnation heating p. 213 prints Pr^-0.65 but use Pr^-0.6 (Anderson) and mention it; Reynolds-analogy factor s on p. 234 is undefined (laminar flat plate s = Pr^(2/3)); energy-term scales on p. 90 are uniformly off by a factor c (ratios unaffected); zeta = lambda + (2/3) mu on p. 41 is correct.
