# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-31T23:06:02Z from `paper/speculations.jsonl`: 979 sets sealed, 2377 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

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

## US: 796 sets over 42 signal sessions (2026-10-27 .. 2026-12-31, 18.95 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 614 | 614 | 613 | 36 | -7.86% | -13.04% | -3.04% | -4.86% | -1.32 | 0.902 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.159 (register per-session sd) | 566 | 91 | 23 | n/a |

PATH20 windows resolved: 394; NEXT1: 692.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 614 | 0.176 | 0.056 | 0.154 | 0.1454 | 0.2500 | 0.1496 |
| FADE10_5 | 614 | 0.541 | 0.303 | 0.403 | 0.2673 | 0.2500 | 0.2505 |
| GAIN0_5 | 614 | 0.292 | 0.344 | 0.425 | 0.2244 | 0.2500 | 0.2106 |
| BEATS_TWINS_5 | 613 | 0.370 | 0.498 | 0.500 | 0.2500 | 0.2500 | 0.2374 |
| RUN30_20 | 394 | 0.266 | 0.172 | 0.436 | 0.2314 | 0.2500 | 0.2031 |
| DOUBLE_20 | 394 | 0.079 | 0.038 | 0.405 | 0.2067 | 0.2500 | 0.0832 |
| DOWN10_1 | 692 | 0.327 | 0.074 | 0.314 | 0.2236 | 0.2500 | 0.2217 |
| UP10_1 | 692 | 0.198 | 0.059 | 0.224 | 0.1637 | 0.2500 | 0.1643 |
| BEATS_TWINS_1 | 674 | 0.427 | 0.503 | 0.500 | 0.2500 | 0.2500 | 0.2461 |

## CRYPTO: 63 sets over 38 signal sessions (2026-10-27 .. 2026-12-30, 1.05 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 54 | 54 | 54 | 33 | -8.43% | -21.72% | -4.40% | -4.04% | -0.49 | 0.688 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.554 (register per-session sd) | 6902 | 1105 | 277 | 6 |

PATH20 windows resolved: 46; NEXT1: 58.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 54 | 0.111 | 0.019 | 0.185 | 0.1042 | 0.2500 | 0.1758 |
| FADE10_5 | 54 | 0.685 | 0.263 | 0.511 | 0.2460 | 0.2500 | 0.2532 |
| GAIN0_5 | 54 | 0.222 | 0.311 | 0.314 | 0.1813 | 0.2500 | 0.2216 |
| BEATS_TWINS_5 | 54 | 0.241 | 0.504 | 0.500 | 0.2500 | 0.2500 | 0.2089 |
| RUN30_20 | 46 | 0.130 | 0.078 | 0.500 | 0.2500 | 0.2500 | 0.1851 |
| DOUBLE_20 | 46 | 0.022 | 0.022 | 0.500 | 0.2500 | 0.2500 | 0.1306 |
| DOWN10_1 | 58 | 0.466 | 0.045 | 0.530 | 0.2583 | 0.2500 | 0.2542 |
| UP10_1 | 58 | 0.190 | 0.031 | 0.323 | 0.1791 | 0.2500 | 0.1778 |
| BEATS_TWINS_1 | 58 | 0.362 | 0.497 | 0.500 | 0.2500 | 0.2500 | 0.2385 |

## Latest sealed sets (postcards from the future)

