# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-06T00:27:53Z from `paper/speculations.jsonl`: 649 sets sealed, 1195 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

Windows: **BASE5**: the frozen plan: the validated harness plan, prospectively, beside twins; **PATH20**: the 20-session price path of the candidate and its twins; no plan; **NEXT1**: the next session's close of the candidate and its twins; no plan.

## IDX: 101 sets over 26 signal sessions (2026-10-29 .. 2026-12-03, 3.74 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 84 | 60 | 60 | 21 | -4.73% | -6.66% | +0.08% | -4.81% | -2.37 | 0.986 | 60 / next 120 | not eligible at the n>=60 look; continues |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.138 (register per-session sd) | 431 | 69 | 18 | 17 |

PATH20 windows resolved: 26; NEXT1: 99.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 84 | 0.179 | 0.014 | 0.183 | 0.1467 | 0.2500 | 0.1636 |
| FADE10_5 | 60 | 0.400 | 0.065 | 0.359 | 0.2417 | 0.2500 | 0.2445 |
| GAIN0_5 | 60 | 0.283 | 0.487 | 0.311 | 0.2038 | 0.2500 | 0.2276 |
| BEATS_TWINS_5 | 60 | 0.333 | 0.493 | 0.500 | 0.2500 | 0.2500 | 0.2474 |
| RUN30_20 | 26 | 0.231 | 0.046 | 0.500 | 0.2500 | 0.2500 | 0.2090 |
| DOUBLE_20 | 26 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.1923 |
| DOWN10_1 | 98 | 0.000 | 0.000 | 0.117 | 0.0587 | 0.2500 | 0.0510 |
| UP10_1 | 98 | 0.194 | 0.016 | 0.318 | 0.1664 | 0.2500 | 0.1634 |
| BEATS_TWINS_1 | 98 | 0.398 | 0.484 | 0.500 | 0.2500 | 0.2500 | 0.2440 |

## US: 510 sets over 28 signal sessions (2026-10-27 .. 2026-12-04, 18.21 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 307 | 307 | 307 | 22 | -4.17% | -10.37% | -2.85% | -1.32% | -0.23 | 0.591 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.185 (register per-session sd) | 771 | 124 | 31 | n/a |

PATH20 windows resolved: 69; NEXT1: 434.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 307 | 0.169 | 0.058 | 0.154 | 0.1409 | 0.2500 | 0.1497 |
| FADE10_5 | 307 | 0.502 | 0.303 | 0.403 | 0.2597 | 0.2500 | 0.2537 |
| GAIN0_5 | 307 | 0.316 | 0.365 | 0.425 | 0.2280 | 0.2500 | 0.2237 |
| BEATS_TWINS_5 | 307 | 0.391 | 0.493 | 0.500 | 0.2500 | 0.2500 | 0.2460 |
| RUN30_20 | 69 | 0.145 | 0.139 | 0.500 | 0.2500 | 0.2500 | 0.1619 |
| DOUBLE_20 | 69 | 0.029 | 0.024 | 0.500 | 0.2500 | 0.2500 | 0.0871 |
| DOWN10_1 | 434 | 0.302 | 0.068 | 0.311 | 0.2160 | 0.2500 | 0.2132 |
| UP10_1 | 434 | 0.221 | 0.061 | 0.233 | 0.1798 | 0.2500 | 0.1810 |
| BEATS_TWINS_1 | 424 | 0.436 | 0.499 | 0.500 | 0.2500 | 0.2500 | 0.2479 |

## CRYPTO: 38 sets over 24 signal sessions (2026-10-27 .. 2026-12-05, 0.95 sets per scan)

| Plan | Resolved | Traded | Paired | Sessions | Mean net | Median net | Twins net | Diff | t | p | Look | Verdict |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|---|
| BASE5 | 28 | 28 | 28 | 19 | -28.17% | -31.72% | -6.76% | -21.41% | -4.41 | 1.000 | - / next 60 | accumulating (no look reached) |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.187 (register per-session sd) | 783 | 126 | 32 | 34 |

