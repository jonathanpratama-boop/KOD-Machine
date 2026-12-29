# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-29T23:06:26Z from `paper/speculations.jsonl`: 938 sets sealed, 2210 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 117 sets over 35 signal sessions (2026-10-29 .. 2026-12-29, 3.16 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 105 | 78 | 78 | 28 | -5.87% | -7.56% | -0.81% | -5.06% | -2.70 | 0.994 | 60 / next 120 | not eligible at the n>=60 look; continues |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.131 (register per-session sd) | 387 | 62 | 16 | 14 |

PATH20 windows resolved: 89; NEXT1: 112.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 105 | 0.152 | 0.013 | 0.183 | 0.1301 | 0.2500 | 0.1428 |
| FADE10_5 | 78 | 0.436 | 0.083 | 0.359 | 0.2518 | 0.2500 | 0.2502 |
| GAIN0_5 | 78 | 0.282 | 0.410 | 0.311 | 0.2033 | 0.2500 | 0.2221 |
| BEATS_TWINS_5 | 78 | 0.346 | 0.492 | 0.500 | 0.2500 | 0.2500 | 0.2465 |
| RUN30_20 | 89 | 0.225 | 0.056 | 0.500 | 0.2500 | 0.2500 | 0.1856 |
| DOUBLE_20 | 89 | 0.022 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.0786 |
| DOWN10_1 | 111 | 0.000 | 0.000 | 0.104 | 0.0518 | 0.2500 | 0.0450 |
| UP10_1 | 111 | 0.216 | 0.016 | 0.303 | 0.1786 | 0.2500 | 0.1760 |
| BEATS_TWINS_1 | 111 | 0.405 | 0.481 | 0.500 | 0.2500 | 0.2500 | 0.2452 |

## US: 762 sets over 40 signal sessions (2026-10-27 .. 2026-12-29, 19.05 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 566 | 566 | 566 | 34 | -8.52% | -13.37% | -3.07% | -5.45% | -1.39 | 0.913 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.162 (register per-session sd) | 595 | 96 | 24 | n/a |

PATH20 windows resolved: 341; NEXT1: 662.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 566 | 0.173 | 0.058 | 0.154 | 0.1435 | 0.2500 | 0.1482 |
| FADE10_5 | 566 | 0.544 | 0.309 | 0.403 | 0.2680 | 0.2500 | 0.2503 |
| GAIN0_5 | 566 | 0.284 | 0.342 | 0.425 | 0.2233 | 0.2500 | 0.2079 |
| BEATS_TWINS_5 | 566 | 0.366 | 0.496 | 0.500 | 0.2500 | 0.2500 | 0.2365 |
| RUN30_20 | 341 | 0.284 | 0.173 | 0.476 | 0.2474 | 0.2500 | 0.2123 |
| DOUBLE_20 | 341 | 0.082 | 0.039 | 0.464 | 0.2303 | 0.2500 | 0.0877 |
| DOWN10_1 | 662 | 0.323 | 0.071 | 0.314 | 0.2226 | 0.2500 | 0.2206 |
| UP10_1 | 662 | 0.201 | 0.060 | 0.225 | 0.1657 | 0.2500 | 0.1663 |
| BEATS_TWINS_1 | 644 | 0.429 | 0.501 | 0.500 | 0.2500 | 0.2500 | 0.2463 |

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

### US SEED (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-SEED` (PASS), bound to ledger record `d6788ab59575`; set `894bfd68424c`.
Signal close 1.06 (reference 0.41); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): QH 3.49, AWX 2.82, JUNS 4.11, ASRV 4.8, ATTT 3.41.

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

### US YDDL (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-YDDL` (PASS), bound to ledger record `363108011e97`; set `7bcae234d9b0`.
Signal close 1.33 (reference 0.8); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): MOGU 2.07, AIRI 3.1, AMBO 2.2166, SAGT 1.045, LUD 4.16.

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

### US RMSG (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-RMSG` (PASS), bound to ledger record `0978f4fa39b5`; set `88ca4bf10228`.
Signal close 0.1762 (reference 0.09); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): BRNX 0.6757, AMST 0.34925, USBC 0.3142, FCHL 0.7001, MYSE 0.6104.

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

### US FOFO (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-FOFO` (PASS), bound to ledger record `e766dd63ba94`; set `a5cc52742067`.
Signal close 0.1386 (reference 0.101); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): OGI 0.5335, CBUS 0.566, HAIN 0.079, CVRX 0.52, ELTX 0.8085.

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

### US WTF (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-WTF` (PASS), bound to ledger record `f926014ff409`; set `53b2db1daadf`.
Signal close 1.59 (reference 0.727); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): VIOT 1.04, ZYMX 2.37, CXAI 1.3, GAME 1.5, FIEE 2.2.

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

### US YRD (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-YRD` (PASS), bound to ledger record `7c3845812633`; set `09134246ca0e`.
Signal close 0.411 (reference 0.301); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): BAOS 0.144, HDRN 0.2141, AACG 0.4972, RMCF 0.6502, GTEC 0.376.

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

### US TAOP (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-TAOP` (PASS), bound to ledger record `8b9f334c09f0`; set `6fb64e681b3c`.
Signal close 0.2804 (reference 0.2); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): MTNB 0.9064, AGMH 0.5177, RNTX 0.5117, HIT 0.507, GOAI 0.606.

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

### US VAI (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-VAI` (PASS), bound to ledger record `ce3ca0bc19c5`; set `d2d33ba6134e`.
Signal close 3.76 (reference 2.75); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): JF 1.015, IH 1.32, INEO 2.87, LXEH 2.61, THH 2.79.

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

### US CSAI (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-CSAI` (PASS), bound to ledger record `ccbd0d752ee9`; set `a719bac6ec3d`.
Signal close 4.07 (reference 2.58); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): TUSK 3.3, EVO 1.705, GLBS 3.51, GGT 3.76, FEAM 3.95.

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

### US OWLS (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-OWLS` (PASS), bound to ledger record `627c57cb7c4e`; set `98ef5a694630`.
Signal close 0.597 (reference 0.4); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): BENF 0.6346, AUST 0.5026, ALZN 0.6226, NXL 0.565, BRNX 0.6757.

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

### US AUC (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-AUC` (PASS), bound to ledger record `d727ebddbabe`; set `a4b324b15476`.
Signal close 2.45 (reference 1.47); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): LND 2.67, FGC 3.75, STAK 1.14, JDZG 1.27, TTGT 1.68.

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

### US RFL (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-RFL` (PASS), bound to ledger record `36c0252ed71d`; set `344090e76933`.
Signal close 1.58 (reference 1.17); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): LXEH 2.61, MOGU 2.07, DAIO 3.08, FLX 2.225, INEO 2.87.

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

### US LNKS (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-LNKS` (PASS), bound to ledger record `500e890f2b25`; set `e0c6a6733f20`.
Signal close 1.02 (reference 0.62); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): CLRB 1.07, TORO 3.615, USIO 1.92, SYPR 1.31, CMCM 1.75.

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

### US FLD (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-FLD` (PASS), bound to ledger record `b67db56f5e5e`; set `75288e6c32f4`.
Signal close 14.95 (reference 11.22); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): BHV 12.6087, FJDI 10, SRL 5.55, LGL 6.9, CVU 5.18.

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

### US ENRD (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-ENRD` (PASS), bound to ledger record `9279ae3f2d2f`; set `f9c23eef9d08`.
Signal close 0.7999 (reference 0.42); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): MVST 0.2607, HAIN 0.079, SRXH 0.3539, NAK 0.28, NMRA 0.2021.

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

### US AHMA (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-AHMA` (PASS), bound to ledger record `bd0d57251b9f`; set `626e70252e81`.
Signal close 1 (reference 0.72); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): FLYX 0.98, BRLS 0.9395, RCON 0.9601, CRGO 0.681, LZMH 0.856.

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

### US MMA (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-MMA` (PASS), bound to ledger record `fa01a1c30688`; set `531fcc6e73ce`.
Signal close 0.3056 (reference 0.235); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): CRGO 0.681, MATH 0.9169, FLYX 0.98, GXAI 0.371, MREO 0.3002.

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

### US BXBL (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-BXBL` (PASS), bound to ledger record `0401d9c49c1b`; set `27b4e9eb683f`.
Signal close 0.7185 (reference 0.49); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): MEDS 0.5, GANX 0.7124, WNW 0.883, HAIN 0.079, SRFM 0.3651.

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

### US SUNE (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-SUNE` (PASS), bound to ledger record `a3ee617e76cc`; set `350ad177714b`.
Signal close 0.8876 (reference 0.67); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): MKDW 0.7399, MTVA 0.529, TWAV 0.834, FRGT 0.749, WXM 0.852.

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

### US NCT (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-NCT` (PASS), bound to ledger record `4d923c83c812`; set `53517ca26279`.
Signal close 11.41 (reference 8.42); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): GUER 8.95, AUDC 10.68, BOOM 9.3, MYPS 6.445, GF 10.12.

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

### US YAAS (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-YAAS` (PASS), bound to ledger record `ac4630451272`; set `7b20c7f26c80`.
Signal close 5.37 (reference 4.02); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): INGN 6.23, AP 7.14, AIFU 12.9, NCZ 12.88, MTLS 6.34.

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

### US AMBX (2026-12-29) - sealed 2026-12-29T23:00:09Z, cutoff 2026-12-30T13:30:00Z
Decision `SCAN-US-2026-12-29-G2_RET30-AMBX` (PASS), bound to ledger record `7176a7230322`; set `a8c86fd94ee4`.
Signal close 15.5 (reference 0.987); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 22.5 -> hot_day = False.
Twins (band+liq+mom+dd): THW 13.19, TZOO 6.95, BARK 9.36, ELC 18.23, RSVR 11.66.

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
| US-2026-12-18-G2_RET30-MOBX | BASE5 | RESOLVED | TRADED | -21.26% | +1.62% | -22.88% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-18-G2_RET30-ZDGE | BASE5 | RESOLVED | TRADED | -5.26% | +1.27% | -6.53% | RUN30_5=0/0.00, FADE10_5=0/0.20, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.60 |
| US-2026-12-18-G2_RET30-EUDA | BASE5 | RESOLVED | TRADED | -6.41% | -2.70% | -3.70% | RUN30_5=1/0.00, FADE10_5=0/0.20, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-18-G2_RET30-TVGN | BASE5 | RESOLVED | TRADED | -38.59% | +4.23% | -42.82% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-18-G2_RET30-CABO | BASE5 | UNRESOLVABLE (no bars for the name in the scoring pull) |  | n/a | n/a | n/a |  |
| US-2026-12-18-G2_RET30-PARA | BASE5 | RESOLVED | TRADED | -4.15% | +10.33% | -14.48% | RUN30_5=0/0.20, FADE10_5=0/0.40, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-18-G2_RET30-TRVG | BASE5 | RESOLVED | TRADED | +7.35% | +3.17% | +4.18% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.80, BEATS_TWINS_5=1/0.40 |
| US-2026-12-18-G2_RET30-ARAI | BASE5 | RESOLVED | TRADED | -5.95% | -12.35% | +6.40% | RUN30_5=0/0.00, FADE10_5=0/0.60, GAIN0_5=0/0.20, BEATS_TWINS_5=1/0.60 |
| US-2026-12-18-G2_RET30-NWCL | BASE5 | RESOLVED | TRADED | +1.20% | +6.12% | -4.91% | RUN30_5=0/0.25, FADE10_5=0/0.25, GAIN0_5=1/0.50, BEATS_TWINS_5=0/0.50 |
| US-2026-12-18-G2_RET30-YSS | BASE5 | RESOLVED | TRADED | -0.50% | +1.16% | -1.66% | RUN30_5=0/0.20, FADE10_5=0/0.20, GAIN0_5=0/0.40, BEATS_TWINS_5=1/0.40 |
| US-2026-12-18-G2_RET30-JLHL | BASE5 | RESOLVED | TRADED | -24.49% | -4.73% | -19.76% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-18-G2_RET30-AIFC | BASE5 | RESOLVED | TRADED | -32.19% | -12.08% | -20.11% | RUN30_5=0/0.00, FADE10_5=1/0.60, GAIN0_5=0/0.00, BEATS_TWINS_5=0/0.40 |
| US-2026-12-18-G2_RET30-HIT | BASE5 | UNRESOLVABLE (recorded signal close 0.2974 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-18-G2_RET30-BESS | BASE5 | RESOLVED | TRADED | -15.39% | -5.45% | -9.94% | RUN30_5=0/0.00, FADE10_5=1/0.40, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.60 |
| US-2026-12-18-G2_RET30-CVRX | BASE5 | RESOLVED | TRADED | -11.63% | -10.82% | -0.80% | RUN30_5=0/0.00, FADE10_5=1/0.67, GAIN0_5=0/0.33, BEATS_TWINS_5=1/0.33 |
| US-2026-12-18-G2_RET30-FXHO | BASE5 | RESOLVED | TRADED | -53.56% | -4.98% | -48.58% | RUN30_5=0/0.20, FADE10_5=1/0.20, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-18-G2_RET30-PODC | BASE5 | RESOLVED | TRADED | -3.33% | -7.30% | +3.97% | RUN30_5=0/0.20, FADE10_5=0/0.20, GAIN0_5=0/0.00, BEATS_TWINS_5=1/0.60 |
| US-2026-12-18-G2_RET30-CITR | BASE5 | RESOLVED | TRADED | -21.58% | -5.94% | -15.64% | RUN30_5=0/0.00, FADE10_5=1/0.60, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-12-18-G2_RET30-BGDE | BASE5 | RESOLVED | TRADED | -23.79% | -4.30% | -19.50% | RUN30_5=0/0.00, FADE10_5=1/0.50, GAIN0_5=0/0.25, BEATS_TWINS_5=0/0.50 |
| US-2026-12-18-G2_RET30-PASW | BASE5 | RESOLVED | TRADED | +3.95% | -2.71% | +6.67% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.20, BEATS_TWINS_5=1/0.40 |
| US-2026-12-28-G2_RET30-BDAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1 |
| US-2026-12-28-G2_RET30-SPPL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.40, BEATS_TWINS_1=0/0.60 |
| US-2026-12-28-G2_RET30-MRNO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-28-G2_RET30-CTW | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-28-G2_RET30-TMDE | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1 |
| US-2026-12-28-G2_RET30-COOT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-28-G2_RET30-RFL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1 |
| US-2026-12-28-G2_RET30-SXTC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-28-G2_RET30-UCAR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-28-G2_RET30-BODI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-28-G2_RET30-MWG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.20, BEATS_TWINS_1=1/0.40 |
| US-2026-12-28-G2_RET30-GVAI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-28-G2_RET30-FFR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-28-G2_RET30-XRX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-28-G2_RET30-SNWV | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=1/0.40 |
| US-2026-12-28-G2_RET30-ENRD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1 |
| US-2026-12-28-G2_RET30-RPGL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-28-G2_RET30-SCAG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-28-G2_RET30-FLX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.50, UP10_1=0/0.00, BEATS_TWINS_1=1/0.50 |
| US-2026-12-28-G2_RET30-NIVF | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |

