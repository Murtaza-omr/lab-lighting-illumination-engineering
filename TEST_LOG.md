# TEST_LOG — LAB 62 Lighting & Illumination Engineering Lab

Date: 2026-12-30. Coordinator self-tests + 20 tester subagents (round 1) + 5 re-check
tester subagents (round 2). No live browser/iPhone was available to any tester;
publishing is done by the parent agent after this build.

## Coordinator self-tests
- `node --check` on both extracted scripts: PASS (before and after fixes).
- Node DOM-stub harness with hand-computed expected values for every module: PASS
  (point 608.27 lux, grid avg 467.19 / U0 0.5376, efficacy 111.11 lm/W, luminance
  5000 cd/m², RCR 2.9333, CU 0.55533, N required 16.882→17, achieved 533.12 lux,
  WWR 37.5%, DF 3.2734%, daylight 327.34 lux, autonomy-lite 79.2%, chromaticity
  x 0.38053 / y 0.37673, flicker 30% / index 0.09549, UGR estimate 23.225,
  LPD 10.8 W/m², annual 1101.6 kWh / $165.24 / 440.64 kgCO₂, payback 5.971 yr,
  NPV-lite $351.91, road avg 26.537 / U0 0.3881, TI 1.98%, emergency 11.029 Ah /
  4.896 h, synthetic CSV avg 513.13 lux / 33.3% below 500).
- Strict CSV rejection probes (bad header, duplicate point/hour, formula cells,
  blank lines, extra columns, out-of-range lux, stray spaces, NaN text, fractional
  hour): all rejected with line numbers; quoted numerics and BOM+CRLF accepted.
- Invalid-input stale-clearing probe; export finite-value and synthetic-source
  probes; Sabouna routing probes (general questions not hijacked, compliance
  refusal, current-values answers).

## Round 1 — 20 testers, different angles
Angles: modules 1–2 math, 3–4 math, 5–6 math, CSV strictness, dashboard KPIs,
Sabouna routing, animation, design, edge cases, bilingual RTL/LTR, phone viewport,
performance, honesty labelling, footer/contacts/files, export, accessibility,
charts, XSS/code quality, physical plausibility/units, end-to-end journey.
All default math verified correct by independent hand computation. Real bugs
found and fixed:
1. Sabouna English routing: "cu" inside "current" sent every English
   current-values question to the lumen method; cue substrings (know/autonomy)
   hijacked general questions; Arabic contact shadowed by credit; dashboard
   topic lacked a finite guard. Word-boundary cue/topics, CSV topic before
   daylight, contact before credit, identity answers, dashboard guard.
2. CSV mode switch overwrote the user's pasted data with the synthetic sample —
   per-mode text/state now preserved; sample only via its button.
3. CSV parser accepted garbage after a closing quote (`"1"2` → 12) and negative
   underflow (`-1e-999` → 0); unknown mode defaulted to grid; row cap pre-empted
   earlier errors; min-rows line wrong; error echoed unbounded fields. All fixed;
   quoted headers now accepted with exact field count.
4. Tiny positive denominators (flux/lumPower/bgLum/battV/emergW = 1e-308) produced
   Infinity silently masked as "—" — lower bounds added; `fmt` uses exponential
   notation ≥1e12; stale `csvAutonomy` now cleared.
5. Daylight dimming saving used mean-based formula (80% at defaults, overstated) —
   now per-step capped integration (72.0%); DF >15% now warns the BRE approximation
   is unreliable; avg reflectance capped at 0.95.
6. UGR/chromaticity silent dashes now explained in a status line (Ls=0, outside
   10–28, CCT outside 2200–6500 K); position index floor raised to 1.
7. Equations card printed `kWh = P·…` (1000× hazard) and `LPD = P/A` — corrected
   to `P_kW` and `N·P/A`; DF/TI units and validity stated.
8. Bilingual: literal `<code>` tags appeared after language toggle; CSV status and
   file errors did not re-translate; aria-labels/title never switched; yr/h units
   unlocalized; heatmap min/max English-only. All fixed.
9. Export: hourly count/autonomy and grid count/U1/target missing, Arabic-only
   labels, empty export downloaded silently — `label_en` added, completeness
   fixed, empty export guarded with a log message.
10. Honesty: "Measured mean" shown for the synthetic sample; KPI qualifiers
    stripped — row labels now tag the synthetic sample, KPIs carry qualifiers.
11. File picker was a mouse-only label; file errors left stale status/results —
    real button, errors clear status/results and re-translate, input reset.
12. Charts: reduced-motion resize did not redraw charts; Arabic no-data text could
    clip after resize; zero/small scale labels wrong; heatmap not to scale and
    calc point unmarked — aspect-preserved plot, red cross marker, smart labels.
13. Performance: uncached `toLocaleString` per value (~78% of compute), input+change
    double-fire, undebounced resize — cached Intl formatters, single listener,
    120 ms debounced resize, faster point-E kernel.
14. Phone/a11y/design: chips 38px (duplicate min-height), sticky nav wrapped to
    ~3 rows, panel keyboard/dvh, Escape/focus-return missing, label alignment —
    fixed (44px chips, single scrollable nav row with sticky language button,
    dvh with vh fallback, Escape + focus return).
15. CONTRIBUTING.md was stale LAB 61 battery wording — rewritten for LAB 62.
16. Module coupling: invalid point/reflectance killed lumen/daylight/energy —
    decoupled via room/flux/power base validity (incl. daylight facade).
17. NPV annuity catastrophic cancellation at tiny discount rates — expm1/log1p form.

## Round 2 — 5 re-check testers
Re-checked the fixes above (Sabouna/CSV-mode, CSV strictness, daylight/UGR/
equations/decoupling, bilingual/export, charts/performance/phone/a11y).
Residuals they found were also fixed: daylight facade still coupled to section 1,
chips duplicate min-height, line-chart zero-max label, select double-fire,
initial aria-label language, hourly synthetic row label, two unqualified KPIs,
Sabouna cue/topic edges (CSV autonomy, luminaires, Arabic credit/name), and
quoted-header field-count strictness. Coordinator re-ran `node --check` and the
full self-test harness after these final fixes: PASS.

## Not tested
- Live browser rendering, GitHub Pages serving, and iPhone appearance (parent
  publishes and verifies live; Mortada's phone is the final verdict).
- The remote Sabouna assistant endpoint was not called by testers (payload and
  honest-failure path verified in code only).
