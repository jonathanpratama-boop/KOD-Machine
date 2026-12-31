# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-31T00:26:24Z from `paper/speculations.jsonl`: 960 sets sealed, 2315 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 120 sets over 36 signal sessions (2026-10-29 .. 2026-12-30, 3.16 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 105 | 78 | 78 | 28 | -5.87% | -7.56% | -0.81% | -5.06% | -2.70 | 0.994 | 60 / next 120 | not eligible at the n>=60 look; continues |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.131 (register per-session sd) | 387 | 62 | 16 | 14 |

PATH20 windows resolved: 92; NEXT1: 115.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 105 | 0.152 | 0.013 | 0.183 | 0.1301 | 0.2500 | 0.1428 |
| FADE10_5 | 78 | 0.436 | 0.083 | 0.359 | 0.2518 | 0.2500 | 0.2502 |
| GAIN0_5 | 78 | 0.282 | 0.410 | 0.311 | 0.2033 | 0.2500 | 0.2221 |
| BEATS_TWINS_5 | 78 | 0.346 | 0.492 | 0.500 | 0.2500 | 0.2500 | 0.2465 |
| RUN30_20 | 92 | 0.217 | 0.059 | 0.500 | 0.2500 | 0.2500 | 0.1811 |
| DOUBLE_20 | 92 | 0.022 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.0760 |
| DOWN10_1 | 114 | 0.000 | 0.000 | 0.101 | 0.0504 | 0.2500 | 0.0439 |
| UP10_1 | 114 | 0.219 | 0.016 | 0.301 | 0.1802 | 0.2500 | 0.1776 |
| BEATS_TWINS_1 | 114 | 0.404 | 0.482 | 0.500 | 0.2500 | 0.2500 | 0.2448 |

## US: 777 sets over 41 signal sessions (2026-10-27 .. 2026-12-30, 18.95 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 595 | 595 | 595 | 35 | -8.08% | -13.46% | -3.01% | -5.07% | -1.36 | 0.908 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.160 (register per-session sd) | 579 | 93 | 24 | n/a |

PATH20 windows resolved: 374; NEXT1: 679.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 595 | 0.176 | 0.058 | 0.154 | 0.1458 | 0.2500 | 0.1501 |
| FADE10_5 | 595 | 0.545 | 0.304 | 0.403 | 0.2680 | 0.2500 | 0.2502 |
| GAIN0_5 | 595 | 0.291 | 0.342 | 0.425 | 0.2242 | 0.2500 | 0.2104 |
| BEATS_TWINS_5 | 595 | 0.370 | 0.498 | 0.500 | 0.2500 | 0.2500 | 0.2374 |
| RUN30_20 | 374 | 0.267 | 0.174 | 0.449 | 0.2335 | 0.2500 | 0.2039 |
| DOUBLE_20 | 374 | 0.078 | 0.039 | 0.425 | 0.2126 | 0.2500 | 0.0828 |
| DOWN10_1 | 679 | 0.327 | 0.073 | 0.314 | 0.2238 | 0.2500 | 0.2218 |
| UP10_1 | 679 | 0.199 | 0.060 | 0.225 | 0.1643 | 0.2500 | 0.1649 |
| BEATS_TWINS_1 | 661 | 0.427 | 0.502 | 0.500 | 0.2500 | 0.2500 | 0.2460 |

## CRYPTO: 63 sets over 38 signal sessions (2026-10-27 .. 2026-12-30, 1.05 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 54 | 54 | 54 | 33 | -8.43% | -21.72% | -4.40% | -4.04% | -0.49 | 0.688 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.554 (register per-session sd) | 6902 | 1105 | 277 | 6 |

PATH20 windows resolved: 44; NEXT1: 57.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 54 | 0.111 | 0.019 | 0.185 | 0.1042 | 0.2500 | 0.1758 |
| FADE10_5 | 54 | 0.685 | 0.263 | 0.511 | 0.2460 | 0.2500 | 0.2532 |
| GAIN0_5 | 54 | 0.222 | 0.311 | 0.314 | 0.1813 | 0.2500 | 0.2216 |
| BEATS_TWINS_5 | 54 | 0.241 | 0.504 | 0.500 | 0.2500 | 0.2500 | 0.2089 |
| RUN30_20 | 44 | 0.136 | 0.068 | 0.500 | 0.2500 | 0.2500 | 0.1927 |
| DOUBLE_20 | 44 | 0.023 | 0.014 | 0.500 | 0.2500 | 0.2500 | 0.1365 |
| DOWN10_1 | 57 | 0.474 | 0.046 | 0.531 | 0.2588 | 0.2500 | 0.2548 |
| UP10_1 | 57 | 0.175 | 0.028 | 0.325 | 0.1706 | 0.2500 | 0.1690 |
| BEATS_TWINS_1 | 57 | 0.351 | 0.498 | 0.500 | 0.2500 | 0.2500 | 0.2353 |

