# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-24T00:26:46Z from `paper/speculations.jsonl`: 869 sets sealed, 1964 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 112 sets over 33 signal sessions (2026-10-29 .. 2026-12-23, 3.20 sets per scan)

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

## US: 703 sets over 37 signal sessions (2026-10-27 .. 2026-12-23, 19.00 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 543 | 543 | 543 | 33 | -8.53% | -13.59% | -3.08% | -5.45% | -1.33 | 0.904 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.165 (register per-session sd) | 613 | 98 | 25 | n/a |

PATH20 windows resolved: 242; NEXT1: 586.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 543 | 0.179 | 0.058 | 0.154 | 0.1473 | 0.2500 | 0.1520 |
| FADE10_5 | 543 | 0.547 | 0.311 | 0.403 | 0.2685 | 0.2500 | 0.2501 |
| GAIN0_5 | 543 | 0.287 | 0.342 | 0.425 | 0.2237 | 0.2500 | 0.2093 |
| BEATS_TWINS_5 | 543 | 0.365 | 0.496 | 0.500 | 0.2500 | 0.2500 | 0.2364 |
| RUN30_20 | 242 | 0.264 | 0.151 | 0.500 | 0.2500 | 0.2500 | 0.2065 |
| DOUBLE_20 | 242 | 0.083 | 0.032 | 0.500 | 0.2500 | 0.2500 | 0.0931 |
| DOWN10_1 | 586 | 0.328 | 0.072 | 0.312 | 0.2246 | 0.2500 | 0.2223 |
| UP10_1 | 586 | 0.198 | 0.061 | 0.229 | 0.1646 | 0.2500 | 0.1653 |
| BEATS_TWINS_1 | 572 | 0.425 | 0.499 | 0.500 | 0.2500 | 0.2500 | 0.2459 |

## CRYPTO: 54 sets over 33 signal sessions (2026-10-27 .. 2026-12-23, 1.02 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 50 | 50 | 50 | 30 | -10.18% | -22.44% | -4.73% | -5.45% | -0.69 | 0.753 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.572 (register per-session sd) | 7375 | 1180 | 295 | 10 |

PATH20 windows resolved: 32; NEXT1: 49.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 50 | 0.080 | 0.020 | 0.185 | 0.0845 | 0.2500 | 0.1562 |
| FADE10_5 | 50 | 0.720 | 0.276 | 0.511 | 0.2453 | 0.2500 | 0.2415 |
| GAIN0_5 | 50 | 0.180 | 0.304 | 0.314 | 0.1656 | 0.2500 | 0.1995 |
| BEATS_TWINS_5 | 50 | 0.200 | 0.508 | 0.500 | 0.2500 | 0.2500 | 0.1874 |
| RUN30_20 | 32 | 0.062 | 0.044 | 0.500 | 0.2500 | 0.2500 | 0.1587 |
| DOUBLE_20 | 32 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.1562 |
| DOWN10_1 | 49 | 0.490 | 0.053 | 0.539 | 0.2594 | 0.2500 | 0.2555 |
| UP10_1 | 49 | 0.204 | 0.033 | 0.347 | 0.1924 | 0.2500 | 0.1906 |
| BEATS_TWINS_1 | 49 | 0.367 | 0.498 | 0.500 | 0.2500 | 0.2500 | 0.2406 |

## Latest sealed sets (postcards from the future)

### US HTCR (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-HTCR` (PASS), bound to ledger record `ae1d31fa1b59`; set `9557f471a6a3`.
Signal close 2.66 (reference 1.17); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): THH 2.26, COOT 1.04, LXEH 2.09, RDI 1.88, MTEK 2.28.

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

### US EHGO (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-EHGO` (PASS), bound to ledger record `cb3ca528b4c1`; set `5f7992d2040a`.
Signal close 2.81 (reference 1.38); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): ACCS 4.11, GRAN 1.475, PETZ 1.13, LPA 2.32, IGC 2.14.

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

### US HIHO (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-HIHO` (PASS), bound to ledger record `ffdb9bd865c7`; set `5e9912508f98`.
Signal close 0.9869 (reference 0.61); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): GENK 0.6435, FMFC 0.8851, QCLS 0.2384, WBX 0.94, SMTK 0.9888.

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

### US CLRO (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-CLRO` (PASS), bound to ledger record `ec2848feb31d`; set `4ee663bc53d2`.
Signal close 5.44 (reference 3.88); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): AUDC 10.11, TIL 5.64, SPWR 5.59, GUT 5.34, JSPR 15.08.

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

### US JUNS (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-JUNS` (PASS), bound to ledger record `a70237b7bf2c`; set `318a1b17496e`.
Signal close 2.94 (reference 2.15); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): FTEK 1.5, NPT 2.01, BTBD 1.53, FOXX 2.11, TOPS 2.865.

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

### US JDZG (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-JDZG` (PASS), bound to ledger record `02e9eb7b3f1d`; set `ca0cec9d2c2a`.
Signal close 1.48 (reference 1.0); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): VATE 2.96, LUCK 3.51, KULR 1.32, LFVN 3.52, PARA 2.25.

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

### US CPHI (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-CPHI` (PASS), bound to ledger record `64809f1cf650`; set `154922d91ec4`.
Signal close 0.722 (reference 0.45); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): WETH 0.8539, AGMH 0.5505, UCL 0.3098, JZXN 0.93, RVP 0.6181.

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

### US ATCX (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-ATCX` (PASS), bound to ledger record `75f4f5b6d981`; set `778971d58a6c`.
Signal close 1.94 (reference 1.26); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): JFIN 1.23, ZOOZ 4.8805, TSGB 4.83, CUPR 1.62, SSII 1.48.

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

### US NCI (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-NCI` (PASS), bound to ledger record `a9d9a5550ceb`; set `eb743f3c8a72`.
Signal close 5.2 (reference 3.614); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): PED 11.02, BUDA 5.9, PHOS 10.51, GUNN 6.45, MEGL 17.6126.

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

### US CSAI (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-CSAI` (PASS), bound to ledger record `5c8ed3d5592a`; set `727272a177b4`.
Signal close 1.94 (reference 1.49); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): DTST 2.24, ACON 1.6, IZM 2.675, PIII 1.9, MRDN 4.2.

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

### US GRSD (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-GRSD` (PASS), bound to ledger record `df85194b6f54`; set `cdd60d5d0d0e`.
Signal close 0.6561 (reference 0.475); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): CGTX 0.659, SRFM 0.5112, AUID 0.3399, SDEV 0.5937, POLA 0.3.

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

### US GPRO (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-GPRO` (PASS), bound to ledger record `d757a2422338`; set `e28e9cb90f7a`.
Signal close 0.73 (reference 0.483); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq): TROO 0.3385, OMSW 0.0431, ALLO 0.7263, UWMC 0.9803, OPTU 0.5126.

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

### US VBIO (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-VBIO` (PASS), bound to ledger record `7bdc29085baf`; set `b0741dc87c5c`.
Signal close 1.93 (reference 1.45); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): NIXX 2.25, PMCB 4.23, NTCL 1.78, EFOI 2.48, CMND 2.8704.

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

### US CELU (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-CELU` (PASS), bound to ledger record `3c9e6747882c`; set `bb84517031d3`.
Signal close 0.8315 (reference 0.505); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): CYN 0.24, CHGA 0.9109, RDHL 0.3284, BQ 0.52, RGNT 0.9225.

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

### US AOMC (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-AOMC` (PASS), bound to ledger record `1834935afbed`; set `33e8fde28e4e`.
Signal close 10.81 (reference 6.79); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): BWAY 10.1, SMXT 7.16, REFI 9.11, VMET 7.44, AUDC 10.11.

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

### US DFSC (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-DFSC` (PASS), bound to ledger record `c540ad97ce5d`; set `f6e0d3d3ac76`.
Signal close 9.73 (reference 6.155); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): PBHC 17.74, NCEW 19, ADSE 11, RACD 10.845, SRL 5.33.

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

### US MDXH (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-MDXH` (PASS), bound to ledger record `8ced5390744f`; set `93cc1cf3c6d9`.
Signal close 2.38 (reference 1.71); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): BGSF 3.23, XBIO 1.24, MTC 2.54, OPNW 3.25, BFRG 1.86.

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

### US ALOY (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-ALOY` (PASS), bound to ledger record `7fa3260304a8`; set `7a2d722be5d2`.
Signal close 4.68 (reference 3.43); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): QTRX 2.56, GSM 2.51, KDK 1.31, NB 2.45, BIOA 4.92.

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

### US LGO (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-LGO` (PASS), bound to ledger record `17fe885ec1a9`; set `2c4cb50f887d`.
Signal close 0.2731 (reference 0.21); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): VNTG 0.464, SKYQ 0.7938, MTNB 0.8561, BNKK 0.7752, SDA 0.2798.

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

### US DAVA (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-DAVA` (PASS), bound to ledger record `ac9d5159e1a3`; set `fcea043e5b8e`.
Signal close 1.68 (reference 1.19); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): DHX 4.1, SIGA 2.73, SY 2.07, NFGC 1.37, KLXE 1.05.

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

### US SOC (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-SOC` (PASS), bound to ledger record `3ae94c5442db`; set `1db7ce4ed813`.
Signal close 0.8267 (reference 0.462); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq): IVVD 0.5288, SES 0.34, OMSW 0.0431, CABA 0.3849, ALLO 0.7263.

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

### US SIF (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-SIF` (PASS), bound to ledger record `c12d99f41d66`; set `a759bd59ba7e`.
Signal close 31.8 (reference 21.67); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): MLPB 28.56, PMTS 28.21, GENC 20.82, NYAX 52.97, AVRX 26.1.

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

### US AVXL (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-AVXL` (PASS), bound to ledger record `8c9ffb266264`; set `9fef481bcc2c`.
Signal close 0.801 (reference 0.57); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): CIRC 0.2501, PLAG 0.479, ELPW 0.7761, RUBI 0.9286, CGTX 0.659.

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

### US ARMP (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-ARMP` (PASS), bound to ledger record `8807a8db0ebc`; set `0a5344aa5678`.
Signal close 2.4 (reference 1.68); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): VENU 1.02, VERU 1.38, TTGT 1.62, BMM 2.32, UP 1.29.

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

### US LBGJ (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-LBGJ` (PASS), bound to ledger record `a71a829762d5`; set `2f21e6322dcd`.
Signal close 4.15 (reference 2.97); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): COOT 1.04, HBNB 5, ETS 3.5, EP 3.11, XBIT 2.1.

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

### US LIQT (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-LIQT` (PASS), bound to ledger record `b056ee77432c`; set `921156fc86a0`.
Signal close 0.2901 (reference 0.22); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): KITT 0.808, IVDA 0.195, CNET 0.798, NA 0.9999, XWEL 0.6.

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

### US CIGL (2026-12-23) - sealed 2026-12-23T23:00:19Z, cutoff 2026-12-24T13:30:00Z
Decision `SCAN-US-2026-12-23-G2_RET30-CIGL` (PASS), bound to ledger record `cbb411cf5e43`; set `7a44efd9b993`.
Signal close 4.56 (reference 3.46); entry: the next session's opening print.
Tag: 27 flags today vs trailing median 20.5 -> hot_day = True.
Twins (band+liq+mom+dd): JFIN 1.23, CXAI 1.36, NAII 1.05, BYAH 1.2, XCUR 1.44.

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

### CRYPTO DIA (2026-12-23) - sealed 2026-12-24T00:26:35Z, cutoff 2026-12-24T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-23-G2_RET30-DIA` (PASS), bound to ledger record `68168dd3bf3f`; set `455af248c75d`.
Signal close 0.1972 (reference 0.1042); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.1976 at 2026-12-24T00:26:38Z.
Tag: 2 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq): HOLO 0.0327, AEVO 0.01382, MTL 0.1761, REQ 0.0322, CGPT 0.01036.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.062 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.000 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.490 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.204 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO GPROB (2026-12-23) - sealed 2026-12-24T00:26:35Z, cutoff 2026-12-24T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-23-G2_RET30-GPROB` (PASS), bound to ledger record `e796cc0eab57`; set `29ddfbfce002`.
Signal close 0.69 (reference 0.48); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.7 at 2026-12-24T00:26:39Z.
Tag: 2 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq): PUNDIX 0.0653, HOLO 0.0327, ZRX 0.0627, SFP 0.1626, FTT 0.1392.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.062 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.000 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.490 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.204 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX FLMC (2026-12-23) - sealed 2026-12-23T10:28:42Z, cutoff 2026-12-24T01:45:00Z
Decision `SCAN-2026-12-23-F1_ARA-FLMC` (PASS), bound to ledger record `06a7e6b9e4f0`; set `a574bb2d94df`.
Signal close 96 (reference 88.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 1 flags today vs trailing median 3.0 -> hot_day = False.
Twins (band+liq+mom+dd): UDNG 161, CTTH 54, SOFA 148, PPRE 54, BKDP 119.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.203 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.025 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.190 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

## Latest resolutions

| Set | Window | Status | Candidate | Net | Twins mean | Diff | Cone (candidate / twins' rate) |
|---|---|---|---|---:|---:|---:|---|
| US-2026-12-21-G2_RET30-DOGZ | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=? |
| US-2026-12-21-G2_RET30-ATPC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-21-G2_RET30-VRAX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-21-G2_RET30-CSAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.20, BEATS_TWINS_1=1/0.40 |
| US-2026-12-21-G2_RET30-DGNX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-21-G2_RET30-KITT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.33, UP10_1=0/0.00, BEATS_TWINS_1=0 |
| US-2026-12-21-G2_RET30-EUDA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-21-G2_RET30-JAGX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-21-G2_RET30-AMOD | NEXT1 | UNRESOLVABLE (recorded signal close 0.0899 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-21-G2_RET30-OXBR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=? |
| US-2026-12-21-G2_RET30-CURX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-21-G2_RET30-MODD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-21-G2_RET30-CARS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-21-G2_RET30-LXEH | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=1/0.40 |
| US-2026-12-21-G2_RET30-JOB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-21-G2_RET30-MEGL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=1/0.40 |
| US-2026-12-21-G2_RET30-WTF | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.25, BEATS_TWINS_1=0/0.50 |
| US-2026-12-21-G2_RET30-DPU | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-21-G2_RET30-BUUU | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-21-G2_RET30-POWB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-21-G2_RET30-SANA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-21-G2_RET30-XRX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.20, BEATS_TWINS_1=1/0.40 |
| US-2026-12-21-G2_RET30-INVZ | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-21-G2_RET30-GRSD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.50, BEATS_TWINS_1=? |
| US-2026-12-21-G2_RET30-GOVX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-21-G2_RET30-KAPA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-21-G2_RET30-PWCM | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-21-G2_RET30-OLB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.25, UP10_1=0/0.25, BEATS_TWINS_1=0/0.50 |
| US-2026-12-21-G2_RET30-CDT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-21-G2_RET30-QNME | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| CRYPTO-2026-12-02-G2_RET30-MEME | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.20, DOUBLE_20=0/0.00 |
| CRYPTO-2026-12-02-G2_RET30-MARSCOIN | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| CRYPTO-2026-12-21-G2_RET30-HOME | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| 2026-11-25-F1_ARA-CITY | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-25-F1_ARA-VOKS | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.00, DOUBLE_20=0/0.00 |
| 2026-11-25-F1_ARA-YUPI | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-25-F1_ARA-INPS | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.00, DOUBLE_20=0/0.00 |
| 2026-12-22-F1_ARA-ECII | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.40 |
| 2026-12-22-F1_ARA-SHID | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| 2026-12-22-F1_ARA-TRUK | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.20, BEATS_TWINS_1=1/0.40 |

