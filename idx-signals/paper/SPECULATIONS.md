# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-28T10:27:06Z from `paper/speculations.jsonl`: 890 sets sealed, 2074 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 114 sets over 34 signal sessions (2026-10-29 .. 2026-12-28, 3.17 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 105 | 78 | 78 | 28 | -5.87% | -7.56% | -0.81% | -5.06% | -2.70 | 0.994 | 60 / next 120 | not eligible at the n>=60 look; continues |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.131 (register per-session sd) | 387 | 62 | 16 | 14 |

PATH20 windows resolved: 83; NEXT1: 109.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 105 | 0.152 | 0.013 | 0.183 | 0.1301 | 0.2500 | 0.1428 |
| FADE10_5 | 78 | 0.436 | 0.083 | 0.359 | 0.2518 | 0.2500 | 0.2502 |
| GAIN0_5 | 78 | 0.282 | 0.410 | 0.311 | 0.2033 | 0.2500 | 0.2221 |
| BEATS_TWINS_5 | 78 | 0.346 | 0.492 | 0.500 | 0.2500 | 0.2500 | 0.2465 |
| RUN30_20 | 83 | 0.217 | 0.055 | 0.500 | 0.2500 | 0.2500 | 0.1818 |
| DOUBLE_20 | 83 | 0.024 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.0842 |
| DOWN10_1 | 108 | 0.000 | 0.000 | 0.106 | 0.0532 | 0.2500 | 0.0463 |
| UP10_1 | 108 | 0.204 | 0.017 | 0.306 | 0.1715 | 0.2500 | 0.1688 |
| BEATS_TWINS_1 | 108 | 0.389 | 0.479 | 0.500 | 0.2500 | 0.2500 | 0.2419 |

## US: 720 sets over 38 signal sessions (2026-10-27 .. 2026-12-24, 18.95 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 543 | 543 | 543 | 33 | -8.53% | -13.59% | -3.08% | -5.45% | -1.33 | 0.904 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.165 (register per-session sd) | 613 | 98 | 25 | n/a |

PATH20 windows resolved: 288; NEXT1: 627.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 543 | 0.179 | 0.058 | 0.154 | 0.1473 | 0.2500 | 0.1520 |
| FADE10_5 | 543 | 0.547 | 0.311 | 0.403 | 0.2685 | 0.2500 | 0.2501 |
| GAIN0_5 | 543 | 0.287 | 0.342 | 0.425 | 0.2237 | 0.2500 | 0.2093 |
| BEATS_TWINS_5 | 543 | 0.365 | 0.496 | 0.500 | 0.2500 | 0.2500 | 0.2364 |
| RUN30_20 | 288 | 0.274 | 0.170 | 0.500 | 0.2500 | 0.2500 | 0.2092 |
| DOUBLE_20 | 288 | 0.090 | 0.035 | 0.500 | 0.2500 | 0.2500 | 0.0967 |
| DOWN10_1 | 627 | 0.321 | 0.072 | 0.313 | 0.2219 | 0.2500 | 0.2197 |
| UP10_1 | 627 | 0.199 | 0.061 | 0.227 | 0.1650 | 0.2500 | 0.1657 |
| BEATS_TWINS_1 | 611 | 0.427 | 0.500 | 0.500 | 0.2500 | 0.2500 | 0.2462 |

## CRYPTO: 56 sets over 35 signal sessions (2026-10-27 .. 2026-12-26, 0.98 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 51 | 51 | 51 | 31 | -9.10% | -21.95% | -4.52% | -4.58% | -0.56 | 0.711 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.569 (register per-session sd) | 7282 | 1166 | 292 | 10 |

PATH20 windows resolved: 39; NEXT1: 54.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 51 | 0.098 | 0.020 | 0.185 | 0.0959 | 0.2500 | 0.1697 |
| FADE10_5 | 51 | 0.706 | 0.271 | 0.511 | 0.2456 | 0.2500 | 0.2469 |
| GAIN0_5 | 51 | 0.196 | 0.310 | 0.314 | 0.1715 | 0.2500 | 0.2088 |
| BEATS_TWINS_5 | 51 | 0.216 | 0.506 | 0.500 | 0.2500 | 0.2500 | 0.1963 |
| RUN30_20 | 39 | 0.128 | 0.062 | 0.500 | 0.2500 | 0.2500 | 0.1958 |
| DOUBLE_20 | 39 | 0.026 | 0.010 | 0.500 | 0.2500 | 0.2500 | 0.1539 |
| DOWN10_1 | 54 | 0.481 | 0.048 | 0.533 | 0.2596 | 0.2500 | 0.2552 |
| UP10_1 | 54 | 0.185 | 0.030 | 0.333 | 0.1781 | 0.2500 | 0.1765 |
| BEATS_TWINS_1 | 54 | 0.333 | 0.500 | 0.500 | 0.2500 | 0.2500 | 0.2298 |

## Latest sealed sets (postcards from the future)

### US FBLG (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-FBLG` (PASS), bound to ledger record `036f36fe0b67`; set `850592fe3cb2`.
Signal close 0.0316 (reference 0.02); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): GMM 0.9017, SRXH 0.4, FCHL 0.6888, SKYX 0.52, LDI 0.3397.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SGLY (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-SGLY` (PASS), bound to ledger record `772d6acfbf57`; set `5ee062605e78`.
Signal close 4.24 (reference 1.87); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): HXHX 1.79, CTRM 1.35, LINK 3.735, BIYA 1.37, KNDI 3.05.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CLRB (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-CLRB` (PASS), bound to ledger record `f29efba0a635`; set `3a4c31f7a606`.
Signal close 1.2 (reference 0.58); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): ZEPP 2.37, HPAI 5, BYAH 1.26, CMND 2.91, XTLB 1.41.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US AXNX (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-AXNX` (PASS), bound to ledger record `0dcba1df5331`; set `b7203ed77e77`.
Signal close 1.63 (reference 0.901); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): PFAI 2.53, ALPS 1.295, HOST 2.37, ODYS 1.64, GAME 1.57.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BQ (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-BQ` (PASS), bound to ledger record `8b73fb065140`; set `6484b9fc3ebd`.
Signal close 0.7568 (reference 0.52); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): YTRA 1, FBDT 0.9749, MATH 0.999, DXLG 0.4902, CLDI 1.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TEAD (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-TEAD` (PASS), bound to ledger record `84e070eb15b2`; set `6fdde75a7aad`.
Signal close 0.1831 (reference 0.108); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): YYAI 0.7478, JAGU 0.6333, BTCT 0.5794, BGMS 0.638, OXBR 0.5948.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US WNW (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-WNW` (PASS), bound to ledger record `fa4c7aa96c6a`; set `7840c2e5bf82`.
Signal close 1.05 (reference 0.576); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): VEEA 2.28, IMDX 1.35, PYPD 4.05, ZBAO 3.39, BDTX 1.19.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JUNS (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-JUNS` (PASS), bound to ledger record `f7b98a63ad11`; set `e6d1e82786fc`.
Signal close 3.91 (reference 2.94); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): MTEK 2.76, LOAN 3.53, CINT 3.06, ROC 3.8, PSHG 1.9.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TAOP (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-TAOP` (PASS), bound to ledger record `37fe769e2c2c`; set `b62ed45d0a9e`.
Signal close 0.2926 (reference 0.18); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): AIFF 0.9504, NTRP 0.76, VIOT 0.955, GRSD 0.5847, SKYQ 0.7103.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JDZG (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-JDZG` (PASS), bound to ledger record `ba13bbe8b5df`; set `932cac1640e4`.
Signal close 1.98 (reference 1.48); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): HDSN 3.83, DLTH 2.72, MOBX 1.26, TII 1.34, NAKA 2.89.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US RGP (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-RGP` (PASS), bound to ledger record `6e4191541efe`; set `de10a7d127c8`.
Signal close 2.87 (reference 2.02); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): SABS 3.09, TV 2.03, PAL 3.08, PRLD 4.35, FHTX 2.12.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NUCL (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-NUCL` (PASS), bound to ledger record `51b18e1e297d`; set `a9cfd387c802`.
Signal close 3.54 (reference 2.39); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): IPWR 2.03, PROK 1.26, SCYX 2.9, TGEN 1.97, REA 4.09.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US REBN (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-REBN` (PASS), bound to ledger record `2130d95d447c`; set `c93cbc348803`.
Signal close 1.02 (reference 0.691); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): MSGM 3.555, WOK 1.11, ARAI 1.96, TORO 3.503, CLWT 1.105.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MWYN (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-MWYN` (PASS), bound to ledger record `68dea19736fd`; set `506f24c10b61`.
Signal close 1.05 (reference 0.745); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): SRI 3.43, IMDX 1.35, GNLX 1.78, PYPD 4.05, OCCI 1.36.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US LGVN (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-LGVN` (PASS), bound to ledger record `c09b43561fd7`; set `1a77a34c778b`.
Signal close 1.69 (reference 1.23); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): ROLR 2.22, NTCL 1.76, FGI 4.7, FCDH 2.27, MYND 1.35.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US RFL (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-RFL` (PASS), bound to ledger record `2534da239b6b`; set `d06c08def3d2`.
Signal close 0.8832 (reference 0.62); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): AVAT 0.8829, LIQT 0.3109, RMCF 0.695, SUGP 0.88, SKYQ 0.7103.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CBUS (2026-12-24) - sealed 2026-12-24T23:00:51Z, cutoff 2026-12-25T13:30:00Z
Decision `SCAN-US-2026-12-24-G2_RET30-CBUS` (PASS), bound to ledger record `af77fcad1cdc`; set `3288cdbbb8e8`.
Signal close 0.6729 (reference 0.5); entry: the next session's opening print.
Tag: 17 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): ORGO 0.5932, AIAI 0.4132, PSIG 0.3692, NXAT 0.2573, REKR 0.1288.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.264 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.083 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.328 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.198 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO MOVE (2026-12-26) - sealed 2026-12-27T00:26:03Z, cutoff 2026-12-27T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-26-G2_RET30-MOVE` (PASS), bound to ledger record `7f09796bce34`; set `12ed9d2b42f2`.
Signal close 0.004817 (reference 0.003652); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.004566 at 2026-12-27T00:26:06Z.
Tag: 1 flags today vs trailing median 1.0 -> hot_day = False.
Twins (band+liq+mom): T 0.00358, COOKIE 0.00677, MBL 0.000523, VTHO 0.00039, SAHARA 0.00404.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.132 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.026 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.462 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.192 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX GOLD (2026-12-28) - sealed 2026-12-28T10:27:03Z, cutoff 2026-12-29T01:45:00Z
Decision `SCAN-2026-12-28-F1_ARA-GOLD` (PASS), bound to ledger record `e356232f5782`; set `7496bb1ed015`.
Signal close 402 (reference 322.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 3 flags today vs trailing median 3.0 -> hot_day = False.
Twins (band+liq+mom+dd): CEKA 2140, CARE 398, IPCM 256, ALDO 1725, CASS 1800.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.217 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.024 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.204 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX GMTD (2026-12-28) - sealed 2026-12-28T10:27:03Z, cutoff 2026-12-29T01:45:00Z
Decision `SCAN-2026-12-28-F1_ARA-GMTD` (PASS), bound to ledger record `1ee418538038`; set `ab90b7ae9b5c`.
Signal close 615 (reference 492.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 3 flags today vs trailing median 3.0 -> hot_day = False.
Twins (band+liq+mom+dd): SONA 1845, ARGO 730, KSIX 274, BESS 530, INTD 206.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.217 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.024 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.204 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

## Latest resolutions

| Set | Window | Status | Candidate | Net | Twins mean | Diff | Cone (candidate / twins' rate) |
|---|---|---|---|---:|---:|---:|---|
| US-2026-12-22-G2_RET30-UAMY | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-22-G2_RET30-AATD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-22-G2_RET30-ZBAO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-23-G2_RET30-HTCR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-23-G2_RET30-EHGO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.25, BEATS_TWINS_1=1/0.50 |
| US-2026-12-23-G2_RET30-HIHO | NEXT1 | UNRESOLVABLE (recorded signal close 0.9869 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-23-G2_RET30-CLRO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-23-G2_RET30-JUNS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.50 |
| US-2026-12-23-G2_RET30-JDZG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-23-G2_RET30-CPHI | NEXT1 | UNRESOLVABLE (recorded signal close 0.722 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-23-G2_RET30-ATCX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-23-G2_RET30-NCI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-23-G2_RET30-CSAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-23-G2_RET30-GRSD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-23-G2_RET30-GPRO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=? |
| US-2026-12-23-G2_RET30-VBIO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-23-G2_RET30-CELU | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.50, BEATS_TWINS_1=0/0.50 |
| US-2026-12-23-G2_RET30-AOMC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-23-G2_RET30-DFSC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1 |
| US-2026-12-23-G2_RET30-MDXH | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-23-G2_RET30-ALOY | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-23-G2_RET30-LGO | NEXT1 | UNRESOLVABLE (recorded signal close 0.2731 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-23-G2_RET30-DAVA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-23-G2_RET30-SOC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.33, BEATS_TWINS_1=0 |
| US-2026-12-23-G2_RET30-SIF | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-23-G2_RET30-AVXL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.25, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-23-G2_RET30-ARMP | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-23-G2_RET30-LBGJ | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-23-G2_RET30-LIQT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1 |
| US-2026-12-23-G2_RET30-CIGL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=1/0.60 |
| CRYPTO-2026-12-23-G2_RET30-DIA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| CRYPTO-2026-12-23-G2_RET30-GPROB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| CRYPTO-2026-12-05-G2_RET30-CKB | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| CRYPTO-2026-12-05-G2_RET30-STRK | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.40, DOUBLE_20=0/0.00 |
| CRYPTO-2026-12-05-G2_RET30-ACT | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.40, DOUBLE_20=0/0.20 |
| CRYPTO-2026-12-05-G2_RET30-ZK | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| CRYPTO-2026-12-06-G2_RET30-1000CHEEMS | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| CRYPTO-2026-12-25-G2_RET30-AT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| CRYPTO-2026-12-21-G2_RET30-HOME | BASE5 | RESOLVED | TRADED | +44.53% | +5.78% | +38.75% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.60, BEATS_TWINS_5=1/0.40 |
| CRYPTO-2026-12-26-G2_RET30-MOVE | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |

