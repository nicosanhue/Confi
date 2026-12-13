# Fixes applied to /home/user/Confi/skills/fluid-mechanics/ (audit: audit.md)

Backup of the skill before any edit: backup_skill/
Every correction was checked against the raw slide text (chunks/*.txt) and, where numeric, recomputed (gamma = 1.4).

Paths below are relative to /home/user/Confi/skills/fluid-mechanics/. The old `references/FM5-incompressible-turbulence.md` no longer exists; its content is now in `references/FM5a-turbulence-statistics-decay.md` (FM5a) and `references/FM5b-turbulence-closures-small-scales.md` (FM5b).

## MUST-fix items (F1-F9)

| # | Item | Status | Verification / notes | Files changed |
|---|---|---|---|---|
| F1 (A1) | Kolmogorov decay U^2 ~ t^(-10/7) | applied | FM5 p.545 item 1: "take v^2 ~ U", so U is energy; v ~ tau^(c2/(2c1-c2)) with c2 = -5c1 gives -5/7, energy -10/7. Cheatsheet and ten-results line rewritten as "energy u'^2 ~ (t-t0)^(-10/7), l ~ (t-t0)^(2/7)"; "(U = energy, v^2)" added at old FM5 lines 161, 261, 319 and self-test FM5 q14; "U" row added to the notation table; convention 10 added | equations-cheatsheet.md, FM5a, FM5b, self-test.md, cross-connections.md |
| F2 (A2) | C_p / B_p clash | applied | pp. 871-872 (B_p spectral, C_p structure function, C_p = 2 B_p I) vs p. 1123 (C_p spectral) confirmed; B_p = 7 C_p Gamma(7/3) sin(2pi/3)/(3pi) = 0.766 C_p recomputed (cosine integral = 1.523 checked against -Gamma(-4/3) cos(2pi/3)); line constant (3/7) B_p = 0.33 C_p. Item 61 rewritten, constants line annotated, new source-issues FM5 S18 and priority row, notation-table row, convention 11 | FM5b, source-issues.md, cross-connections.md |
| F3 (B1, B3) | Citations | applied | FM1 p.240 is Biot-Savart, p.242 is the compressible Helmholtz split: cited p.240. Linearized potential equation is on FM1 p.297; FM3 p.270 has only sin mu = 1/M: citation split | equations-cheatsheet.md |
| F4 (A5, B2) | "1433" page | applied | FM5 has 1265 slides; "1433" removed from S7 (source-issues and the old FM5 register); the old item 27 was in the deleted extraction subsection | source-issues.md (FM5 part file register removed under F8) |
| F5 (A6) | Sphere heating Pr^-0.65 | applied | Raw FM4 p.213 does print -0.65 (cylinder p.211 prints -0.6). Anderson's sphere correlation is 0.763 Pr^-0.6 (my own recollection agrees with the audit's; neither of us checked a copy of the textbook, so confidence is stated as about 80%). H6, the constants list, the cheatsheet, the source-issues FM4 row 7 and the priority row now say to use -0.6 and mention the discrepancy | FM4-viscous-flow.md, equations-cheatsheet.md, source-issues.md |
| F6 (A3, A7, E1) | SKILL.md bookkeeping | applied | 302+45+895+273+1265+275 = 3,055 slides; the overclaim "every equation was checked" was reworded (unverified items are now listed in source-issues.md, because the part-file registers were removed under F8); the "200-460 lines" sentence was replaced by the real sizes plus the reading rule | SKILL.md |
| F7 (E5) | README step 5 | applied | Step 5 now states what was corrected (it is true now). File tree updated for the FM5 split | README.md |
| F8 (E1) | Read cap: section 7, extraction subsections, FM5 split | applied | In all six part files, section 7 (register plus "Extraction artifacts and first-pass misreadings") was replaced by a short pointer and a "Known slide errors you must not repeat" line (FM3 already had one in its header; every part now has one). Useful slide-correct reconstructions from those subsections were kept, without any build history, in the per-part "extraction artifacts" lists of source-issues.md. FM5 was split into FM5a (slides 1-590) and FM5b (591-1265) with headers, map, concepts and pitfalls divided; SKILL.md table updated; reading rule added ("grep first; read with offset/limit; never assume one read returned the whole file"). Inline references to "section 7 / 7.1 / 7.2 / 7.3 / 7.4" were redirected to source-issues.md. Sizes now: FM1 41 KB, FM2 19, FM3 47, FM4 33, FM5a 39, FM5b 41, FM6 41 (previously 49 / 24 / 52 / 39 / 78 / 49). Caveat: at about 47 KB, FM3 is still near the single-read cap. It was not split because the audit did not ask for it; the reading rule in SKILL.md names it | all FM*.md, SKILL.md, source-issues.md |
| F9 (A4) | FM3 "Refs 893-896" | applied | Page 896 is an empty extraction page | FM3-compressible-flow.md |

## SHOULD items (F10-F18)

| # | Item | Status | Notes | Files changed |
|---|---|---|---|---|
| F10 (C) | Register signal-to-noise | applied | Each part now has three lists: genuine issues, extraction artifacts (slide correct), and checked and fine. Moved to "checked and fine": FM1 S8-S10, S12, S13; FM2 S5-S15; FM3 S13, S18; FM4 16-19; FM5 S14, S16; FM6 12, 15, 16, 18, 20, 22-24. FM6 E-type rows went to the extraction table. Row labels are kept stable, so the part files' references still work. Kept as issues: FM2 S1-S4 (sentences cut off by the slide layout, a real defect). All text about intermediate notes ("first-pass", chunk and line numbers) was removed from every file, including the verification-coverage lines in FM1/FM6 (reworded as "not re-read against the slide text") | source-issues.md, FM1, FM2, FM6 |
| F11 (D1, D2) | FM3 Pitot and comparison tables | applied | New section 3.11b (pp. 502-521), read from the raw slides: model classes, area-velocity, diffusers, low-speed tunnel, Pitot (incompressible, compressible M^2 formula, supersonic bow-shock remark p.512), type change p.513, summaries of tables pp. 514-521. The Rayleigh Pitot formula is marked "not on the slide" (5.640 at M1 = 2, 12.06 at M1 = 3, recomputed) | FM3-compressible-flow.md |
| F12 (D3-D5) | FM5 coverage | applied | FM5b item 61 was expanded from pp. 850-874: acceleration scales, Lagrangian and spatial correlations, K1 = K2/3 and K1 = 3 Theta Gamma(2/3)/7, fixed-probe and Eulerian acceleration (-1/9 coefficient), vorticity 11/9 and 11/27 (re-derived), pressure. FM5b 4.14 gained items 2a-2e from pp. 1145-1231: 2-D dual cascade, triads, sweeping vs turnover, coarse-graining / LES flux, Favre and the compressible scale-by-scale budget, scalars, phase structure functions and coherence. FM5a 3.3 gained item 22a (8 results from pp. 255-297): cross-correlations, third-order tensor and A = r^3<a^3>/6, fourth-order identity B_NN,NN = 2B_NM,NM + B_NN,MM, K(r) contraction, spectral moments (int k^2 T dk = -(35/2)<a^3>, consistent with the factor-1 KH), and the 14-to-4 three-point reduction. On p.1157 the overbars are lost in the extraction; the standard form tau_ij = bar(du_i du_j) - bar(du_i) bar(du_j) is tagged [reconstructed] | FM5a, FM5b |
| F13 (E2) | Spanish triggers | applied | Accented terms added: mecánica de fluidos, dinámica de fluidos, capa límite, flujo compresible, onda de choque, tobera, número de Mach, vorticidad, viscosidad, turbulencia, Navier-Stokes. Some English terms were trimmed (e.g. Baldwin-Lomax, Helmholtz). Description is 955 characters (limit 1,024); "Spanish triggers:" was rephrased to avoid a ": " that would break the YAML plain scalar | SKILL.md |
| F14 (E3) | EN-ES glossary | applied | cross-connections.md section 6 (46 rows). SKILL.md step 1: use the glossary terms in Spanish and give the English term once in parentheses | cross-connections.md, SKILL.md |
| F15 (E4, E7) | Protocol | applied | Step 5: state units and the gamma and R used, show the computation. Step 9: default conventions (KH factor 1, lambda with eps = 15 nu u'^2/lambda^2, N = kappa<|grad theta|^2>, Fanning; no default for circulation, state it), plus the U and C_p/B_p conventions. Tag semantics (untagged, [verified], [reconstructed], [slide-given]) defined in SKILL.md, with the same line in every part-file header. FM1's old header defined [verified] as "checked on the slide"; that conflicting definition was replaced | SKILL.md, all FM*.md |
| F16 (E6) | Self-test format | applied | All 149 items now use the two-line `N. [level] Q:` / `A:` format (FM1 "Answer:", FM2 "->", FM3 inline "A:" and FM4 em-dash forms converted). The usage note was rewritten. Difficulty tags (65 basic, 52 intermediate, 32 advanced) come from a keyword rule on the question wording and are labelled approximate; the cross-part questions are all advanced. Added 10 worked numeric problems for FM3 and 7 for FM6, all recomputed. One correction to the audit: "->" did exist, as the FM2 answer separator. The fix was needed anyway | self-test.md, SKILL.md (tutoring diagnostic) |
| F17 | Taylor-scale note in cheatsheet | applied | FM5 p.581 prints lambda/eta = 30^(1/4) Re_lambda^(1/2) with the book lambda = sqrt(2) lambda_T; FM6 p.186 prints 15^(1/4) with eps = 15 nu U^2/lambda^2. Re-derived: lambda^4/eta^4 = 30 Re_lambda^2 under the book convention | equations-cheatsheet.md |
| F18 (E8) | Empty "## 8. Self-test" stubs | applied | Removed from all six part files. A one-line "Self-test" pointer was added to each header | all FM*.md |

## Other audit observations

| Item | Status | Reason |
|---|---|---|
| C missed issues 1-2 | applied | Covered by F1/F2 (source-issues FM5 S18, S19 and priority rows) |
| D6 (FM3 3-D marching, blunt-body transformed equations) | not applied | Not in the MUST/SHOULD list and not specified concretely; the coverage was judged acceptable by the audit |
| D7 (FM3 thrust worked inputs) | not applied | Not in the MUST/SHOULD list; formulas are already present |
| E6 claim "no '->' anywhere" | rejected as stated | FM2's 20 items used "->" as the answer separator; the format was unified anyway (F16) |

## Counts
- MUST: 9 of 9 applied.
- SHOULD: 9 of 9 applied.
- Other observations: 2 applied (C1-C2 via F1/F2), 2 not applied (D6, D7: not in the fix list and not concrete), 1 audit claim corrected (E6 "->").

## Final checks
- SKILL.md frontmatter parses as YAML (keys name, description; description 955 characters).
- Every file referenced in SKILL.md and inside the references exists. The references folder contains exactly the 11 files listed in SKILL.md.
- No "first-pass" mentions remain in the skill.