## Latest sealed sets (postcards from the future)

### US DFLI (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-DFLI` (PASS), bound to ledger record `47f537b933fd`; set `e192781821d7`.
Signal close 4 (reference 1.46); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): CINT 2.92, CCEL 4.51, AMS 1.04, EHGO 3.37, SWVL 4.23.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CYCU (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-CYCU` (PASS), bound to ledger record `4f47bde491a4`; set `06422f530e44`.
Signal close 2.1 (reference 0.905); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): USIO 1.87, CHR 1.17, LVO 2.01, JFU 1.96, REVB 3.758.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SGLY (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-SGLY` (PASS), bound to ledger record `8e9b547b6a15`; set `bf1fe8bf5bf3`.
Signal close 8.16 (reference 6.21); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): TONT 11.5, MGF 13.55, AEMD 5.66, PBHC 17.75, DTF 11.37.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NWGL (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-NWGL` (PASS), bound to ledger record `4145e8fc66df`; set `35ddd92f708f`.
Signal close 2.74 (reference 1.72); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): ITOC 1.56, IDAI 2.29, IVF 1.98, NTRB 4.81, ATPC 1.29.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US INTZ (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-INTZ` (PASS), bound to ledger record `47676a271ca5`; set `3b03f6f33b20`.
Signal close 0.2585 (reference 0.15); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): SMTK 0.99, CYN 0.2411, DXF 0.2178, VNRX 0.155, AVAT 0.7727.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FLL (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-FLL` (PASS), bound to ledger record `0f2bfdecabe4`; set `6644dcefa978`.
Signal close 0.3959 (reference 0.24); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): MSN 0.2379, DYAI 0.23, AZTR 0.631, AVAT 0.7727, SNES 0.660801.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JLHL (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-JLHL` (PASS), bound to ledger record `a3a6a3a78958`; set `c0cbfb94dac7`.
Signal close 19.12 (reference 10.8); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): AMRO 6.23, LBGJ 6.06, REED 6.56, SJT 5.09, NL 7.4.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US OLOX (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-OLOX` (PASS), bound to ledger record `bd3254fd4b6e`; set `af6b5f3c27d0`.
Signal close 0.179 (reference 0.13); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): CGTX 0.605, ENRD 0.8607, NAK 0.2648, WHLR 0.2723, BTCS 0.4798.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US WTF (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-WTF` (PASS), bound to ledger record `1f844700e095`; set `636216ac5a9f`.
Signal close 2.21 (reference 1.59); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): SNAL 1.99, CINT 2.92, THH 2.24, SLNG 4.32, PLUR 1.03.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US HSCS (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-HSCS` (PASS), bound to ledger record `d3071c495d70`; set `4c5b8e247f42`.
Signal close 2.28 (reference 1.72); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): LINK 3.6, BIYA 1.31, SCAG 1.4, HTOO 1.06, TORO 3.6.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US PLUT (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-PLUT` (PASS), bound to ledger record `82ec3ae4df62`; set `2a3f376398e2`.
Signal close 1 (reference 0.661); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): CELU 0.906, DOGZ 0.6323, BGMS 0.6627, DTSS 0.8065, BNGO 0.972.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MWG (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-MWG` (PASS), bound to ledger record `6ce55cead45f`; set `b39e9d1ffdc6`.
Signal close 3.3 (reference 2.51); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): INEO 2.89, JCTC 2.719, IMRN 1.2172, MOGU 2.21, AIRI 3.14.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SMX (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-SMX` (PASS), bound to ledger record `2a4d8c3029fd`; set `3536be1ea21a`.
Signal close 11.48 (reference 8.27); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): MSB 13.51, NSLR 5.14, NDLS 6.86, MESO 10.77, CYD 19.61.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TVRD (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-TVRD` (PASS), bound to ledger record `6ca710051b06`; set `7e855f7e2d91`.
Signal close 1.33 (reference 0.974); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): ABVC 1.01, SEED 1.03, TKLF 2, MGLD 1.99, GURE 3.14.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US DWTX (2026-12-30) - sealed 2026-12-30T23:24:15Z, cutoff 2026-12-31T13:30:00Z
Decision `SCAN-US-2026-12-30-G2_RET30-DWTX` (PASS), bound to ledger record `edb59a6babce`; set `49f54a78c8da`.
Signal close 0.759 (reference 0.578); entry: the next session's opening print.
Tag: 15 flags today vs trailing median 22.0 -> hot_day = False.
Twins (band+liq+mom+dd): ESLA 0.24, NEXR 0.468, FRGT 0.71, NWTG 0.64, BCDA 0.4771.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.284 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.082 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.323 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.201 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO RED (2026-12-30) - sealed 2026-12-31T00:26:06Z, cutoff 2026-12-31T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-30-G2_RET30-RED` (PASS), bound to ledger record `b291161e4d4f`; set `9c07ed1df341`.
Signal close 0.12114 (reference 0.077); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.11927 at 2026-12-31T00:26:18Z.
Tag: 3 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom+dd): KERNEL 0.0422, YB 0.0662, BROCCOLI714 0.01333, SOMI 0.1748, COW 0.1267.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.136 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.474 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.175 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO ENJ (2026-12-30) - sealed 2026-12-31T00:26:06Z, cutoff 2026-12-31T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-30-G2_RET30-ENJ` (PASS), bound to ledger record `6f5a3dcfdb3f`; set `15b744f353e9`.
Signal close 0.02085 (reference 0.01486); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.02162 at 2026-12-31T00:26:15Z.
Tag: 3 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom): AXL 0.0247, POWR 0.0398, ARKM 0.0636, HAEDAL 0.01581, DUSK 0.0573.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.136 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.474 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.175 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO CYPHB (2026-12-30) - sealed 2026-12-31T00:26:06Z, cutoff 2026-12-31T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-30-G2_RET30-CYPHB` (PASS), bound to ledger record `613984878f54`; set `02b7f6e3ba04`.
Signal close 21.58 (reference 16.23); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 21.52 at 2026-12-31T00:26:12Z.
Tag: 3 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq): DJTB 1.62, NFLXB 62.24, DCR 7.81, BANANA 4.036, AUCTION 2.043.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.136 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.474 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.175 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX ASPI (2026-12-30) - sealed 2026-12-30T23:03:20Z, cutoff 2026-12-31T01:45:00Z
Decision `SCAN-2026-12-30-F1_ARA-ASPI` (PASS), bound to ledger record `f175d5e4cc49`; set `a551e0a46115`.
Signal close 890 (reference 715.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 4 flags today vs trailing median 3.0 -> hot_day = True.
Twins (band+liq+mom): JTPE 520, BJTM 505, BJBR 720, KDTN 338, IPCC 990.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.225 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.022 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.216 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX MBSS (2026-12-30) - sealed 2026-12-30T23:03:20Z, cutoff 2026-12-31T01:45:00Z
Decision `SCAN-2026-12-30-F1_ARA-MBSS` (PASS), bound to ledger record `85146e8708bb`; set `1a5ffbd5c225`.
Signal close 2460 (reference 1975.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 4 flags today vs trailing median 3.0 -> hot_day = True.
Twins (band+liq+mom+dd): ARKO 1085, FAST 240, HBAT 206, INPS 1180, MORA 720.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.225 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.022 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.216 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX MEJA (2026-12-30) - sealed 2026-12-30T23:03:20Z, cutoff 2026-12-31T01:45:00Z
Decision `SCAN-2026-12-30-F1_ARA-MEJA` (PASS), bound to ledger record `c2e9168c611e`; set `b867304ac73d`.
Signal close 93 (reference 85.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 4 flags today vs trailing median 3.0 -> hot_day = True.
Twins (band+liq+mom): OKAS 112, PICO 142, INDO 144, BACH 197, BDKR 131.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.225 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.022 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.216 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

## Latest resolutions

| Set | Window | Status | Candidate | Net | Twins mean | Diff | Cone (candidate / twins' rate) |
|---|---|---|---|---:|---:|---:|---|
| US-2026-12-21-G2_RET30-CURX | BASE5 | RESOLVED | TRADED | -29.86% | +40.00% | -69.86% | RUN30_5=0/0.20, FADE10_5=1/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.40 |
| US-2026-12-21-G2_RET30-MODD | BASE5 | RESOLVED | TRADED | -17.53% | -27.40% | +9.86% | RUN30_5=0/0.00, FADE10_5=1/0.80, GAIN0_5=0/0.00, BEATS_TWINS_5=0/0.60 |
| US-2026-12-21-G2_RET30-CARS | BASE5 | RESOLVED | TRADED | +0.11% | -5.95% | +6.06% | RUN30_5=0/0.00, FADE10_5=0/0.20, GAIN0_5=1/0.20, BEATS_TWINS_5=1/0.60 |
| US-2026-12-21-G2_RET30-LXEH | BASE5 | RESOLVED | TRADED | -44.37% | +17.66% | -62.03% | RUN30_5=1/0.20, FADE10_5=1/0.00, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-21-G2_RET30-JOB | BASE5 | RESOLVED | TRADED | +6.79% | -14.98% | +21.77% | RUN30_5=0/0.00, FADE10_5=0/0.60, GAIN0_5=1/0.00, BEATS_TWINS_5=1/0.40 |
| US-2026-12-21-G2_RET30-WTF | BASE5 | RESOLVED | TRADED | +286.86% | +23.59% | +263.26% | RUN30_5=1/0.25, FADE10_5=0/0.00, GAIN0_5=1/1.00, BEATS_TWINS_5=1/0.50 |
| US-2026-12-21-G2_RET30-BUUU | BASE5 | RESOLVED | TRADED | +30.08% | +2.29% | +27.79% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.60, BEATS_TWINS_5=1/0.60 |
| US-2026-12-21-G2_RET30-POWB | BASE5 | RESOLVED | TRADED | -43.82% | +4.78% | -48.61% | RUN30_5=0/0.20, FADE10_5=1/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-21-G2_RET30-SANA | BASE5 | RESOLVED | TRADED | -22.12% | -5.13% | -16.99% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.40 |
| US-2026-12-21-G2_RET30-XRX | BASE5 | RESOLVED | TRADED | +11.17% | +9.66% | +1.52% | RUN30_5=1/0.25, FADE10_5=0/0.00, GAIN0_5=1/0.75, BEATS_TWINS_5=1/0.50 |
| US-2026-12-21-G2_RET30-INVZ | BASE5 | RESOLVED | TRADED | -12.48% | -0.53% | -11.95% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.60 |
| US-2026-12-21-G2_RET30-GRSD | BASE5 | RESOLVED | TRADED | +6.47% | -4.54% | +11.01% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.00, BEATS_TWINS_5=1 |
| US-2026-12-21-G2_RET30-GOVX | BASE5 | RESOLVED | TRADED | -16.95% | +1.68% | -18.63% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-21-G2_RET30-KAPA | BASE5 | RESOLVED | TRADED | +22.48% | -1.77% | +24.25% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.40, BEATS_TWINS_5=1/0.60 |
| US-2026-12-21-G2_RET30-PWCM | BASE5 | RESOLVED | TRADED | -8.92% | -12.05% | +3.13% | RUN30_5=0/0.00, FADE10_5=0/0.40, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.60 |
| US-2026-12-21-G2_RET30-OLB | BASE5 | RESOLVED | TRADED | -20.01% | +7.48% | -27.48% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/1.00, BEATS_TWINS_5=0/0.50 |
| US-2026-12-21-G2_RET30-CDT | BASE5 | RESOLVED | TRADED | -69.74% | -5.82% | -63.92% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.00, BEATS_TWINS_5=0/0.60 |
| US-2026-12-21-G2_RET30-QNME | BASE5 | RESOLVED | TRADED | -21.22% | -22.22% | +0.99% | RUN30_5=0/0.00, FADE10_5=1/0.50, GAIN0_5=0/0.00, BEATS_TWINS_5=0/0.50 |
| US-2026-12-29-G2_RET30-SEED | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-29-G2_RET30-YDDL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-29-G2_RET30-RMSG | NEXT1 | UNRESOLVABLE (recorded signal close 0.1762 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-29-G2_RET30-FOFO | NEXT1 | UNRESOLVABLE (recorded signal close 0.1386 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-29-G2_RET30-WTF | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.20, BEATS_TWINS_1=1/0.60 |
| US-2026-12-29-G2_RET30-YRD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.25, UP10_1=0/0.00, BEATS_TWINS_1=1/0.50 |
| US-2026-12-29-G2_RET30-TAOP | NEXT1 | UNRESOLVABLE (recorded signal close 0.2804 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-29-G2_RET30-VAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.50, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-29-G2_RET30-CSAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-29-G2_RET30-OWLS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-29-G2_RET30-AUC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.20, BEATS_TWINS_1=1/0.60 |
| US-2026-12-29-G2_RET30-RFL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-29-G2_RET30-LNKS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-29-G2_RET30-FLD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-29-G2_RET30-ENRD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1 |
| US-2026-12-29-G2_RET30-AHMA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-29-G2_RET30-MMA | NEXT1 | UNRESOLVABLE (recorded signal close 0.3056 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-29-G2_RET30-BXBL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.75, UP10_1=0/0.25, BEATS_TWINS_1=1/0.50 |
| US-2026-12-29-G2_RET30-SUNE | NEXT1 | UNRESOLVABLE (recorded signal close 0.8876 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-29-G2_RET30-NCT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-29-G2_RET30-YAAS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-29-G2_RET30-AMBX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |

