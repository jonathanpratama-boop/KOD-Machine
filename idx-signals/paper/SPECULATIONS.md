# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-29T10:28:18Z from `paper/speculations.jsonl`: 916 sets sealed, 2128 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 117 sets over 35 signal sessions (2026-10-29 .. 2026-12-29, 3.16 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 105 | 78 | 78 | 28 | -5.87% | -7.56% | -0.81% | -5.06% | -2.70 | 0.994 | 60 / next 120 | not eligible at the n>=60 look; continues |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.131 (register per-session sd) | 387 | 62 | 16 | 14 |

PATH20 windows resolved: 86; NEXT1: 110.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 105 | 0.152 | 0.013 | 0.183 | 0.1301 | 0.2500 | 0.1428 |
| FADE10_5 | 78 | 0.436 | 0.083 | 0.359 | 0.2518 | 0.2500 | 0.2502 |
| GAIN0_5 | 78 | 0.282 | 0.410 | 0.311 | 0.2033 | 0.2500 | 0.2221 |
| BEATS_TWINS_5 | 78 | 0.346 | 0.492 | 0.500 | 0.2500 | 0.2500 | 0.2465 |
| RUN30_20 | 86 | 0.221 | 0.056 | 0.500 | 0.2500 | 0.2500 | 0.1838 |
| DOUBLE_20 | 86 | 0.023 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.0813 |
| DOWN10_1 | 109 | 0.000 | 0.000 | 0.106 | 0.0528 | 0.2500 | 0.0459 |
| UP10_1 | 109 | 0.202 | 0.017 | 0.305 | 0.1702 | 0.2500 | 0.1676 |
| BEATS_TWINS_1 | 109 | 0.394 | 0.480 | 0.500 | 0.2500 | 0.2500 | 0.2431 |

## US: 740 sets over 39 signal sessions (2026-10-27 .. 2026-12-28, 18.97 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 543 | 543 | 543 | 33 | -8.53% | -13.59% | -3.08% | -5.45% | -1.33 | 0.904 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.165 (register per-session sd) | 613 | 98 | 25 | n/a |

PATH20 windows resolved: 314; NEXT1: 642.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 543 | 0.179 | 0.058 | 0.154 | 0.1473 | 0.2500 | 0.1520 |
| FADE10_5 | 543 | 0.547 | 0.311 | 0.403 | 0.2685 | 0.2500 | 0.2501 |
| GAIN0_5 | 543 | 0.287 | 0.342 | 0.425 | 0.2237 | 0.2500 | 0.2093 |
| BEATS_TWINS_5 | 543 | 0.365 | 0.496 | 0.500 | 0.2500 | 0.2500 | 0.2364 |
| RUN30_20 | 314 | 0.283 | 0.178 | 0.500 | 0.2500 | 0.2500 | 0.2125 |
| DOUBLE_20 | 314 | 0.089 | 0.040 | 0.500 | 0.2500 | 0.2500 | 0.0946 |
| DOWN10_1 | 642 | 0.326 | 0.072 | 0.313 | 0.2235 | 0.2500 | 0.2214 |
| UP10_1 | 642 | 0.198 | 0.060 | 0.226 | 0.1640 | 0.2500 | 0.1646 |
| BEATS_TWINS_1 | 624 | 0.425 | 0.501 | 0.500 | 0.2500 | 0.2500 | 0.2458 |

## CRYPTO: 59 sets over 36 signal sessions (2026-10-27 .. 2026-12-28, 1.02 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 52 | 52 | 52 | 32 | -8.55% | -21.72% | -4.58% | -3.97% | -0.48 | 0.681 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.563 (register per-session sd) | 7125 | 1140 | 285 | 8 |

