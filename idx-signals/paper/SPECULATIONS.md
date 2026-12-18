# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-18T23:11:29Z from `paper/speculations.jsonl`: 782 sets sealed, 1769 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 107 sets over 30 signal sessions (2026-10-29 .. 2026-12-11, 3.34 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 98 | 71 | 71 | 25 | -4.80% | -6.92% | -0.37% | -4.43% | -2.58 | 0.992 | 60 / next 120 | not eligible at the n>=60 look; continues |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.129 (register per-session sd) | 373 | 60 | 15 | 15 |

PATH20 windows resolved: 52; NEXT1: 103.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 98 | 0.163 | 0.014 | 0.183 | 0.1370 | 0.2500 | 0.1512 |
| FADE10_5 | 71 | 0.408 | 0.069 | 0.359 | 0.2441 | 0.2500 | 0.2460 |
| GAIN0_5 | 71 | 0.296 | 0.434 | 0.311 | 0.2085 | 0.2500 | 0.2296 |
| BEATS_TWINS_5 | 71 | 0.352 | 0.490 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| RUN30_20 | 52 | 0.173 | 0.065 | 0.500 | 0.2500 | 0.2500 | 0.1602 |
| DOUBLE_20 | 52 | 0.019 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.1154 |
| DOWN10_1 | 102 | 0.000 | 0.000 | 0.113 | 0.0564 | 0.2500 | 0.0490 |
| UP10_1 | 102 | 0.196 | 0.016 | 0.313 | 0.1673 | 0.2500 | 0.1645 |
| BEATS_TWINS_1 | 102 | 0.392 | 0.482 | 0.500 | 0.2500 | 0.2500 | 0.2427 |

## US: 625 sets over 34 signal sessions (2026-10-27 .. 2026-12-18, 18.38 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 522 | 522 | 522 | 32 | -8.42% | -13.57% | -3.81% | -4.61% | -1.08 | 0.856 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.160 (register per-session sd) | 579 | 93 | 24 | n/a |

PATH20 windows resolved: 202; NEXT1: 530.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 522 | 0.182 | 0.056 | 0.154 | 0.1497 | 0.2500 | 0.1543 |
| FADE10_5 | 522 | 0.548 | 0.315 | 0.403 | 0.2687 | 0.2500 | 0.2501 |
| GAIN0_5 | 522 | 0.289 | 0.339 | 0.425 | 0.2240 | 0.2500 | 0.2103 |
| BEATS_TWINS_5 | 522 | 0.366 | 0.496 | 0.500 | 0.2500 | 0.2500 | 0.2369 |
| RUN30_20 | 202 | 0.243 | 0.142 | 0.500 | 0.2500 | 0.2500 | 0.1978 |
| DOUBLE_20 | 202 | 0.074 | 0.030 | 0.500 | 0.2500 | 0.2500 | 0.0893 |
| DOWN10_1 | 530 | 0.326 | 0.074 | 0.311 | 0.2246 | 0.2500 | 0.2220 |
| UP10_1 | 530 | 0.209 | 0.058 | 0.231 | 0.1718 | 0.2500 | 0.1727 |
| BEATS_TWINS_1 | 519 | 0.426 | 0.500 | 0.500 | 0.2500 | 0.2500 | 0.2462 |

## CRYPTO: 50 sets over 30 signal sessions (2026-10-27 .. 2026-12-12, 1.06 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 39 | 39 | 39 | 25 | -10.83% | -27.92% | -5.55% | -5.28% | -0.55 | 0.707 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.624 (register per-session sd) | 8775 | 1404 | 351 | 20 |

PATH20 windows resolved: 19; NEXT1: 47.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 39 | 0.077 | 0.015 | 0.185 | 0.0826 | 0.2500 | 0.1763 |
| FADE10_5 | 39 | 0.769 | 0.303 | 0.511 | 0.2442 | 0.2500 | 0.2268 |
| GAIN0_5 | 39 | 0.179 | 0.282 | 0.314 | 0.1654 | 0.2500 | 0.2129 |
| BEATS_TWINS_5 | 39 | 0.205 | 0.497 | 0.500 | 0.2500 | 0.2500 | 0.1972 |
| RUN30_20 | 19 | 0.105 | 0.053 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOUBLE_20 | 19 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOWN10_1 | 47 | 0.489 | 0.055 | 0.540 | 0.2602 | 0.2500 | 0.2555 |
| UP10_1 | 47 | 0.191 | 0.034 | 0.353 | 0.1856 | 0.2500 | 0.1839 |
| BEATS_TWINS_1 | 47 | 0.362 | 0.498 | 0.500 | 0.2500 | 0.2500 | 0.2391 |

## Latest sealed sets (postcards from the future)

### US TKLF (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-TKLF` (PASS), bound to ledger record `283b93c19ca7`; set `29aaf9c292ba`.
Signal close 2.2 (reference 1.45); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SWAG 1.6, OMSE 4.68, LOAN 3.51, ANGH 3.54, CULP 4.44.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JUNS (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-JUNS` (PASS), bound to ledger record `039977080a95`; set `8470d606198d`.
Signal close 3.2 (reference 1.001); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): ANGH 3.54, ELUT 1.03, RDI 1.95, GLXG 1.34, CVU 4.78.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BGLC (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-BGLC` (PASS), bound to ledger record `c8e0764c165e`; set `b818a58b696a`.
Signal close 1.14 (reference 0.58); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SNT 2.07, BMMX 2.62, CHNR 3.115, BRLT 1.27, SKIL 4.75.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BDRX (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-BDRX` (PASS), bound to ledger record `2623df73cd3c`; set `02b484fcea0a`.
Signal close 2.27 (reference 0.982); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): RAYA 1.09, NPT 2.02, SOTK 4.335, SSII 1.45, CMND 3.61.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CGTL (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-CGTL` (PASS), bound to ledger record `6a354da4bcc0`; set `11cdd3a848a7`.
Signal close 2.08 (reference 1.46); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): JZ 1.33, JWEL 1.31, RYOJ 1.99, LABT 3.11, RTB 3.03.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MOBX (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-MOBX` (PASS), bound to ledger record `743f9f2de478`; set `308219e1df83`.
Signal close 1.55 (reference 1.08); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): INDO 1.56, VATE 3.08, LNSR 4.4, USIO 1.8, GYRE 3.37.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ZDGE (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-ZDGE` (PASS), bound to ledger record `453764773f41`; set `053d5ae778dd`.
Signal close 3.01 (reference 2.05); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): PRLD 4.8, GCL 1.89, ASG 4.8, DH 1.42, KRMD 3.64.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US EUDA (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-EUDA` (PASS), bound to ledger record `c4a83e83f3d3`; set `31eeabbce5f9`.
Signal close 3.91 (reference 2.31); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): GFAI 2.815, CNF 1.65, XOS 1.32, MSAI 2.74, CFND 1.62.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TVGN (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-TVGN` (PASS), bound to ledger record `ffa2da1591ea`; set `4bf3ff1297fc`.
Signal close 1.84 (reference 1.405); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): LVLU 4.12, NAAS 1.55, RTB 3.03, ITOC 1.41, HUDI 3.71.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CABO (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-CABO` (PASS), bound to ledger record `50746b781e91`; set `b91d7753c301`.
Signal close 3.78 (reference 2.51); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): PMN 3.67, ALTI 1.92, PEW 1.39, PUSA 2.36, TAOX 1.82.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US PARA (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-PARA` (PASS), bound to ledger record `df5bddd8bdad`; set `ee33f96ceb84`.
Signal close 2.26 (reference 1.67); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): USGO 3.14, SKYA 1.01, UP 1.06, CVM 1.08, ATLX 1.12.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TRVG (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-TRVG` (PASS), bound to ledger record `9bc84f79bf13`; set `f4ede4812127`.
Signal close 5.08 (reference 3.77); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): MYPS 5.77, VMD 9.28, VHI 17, ICCC 13.14, LGCY 9.33.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ARAI (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-ARAI` (PASS), bound to ledger record `7950abb590b6`; set `56731c34af8f`.
Signal close 2.03 (reference 1.45); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): NOMA 1.39, MTNB 1.21, YAAS 4.51, GNPX 1.82, LFT 3.66.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NWCL (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-NWCL` (PASS), bound to ledger record `adf725dd4ea1`; set `a4941cbaa2ca`.
Signal close 3.55 (reference 2.2); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SION 2.97, ATYR 3.62, SMX 2.83, FF 3.09, IMDX 1.68.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US YSS (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-YSS` (PASS), bound to ledger record `4f1c4ad35591`; set `c8b52b6bcf85`.
Signal close 4.12 (reference 3.01); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): AREC 1.26, RZLV 1.54, XTND 2.63, NXH 1.27, ABTC 4.42.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JLHL (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-JLHL` (PASS), bound to ledger record `22412ac62683`; set `f7125d11417f`.
Signal close 14.37 (reference 10.86); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): AZ 5.78, SAMG 11.05, BGIN 6.93, AMRO 6.99, SPWR 6.58.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US AIFC (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-AIFC` (PASS), bound to ledger record `0db0ca6a50e7`; set `6e78d248fbb8`.
Signal close 2.86 (reference 1.95); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): FCUV 3.62, FGC 4.43, EMPD 1.74, BMM 2.23, TONX 2.19.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US HIT (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-HIT` (PASS), bound to ledger record `604b1eba61f8`; set `0415bf7eb15b`.
Signal close 0.2974 (reference 0.223); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SURG 0.0925, GDTC 0.62, OBAI 0.1562, SEED 0.5554, ELBM 0.3422.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BESS (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-BESS` (PASS), bound to ledger record `8782ee19e5c5`; set `8c7f95e3df24`.
Signal close 2.84 (reference 2.12); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): GRML 3.99, APUS 2.79, ZNTL 1.42, SLSN 1.64, BSIN 1.11.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CVRX (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-CVRX` (PASS), bound to ledger record `23fe0dcb58fc`; set `856e46c2fe7b`.
Signal close 0.6108 (reference 0.462); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): ZBAO 0.1267, CRMN 0.85, FAMI 0.2635, LUCD 0.49, KSCP 0.4241.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FXHO (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-FXHO` (PASS), bound to ledger record `6de9c0ba5db8`; set `0c65d940715b`.
Signal close 7.18 (reference 5.12); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): FRSX 7.16, XCH 5.03, PHOS 9.96, MEGL 12, SFWL 6.17.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ZJYL (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-ZJYL` (PASS), bound to ledger record `73ef374aea69`; set `433097d932cc`.
Signal close 5.85 (reference 4.18); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): IOR 19.4, BHV 12.708, DPU 18.999, AERT 9.06, TCBS 18.5.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US PODC (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-PODC` (PASS), bound to ledger record `56402005044e`; set `34ba09c9b9e7`.
Signal close 2.13 (reference 1.63); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SNOA 1.06, SKIL 4.75, CAAS 4.32, PN 2.32, SNT 2.07.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CITR (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-CITR` (PASS), bound to ledger record `dc4678d8e8ed`; set `0b3363cc9758`.
Signal close 2.74 (reference 2.0); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): MRDN 4.06, NA 1.16, PPCB 4.47, MTEX 2.55, FABC 1.27.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BGDE (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-BGDE` (PASS), bound to ledger record `b0bb6c10bcf7`; set `920778bc07bc`.
Signal close 2.81 (reference 1.97); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): PUSA 2.36, ZSQR 2.74, PALI 1.085, PEW 1.39, LFMD 1.8.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US PASW (2026-12-18) - sealed 2026-12-18T23:03:44Z, cutoff 2026-12-21T13:30:00Z
Decision `SCAN-US-2026-12-18-G2_RET30-PASW` (PASS), bound to ledger record `85c67f24ace2`; set `5f19f3c9728a`.
Signal close 1.08 (reference 0.804); entry: the next session's opening print.
Tag: 26 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): RCT 1.04, TULP 2, CCIF 1.3, HAO 1.6657, BKYI 1.97.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.208 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.054 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.321 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.211 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO PORTO (2026-12-12) - sealed 2026-12-13T00:27:31Z, cutoff 2026-12-13T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-12-G2_RET30-PORTO` (PASS), bound to ledger record `52fad69e8cf6`; set `cbf0f8b8291e`.
Signal close 0.41 (reference 0.256); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.39 at 2026-12-13T00:27:34Z.
Tag: 1 flags today vs trailing median 1.0 -> hot_day = False.
Twins (band+liq+mom): ZBT 0.0477, GAS 0.857, RLC 0.3006, CITY 0.205, CATI 0.03354.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.523 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.205 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX GRIA (2026-12-11) - sealed 2026-12-11T10:27:05Z, cutoff 2026-12-14T01:45:00Z
Decision `SCAN-2026-12-11-F1_ARA-GRIA` (PASS), bound to ledger record `b7847d47a4da`; set `7cf90dc0f292`.
Signal close 151 (reference 112.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 2 flags today vs trailing median 4.0 -> hot_day = False.
Twins (band+liq+mom+dd): TNCA 151, PICO 140, CITY 131, TOSK 69, SOLA 66.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.152 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.000 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.188 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX ALKA (2026-12-11) - sealed 2026-12-11T10:27:05Z, cutoff 2026-12-14T01:45:00Z
Decision `SCAN-2026-12-11-F1_ARA-ALKA` (PASS), bound to ledger record `914fc7c4724a`; set `c492bcfa188a`.
Signal close 4120 (reference 3300.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 2 flags today vs trailing median 4.0 -> hot_day = False.
Twins (band+liq+mom+dd): UANG 1960, AGAR 1190, OILS 218, SMMT 2330, FORE 540.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.152 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.000 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.188 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

## Latest resolutions

| Set | Window | Status | Candidate | Net | Twins mean | Diff | Cone (candidate / twins' rate) |
|---|---|---|---|---:|---:|---:|---|
| US-2026-12-09-G2_RET30-ESLA | BASE5 | RESOLVED | TRADED | +51.12% | +3.50% | +47.61% | RUN30_5=1/0.00, FADE10_5=0/0.33, GAIN0_5=1/0.67, BEATS_TWINS_5=1/0.67 |
| US-2026-12-09-G2_RET30-BNAI | BASE5 | RESOLVED | TRADED | -4.68% | +0.05% | -4.73% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-09-G2_RET30-PRZO | BASE5 | RESOLVED | TRADED | -49.09% | -0.88% | -48.21% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-09-G2_RET30-TGE | BASE5 | RESOLVED | TRADED | -1.69% | +2.76% | -4.45% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-10-G2_RET30-YSXT | BASE5 | RESOLVED | TRADED | -80.85% | -3.18% | -77.67% | RUN30_5=0/0.00, FADE10_5=1/0.25, GAIN0_5=0/0.50, BEATS_TWINS_5=0/0.50 |
| US-2026-12-10-G2_RET30-JUNS | BASE5 | RESOLVED | TRADED | +234.42% | -16.22% | +250.64% | RUN30_5=0/0.00, FADE10_5=0/0.40, GAIN0_5=1/0.40, BEATS_TWINS_5=1/0.60 |
| US-2026-12-10-G2_RET30-OLOX | BASE5 | UNRESOLVABLE (recorded signal close 0.2304 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-10-G2_RET30-PDC | BASE5 | RESOLVED | TRADED | -29.38% | -8.09% | -21.28% | RUN30_5=0/0.00, FADE10_5=1/0.25, GAIN0_5=0/0.25, BEATS_TWINS_5=0/0.50 |
| US-2026-12-10-G2_RET30-NXL | BASE5 | RESOLVED | TRADED | -50.00% | -7.53% | -42.47% | RUN30_5=0/0.00, FADE10_5=1/0.60, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-10-G2_RET30-TOPP | BASE5 | RESOLVED | TRADED | -43.32% | +1.11% | -44.43% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.75, BEATS_TWINS_5=0/0.50 |
| US-2026-12-10-G2_RET30-YDKG | BASE5 | RESOLVED | TRADED | -5.09% | -13.81% | +8.72% | RUN30_5=0/0.00, FADE10_5=0/0.33, GAIN0_5=0/0.00, BEATS_TWINS_5=1/0.67 |
| US-2026-12-10-G2_RET30-JZ | BASE5 | RESOLVED | TRADED | -41.22% | +3.50% | -44.72% | RUN30_5=0/0.25, FADE10_5=1/0.00, GAIN0_5=0/0.75, BEATS_TWINS_5=0/0.50 |
| US-2026-12-10-G2_RET30-AURE | BASE5 | RESOLVED | TRADED | +23.60% | -0.10% | +23.70% | RUN30_5=1/0.33, FADE10_5=0/0.33, GAIN0_5=1/0.33, BEATS_TWINS_5=1/0.33 |
| US-2026-12-10-G2_RET30-APUS | BASE5 | RESOLVED | TRADED | -35.01% | +27.25% | -62.26% | RUN30_5=0/0.60, FADE10_5=1/0.20, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.60 |
| US-2026-12-10-G2_RET30-LICN | BASE5 | RESOLVED | TRADED | -30.27% | -11.18% | -19.10% | RUN30_5=0/0.00, FADE10_5=1/0.60, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-10-G2_RET30-VNDA | BASE5 | RESOLVED | TRADED | -9.87% | +2.51% | -12.38% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.60 |
| US-2026-12-10-G2_RET30-HDRN | BASE5 | RESOLVED | TRADED | -33.24% | -1.13% | -32.11% | RUN30_5=0/0.00, FADE10_5=1/0.33, GAIN0_5=0/0.33, BEATS_TWINS_5=0/0.33 |
| US-2026-12-10-G2_RET30-AXG | BASE5 | RESOLVED | TRADED | -38.75% | -0.06% | -38.69% | RUN30_5=0/0.33, FADE10_5=1/0.33, GAIN0_5=0/0.33, BEATS_TWINS_5=0/0.33 |
| US-2026-12-10-G2_RET30-NCT | BASE5 | RESOLVED | TRADED | +30.08% | +4.27% | +25.80% | RUN30_5=0/0.20, FADE10_5=0/0.20, GAIN0_5=1/0.60, BEATS_TWINS_5=1/0.60 |
| US-2026-12-10-G2_RET30-AIOK | BASE5 | RESOLVED | TRADED | +11.89% | +5.24% | +6.66% | RUN30_5=1/0.00, FADE10_5=0/0.20, GAIN0_5=1/0.60, BEATS_TWINS_5=1/0.60 |
| US-2026-12-10-G2_RET30-SPWR | BASE5 | RESOLVED | TRADED | -6.28% | +2.42% | -8.70% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-11-G2_RET30-XTLB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-11-G2_RET30-GNLN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=1/0.20, BEATS_TWINS_1=1/0.60 |
| US-2026-12-11-G2_RET30-GVH | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-11-G2_RET30-PASW | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-11-G2_RET30-PMEC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-11-G2_RET30-RMSG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-11-G2_RET30-ELPW | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-11-G2_RET30-CABO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-11-G2_RET30-AIIO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.40, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-11-G2_RET30-AUC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-11-G2_RET30-LZMH | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=1/0.60 |
| US-2026-12-11-G2_RET30-SFIX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-11-G2_RET30-VEEA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-11-G2_RET30-FISN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-11-G2_RET30-BLIV | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-11-G2_RET30-ZSQR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-11-G2_RET30-PSIG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=? |
| US-2026-12-11-G2_RET30-TANH | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-11-G2_RET30-HPAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.40, BEATS_TWINS_1=1/0.40 |

