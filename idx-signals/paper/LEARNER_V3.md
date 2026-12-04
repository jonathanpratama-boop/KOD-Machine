# LEARNER-v2.4: the one live challenger (KOD-LEARNER-v2.4, protocol sha256 8132768cb6c1)

Generated 2026-12-04T22:58:17Z. Paper only; no orders.

## The three plain answers

**What are we predicting?** For a US stock that just closed 30% or more higher: will it close at least 10% lower at the next session, when most of its twins do not? (Companion: the same over its 5-session plan.)

**What counts as success?** Prospectively, on sealed sets: the forecasts rank the dumpers above the others (AUC above 0.5, z >= 3.75 at the first look of 250/500/1000 resolved pairs), with the Brier gain over the base rate and over the volatility-and-context benchmark reported beside it. The gate that unlocks published confidence needs 30 populated sessions of resolution.

**What evidence so far?** 458 forecasts sealed; 382 headline outcomes resolved; AUC 0.628 (benchmark 0.564); gate closed, alpha 0.00, 20 of 30 sessions. Claim: no planned evaluation frozen; descriptive metrics only.

## Latest sets (2026-12-04)

- EVRL (2026-12-04): dump tomorrow 0.21 (base 0.27, benchmark 0.41, published 0.27); no call [MACD histogram -0.80; close within its 14-session high-low range (Stochastic %K) +0.59; volatility before the spike +0.30]
- EHGO (2026-12-04): dump tomorrow 0.42 (base 0.27, benchmark 0.25, published 0.27); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [a reverse split in the last 6 months +0.19; close near the day's high, in the call's direction -0.18; Bollinger %B(20, 2) +0.16]
- DPU (2026-12-04): dump tomorrow 0.18 (base 0.27, benchmark 0.25, published 0.27); shadow the stock holds: not: it closes at least 10% below the signal close at the next session, when most of its twins do not [close within its 14-session high-low range (Stochastic %K) -0.27; close near the day's high, in the call's direction +0.17; the spike in units of that volatility -0.14]
- POLA (2026-12-04): dump tomorrow 0.46 (base 0.27, benchmark 0.26, published 0.27); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [volume against shares outstanding +0.28; an offering filing in the last 90 days +0.18; distance below the 120-session high +0.12]
- GSIW (2026-12-04): dump tomorrow 0.34 (base 0.27, benchmark 0.31, published 0.27); no call [the spike in units of that volatility +0.40; close within its 14-session high-low range (Stochastic %K) +0.36; close near the day's high, in the call's direction -0.26]
- JAGX (2026-12-04): dump tomorrow 0.50 (base 0.27, benchmark 0.30, published 0.27); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [MACD histogram +0.63; close within its 14-session high-low range (Stochastic %K) +0.36; distance below the 120-session high +0.22]
- GOVX (2026-12-04): dump tomorrow 0.47 (base 0.27, benchmark 0.26, published 0.27); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [close near the day's high, in the call's direction -0.33; close within its 14-session high-low range (Stochastic %K) +0.32; a reverse split in the last 6 months +0.19]
- ELPW (2026-12-04): dump tomorrow 0.42 (base 0.27, benchmark 0.27, published 0.27); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [distance below the 120-session high +0.22; a reverse split in the last 6 months +0.19; an offering filing in the last 90 days +0.18]
- NCI (2026-12-04): dump tomorrow 0.52 (base 0.27, benchmark 0.24, published 0.27); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [MACD histogram +0.63; close within its 14-session high-low range (Stochastic %K) +0.25; close near the day's high, in the call's direction -0.21]
- FGL (2026-12-04): dump tomorrow 0.43 (base 0.27, benchmark 0.31, published 0.27); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [MACD histogram +0.46; distance below the 120-session high +0.22; a reverse split in the last 6 months +0.19]
- FDVS (2026-12-04): dump tomorrow 0.43 (base 0.27, benchmark 0.31, published 0.27); no call [the spike in units of that volatility +0.22; a reverse split in the last 6 months +0.19; close near the day's high, in the call's direction -0.19]
- SPWR (2026-12-04): dump tomorrow 0.30 (base 0.27, benchmark 0.44, published 0.27); no call [volatility before the spike +0.39; distance below the 120-session high -0.23; the spike in units of that volatility -0.21]
- VAI (2026-12-04): dump tomorrow 0.22 (base 0.27, benchmark 0.24, published 0.27); no call [distance below the 120-session high -0.31; an offering filing in the last 90 days +0.18; the spike in units of that volatility -0.16]
- UZX (2026-12-04): dump tomorrow 0.34 (base 0.27, benchmark 0.22, published 0.27); no call [close within its 14-session high-low range (Stochastic %K) -0.25; a reverse split in the last 6 months +0.19; Bollinger %B(20, 2) +0.16]

## Appendix

| Statement | Resolved | Rate | AUC | AUC benchmark | Brier gain vs base (se) | benchmark vs base | learner vs benchmark | Calls shadow right/n | live right/n |
|---|---:|---:|---:|---:|---|---|---|---|---|
| NEXT_DUMP10_1 | 382 | 0.285 | 0.628 | 0.564 | +0.0152 (0.0063; 20 blocks) | +0.0031 (0.0050; 20 blocks) | +0.0122 (0.0061; 20 blocks) | 58/87 | 0/0 |
| DUMP10_5 | 237 | 0.304 | 0.568 | 0.602 | -0.0189 (0.0035; 4 blocks) | -0.0046 (0.0033; 4 blocks) | -0.0143 (0.0056; 4 blocks) | 3/8 | 0/0 |

Gates (confidence): **PATH/1** alpha 0.00, 20 observations, closed; **PATH/5** alpha 0.00, 4 observations, closed.

v2.2 against v2.3 on DUMP10_5, the same 237 sets: paired Brier gain of v2.3 +0.0022 (se 0.0067); AUC v2.2 0.4904882154882155 vs v2.3 0.5681818181818182.

Due sets without a forecast: 32 (SPEC-SCAN-US-2026-11-02-G2_RET30-SEGG, SPEC-SCAN-US-2026-11-02-G2_RET30-INLF, SPEC-SCAN-US-2026-11-02-G2_RET30-CLRO, SPEC-SCAN-US-2026-11-02-G2_RET30-HXHX, SPEC-SCAN-US-2026-11-02-G2_RET30-INO, SPEC-SCAN-US-2026-11-02-G2_RET30-IFBD, SPEC-SCAN-US-2026-11-02-G2_RET30-GNTA, SPEC-SCAN-US-2026-11-02-G2_RET30-PERI, SPEC-SCAN-US-2026-11-02-G2_RET30-EVGO, SPEC-SCAN-US-2026-11-02-G2_RET30-NMRA).

