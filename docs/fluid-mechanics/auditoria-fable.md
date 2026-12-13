# Independent audit: skill `fluid-mechanics` (S. Ji, "Fluid Mechanics: A Comprehensive Foundation")

Audited: /home/user/Confi/skills/fluid-mechanics/ (SKILL.md, README.md, references/*.md, 409 KB) against the raw slide text in chunks/*.txt (PAGE n = slide n in all six parts; verified by matching every "n / N" footer, offset 0 on 3,055 pages) and against standard fluid mechanics (Anderson, Monin-Yaglom, Pope, Batchelor), with numerical recomputation (gamma = 1.4). Nothing was edited.

## Verdict

**Reliable for answering and tutoring; confidence about 85-90%.** No physics error of high severity was found in about 260 sampled equations, constants and claims. Every slide error the skill claims (14 checked on the raw slides) is real, and the corrected forms it gives are right. The defects are peripheral: one wrong citation, two unflagged notation clashes, three wrong bookkeeping statements (slide count, README provenance, an out-of-range page), and a usability problem (two part files exceed the 25k-token single-read cap, and all six carry build residue).

Limits of this audit: about 9% of the skill's cited pages were opened in full; the rest of the citation check is keyword/title matching. Coverage of missed slide errors is a spot check (12 extra slide pages), not exhaustive. My statement about Anderson's sphere-heating exponent (item M5) is from memory of the textbook, not checked against a copy.

## A. Fidelity

Sample: **262 items checked, 0 high, 2 medium, 5 low errors** (7 total; error rate 2.7%, none changes a physical result if the reader uses the corrected forms already in the skill).

| Part | Items checked | How | Errors |
|---|---|---|---|
| FM1 | 28 | algebra, slide text (pp. 26, 203, 240-242) | 0 |
| FM2 | 16 | algebra | 0 |
| FM3 | 74 | 30 recomputed numerically, 20 slide pages read | 1 low |
| FM4 | 38 | algebra + Anderson correlations, 3 slide pages | 1 low (confidence level only) |
| FM5 | 66 | re-derivation, 14 slide pages read | 2 medium, 1 low |
| FM6 | 40 | algebra + numerics, 3 slide pages | 0 |

Verified correct (selection): all isentropic, normal-shock, Rayleigh, Fanno, theta-beta-M (cubic and explicit solution), Prandtl-Meyer, area-Mach, moving/reflected shock, Riemann-invariant, shock-tube, Taylor-Maccoll, TSP and critical-Cp formulas; recomputed benchmarks (M1 = 3 normal shock 10.33 / 0.475 / 0.328; M1 = 3, 20 deg: 37.76 and 82.15 deg, 3.77, 1.994, 0.796; A/A* = 6: 0.097 / 3.368; nu(1.5) = 11.905 deg, M2 = 2.207; nu_max = 130.45 deg; wedge cd = 0.155; reflected shock T5 = 1388 K). The four FM3 reconstructions (pp. 322, 466, 598, 860) are right: K has exponent -1/2 on [1 + (gamma-1)Me^2/2]; Mp = (P-1) sqrt(2/(gamma P[(gamma-1)P+gamma+1])) = 1.345 at P = 10 and tends to 1.89; Delta s/R = 0.327 at M1 = 2. FM4: Newtonian stress, Phi, similarity coefficients, Blasius numbers, reference-temperature and Meador-Smart formulas, Baldwin-Lomax constants. FM5: KH with coefficient 1 for H = <u_L^2 u_L'>, enstrophy balance dW/dt = -35 H3 - 70 nu F4, Loitsyanskii E = A k^4/(3 pi), final-period prefactor 1/(48 sqrt(2 pi)), C2 = (18/55) C1, C = 1.32 C1, Betchov 2/sqrt(21), Yaglom coefficient under the three conventions, Richardson g = 8a^3, lognormal exponents, Batchelor and BHT spectra, closures (Leith 11 gamma_L, quasi-normal blow-up 18/(t*-t)^2). FM6: dissipation split, isotropic gradient moments (3<theta^2>+<omega^2>)/15, Kovasznay damping, equipartition, Kraichnan 1/2 and RNG 1/3, C_eps fit, shocklet relations, regime boundaries (0.148/0.316 and 0.375/0.194).

Errors found:

| # | File / location | Says | Correct | Evidence | Severity |
|---|---|---|---|---|---|
| A1 | equations-cheatsheet.md line 141; FM5 line 20 vs FM5 lines 161, 319; self-test.md line 202 | "Kolmogorov decay U^2 ~ t^(-10/7)" in two places, "U ~ (t-t0)^(-10/7)" in three | The slide's U is the energy (v^2 ~ U). Energy ~ t^(-10/7), rms velocity ~ t^(-5/7). The two spellings read together imply contradictory exponents | FM5 p.545 item 1: "take v^2 ~ U" | medium |
| A2 | FM5 line 190 (item 61) and line 324 | "E_p = C_p rho^2 eps^(4/3) k^(-7/3) (p. 1122-1123); B_p = ... ~ 0.77 C_p (p. 872)" | Two conventions: on pp. 871-872 B_p is the spectral constant and C_p the structure-function constant (C_p = 2 B_p I); on p. 1123 C_p is the spectral constant. Side by side the line is self-contradictory. Not in the notation table or register | FM5 pp.871, 872, 1123 | medium |
| A3 | SKILL.md line 12 | "about 2,750 slides" | 3,055 (302 + 45 + 895 + 273 + 1265 + 275, the table's own numbers) | footers | low |
| A4 | FM3 line 32 (map) | "Refs 893-896" | Part has 895 slides; page 896 is an empty extraction page | chunk c3of3 | low |
| A5 | FM5 line 388 and source-issues.md line 155 (S7); FM5 line 440 | page list "..., 1247, 1433" | 1433 is a line number of a chunk file, not a slide (max 1265). Delete | FM5 footers | low |
| A6 | FM4 register and source-issues.md priority list (p. 213) | sphere heating Pr^-0.65 "possibly -0.6, unresolved, ~45%" | Slide does print -0.65 (confirmed). Anderson's sphere correlation uses Pr^-0.6, same as the cylinder, so the slide value is most likely a typo; raise confidence to about 80% and recommend -0.6 (my recollection of the textbook, not re-checked) | FM4 p.213 | low |
| A7 | SKILL.md line 23 | "every equation was checked against the slide text" | Overclaim: FM5 section 7.4 lists items not verified, and FM4 3.9 says "I did not re-derive this one" | FM5 lines 446-453 | low |

## B. Citations

**303 citations checked** (197 from the cheatsheet and key-equation sheets, 106 from pitfalls, constants and SKILL.md): each cited page was tested for the cited topic or number (keyword/number match, page title inspected on every miss); about 50 were read in full. **2 wrong, 1 loose; 99% correct.** No cited page number exceeds the part length apart from B2.

| # | Location | Problem | Fix |
|---|---|---|---|
| B1 | equations-cheatsheet.md, section 1, Biot-Savart line | cites [FM1 p.242]; p.242 is "Velocity reconstruction in compressible flow" (Helmholtz split) | [FM1 p.240] |
| B2 | FM5 S7 / source-issues S7 | "1433" (see A5) | delete |
| B3 | equations-cheatsheet.md section 5, "Linearized steady potential ... [FM1 p.297; FM3 p.270]" | FM3 p.270 has only the Mach angle; the equation is not there | cite FM1 p.297 for the equation, FM3 p.270 for sin mu = 1/M |

## C. Source-issues register

Checked on the raw slides: FM3 pp. 860, 322, 466, 598, 293, 162; FM5 pp. 383 vs 440/445/447, 688, 381, 768, 441 vs 580, 84; FM6 pp. 215-216; FM4 pp. 117, 265, 213; FM1 pp. 26 vs 169. **All 14 claimed issues are real and the proposed corrections are right** (I re-derived p. 381: the coefficient is (4/r)(a + b); p. 688: -35 reproduces the slide's own 49/90 and sqrt(30)/7; p. 768: 2/7).

Missed or not registered:
1. FM5 pp. 871-872 vs 1123: C_p / B_p clash (A2).
2. FM5 p.545: symbol U is energy, elsewhere U' and U are velocities (A1).
3. No further slide error turned up in 12 extra pages compared with standard forms (FM3 pp. 172, 213, 226, 241, 243, 244, 333, 410, 478, 512, 595, 843).

Quality problems of the register:
- Signal-to-noise. FM2 lists 15 "issues" of which none is an error; FM3 S13 and S18 say "slide is correct / not an error". They dilute the 17 real items.
- Each part file repeats its register (5-15 KB each, 53 KB in total) that is also in source-issues.md, plus an "Extraction artifacts and first-pass misreadings" subsection (20 KB in total) about mistakes of the intermediate notes ("c2, p. 466: first-pass notes read ..."). That is build history, useless when answering, and 86 mentions of "first-pass" can confuse the model about what the slide says.

## D. Coverage gaps

Share of slide pages cited in each part file (sections 2-8): FM1 83%, FM2 76%, FM3 52%, FM4 81%, FM5 46%, FM6 84%. Every proper noun in the slides appears in the skill except minor names. Thin or missing:

1. FM3 p.512: compressible Pitot relation M^2 = [2/(gamma-1)][(p0/p)^((gamma-1)/gamma) - 1] and the supersonic Pitot remark. "Pitot" does not occur in FM3-compressible-flow.md.
2. FM3 pp. 502-521 (incompressible vs compressible comparison tables): 28% cited. Good tutoring material, only named in the map.
3. FM5 pp. 849-874 (acceleration scales and correlations, vorticity statistics, pressure acceleration): one line (item 61), 14% cited.
4. FM5 pp. 1137-1232 (unification chapter: 2D energy/enstrophy conservation, Fourier triads, random sweeping vs eddy turnover, filtered momentum equation and subgrid flux, Favre-averaged compressible scale-by-scale transfer, wave phase structure functions): three bullets, about 20% cited. "sweeping", "Favre" and "phase structure function" do not occur anywhere.
5. FM5 pp. 201-300 (isotropic tensor algebra, fourteen-to-four reduction, mixed scalar-vector moments): 26-30% cited.
6. FM3 pp. 751-832 (3-D marching, blunt-body transformation): 20-36% cited; acceptable, but the transformed equations are absent.
7. FM3 pp. 101-135 (thrust examples): formulas present, worked inputs absent.

## E. Skill design

Good: the description (910 characters, under the 1,024 limit) lists the right trigger terms and Spanish ones; the file table gives real progressive disclosure; the protocol (assumptions, derive, cite, check, flag issues, separate sources, say when unsure, conventions) is clear; the tutoring mode is concrete; the notation table and convention checklist are useful; the cheatsheet is under 4k tokens; the self-test has 76 answered questions with citations.

Problems:
1. **File size vs the Read cap.** FM3-compressible-flow.md was truncated at 244 of 314 lines when read whole in this session (27.3k tokens against a 25k cap). FM5 (78 KB) is about 50% larger; FM1 and FM6 (49 KB each) are at the limit. SKILL.md says "the part files are 200-460 lines each", which hides that lines reach 1,300 characters. A model that reads a whole part file silently loses sections 6-8, including the register. Removing section 7 from the part files frees 53 KB (17-20% each); FM5 still needs splitting.
2. Spanish triggers lack accents and common terms: "mecanica de fluidos, turbulencia, capa limite, ondas de choque" only. Missing: "mecánica", "capa límite", "flujo compresible", "tobera", "número de Mach", "viscosidad", "vorticidad", "ecuaciones de Navier-Stokes", "dinámica de fluidos".
3. Language: references are English-only, with no Spanish glossary. For a Spanish-speaking user the model must translate terms on the fly (shocklet, bulk viscosity, skin friction, recovery factor, structure function). A 40-term EN-ES table in cross-connections.md would make terminology consistent.
4. Protocol gaps: no rule for numeric answers about units and gamma, no rule on which sign/normalization to prefer when slides conflict (the convention checklist exists but SKILL.md step 9 does not say "use the conventions of cross-connections section 5 by default"), and no instruction to read large files in pieces.
5. README.md "Cómo se construyó" lists steps 4 (auditoría) and 5 (correcciones) as done. At the time of this audit step 5 had not happened. It must be true when shipped.
6. Self-test formatting differs by part (FM3/FM4 inline "A:", FM5/FM6 two-line "Q:/A:"); the tutoring instruction "hide everything after '->' or 'A:'" matches no "->" anywhere.
7. Tags: [verified] is used 51 times in FM3/FM5/FM6 but only 5 times in FM1/FM2/FM4, so the absence of a tag carries no information. SKILL.md should say untagged = checked against slide text, [verified] = also re-derived or recomputed.
8. Each part file ends with an empty "## 8. Self-test" stub pointing elsewhere; harmless.

## F. Improvements

### MUST fix (correctness)

1. `references/equations-cheatsheet.md` line 141 and `references/FM5-incompressible-turbulence.md` line 20: replace "Kolmogorov decay U^2 ~ t^(-10/7)" with "Kolmogorov decay: energy u'^2 ~ (t - t0)^(-10/7), l ~ (t - t0)^(2/7) (the slide writes U for the energy v^2)". In FM5 lines 161 and 319 and `self-test.md` line 202 add "(U = energy, v^2)". Add a row "U" to the notation table in `cross-connections.md` (energy on FM5 pp. 534-545; rms velocity U' on p. 580; velocity scale in U^8).
2. `references/FM5-incompressible-turbulence.md` item 61 (line 190) and line 324: rewrite as "pp. 871-872: E_p = B_p rho^2 eps^(4/3) k^(-7/3), D_pp = C_p rho^2 eps^(4/3) r^(4/3), B_p = 7 C_p Gamma(7/3) sin(2 pi/3)/(3 pi) ~ 0.77 C_p, line-spectrum constant (3/7) B_p ~ 0.33 C_p; p. 1123 writes the spectral constant as C_p". Add the clash to `source-issues.md` (FM5) and to the notation table.
3. `references/equations-cheatsheet.md` section 1: Biot-Savart citation [FM1 p.242] -> [FM1 p.240]. Section 5: split the citation of the linearized potential equation (equation FM1 p.297; Mach angle FM3 p.270).
4. `references/FM5-incompressible-turbulence.md` line 388 and `references/source-issues.md` line 155: delete ", 1433 (first-pass notes)"; delete FM5 line 440 item 27 or rewrite it without the chunk line number.
5. `references/source-issues.md` priority list and FM4 section (p. 213), `references/FM4-viscous-flow.md` H6 and the cheatsheet section 8: state "slide prints Pr^-0.65; Anderson's correlation is Pr^-0.6 for both cylinder and sphere; use -0.6 and mention the discrepancy", confidence about 80%, after confirming against the textbook if available.
6. `SKILL.md` line 12: "about 2,750 slides" -> "3,055 slides". Line 23: "every equation was checked against the slide text and many were re-derived" -> "equations were checked against the slide text and most key ones re-derived or recomputed; unverified items are listed in each part's register". Line 42: replace "the part files are 200-460 lines each" with the real sizes and the reading rule of item 8.
7. `README.md` section "Cómo se construyó": keep steps 4-5 only once the corrections are applied; otherwise reword step 5 as pending.
8. Read-cap problem: remove section 7 ("Source-issue register") and the "Extraction artifacts and first-pass misreadings" subsections from all six `references/FM*.md` files, leaving a three-line pointer plus the "Known slide errors you must not repeat" line (already present in FM3; add the equivalent to FM1, FM4, FM5, FM6). Split `FM5-incompressible-turbulence.md` into two files (for example pp. 1-590 statistics/KH/decay and pp. 591-1265 closures/Kolmogorov/scalars/intermittency) and update the table in `SKILL.md`. Add to `SKILL.md`: "grep first; read part files with offset/limit; never assume a single read returned the whole file".
9. `references/FM3-compressible-flow.md` line 32: "Refs 893-896" -> "893-895".

### SHOULD (quality)

10. `references/source-issues.md`: keep only genuine errors, inconsistencies and notation clashes; move "not an error" rows (FM2 S5-S15, FM3 S13, S18 and similar) to a short "checked and fine" list; drop all text about the intermediate notes ("first-pass", "c1/c2/c3").
11. `references/FM3-compressible-flow.md`: add section "Pitot and comparison tables (pp. 502-521)" with M^2 = [2/(gamma-1)][(p0/p)^((gamma-1)/gamma) - 1], the supersonic Pitot remark (p. 512) and the type-change statement (p. 513).
12. `references/FM5-incompressible-turbulence.md`: expand section 3.9 item 61 (pp. 849-874: acceleration scales, short-time and inertial-time acceleration correlations, vorticity statistics) and section 4.14 (pp. 1137-1232: 2D energy and enstrophy conservation, triads, sweeping vs eddy turnover, filtered equation and subgrid flux, Favre/compressible scale-by-scale transfer, phase structure functions) with equations and pages; add 6-8 equations from pp. 255-297.
13. `SKILL.md` description: add accented and extra Spanish triggers ("mecánica de fluidos, dinámica de fluidos, capa límite, flujo compresible, onda de choque, tobera, número de Mach, vorticidad, viscosidad, Navier-Stokes"), keeping the total under 1,024 characters by trimming the English list.
14. `references/cross-connections.md`: add a section "Glosario EN-ES" (about 40 terms: shock wave / onda de choque, boundary layer / capa límite, skin friction / fricción superficial, bulk viscosity / viscosidad volumétrica, stagnation / remanso, nozzle / tobera, structure function / función de estructura, dissipation rate / tasa de disipación, eddy viscosity / viscosidad turbulenta, shocklet, etc.). In `SKILL.md` step 1 add: "in Spanish use the glossary terms and give the English term once in parentheses".
15. `SKILL.md` protocol: step 5 add "state units and the gamma, R used; show the computation"; step 9 add "default to the conventions in cross-connections.md section 5 (Anderson circulation sign aside, state it), factor-1 KH, lambda with eps = 15 nu u'^2/lambda^2, N = kappa<|grad theta|^2>"; add tag semantics (untagged, [verified], [reconstructed], [slide-given]).
16. `references/self-test.md`: one format for all parts (two-line Q:/A:), fix the usage note (no "->" exists), add difficulty tags (basic / intermediate / advanced) so the "3 questions of increasing difficulty" diagnostic is selectable, and add 6-10 numeric problems with worked answers per compressible part (the benchmarks above are already verified).
17. `references/equations-cheatsheet.md`: note at the Taylor-scale line that FM5 p.581 gives lambda/eta = 30^(1/4) Re_lambda^(1/2) under the book convention while FM6 p.186 gives 15^(1/4).
18. Remove the empty "## 8. Self-test" stubs from the six part files or turn them into one pointer line in the header.

## Counts

- Fidelity: 262 checked, 7 errors (0 high, 2 medium, 5 low).
- Citations: 303 checked, 2 wrong + 1 loose.
- Claimed slide errors: 14 checked, 14 real; 2 notation clashes not registered.
- Coverage gaps: 7. Design problems: 8.
- Improvements: 9 MUST, 9 SHOULD.