### US CPOP (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-CPOP` (PASS), bound to ledger record `4efb9701ceb4`; set `e638f8353e9c`.
Signal close 3.27 (reference 1.72); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): CAAS 4.22, AWX 2.865, FTEK 1.49, XCUR 2.13, MWG 2.98.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NAMI (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-NAMI` (PASS), bound to ledger record `e646287a4cad`; set `9a7ce8b938f1`.
Signal close 0.7972 (reference 0.464); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): NXL 0.5904, IVDA 0.1754, BRFH 0.5494, IPDN 0.5641, MRKR 0.8413.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US COPR (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-COPR` (PASS), bound to ledger record `77ffe23604c0`; set `d28ca63a5d02`.
Signal close 1.55 (reference 0.61); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): CGTL 1.77, HKPD 1.4, PWCM 2.1, FCDH 2.2577, IVF 1.71.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US YMT (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-YMT` (PASS), bound to ledger record `a519fa8d296a`; set `6f14bca7206a`.
Signal close 1.02 (reference 0.73); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): YHC 1.13, FBGL 1.22, SCOR 2.8, OPHI 3.32, MTEX 2.08.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US APVO (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-APVO` (PASS), bound to ledger record `9f976720d66b`; set `9639cb52d267`.
Signal close 2.53 (reference 1.395); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): CHOW 1.9, VIVS 3.97, KALA 1.41, CREX 1.48, EPOW 2.91.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US VIVK (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-VIVK` (PASS), bound to ledger record `7db713cb14ae`; set `0b0f319ad409`.
Signal close 1.03 (reference 0.559); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): ENGY 1.08, ACON 1.29, ZNB 1.04, LNZA 1.75, ITP 2.01.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CDTG (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-CDTG` (PASS), bound to ledger record `36ec5fca98ec`; set `f96ef50ca923`.
Signal close 0.93 (reference 0.657); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): DLPN 0.87, GBR 0.5412, MNY 0.53, HGBL 0.9966, PLUR 1.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US WNW (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-WNW` (PASS), bound to ledger record `d0638e09ea9d`; set `617a6300847e`.
Signal close 5.25 (reference 0.608); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): KMDA 8.96, LFCR 6.52, GAIN 13.78, KXIN 6, EFR 10.1.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US POAS (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-POAS` (PASS), bound to ledger record `8d13608e9edc`; set `0d5e8cdee69e`.
Signal close 1.38 (reference 1.03); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): VUZI 1.14, ACET 1.67, MWYN 1.16, YHGJ 1.99, APUS 2.12.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US WTF (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-WTF` (PASS), bound to ledger record `560eaf03ab87`; set `1380e75d0961`.
Signal close 3.1 (reference 2.21); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): CRWS 2.32, XCUR 2.13, FTEK 1.49, CVV 4.45, YI 2.94.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US TONX (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-TONX` (PASS), bound to ledger record `48bb25601f4d`; set `2c956f4ad02f`.
Signal close 1.92 (reference 1.36); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): VEEA 2.11, DPRO 2.19, NAGE 1.835, OKUR 2.25, AUNA 3.45.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JEM (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-JEM` (PASS), bound to ledger record `2ae1b7c163be`; set `a0d101226646`.
Signal close 5.83 (reference 3.36); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): CGEM 7.06, NGNE 17.87, CAL 9.07, SPT 8.86, QVCG 7.72.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US WFF (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-WFF` (PASS), bound to ledger record `9b6997e38c0b`; set `147e09002215`.
Signal close 0.6 (reference 0.438); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): CODX 0.5799, WWR 0.298, CDT 0.3123, AMIX 0.6195, CIRC 0.2331.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US LXEH (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-LXEH` (PASS), bound to ledger record `5189be72d561`; set `75f737078e81`.
Signal close 1.27 (reference 0.937); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): ITOC 1.33, NIKI 1.18, MENS 1.51, UPC 1.26, ATHE 1.48.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SSII (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-SSII` (PASS), bound to ledger record `21ca18f1c492`; set `4c495e1bd6f7`.
Signal close 1.8 (reference 1.32); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): REVB 3.51, JWEL 1.55, ALPS 1.22, PASW 1.02, ZYN 1.89.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US HAO (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-HAO` (PASS), bound to ledger record `61aac4f12113`; set `18a29c1b500f`.
Signal close 1.67 (reference 1.2); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): KYNB 1.82, LHSW 1.36, ATOS 1.58, ENGY 1.08, GGR 1.73.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MRT (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-MRT` (PASS), bound to ledger record `cbec0ba9ace6`; set `a2250f213a99`.
Signal close 2.05 (reference 1.54); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): SER 1.78, CUPR 1.88, PRFX 1.83, MWG 2.98, FTEK 1.49.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ZTG (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-ZTG` (PASS), bound to ledger record `ef011e18d859`; set `b2f43738a3aa`.
Signal close 3.3 (reference 0.347); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): YTRA 1.13, FEBO 1.4, MGLD 1.99, BRLS 1.1, INEO 2.89.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US WHLR (2026-12-31) - sealed 2026-12-31T23:01:13Z, cutoff 2027-01-01T13:30:00Z
Decision `SCAN-US-2026-12-31-G2_RET30-WHLR` (PASS), bound to ledger record `3596a8709fae`; set `fdd929dd83bf`.
Signal close 1.11 (reference 0.272); entry: the next session's opening print.
Tag: 19 flags today vs trailing median 21.0 -> hot_day = False.
Twins (band+liq+mom+dd): NVA 2.96, NKLR 1.82, LFMD 1.92, FRMM 3.2, NXDT 3.7.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.267 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.078 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.327 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.199 | NEXT1 |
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
| US-2026-12-02-G2_RET30-GOVX | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.00, DOUBLE_20=1/0.00 |
| US-2026-12-02-G2_RET30-MPU | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| US-2026-12-02-G2_RET30-GNS | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| US-2026-12-02-G2_RET30-AGXI | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=1/0.00, DOUBLE_20=1/0.00 |
| US-2026-12-21-G2_RET30-MEGL | BASE5 | RESOLVED | TRADED | -13.09% | -7.07% | -6.02% | RUN30_5=0/0.00, FADE10_5=1/0.40, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.60 |
| US-2026-12-21-G2_RET30-DPU | BASE5 | RESOLVED | TRADED | -36.94% | -0.77% | -36.17% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-22-G2_RET30-CPHI | BASE5 | UNRESOLVABLE (recorded signal close 0.7245 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-22-G2_RET30-NAMI | BASE5 | RESOLVED | TRADED | -18.57% | -8.95% | -9.62% | RUN30_5=0/0.00, FADE10_5=1/0.75, GAIN0_5=0/0.25, BEATS_TWINS_5=0/0.50 |
| US-2026-12-22-G2_RET30-VBIO | BASE5 | RESOLVED | TRADED | -28.81% | -12.24% | -16.57% | RUN30_5=0/0.00, FADE10_5=1/0.60, GAIN0_5=0/0.00, BEATS_TWINS_5=0/0.40 |
| US-2026-12-22-G2_RET30-JUNS | BASE5 | RESOLVED | TRADED | +13.35% | -6.56% | +19.91% | RUN30_5=1/0.00, FADE10_5=0/0.25, GAIN0_5=1/0.75, BEATS_TWINS_5=1/0.50 |
| US-2026-12-22-G2_RET30-FLD | BASE5 | RESOLVED | TRADED | +116.17% | +3.68% | +112.48% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.67, BEATS_TWINS_5=1/0.33 |
| US-2026-12-22-G2_RET30-AIMD | BASE5 | RESOLVED | TRADED | -21.84% | -3.69% | -18.15% | RUN30_5=0/0.00, FADE10_5=1/0.40, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-22-G2_RET30-HAIN | BASE5 | UNRESOLVABLE (recorded signal close 0.1143 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-22-G2_RET30-CELU | BASE5 | RESOLVED | TRADED | +18.40% | n/a | n/a | RUN30_5=0, FADE10_5=0, GAIN0_5=1, BEATS_TWINS_5=? |
| US-2026-12-22-G2_RET30-NCI | BASE5 | RESOLVED | TRADED | -53.76% | -29.17% | -24.59% | RUN30_5=0/0.20, FADE10_5=1/1.00, GAIN0_5=0/0.00, BEATS_TWINS_5=0/0.60 |
| US-2026-12-22-G2_RET30-FRGT | BASE5 | RESOLVED | TRADED | -32.84% | +2.21% | -35.05% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.60 |
| US-2026-12-22-G2_RET30-DFSC | BASE5 | RESOLVED | TRADED | +71.43% | +5.65% | +65.78% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.60, BEATS_TWINS_5=1/0.40 |
| US-2026-12-22-G2_RET30-SIF | BASE5 | RESOLVED | TRADED | -0.29% | +2.91% | -3.20% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/1.00, BEATS_TWINS_5=0/0.60 |
| US-2026-12-22-G2_RET30-SOC | BASE5 | RESOLVED | TRADED | -5.45% | -14.37% | +8.93% | RUN30_5=0/0.00, FADE10_5=0/0.67, GAIN0_5=0/0.00, BEATS_TWINS_5=1/0.67 |
| US-2026-12-22-G2_RET30-DAVA | BASE5 | RESOLVED | TRADED | +11.30% | -1.02% | +12.32% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.40, BEATS_TWINS_5=1/0.40 |
| US-2026-12-22-G2_RET30-KLXE | BASE5 | RESOLVED | TRADED | -7.13% | -2.93% | -4.20% | RUN30_5=0/0.00, FADE10_5=0/0.20, GAIN0_5=0/0.20, BEATS_TWINS_5=0/0.60 |
| US-2026-12-22-G2_RET30-SNES | BASE5 | RESOLVED | TRADED | -6.02% | +0.80% | -6.82% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.50, BEATS_TWINS_5=0/0.50 |
| US-2026-12-22-G2_RET30-UAMY | BASE5 | RESOLVED | TRADED | -6.57% | -4.94% | -1.63% | RUN30_5=0/0.00, FADE10_5=0/0.20, GAIN0_5=0/0.20, BEATS_TWINS_5=1/0.40 |
| US-2026-12-22-G2_RET30-AATD | BASE5 | RESOLVED | TRADED | +3.86% | +0.04% | +3.83% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.40, BEATS_TWINS_5=1/0.40 |
| US-2026-12-22-G2_RET30-ZBAO | BASE5 | RESOLVED | TRADED | -21.74% | +4.30% | -26.05% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.75, BEATS_TWINS_5=0/0.50 |
| US-2026-12-30-G2_RET30-DFLI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-30-G2_RET30-CYCU | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-30-G2_RET30-SGLY | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-30-G2_RET30-NWGL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.40, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-30-G2_RET30-INTZ | NEXT1 | UNRESOLVABLE (recorded signal close 0.2585 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-30-G2_RET30-FLL | NEXT1 | UNRESOLVABLE (recorded signal close 0.3959 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-30-G2_RET30-JLHL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-30-G2_RET30-OLOX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.33, UP10_1=0/0.00, BEATS_TWINS_1=0 |
| US-2026-12-30-G2_RET30-WTF | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-30-G2_RET30-HSCS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-30-G2_RET30-PLUT | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1 |
| US-2026-12-30-G2_RET30-MWG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-30-G2_RET30-SMX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-30-G2_RET30-TVRD | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-30-G2_RET30-DWTX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.25, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |

