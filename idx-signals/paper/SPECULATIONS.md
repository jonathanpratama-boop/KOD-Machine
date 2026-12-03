# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-03T00:27:41Z from `paper/speculations.jsonl`: 606 sets sealed, 1044 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 100 sets over 25 signal sessions (2026-10-29 .. 2026-12-02, 4.00 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 77 | 55 | 55 | 19 | -5.87% | -8.34% | +0.02% | -5.89% | -2.59 | 0.991 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.140 (register per-session sd) | 439 | 71 | 18 | 2 |

PATH20 windows resolved: 17; NEXT1: 94.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 77 | 0.156 | 0.013 | 0.183 | 0.1323 | 0.2500 | 0.1496 |
| FADE10_5 | 55 | 0.436 | 0.071 | 0.359 | 0.2519 | 0.2500 | 0.2505 |
| GAIN0_5 | 55 | 0.273 | 0.484 | 0.311 | 0.1998 | 0.2500 | 0.2247 |
| BEATS_TWINS_5 | 55 | 0.309 | 0.502 | 0.500 | 0.2500 | 0.2500 | 0.2405 |
| RUN30_20 | 17 | 0.294 | 0.012 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOUBLE_20 | 17 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOWN10_1 | 93 | 0.000 | 0.000 | 0.124 | 0.0618 | 0.2500 | 0.0538 |
| UP10_1 | 93 | 0.204 | 0.017 | 0.323 | 0.1729 | 0.2500 | 0.1700 |
| BEATS_TWINS_1 | 93 | 0.398 | 0.486 | 0.500 | 0.2500 | 0.2500 | 0.2441 |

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

## CRYPTO: 32 sets over 22 signal sessions (2026-10-27 .. 2026-12-02, 0.86 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 24 | 24 | 24 | 17 | -26.61% | -30.32% | -6.27% | -20.33% | -4.04 | 1.000 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.191 (register per-session sd) | 820 | 132 | 33 | 42 |

PATH20 windows resolved: 12; NEXT1: 28.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 24 | 0.042 | 0.017 | 0.185 | 0.0604 | 0.2500 | 0.2087 |
| FADE10_5 | 24 | 0.792 | 0.325 | 0.511 | 0.2437 | 0.2500 | 0.2414 |
| GAIN0_5 | 24 | 0.167 | 0.217 | 0.314 | 0.1606 | 0.2500 | 0.2425 |
| BEATS_TWINS_5 | 24 | 0.208 | 0.475 | 0.500 | 0.2500 | 0.2500 | 0.2174 |
| RUN30_20 | 12 | 0.083 | 0.067 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOUBLE_20 | 12 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOWN10_1 | 28 | 0.607 | 0.043 | 0.513 | 0.2463 | 0.2500 | 0.2430 |
| UP10_1 | 28 | 0.214 | 0.036 | 0.456 | 0.2171 | 0.2500 | 0.2146 |
| BEATS_TWINS_1 | 28 | 0.321 | 0.493 | 0.500 | 0.2500 | 0.2500 | 0.2273 |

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

### CRYPTO MEME (2026-12-02) - sealed 2026-12-03T00:27:30Z, cutoff 2026-12-03T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-02-G2_RET30-MEME` (PASS), bound to ledger record `353c534636aa`; set `07f13c51d415`.
Signal close 0.000605 (reference 0.00029); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.000618 at 2026-12-03T00:27:35Z.
Tag: 2 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom+dd): SOLV 0.003965, BTTC 3e-07, F 0.002149, BANANAS31 0.004776, ANIME 0.002252.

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

### CRYPTO MARSCOIN (2026-12-02) - sealed 2026-12-03T00:27:30Z, cutoff 2026-12-03T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-02-G2_RET30-MARSCOIN` (PASS), bound to ledger record `07aab26629c2`; set `67e1d9048139`.
Signal close 0.0469 (reference 0.0341); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.0488 at 2026-12-03T00:27:35Z.
Tag: 2 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom): DODO 0.03877, NIGHT 0.04764, U 0.9999, XPL 0.04548, JST 0.15625.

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

