# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-22T10:28:15Z from `paper/speculations.jsonl`: 819 sets sealed, 1881 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 111 sets over 32 signal sessions (2026-10-29 .. 2026-12-22, 3.26 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 105 | 78 | 78 | 28 | -5.87% | -7.56% | -0.81% | -5.06% | -2.70 | 0.994 | 60 / next 120 | not eligible at the n>=60 look; continues |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.131 (register per-session sd) | 387 | 62 | 16 | 13 |

PATH20 windows resolved: 77; NEXT1: 105.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 105 | 0.152 | 0.013 | 0.183 | 0.1301 | 0.2500 | 0.1428 |
| FADE10_5 | 78 | 0.436 | 0.083 | 0.359 | 0.2518 | 0.2500 | 0.2502 |
| GAIN0_5 | 78 | 0.282 | 0.410 | 0.311 | 0.2033 | 0.2500 | 0.2221 |
| BEATS_TWINS_5 | 78 | 0.346 | 0.492 | 0.500 | 0.2500 | 0.2500 | 0.2465 |
| RUN30_20 | 77 | 0.195 | 0.060 | 0.500 | 0.2500 | 0.2500 | 0.1694 |
| DOUBLE_20 | 77 | 0.026 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.0907 |
| DOWN10_1 | 104 | 0.000 | 0.000 | 0.111 | 0.0553 | 0.2500 | 0.0481 |
| UP10_1 | 104 | 0.192 | 0.015 | 0.310 | 0.1648 | 0.2500 | 0.1621 |
| BEATS_TWINS_1 | 104 | 0.385 | 0.481 | 0.500 | 0.2500 | 0.2500 | 0.2410 |

## US: 657 sets over 35 signal sessions (2026-10-27 .. 2026-12-21, 18.77 sets per scan)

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

### US MYND (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-MYND` (PASS), bound to ledger record `cf2db2553aa2`; set `595d42ab1f96`.
Signal close 1.27 (reference 0.77); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SCWO 1.58, CNF 1.56, IPW 1.05, EEIQ 2.99, DUKR 1.61.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CSBR (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-CSBR` (PASS), bound to ledger record `3464a1d466ff`; set `5911cf95e3e7`.
Signal close 13.1 (reference 6.75); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): NCEW 19.71, UG 9.17, HBNB 5.03, AERT 8.52, AEMD 5.95.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US DOGZ (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-DOGZ` (PASS), bound to ledger record `afbbb5251afd`; set `97c0715c0ee8`.
Signal close 0.9565 (reference 0.453); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom): AACG 0.6068, BYSI 0.4452, RDHL 0.3265, BIOT 0.1781, UCL 0.3074.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ATPC (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-ATPC` (PASS), bound to ledger record `fe1306469122`; set `2423de0fb806`.
Signal close 1.72 (reference 1.21); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): MWC 1.68, HUIZ 2.36, BMMX 2.68, MCHX 1.21, LIMN 4.33.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US VRAX (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-VRAX` (PASS), bound to ledger record `ef9f34180c81`; set `3f1caf0f49ed`.
Signal close 0.55 (reference 0.339); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): CYN 0.2628, UXIN 0.8275, YRD 0.31, BNGO 0.9301, AZTR 0.66.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CSAI (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-CSAI` (PASS), bound to ledger record `8b451b8035e8`; set `29e7e527bbed`.
Signal close 1.49 (reference 0.999); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): PRFX 1.12, MTNB 1.24, ANPA 1.25, CXAI 1.42, WCT 3.6.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US DGNX (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-DGNX` (PASS), bound to ledger record `ce068168aac5`; set `1075ace75764`.
Signal close 9.53 (reference 5.7); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): RGS 19.46, MTLS 6.24, XRPN 7.22, NSLR 5.1, BAFN 5.26.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US KITT (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-KITT` (PASS), bound to ledger record `f6dcb3f916f2`; set `e283393bb316`.
Signal close 1 (reference 0.712); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SDA 0.2925, DXST 0.651, KPRX 0.7804, AIFF 0.9453, UXIN 0.8275.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US EUDA (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-EUDA` (PASS), bound to ledger record `5f49d3485456`; set `48c7406652da`.
Signal close 5.735 (reference 3.91); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): FMND 6.7, GDEV 6.28, SOGP 7.61, FEDU 8.65, DXR 7.1.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JAGX (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-JAGX` (PASS), bound to ledger record `28fd85c761ed`; set `3698b94ae3a0`.
Signal close 7.07 (reference 5.36); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SUJA 8.17, SVRN 14, ANIK 14.58, WW 8.78, SBMT 5.48.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US AMOD (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-AMOD` (PASS), bound to ledger record `4f3ba6d05d6d`; set `caa3f3189ae6`.
Signal close 0.0899 (reference 0.058); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): JEM 0.45, URG 0.3641, OPTU 0.4451, GPRO 0.4832, CABA 0.3804.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US OXBR (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-OXBR` (PASS), bound to ledger record `1d3a8b76565f`; set `b9bea4292b2a`.
Signal close 0.5535 (reference 0.403); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): AGIG 0.6162, CLRB 0.4742, TOON 0.4044, EDUC 0.789, RKDA 0.1537.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CURX (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-CURX` (PASS), bound to ledger record `2e4e8812d007`; set `f29df746932e`.
Signal close 5.15 (reference 3.82); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): REED 5.05, DFSC 6.155, ACFN 15.75, VHC 9.41, IMC 10.5.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MODD (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-MODD` (PASS), bound to ledger record `ef488944a55f`; set `c9700612f429`.
Signal close 1.12 (reference 0.73); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): PMAX 1.1, LVO 2.18, XGPU 1.27, CGTL 1.95, ASTC 3.35.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CARS (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-CARS` (PASS), bound to ledger record `975200371849`; set `bc551fa3f6e1`.
Signal close 16.93 (reference 12.83); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): AVNW 19.255, AEYE 13.55, BIOA 6.73, PFLT 6.53, LYNX 17.49.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US LXEH (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-LXEH` (PASS), bound to ledger record `23f78e48dbf5`; set `795ddf6d6f3d`.
Signal close 1.81 (reference 1.205); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): ANNA 2.83, AMBO 2.2749, TXMD 1.9, LBGJ 2.97, CAAS 4.43.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JOB (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-JOB` (PASS), bound to ledger record `6a639dcdaecc`; set `5ff7088cdb83`.
Signal close 7.28 (reference 5.44); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): AEMD 5.95, HBNB 5.03, CCG 13.5, CCEL 5.09, UG 9.17.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MEGL (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-MEGL` (PASS), bound to ledger record `160745e2dad2`; set `8f9a46823034`.
Signal close 15.97 (reference 12.0); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): BBGI 7.24, HPAI 5.34, GUNN 6.34, SFWL 5.7, VMAR 5.39.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US WTF (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-WTF` (PASS), bound to ledger record `5bd82fd6f5ac`; set `e27a4e73338b`.
Signal close 0.5599 (reference 0.414); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): TCRX 0.1043, ENSC 0.351, AHMA 0.6308, SMTK 0.98, SACH 0.5229.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US DPU (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-DPU` (PASS), bound to ledger record `f7fc57d62c94`; set `c5af74c0d9ce`.
Signal close 29.01 (reference 18.999); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom): INTG 25.1, SFBC 43.18, KELYB 22.67, DIT 54.99, HFBL 20.42.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US BUUU (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-BUUU` (PASS), bound to ledger record `6a6894de8e3b`; set `b714f1ffe454`.
Signal close 3.43 (reference 2.59); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): HRZN 3.12, BIAF 1.61, HGLB 4.15, TNXP 2.56, NTWK 4.01.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US POWB (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-POWB` (PASS), bound to ledger record `003730019fbe`; set `7ff597ecf686`.
Signal close 1.875 (reference 1.44); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): TORO 3.28, BOF 1.78, ILAG 1.52, HUDI 3.5527, MDCX 1.22.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SANA (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-SANA` (PASS), bound to ledger record `a1be85dd65e9`; set `3b23cdd562f1`.
Signal close 2.98 (reference 2.26); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): CERS 2.59, PNNT 3.03, FINV 3.04, SMRT 1.61, MNKD 4.27.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US XRX (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-XRX` (PASS), bound to ledger record `54ce112aec5c`; set `2daab32e1c8b`.
Signal close 1.07 (reference 0.75); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): CABO 3.15, AREC 1.3, PCT 1.91, SLDP 1.52, BRUN 4.56.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US INVZ (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-INVZ` (PASS), bound to ledger record `821439348f6f`; set `54b41835cdbf`.
Signal close 2.59 (reference 1.915); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): BWEN 2.26, AZUL 4.05, BESS 2.62, OWLT 3.61, RGC 4.65.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GRSD (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-GRSD` (PASS), bound to ledger record `4e3605a36ab5`; set `7d21353ab722`.
Signal close 0.4752 (reference 0.357); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): ZBAO 0.106, AIRS 0.8899, SDEV 0.6275, EVTL 0.3074, CNTY 0.513.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GOVX (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-GOVX` (PASS), bound to ledger record `cbe90d0e4b42`; set `ad914b488ba2`.
Signal close 2.85 (reference 2.1); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): PALI 1.03, GRML 3.79, KLC 1.19, SCYX 3.01, GMTL 3.86.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US KAPA (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-KAPA` (PASS), bound to ledger record `67a06ca4862d`; set `e5d9e13f34f2`.
Signal close 1.6003 (reference 0.179); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): ANNA 2.83, XBIT 2.15, MB 4.79, IH 1.3, INTJ 2.92.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US PWCM (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-PWCM` (PASS), bound to ledger record `3c128652c6a7`; set `5bedfff43b54`.
Signal close 2.33 (reference 0.32); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): UZX 2.95, AWX 2.84, WVVI 2.04, IH 1.3, GURE 3.2999.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US OLB (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-OLB` (PASS), bound to ledger record `9a04235087d3`; set `4b0f5076b65d`.
Signal close 2.72 (reference 0.1171); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): MB 4.79, CVKD 2.12, MTR 2.485, FEBO 1.14, OMSE 4.68.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CDT (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-CDT` (PASS), bound to ledger record `6711ba4cf3d9`; set `02d0999c3e38`.
Signal close 1.35 (reference 0.019); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): BBCI 3.73, UPB 1.8, QMLS 2.28, SCYX 3.01, BWEN 2.26.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US QNME (2026-12-21) - sealed 2026-12-21T23:00:48Z, cutoff 2026-12-22T13:30:00Z
Decision `SCAN-US-2026-12-21-G2_RET30-QNME` (PASS), bound to ledger record `2fb3f4f0a21b`; set `9f8610e2c590`.
Signal close 2.91 (reference 0.057); entry: the next session's opening print.
Tag: 32 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): NGEN 2.22, AZR 4.955, LUNG 3.23, TREO 3.64, ATER 3.39.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.243 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.074 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.326 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.209 | NEXT1 |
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
| US-2026-12-11-G2_RET30-PASW | BASE5 | RESOLVED | TRADED | -6.12% | -16.84% | +10.72% | RUN30_5=0/0.00, FADE10_5=0/0.50, GAIN0_5=0/0.25, BEATS_TWINS_5=1/0.50 |
| US-2026-12-11-G2_RET30-PMEC | BASE5 | RESOLVED | TRADED | -17.23% | -14.45% | -2.77% | RUN30_5=0/0.00, FADE10_5=1/0.40, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.60 |
| US-2026-12-11-G2_RET30-RMSG | BASE5 | RESOLVED | TRADED | -44.10% | -8.63% | -35.47% | RUN30_5=0/0.20, FADE10_5=1/0.40, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.60 |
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