PATH20 windows resolved: 15; NEXT1: 32.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 28 | 0.036 | 0.014 | 0.185 | 0.0566 | 0.2500 | 0.1791 |
| FADE10_5 | 28 | 0.821 | 0.321 | 0.511 | 0.2430 | 0.2500 | 0.2124 |
| GAIN0_5 | 28 | 0.143 | 0.200 | 0.314 | 0.1517 | 0.2500 | 0.2114 |
| BEATS_TWINS_5 | 28 | 0.179 | 0.479 | 0.500 | 0.2500 | 0.2500 | 0.1919 |
| RUN30_20 | 15 | 0.067 | 0.067 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOUBLE_20 | 15 | 0.000 | 0.000 | 0.500 | 0.2500 | 0.2500 | 0.2500 |
| DOWN10_1 | 32 | 0.625 | 0.075 | 0.525 | 0.2415 | 0.2500 | 0.2391 |
| UP10_1 | 32 | 0.188 | 0.031 | 0.426 | 0.1957 | 0.2500 | 0.1930 |
| BEATS_TWINS_1 | 32 | 0.344 | 0.487 | 0.500 | 0.2500 | 0.2500 | 0.2348 |

## Latest sealed sets (postcards from the future)

### US EVRL (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-EVRL` (PASS), bound to ledger record `3a0269d998a9`; set `17332c555e4f`.
Signal close 1.24 (reference 0.459); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): NTHI 1.99, CCIF 1.38, CABO 2.15, GDHG 3.56, TTGT 1.69.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US EHGO (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-EHGO` (PASS), bound to ledger record `7464038570b5`; set `6e98616b850d`.
Signal close 3.45 (reference 1.95); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): CHOW 3.56, YJ 1.21, TDIC 1.97, VSA 1.73, WCT 2.9.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US DPU (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-DPU` (PASS), bound to ledger record `2fcf122b3a0c`; set `cc61514ef7b2`.
Signal close 1.22 (reference 0.818); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): STG 1.33, KYNB 2.33, NDRA 3.8, BKYI 2.1, CAPS 1.28.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US POLA (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-POLA` (PASS), bound to ledger record `350d0ebd910c`; set `0d7d9cd683d5`.
Signal close 0.3707 (reference 0.2); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): MTEK 0.282, RKDA 0.1714, SVRE 0.9121, MRM 0.3336, BRFH 0.7499.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GSIW (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-GSIW` (PASS), bound to ledger record `8f7ee9cf005f`; set `260fc3483983`.
Signal close 14.43 (reference 9.3); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): LBTYB 12.37, CRT 13.37, TVGN 9, JXG 14.98, ONMD 6.625.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US JAGX (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-JAGX` (PASS), bound to ledger record `893cdb326c7d`; set `52e8eb807bce`.
Signal close 8.48 (reference 5.25); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): FC 12.11, AGCC 10.77, TG 5.62, BRCC 7.66, AMTD 10.87.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GOVX (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-GOVX` (PASS), bound to ledger record `6cee66e8d428`; set `a9dc86c64e1c`.
Signal close 8.31 (reference 5.41); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): AUC 6.9, BNTC 9.09, RFIL 7.51, SKIN 13.9, INTT 12.61.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ELPW (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-ELPW` (PASS), bound to ledger record `a8c02d2024e3`; set `6a3e05a32a1a`.
Signal close 1.06 (reference 0.777); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): EUDA 2.93, GEOS 2.58, IDN 1.7, TSQ 1.14, ZONE 2.57.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NCI (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-NCI` (PASS), bound to ledger record `7548d921e9e1`; set `bcabc17b93a1`.
Signal close 4.13 (reference 3.16); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): OFAL 2.21, SGLY 4.08, PODC 1.72, LGCL 1.18, CHR 1.16.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FGL (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-FGL` (PASS), bound to ledger record `d734864e3060`; set `189850ff7841`.
Signal close 1.93 (reference 1.17); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): CANG 1.19, NFE 4.8, SOTK 4.69, FEAM 2.44, PAL 3.01.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FDVS (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-FDVS` (PASS), bound to ledger record `fac13bf35f80`; set `b5fdc5a9bc02`.
Signal close 1.725 (reference 0.61); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): XBIT 2.25, BON 1.15, YHGJ 3.5, GYRO 4.73, VRXA 2.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SPWR (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-SPWR` (PASS), bound to ledger record `80835aff9470`; set `7acaba3d42ba`.
Signal close 3.6 (reference 2.32); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): ARQ 2.88, CING 4.95, LVWR 1.84, FCHL 1.27, AISP 1.87.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US VAI (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-VAI` (PASS), bound to ledger record `1fedebcf0b4b`; set `057e1e5a6063`.
Signal close 3.42 (reference 2.545); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): ZYBT 1.62, OMSE 4.4, ORIO 1.17, BCG 1.99, COCP 1.19.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US UZX (2026-12-04) - sealed 2026-12-04T22:56:20Z, cutoff 2026-12-07T13:30:00Z
Decision `SCAN-US-2026-12-04-G2_RET30-UZX` (PASS), bound to ledger record `3682c49af79c`; set `5badae0e825d`.
Signal close 1.57 (reference 1.205); entry: the next session's opening print.
Tag: 14 flags today vs trailing median 20.5 -> hot_day = False.
Twins (band+liq+mom+dd): BTLN 3.37, HCAI 3.01, PPCB 1.8209, DWSN 1.76, AEI 3.1999.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.169 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.034 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.294 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.226 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO CKB (2026-12-05) - sealed 2026-12-06T00:27:30Z, cutoff 2026-12-06T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-05-G2_RET30-CKB` (PASS), bound to ledger record `b7eecc810dc2`; set `d433feb6ca14`.
Signal close 0.001803 (reference 0.000941); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.001698 at 2026-12-06T00:27:33Z.
Tag: 4 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq): HEMI 0.00222, FOGO 0.0011, GUN 0.001053, SAHARA 0.00337, TUT 0.00899.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.625 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.188 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO STRK (2026-12-05) - sealed 2026-12-06T00:27:30Z, cutoff 2026-12-06T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-05-G2_RET30-STRK` (PASS), bound to ledger record `e6d5cdac0bb2`; set `44af09b6b627`.
Signal close 0.06362 (reference 0.03216); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.06219 at 2026-12-06T00:27:42Z.
Tag: 4 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom): MARSCOIN 0.0299, SENT 0.01978, TRX 0.2551, 币安人生 0.4716, ZAMA 0.04526.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.625 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.188 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO ACT (2026-12-05) - sealed 2026-12-06T00:27:30Z, cutoff 2026-12-06T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-05-G2_RET30-ACT` (PASS), bound to ledger record `fa752584b932`; set `b8c0b0cab6e2`.
Signal close 0.00951 (reference 0.00711); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.00944 at 2026-12-06T00:27:31Z.
Tag: 4 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq): BROCCOLI714 0.0098, HOME 0.0032, GPS 0.0066, HOT 0.000268, XVG 0.00136.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.625 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.188 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### CRYPTO ZK (2026-12-05) - sealed 2026-12-06T00:27:30Z, cutoff 2026-12-06T02:00:00Z
Decision `SCAN-CRYPTO-2026-12-05-G2_RET30-ZK` (PASS), bound to ledger record `94808ed695a6`; set `1ca3d3a8287b`.
Signal close 0.0063 (reference 0.00482); entry: the Binance spot quote taken at sealing time (the harness used the next day's open); quote 0.00639 at 2026-12-06T00:27:46Z.
Tag: 4 flags today vs trailing median 1.0 -> hot_day = True.
Twins (band+liq+mom): NEIRO 3.732e-05, BOME 0.0003888, RARE 0.00905, VET 0.003818, RESOLV 0.00956.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.185 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.511 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.314 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.500 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.500 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.625 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.188 | NEXT1 |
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
| US-2026-11-25-G2_RET30-ALGS | BASE5 | RESOLVED | TRADED | -15.70% | +10.82% | -26.52% | RUN30_5=0/0.40, FADE10_5=1/0.40, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-11-25-G2_RET30-SVRE | BASE5 | RESOLVED | TRADED | -34.75% | +5.46% | -40.21% | RUN30_5=0/0.20, FADE10_5=1/0.20, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.40 |
| US-2026-11-25-G2_RET30-GLXG | BASE5 | RESOLVED | TRADED | -23.56% | +1.47% | -25.04% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.25, BEATS_TWINS_5=0/0.50 |
| US-2026-11-25-G2_RET30-RADX | BASE5 | RESOLVED | TRADED | -11.88% | +0.70% | -12.57% | RUN30_5=0/0.00, FADE10_5=1/0.25, GAIN0_5=0/0.25, BEATS_TWINS_5=0/0.50 |
| US-2026-11-25-G2_RET30-DKI | BASE5 | RESOLVED | TRADED | -21.56% | +6.16% | -27.72% | RUN30_5=0/0.20, FADE10_5=1/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.40 |
| US-2026-11-25-G2_RET30-BYAH | BASE5 | RESOLVED | TRADED | +76.62% | +65.22% | +11.40% | RUN30_5=1/0.20, FADE10_5=0/0.20, GAIN0_5=1/0.20, BEATS_TWINS_5=1/0.60 |
| US-2026-11-25-G2_RET30-KYNB | BASE5 | RESOLVED | TRADED | +16.50% | -0.07% | +16.57% | RUN30_5=1/0.00, FADE10_5=0/0.20, GAIN0_5=1/0.60, BEATS_TWINS_5=1/0.60 |
| US-2026-11-25-G2_RET30-LONA | BASE5 | RESOLVED | TRADED | +5.17% | +11.53% | -6.36% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.67, BEATS_TWINS_5=0/0.67 |
| US-2026-11-25-G2_RET30-TRAW | BASE5 | UNRESOLVABLE (recorded signal close 0.267 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-11-25-G2_RET30-CGTX | BASE5 | RESOLVED | TRADED | -8.78% | +12.71% | -21.50% | RUN30_5=0/0.33, FADE10_5=0/0.00, GAIN0_5=0/0.67, BEATS_TWINS_5=0/0.67 |
| US-2026-11-25-G2_RET30-BBCI | BASE5 | RESOLVED | TRADED | +71.52% | +8.60% | +62.93% | RUN30_5=1/0.00, FADE10_5=0/0.20, GAIN0_5=1/0.80, BEATS_TWINS_5=1/0.60 |
| US-2026-11-25-G2_RET30-TMCR | BASE5 | RESOLVED | TRADED | -18.22% | +13.14% | -31.35% | RUN30_5=0/0.20, FADE10_5=1/0.20, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.40 |
| US-2026-11-25-G2_RET30-RMTX | BASE5 | RESOLVED | TRADED | +42.16% | -1.21% | +43.38% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.33, BEATS_TWINS_5=1/0.67 |
| US-2026-11-25-G2_RET30-CURR | BASE5 | RESOLVED | TRADED | -3.77% | -7.16% | +3.39% | RUN30_5=0/0.00, FADE10_5=0/0.40, GAIN0_5=0/0.00, BEATS_TWINS_5=1/0.60 |
| US-2026-11-25-G2_RET30-JDZG | BASE5 | RESOLVED | TRADED | +27.29% | +35.88% | -8.59% | RUN30_5=0/0.67, FADE10_5=0/0.00, GAIN0_5=1/1.00, BEATS_TWINS_5=1/0.33 |
| US-2026-11-25-G2_RET30-MWYN | BASE5 | RESOLVED | TRADED | -10.40% | +20.66% | -31.06% | RUN30_5=0/0.40, FADE10_5=1/0.00, GAIN0_5=0/1.00, BEATS_TWINS_5=0/0.40 |
| US-2026-12-03-G2_RET30-QXL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-03-G2_RET30-CCTG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0 |
| US-2026-12-03-G2_RET30-AUID | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.40, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-03-G2_RET30-GIXI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.40, BEATS_TWINS_1=0/0.40 |
| US-2026-12-03-G2_RET30-FGL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=1/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-03-G2_RET30-INV | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.20, BEATS_TWINS_1=0/0.40 |
| US-2026-12-03-G2_RET30-QCLS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-03-G2_RET30-SLGB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-03-G2_RET30-WQEY | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-03-G2_RET30-LICN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-03-G2_RET30-CYAB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.40, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-03-G2_RET30-LINK | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-03-G2_RET30-ARQQ | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-03-G2_RET30-EDBL | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-03-G2_RET30-QNC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.40, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-03-G2_RET30-SGLY | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-03-G2_RET30-SMX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-03-G2_RET30-NTSK | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-03-G2_RET30-GP | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-03-G2_RET30-GOVX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=1/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-03-G2_RET30-MVST | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.33, UP10_1=0/0.00, BEATS_TWINS_1=1 |
| US-2026-12-03-G2_RET30-FNUC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| CRYPTO-2026-12-03-G2_RET30-STRK | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| CRYPTO-2026-12-03-G2_RET30-SNXXB | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/1.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |

