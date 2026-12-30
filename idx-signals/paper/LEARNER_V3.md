# LEARNER-v2.4: the one live challenger (KOD-LEARNER-v2.4, protocol sha256 8132768cb6c1)

Generated 2026-12-30T23:26:07Z. Paper only; no orders.

## The three plain answers

**What are we predicting?** For a US stock that just closed 30% or more higher: will it close at least 10% lower at the next session, when most of its twins do not? (Companion: the same over its 5-session plan.)

**What counts as success?** Prospectively, on sealed sets: the forecasts rank the dumpers above the others (AUC above 0.5, z >= 3.75 at the first look of 250/500/1000 resolved pairs), with the Brier gain over the base rate and over the volatility-and-context benchmark reported beside it. The gate that unlocks published confidence needs 30 populated sessions of resolution.

**What evidence so far?** 725 forecasts sealed; 632 headline outcomes resolved; AUC 0.625 (benchmark 0.576); gate closed, alpha 0.00, 32 of 30 sessions. Claim: SKILL at the n>=250 look (z 4.46 >= 3.75) (z 4.46, n 526).

## Latest sets (2026-12-30)

- DFLI (2026-12-30): dump tomorrow 0.62 (base 0.33, benchmark 0.41, published 0.33); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [the spike in units of that volatility +0.33; Bollinger %B(20, 2) +0.29; a reverse split in the last 6 months +0.17]
- CYCU (2026-12-30): dump tomorrow 0.55 (base 0.33, benchmark 0.37, published 0.33); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [a shelf registration in the last 3 years +0.19; a reverse split in the last 6 months +0.17; an offering filing in the last 90 days +0.15]
- SGLY (2026-12-30): dump tomorrow 0.39 (base 0.33, benchmark 0.37, published 0.33); no call [the spike in units of that volatility -0.19; a reverse split in the last 6 months +0.17; distance below the 120-session high +0.15]
- NWGL (2026-12-30): dump tomorrow 0.67 (base 0.33, benchmark 0.38, published 0.33); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [close within its 14-session high-low range (Stochastic %K) +0.48; MACD histogram +0.44; distance below the 120-session high +0.18]
- INTZ (2026-12-30): dump tomorrow 0.40 (base 0.33, benchmark 0.33, published 0.33); no call [volume against shares outstanding +0.16; the market's own move that day +0.11; a reverse split in the last 6 months -0.10]
- FLL (2026-12-30): dump tomorrow 0.33 (base 0.33, benchmark 0.33, published 0.33); no call [close within its 14-session high-low range (Stochastic %K) -0.22; distance below the 120-session high +0.12; distance from the 60-session high, in the call's direction +0.11]
- JLHL (2026-12-30): dump tomorrow 0.26 (base 0.33, benchmark 0.37, published 0.33); no call [distance below the 120-session high -0.26; an offering filing in the last 90 days +0.15; distance from the 60-session high, in the call's direction -0.14]
- OLOX (2026-12-30): dump tomorrow 0.56 (base 0.33, benchmark 0.39, published 0.33); shadow AVOID the stock: it closes at least 10% below the signal close at the next session, when most of its twins do not [close within its 14-session high-low range (Stochastic %K) +0.46; Bollinger %B(20, 2) -0.25; volume against shares outstanding +0.22]
- WTF (2026-12-30): dump tomorrow 0.40 (base 0.33, benchmark 0.39, published 0.33); no call [close within its 14-session high-low range (Stochastic %K) -0.28; a shelf registration in the last 3 years +0.19; the spike in units of that volatility -0.19]
- HSCS (2026-12-30): dump tomorrow 0.37 (base 0.33, benchmark 0.32, published 0.33); no call [close within its 14-session high-low range (Stochastic %K) -0.22; an offering filing in the last 90 days +0.15; the spike in units of that volatility -0.14]
- PLUT (2026-12-30): dump tomorrow 0.44 (base 0.33, benchmark 0.33, published 0.33); no call [Bollinger %B(20, 2) +0.26; a shelf registration in the last 3 years +0.19; close within its 14-session high-low range (Stochastic %K) -0.17]
- MWG (2026-12-30): dump tomorrow 0.27 (base 0.33, benchmark 0.32, published 0.33); no call [close within its 14-session high-low range (Stochastic %K) -0.28; distance below the 120-session high -0.26; a shelf registration in the last 3 years +0.19]
- SMX (2026-12-30): dump tomorrow 0.40 (base 0.33, benchmark 0.35, published 0.33); no call [Bollinger %B(20, 2) -0.23; the spike in units of that volatility -0.17; a reverse split in the last 6 months +0.17]
- TVRD (2026-12-30): dump tomorrow 0.31 (base 0.33, benchmark 0.31, published 0.33); no call [close within its 14-session high-low range (Stochastic %K) -0.23; Bollinger %B(20, 2) +0.15; distance from the 60-session high, in the call's direction -0.12]
- DWTX (2026-12-30): dump tomorrow 0.33 (base 0.33, benchmark 0.33, published 0.33); no call [close within its 14-session high-low range (Stochastic %K) -0.28; the spike in units of that volatility -0.17; an offering filing in the last 90 days +0.15]

## Appendix

| Statement | Resolved | Rate | AUC | AUC benchmark | Brier gain vs base (se) | benchmark vs base | learner vs benchmark | Calls shadow right/n | live right/n |
|---|---:|---:|---:|---:|---|---|---|---|---|
| NEXT_DUMP10_1 | 632 | 0.320 | 0.625 | 0.576 | +0.0124 (0.0049; 32 blocks) | +0.0033 (0.0041; 32 blocks) | +0.0092 (0.0042; 32 blocks) | 116/178 | 0/0 |
| DUMP10_5 | 518 | 0.373 | 0.563 | 0.519 | -0.0057 (0.0086; 8 blocks) | -0.0045 (0.0022; 8 blocks) | -0.0013 (0.0080; 8 blocks) | 14/29 | 0/0 |

Gates (confidence): **PATH/1** alpha 0.00, 32 observations, closed; **PATH/5** alpha 0.00, 8 observations, closed.

v2.2 against v2.3 on DUMP10_5, the same 518 sets: paired Brier gain of v2.3 +0.0010 (se 0.0036); AUC v2.2 0.5155838979673176 vs v2.3 0.5628696691909127.

Due sets without a forecast: 32 (SPEC-SCAN-US-2026-11-02-G2_RET30-SEGG, SPEC-SCAN-US-2026-11-02-G2_RET30-INLF, SPEC-SCAN-US-2026-11-02-G2_RET30-CLRO, SPEC-SCAN-US-2026-11-02-G2_RET30-HXHX, SPEC-SCAN-US-2026-11-02-G2_RET30-INO, SPEC-SCAN-US-2026-11-02-G2_RET30-IFBD, SPEC-SCAN-US-2026-11-02-G2_RET30-GNTA, SPEC-SCAN-US-2026-11-02-G2_RET30-PERI, SPEC-SCAN-US-2026-11-02-G2_RET30-EVGO, SPEC-SCAN-US-2026-11-02-G2_RET30-NMRA).

