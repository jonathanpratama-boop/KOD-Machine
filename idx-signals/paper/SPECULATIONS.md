# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-04T22:57:22Z from `paper/speculations.jsonl`: 645 sets sealed, 1135 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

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
| BASE5 | 285 | 285 | 285 | 21 | -3.84% | -9.92% | -3.62% | -0.22% | -0.05 | 0.518 | 240 / next None | FAIL at the final look |

Projection (labelled): sessions of resolved sets needed for t >= 3 if the true paired effect were 2, 5 or 10 points per set, and sessions to the next look at the current candidate rate.

| sd per session (source) | 2pt | 5pt | 10pt | to next look |
|---|---:|---:|---:|---:|
| 0.187 (register per-session sd) | 788 | 126 | 32 | n/a |

PATH20 windows resolved: 59; NEXT1: 412.

| Statement | Graded | Realised rate | Twins' rate | Mean prior | Brier (register) | Brier (0.5) | Brier (running) |
|---|---:|---:|---:|---:|---:|---:|---:|
| RUN30_5 | 285 | 0.158 | 0.051 | 0.154 | 0.1330 | 0.2500 | 0.1426 |
| FADE10_5 | 285 | 0.491 | 0.313 | 0.403 | 0.2577 | 0.2500 | 0.2539 |
| GAIN0_5 | 285 | 0.319 | 0.356 | 0.425 | 0.2285 | 0.2500 | 0.2255 |
| BEATS_TWINS_5 | 285 | 0.400 | 0.492 | 0.500 | 0.2500 | 0.2500 | 0.2485 |
| RUN30_20 | 59 | 0.169 | 0.126 | 0.500 | 0.2500 | 0.2500 | 0.1852 |
| DOUBLE_20 | 59 | 0.034 | 0.028 | 0.500 | 0.2500 | 0.2500 | 0.1017 |
| DOWN10_1 | 412 | 0.294 | 0.066 | 0.312 | 0.2131 | 0.2500 | 0.2100 |
| UP10_1 | 412 | 0.226 | 0.062 | 0.233 | 0.1826 | 0.2500 | 0.1839 |
| BEATS_TWINS_1 | 402 | 0.443 | 0.499 | 0.500 | 0.2500 | 0.2500 | 0.2487 |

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
| US-2026-11-24-G2_RET30-ALDX | BASE5 | RESOLVED | TRADED | -14.44% | +7.77% | -22.21% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.60 |
| US-2026-11-24-G2_RET30-ALXO | BASE5 | RESOLVED | TRADED | -2.96% | +10.44% | -13.40% | RUN30_5=0/0.20, FADE10_5=0/0.00, GAIN0_5=0/0.60, BEATS_TWINS_5=0/0.40 |
| US-2026-11-24-G2_RET30-TNYA | BASE5 | RESOLVED | TRADED | -5.92% | -2.75% | -3.16% | RUN30_5=0/0.20, FADE10_5=0/0.40, GAIN0_5=0/0.40, BEATS_TWINS_5=0/0.60 |
| US-2026-11-24-G2_RET30-SMXT | BASE5 | RESOLVED | TRADED | +89.58% | +6.00% | +83.58% | RUN30_5=1/0.20, FADE10_5=0/0.00, GAIN0_5=1/0.75, BEATS_TWINS_5=1/0.50 |
| US-2026-11-24-G2_RET30-CD | BASE5 | RESOLVED | TRADED | -20.02% | +15.76% | -35.79% | RUN30_5=0/0.40, FADE10_5=1/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.40 |
| US-2026-11-24-G2_RET30-CODX | BASE5 | RESOLVED | TRADED | -54.41% | +4.13% | -58.54% | RUN30_5=0/0.00, FADE10_5=1/0.20, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.40 |
| US-2026-11-24-G2_RET30-ISPC | BASE5 | RESOLVED | TRADED | -0.32% | -3.16% | +2.84% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.20, BEATS_TWINS_5=1/0.40 |
| US-2026-11-24-G2_RET30-GFAI | BASE5 | RESOLVED | TRADED | +55.25% | +2.16% | +53.09% | RUN30_5=1/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.40, BEATS_TWINS_5=1/0.40 |
| US-2026-11-24-G2_RET30-CCTG | BASE5 | RESOLVED | TRADED | +177.33% | +6.58% | +170.75% | RUN30_5=0/0.20, FADE10_5=0/0.00, GAIN0_5=1/0.40, BEATS_TWINS_5=1/0.40 |
| US-2026-11-24-G2_RET30-RBNE | BASE5 | RESOLVED | TRADED | -36.90% | +6.24% | -43.14% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.60 |
| US-2026-11-24-G2_RET30-PARA | BASE5 | RESOLVED | TRADED | +2.17% | +7.62% | -5.45% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/0.80, BEATS_TWINS_5=0/0.40 |
| US-2026-12-02-G2_RET30-VGAS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.40, BEATS_TWINS_1=0/0.40 |
| US-2026-12-02-G2_RET30-OXBR | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1 |
| US-2026-12-02-G2_RET30-TWG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.20, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-02-G2_RET30-EZGO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-02-G2_RET30-JEM | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-02-G2_RET30-BYAH | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-02-G2_RET30-AIXI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-02-G2_RET30-BFRG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.40, BEATS_TWINS_1=0/0.40 |
| US-2026-12-02-G2_RET30-ANPA | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.20, BEATS_TWINS_1=0/0.60 |
| US-2026-12-02-G2_RET30-CIRC | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.25, UP10_1=0/0.00, BEATS_TWINS_1=1/0.50 |
| US-2026-12-02-G2_RET30-RETO | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=1/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-02-G2_RET30-ZNB | NEXT1 | UNRESOLVABLE (recorded signal close 0.304 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
| US-2026-12-02-G2_RET30-LAES | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-02-G2_RET30-TGEN | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-02-G2_RET30-SWAG | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-02-G2_RET30-NCTY | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.60 |
| US-2026-12-02-G2_RET30-BTQ | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-02-G2_RET30-PAVM | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-02-G2_RET30-ASPI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |
| US-2026-12-02-G2_RET30-GOVX | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=1/0.00, BEATS_TWINS_1=1/0.60 |
| US-2026-12-02-G2_RET30-MPU | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.40 |
| US-2026-12-02-G2_RET30-GNS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=0/0.50 |
| US-2026-12-02-G2_RET30-AGXI | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.20, UP10_1=0/0.00, BEATS_TWINS_1=1/0.60 |
| 2026-11-06-F1_ARA-POLU | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-06-F1_ARA-FLMC | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.00, DOUBLE_20=0/0.00 |
| 2026-11-06-F1_ARA-AIMS | PATH20 | RESOLVED | PATH | n/a | n/a | n/a | RUN30_20=0/0.20, DOUBLE_20=0/0.00 |
| 2026-11-26-F1_ARA-SAPX | BASE5 | RESOLVED | TRADED | -3.81% | -1.74% | -2.07% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.40, BEATS_TWINS_5=1/0.40 |
| 2026-11-26-F1_ARA-INPS | BASE5 | RESOLVED | NOT_FILLABLE | n/a | n/a | n/a | RUN30_5=1/0.20, FADE10_5=?/0.00, GAIN0_5=?/0.40, BEATS_TWINS_5=?/0.40 |
| 2026-12-03-F1_ARA-VOKS | NEXT1 | RESOLVED | PATH | n/a | n/a | n/a | DOWN10_1=0/0.00, UP10_1=0/0.00, BEATS_TWINS_1=1/0.40 |

