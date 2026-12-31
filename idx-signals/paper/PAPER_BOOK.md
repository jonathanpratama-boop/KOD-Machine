# KOD paper book (PAPER_BOOK_v1)

## US forecast input health

**PARTIAL_INPUT — The latest US scan has unscanned names; full input coverage cannot be claimed.**

- Assessed 2026-12-31T23:07:59.244064Z; latest US scan session: 2026-12-31.
- Latest compatible LEARNER v2.4 forecast: 2026-12-31T23:02:52Z (signal session 2026-12-31).
- Eligible sets awaiting forecasts: 0; historical sets missed before cutoff: 32.
- Existing plan and account totals below are historical records, not proof that new input is flowing.
- SEC contact is configured in the checked execution context; successful source access and a sealed forecast still require verification.

Generated 2026-12-31T23:07:59Z. Paper only: no orders, no money. Protocol: `research/PAPER_BOOK_v1/protocol.json`.

## The three plain answers

- **What does it do?** For every US stock that just closed +30%, KOD says DONT_BUY when its dump-tomorrow probability is 0.46 or more, otherwise BUY_OK. The KOD book buys every BUY_OK at the next open and sells five sessions later; $1,000 a position, real costs.
- **Evidence so far?** 734 spikes planned, 557 trades closed. The verdict waits for the planned look at 300 closed trades; until then the numbers are a running tally.
- **What counts as success?** Two separate questions, each at the planned look: DONT_BUY works if the skipped spikes do worse than the bought ones (95% bound below zero); the KOD book makes money if its average trade is above zero (95% bound above zero).

## The books

| Book | What it holds | Positions | Open | Closed | Wins | P&L | Average trade |
|---|---|---:|---:|---:|---:|---:|---:|
| KOD | every BUY_OK | 632 | 96 | 486 | 146 | $-31,011 | -6.38% |
| ALL | every spike | 734 | 120 | 557 | 166 | $-40,162 | -7.21% |
| AVOIDED | every DONT_BUY (kept out) | 102 | 24 | 71 | 20 | $-9,152 | -12.89% |
| OWNER | spikes you confirmed BUY | 0 | 0 | 0 | 0 | $+0 | - |

## Every spike

| Signal | Ticker | Dump tomorrow | KOD | You | Status | Net |
|---|---|---:|---|---|---|---:|
| 2026-12-31 | ZTG | 0.56 | DONT_BUY | - | OPEN | - |
| 2026-12-31 | YMT | 0.36 | BUY_OK | - | OPEN | - |
| 2026-12-31 | WTF | 0.38 | BUY_OK | - | OPEN | - |
| 2026-12-31 | WNW | 0.47 | DONT_BUY | - | OPEN | - |
| 2026-12-31 | WHLR | 0.74 | DONT_BUY | - | OPEN | - |
| 2026-12-31 | WFF | 0.64 | DONT_BUY | - | OPEN | - |
| 2026-12-31 | VIVK | 0.53 | DONT_BUY | - | OPEN | - |
| 2026-12-31 | TONX | 0.19 | BUY_OK | - | OPEN | - |
| 2026-12-31 | SSII | 0.34 | BUY_OK | - | OPEN | - |
| 2026-12-31 | POAS | 0.37 | BUY_OK | - | OPEN | - |
| 2026-12-31 | NAMI | 0.24 | BUY_OK | - | OPEN | - |
| 2026-12-31 | MRT | 0.20 | BUY_OK | - | OPEN | - |
| 2026-12-31 | LXEH | 0.36 | BUY_OK | - | OPEN | - |
| 2026-12-31 | JEM | 0.41 | BUY_OK | - | OPEN | - |
| 2026-12-31 | HAO | 0.33 | BUY_OK | - | OPEN | - |
| 2026-12-31 | CPOP | 0.38 | BUY_OK | - | OPEN | - |
| 2026-12-31 | COPR | 0.49 | DONT_BUY | - | OPEN | - |
| 2026-12-31 | CDTG | 0.25 | BUY_OK | - | OPEN | - |
| 2026-12-31 | APVO | 0.50 | DONT_BUY | - | OPEN | - |
| 2026-12-30 | WTF | 0.40 | BUY_OK | - | OPEN | - |
| 2026-12-30 | TVRD | 0.31 | BUY_OK | - | OPEN | - |
| 2026-12-30 | SMX | 0.40 | BUY_OK | - | OPEN | - |
| 2026-12-30 | SGLY | 0.39 | BUY_OK | - | OPEN | - |
| 2026-12-30 | PLUT | 0.44 | BUY_OK | - | OPEN | - |
| 2026-12-30 | OLOX | 0.56 | DONT_BUY | - | OPEN | - |
| 2026-12-30 | NWGL | 0.67 | DONT_BUY | - | OPEN | - |
| 2026-12-30 | MWG | 0.27 | BUY_OK | - | OPEN | - |
| 2026-12-30 | JLHL | 0.26 | BUY_OK | - | OPEN | - |
| 2026-12-30 | INTZ | 0.40 | BUY_OK | - | OPEN | - |
| 2026-12-30 | HSCS | 0.37 | BUY_OK | - | OPEN | - |
| 2026-12-30 | FLL | 0.33 | BUY_OK | - | OPEN | - |
| 2026-12-30 | DWTX | 0.33 | BUY_OK | - | OPEN | - |
| 2026-12-30 | DFLI | 0.62 | DONT_BUY | - | OPEN | - |
| 2026-12-30 | CYCU | 0.55 | DONT_BUY | - | OPEN | - |
| 2026-12-29 | YRD | 0.38 | BUY_OK | - | OPEN | - |
| 2026-12-29 | YDDL | 0.44 | BUY_OK | - | OPEN | - |
| 2026-12-29 | YAAS | 0.40 | BUY_OK | - | OPEN | - |
| 2026-12-29 | WTF | 0.40 | BUY_OK | - | OPEN | - |
| 2026-12-29 | VAI | 0.23 | BUY_OK | - | OPEN | - |
| 2026-12-29 | TAOP | 0.35 | BUY_OK | - | OPEN | - |
| 2026-12-29 | SUNE | 0.34 | BUY_OK | - | OPEN | - |
| 2026-12-29 | SEED | 0.29 | BUY_OK | - | OPEN | - |
| 2026-12-29 | RMSG | 0.32 | BUY_OK | - | OPEN | - |
| 2026-12-29 | RFL | 0.25 | BUY_OK | - | OPEN | - |
| 2026-12-29 | OWLS | 0.39 | BUY_OK | - | OPEN | - |
| 2026-12-29 | NCT | 0.41 | BUY_OK | - | OPEN | - |
| 2026-12-29 | MMA | 0.21 | BUY_OK | - | OPEN | - |
| 2026-12-29 | LNKS | 0.43 | BUY_OK | - | OPEN | - |
| 2026-12-29 | FOFO | 0.30 | BUY_OK | - | OPEN | - |
| 2026-12-29 | FLD | 0.31 | BUY_OK | - | OPEN | - |
| 2026-12-29 | ENRD | 0.52 | DONT_BUY | - | OPEN | - |
| 2026-12-29 | CSAI | 0.37 | BUY_OK | - | OPEN | - |
| 2026-12-29 | BXBL | 0.28 | BUY_OK | - | OPEN | - |
| 2026-12-29 | AUC | 0.28 | BUY_OK | - | OPEN | - |
| 2026-12-29 | AMBX | 0.32 | BUY_OK | - | OPEN | - |
| 2026-12-29 | AHMA | 0.29 | BUY_OK | - | OPEN | - |
| 2026-12-28 | XRX | 0.32 | BUY_OK | - | OPEN | - |
| 2026-12-28 | UCAR | 0.42 | BUY_OK | - | OPEN | - |
| 2026-12-28 | TMDE | 0.35 | BUY_OK | - | OPEN | - |
| 2026-12-28 | SXTC | 0.69 | DONT_BUY | - | OPEN | - |
| 2026-12-28 | SPPL | 0.20 | BUY_OK | - | OPEN | - |
| 2026-12-28 | SNWV | 0.35 | BUY_OK | - | OPEN | - |
| 2026-12-28 | SCAG | 0.34 | BUY_OK | - | OPEN | - |
| 2026-12-28 | RPGL | 0.28 | BUY_OK | - | OPEN | - |
| 2026-12-28 | RFL | 0.25 | BUY_OK | - | OPEN | - |
| 2026-12-28 | NIVF | 0.70 | DONT_BUY | - | OPEN | - |
| 2026-12-28 | MWG | 0.26 | BUY_OK | - | OPEN | - |
| 2026-12-28 | MRNO | 0.33 | BUY_OK | - | OPEN | - |
| 2026-12-28 | GVAI | 0.26 | BUY_OK | - | OPEN | - |
| 2026-12-28 | FLX | 0.21 | BUY_OK | - | OPEN | - |
| 2026-12-28 | FFR | 0.33 | BUY_OK | - | OPEN | - |
| 2026-12-28 | ENRD | 0.49 | DONT_BUY | - | OPEN | - |
| 2026-12-28 | CTW | 0.40 | BUY_OK | - | OPEN | - |
| 2026-12-28 | COOT | 0.37 | BUY_OK | - | OPEN | - |
| 2026-12-28 | BODI | 0.45 | BUY_OK | - | OPEN | - |
| 2026-12-28 | BDAI | 0.48 | DONT_BUY | - | OPEN | - |
| 2026-12-24 | WNW | 0.29 | BUY_OK | - | OPEN | - |
| 2026-12-24 | TEAD | 0.40 | BUY_OK | - | OPEN | - |
| 2026-12-24 | TAOP | 0.33 | BUY_OK | - | OPEN | - |
| 2026-12-24 | SGLY | 0.46 | DONT_BUY | - | OPEN | - |
| 2026-12-24 | RGP | 0.22 | BUY_OK | - | OPEN | - |
| 2026-12-24 | RFL | 0.21 | BUY_OK | - | OPEN | - |
| 2026-12-24 | REBN | 0.33 | BUY_OK | - | OPEN | - |
| 2026-12-24 | NUCL | 0.32 | BUY_OK | - | OPEN | - |
| 2026-12-24 | MWYN | 0.33 | BUY_OK | - | OPEN | - |
| 2026-12-24 | LGVN | 0.30 | BUY_OK | - | OPEN | - |
| 2026-12-24 | JUNS | 0.51 | DONT_BUY | - | OPEN | - |
| 2026-12-24 | JDZG | 0.64 | DONT_BUY | - | OPEN | - |
| 2026-12-24 | FBLG | 0.24 | BUY_OK | - | OPEN | - |
| 2026-12-24 | CLRB | 0.35 | BUY_OK | - | OPEN | - |
| 2026-12-24 | CBUS | 0.23 | BUY_OK | - | OPEN | - |
| 2026-12-24 | BQ | 0.31 | BUY_OK | - | OPEN | - |
| 2026-12-24 | AXNX | 0.49 | DONT_BUY | - | OPEN | - |
| 2026-12-23 | VBIO | 0.36 | BUY_OK | - | OPEN | - |
| 2026-12-23 | SOC | 0.30 | BUY_OK | - | OPEN | - |
| 2026-12-23 | SIF | 0.18 | BUY_OK | - | OPEN | - |
| 2026-12-23 | NCI | 0.59 | DONT_BUY | - | OPEN | - |
| 2026-12-23 | MDXH | 0.32 | BUY_OK | - | OPEN | - |
| 2026-12-23 | LIQT | 0.28 | BUY_OK | - | OPEN | - |
| 2026-12-23 | LGO | 0.31 | BUY_OK | - | OPEN | - |
| 2026-12-23 | LBGJ | 0.40 | BUY_OK | - | OPEN | - |
| 2026-12-23 | JUNS | 0.61 | DONT_BUY | - | OPEN | - |
| 2026-12-23 | JDZG | 0.63 | DONT_BUY | - | OPEN | - |
| 2026-12-23 | HTCR | 0.54 | DONT_BUY | - | OPEN | - |
| 2026-12-23 | HIHO | 0.26 | BUY_OK | - | OPEN | - |
| 2026-12-23 | GRSD | 0.32 | BUY_OK | - | OPEN | - |
| 2026-12-23 | GPRO | 0.37 | BUY_OK | - | OPEN | - |
| 2026-12-23 | EHGO | 0.46 | BUY_OK | - | OPEN | - |
| 2026-12-23 | DFSC | 0.28 | BUY_OK | - | OPEN | - |
| 2026-12-23 | DAVA | 0.21 | BUY_OK | - | OPEN | - |
| 2026-12-23 | CSAI | 0.45 | BUY_OK | - | OPEN | - |
| 2026-12-23 | CPHI | 0.30 | BUY_OK | - | OPEN | - |
| 2026-12-23 | CLRO | 0.37 | BUY_OK | - | OPEN | - |
| 2026-12-23 | CIGL | 0.37 | BUY_OK | - | OPEN | - |
| 2026-12-23 | CELU | 0.29 | BUY_OK | - | OPEN | - |
| 2026-12-23 | AVXL | 0.21 | BUY_OK | - | OPEN | - |
| 2026-12-23 | ATCX | 0.34 | BUY_OK | - | OPEN | - |
| 2026-12-23 | ARMP | 0.19 | BUY_OK | - | OPEN | - |
| 2026-12-23 | AOMC | 0.25 | BUY_OK | - | OPEN | - |
| 2026-12-23 | ALOY | 0.21 | BUY_OK | - | OPEN | - |
| 2026-12-22 | ZBAO | 0.63 | DONT_BUY | - | TRADED | -21.74% |
| 2026-12-22 | VBIO | 0.36 | BUY_OK | - | TRADED | -28.81% |
| 2026-12-22 | UAMY | 0.21 | BUY_OK | - | TRADED | -6.57% |
| 2026-12-22 | SOC | 0.31 | BUY_OK | - | TRADED | -5.45% |
| 2026-12-22 | SNES | 0.21 | BUY_OK | - | TRADED | -6.02% |
| 2026-12-22 | SIF | 0.22 | BUY_OK | - | TRADED | -0.29% |
| 2026-12-22 | NCI | 0.61 | DONT_BUY | - | TRADED | -53.76% |
| 2026-12-22 | NAMI | 0.25 | BUY_OK | - | TRADED | -18.57% |
| 2026-12-22 | KLXE | 0.25 | BUY_OK | - | TRADED | -7.13% |
| 2026-12-22 | JUNS | 0.70 | DONT_BUY | - | TRADED | +13.35% |
| 2026-12-22 | HAIN | 0.31 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-22 | FRGT | 0.67 | DONT_BUY | - | TRADED | -32.84% |
| 2026-12-22 | FLD | 0.31 | BUY_OK | - | TRADED | +116.17% |
| 2026-12-22 | DFSC | 0.24 | BUY_OK | - | TRADED | +71.43% |
| 2026-12-22 | DAVA | 0.23 | BUY_OK | - | TRADED | +11.30% |
| 2026-12-22 | CPHI | 0.43 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-22 | CELU | 0.32 | BUY_OK | - | TRADED | +18.40% |
| 2026-12-22 | AIMD | 0.31 | BUY_OK | - | TRADED | -21.84% |
| 2026-12-22 | AATD | 0.48 | DONT_BUY | - | TRADED | +3.86% |
| 2026-12-21 | XRX | 0.32 | BUY_OK | - | TRADED | +11.17% |
| 2026-12-21 | WTF | 0.31 | BUY_OK | - | TRADED | +286.86% |
| 2026-12-21 | VRAX | 0.38 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-21 | SANA | 0.17 | BUY_OK | - | TRADED | -22.12% |
| 2026-12-21 | QNME | 0.48 | DONT_BUY | - | TRADED | -21.22% |
| 2026-12-21 | PWCM | 0.55 | DONT_BUY | - | TRADED | -8.92% |
| 2026-12-21 | POWB | 0.36 | BUY_OK | - | TRADED | -43.82% |
| 2026-12-21 | OXBR | 0.40 | BUY_OK | - | TRADED | +2.78% |
| 2026-12-21 | OLB | 0.56 | DONT_BUY | - | TRADED | -20.01% |
| 2026-12-21 | MYND | 0.26 | BUY_OK | - | TRADED | +2.12% |
| 2026-12-21 | MODD | 0.22 | BUY_OK | - | TRADED | -17.53% |
| 2026-12-21 | MEGL | 0.45 | BUY_OK | - | TRADED | -13.09% |
| 2026-12-21 | LXEH | 0.30 | BUY_OK | - | TRADED | -44.37% |
| 2026-12-21 | KITT | 0.42 | BUY_OK | - | TRADED | -18.26% |
| 2026-12-21 | KAPA | 0.47 | DONT_BUY | - | TRADED | +22.48% |
| 2026-12-21 | JOB | 0.24 | BUY_OK | - | TRADED | +6.79% |
| 2026-12-21 | JAGX | 0.59 | DONT_BUY | - | TRADED | -22.44% |
| 2026-12-21 | INVZ | 0.36 | BUY_OK | - | TRADED | -12.48% |
| 2026-12-21 | GRSD | 0.24 | BUY_OK | - | TRADED | +6.47% |
| 2026-12-21 | GOVX | 0.57 | DONT_BUY | - | TRADED | -16.95% |
| 2026-12-21 | EUDA | 0.31 | BUY_OK | - | TRADED | -26.80% |
| 2026-12-21 | DPU | 0.34 | BUY_OK | - | TRADED | -36.94% |
| 2026-12-21 | DOGZ | 0.27 | BUY_OK | - | TRADED | -26.85% |
| 2026-12-21 | DGNX | 0.24 | BUY_OK | - | TRADED | +9.74% |
| 2026-12-21 | CURX | 0.34 | BUY_OK | - | TRADED | -29.86% |
| 2026-12-21 | CSBR | 0.35 | BUY_OK | - | TRADED | -19.91% |
| 2026-12-21 | CSAI | 0.48 | DONT_BUY | - | TRADED | +80.06% |
| 2026-12-21 | CDT | 0.76 | DONT_BUY | - | TRADED | -69.74% |
| 2026-12-21 | CARS | 0.14 | BUY_OK | - | TRADED | +0.11% |
| 2026-12-21 | BUUU | 0.25 | BUY_OK | - | TRADED | +30.08% |
| 2026-12-21 | ATPC | 0.33 | BUY_OK | - | TRADED | -23.53% |
| 2026-12-21 | AMOD | 0.68 | DONT_BUY | - | UNRESOLVABLE | - |
| 2026-12-18 | ZJYL | 0.16 | BUY_OK | - | TRADED | +3.95% |
| 2026-12-18 | ZDGE | 0.19 | BUY_OK | - | TRADED | -5.26% |
| 2026-12-18 | YSS | 0.25 | BUY_OK | - | TRADED | -0.50% |
| 2026-12-18 | TVGN | 0.23 | BUY_OK | - | TRADED | -38.59% |
| 2026-12-18 | TRVG | 0.13 | BUY_OK | - | TRADED | +7.35% |
| 2026-12-18 | TKLF | 0.19 | BUY_OK | - | TRADED | -12.00% |
| 2026-12-18 | PODC | 0.23 | BUY_OK | - | TRADED | -3.33% |
| 2026-12-18 | PASW | 0.46 | BUY_OK | - | TRADED | +3.95% |
| 2026-12-18 | PARA | 0.57 | DONT_BUY | - | TRADED | -4.15% |
| 2026-12-18 | NWCL | 0.30 | BUY_OK | - | TRADED | +1.20% |
| 2026-12-18 | MOBX | 0.41 | BUY_OK | - | TRADED | -21.26% |
| 2026-12-18 | JUNS | 0.60 | DONT_BUY | - | TRADED | +82.06% |
| 2026-12-18 | JLHL | 0.20 | BUY_OK | - | TRADED | -24.49% |
| 2026-12-18 | HIT | 0.26 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-18 | FXHO | 0.30 | BUY_OK | - | TRADED | -53.56% |
| 2026-12-18 | EUDA | 0.28 | BUY_OK | - | TRADED | -6.41% |
| 2026-12-18 | CVRX | 0.27 | BUY_OK | - | TRADED | -11.63% |
| 2026-12-18 | CITR | 0.29 | BUY_OK | - | TRADED | -21.58% |
| 2026-12-18 | CGTL | 0.49 | DONT_BUY | - | TRADED | -1.00% |
| 2026-12-18 | CABO | 0.43 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-18 | BGLC | 0.33 | BUY_OK | - | TRADED | +23.03% |
| 2026-12-18 | BGDE | 0.29 | BUY_OK | - | TRADED | -23.79% |
| 2026-12-18 | BESS | 0.28 | BUY_OK | - | TRADED | -15.39% |
| 2026-12-18 | BDRX | 0.32 | BUY_OK | - | TRADED | -30.83% |
| 2026-12-18 | ARAI | 0.39 | BUY_OK | - | TRADED | -5.95% |
| 2026-12-18 | AIFC | 0.36 | BUY_OK | - | TRADED | -32.19% |
| 2026-12-11 | ZSQR | 0.24 | BUY_OK | - | TRADED | +7.90% |
| 2026-12-11 | XTLB | 0.31 | BUY_OK | - | TRADED | -25.75% |
| 2026-12-11 | VEEA | 0.27 | BUY_OK | - | TRADED | -20.33% |
| 2026-12-11 | TANH | 0.19 | BUY_OK | - | TRADED | -31.02% |
| 2026-12-11 | SFIX | 0.20 | BUY_OK | - | TRADED | +1.56% |
| 2026-12-11 | RMSG | 0.30 | BUY_OK | - | TRADED | -44.10% |
| 2026-12-11 | PSIG | 0.23 | BUY_OK | - | TRADED | -9.62% |
| 2026-12-11 | PMEC | 0.18 | BUY_OK | - | TRADED | -17.23% |
| 2026-12-11 | PASW | 0.39 | BUY_OK | - | TRADED | -6.12% |
| 2026-12-11 | LZMH | 0.25 | BUY_OK | - | TRADED | -2.76% |
| 2026-12-11 | HPAI | 0.50 | DONT_BUY | - | TRADED | +33.30% |
| 2026-12-11 | GVH | 0.30 | BUY_OK | - | TRADED | -29.37% |
| 2026-12-11 | GNLN | 0.44 | BUY_OK | - | TRADED | -30.60% |
| 2026-12-11 | FISN | 0.29 | BUY_OK | - | TRADED | -15.59% |
| 2026-12-11 | ELPW | 0.40 | BUY_OK | - | TRADED | -14.31% |
| 2026-12-11 | CABO | 0.44 | BUY_OK | - | TRADED | -16.17% |
| 2026-12-11 | BLIV | 0.20 | BUY_OK | - | TRADED | -0.73% |
| 2026-12-11 | AUC | 0.15 | BUY_OK | - | TRADED | -43.75% |
| 2026-12-11 | AIIO | 0.30 | BUY_OK | - | TRADED | +0.25% |
| 2026-12-10 | YXT | 0.45 | BUY_OK | - | TRADED | -7.04% |
| 2026-12-10 | YSXT | 0.40 | BUY_OK | - | TRADED | -80.85% |
| 2026-12-10 | YDKG | 0.18 | BUY_OK | - | TRADED | -5.09% |
| 2026-12-10 | VNDA | 0.18 | BUY_OK | - | TRADED | -9.87% |
| 2026-12-10 | TOPP | 0.39 | BUY_OK | - | TRADED | -43.32% |
| 2026-12-10 | SPWR | 0.32 | BUY_OK | - | TRADED | -6.28% |
| 2026-12-10 | PDC | 0.44 | BUY_OK | - | TRADED | -29.38% |
| 2026-12-10 | OLOX | 0.43 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-10 | NXL | 0.51 | DONT_BUY | - | TRADED | -50.00% |
| 2026-12-10 | NCT | 0.50 | DONT_BUY | - | TRADED | +30.08% |
| 2026-12-10 | LICN | 0.61 | DONT_BUY | - | TRADED | -30.27% |
| 2026-12-10 | JZ | 0.38 | BUY_OK | - | TRADED | -41.22% |
| 2026-12-10 | JUNS | 0.47 | DONT_BUY | - | TRADED | +234.42% |
| 2026-12-10 | HDRN | 0.47 | DONT_BUY | - | TRADED | -33.24% |
| 2026-12-10 | CNEY | 0.59 | DONT_BUY | - | TRADED | +38.30% |
| 2026-12-10 | AXG | 0.54 | DONT_BUY | - | TRADED | -38.75% |
| 2026-12-10 | AURE | 0.26 | BUY_OK | - | TRADED | +23.60% |
| 2026-12-10 | APUS | 0.36 | BUY_OK | - | TRADED | -35.01% |
| 2026-12-10 | AIOK | 0.36 | BUY_OK | - | TRADED | +11.89% |
| 2026-12-09 | XHG | 0.46 | BUY_OK | - | TRADED | -96.14% |
| 2026-12-09 | TRLN | 0.20 | BUY_OK | - | TRADED | +0.76% |
| 2026-12-09 | TOPP | 0.32 | BUY_OK | - | TRADED | -12.22% |
| 2026-12-09 | TGE | 0.41 | BUY_OK | - | TRADED | -1.69% |
| 2026-12-09 | TANH | 0.22 | BUY_OK | - | TRADED | +49.72% |
| 2026-12-09 | RENX | 0.28 | BUY_OK | - | TRADED | -23.55% |
| 2026-12-09 | PRZO | 0.32 | BUY_OK | - | TRADED | -49.09% |
| 2026-12-09 | NUS | 0.15 | BUY_OK | - | TRADED | +0.87% |
| 2026-12-09 | MOBX | 0.42 | BUY_OK | - | TRADED | -48.10% |
| 2026-12-09 | MBX | 0.18 | BUY_OK | - | TRADED | +1.55% |
| 2026-12-09 | FFAI | 0.47 | DONT_BUY | - | UNRESOLVABLE | - |
| 2026-12-09 | FAMI | 0.32 | BUY_OK | - | TRADED | +0.39% |
| 2026-12-09 | ESLA | 0.23 | BUY_OK | - | TRADED | +51.12% |
| 2026-12-09 | DTSS | 0.24 | BUY_OK | - | TRADED | +14.34% |
| 2026-12-09 | BNKK | 0.29 | BUY_OK | - | TRADED | +57.69% |
| 2026-12-09 | BNAI | 0.18 | BUY_OK | - | TRADED | -4.68% |
| 2026-12-09 | AVAV | 0.13 | BUY_OK | - | TRADED | -4.45% |
| 2026-12-08 | SPWR | 0.32 | BUY_OK | - | TRADED | -18.11% |
| 2026-12-08 | RPGL | 0.40 | BUY_OK | - | TRADED | +142.83% |
| 2026-12-08 | RAYA | 0.33 | BUY_OK | - | TRADED | +8.09% |
| 2026-12-08 | MYSE | 0.35 | BUY_OK | - | TRADED | -57.91% |
| 2026-12-08 | MYND | 0.27 | BUY_OK | - | TRADED | -41.32% |
| 2026-12-08 | LANV | 0.22 | BUY_OK | - | TRADED | +59.31% |
| 2026-12-08 | JZ | 0.38 | BUY_OK | - | TRADED | +12.20% |
| 2026-12-08 | IMCC | 0.45 | BUY_OK | - | TRADED | -15.44% |
| 2026-12-08 | FAMI | 0.45 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-08 | ENLV | 0.29 | BUY_OK | - | TRADED | -60.74% |
| 2026-12-08 | CRE | 0.22 | BUY_OK | - | TRADED | -13.29% |
| 2026-12-08 | CIGL | 0.34 | BUY_OK | - | TRADED | -26.68% |
| 2026-12-08 | AUID | 0.33 | BUY_OK | - | TRADED | -45.73% |
| 2026-12-08 | ALPS | 0.41 | BUY_OK | - | TRADED | +9.52% |
| 2026-12-08 | AIAI | 0.45 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-07 | ZYN | 0.21 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-07 | XTND | 0.23 | BUY_OK | - | TRADED | +14.57% |
| 2026-12-07 | WFF | 0.62 | DONT_BUY | - | UNRESOLVABLE | - |
| 2026-12-07 | UZX | 0.33 | BUY_OK | - | TRADED | +12.95% |
| 2026-12-07 | TWG | 0.59 | DONT_BUY | - | TRADED | -48.42% |
| 2026-12-07 | REED | 0.23 | BUY_OK | - | TRADED | +58.22% |
| 2026-12-07 | POAS | 0.38 | BUY_OK | - | TRADED | -14.67% |
| 2026-12-07 | OPNW | 0.65 | DONT_BUY | - | TRADED | -33.36% |
| 2026-12-07 | MWG | 0.23 | BUY_OK | - | TRADED | -7.65% |
| 2026-12-07 | MOD | 0.12 | BUY_OK | - | TRADED | +30.77% |
| 2026-12-07 | KXIN | 0.17 | BUY_OK | - | TRADED | -26.94% |
| 2026-12-07 | JLHL | 0.37 | BUY_OK | - | TRADED | -3.93% |
| 2026-12-07 | IZM | 0.23 | BUY_OK | - | TRADED | +148.65% |
| 2026-12-07 | ICCM | 0.27 | BUY_OK | - | TRADED | -42.50% |
| 2026-12-07 | FVN | 0.22 | BUY_OK | - | TRADED | -20.95% |
| 2026-12-07 | ELRY | 0.18 | BUY_OK | - | TRADED | -34.28% |
| 2026-12-07 | CHGA | 0.46 | DONT_BUY | - | TRADED | -23.84% |
| 2026-12-07 | BDMD | 0.49 | DONT_BUY | - | UNRESOLVABLE | - |
| 2026-12-07 | AGXI | 0.25 | BUY_OK | - | TRADED | -91.03% |
| 2026-12-04 | VAI | 0.22 | BUY_OK | - | TRADED | -7.49% |
| 2026-12-04 | UZX | 0.34 | BUY_OK | - | TRADED | +45.87% |
| 2026-12-04 | SPWR | 0.30 | BUY_OK | - | TRADED | +58.29% |
| 2026-12-04 | POLA | 0.46 | DONT_BUY | - | UNRESOLVABLE | - |
| 2026-12-04 | NCI | 0.52 | DONT_BUY | - | TRADED | +7.01% |
| 2026-12-04 | JAGX | 0.50 | DONT_BUY | - | TRADED | -15.84% |
| 2026-12-04 | GSIW | 0.34 | BUY_OK | - | TRADED | -21.29% |
| 2026-12-04 | GOVX | 0.47 | DONT_BUY | - | TRADED | -38.12% |
| 2026-12-04 | FGL | 0.43 | BUY_OK | - | TRADED | -54.76% |
| 2026-12-04 | FDVS | 0.43 | BUY_OK | - | TRADED | +4.86% |
| 2026-12-04 | EVRL | 0.21 | BUY_OK | - | TRADED | -66.19% |
| 2026-12-04 | ELPW | 0.42 | BUY_OK | - | TRADED | -6.19% |
| 2026-12-04 | EHGO | 0.42 | BUY_OK | - | TRADED | -27.91% |
| 2026-12-04 | DPU | 0.18 | BUY_OK | - | TRADED | -40.13% |
| 2026-12-03 | WQEY | 0.23 | BUY_OK | - | TRADED | -12.98% |
| 2026-12-03 | SMX | 0.44 | BUY_OK | - | TRADED | -31.33% |
| 2026-12-03 | SLGB | 0.26 | BUY_OK | - | TRADED | -14.65% |
| 2026-12-03 | SGLY | 0.40 | BUY_OK | - | TRADED | -43.28% |
| 2026-12-03 | QXL | 0.23 | BUY_OK | - | TRADED | -35.46% |
| 2026-12-03 | QNC | 0.24 | BUY_OK | - | TRADED | -15.79% |
| 2026-12-03 | QCLS | 0.31 | BUY_OK | - | TRADED | -32.90% |
| 2026-12-03 | NTSK | 0.12 | BUY_OK | - | TRADED | -7.37% |
| 2026-12-03 | MVST | 0.20 | BUY_OK | - | TRADED | -44.47% |
| 2026-12-03 | LINK | 0.23 | BUY_OK | - | TRADED | -17.05% |
| 2026-12-03 | LICN | 0.54 | DONT_BUY | - | TRADED | -10.26% |
| 2026-12-03 | INV | 0.48 | DONT_BUY | - | UNRESOLVABLE | - |
| 2026-12-03 | GP | 0.34 | BUY_OK | - | TRADED | -45.20% |
| 2026-12-03 | GOVX | 0.38 | BUY_OK | - | TRADED | -51.59% |
| 2026-12-03 | GIXI | 0.26 | BUY_OK | - | TRADED | -11.30% |
| 2026-12-03 | FNUC | 0.25 | BUY_OK | - | TRADED | -27.67% |
| 2026-12-03 | FGL | 0.47 | DONT_BUY | - | TRADED | -34.57% |
| 2026-12-03 | EDBL | 0.32 | BUY_OK | - | TRADED | -49.18% |
| 2026-12-03 | CYAB | 0.46 | DONT_BUY | - | TRADED | -23.41% |
| 2026-12-03 | CCTG | 0.37 | BUY_OK | - | TRADED | +44.97% |
| 2026-12-03 | AUID | 0.38 | BUY_OK | - | TRADED | +0.76% |
| 2026-12-03 | ARQQ | 0.19 | BUY_OK | - | TRADED | -35.87% |
| 2026-12-02 | ZNB | 0.38 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-02 | VGAS | 0.37 | BUY_OK | - | TRADED | -52.58% |
| 2026-12-02 | TWG | 0.62 | DONT_BUY | - | TRADED | -45.36% |
| 2026-12-02 | TGEN | 0.27 | BUY_OK | - | TRADED | -29.94% |
| 2026-12-02 | SWAG | 0.20 | BUY_OK | - | TRADED | -11.86% |
| 2026-12-02 | RETO | 0.41 | BUY_OK | - | TRADED | -99.40% |
| 2026-12-02 | PAVM | 0.31 | BUY_OK | - | TRADED | -10.00% |
| 2026-12-02 | OXBR | 0.26 | BUY_OK | - | TRADED | -10.86% |
| 2026-12-02 | NCTY | 0.18 | BUY_OK | - | TRADED | -16.75% |
| 2026-12-02 | MPU | 0.22 | BUY_OK | - | TRADED | -35.77% |
| 2026-12-02 | LAES | 0.18 | BUY_OK | - | TRADED | -15.14% |
| 2026-12-02 | JEM | 0.37 | BUY_OK | - | TRADED | -96.79% |
| 2026-12-02 | GOVX | 0.36 | BUY_OK | - | TRADED | -35.70% |
| 2026-12-02 | GNS | 0.24 | BUY_OK | - | TRADED | -30.82% |
| 2026-12-02 | EZGO | 0.40 | BUY_OK | - | TRADED | +52.58% |
| 2026-12-02 | CIRC | 0.31 | BUY_OK | - | TRADED | -40.65% |
| 2026-12-02 | BYAH | 0.34 | BUY_OK | - | TRADED | -49.87% |
| 2026-12-02 | BTQ | 0.19 | BUY_OK | - | TRADED | -32.25% |
| 2026-12-02 | BFRG | 0.23 | BUY_OK | - | TRADED | -37.24% |
| 2026-12-02 | ASPI | 0.16 | BUY_OK | - | TRADED | +18.46% |
| 2026-12-02 | ANPA | 0.28 | BUY_OK | - | TRADED | -6.16% |
| 2026-12-02 | AIXI | 0.35 | BUY_OK | - | TRADED | -21.37% |
| 2026-12-02 | AGXI | 0.17 | BUY_OK | - | TRADED | -13.95% |
| 2026-12-01 | YOUL | 0.29 | BUY_OK | - | TRADED | -37.30% |
| 2026-12-01 | XHLD | 0.38 | BUY_OK | - | TRADED | -3.56% |
| 2026-12-01 | XCUR | 0.19 | BUY_OK | - | TRADED | -50.73% |
| 2026-12-01 | TRUG | 0.50 | DONT_BUY | - | TRADED | -49.42% |
| 2026-12-01 | TPST | 0.25 | BUY_OK | - | TRADED | -33.07% |
| 2026-12-01 | TDIC | 0.27 | BUY_OK | - | TRADED | -23.70% |
| 2026-12-01 | STEM | 0.27 | BUY_OK | - | TRADED | -35.97% |
| 2026-12-01 | SRFM | 0.27 | BUY_OK | - | TRADED | -39.83% |
| 2026-12-01 | SMX | 0.52 | DONT_BUY | - | TRADED | +25.43% |
| 2026-12-01 | SLXN | 0.34 | BUY_OK | - | TRADED | +10.06% |
| 2026-12-01 | SLGL | 0.16 | BUY_OK | - | TRADED | -14.99% |
| 2026-12-01 | SCLX | 0.19 | BUY_OK | - | TRADED | -21.18% |
| 2026-12-01 | PRFX | 0.19 | BUY_OK | - | TRADED | -7.36% |
| 2026-12-01 | PLUT | 0.19 | BUY_OK | - | TRADED | -23.33% |
| 2026-12-01 | OMH | 0.41 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-12-01 | NIPG | 0.23 | BUY_OK | - | TRADED | -47.46% |
| 2026-12-01 | LOOP | 0.21 | BUY_OK | - | TRADED | -21.45% |
| 2026-12-01 | LICN | 0.64 | DONT_BUY | - | TRADED | -3.81% |
| 2026-12-01 | LGCL | 0.43 | BUY_OK | - | TRADED | -29.38% |
| 2026-12-01 | JEM | 0.66 | DONT_BUY | - | TRADED | -97.18% |
| 2026-12-01 | INHD | 0.24 | BUY_OK | - | TRADED | -31.75% |
| 2026-12-01 | IBG | 0.18 | BUY_OK | - | TRADED | +12.03% |
| 2026-12-01 | HDRN | 0.28 | BUY_OK | - | TRADED | -37.29% |
| 2026-12-01 | GLAS | 0.21 | BUY_OK | - | TRADED | -10.04% |
| 2026-12-01 | FNUC | 0.18 | BUY_OK | - | TRADED | -4.56% |
| 2026-12-01 | EMAT | 0.19 | BUY_OK | - | TRADED | -41.68% |
| 2026-12-01 | ELPW | 0.31 | BUY_OK | - | TRADED | +3.09% |
| 2026-12-01 | DRUG | 0.20 | BUY_OK | - | TRADED | +3.42% |
| 2026-12-01 | DEFT | 0.16 | BUY_OK | - | TRADED | -24.99% |
| 2026-12-01 | CRIS | 0.47 | DONT_BUY | - | TRADED | +33.52% |
| 2026-12-01 | CETX | 0.19 | BUY_OK | - | TRADED | -46.54% |
| 2026-12-01 | BNAI | 0.20 | BUY_OK | - | TRADED | -3.65% |
| 2026-12-01 | BIAF | 0.31 | BUY_OK | - | TRADED | -30.53% |
| 2026-12-01 | ARAY | 0.28 | BUY_OK | - | TRADED | -18.36% |
| 2026-12-01 | AMBR | 0.16 | BUY_OK | - | TRADED | -37.74% |
| 2026-12-01 | AIRI | 0.16 | BUY_OK | - | TRADED | -1.70% |
| 2026-12-01 | AIOS | 0.21 | BUY_OK | - | TRADED | -16.01% |
| 2026-12-01 | ADGM | 0.31 | BUY_OK | - | TRADED | +5.23% |
| 2026-12-01 | ABTC | 0.16 | BUY_OK | - | TRADED | -1.90% |
| 2026-11-30 | XELB | 0.20 | BUY_OK | - | TRADED | -16.84% |
| 2026-11-30 | WKHS | 0.16 | BUY_OK | - | TRADED | -12.42% |
| 2026-11-30 | WHLR | 0.53 | DONT_BUY | - | TRADED | -54.10% |
| 2026-11-30 | TOPS | 0.27 | BUY_OK | - | TRADED | -17.93% |
| 2026-11-30 | TLSA | 0.15 | BUY_OK | - | TRADED | -16.38% |
| 2026-11-30 | SMMT | 0.14 | BUY_OK | - | TRADED | +27.51% |
| 2026-11-30 | SLGL | 0.37 | BUY_OK | - | TRADED | +8.59% |
| 2026-11-30 | RETO | 0.45 | BUY_OK | - | TRADED | -98.54% |
| 2026-11-30 | QUCY | 0.25 | BUY_OK | - | TRADED | -6.39% |
| 2026-11-30 | PWCM | 0.22 | BUY_OK | - | TRADED | -18.21% |
| 2026-11-30 | NIVF | 0.76 | DONT_BUY | - | TRADED | -69.91% |
| 2026-11-30 | NIPG | 0.26 | BUY_OK | - | TRADED | -18.05% |
| 2026-11-30 | MNDR | 0.23 | BUY_OK | - | TRADED | -34.14% |
| 2026-11-30 | MCRP | 0.17 | BUY_OK | - | TRADED | -14.47% |
| 2026-11-30 | LICN | 0.59 | DONT_BUY | - | TRADED | -6.03% |
| 2026-11-30 | KPRX | 0.20 | BUY_OK | - | TRADED | -14.08% |
| 2026-11-30 | HCAI | 0.53 | DONT_BUY | - | TRADED | -7.09% |
| 2026-11-30 | EPSM | 0.17 | BUY_OK | - | TRADED | -20.67% |
| 2026-11-30 | DTCX | 0.17 | BUY_OK | - | TRADED | -8.63% |
| 2026-11-30 | DOGZ | 0.19 | BUY_OK | - | TRADED | +31.94% |
| 2026-11-30 | DDC | 0.21 | BUY_OK | - | TRADED | +3.95% |
| 2026-11-30 | DAVA | 0.15 | BUY_OK | - | TRADED | -23.23% |
| 2026-11-30 | CNTY | 0.22 | BUY_OK | - | TRADED | -4.44% |
| 2026-11-30 | CIRC | 0.27 | BUY_OK | - | TRADED | -0.87% |
| 2026-11-30 | CIGL | 0.22 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-30 | CBIO | 0.18 | BUY_OK | - | TRADED | +7.25% |
| 2026-11-30 | CABO | 0.25 | BUY_OK | - | TRADED | -41.28% |
| 2026-11-30 | BTQ | 0.16 | BUY_OK | - | TRADED | +20.62% |
| 2026-11-30 | BGL | 0.26 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-30 | APUS | 0.27 | BUY_OK | - | TRADED | -22.04% |
| 2026-11-30 | AIRS | 0.15 | BUY_OK | - | TRADED | +1.35% |
| 2026-11-30 | AEI | 0.23 | BUY_OK | - | TRADED | -23.58% |
| 2026-11-27 | YAAS | 0.47 | DONT_BUY | - | TRADED | +21.44% |
| 2026-11-27 | XCUR | 0.25 | BUY_OK | - | TRADED | -21.98% |
| 2026-11-27 | WXM | 0.26 | BUY_OK | - | TRADED | -42.66% |
| 2026-11-27 | UFG | 0.24 | BUY_OK | - | TRADED | -47.47% |
| 2026-11-27 | SPRC | 0.60 | DONT_BUY | - | TRADED | -30.35% |
| 2026-11-27 | SIDU | 0.17 | BUY_OK | - | TRADED | -4.19% |
| 2026-11-27 | SGLY | 0.55 | DONT_BUY | - | TRADED | -1.99% |
| 2026-11-27 | SCLX | 0.24 | BUY_OK | - | TRADED | +31.04% |
| 2026-11-27 | RETO | 0.42 | BUY_OK | - | TRADED | -96.59% |
| 2026-11-27 | RAYA | 0.21 | BUY_OK | - | TRADED | -25.62% |
| 2026-11-27 | POM | 0.27 | BUY_OK | - | TRADED | -33.86% |
| 2026-11-27 | PDC | 0.16 | BUY_OK | - | TRADED | -38.92% |
| 2026-11-27 | NXAT | 0.31 | BUY_OK | - | TRADED | -59.27% |
| 2026-11-27 | MPU | 0.23 | BUY_OK | - | TRADED | +4.98% |
| 2026-11-27 | MNDR | 0.22 | BUY_OK | - | TRADED | -26.12% |
| 2026-11-27 | LOT | 0.21 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-27 | KIDZ | 0.22 | BUY_OK | - | TRADED | -37.34% |
| 2026-11-27 | HUDI | 0.38 | BUY_OK | - | TRADED | +5.53% |
| 2026-11-27 | GOVX | 0.37 | BUY_OK | - | TRADED | +91.40% |
| 2026-11-27 | GMEX | 0.52 | DONT_BUY | - | TRADED | -29.47% |
| 2026-11-27 | FOFO | 0.25 | BUY_OK | - | TRADED | -0.13% |
| 2026-11-27 | FISN | 0.19 | BUY_OK | - | TRADED | -19.45% |
| 2026-11-27 | ECX | 0.11 | BUY_OK | - | TRADED | +7.24% |
| 2026-11-27 | DOGZ | 0.22 | BUY_OK | - | TRADED | +87.12% |
| 2026-11-27 | DCX | 0.55 | DONT_BUY | - | TRADED | -78.39% |
| 2026-11-27 | BBCI | 0.29 | BUY_OK | - | TRADED | +28.46% |
| 2026-11-27 | AMOD | 0.28 | BUY_OK | - | TRADED | -86.60% |
| 2026-11-27 | AIIO | 0.37 | BUY_OK | - | TRADED | +31.76% |
| 2026-11-27 | AEHL | 0.29 | BUY_OK | - | TRADED | -48.29% |
| 2026-11-25 | TRAW | 0.24 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-25 | TOPP | 0.21 | BUY_OK | - | TRADED | -35.55% |
| 2026-11-25 | TMCR | 0.22 | BUY_OK | - | TRADED | -18.22% |
| 2026-11-25 | SVRE | 0.28 | BUY_OK | - | TRADED | -34.75% |
| 2026-11-25 | SLSN | 0.18 | BUY_OK | - | TRADED | -10.64% |
| 2026-11-25 | RMTX | 0.43 | BUY_OK | - | TRADED | +42.16% |
| 2026-11-25 | RAYA | 0.38 | BUY_OK | - | TRADED | -37.23% |
| 2026-11-25 | RADX | 0.21 | BUY_OK | - | TRADED | -11.88% |
| 2026-11-25 | NXAT | 0.33 | BUY_OK | - | TRADED | -49.88% |
| 2026-11-25 | NRSN | 0.35 | BUY_OK | - | TRADED | -46.19% |
| 2026-11-25 | MWYN | 0.12 | BUY_OK | - | TRADED | -10.40% |
| 2026-11-25 | LONA | 0.25 | BUY_OK | - | TRADED | +5.17% |
| 2026-11-25 | KYNB | 0.23 | BUY_OK | - | TRADED | +16.50% |
| 2026-11-25 | JDZG | 0.61 | DONT_BUY | - | TRADED | +27.29% |
| 2026-11-25 | GLXG | 0.24 | BUY_OK | - | TRADED | -23.56% |
| 2026-11-25 | FNUC | 0.38 | BUY_OK | - | TRADED | +94.61% |
| 2026-11-25 | FCUV | 0.29 | BUY_OK | - | TRADED | -31.65% |
| 2026-11-25 | DKI | 0.53 | DONT_BUY | - | TRADED | -21.56% |
| 2026-11-25 | CURR | 0.18 | BUY_OK | - | TRADED | -3.77% |
| 2026-11-25 | CGTX | 0.18 | BUY_OK | - | TRADED | -8.78% |
| 2026-11-25 | BYAH | 0.31 | BUY_OK | - | TRADED | +76.62% |
| 2026-11-25 | BGLC | 0.30 | BUY_OK | - | TRADED | -23.87% |
| 2026-11-25 | BBCI | 0.32 | BUY_OK | - | TRADED | +71.52% |
| 2026-11-25 | ALGS | 0.23 | BUY_OK | - | TRADED | -15.70% |
| 2026-11-24 | TNYA | 0.14 | BUY_OK | - | TRADED | -5.92% |
| 2026-11-24 | SMXT | 0.16 | BUY_OK | - | TRADED | +89.58% |
| 2026-11-24 | RMSG | 0.22 | BUY_OK | - | TRADED | -9.32% |
| 2026-11-24 | RBNE | 0.34 | BUY_OK | - | TRADED | -36.90% |
| 2026-11-24 | PLAG | 0.30 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-24 | PARA | 0.37 | BUY_OK | - | TRADED | +2.17% |
| 2026-11-24 | ONFO | 0.51 | DONT_BUY | - | TRADED | -21.42% |
| 2026-11-24 | MTR | 0.20 | BUY_OK | - | TRADED | +18.44% |
| 2026-11-24 | LVWR | 0.26 | BUY_OK | - | TRADED | -12.33% |
| 2026-11-24 | LGHL | 0.45 | BUY_OK | - | TRADED | +4.50% |
| 2026-11-24 | JAGX | 0.65 | DONT_BUY | - | TRADED | -52.33% |
| 2026-11-24 | ISPC | 0.22 | BUY_OK | - | TRADED | -0.32% |
| 2026-11-24 | IBIO | 0.17 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-24 | GLXG | 0.27 | BUY_OK | - | TRADED | -1.00% |
| 2026-11-24 | GFAI | 0.26 | BUY_OK | - | TRADED | +55.25% |
| 2026-11-24 | FGL | 0.51 | DONT_BUY | - | TRADED | +84.39% |
| 2026-11-24 | EMBC | 0.14 | BUY_OK | - | TRADED | -9.40% |
| 2026-11-24 | CODX | 0.41 | BUY_OK | - | TRADED | -54.41% |
| 2026-11-24 | CD | 0.13 | BUY_OK | - | TRADED | -20.02% |
| 2026-11-24 | CCTG | 0.20 | BUY_OK | - | TRADED | +177.33% |
| 2026-11-24 | BENF | 0.25 | BUY_OK | - | TRADED | -25.60% |
| 2026-11-24 | BDRX | 0.28 | BUY_OK | - | TRADED | -1.00% |
| 2026-11-24 | APUS | 0.24 | BUY_OK | - | TRADED | +7.72% |
| 2026-11-24 | ALXO | 0.12 | BUY_OK | - | TRADED | -2.96% |
| 2026-11-24 | ALTG | 0.13 | BUY_OK | - | TRADED | +24.54% |
| 2026-11-24 | ALDX | 0.19 | BUY_OK | - | TRADED | -14.44% |
| 2026-11-24 | AKAN | 0.42 | BUY_OK | - | TRADED | -41.44% |
| 2026-11-23 | ZSQR | 0.20 | BUY_OK | - | TRADED | -16.23% |
| 2026-11-23 | XCH | 0.19 | BUY_OK | - | TRADED | +75.99% |
| 2026-11-23 | VIVS | 0.28 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-23 | TOPP | 0.28 | BUY_OK | - | TRADED | -14.81% |
| 2026-11-23 | SRTM | 0.47 | DONT_BUY | - | TRADED | -78.05% |
| 2026-11-23 | SMTK | 0.23 | BUY_OK | - | TRADED | -15.14% |
| 2026-11-23 | SCWO | 0.14 | BUY_OK | - | TRADED | +0.35% |
| 2026-11-23 | SCAG | 0.24 | BUY_OK | - | TRADED | +38.29% |
| 2026-11-23 | RSSS | 0.08 | BUY_OK | - | TRADED | -0.68% |
| 2026-11-23 | RIME | 0.22 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-23 | PTHS | 0.17 | BUY_OK | - | TRADED | -2.66% |
| 2026-11-23 | PRFX | 0.15 | BUY_OK | - | TRADED | +91.85% |
| 2026-11-23 | PARA | 0.29 | BUY_OK | - | TRADED | +10.09% |
| 2026-11-23 | PAAI | 0.14 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-23 | OTLY | 0.16 | BUY_OK | - | TRADED | +12.52% |
| 2026-11-23 | NVDA | 0.08 | BUY_OK | - | TRADED | -4.74% |
| 2026-11-23 | MRM | 0.19 | BUY_OK | - | TRADED | +10.12% |
| 2026-11-23 | LSTA | 0.30 | BUY_OK | - | TRADED | +16.47% |
| 2026-11-23 | LINK | 0.22 | BUY_OK | - | TRADED | +2.93% |
| 2026-11-23 | KYMR | 0.11 | BUY_OK | - | TRADED | +10.94% |
| 2026-11-23 | ITP | 0.26 | BUY_OK | - | TRADED | -10.60% |
| 2026-11-23 | INTJ | 0.15 | BUY_OK | - | TRADED | +5.88% |
| 2026-11-23 | IMCC | 0.22 | BUY_OK | - | TRADED | -64.42% |
| 2026-11-23 | GRRR | 0.13 | BUY_OK | - | TRADED | +2.75% |
| 2026-11-23 | FFR | 0.15 | BUY_OK | - | TRADED | +11.51% |
| 2026-11-23 | DTSS | 0.18 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-23 | DCGO | 0.17 | BUY_OK | - | TRADED | -25.38% |
| 2026-11-23 | CYAB | 0.24 | BUY_OK | - | TRADED | -6.67% |
| 2026-11-23 | CUE | 0.10 | BUY_OK | - | TRADED | +61.97% |
| 2026-11-23 | CELU | 0.17 | BUY_OK | - | TRADED | +15.31% |
| 2026-11-23 | BYSI | 0.22 | BUY_OK | - | TRADED | +14.60% |
| 2026-11-23 | BUUU | 0.11 | BUY_OK | - | TRADED | -15.75% |
| 2026-11-23 | BNAI | 0.19 | BUY_OK | - | TRADED | +154.19% |
| 2026-11-23 | AUUD | 0.20 | BUY_OK | - | TRADED | +13.21% |
| 2026-11-23 | ALZN | 0.23 | BUY_OK | - | TRADED | +2.85% |
| 2026-11-23 | AEON | 0.21 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-20 | YOUL | 0.47 | DONT_BUY | - | TRADED | +68.44% |
| 2026-11-20 | RAYA | 0.41 | BUY_OK | - | TRADED | +11.40% |
| 2026-11-20 | NXAT | 0.40 | BUY_OK | - | TRADED | +65.68% |
| 2026-11-20 | NIXX | 0.31 | BUY_OK | - | TRADED | +17.20% |
| 2026-11-20 | MSS | 0.33 | BUY_OK | - | TRADED | -22.70% |
| 2026-11-20 | MEDS | 0.32 | BUY_OK | - | TRADED | -28.68% |
| 2026-11-20 | LVWR | 0.24 | BUY_OK | - | TRADED | +83.05% |
| 2026-11-20 | CIGL | 0.29 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-20 | BNAI | 0.25 | BUY_OK | - | TRADED | +369.42% |
| 2026-11-20 | AMCI | 0.43 | BUY_OK | - | TRADED | -1.85% |
| 2026-11-19 | ZKIN | 0.15 | BUY_OK | - | TRADED | -14.50% |
| 2026-11-19 | VIVS | 0.42 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-19 | SEAT | 0.21 | BUY_OK | - | TRADED | +14.41% |
| 2026-11-19 | RAYA | 0.30 | BUY_OK | - | TRADED | +1.54% |
| 2026-11-19 | POAS | 0.31 | BUY_OK | - | TRADED | -11.12% |
| 2026-11-19 | MRKR | 0.20 | BUY_OK | - | TRADED | -23.16% |
| 2026-11-19 | MPU | 0.28 | BUY_OK | - | TRADED | +64.56% |
| 2026-11-19 | LVWR | 0.21 | BUY_OK | - | TRADED | +137.45% |
| 2026-11-19 | HTCR | 0.27 | BUY_OK | - | TRADED | -18.54% |
| 2026-11-19 | ELOG | 0.21 | BUY_OK | - | TRADED | +55.76% |
| 2026-11-19 | BDMD | 0.52 | DONT_BUY | - | TRADED | +9.71% |
| 2026-11-19 | BAER | 0.26 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-18 | VWAV | 0.51 | DONT_BUY | - | TRADED | -95.16% |
| 2026-11-18 | SVRE | 0.31 | BUY_OK | - | TRADED | +38.75% |
| 2026-11-18 | SKYA | 0.19 | BUY_OK | - | TRADED | -57.22% |
| 2026-11-18 | NUR | 0.24 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-18 | MPU | 0.22 | BUY_OK | - | TRADED | +145.13% |
| 2026-11-18 | ICU | 0.24 | BUY_OK | - | TRADED | -16.15% |
| 2026-11-18 | HIHO | 0.19 | BUY_OK | - | TRADED | -33.03% |
| 2026-11-18 | CUE | 0.18 | BUY_OK | - | TRADED | +110.68% |
| 2026-11-18 | CLRO | 0.19 | BUY_OK | - | TRADED | -42.39% |
| 2026-11-18 | BTOC | 0.28 | BUY_OK | - | TRADED | -39.17% |
| 2026-11-18 | AZI | 0.21 | BUY_OK | - | TRADED | -53.11% |
| 2026-11-18 | ANPA | 0.20 | BUY_OK | - | TRADED | -35.50% |
| 2026-11-18 | AKAN | 0.32 | BUY_OK | - | TRADED | +36.87% |
| 2026-11-17 | VAI | 0.17 | BUY_OK | - | TRADED | -9.96% |
| 2026-11-17 | TGL | 0.23 | BUY_OK | - | TRADED | -31.72% |
| 2026-11-17 | SYPR | 0.10 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-17 | SMTK | 0.49 | DONT_BUY | - | UNRESOLVABLE | - |
| 2026-11-17 | SLS | 0.22 | BUY_OK | - | TRADED | -34.74% |
| 2026-11-17 | SGRX | 0.22 | BUY_OK | - | TRADED | -5.75% |
| 2026-11-17 | NCT | 0.61 | DONT_BUY | - | TRADED | -29.58% |
| 2026-11-17 | MPU | 0.23 | BUY_OK | - | TRADED | +100.70% |
| 2026-11-17 | KALA | 0.15 | BUY_OK | - | TRADED | -25.75% |
| 2026-11-17 | GP | 0.27 | BUY_OK | - | TRADED | -34.11% |
| 2026-11-17 | GLSI | 0.13 | BUY_OK | - | TRADED | +2.70% |
| 2026-11-17 | FRTT | 0.19 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-17 | DFSC | 0.25 | BUY_OK | - | TRADED | +0.01% |
| 2026-11-17 | CVKD | 0.16 | BUY_OK | - | TRADED | -20.91% |
| 2026-11-17 | AZI | 0.23 | BUY_OK | - | TRADED | -60.61% |
| 2026-11-17 | AYTU | 0.13 | BUY_OK | - | TRADED | +0.12% |
| 2026-11-16 | VIVK | 0.55 | DONT_BUY | - | TRADED | -39.73% |
| 2026-11-16 | TDTH | 0.28 | BUY_OK | - | TRADED | -65.38% |
| 2026-11-16 | HIHO | 0.22 | BUY_OK | - | TRADED | +7.32% |
| 2026-11-16 | GMM | 0.44 | BUY_OK | - | TRADED | +33.90% |
| 2026-11-16 | GDHG | 0.32 | BUY_OK | - | TRADED | -86.41% |
| 2026-11-16 | ETS | 0.13 | BUY_OK | - | TRADED | -15.85% |
| 2026-11-16 | CYAB | 0.29 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-16 | COSM | 0.26 | BUY_OK | - | TRADED | +1.00% |
| 2026-11-16 | CLRO | 0.31 | BUY_OK | - | TRADED | -4.31% |
| 2026-11-16 | BGIN | 0.18 | BUY_OK | - | TRADED | +7.87% |
| 2026-11-16 | AKAN | 0.31 | BUY_OK | - | TRADED | +170.48% |
| 2026-11-13 | ZBAO | 0.43 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-13 | VTSI | 0.13 | BUY_OK | - | TRADED | -0.77% |
| 2026-11-13 | TGHL | 0.16 | BUY_OK | - | TRADED | -54.80% |
| 2026-11-13 | SLSN | 0.15 | BUY_OK | - | TRADED | -3.50% |
| 2026-11-13 | SLND | 0.09 | BUY_OK | - | TRADED | -24.12% |
| 2026-11-13 | SHIM | 0.10 | BUY_OK | - | TRADED | -1.90% |
| 2026-11-13 | SHFS | 0.43 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-13 | SBC | 0.09 | BUY_OK | - | TRADED | -15.71% |
| 2026-11-13 | RAIN | 0.13 | BUY_OK | - | TRADED | -23.32% |
| 2026-11-13 | ONFO | 0.38 | BUY_OK | - | TRADED | -36.54% |
| 2026-11-13 | NMAX | 0.09 | BUY_OK | - | TRADED | -24.66% |
| 2026-11-13 | LFTO | 0.08 | BUY_OK | - | TRADED | -8.76% |
| 2026-11-13 | LFMD | 0.09 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-13 | FCUV | 0.34 | BUY_OK | - | TRADED | -33.90% |
| 2026-11-13 | FCDH | 0.14 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-13 | BKHA | 0.22 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-13 | BGIN | 0.14 | BUY_OK | - | TRADED | +40.95% |
| 2026-11-13 | AKAN | 0.28 | BUY_OK | - | TRADED | +33.03% |
| 2026-11-13 | AEI | 0.14 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-12 | XLAB | 0.28 | BUY_OK | - | TRADED | -42.50% |
| 2026-11-12 | TGHL | 0.17 | BUY_OK | - | TRADED | -49.70% |
| 2026-11-12 | TGEN | 0.14 | BUY_OK | - | TRADED | -30.38% |
| 2026-11-12 | RIME | 0.15 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-12 | POAS | 0.32 | BUY_OK | - | TRADED | -26.80% |
| 2026-11-12 | PLCE | 0.28 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-12 | PARA | 0.29 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-12 | ICMB | 0.16 | BUY_OK | - | TRADED | -15.37% |
| 2026-11-12 | GP | 0.25 | BUY_OK | - | TRADED | +176.28% |
| 2026-11-12 | DBGI | 0.35 | BUY_OK | - | TRADED | -8.01% |
| 2026-11-12 | BGIN | 0.16 | BUY_OK | - | TRADED | +88.22% |
| 2026-11-12 | ARAI | 0.33 | BUY_OK | - | TRADED | -46.99% |
| 2026-11-12 | AIMD | 0.22 | BUY_OK | - | TRADED | +27.11% |
| 2026-11-12 | ADXN | 0.19 | BUY_OK | - | TRADED | -27.68% |
| 2026-11-12 | ADVB | 0.17 | BUY_OK | - | TRADED | -48.63% |
| 2026-11-11 | WHLR | 0.41 | BUY_OK | - | TRADED | -39.23% |
| 2026-11-11 | TANH | 0.16 | BUY_OK | - | TRADED | +14.69% |
| 2026-11-11 | SLXN | 0.31 | BUY_OK | - | TRADED | -52.17% |
| 2026-11-11 | SHFS | 0.40 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-11 | SFWL | 0.14 | BUY_OK | - | TRADED | +6.37% |
| 2026-11-11 | SCKT | 0.17 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-11 | RKDA | 0.17 | BUY_OK | - | TRADED | -11.25% |
| 2026-11-11 | RETO | 0.37 | BUY_OK | - | TRADED | -26.17% |
| 2026-11-11 | REED | 0.08 | BUY_OK | - | TRADED | -18.70% |
| 2026-11-11 | OPTT | 0.25 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-11 | NWTG | 0.10 | BUY_OK | - | TRADED | -33.09% |
| 2026-11-11 | NCT | 0.25 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-11 | GOVX | 0.36 | BUY_OK | - | TRADED | -9.96% |
| 2026-11-11 | GEVO | 0.08 | BUY_OK | - | TRADED | -8.66% |
| 2026-11-11 | ELOG | 0.14 | BUY_OK | - | TRADED | +67.22% |
| 2026-11-11 | CANG | 0.14 | BUY_OK | - | TRADED | +7.53% |
| 2026-11-11 | BURU | 0.33 | BUY_OK | - | TRADED | -9.23% |
| 2026-11-11 | BSEM | 0.16 | BUY_OK | - | TRADED | -51.68% |
| 2026-11-11 | BGS | 0.08 | BUY_OK | - | TRADED | -9.36% |
| 2026-11-10 | ZIP | 0.11 | BUY_OK | - | TRADED | -1.54% |
| 2026-11-10 | TTEC | 0.15 | BUY_OK | - | TRADED | +27.35% |
| 2026-11-10 | TREO | 0.18 | BUY_OK | - | TRADED | -23.61% |
| 2026-11-10 | TANH | 0.30 | BUY_OK | - | TRADED | +27.59% |
| 2026-11-10 | SMX | 0.26 | BUY_OK | - | TRADED | -82.51% |
| 2026-11-10 | PXLW | 0.17 | BUY_OK | - | TRADED | -12.65% |
| 2026-11-10 | PEPG | 0.26 | BUY_OK | - | TRADED | -29.54% |
| 2026-11-10 | NNOX | 0.16 | BUY_OK | - | TRADED | -37.44% |
| 2026-11-10 | NCI | 0.33 | BUY_OK | - | TRADED | -34.08% |
| 2026-11-10 | MNDO | 0.16 | BUY_OK | - | TRADED | -0.21% |
| 2026-11-10 | MI | 0.31 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-10 | LGVN | 0.19 | BUY_OK | - | TRADED | -34.90% |
| 2026-11-10 | INLF | 0.49 | DONT_BUY | - | TRADED | -54.92% |
| 2026-11-10 | ESLA | 0.31 | BUY_OK | - | TRADED | -58.32% |
| 2026-11-10 | AACG | 0.18 | BUY_OK | - | TRADED | -28.22% |
| 2026-11-09 | XHLD | 0.34 | BUY_OK | - | TRADED | -15.06% |
| 2026-11-09 | WOK | 0.29 | BUY_OK | - | TRADED | -6.33% |
| 2026-11-09 | UG | 0.17 | BUY_OK | - | TRADED | -23.40% |
| 2026-11-09 | TVRD | 0.32 | BUY_OK | - | TRADED | -28.06% |
| 2026-11-09 | TOPS | 0.48 | DONT_BUY | - | TRADED | -22.03% |
| 2026-11-09 | TLS | 0.16 | BUY_OK | - | TRADED | -3.36% |
| 2026-11-09 | TANH | 0.36 | BUY_OK | - | TRADED | +152.51% |
| 2026-11-09 | OMH | 0.49 | DONT_BUY | - | TRADED | -83.56% |
| 2026-11-09 | NCPL | 0.21 | BUY_OK | - | TRADED | +29.63% |
| 2026-11-09 | MODD | 0.14 | BUY_OK | - | TRADED | -1.54% |
| 2026-11-09 | MF | 0.31 | BUY_OK | - | TRADED | +48.85% |
| 2026-11-09 | JZ | 0.32 | BUY_OK | - | TRADED | +4.39% |
| 2026-11-09 | INLF | 0.40 | BUY_OK | - | TRADED | +14.45% |
| 2026-11-09 | GPUS | 0.28 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-09 | GFR | 0.15 | BUY_OK | - | TRADED | -0.56% |
| 2026-11-09 | FJET | 0.23 | BUY_OK | - | TRADED | -27.91% |
| 2026-11-09 | FISN | 0.28 | BUY_OK | - | TRADED | -1.00% |
| 2026-11-09 | ESLA | 0.36 | BUY_OK | - | TRADED | -39.28% |
| 2026-11-09 | DCTH | 0.17 | BUY_OK | - | TRADED | -4.63% |
| 2026-11-09 | CVKD | 0.27 | BUY_OK | - | TRADED | +36.86% |
| 2026-11-09 | CKX | 0.33 | BUY_OK | - | TRADED | -18.63% |
| 2026-11-09 | AKBA | 0.22 | BUY_OK | - | TRADED | -27.24% |
| 2026-11-06 | VSA | 0.17 | BUY_OK | - | TRADED | -33.61% |
| 2026-11-06 | VIVK | 0.29 | BUY_OK | - | TRADED | -13.88% |
| 2026-11-06 | VAI | 0.15 | BUY_OK | - | TRADED | -2.33% |
| 2026-11-06 | STAK | 0.20 | BUY_OK | - | TRADED | -50.35% |
| 2026-11-06 | SNT | 0.16 | BUY_OK | - | TRADED | -2.06% |
| 2026-11-06 | SMX | 0.23 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-06 | SKIN | 0.15 | BUY_OK | - | TRADED | -7.55% |
| 2026-11-06 | SERV | 0.10 | BUY_OK | - | TRADED | -26.08% |
| 2026-11-06 | SDA | 0.20 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-06 | RDGT | 0.14 | BUY_OK | - | TRADED | -9.92% |
| 2026-11-06 | RCT | 0.25 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-06 | POM | 0.22 | BUY_OK | - | TRADED | -0.38% |
| 2026-11-06 | OPTU | 0.14 | BUY_OK | - | TRADED | -9.14% |
| 2026-11-06 | OBX | 0.16 | BUY_OK | - | TRADED | -7.63% |
| 2026-11-06 | MTVA | 0.14 | BUY_OK | - | TRADED | -16.58% |
| 2026-11-06 | KRMN | 0.09 | BUY_OK | - | TRADED | -18.08% |
| 2026-11-06 | KDK | 0.14 | BUY_OK | - | TRADED | -17.11% |
| 2026-11-06 | INDI | 0.11 | BUY_OK | - | TRADED | +6.66% |
| 2026-11-06 | HTCO | 0.19 | BUY_OK | - | TRADED | -7.62% |
| 2026-11-06 | HPAI | 0.23 | BUY_OK | - | TRADED | -33.71% |
| 2026-11-06 | GOGO | 0.18 | BUY_OK | - | TRADED | -17.84% |
| 2026-11-06 | GIBO | 0.14 | BUY_OK | - | TRADED | -51.75% |
| 2026-11-06 | FROG | 0.08 | BUY_OK | - | TRADED | +8.00% |
| 2026-11-06 | FLY | 0.14 | BUY_OK | - | TRADED | +5.49% |
| 2026-11-06 | CIIT | 0.16 | BUY_OK | - | TRADED | -20.71% |
| 2026-11-06 | CABR | 0.20 | BUY_OK | - | TRADED | -25.95% |
| 2026-11-05 | ZNB | 0.22 | BUY_OK | - | TRADED | -30.41% |
| 2026-11-05 | XXII | 0.36 | BUY_OK | - | TRADED | -56.37% |
| 2026-11-05 | VXX | 0.11 | BUY_OK | - | TRADED | -13.98% |
| 2026-11-05 | PLCE | 0.14 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-05 | LABT | 0.33 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-05 | JDZG | 0.15 | BUY_OK | - | TRADED | -47.37% |
| 2026-11-05 | HTCR | 0.13 | BUY_OK | - | TRADED | -14.94% |
| 2026-11-05 | FLYE | 0.15 | BUY_OK | - | TRADED | -14.89% |
| 2026-11-05 | DNUT | 0.13 | BUY_OK | - | TRADED | -12.59% |
| 2026-11-05 | BDMD | 0.15 | BUY_OK | - | UNRESOLVABLE | - |
| 2026-11-05 | APP | 0.09 | BUY_OK | - | TRADED | +14.81% |
| 2026-11-05 | AMTX | 0.13 | BUY_OK | - | TRADED | -33.26% |
| 2026-11-05 | AEHL | 0.30 | BUY_OK | - | TRADED | -21.11% |
| 2026-10-30 | WHLR | 0.62 | DONT_BUY | - | TRADED | -60.01% |
| 2026-10-30 | SLGB | 0.52 | DONT_BUY | - | TRADED | -46.60% |
| 2026-10-30 | SGRX | 0.58 | DONT_BUY | - | TRADED | -28.30% |
| 2026-10-30 | ONEG | 0.61 | DONT_BUY | - | TRADED | -13.46% |
| 2026-10-30 | OMEX | 0.70 | DONT_BUY | - | TRADED | -4.73% |
| 2026-10-30 | MASK | 0.63 | DONT_BUY | - | TRADED | +9.12% |
| 2026-10-30 | GDYN | 0.47 | DONT_BUY | - | TRADED | +0.07% |
| 2026-10-30 | FMC | 0.38 | BUY_OK | - | TRADED | -11.72% |
| 2026-10-30 | CHOW | 0.68 | DONT_BUY | - | TRADED | -12.34% |
| 2026-10-30 | ATYR | 0.65 | DONT_BUY | - | TRADED | +50.24% |
| 2026-10-30 | ASUR | 0.43 | BUY_OK | - | TRADED | +3.69% |


## Secondary view: split-unit assessments (display only, the frozen verdict above is unchanged)

53 of 734 planned spikes are split artifacts on current evidence (48 confirmed, 5 probable): a reverse split left the previous close in pre-split units, so the recorded +30% day did not happen. 12 are unresolved and stay in every view. 1 carried an artifact tag that current evidence does not support. Ledgers: `paper/split_flags.jsonl` (rule `SPLIT_ARTIFACT_V11`, the tag at the time) and `paper/split_assessments.jsonl` (rule `SPLIT_UNITS_V1`, research/SPLIT_REVISIONS_v1).

| Spike | Session | Tag at the time | Tag recorded before entry cutoff | Current assessment | Assessed |
|---|---|---|---|---|---|
| ATYR | 2026-10-30 | ARTIFACT_V11 | no | ARTIFACT_CONFIRMED | 2026-11-13 |
| MASK | 2026-10-30 | ARTIFACT_V11 | no | ARTIFACT_CONFIRMED | 2026-11-13 |
| OMEX | 2026-10-30 | ARTIFACT_V11 | no | ARTIFACT_PROBABLE | 2026-11-13 |
| WHLR | 2026-10-30 | ARTIFACT_V11 | no | ARTIFACT_CONFIRMED | 2026-11-13 |
| XXII | 2026-11-05 | ARTIFACT_V11 | no | ARTIFACT_CONFIRMED | 2026-12-24 |
| TOPS | 2026-11-09 | ARTIFACT_V11 | no | ARTIFACT_PROBABLE | 2026-11-13 |
| SMX | 2026-11-10 | ARTIFACT_V11 | yes | REAL_MOVE_AFTER_SPLIT | 2026-11-13 |
| GOVX | 2026-11-11 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-13 |
| SLXN | 2026-11-11 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-13 |
| ARAI | 2026-11-12 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-13 |
| COSM | 2026-11-16 | ARTIFACT_V11 | yes | ARTIFACT_PROBABLE | 2026-11-16 |
| DFSC | 2026-11-17 | ARTIFACT_V11 | yes | ARTIFACT_PROBABLE | 2026-11-17 |
| KALA | 2026-11-17 | ARTIFACT_V11 | yes | ARTIFACT_CONFIRMED | 2026-12-18 |
| NCT | 2026-11-17 | INDETERMINATE | yes | REAL_MOVE_UNITS_UNVERIFIED | 2026-11-17 |
| SGRX | 2026-11-17 | ARTIFACT_V11 | yes | ARTIFACT_CONFIRMED | 2026-12-18 |
| TGL | 2026-11-17 | ARTIFACT_V11 | yes | ARTIFACT_PROBABLE | 2026-11-17 |
| NIXX | 2026-11-20 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-23 |
| AUUD | 2026-11-23 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-24 |
| CYAB | 2026-11-23 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-24 |
| IMCC | 2026-11-23 | NOT_FLAGGED | yes | ARTIFACT_CONFIRMED | 2026-11-24 |
| ITP | 2026-11-23 | INDETERMINATE | yes | REAL_MOVE_UNITS_CONTAMINATED | 2026-11-24 |
| LSTA | 2026-11-23 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-24 |
| PARA | 2026-11-23 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-01 |
| RIME | 2026-11-23 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-24 |
| SMTK | 2026-11-23 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-24 |
| SRTM | 2026-11-23 | INDETERMINATE | yes | REAL_MOVE_UNITS_CONTAMINATED | 2026-11-24 |
| TOPP | 2026-11-23 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-24 |
| CCTG | 2026-11-24 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-25 |
| CODX | 2026-11-24 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-25 |
| GFAI | 2026-11-24 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-25 |
| ISPC | 2026-11-24 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-25 |
| JAGX | 2026-11-24 | INDETERMINATE | yes | REAL_MOVE_UNITS_CONTAMINATED | 2026-11-25 |
| PARA | 2026-11-24 | ARTIFACT_V11 | yes | ARTIFACT_CONFIRMED | 2026-12-01 |
| RBNE | 2026-11-24 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-25 |
| FNUC | 2026-11-25 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-27 |
| RMTX | 2026-11-25 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-04 |
| GMEX | 2026-11-27 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-30 |
| HUDI | 2026-11-27 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-30 |
| SGLY | 2026-11-27 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-30 |
| SPRC | 2026-11-27 | INDETERMINATE | yes | REAL_MOVE_UNITS_CONTAMINATED | 2026-11-30 |
| YAAS | 2026-11-27 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-11-30 |
| DDC | 2026-11-30 | NOT_FLAGGED | yes | STALE_PREVIOUS | 2026-11-30 |
| NIVF | 2026-11-30 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-01 |
| WHLR | 2026-11-30 | NOT_FLAGGED | yes | ARTIFACT_CONFIRMED | 2026-12-01 |
| CRIS | 2026-12-01 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-02 |
| JEM | 2026-12-01 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-01 |
| EZGO | 2026-12-02 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-02 |
| INV | 2026-12-03 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-04 |
| FDVS | 2026-12-04 | NOT_FLAGGED | yes | ARTIFACT_CONFIRMED | 2026-12-18 |
| AGXI | 2026-12-07 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-07 |
| OPNW | 2026-12-07 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-18 |
| FAMI | 2026-12-09 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-09 |
| PRZO | 2026-12-09 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-18 |
| TGE | 2026-12-09 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-18 |
| CNEY | 2026-12-10 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-10 |
| YSXT | 2026-12-10 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-10 |
| HPAI | 2026-12-11 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-18 |
| CDT | 2026-12-21 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-22 |
| KAPA | 2026-12-21 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-22 |
| OLB | 2026-12-21 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-22 |
| PWCM | 2026-12-21 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-22 |
| QNME | 2026-12-21 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-22 |
| AATD | 2026-12-22 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-23 |
| FRGT | 2026-12-22 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-23 |
| ZBAO | 2026-12-22 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-23 |
| NIVF | 2026-12-28 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-29 |
| AMBX | 2026-12-29 | INDETERMINATE | yes | ARTIFACT_CONFIRMED | 2026-12-30 |
| WHLR | 2026-12-31 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-31 |
| WNW | 2026-12-31 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-31 |
| ZTG | 2026-12-31 | INDETERMINATE | yes | UNEXPLAINED_EXTREME_MOVE | 2026-12-31 |

The same books three ways. As frozen counts every planned spike. Known at the time leaves out only the spikes whose artifact tag was recorded before their entry cutoff: it is what a filter could have done on the day. Corrected leaves out the spikes that current evidence classes as artifacts: it uses evidence that arrived later and is not a filter that was available before the trade. This is a disclosure, not a second verdict: the planned look and the bounds above are computed on every planned spike, as frozen.

| Book | View | Positions | Closed | Wins | P&L | Average trade |
|---|---|---:|---:|---:|---:|---:|
| KOD | As frozen | 632 | 486 | 146 | $-31,011 | -6.38% |
| KOD | Known at the time | 624 | 478 | 143 | $-29,115 | -6.09% |
| KOD | Corrected | 601 | 457 | 133 | $-30,688 | -6.72% |
| ALL | As frozen | 734 | 557 | 166 | $-40,162 | -7.21% |
| ALL | Known at the time | 726 | 549 | 163 | $-38,267 | -6.97% |
| ALL | Corrected | 681 | 507 | 146 | $-37,079 | -7.31% |
| AVOIDED | As frozen | 102 | 71 | 20 | $-9,152 | -12.89% |
| AVOIDED | Known at the time | 102 | 71 | 20 | $-9,152 | -12.89% |
| AVOIDED | Corrected | 80 | 50 | 13 | $-6,390 | -12.78% |
| OWNER | As frozen | 0 | 0 | 0 | $+0 | - |
| OWNER | Known at the time | 0 | 0 | 0 | $+0 | - |
| OWNER | Corrected | 0 | 0 | 0 | $+0 | - |
