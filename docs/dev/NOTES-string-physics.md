# String physics beyond steel (B27)

`gtrsnipe/guitar/strings.py` models steel strings only: plain music wire, nickel round-wound
(UW = 0.83 x solid steel of the same gauge, fitted to D'Addario EXL110). Most of the classtab
corpus is for nylon-strung classical guitar. This note collects the published numbers a nylon
model (and a phosphor bronze factor) would be calibrated on. Gathered 2026-11-15/16. No code yet.

All fits use the model's own formula, T [lb] = UW [lb/in] x (2 L f)^2 / 386.4, and quote UW as
an effective density (UW / cross-section of the outer diameter) or as a ratio to solid steel of
the same gauge.

## What carries over from steel, and what doesn't

- **Material-free, already right:** tension relative to the string's normal tension is
  (f / f0)^2 for any string, so the slack / tight / hazard verdicts hold on nylon.
- **Steel-only:** plain-string stress and breaking pitch (density and strength), `impossible`,
  absolute tensions in lb, the 0.83 wound factor, the restring catalog, and the defaults
  (10-46 set, 25.5" scale).
- **Classical construction:** trebles are solid monofilament (nylon, or fluorocarbon / "carbon");
  basses are metal wrap (silver-plated copper, or bronze) over a multifilament nylon core.
- Nothing tells gtrsnipe a tab is for classical guitar; the material would have to be a flag or
  a profile.

## Published charts

**D'Addario EJ45 Pro-Arte Nylon, normal tension** (D'Addario's String Tension calculator, 25.5",
A440; the old tension PDF has been replaced by the calculator; copied 2026-11-16 by scottvr).
Total 85.8 lb.

| string | type | gauge | lb |
|---|---|---|---|
| E4 | clear nylon mono | .028 | 16.2 |
| B3 | clear nylon mono | .032 (set listing .0322) | 12.0 |
| G3 | clear nylon mono | .040 (set listing .0403) | 11.9 |
| D3 | silver-plated copper, round wound | .029 | 15.6 |
| A2 | silver-plated copper, round wound | .035 | 15.9 |
| E2 | silver-plated copper, round wound | .043 | 14.2 |

**Savarez 520R** (Savarez's chart, scale length not stated; diameters given in mm, rounded).

| string | mm | in | kg | lb |
|---|---|---|---|---|
| E4 | 0.70 | .028 | 6.9 | 15.23 |
| B3 | 0.82 | .032 | 5.4 | 11.92 |
| G3 | 1.02 | .040 | 5.4 | 11.92 |
| D3 (wound) | 0.74 | .029 | 6.9 | 15.30 |
| A2 (wound) | 0.85 | .034 | 6.3 | 13.95 |
| E2 (wound) | 1.07 | .042 | 6.3 | 13.91 |

**Elixir Phosphor Bronze NANOWEB 12-String Light, 16152** (Elixir's chart, 25.5", "an
approximation", whole lb). Main course .010/16 .014/18 .023w/27 .030w/26 .039w/24 .047w/20;
second course .010/16 .014/18 .009/19 .012/19 .018/23 .027w/26. Total 251.

**Ernie Ball Ernesto Palla Black & Silver 2406** (medium): trebles .028 .032 .040 black nylon,
basses .030 .036 .042 silver-plated copper over nylon multifilament. Ernie Ball publishes no
per-string tension; any figure for this set would be an estimate from the fits below.

## Fits

**Nylon trebles: one constant.** Effective density:

| | E4 | B3 | G3 |
|---|---|---|---|
| EJ45 (25.5") | 996 | 994-1006 | 999-1014 |
| Savarez 520R (25.5" / 650 mm) | 966 / 959 | 982 / 975 | 1007 / 1000 |

kg/m^3; the ranges are the two published gauges. About 1000 kg/m^3 (0.127 x steel) reproduces
EJ45 to ~1%; Savarez's trebles sit 0-4% lower, within what its rounded diameters allow (0.70 mm
+-0.005 is +-3% in density). The harp-string papers below measure bulk nylon at 1067-1159 kg/m^3;
they also find working tension ~10% below the notional value because a strung string stretches
and thins. That probably accounts for the gap, but it is not established.

**Nylon-core basses: no single factor.** UW / solid steel of the same gauge:

| | D3 | A2 | E2 |
|---|---|---|---|
| EJ45 | 0.574 (.029) | 0.715 (.035) | 0.754 (.043) |
| Savarez 520R (25.5") | 0.558 (.029) | 0.687 (.034) | 0.770 (.042) |

The metal wrap's share grows with gauge, so the model needs a per-gauge table (interpolated in
diameter), not one `WOUND_FACTOR`. Two makers agree to within ~4%.

**Phosphor bronze wound (steel core), Elixir 16152:** the plain strings match the steel model
within rounding (~0.5 lb); the wound ones need UW = 0.87-0.89 x solid steel against the nickel
0.83. A phosphor bronze factor of ~0.88 for acoustic sets.

**Sanity check from the 12-string:** the octave G (.009 at G4, 25.5") sits at 75% of breaking
stress in the plain-steel model, the RISKY_AT band. It is the string 12-string players know
breaks first.

## Strength: still missing

Working stress at pitch, EJ45 trebles (25.5"): E4 181 MPa, B3 102, G3 64; Savarez E4 176 MPa.
Lynch-Aird & Woodhouse report harp top strings at ~200 MPa and "close to their ultimate breaking
stress", so a classical high E likely has less margin than a steel one (53% of UTS at E4); +1
semitone puts the EJ45 E at 203 MPa, +2 at 228. Neither paper's text gives a numeric breaking
stress (the figures may; they weren't readable here). Fluorocarbon: higher breaking stress than
nylon but breaks at lower strain. A nylon `impossible` / `breaks` verdict needs a sourced UTS;
until then the honest output is the ratio verdicts plus a "nylon top string near its limit" note.

## Sources

- D'Addario String Tension calculator, EJ45 (daddario.com; product page
  https://www.daddario.com/products/guitar/classical-guitar/pro-arte-nylon/ej45-pro-arte-nylon-normal-tension/)
- Savarez 520R tension chart (supplied by scottvr)
- Elixir tension chart, https://global.elixirstrings.com/node/56
- Ernesto Palla 2406 gauges: retailer listings (Full Compass, The Fret Shop)
- N. Lynch-Aird & J. Woodhouse, "Mechanical Properties of Nylon Harp Strings", *Materials*
  10(5):497 (2017), https://pmc.ncbi.nlm.nih.gov/articles/PMC5459001/ : density 1067-1159 kg/m^3,
  strains up to 20%, working tension ~10% below notional, creep over days to weeks.
- N. Lynch-Aird & J. Woodhouse, "Comparison of Mechanical Properties of Natural Gut and Synthetic
  Polymer Harp Strings", *Materials* (2018), https://pmc.ncbi.nlm.nih.gov/articles/PMC6266393/ :
  nylon 1072-1159, fluorocarbon 1729-1819, gut 1320-1325 kg/m^3; tension below notional by ~10%
  nylon, ~14% fluorocarbon, ~6% gut.
