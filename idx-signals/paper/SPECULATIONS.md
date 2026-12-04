# Speculation Register (KOD-SPEC-REGISTER-v1.1, protocol sha256 b0e9b6d9b533)

Generated 2026-12-04T00:46:09Z from `paper/speculations.jsonl`: 631 sets sealed, 1129 resolutions. Paper only; no orders. The register never changes a decision and runs no variant of a retired entry.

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

## US: 496 sets over 27 signal sessions (2026-10-27 .. 2026-12-03, 18.37 sets per scan)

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

### US QXL (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-QXL` (PASS), bound to ledger record `7980add6706f`; set `5a46a75a2f91`.
Signal close 4.17 (reference 2.0); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): CCM 3.76, ISPR 1.57, ABVC 1.04, MENS 2.1, DAIO 2.65.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CCTG (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-CCTG` (PASS), bound to ledger record `89fcf57da6c9`; set `a9ccf7dd3f79`.
Signal close 12.31 (reference 5.005); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): NCEW 17.64, AAC 9.9795, CPHC 15.82, SAGU 10.09, TWLV 10.14.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US AUID (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-AUID` (PASS), bound to ledger record `efe7a4bf30ed`; set `9fb0a07d6b49`.
Signal close 0.4237 (reference 0.163); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): RDHL 0.54, YCBD 0.4233, WKSP 0.3599, CIRC 0.5209, CTM 0.5006.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GIXI (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-GIXI` (PASS), bound to ledger record `46fa7668da28`; set `f04bad0a7cba`.
Signal close 4.1 (reference 3.09); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): TVRD 1.13, BBCI 3.6, BKYI 2.46, NEXR 1.54, OPTH 2.34.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FGL (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-FGL` (PASS), bound to ledger record `e929576fbee7`; set `568448579ac5`.
Signal close 1.17 (reference 0.526); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SUPA 3.73, ATLX 1.44, IMPP 4.03, HSDT 1.58, DKI 1.1.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US INV (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-INV` (PASS), bound to ledger record `bc8a8b94273a`; set `11ecd71c0070`.
Signal close 0.275 (reference 0.051); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): BMEA 0.615, TNYA 0.3878, MRLN 0.9267, QUCY 0.99, KSCP 0.5608.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US QCLS (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-QCLS` (PASS), bound to ledger record `9bb1e9b001e5`; set `e0456853640b`.
Signal close 0.4547 (reference 0.287); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): RKDA 0.1672, RAIN 0.6108, SDA 0.267, ICCM 0.91, MCRP 0.439.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SLGB (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-SLGB` (PASS), bound to ledger record `d31357689c99`; set `fd3047506341`.
Signal close 0.2088 (reference 0.151); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): TELA 0.82, WETH 0.85, NYXH 0.8498, TMDE 0.4605, MKZR 0.9919.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US WQEY (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-WQEY` (PASS), bound to ledger record `dd8a98fdd676`; set `db2ef556cbc1`.
Signal close 11 (reference 7.36); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): RACD 10.6, AIFU 11.29, BHM 7.6, UG 7.82, ONMD 5.73.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US LICN (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-LICN` (PASS), bound to ledger record `e688a6843b6e`; set `30ce1ff25edc`.
Signal close 2.14 (reference 1.35); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): HGLB 4.44, AUNA 3.89, GALT 2.7, SSII 1.39, BUUU 4.18.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US CYAB (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-CYAB` (PASS), bound to ledger record `5fe498f7cdec`; set `442035a0d433`.
Signal close 2.11 (reference 1.48); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): CCIF 1.35, CODX 1.63, BGDE 2.47, TMS 3.66, USIO 1.87.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US LINK (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-LINK` (PASS), bound to ledger record `6ba97eee4110`; set `6532e879edef`.
Signal close 4.165 (reference 2.88); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): FOXX 1.94, WCT 3.16, VSA 1.91, CHOW 3.61, BTLN 3.61.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US ARQQ (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-ARQQ` (PASS), bound to ledger record `28e71dc005f6`; set `1e36d5c674d1`.
Signal close 26.05 (reference 18.725); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): RGR 52.56, CBL 50.09, CBLL 29.47, LKFT 37.47, AOUT 20.58.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US EDBL (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-EDBL` (PASS), bound to ledger record `caa86155f1db`; set `c56547707c5e`.
Signal close 3.35 (reference 2.36); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): ANNA 2, CNSP 4.21, HTCO 1.38, ATOS 2.04, ACXP 1.01.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US QNC (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-QNC` (PASS), bound to ledger record `1f48924936e2`; set `0a31d7fd5827`.
Signal close 1.89 (reference 1.44); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SLSN 2.2, SKYA 3.21, VTSI 4.19, CCLD 2.3, BCTX 3.21.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SGLY (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-SGLY` (PASS), bound to ledger record `284717e62b71`; set `19ecabe53843`.
Signal close 4.7 (reference 3.25); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): SOWG 2.02, CTRM 1.34, INCR 3.48, DLXY 1.3199, NXL 1.44.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US SMX (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-SMX` (PASS), bound to ledger record `ddfcdc713285`; set `4d90258da5c2`.
Signal close 4.66 (reference 3.49); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): CTMX 2.38, SIDU 1.23, PDYN 3.53, XTND 1.83, INDI 1.86.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US NTSK (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-NTSK` (PASS), bound to ledger record `c5c4a29fedad`; set `5b26089aba4e`.
Signal close 37.03 (reference 28.32); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): OKE 90.63, CACI 705.31, BNTX 97.03, NET 373.65, YUM 166.93.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GP (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-GP` (PASS), bound to ledger record `47eceac7d47d`; set `ddfaf94ea431`.
Signal close 1.66 (reference 1.21); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): PYXS 2.125, FCUV 3.53, GCTS 1.45, PAL 3.24, PROK 1.23.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US GOVX (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-GOVX` (PASS), bound to ledger record `15725a4516bf`; set `8c1355ba0944`.
Signal close 5.41 (reference 4.09); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): AGBK 5.17, FGC 5.88, QVCG 9.66, AEHL 10.69, GRML 5.12.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US MVST (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-MVST` (PASS), bound to ledger record `50705a054e86`; set `4c4fea58ebb7`.
Signal close 0.4372 (reference 0.326); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom+dd): AIAI 0.4463, ZNB 0.2501, CAST 0.911, HUBC 0.858, BAK 0.7172.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
| BEATS_TWINS_1: the s+1 close over the signal close exceeds the median of the twins' (at least 3 twins with a bar at s+1) | 0.500 | NEXT1 |

Plan: BASE5 (the frozen plan: the validated harness plan, prospectively, beside twins); windows BASE5, PATH20, NEXT1.

### US FNUC (2026-12-03) - sealed 2026-12-04T00:42:09Z, cutoff 2026-12-04T13:30:00Z
Decision `SCAN-US-2026-12-03-G2_RET30-FNUC` (PASS), bound to ledger record `328e9fa7ef55`; set `1450752fff95`.
Signal close 10.71 (reference 8.02); entry: the next session's opening print.
Tag: 22 flags today vs trailing median 19.0 -> hot_day = True.
Twins (band+liq+mom): BHM 7.6, MXC 9.1071, ELOX 13.12, ADAC 10.14, LGL 6.88.

| Statement | Prior | Resolves with |
|---|---:|---|
| RUN30_5: a close in s+1..s+5 is >= 1.30 x the signal close | 0.154 | BASE5 |
| FADE10_5: the BASE5 net return is <= -0.10 | 0.403 | BASE5 |
| GAIN0_5: the BASE5 net return is > 0 | 0.425 | BASE5 |
| BEATS_TWINS_5: the BASE5 net return exceeds the median BASE5 net return of the twins that traded | 0.500 | BASE5 |
| RUN30_20: a close in s+1..s+20 is >= 1.30 x the signal close | 0.184 | PATH20 |
| DOUBLE_20: a close in s+1..s+20 is >= 2.00 x the signal close | 0.041 | PATH20 |
| DOWN10_1: the close of s+1 is <= 0.90 x the signal close | 0.300 | NEXT1 |
| UP10_1: the close of s+1 is >= 1.10 x the signal close | 0.233 | NEXT1 |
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
| US-2026-11-24-G2_RET30-BDRX | BASE5 | RESOLVED | TRADED | -1.00% | -4.25% | +3.25% | RUN30_5=0/0.00, FADE10_5=0/0.40, GAIN0_5=0/0.40, BEATS_TWINS_5=1/0.60 |
| US-2026-11-24-G2_RET30-LVWR | BASE5 | RESOLVED | TRADED | -12.33% | +8.57% | -20.90% | RUN30_5=0/0.00, FADE10_5=1/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.60 |
| US-2026-11-24-G2_RET30-EMBC | BASE5 | RESOLVED | TRADED | -9.40% | +7.15% | -16.55% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=0/0.80, BEATS_TWINS_5=0/0.40 |
| US-2026-11-24-G2_RET30-ALTG | BASE5 | RESOLVED | TRADED | +24.54% | +5.50% | +19.03% | RUN30_5=0/0.00, FADE10_5=0/0.00, GAIN0_5=1/1.00, BEATS_TWINS_5=1/0.40 |
| US-2026-11-24-G2_RET30-MTR | BASE5 | RESOLVED | TRADED | +18.44% | +18.61% | -0.17% | RUN30_5=0/0.20, FADE10_5=0/0.00, GAIN0_5=1/0.80, BEATS_TWINS_5=1/0.40 |
| US-2026-11-24-G2_RET30-IBIO | BASE5 | UNRESOLVABLE (recorded signal close 1.115 does not reconcile with the scoring bars (rtol 0.001)) |  | n/a | n/a | n/a |  |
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