### IDX PRDL (2026-12-02) - sealed 2026-12-02T10:28:47Z, cutoff 2026-12-03T01:45:00Z
Decision `SCAN-2026-12-02-F1_ARA-PRDL` (PASS), bound to ledger record `ade792ce9e07`; set `f2a67edbf289`.
Signal close 144 (reference 107.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 6 flags today vs trailing median 4.5 -> hot_day = True.
Twins (band+liq+mom+dd): NZIA 113, RGAS 68, KIOS 64, SLIS 59, DSFI 73.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.213 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX FPNI (2026-12-02) - sealed 2026-12-02T10:28:47Z, cutoff 2026-12-03T01:45:00Z
Decision `SCAN-2026-12-02-F1_ARA-FPNI` (PASS), bound to ledger record `493721a52a9d`; set `18cd120cd158`.
Signal close 486 (reference 390.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 6 flags today vs trailing median 4.5 -> hot_day = True.
Twins (band+liq+mom): TBIG 1365, INPS 2060, SAPX 286, NRCA 424, KRAS 208.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.213 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX BNLI (2026-12-02) - sealed 2026-12-02T10:28:47Z, cutoff 2026-12-03T01:45:00Z
Decision `SCAN-2026-12-02-F1_ARA-BNLI` (PASS), bound to ledger record `a871f684c683`; set `c715e9f93b36`.
Signal close 1725 (reference 1380.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 6 flags today vs trailing median 4.5 -> hot_day = True.
Twins (band+liq+mom): AREA 220, UDNG 272, URBN 216, DGNS 394, SOTS 650.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.213 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### IDX RANS (2026-12-02) - sealed 2026-12-02T10:28:47Z, cutoff 2026-12-03T01:45:00Z
Decision `SCAN-2026-12-02-F1_ARA-RANS` (PASS), bound to ledger record `08ee278adaa7`; set `cb5fd5fee1f8`.
Signal close 116 (reference 86.0); entry: the next session's closing auction, if traded and not locked at ARA.
Tag: 6 flags today vs trailing median 4.5 -> hot_day = True.
Twins (band+liq+mom+dd): KOCI 78, JATI 73, KBLV 89, KAQI 61, MNCN 89.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.183 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.359 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.311 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.000 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.213 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

## Latest resolutions

| Set | Window | Status | Candidate | Net | Twins mean | Diff | Cone (candidate / twins' rate) |
|---|---|---|---|---:|---:|---:|---|
| US-2026-11-23-G2_RET30-PARA | BASE5 | RESOLVED | TRADED | +10.09% | +5.80% | +4.29% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.80, BEATS_TWINS_5=1/0.60 |
| US-2026-12-01-G2_RET30-JEM | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.50 |
| US-2026-12-01-G2_RET30-TPST | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-LOOP | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-01-G2_RET30-BIAF | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-AMBR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-01-G2_RET30-TDIC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-01-G2_RET30-TRUG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-01-G2_RET30-HDRN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.25, UP10_1=0/0.25, BEATS_TWINS_1=0/0.50 |
| US-2026-12-01-G2_RET30-ELPW | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.25, BEATS_TWINS_1=0/0.50 |
| US-2026-12-01-G2_RET30-LICN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-INHD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-LGCL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-01-G2_RET30-BNAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-01-G2_RET30-YOUL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.25, UP10_1=1/0.50, BEATS_TWINS_1=1/0.50 |
| US-2026-12-01-G2_RET30-XCUR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-01-G2_RET30-SLXN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-GLAS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-01-G2_RET30-AIRI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-XHLD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.25, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-01-G2_RET30-SLGL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-01-G2_RET30-SRFM | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-PRFX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-01-G2_RET30-OMH | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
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

