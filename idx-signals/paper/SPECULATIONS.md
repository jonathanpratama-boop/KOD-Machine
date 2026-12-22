# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-22T23:01:26Z from `paper/speculations.jsonl`: 838 sets sealed, 1884 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 111 sets over 32 signal sessions (2026-10-29 .. 2026-12-22, 3.26 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 105 | 78 | 78 | 28 | -5.87% | -7.56% | -0.81% | -5.06% | -2.70 | 0.994 | 60 / next 120 | not eligible at the n>=60 look; continues |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.131 (register per-session sd) | 387 | 62 | 16 | 13 |

PATH20 windows resolved: 79; NEXT1: 106.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 105 | 0.152 | 0.013 | 0.183 | 0.1301 | 0.2500 | 0.1428 |
| FADE10_5 | 78 | 0.436 | 0.083 | 0.359 | 0.2518 | 0.2500 | 0.2502 |
| GAIN0_5 | 78 | 0.282 | 0.410 | 0.311 | 0.2033 | 0.2500 | 0.2221 |
| BEATS_TWINS_5 | 78 | 0.346 | 0.492 | 0.500 | 0.2500 | 0.2500 | 0.2465 |
| RUN30_20 | 79 | 0.203 | 0.058 | 0.500 | 0.2500 | 0.2500 | 0.1739 |
| DOUBLE_20 | 79 | 0.025 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.0885 |
| DOWN10_1 | 105 | 0.000 | 0.000 | 0.110 | 0.0548 | 0.2500 | 0.0476 |
| UP10_1 | 105 | 0.190 | 0.015 | 0.309 | 0.1636 | 0.2500 | 0.1609 |
| BEATS_TWINS_1 | 105 | 0.381 | 0.481 | 0.500 | 0.2500 | 0.2500 | 0.2401 |

## US: 676 sets over 36 signal sessions (2026-10-27 .. 2026-12-22, 18.78 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 541 | 541 | 541 | 33 | -8.56% | -13.59% | -3.09% | -5.47% | -1.35 | 0.907 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.167 (register per-session sd) | 627 | 101 | 26 | n/a |

PATH20 windows resolved: 211; NEXT1: 555.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 541 | 0.177 | 0.058 | 0.154 | 0.1465 | 0.2500 | 0.1512 |
| FADE10_5 | 541 | 0.547 | 0.311 | 0.403 | 0.2686 | 0.2500 | 0.2501 |
| GAIN0_5 | 541 | 0.287 | 0.342 | 0.425 | 0.2236 | 0.2500 | 0.2089 |
| BEATS_TWINS_5 | 541 | 0.364 | 0.497 | 0.500 | 0.2500 | 0.2500 | 0.2363 |
| RUN30_20 | 211 | 0.256 | 0.148 | 0.500 | 0.2500 | 0.2500 | 0.2040 |
| DOUBLE_20 | 211 | 0.081 | 0.032 | 0.500 | 0.2500 | 0.2500 | 0.0938 |
| DOWN10_1 | 555 | 0.326 | 0.073 | 0.311 | 0.2243 | 0.2500 | 0.2218 |
| UP10_1 | 555 | 0.202 | 0.061 | 0.230 | 0.1671 | 0.2500 | 0.1679 |
| BEATS_TWINS_1 | 544 | 0.426 | 0.500 | 0.500 | 0.2500 | 0.2500 | 0.2462 |

## CRYPTO: 51 sets over 31 signal sessions (2026-10-27 .. 2026-12-21, 1.00 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 50 | 50 | 50 | 30 | -10.18% | -22.44% | -4.73% | -5.45% | -0.69 | 0.753 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.572 (register per-session sd) | 7375 | 1180 | 295 | 10 |

PATH20 windows resolved: 30; NEXT1: 48.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 50 | 0.080 | 0.020 | 0.185 | 0.0845 | 0.2500 | 0.1562 |
| FADE10_5 | 50 | 0.720 | 0.276 | 0.511 | 0.2453 | 0.2500 | 0.2415 |
| GAIN0_5 | 50 | 0.180 | 0.304 | 0.314 | 0.1656 | 0.2500 | 0.1995 |
| BEATS_TWINS_5 | 50 | 0.200 | 0.508 | 0.500 | 0.2500 | 0.2500 | 0.1874 |
| RUN30_20 | 30 | 0.067 | 0.040 | 0.500 | 0.2500 | 0.2500 | 0.1690 |
| DOUBLE_20 | 30 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.1667 |
| DOWN10_1 | 48 | 0.500 | 0.054 | 0.540 | 0.2596 | 0.2500 | 0.2556 |
| UP10_1 | 48 | 0.188 | 0.033 | 0.350 | 0.1826 | 0.2500 | 0.1808 |
| BEATS_TWINS_1 | 48 | 0.354 | 0.496 | 0.500 | 0.2500 | 0.2500 | 0.2369 |

## Latest sealed sets (postcards from the future)

### US CPHI (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-CPHI` (PASS), bound to ledger record `8c23a27f91c3`; set `c928383d1173`.
Signal close 0.7245 (reference 0.45); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): WKSP 0.3651, LZMH 0.9295, JZXN 0.93, WETH 0.8282, MLSS 0.3.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NAMI (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-NAMI` (PASS), bound to ledger record `a1029fbbcc17`; set `e4a57cc08424`.
Signal close 0.98 (reference 0.75); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): RKDA 0.1416, YCBD 0.256, TURB 0.5911, GDTC 0.6034, STKS 0.71.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US VBIO (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-VBIO` (PASS), bound to ledger record `a9bb7d9fd2d9`; set `a38d6d3c8a70`.
Signal close 2.23 (reference 1.45); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): BYAH 1.16, ZOOZ 4.76, BMRA 1.29, GNLN 1.27, ACON 1.63.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JUNS (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-JUNS` (PASS), bound to ledger record `177bab29bd43`; set `17f0df3fbc44`.
Signal close 2.84 (reference 2.15); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): OPTH 3.44, TRBG 3.145, CITR 2.59, PHUN 1.7, GRAN 1.37.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FLD (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-FLD` (PASS), bound to ledger record `9bcce02f7cc2`; set `04a6adf73810`.
Signal close 0.265 (reference 0.173); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): NSTR 0.27, AIDX 0.1415, MKDW 0.7399, DCGO 0.1929, VJET 0.2745.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US AIMD (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-AIMD` (PASS), bound to ledger record `e2347eb2060a`; set `4b1541ad91b0`.
Signal close 0.7936 (reference 0.586); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): SAEN 0.33, MYSE 0.6096, LGPS 0.5333, GP 0.6213, CISO 0.098.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US HAIN (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-HAIN` (PASS), bound to ledger record `a95fbb9e1165`; set `c76cf2e43ace`.
Signal close 0.1143 (reference 0.07); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): FFR 0.563, SDEV 0.615, SRFM 0.5067, FGL 0.695, BATL 0.6303.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CELU (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-CELU` (PASS), bound to ledger record `27911ffb03f9`; set `8d6110c39a2d`.
Signal close 0.733 (reference 0.505); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): AACG 0.5211, TRAW 0.23, LIQT 0.268, CYN 0.2607, SDA 0.2854.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NCI (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-NCI` (PASS), bound to ledger record `8c92087e9af6`; set `5b00e9df13a1`.
Signal close 4.95 (reference 3.614); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): NEXR 1.28, NXTS 2.05, CHGA 1.04, MCRB 1.41, ANTA 1.5.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FRGT (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-FRGT` (PASS), bound to ledger record `7df2c0e0b928`; set `780a27b57218`.
Signal close 1.13 (reference 0.265); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): TNON 1.08, FABC 1.24, ATPC 1.56, ARAI 1.96, INBS 1.49.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US DFSC (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-DFSC` (PASS), bound to ledger record `338700588c34`; set `4cb3fd370470`.
Signal close 8.73 (reference 6.155); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): BHV 12.74, LGL 6.86, BANL 7.8, NXTT 5.8, JXG 16.35.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SIF (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-SIF` (PASS), bound to ledger record `32ae375bfd1e`; set `7e77156f4726`.
Signal close 31.89 (reference 21.67); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): FRD 41.88, MLPB 28.5741, PRPO 23.37, KEN 66.46, SMID 31.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SOC (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-SOC` (PASS), bound to ledger record `b4db2bea2d72`; set `783370a5aec0`.
Signal close 0.6403 (reference 0.462); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom): ALLO 0.7242, SIDU 0.989, GERN 0.9764, RR 0.6983, IVVD 0.53.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US DAVA (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-DAVA` (PASS), bound to ledger record `c3add52d8d49`; set `4d5e161ccee1`.
Signal close 1.6 (reference 1.19); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): NFGC 1.33, CMTG 1.42, OWLT 3.78, SY 1.99, ADCT 1.44.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US KLXE (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-KLXE` (PASS), bound to ledger record `779d8c5288fe`; set `ef53f03ca52e`.
Signal close 1.16 (reference 0.85); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): HOVR 1.36, CCLD 2.22, MXCT 1.51, YSG 2.45, NCMI 1.71.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SNES (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-SNES` (PASS), bound to ledger record `a07f6026c7fa`; set `6638b9db6dbb`.
Signal close 0.7717 (reference 0.589); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): TRAW 0.23, ENSC 0.4253, CELZ 0.4701, BFRI 0.6532, VNTG 0.4768.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US UAMY (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-UAMY` (PASS), bound to ledger record `b48a47fb21e1`; set `b8751f37f55a`.
Signal close 2.97 (reference 2.18); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): LWLG 3.04, ACDC 3.39, STLN 3.65, XXI 4.58, JMIA 4.69.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US AATD (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-AATD` (PASS), bound to ledger record `26f3ede07c85`; set `d3f0eb4e39e8`.
Signal close 14.05 (reference 2.66); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): BGX 11.33, TCX 18.045, WYY 10.42, ICCC 13.47, FATN 5.07.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ZBAO (2026-12-22) - sealed 2026-12-22T23:00:10Z, cutoff 2026-12-23T13:30:00Z
Decision `SCAN-US-2026-12-22-G2_RET30-ZBAO` (PASS), bound to ledger record `a9e73e0645d7`; set `acd60fc3934f`.
Signal close 3.19 (reference 0.106); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): ZVIA 1.02, VRCA 3.3, FRMM 3.07, NVA 2.74, SMX 3.06.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.256 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.081 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.202 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO HOME (2026-12-21) - sealed 2026-12-22T00:25:35Z, cutoff 2026-12-22T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-21-G2_RET30-HOME` (PASS), bound to ledger record `c212e75ac857`; set `070871276348`.
Signal close 0.00652 (reference 0.00307); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.00634 at 2026-12-22T00:25:37Z.
Tag: 1 flags today vs trailing median 1.0 -> hot_day = False.
Twins (band+liq+mom): IOTX 0.002784, NOT 0.000278, BANANAS31 0.004758, XVG 0.001406, ZIL 0.000849.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.067 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.000 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.500 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.188 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX ECII (2026-12-22) - sealed 2026-12-22T10:28:11Z, cutoff 2026-12-23T01:45:00Z
Decision `SCAN-2026-12-22-F1_ARA-ECII` (PASS), bound to ledger record `cf71d929f089`; set `e96123c84c3e`.
Signal close 135 (reference 100.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 3 flags today vs trailing median 3.5 -> hot_day = False.
Twins (band+liq+mom+dd): HAJJ 105, HYGN 171, WGSH 105, AGRS 53, OLIV 50.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.195 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.026 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.192 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX SHID (2026-12-22) - sealed 2026-12-22T10:28:11Z, cutoff 2026-12-23T01:45:00Z
Decision `SCAN-2026-12-22-F1_ARA-SHID` (PASS), bound to ledger record `5bf56ed7d621`; set `81f80b2fba32`.
Signal close 640 (reference 515.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 3 flags today vs trailing median 3.5 -> hot_day = False.
Twins (band+liq+mom+dd): YUPI 1110, CITA 2750, EKAD 292, TLDN 505, ELPI 416.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.195 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.026 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.192 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX TRUK (2026-12-22) - sealed 2026-12-22T10:28:11Z, cutoff 2026-12-23T01:45:00Z
Decision `SCAN-2026-12-22-F1_ARA-TRUK` (PASS), bound to ledger record `bd0c13f14ac0`; set `dd2479ebce1b`.
Signal close 5175 (reference 4140.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 3 flags today vs trailing median 3.5 -> hot_day = False.
Twins (band+liq+mom): BYAN 8425, SINI 8575, AADI 9025, INKP 5575, PKPK 6025.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.195 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.026 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.192 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

## Latest resolutions

| Set | Window | Status | Candidate | Net | Twins mean | Diff | Cone (candidate / twins' rate) |
|---|---|---|---|---:|---:|---:|---|
| US-2026-12-11-G2_RET30-ELPW | BASE5 | RESOLVED | TRADED | -14.31% | -13.90% | -0.40% | RUN30_5=0/0.00, FADE10_5=1/0.40, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.60 |
| US-2026-12-11-G2_RET30-CABO | BASE5 | RESOLVED | TRADED | -16.17% | +28.25% | -44.42% | RUN30_5=0/0.40, FADE10_5=1/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.40 |
| US-2026-12-11-G2_RET30-AIIO | BASE5 | RESOLVED | TRADED | +0.25% | -7.69% | +7.94% | RUN30_5=0/0.00, FADE10_5=0/0.20, GAIN0_5=1/0.00, BEATS_TWINS_5=1/0.40 |
| US-2026-12-11-G2_RET30-AUC | BASE5 | RESOLVED | TRADED | -43.75% | -4.97% | -38.78% | RUN30_5=0/0.00, FADE10_5=1/0.40, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.60 |
| US-2026-12-11-G2_RET30-LZMH | BASE5 | RESOLVED | TRADED | -2.76% | +0.35% | -3.11% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-11-G2_RET30-SFIX | BASE5 | RESOLVED | TRADED | +1.56% | -3.62% | +5.18% | RUN30_5=0/0.00, FADE10_5=0/0.20, GAIN0_5=1/0.40, BEATS_TWINS_5=1/0.40 |
| US-2026-12-11-G2_RET30-VEEA | BASE5 | RESOLVED | TRADED | -20.33% | +9.78% | -30.11% | RUN30_5=0/0.40, FADE10_5=1/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.60 |
| US-2026-12-11-G2_RET30-FISN | BASE5 | RESOLVED | TRADED | -15.59% | +7.92% | -23.50% | RUN30_5=0/0.20, FADE10_5=1/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.40 |
| US-2026-12-11-G2_RET30-BLIV | BASE5 | RESOLVED | TRADED | -0.73% | -4.97% | +4.25% | RUN30_5=0/0.00, FADE10_5=0/0.20, GAIN0_5=0/0.00, BEATS_TWINS_5=1/0.60 |
| US-2026-12-11-G2_RET30-ZSQR | BASE5 | RESOLVED | TRADED | +7.90% | -9.41% | +17.31% | RUN30_5=0/0.00, FADE10_5=0/0.40, GAIN0_5=1/0.20, BEATS_TWINS_5=1/0.60 |
| US-2026-12-11-G2_RET30-PSIG | BASE5 | RESOLVED | TRADED | -9.62% | +354.04% | -363.66% | RUN30_5=0/0.50, FADE10_5=0/0.00, GAIN0_5=0/1.00, BEATS_TWINS_5=0/0.50 |
| US-2026-12-18-G2_RET30-TKLF | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-18-G2_RET30-JUNS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.25, BEATS_TWINS_1=0/0.50 |
| US-2026-12-18-G2_RET30-BGLC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.50, BEATS_TWINS_1=1/0.50 |
| US-2026-12-18-G2_RET30-BDRX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.25, UP10_1=0/0.00, BEATS_TWINS_1=1/0.50 |
| US-2026-12-18-G2_RET30-CGTL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-18-G2_RET30-MOBX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=1/0.60 |
| US-2026-12-18-G2_RET30-ZDGE | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-18-G2_RET30-EUDA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.20, BEATS_TWINS_1=1/0.60 |
| US-2026-12-18-G2_RET30-TVGN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-18-G2_RET30-CABO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.40, BEATS_TWINS_1=0/0.60 |
| US-2026-12-18-G2_RET30-PARA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-18-G2_RET30-TRVG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-18-G2_RET30-ARAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.40, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-18-G2_RET30-NWCL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.40, BEATS_TWINS_1=0/0.40 |
| US-2026-12-18-G2_RET30-YSS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=1/0.40 |
| US-2026-12-18-G2_RET30-JLHL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-18-G2_RET30-AIFC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-18-G2_RET30-HIT | NEXT1 | UNRESOLVABLE (recorded signal close 0.2974 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-18-G2_RET30-BESS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-18-G2_RET30-CVRX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0 |
| US-2026-12-18-G2_RET30-FXHO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-18-G2_RET30-ZJYL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-18-G2_RET30-PODC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.40, BEATS_TWINS_1=1/0.40 |
| US-2026-12-18-G2_RET30-CITR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-18-G2_RET30-BGDE | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.25, BEATS_TWINS_1=0/0.50 |
| US-2026-12-18-G2_RET30-PASW | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| 2026-11-24-F1_ARA-AREA | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-24-F1_ARA-INPS | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.00, DOUBLE_20=0/0.00 |
| 2026-12-21-F1_ARA-BOLT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |

