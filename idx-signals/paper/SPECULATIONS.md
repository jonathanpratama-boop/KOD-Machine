# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-04T00:27:39Z from `paper/speculations.jsonl`: 609 sets sealed, 1068 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 101 sets over 26 signal sessions (2026-10-29 .. 2026-12-03, 3.88 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 82 | 59 | 59 | 20 | -4.75% | -6.74% | +0.11% | -4.85% | -2.34 | 0.985 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.141 (register per-session sd) | 450 | 72 | 18 | 1 |

PATH20 windows resolved: 23; NEXT1: 98.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 82 | 0.171 | 0.012 | 0.183 | 0.1417 | 0.2500 | 0.1588 |
| FADE10_5 | 59 | 0.407 | 0.066 | 0.359 | 0.2436 | 0.2500 | 0.2458 |
| GAIN0_5 | 59 | 0.288 | 0.488 | 0.311 | 0.2056 | 0.2500 | 0.2301 |
| BEATS_TWINS_5 | 59 | 0.322 | 0.495 | 0.500 | 0.2500 | 0.2500 | 0.2438 |
| RUN30_20 | 23 | 0.261 | 0.043 | 0.500 | 0.2500 | 0.2500 | 0.2281 |
| DOUBLE_20 | 23 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.2174 |
| DOWN10_1 | 97 | 0.000 | 0.000 | 0.119 | 0.0593 | 0.2500 | 0.0515 |
| UP10_1 | 97 | 0.196 | 0.016 | 0.319 | 0.1676 | 0.2500 | 0.1646 |
| BEATS_TWINS_1 | 97 | 0.392 | 0.485 | 0.500 | 0.2500 | 0.2500 | 0.2427 |

## US: 474 sets over 26 signal sessions (2026-10-27 .. 2026-12-02, 18.23 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 260 | 260 | 260 | 20 | -5.07% | -10.65% | -4.53% | -0.54% | -0.08 | 0.531 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.192 (register per-session sd) | 828 | 133 | 34 | n/a |

PATH20 windows resolved: 49; NEXT1: 390.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 260 | 0.158 | 0.046 | 0.154 | 0.1328 | 0.2500 | 0.1433 |
| FADE10_5 | 260 | 0.508 | 0.334 | 0.403 | 0.2609 | 0.2500 | 0.2542 |
| GAIN0_5 | 260 | 0.312 | 0.335 | 0.425 | 0.2274 | 0.2500 | 0.2233 |
| BEATS_TWINS_5 | 260 | 0.400 | 0.492 | 0.500 | 0.2500 | 0.2500 | 0.2492 |
| RUN30_20 | 49 | 0.184 | 0.123 | 0.500 | 0.2500 | 0.2500 | 0.2030 |
| DOUBLE_20 | 49 | 0.041 | 0.029 | 0.500 | 0.2500 | 0.2500 | 0.1222 |
| DOWN10_1 | 390 | 0.300 | 0.068 | 0.312 | 0.2159 | 0.2500 | 0.2127 |
| UP10_1 | 390 | 0.233 | 0.063 | 0.233 | 0.1870 | 0.2500 | 0.1885 |
| BEATS_TWINS_1 | 380 | 0.445 | 0.499 | 0.500 | 0.2500 | 0.2500 | 0.2490 |

## CRYPTO: 34 sets over 23 signal sessions (2026-10-27 .. 2026-12-03, 0.89 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 28 | 28 | 28 | 19 | -28.17% | -31.72% | -6.76% | -21.41% | -4.41 | 1.000 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.187 (register per-session sd) | 783 | 126 | 32 | 36 |

PATH20 windows resolved: 15; NEXT1: 30.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 28 | 0.036 | 0.014 | 0.185 | 0.0566 | 0.2500 | 0.1791 |
| FADE10_5 | 28 | 0.821 | 0.321 | 0.511 | 0.2430 | 0.2500 | 0.2124 |
| GAIN0_5 | 28 | 0.143 | 0.200 | 0.314 | 0.1517 | 0.2500 | 0.2114 |
| BEATS_TWINS_5 | 28 | 0.179 | 0.479 | 0.500 | 0.2500 | 0.2500 | 0.1919 |
| RUN30_20 | 15 | 0.067 | 0.067 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOUBLE_20 | 15 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOWN10_1 | 30 | 0.633 | 0.040 | 0.519 | 0.2402 | 0.2500 | 0.2367 |
| UP10_1 | 30 | 0.200 | 0.033 | 0.440 | 0.2057 | 0.2500 | 0.2033 |
| BEATS_TWINS_1 | 30 | 0.300 | 0.487 | 0.500 | 0.2500 | 0.2500 | 0.2188 |

## Latest sealed sets (postcards from the future)

### US VGAS (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-VGAS` (PASS), bound to ledger record `e0362761a20b`; set `07502914520d`.
Signal close 3.09 (reference 0.999); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): OKYO 1.57, HHS 4.42, RECT 1.43, BCG 1.76, XBIT 2.25.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US OXBR (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-OXBR` (PASS), bound to ledger record `11f6b57dd66d`; set `8c0a7901b059`.
Signal close 0.7949 (reference 0.383); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): HPAI 0.2702, AIMD 0.905, PLAG 0.399, CNTX 0.2034, PMAX 0.6817.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TWG (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-TWG` (PASS), bound to ledger record `ff905bdf794f`; set `4dd0b7404ec0`.
Signal close 3.9 (reference 1.58); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): CVV 4.37, WOK 1.37, ZEPP 2.74, LCU 4.61, UPC 1.605.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US EZGO (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-EZGO` (PASS), bound to ledger record `ea6af7ddc322`; set `d0e0d873dd66`.
Signal close 5.32 (reference 1.24); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): BANL 5.99, JXG 14.99, CUB 11.02, IRHO 10.14, OCAC 10.08.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JEM (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-JEM` (PASS), bound to ledger record `322541c1abed`; set `67a54adae1bf`.
Signal close 31.94 (reference 14.03); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom): AUBN 26.01, GBLI 22, FORTY 129.233, DGICB 31.2, SENEB 35.71.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BYAH (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-BYAH` (PASS), bound to ledger record `063b39130ecd`; set `924a697fb338`.
Signal close 2.36 (reference 1.2); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): SPHL 2.665, NCEL 2.7, ATTT 2.3671, MODD 2.305, SPPL 2.65.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US AIXI (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-AIXI` (PASS), bound to ledger record `8c78e431cd4a`; set `94b5dc82dc02`.
Signal close 2.34 (reference 1.4); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): API 3.37, BDTX 1.555, INSG 3.84, TPVG 3.92, BZUN 2.9.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BFRG (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-BFRG` (PASS), bound to ledger record `cf0827bc0d70`; set `ec1dba8e9242`.
Signal close 3.42 (reference 2.15); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): SGLY 3.25, CLIR 1.55, SNAL 1.94, PLSM 1.22, MB 3.2118.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ANPA (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-ANPA` (PASS), bound to ledger record `ccc755cef283`; set `eaf03989dcf8`.
Signal close 1.47 (reference 1.08); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): CTRM 1.37, REED 1.34, CBUS 1.2, VBIO 2.33, WOK 1.37.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CIRC (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-CIRC` (PASS), bound to ledger record `3b9cbfc60f25`; set `f14aca6f7454`.
Signal close 0.511 (reference 0.348); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): YCBD 0.429, IGC 0.2181, VNTG 0.562, RDHL 0.5274, UCL 0.35.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US RETO (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-RETO` (PASS), bound to ledger record `2b51bc7bc548`; set `5d7d37ab1440`.
Signal close 30.99 (reference 11.19); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom): BOTJ 25.01, VABK 48.42, TAYD 58.39, MF 20.2, GBC 34.79.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ZNB (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-ZNB` (PASS), bound to ledger record `2e5863d8906b`; set `5e6025dbf592`.
Signal close 0.304 (reference 0.22); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): CHRS 0.55, EYPT 0.3007, CRMN 0.7311, BXBL 0.9337, BURU 0.167.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US LAES (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-LAES` (PASS), bound to ledger record `1aa4a14e321e`; set `9f375019d9be`.
Signal close 3.01 (reference 2.22); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): GEVO 1.74, SABS 3.61, BGS 4.06, POWW 2.81, TTEC 3.89.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TGEN (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-TGEN` (PASS), bound to ledger record `9deefa3b700e`; set `70b501abed66`.
Signal close 2.67 (reference 2.0); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): INDP 3.3, AVIR 4.29, PACK 3.27, FBIO 2.12, TPET 1.79.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SWAG (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-SWAG` (PASS), bound to ledger record `2e3343311641`; set `acbc32e584d8`.
Signal close 1.64 (reference 1.19); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): BLIV 2.98, PRFX 1.37, SILO 2.17, SANG 4.63, ORKT 1.01.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NCTY (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-NCTY` (PASS), bound to ledger record `f2f34d3f3bef`; set `d2fac2a761d7`.
Signal close 3.09 (reference 2.09); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): ATTT 2.3671, IFBD 1.53, AZR 4.39, LPA 2.59, GTIM 1.36.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BTQ (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-BTQ` (PASS), bound to ledger record `820ce16944d1`; set `aaf639762bb6`.
Signal close 2.74 (reference 2.07); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): NAUT 2.39, PEPG 4.4, CLNE 1.58, GROY 2.75, ANGX 4.62.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US PAVM (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-PAVM` (PASS), bound to ledger record `aab1dc18bbff`; set `af8fd720fc60`.
Signal close 1.86 (reference 1.4); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): NNNN 3.62, IMMP 3.12, AGRZ 2, CMMB 1.54, FLYE 1.8.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ASPI (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-ASPI` (PASS), bound to ledger record `135fd78c97b8`; set `d1c3b177756c`.
Signal close 2.43 (reference 1.6); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): XNDU 2.78, INDI 1.88, KDK 1.71, STAK 2.51, PDYN 3.55.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GOVX (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-GOVX` (PASS), bound to ledger record `42bda477ed31`; set `7ab3465e7665`.
Signal close 4.09 (reference 2.85); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): FHTX 2.27, NTHI 3.16, CRVO 2.07, VYGR 1.93, GRML 4.97.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MPU (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-MPU` (PASS), bound to ledger record `6c30ad4eb291`; set `988d751671e1`.
Signal close 9.27 (reference 6.85); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): PXLW 7.13, STEW 18.79, VEEA 5.85, ANTX 6.27, KMDA 8.9.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GNS (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-GNS` (PASS), bound to ledger record `e4ecb0282d7a`; set `dd3d2230b05c`.
Signal close 0.7436 (reference 0.505); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom): PZG 0.9642, HUMA 0.5363, VIVS 0.276, ALDX 0.9533, QUCY 0.9866.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US AGXI (2026-12-02) - sealed 2026-12-02T22:57:07Z, cutoff 2026-12-03T13:30:00Z
Decision `SCAN-US-2026-12-02-G2_RET30-AGXI` (PASS), bound to ledger record `a7a6da9060a9`; set `c8ce08970e8a`.
Signal close 33.45 (reference 9.5); entry: the next session's opening print.
Tag: 23 flags today vs trailing median 17.5 -> hot_day = True.
Twins (band+liq+mom+dd): IIF 24.01, MGRT 151, BME 47.38, ASIC 26.65, NRP 119.3.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.182 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.023 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.302 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.242 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO STRK (2026-12-03) - sealed 2026-12-04T00:27:10Z, cutoff 2026-12-04T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-03-G2_RET30-STRK` (PASS), bound to ledger record `c22435af66dd`; set `2ee6f0c325cb`.
Signal close 0.03416 (reference 0.02491); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.03463 at 2026-12-04T00:27:17Z.
Tag: 2 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom): 币安人生 0.4366, JST 0.15171, TRX 0.283, INIT 0.11651, SENT 0.02504.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.607 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.214 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO SNXXB (2026-12-03) - sealed 2026-12-04T00:27:10Z, cutoff 2026-12-04T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-03-G2_RET30-SNXXB` (PASS), bound to ledger record `713bab606767`; set `1345a6a19d96`.
Signal close 2.92 (reference 2.0); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 2.87 at 2026-12-04T00:27:15Z.
Tag: 2 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom): CAKE 1.453, RENDER 1.238, SOL 68.76, LINK 8.598, SOXLB 47.59.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.607 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.214 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX VOKS (2026-12-03) - sealed 2026-12-03T10:28:10Z, cutoff 2026-12-04T01:45:00Z
Decision `SCAN-2026-12-03-F1_ARA-VOKS` (PASS), bound to ledger record `d624a4d92c75`; set `ec4f3480678e`.
Signal close 540 (reference 434.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 2 flags today vs trailing median 4.5 -> hot_day = False.
Twins (band+liq+mom+dd): KRAS 204, DGNS 368, TBIG 1380, BMHS 208, SOTS 640.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.204 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

## Latest resolutions

| Set | Window | Status | Candidate | Net | Twins mean | Diff | Cone (candidate / twins' rate) |
|---|---|---|---|---:|---:|---:|---|
| US-2026-12-01-G2_RET30-SCLX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.40, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-STEM | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.50 |
| US-2026-12-01-G2_RET30-ARAY | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-ABTC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-AIOS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-IBG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1 |
| US-2026-12-01-G2_RET30-NIPG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.40, BEATS_TWINS_1=0/0.40 |
| US-2026-12-01-G2_RET30-FNUC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-01-G2_RET30-DRUG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-01-G2_RET30-DEFT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-01-G2_RET30-SMX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.20, BEATS_TWINS_1=1/0.60 |
| US-2026-12-01-G2_RET30-EMAT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-01-G2_RET30-ADGM | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-CETX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.50 |
| US-2026-12-01-G2_RET30-PLUT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.33, UP10_1=0/0.67, BEATS_TWINS_1=0 |
| US-2026-12-01-G2_RET30-CRIS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| CRYPTO-2026-11-12-G2_RET30-BARD | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.20, DOUBLE_20=0/0.00 |
| CRYPTO-2026-11-26-G2_RET30-INIT | BASE5 | RESOLVED | TRADED | -30.72% | -24.76% | -5.96% | RUN30_5=0/0.00, FADE10_5=1/0.60, GAIN0_5=0/0.00, BEATS_TWINS_5=0/0.40 |
| 2026-11-05-F1_ARA-YUPI | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-05-F1_ARA-BELL | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-05-F1_ARA-AGAR | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.20, DOUBLE_20=0/0.00 |
| 2026-11-05-F1_ARA-BAJA | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.60, DOUBLE_20=0/0.00 |
| 2026-11-05-F1_ARA-FLMC | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-05-F1_ARA-AIMS | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-23-F1_ARA-VOKS | BASE5 | RESOLVED | TRADED | +49.40% | +6.41% | +43.00% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.60, BEATS_TWINS_5=1/0.40 |
| 2026-11-25-F1_ARA-CITY | BASE5 | RESOLVED | TRADED | -6.74% | +0.52% | -7.26% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.40 |
| 2026-11-25-F1_ARA-VOKS | BASE5 | RESOLVED | TRADED | +5.46% | +0.55% | +4.91% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.80, BEATS_TWINS_5=1/0.40 |
| 2026-11-25-F1_ARA-YUPI | BASE5 | RESOLVED | TRADED | -5.44% | -2.26% | -3.17% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.40 |
| 2026-11-25-F1_ARA-INPS | BASE5 | RESOLVED | NOT_FILLABLE | n/a | n/a | n/a | RUN30_5=1/0.00, FADE10_5=?/0.00, GAIN0_5=?/0.60, BEATS_TWINS_5=?/0.60 |
| 2026-12-02-F1_ARA-PRDL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| 2026-12-02-F1_ARA-FPNI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| 2026-12-02-F1_ARA-BNLI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| 2026-12-02-F1_ARA-RANS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.20 |
| CRYPTO-2026-11-13-G2_RET30-SHELL | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| CRYPTO-2026-11-13-G2_RET30-SOPH | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| CRYPTO-2026-11-27-G2_RET30-PORTAL | BASE5 | RESOLVED | TRADED | -74.23% | -3.04% | -71.19% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.60 |
| CRYPTO-2026-11-27-G2_RET30-HAEDAL | BASE5 | RESOLVED | TRADED | -33.74% | -1.64% | -32.10% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.40 |
| CRYPTO-2026-11-27-G2_RET30-ACE | BASE5 | RESOLVED | TRADED | -11.45% | -9.38% | -2.07% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.00, BEATS_TWINS_5=0/0.60 |
| CRYPTO-2026-12-02-G2_RET30-MEME | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| CRYPTO-2026-12-02-G2_RET30-MARSCOIN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |

