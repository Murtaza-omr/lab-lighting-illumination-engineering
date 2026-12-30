# Model notes — LAB 62 (educational, simplified models labelled)

Educational only. Not a lighting design, not a compliance certification
(EN 12464 or otherwise), and no manufacturer IES photometry is used.

## 1 Photometry (point sources, constant entered intensity)
`E = Σ I·h/(h²+dx²+dy²)^1.5` per luminaire (inverse-square × cosine,
cosθ = h/d). Layout is a regular rows×cols grid; workplane grid 20×12 cell
centres. Efficacy `Φ/P`, source luminance approx. `I/A`, reflected exitance
`ρ·Eavg`. Intensity and flux are independent entered values; no angular
distribution, interreflection, obstruction or maintenance effects.

## 2 Lumen method (simplified editable CU table)
`RCR = 5h(L+W)/(L·W)`, cavity height = ceiling − workplane − suspension.
CU linearly interpolated from a user-editable table at RCR 1–5, capped at the
ends outside that range (flagged in the UI). The table is a labelled
simplified educational table, not manufacturer data. `N = E·A/(Φ·CU·LLF)`,
achieved `E = N_inst·Φ·CU·LLF/A`, spacing approx. `S = √(A/N)` checked
against the entered S/h criterion.

## 3 Daylight (simplified BRE average DF; labelled synthetic profile)
`DF = (τ·Aw·θ)/(A_surf·(1−ρ²))` (BRE average daylight-factor approximation,
θ in degrees; result in %). A warning flags DF > 15% as outside the
approximation's reliable range. WWR = window / (room length × ceiling). Autonomy-lite and
dimming saving integrate a labelled synthetic sinusoidal exterior profile
(06:00–18:00, entered peak) over occupied hours; saving fraction = mean over occupied steps of min(1, daylight/target)
× entered control effectiveness (per-step capped, defaults ≈72.0%). Not a sky
model, climate-based simulation or glare assessment.

## 4 Color & quality (entered CCT/CRI; labelled approximations)
CCT/CRI are entered lamp values, never computed from a spectrum. Chromaticity
uses a labelled simplified Planckian-locus approximation (Kim et al. style
polynomials), shown only for 2200–6500 K. Flicker percent
`100(Imax−Imin)/(Imax+Imin)`; flicker index numerically integrates the chosen
waveform (sine/square/triangle) at modulation depth `(Imax−Imin)/(Imax+Imin)`.
UGR estimate `8·log10[(0.25/Lb)·N·Ls²ω/p²]` from entered approximate inputs —
explicitly labelled simplified, NOT a standards UGR calculation (which needs
layout, observer positions and photometry).

## 5 Energy & retrofit (labelled input-dependent / simplified economics)
`LPD = N·P/A`; annual `kWh = P_kW·hours·days·f_occ·f_day`; cost and CO₂ use
the entered tariff/emission factor. Retrofit compares entered old count/power
on the same schedule; simple payback and NPV-lite with entered discount rate,
life and maintenance saving. Labelled simplified economics, not a feasibility
study; no demand charges, escalation or lamp-life modelling.

## 6 Street & emergency (labelled simplified)
Road grid 61×15 points between two adjacent single-side poles at constant
entered intensity (no photometric distribution, no neighbouring spans beyond
the two poles). `U0 = Emin/Eavg`, `U1 = Emin/Emax`. Road luminance approx.
`L ≈ q0·Eavg`; threshold increment estimate `TI ≈ 65·Lv/L^0.8` with entered
veiling luminance — labelled simplified. Emergency battery
`Ah = P·t/(V·η·DoD)`, duration inverse — labelled simplified, not a certified
emergency-lighting design.

## 7 Survey CSV (strict)
Header exactly `x_m,y_m,lux` (grid) or `hour,lux` (hourly). Strict numeric
cells (quoted fields parsed, BOM stripped, CRLF accepted), stray spaces,
blank lines, extra columns, duplicates and out-of-range values rejected with
line numbers; 5000-row cap; no silent normalization. Statistics: mean/min/
max, U0/U1, % below entered target, or hourly autonomy.