PATH20 windows resolved: 42; NEXT1: 54.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 52 | 0.096 | 0.019 | 0.185 | 0.0947 | 0.2500 | 0.1666 |
| FADE10_5 | 52 | 0.692 | 0.273 | 0.511 | 0.2459 | 0.2500 | 0.2518 |
| GAIN0_5 | 52 | 0.212 | 0.308 | 0.314 | 0.1773 | 0.2500 | 0.2172 |
| BEATS_TWINS_5 | 52 | 0.231 | 0.508 | 0.500 | 0.2500 | 0.2500 | 0.2044 |
| RUN30_20 | 42 | 0.143 | 0.067 | 0.500 | 0.2500 | 0.2500 | 0.2010 |
| DOUBLE_20 | 42 | 0.024 | 0.014 | 0.500 | 0.2500 | 0.2500 | 0.1430 |
| DOWN10_1 | 54 | 0.481 | 0.048 | 0.533 | 0.2596 | 0.2500 | 0.2552 |
| UP10_1 | 54 | 0.185 | 0.030 | 0.333 | 0.1781 | 0.2500 | 0.1765 |
| BEATS_TWINS_1 | 54 | 0.333 | 0.500 | 0.500 | 0.2500 | 0.2500 | 0.2298 |

## Latest sealed sets (postcards from the future)

### US BDAI (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-BDAI` (PASS), bound to ledger record `14dd3770d3ef`; set `e6aa4c7096e0`.
Signal close 2.41 (reference 1.32); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): SIEB 1.955, PLUR 1.07, XBIT 2.02, AMS 1.07, AUXX 4.095.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SPPL (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-SPPL` (PASS), bound to ledger record `9165623a858c`; set `863d59b6b91f`.
Signal close 2.86 (reference 2.13); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): THH 2.23, JUNS 3.75, GRCE 2.17, CVV 4.56, CLDI 1.01.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MRNO (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-MRNO` (PASS), bound to ledger record `63470b2436b4`; set `8c31d01d75e5`.
Signal close 0.203 (reference 0.15); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): BEEM 0.5944, CABR 0.569, RNTX 0.5442, ESLA 0.4599, FGL 0.6995.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CTW (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-CTW` (PASS), bound to ledger record `a1cb266bd5e1`; set `e64f31bececd`.
Signal close 1.69 (reference 1.02); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): SMSI 2.18, NEUP 2.89, TKLF 1.78, WVVI 1.75, TXMD 1.9.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TMDE (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-TMDE` (PASS), bound to ledger record `969a217db711`; set `f5411212174d`.
Signal close 0.65 (reference 0.48); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): YTRA 0.99, FBDT 0.9917, CETY 0.94, CLPS 0.95, DXLG 0.4968.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US COOT (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-COOT` (PASS), bound to ledger record `38b0aea55dc7`; set `082f051e7020`.
Signal close 1.66 (reference 1.04); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): HBNB 4.98, RAVE 2.3, JF 1.05, QH 3.71, AENT 4.75.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US RFL (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-RFL` (PASS), bound to ledger record `7a218e3f594d`; set `71132f2709d6`.
Signal close 1.17 (reference 0.883); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): SWAG 1.47, FOXX 2.12, AUXX 4.095, TCRT 2.78, SIEB 1.955.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SXTC (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-SXTC` (PASS), bound to ledger record `dca1c581d833`; set `5b699f15d717`.
Signal close 0.788 (reference 0.411); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): BIRD 0.9381, NPWR 0.6619, HUBC 0.101, MNTK 0.6891, PDSB 0.444.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US UCAR (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-UCAR` (PASS), bound to ledger record `47ab3362ef73`; set `f0040eed8fb7`.
Signal close 6.92 (reference 4.05); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): JOB 7.54, HNNA 10.055, AAPG 15.98, BHV 12.925, FDSB 17.75.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BODI (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-BODI` (PASS), bound to ledger record `4719f24aa3e5`; set `92fb9d6107a5`.
Signal close 2.9 (reference 1.965); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): TORO 3.525, WOK 1.15, ADVB 1.48, GFAI 2.775, ATCX 1.6501.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MWG (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-MWG` (PASS), bound to ledger record `f6971ffd1fd8`; set `3728a48b1a1b`.
Signal close 2.09 (reference 1.465); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): JF 1.05, GRCE 2.17, THH 2.23, CMMB 1.56, CVV 4.56.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GVAI (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-GVAI` (PASS), bound to ledger record `c0b7c910adff`; set `758613a9ecea`.
Signal close 6.14 (reference 4.46); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): ENTA 8.48, RNAC 5.28, PTHS 6.78, SDHC 7.14, PAMT 8.07.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FFR (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-FFR` (PASS), bound to ledger record `c79f985273d0`; set `00990c7977e8`.
Signal close 1.06 (reference 0.715); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): LNSR 4.42, SKIL 3.94, TAOX 1.72, LTRX 3.86, TII 1.7.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US XRX (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-XRX` (PASS), bound to ledger record `b3ff2737064d`; set `25d1d685f3c3`.
Signal close 1.77 (reference 1.31); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): RXT 1.98, MDXG 3.34, LAR 3.67, UROY 2.5, GLAS 1.2.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SNWV (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-SNWV` (PASS), bound to ledger record `01b8f0d2282d`; set `334aaa193e7c`.
Signal close 1.38 (reference 0.97); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): DWSN 1.27, BVC 3.14, POM 1.57, YHC 1.29, LABT 2.751.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ENRD (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-ENRD` (PASS), bound to ledger record `81ef05bbbf9d`; set `e3f9e1a95b17`.
Signal close 0.42 (reference 0.3); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): CATX 0.7365, CBUS 0.6005, POLA 0.2402, TRX 0.7278, NPWR 0.6619.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US RPGL (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-RPGL` (PASS), bound to ledger record `e3178180965b`; set `671fdfc00f98`.
Signal close 29.81 (reference 22.71); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom): MAAS 20.33, SIF 31.83, ESP 42.5, CCEC 20.69, VTVT 20.6.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SCAG (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-SCAG` (PASS), bound to ledger record `837f11dec226`; set `0b3f040f89fa`.
Signal close 1.65 (reference 1.18); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): RML 3.31, WCT 4.23, DTST 2.32, HTT 1.44, ADVB 1.48.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FLX (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-FLX` (PASS), bound to ledger record `815c60b06561`; set `4e241ff375ab`.
Signal close 2.27 (reference 1.64); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): THCH 1.355, ASRV 4.77, BMMX 3.13, BMHL 4.29, EDTK 1.04.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NIVF (2026-12-28) - sealed 2026-12-28T23:20:24Z, cutoff 2026-12-29T13:30:00Z
Decision `SCAN-US-2026-12-28-G2_RET30-NIVF` (PASS), bound to ledger record `c650651e2f70`; set `5eef3300e37a`.
Signal close 1.46 (reference 0.007); entry: the next session's opening print.
Tag: 20 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): BBCI 3.64, BESS 2.51, FRMM 3.15, MOVE 3.87, SY 1.98.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.283 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.089 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO HOME (2026-12-28) - sealed 2026-12-29T00:26:10Z, cutoff 2026-12-29T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-28-G2_RET30-HOME` (PASS), bound to ledger record `0666b0d2f4bf`; set `57ddcfbf9924`.
Signal close 0.01424 (reference 0.0092); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.01424 at 2026-12-29T00:26:14Z.
Tag: 3 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom+dd): SPK 0.014266, SAPIEN 0.04057, LISTA 0.0828, KAIA 0.02449, JST 0.17111.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.128 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.026 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.481 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.185 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO BANK (2026-12-28) - sealed 2026-12-29T00:26:10Z, cutoff 2026-12-29T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-28-G2_RET30-BANK` (PASS), bound to ledger record `d1ba16faafc0`; set `2cf689139eef`.
Signal close 0.0181 (reference 0.0134); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.0179 at 2026-12-29T00:26:12Z.
Tag: 3 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom): KAIA 0.02449, SHELL 0.02618, JST 0.17111, SAPIEN 0.04057, LISTA 0.0828.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.128 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.026 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.481 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.185 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO FRAX (2026-12-28) - sealed 2026-12-29T00:26:10Z, cutoff 2026-12-29T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-28-G2_RET30-FRAX` (PASS), bound to ledger record `6215ce1a07b3`; set `1f22dbe7ea1e`.
Signal close 0.5251 (reference 0.3645); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.4951 at 2026-12-29T00:26:13Z.
Tag: 3 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom+dd): SENT 0.02719, INIT 0.25047, STRK 0.05452, ALLO 0.1704, 币安人生 0.5379.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.128 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.026 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.481 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.185 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX GMTD (2026-12-29) - sealed 2026-12-29T10:28:15Z, cutoff 2026-12-30T01:45:00Z
Decision `SCAN-2026-12-29-F1_ARA-GMTD` (PASS), bound to ledger record `d5a95fcbfe75`; set `4c9302f9f399`.
Signal close 765 (reference 615.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 5 flags today vs trailing median 3.0 -> hot_day = True.
Twins (band+liq+mom): DMND 550, PNGO 3400, PUDP 204, NICK 2500, DUTI 4670.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.221 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX GOLD (2026-12-29) - sealed 2026-12-29T10:28:15Z, cutoff 2026-12-30T01:45:00Z
Decision `SCAN-2026-12-29-F1_ARA-GOLD` (PASS), bound to ledger record `99a0f840aeac`; set `df0a7eb9be66`.
Signal close 500 (reference 402.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 5 flags today vs trailing median 3.0 -> hot_day = True.
Twins (band+liq+mom+dd): AMOR 336, CEKA 2140, MEGA 1990, CASA 1875, GOOD 262.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.221 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX ASPI (2026-12-29) - sealed 2026-12-29T10:28:15Z, cutoff 2026-12-30T01:45:00Z
Decision `SCAN-2026-12-29-F1_ARA-ASPI` (PASS), bound to ledger record `d8737f0c215d`; set `46608a76f0b9`.
Signal close 715 (reference 575.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 5 flags today vs trailing median 3.0 -> hot_day = True.
Twins (band+liq+mom): ARNA 500, MGRO 655, MPMX 1055, TUGU 1195, MKAP 1155.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.221 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

## Latest resolutions

| Set | Window | Status | Candidate | Net | Twins mean | Diff | Cone (candidate / twins' rate) |
|---|---|---|---|---:|---:|---:|---|
| US-2026-11-27-G2_RET30-NXAT | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.33, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-AEHL | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.40, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-AMOD | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.40, DOUBLE_20=0/0.20 |
| US-2026-11-27-G2_RET30-FOFO | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.00, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-RAYA | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.50, DOUBLE_20=0/0.50 |
| US-2026-11-27-G2_RET30-MPU | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-SCLX | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.00, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-AIIO | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.20, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-BBCI | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.60, DOUBLE_20=0/0.20 |
| US-2026-11-27-G2_RET30-SPRC | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.25, DOUBLE_20=0/0.25 |
| US-2026-11-27-G2_RET30-GOVX | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.40, DOUBLE_20=1/0.20 |
| US-2026-11-27-G2_RET30-SIDU | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.40, DOUBLE_20=0/0.20 |
| US-2026-11-27-G2_RET30-ECX | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.33, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-WXM | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.20, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-HUDI | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-FISN | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.20, DOUBLE_20=0/0.20 |
| US-2026-11-27-G2_RET30-GMEX | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.20, DOUBLE_20=0/0.00 |
| US-2026-11-27-G2_RET30-YAAS | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.33, DOUBLE_20=0/0.33 |
| US-2026-11-27-G2_RET30-SGLY | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| US-2026-12-24-G2_RET30-FBLG | NEXT1 | UNRESOLVABLE (recorded signal close 0.0316 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-24-G2_RET30-SGLY | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-24-G2_RET30-CLRB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.40, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-24-G2_RET30-AXNX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-24-G2_RET30-BQ | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-24-G2_RET30-TEAD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=? |
| US-2026-12-24-G2_RET30-WNW | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-24-G2_RET30-JUNS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-24-G2_RET30-TAOP | NEXT1 | UNRESOLVABLE (recorded signal close 0.2926 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-24-G2_RET30-JDZG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-24-G2_RET30-RGP | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-24-G2_RET30-NUCL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-24-G2_RET30-REBN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-24-G2_RET30-MWYN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-24-G2_RET30-LGVN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-24-G2_RET30-RFL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1 |
| US-2026-12-24-G2_RET30-CBUS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=? |
| CRYPTO-2026-12-08-G2_RET30-EDEN | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.20, DOUBLE_20=0/0.00 |
| CRYPTO-2026-12-08-G2_RET30-PORTAL | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.20, DOUBLE_20=0/0.20 |
| CRYPTO-2026-12-08-G2_RET30-SNXXB | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| CRYPTO-2026-12-22-G2_RET30-CYPHB | BASE5 | RESOLVED | TRADED | +19.99% | -7.37% | +27.36% | RUN30_5=0/0.00, FADE10_5=0/0.40, GAIN0_5=1/0.20, BEATS_TWINS_5=1/0.60 |

