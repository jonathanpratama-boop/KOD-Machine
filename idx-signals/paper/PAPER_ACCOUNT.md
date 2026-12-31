# KOD paper account (PAPER_ACCOUNT_v1)

## US forecast input health

**PARTIAL_INPUT — The latest US scan has unscanned names; full input coverage cannot be claimed.**

- Assessed 2026-12-31T23:08:54.945593Z; latest US scan session: 2026-12-31.
- Latest compatible LEARNER v2.4 forecast: 2026-12-31T23:02:52Z (signal session 2026-12-31).
- Eligible sets awaiting forecasts: 0; historical sets missed before cutoff: 32.
- Existing plan and account totals below are historical records, not proof that new input is flowing.
- SEC contact is configured in the checked execution context; successful source access and a sealed forecast still require verification.

As of the latest record (2026-12-31T23:08:16Z). Paper only: no orders, no money. Protocol: `research/PAPER_ACCOUNT_v1/protocol.json`.

## The three plain answers

- **What does it do?** It takes KOD's BUY_OK spikes (and the ones you confirm) through the real execution rules with one shared $10,000 account per arm: 0.5% planned loss per position, 1.5% for everything at once, at most 3 new orders per session, no leverage. An order fills only at the next opening print inside its limit; stops and the five-session time exit come from the bars.
- **How to read the money:** cash is what the account holds; reserved is cash set aside for orders waiting for the next open (not spent, not lost, just unavailable to another order); available = cash minus reserved. Equity = cash plus open positions at their latest recorded price. Realized P&L counts only closed trades.
- **Two stops side by side:** BASE uses the spike day's low (the existing contract); FIXED5 puts the stop 5% below the fill. Same candidates, costs and exits. Each arm is a separate simulated account.

## Accounts

| Arm | Cash | Reserved | Available | Open value | Equity | Realized | Unrealized | Pending | Filled | Rejected | Cancelled | Declined | Closed |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| BASE | $10,030.78 | $1,755.85 | $8,274.93 | $0.00 | $10,030.78 | $30.78 | $0.00 | 2 | 5 | 26 | 0 | 599 | 5 |
| FIXED5 | $9,693.59 | $1,720.24 | $7,973.35 | $0.00 | $9,693.59 | -$306.41 | $0.00 | 2 | 14 | 0 | 0 | 616 | 14 |

## Open positions and valuation

- No open positions.

## Drawdown (from recorded nightly marks only)

- BASE: -0.76% across 39 mark(s), trough at the close of 2026-12-31
- FIXED5: -3.13% across 39 mark(s), trough at the close of 2026-12-31

## Every decision

| Signal | Ticker | Arm | Source | Decision | Entry | Exit | Net P&L |
|---|---|---|---|---|---|---|---:|
| 2026-10-30 | FMC | BASE | KOD | order 174 @ <= 5.42, reserved $944.49 | REJECTED_STOP_TOO_WIDE: open 6.11 is above the permitted entry 5.42: the stop at 5.15 would be 15.71% away, more than 5% | - | - |
| 2026-10-30 | ASUR | BASE | KOD | order 107 @ <= 8.89, reserved $952.66 | REJECTED_STOP_TOO_WIDE: open 9.98 is above the permitted entry 8.89: the stop at 8.45 would be 15.33% away, more than 5% | - | - |
| 2026-11-05 | APP | BASE | KOD | order 2 @ <= 356.71, reserved $713.78 | filled 2 @ 356 on 2026-11-06, stop 338.9 | TIME_EXIT_AT_CLOSE 2026-11-13 @ 409.1 | $105.51 |
| 2026-11-05 | VXX | BASE | KOD | order 51 @ <= 18.2, reserved $929.59 | REJECTED_STOP_TOO_WIDE: open 21.73 is above the permitted entry 18.2: the stop at 17.29 would be 20.43% away, more than 5% | - | - |
| 2026-11-05 | HTCR | BASE | KOD | order 694 @ <= 1.2, reserved $836.96 | REJECTED_STOP_TOO_WIDE: open 1.63 is above the permitted entry 1.2: the stop at 1.14 would be 30.06% away, more than 5% | - | - |
| 2026-11-05 | DNUT | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | AMTX | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | PLCE | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | FLYE | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | JDZG | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | BDMD | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | ZNB | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | AEHL | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | LABT | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-05 | XXII | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-06 | FROG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 47.97 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | KRMN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 49.33 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | SERV | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.32 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | INDI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.26 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | MTVA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.31 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | KDK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.33 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | GIBO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 48.86 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | RDGT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.31 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | FLY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 49.61 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | OPTU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.31 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | VAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.33 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | SKIN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.30 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | SNT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.30 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | CIIT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.27 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | OBX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.19 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | VSA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.34 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | GOGO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.28 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | HTCO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.29 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | CABR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.31 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | SDA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.34 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | STAK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.26 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | POM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.32 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | SMX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.34 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | HPAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.34 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | RCT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.35 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-06 | VIVK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 105.04 + 50.32 would exceed 1.5% of equity 10070.18 | - | - | - |
| 2026-11-09 | MODD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.52 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | GFR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.52 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | TLS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.46 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | UG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.50 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | DCTH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 49.77 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | NCPL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.48 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | AKBA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.51 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | FJET | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.51 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | CVKD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.52 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | FISN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.44 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | GPUS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.53 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | WOK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.48 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | MF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.45 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | TVRD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.50 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | JZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.48 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | CKX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.28 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | XHLD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.51 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | TANH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.00 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | ESLA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.52 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-09 | INLF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 142.60 + 50.53 would exceed 1.5% of equity 10107.74 | - | - | - |
| 2026-11-10 | ZIP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 113.62 + 50.19 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | TTEC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 113.62 + 50.33 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | NNOX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 113.62 + 50.38 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | MNDO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 113.62 + 50.39 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | PXLW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 113.62 + 50.34 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | TREO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 113.62 + 50.36 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | AACG | BASE | KOD | order 745 @ <= 0.5801, reserved $438.66 | REJECTED_STOP_TOO_WIDE: open 0.96 is above the permitted entry 0.5801: the stop at 0.5511 would be 42.59% away, more than 5% | - | - |
| 2026-11-10 | LGVN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.20 + 50.28 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | PEPG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.20 + 50.35 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | SMX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.20 + 49.98 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | TANH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.20 + 50.29 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | ESLA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.20 + 50.38 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | MI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.20 + 50.38 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-10 | NCI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.20 + 50.22 would exceed 1.5% of equity 10078.76 | - | - | - |
| 2026-11-11 | REED | BASE | KOD | declined: LIMIT_PLANNED_RISK: 132.14 + 50.42 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | BGS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 132.14 + 50.33 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | GEVO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 132.14 + 50.46 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | NWTG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 132.14 + 50.49 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | ELOG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 132.14 + 50.46 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | SFWL | BASE | KOD | order 85 @ <= 3.7, reserved $316.07 | REJECTED_STOP_TOO_WIDE: open 4.67 is above the permitted entry 3.7: the stop at 3.52 would be 24.63% away, more than 5% | - | - |
| 2026-11-11 | CANG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.44 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | BSEM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.44 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | TANH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 49.44 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | RKDA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.48 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | SCKT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.48 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | NCT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.46 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | OPTT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.48 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | SLXN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.38 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | BURU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.47 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | GOVX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.46 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | RETO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.41 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | SHFS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.49 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-11 | WHLR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.59 + 50.47 would exceed 1.5% of equity 10097.28 | - | - | - |
| 2026-11-12 | TGEN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.32 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | RIME | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.37 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | ICMB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.37 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | BGIN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.27 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | ADVB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.23 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | TGHL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.37 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | ADXN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.37 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | AIMD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.35 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | GP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.37 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | PLCE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.37 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | XLAB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.35 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | PARA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.38 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | POAS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.32 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | ARAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.35 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-12 | DBGI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 109.96 + 50.37 would exceed 1.5% of equity 10075.10 | - | - | - |
| 2026-11-13 | LFTO | BASE | KOD | order 44 @ <= 22.3, reserved $981.69 | REJECTED_STOP_TOO_WIDE: open 24.93 is above the permitted entry 22.3: the stop at 21.19 would be 15.00% away, more than 5% | - | - |
| 2026-11-13 | SBC | BASE | KOD | order 153 @ <= 6.38, reserved $977.60 | REJECTED_STOP_TOO_WIDE: open 7.12 is above the permitted entry 6.38: the stop at 6.07 would be 14.75% away, more than 5% | - | - |
| 2026-11-13 | LFMD | BASE | KOD | order 461 @ <= 1.94, reserved $898.81 | pending: next open (before 2026-11-16T14:30:00Z) | - | - |
| 2026-11-13 | NMAX | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | SLND | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | SHIM | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | RAIN | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | VTSI | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | AEI | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | FCDH | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | BGIN | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | SLSN | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | TGHL | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | BKHA | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | AKAN | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | FCUV | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | ONFO | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | SHFS | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | ZBAO | BASE | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-16 | ETS | BASE | KOD | order 589 @ <= 1.57, reserved $929.35 | REJECTED_STOP_TOO_WIDE: open 2 is above the permitted entry 1.57: the stop at 1.5 would be 25.00% away, more than 5% | - | - |
| 2026-11-16 | BGIN | BASE | KOD | order 232 @ <= 3.72, reserved $867.36 | REJECTED_STOP_TOO_WIDE: open 4.78 is above the permitted entry 3.72: the stop at 3.54 would be 25.94% away, more than 5% | - | - |
| 2026-11-16 | HIHO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.37 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-16 | COSM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.37 + 50.47 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-16 | TDTH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.37 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-16 | CYAB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.37 + 50.53 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-16 | AKAN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.37 + 50.49 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-16 | CLRO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.37 + 50.41 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-16 | GDHG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.37 + 50.49 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-16 | GMM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.37 + 50.45 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | SYPR | BASE | KOD | order 699 @ <= 1.22, reserved $857.04 | pending: next open (before 2026-11-18T14:30:00Z) | - | - |
| 2026-11-17 | GLSI | BASE | KOD | order 58 @ <= 16.54, reserved $960.76 | REJECTED_STOP_TOO_WIDE: open 18.6 is above the permitted entry 16.54: the stop at 15.72 would be 15.48% away, more than 5% | - | - |
| 2026-11-17 | AYTU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | KALA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.35 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | CVKD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | VAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.44 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | FRTT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | SLS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 49.85 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | SGRX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.41 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | TGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.32 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | AZI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | MPU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 36.40 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | DFSC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.44 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-17 | GP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.41 + 50.49 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | CUE | BASE | KOD | order 247 @ <= 3.43, reserved $851.45 | REJECTED_STOP_TOO_WIDE: open 4.55 is above the permitted entry 3.43: the stop at 3.26 would be 28.35% away, more than 5% | - | - |
| 2026-11-18 | HIHO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | CLRO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | SKYA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.47 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | ANPA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.47 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | AZI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | MPU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.49 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | NUR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | ICU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | BTOC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | SVRE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-18 | AKAN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.38 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | ZKIN | BASE | KOD | order 535 @ <= 1.13, reserved $607.57 | REJECTED_STOP_TOO_WIDE: open 1.54 is above the permitted entry 1.13: the stop at 1.08 would be 29.87% away, more than 5% | - | - |
| 2026-11-19 | MRKR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | ELOG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | LVWR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | SEAT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | BAER | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | HTCR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | MPU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.42 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | RAYA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | POAS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.42 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-19 | VIVS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.76 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-20 | LVWR | BASE | KOD | order 982 @ <= 0.6431, reserved $641.00 | REJECTED_STOP_TOO_WIDE: open 0.9801 is above the permitted entry 0.6431: the stop at 0.611 would be 37.66% away, more than 5% | - | - |
| 2026-11-20 | BNAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.39 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-20 | CIGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.53 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-20 | NIXX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.45 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-20 | MEDS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.49 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-20 | MSS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-20 | NXAT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-20 | RAYA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.53 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-20 | AMCI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.44 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | RSSS | BASE | KOD | order 261 @ <= 3.29, reserved $862.98 | filled 261 @ 3.15 on 2026-11-24, stop 3.13 | TIME_EXIT_AT_CLOSE 2026-12-02 @ 3.16 | -$5.65 |
| 2026-11-23 | NVDA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | CUE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.38 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | BUUU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | KYMR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 43.78 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | GRRR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | SCWO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | PAAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | INTJ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | FFR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | PRFX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | OTLY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.27 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | CELU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | DCGO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | PTHS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.42 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | DTSS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | MRM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 47.03 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | BNAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.40 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | XCH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.40 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | ZSQR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.43 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | AUUD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | AEON | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.52 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | BYSI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | RIME | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | LINK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.41 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | IMCC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.51 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | ALZN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.47 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | SMTK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | CYAB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | SCAG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.50 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | ITP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | VIVS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.53 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | TOPP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.53 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | PARA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.49 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-23 | LSTA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.32 + 50.48 would exceed 1.5% of equity 10105.51 | - | - | - |
| 2026-11-24 | ALXO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | ALTG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.42 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | CD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.43 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | EMBC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.17 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | TNYA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | SMXT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.41 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | IBIO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | ALDX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | MTR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | CCTG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.29 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | ISPC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.36 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | RMSG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | APUS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.39 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | BENF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | LVWR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | GFAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.36 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | GLXG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | BDRX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | PLAG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | RBNE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.36 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | PARA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | CODX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.36 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | AKAN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.44 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-24 | LGHL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | MWYN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | CGTX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | SLSN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.40 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | CURR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.40 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | TOPP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | RADX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | TMCR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | ALGS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.42 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | KYNB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.43 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | GLXG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | TRAW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | LONA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.43 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | SVRE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | FCUV | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.40 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | BGLC | BASE | KOD | order 530 @ <= 0.621, reserved $334.07 | REJECTED_STOP_TOO_WIDE: open 1.12 is above the permitted entry 0.621: the stop at 0.59 would be 47.32% away, more than 5% | - | - |
| 2026-11-25 | BYAH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.98 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | BBCI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.98 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | NXAT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.98 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | NRSN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.98 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | RAYA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.98 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | FNUC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.98 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-25 | RMTX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 133.98 + 50.15 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | ECX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | PDC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | SIDU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | FISN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | RAYA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.44 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | LOT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | KIDZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | DOGZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | MNDR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | MPU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.27 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | UFG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.37 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | SCLX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | FOFO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.44 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | XCUR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.44 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | WXM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | POM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | AMOD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | BBCI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | AEHL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.27 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | NXAT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | AIIO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.22 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | GOVX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | HUDI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.37 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-27 | RETO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.22 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | SMMT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 49.61 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | AIRS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | TLSA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | DAVA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.42 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | BTQ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.46 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | WKHS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.40 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | DTCX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | MCRP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | EPSM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.42 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | CBIO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 49.85 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | DOGZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | XELB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | KPRX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.44 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | DDC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.43 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | CNTY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | PWCM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | CIGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | AEI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 48.09 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | MNDR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.42 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | CABO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | QUCY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.44 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | NIPG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.41 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | BGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | APUS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.35 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | CIRC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | TOPS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | SLGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 48.31 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-11-30 | RETO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.23 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | DEFT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | ABTC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.43 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | AMBR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 107.67 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | SLGL | BASE | KOD | order 4 @ <= 198.94, reserved $796.16 | REJECTED_STOP_TOO_WIDE: open 250 is above the permitted entry 198.94: the stop at 189 would be 24.40% away, more than 5% | - | - |
| 2026-12-01 | AIRI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | FNUC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.35 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | IBG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | PLUT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | SCLX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | CETX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | EMAT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | PRFX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.44 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | XCUR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.44 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | BNAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.43 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | DRUG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 49.27 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | AIOS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.24 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | GLAS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.41 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | LOOP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | NIPG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | INHD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.43 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | TPST | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | SRFM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | TDIC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | STEM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.43 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | ARAY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.33 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | HDRN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | YOUL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.49 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | ADGM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | BIAF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | ELPW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | SLXN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.42 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | XHLD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.47 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | OMH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.45 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-01 | LGCL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 148.25 + 50.48 would exceed 1.5% of equity 10098.79 | - | - | - |
| 2026-12-02 | ASPI | BASE | KOD | order 521 @ <= 1.67, reserved $874.42 | REJECTED_STOP_TOO_WIDE: open 2.332 is above the permitted entry 1.67: the stop at 1.59 would be 31.82% away, more than 5% | - | - |
| 2026-12-02 | AGXI | BASE | KOD | declined: NO_PLAN: no whole share fits the risk, capital and liquidity limits | - | - | - |
| 2026-12-02 | NCTY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.41 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | LAES | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | BTQ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.39 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | SWAG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.46 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | MPU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.24 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | BFRG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.39 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | GNS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | OXBR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 27.74 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | TGEN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | ANPA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.45 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | PAVM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.49 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | CIRC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | BYAH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.43 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | AIXI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.39 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | GOVX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.35 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | JEM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.40 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | VGAS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.44 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | ZNB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | EZGO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-02 | RETO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.35 + 50.24 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | NTSK | BASE | KOD | order 29 @ <= 33.16, reserved $962.12 | REJECTED_STOP_TOO_WIDE: open 36.205 is above the permitted entry 33.16: the stop at 31.51 would be 12.97% away, more than 5% | - | - |
| 2026-12-03 | ARQQ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 49.60 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | MVST | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | LINK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.40 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | QXL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | WQEY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.13 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | QNC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | FNUC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.19 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | SLGB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.49 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | GIXI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.44 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | QCLS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.49 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | EDBL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.45 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | GP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | CCTG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.26 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | AUID | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.49 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | GOVX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.44 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | SGLY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-03 | SMX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 149.79 + 50.41 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | DPU | BASE | KOD | order 838 @ <= 1.02, reserved $859.03 | REJECTED_AT_OR_BELOW_STOP: the open is at or below the invalidation level | - | - |
| 2026-12-04 | EVRL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 50.45 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | VAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | SPWR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 50.45 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | GSIW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 15.59 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | UZX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | EHGO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 50.44 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | ELPW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 50.43 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | FGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 50.47 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-04 | FDVS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.42 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | MOD | BASE | KOD | order 4 @ <= 198.38, reserved $793.92 | filled 4 @ 193.4 on 2026-12-08, stop 188.5 | STOP 2026-12-08 @ 188.5 | -$20.58 |
| 2026-12-07 | KXIN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.45 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | ELRY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.43 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | ZYN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.49 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | FVN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 49.86 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | MWG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.44 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | REED | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.43 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | IZM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.50 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | XTND | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | AGXI | BASE | KOD | declined: NO_PLAN: no whole share fits the risk, capital and liquidity limits | - | - | - |
| 2026-12-07 | ICCM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | UZX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.49 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | JLHL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.23 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-07 | POAS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.41 + 50.48 would exceed 1.5% of equity 10099.86 | - | - | - |
| 2026-12-08 | LANV | BASE | KOD | order 495 @ <= 0.7204, reserved $361.95 | REJECTED_AT_OR_BELOW_STOP: the open is at or below the invalidation level | - | - |
| 2026-12-08 | CRE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.35 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | MYND | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 24.51 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | ENLV | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | SPWR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | AUID | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.40 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | RAYA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | CIGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.25 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | MYSE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.37 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | JZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | RPGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.07 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | ALPS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | AIAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | IMCC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-08 | FAMI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 129.48 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | AVAV | BASE | KOD | order 7 @ <= 127.42, reserved $892.39 | REJECTED_STOP_TOO_WIDE: open 140.01 is above the permitted entry 127.42: the stop at 121.05 would be 13.54% away, more than 5% | - | - |
| 2026-12-09 | NUS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.27 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | BNAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.33 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | MBX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 47.44 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | TRLN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 49.80 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | TANH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.19 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | ESLA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.40 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | DTSS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | RENX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | BNKK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | TOPP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.37 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | FAMI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | PRZO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.20 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | TGE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | MOBX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-09 | XHG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 146.46 + 50.26 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | VNDA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.24 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | YDKG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.37 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | AURE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.40 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | SPWR | BASE | KOD | order 182 @ <= 5.24, reserved $955.11 | REJECTED_STOP_TOO_WIDE: open 7 is above the permitted entry 5.24: the stop at 4.98 would be 28.86% away, more than 5% | - | - |
| 2026-12-10 | AIOK | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.16 + 50.18 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | APUS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.16 + 50.34 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | JZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.16 + 50.37 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | TOPP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.16 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | YSXT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.16 + 19.07 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | OLOX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.16 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | PDC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.16 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-10 | YXT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.16 + 50.34 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | AUC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.29 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | PMEC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | TANH | BASE | KOD | order 30 @ <= 32.67, reserved $980.59 | REJECTED_STOP_TOO_WIDE: open 47.27 is above the permitted entry 32.67: the stop at 31.04 would be 34.33% away, more than 5% | - | - |
| 2026-12-11 | SFIX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.32 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | BLIV | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 22.69 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | PSIG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.40 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | ZSQR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.33 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | LZMH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.12 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | VEEA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.33 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | FISN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | AIIO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | RMSG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | GVH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.37 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | XTLB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 36.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | PASW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | ELPW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | CABO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-11 | GNLN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.86 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | TRVG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.29 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | ZJYL | BASE | KOD | order 209 @ <= 4.02, reserved $844.38 | filled 209 @ 4 on 2026-12-21, stop 3.82 | STOP 2026-12-21 @ 3.82 | -$45.81 |
| 2026-12-18 | ZDGE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | TKLF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.31 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | JLHL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.17 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | PODC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.31 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | TVGN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | YSS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.34 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | HIT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | CVRX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | EUDA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.27 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | BESS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.28 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | CITR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.39 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | BGDE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | FXHO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.20 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | NWCL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.32 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | BDRX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.37 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | BGLC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.36 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | AIFC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.35 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | ARAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.34 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | MOBX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.38 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | CABO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.30 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-18 | PASW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 151.18 + 50.34 would exceed 1.5% of equity 10079.28 | - | - | - |
| 2026-12-21 | CARS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.03 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | SANA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.14 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | MODD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.11 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | JOB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.05 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | DGNX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.00 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | GRSD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.16 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | BUUU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.07 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | MYND | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.13 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | DOGZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | LXEH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.13 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | WTF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | EUDA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.12 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | XRX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.11 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | ATPC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.16 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | DPU | BASE | KOD | order 45 @ <= 21.46, reserved $966.18 | REJECTED_STOP_TOO_WIDE: open 29.765 is above the permitted entry 21.46: the stop at 20.39 would be 31.50% away, more than 5% | - | - |
| 2026-12-21 | CURX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.09 + 50.08 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | CSBR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.09 + 49.58 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | INVZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.09 + 50.11 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | POWB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.09 + 50.10 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | VRAX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.09 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | OXBR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.09 + 50.16 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | KITT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.09 + 50.11 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-21 | MEGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.09 + 50.00 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | SNES | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | UAMY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.17 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | SIF | BASE | KOD | order 29 @ <= 33.42, reserved $969.66 | filled 29 @ 31.88 on 2026-12-23, stop 31.75 | TIME_EXIT_AT_CLOSE 2026-12-31 @ 31.82 | -$2.69 |
| 2026-12-22 | DAVA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.10 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | DFSC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 49.96 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | KLXE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.11 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | NAMI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.10 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | AIMD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | HAIN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.17 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | FLD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.16 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | SOC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.13 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | CELU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.14 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | VBIO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.07 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-22 | CPHI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.16 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | SIF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 49.43 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | ARMP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.17 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | ALOY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 49.96 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | DAVA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.17 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | AVXL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | AOMC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 49.86 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | HIHO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.12 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | DFSC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.13 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | LIQT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | CELU | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.12 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | CPHI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.12 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | SOC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.12 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | LGO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.16 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | GRSD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.13 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | MDXH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.09 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | ATCX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | VBIO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.06 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | CIGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 49.94 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | CLRO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 49.94 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | GPRO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.15 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | LBGJ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.00 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | CSAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.08 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-23 | EHGO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 150.38 + 50.14 would exceed 1.5% of equity 10033.47 | - | - | - |
| 2026-12-24 | RFL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.16 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | RGP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.09 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | CBUS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.12 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | FBLG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.16 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | WNW | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.15 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | LGVN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.12 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | BQ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.16 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | NUCL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.05 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | REBN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.11 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | MWYN | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.11 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | TAOP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.14 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | CLRB | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.09 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-24 | TEAD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.34 + 50.15 would exceed 1.5% of equity 10032.14 | - | - | - |
| 2026-12-28 | SPPL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.11 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | FLX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.09 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | RFL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.16 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | GVAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 49.96 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | MWG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.11 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | RPGL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 48.87 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | XRX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.15 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | FFR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.13 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | MRNO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.15 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | SCAG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.09 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | SNWV | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.11 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | TMDE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.15 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | COOT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.15 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | CTW | BASE | KOD | order 620 @ <= 1.03, reserved $641.79 | REJECTED_STOP_TOO_WIDE: open 1.62 is above the permitted entry 1.03: the stop at 0.98 would be 39.51% away, more than 5% | - | - |
| 2026-12-28 | UCAR | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.16 + 50.01 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-28 | BODI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 141.16 + 50.04 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-29 | MMA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.15 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | VAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.02 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | RFL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.13 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | AUC | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.09 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | BXBL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.15 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | SEED | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.16 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | AHMA | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.10 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | FOFO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.15 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | FLD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 49.83 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | RMSG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.15 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | AMBX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 49.48 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | SUNE | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.12 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | TAOP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.14 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | CSAI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.05 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | YRD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.16 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | OWLS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.13 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | YAAS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.02 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | WTF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.16 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | NCT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.12 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | LNKS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.11 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-29 | YDDL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 104.05 + 50.14 would exceed 1.5% of equity 10031.85 | - | - | - |
| 2026-12-30 | JLHL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.07 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | MWG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.09 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | TVRD | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.11 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | FLL | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.15 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | DWTX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.15 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | HSCS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.11 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | SGLY | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 49.90 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | SMX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.15 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | WTF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.08 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | INTZ | BASE | KOD | declined: LIMIT_PLANNED_RISK: 103.76 + 50.15 would exceed 1.5% of equity 10031.56 | - | - | - |
| 2026-12-30 | PLUT | BASE | KOD | order 370 @ <= 0.6905, reserved $259.32 | REJECTED_STOP_TOO_WIDE: open 0.97 is above the permitted entry 0.6905: the stop at 0.656 would be 32.37% away, more than 5% | - | - |
| 2026-12-31 | TONX | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.09 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | MRT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.13 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | NAMI | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.14 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | CDTG | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.14 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | HAO | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.13 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | SSII | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.09 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | YMT | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.09 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | LXEH | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.14 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | POAS | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.09 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | CPOP | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.09 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | WTF | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 50.09 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-12-31 | JEM | BASE | KOD | declined: LIMIT_PLANNED_RISK: 100.95 + 49.96 would exceed 1.5% of equity 10030.78 | - | - | - |
| 2026-10-30 | FMC | FIXED5 | KOD | order 138 @ <= 6.8, reserved $939.81 | filled 138 @ 6.11 on 2026-11-02, stop 5.81 | STOP 2026-11-06 @ 5.81 | -$43.89 |
| 2026-10-30 | ASUR | FIXED5 | KOD | order 92 @ <= 10.34, reserved $952.71 | filled 92 @ 9.98 on 2026-11-02, stop 9.49 | STOP 2026-11-02 @ 9.49 | -$47.79 |
| 2026-11-05 | APP | FIXED5 | KOD | order 2 @ <= 391.7, reserved $783.79 | filled 2 @ 356 on 2026-11-06, stop 338.2 | TIME_EXIT_AT_CLOSE 2026-11-13 @ 409.1 | $105.51 |
| 2026-11-05 | VXX | FIXED5 | KOD | order 39 @ <= 24.41, reserved $952.47 | filled 39 @ 21.73 on 2026-11-06, stop 20.65 | STOP 2026-11-06 @ 20.65 | -$42.97 |
| 2026-11-05 | HTCR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.65 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | DNUT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.60 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | AMTX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.68 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | PLCE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.70 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | FLYE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.59 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | JDZG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.71 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | BDMD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.71 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | ZNB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.68 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | AEHL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.39 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | LABT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.69 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-05 | XXII | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 125.63 + 49.68 would exceed 1.5% of equity 9945.43 | - | - | - |
| 2026-11-06 | FROG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 45.31 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | KRMN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 48.48 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | SERV | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.50 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | INDI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.65 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | MTVA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.67 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | KDK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.67 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | GIBO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.19 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | RDGT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.66 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | FLY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 48.87 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | OPTU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.67 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | VAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.56 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | SKIN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.26 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | SNT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.63 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | CIIT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.57 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | OBX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.17 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | VSA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.56 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | GOGO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.53 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | HTCO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.66 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | CABR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.64 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | SDA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.66 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | STAK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.60 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | POM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.65 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | SMX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.60 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | HPAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.66 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | RCT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.67 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-06 | VIVK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 106.48 + 49.64 would exceed 1.5% of equity 9935.53 | - | - | - |
| 2026-11-09 | MODD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.79 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | GFR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.47 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | TLS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.66 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | UG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.41 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | DCTH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.85 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | NCPL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.82 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | AKBA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.85 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | FJET | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.84 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | CVKD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.86 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | FISN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.80 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | GPUS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.86 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | WOK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.85 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | MF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.66 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | TVRD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.81 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | JZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.85 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | CKX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.64 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | XHLD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.82 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | TANH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.77 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | ESLA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.82 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-09 | INLF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 144.04 + 49.84 would exceed 1.5% of equity 9973.09 | - | - | - |
| 2026-11-10 | ZIP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.65 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | TTEC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.57 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | NNOX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.70 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | MNDO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.70 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | PXLW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.63 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | TREO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.67 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | AACG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.71 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | LGVN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.65 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | PEPG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.61 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | SMX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.30 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | TANH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 48.01 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | ESLA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.72 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | MI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.69 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-10 | NCI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 115.06 + 49.41 would exceed 1.5% of equity 9944.11 | - | - | - |
| 2026-11-11 | REED | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.80 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | BGS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.74 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | GEVO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.70 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | NWTG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.78 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | ELOG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.76 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | SFWL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 24.36 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | CANG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.79 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | BSEM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.75 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | TANH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.39 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | RKDA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.81 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | SCKT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.77 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | NCT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.75 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | OPTT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.80 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | SLXN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.73 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | BURU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.80 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | GOVX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.72 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | RETO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.76 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | SHFS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.81 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-11 | WHLR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.58 + 49.79 would exceed 1.5% of equity 9962.63 | - | - | - |
| 2026-11-12 | TGEN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.66 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | RIME | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.69 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | ICMB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.66 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | BGIN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.58 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | ADVB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.56 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | TGHL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.69 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | ADXN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.52 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | AIMD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.66 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | GP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.64 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | PLCE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.69 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | XLAB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.69 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | PARA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.70 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | POAS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.62 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | ARAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.58 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-12 | DBGI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 111.40 + 49.69 would exceed 1.5% of equity 9940.45 | - | - | - |
| 2026-11-13 | LFTO | FIXED5 | KOD | order 36 @ <= 26.87, reserved $967.80 | filled 36 @ 24.93 on 2026-11-16, stop 23.69 | STOP 2026-11-17 @ 23.69 | -$45.54 |
| 2026-11-13 | SBC | FIXED5 | KOD | order 117 @ <= 8.07, reserved $945.61 | filled 117 @ 7.12 on 2026-11-16, stop 6.77 | STOP 2026-11-16 @ 6.77 | -$43.41 |
| 2026-11-13 | LFMD | FIXED5 | KOD | order 346 @ <= 2.4, reserved $834.55 | pending: next open (before 2026-11-16T14:30:00Z) | - | - |
| 2026-11-13 | NMAX | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | SLND | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | SHIM | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | RAIN | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | VTSI | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | AEI | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | FCDH | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | BGIN | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | SLSN | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | TGHL | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | BKHA | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | AKAN | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | FCUV | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | ONFO | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | SHFS | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-13 | ZBAO | FIXED5 | KOD | declined: LIMIT_NEW_PER_SESSION: 3 orders already placed for this session | - | - | - |
| 2026-11-16 | ETS | FIXED5 | KOD | order 407 @ <= 2.15, reserved $879.43 | filled 407 @ 2 on 2026-11-17, stop 1.9 | STOP 2026-11-17 @ 1.9 | -$48.66 |
| 2026-11-16 | BGIN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.37 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-16 | HIHO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.51 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-16 | COSM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.54 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-16 | TDTH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.53 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-16 | CYAB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.54 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-16 | AKAN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.48 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-16 | CLRO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.38 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-16 | GDHG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.50 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-16 | GMM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 127.49 + 49.52 would exceed 1.5% of equity 9910.08 | - | - | - |
| 2026-11-17 | SYPR | FIXED5 | KOD | order 576 @ <= 1.53, reserved $885.69 | pending: next open (before 2026-11-18T14:30:00Z) | - | - |
| 2026-11-17 | GLSI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.93 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | AYTU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 49.06 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | KALA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.98 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | CVKD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 49.07 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | VAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 49.06 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | FRTT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 49.13 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | SLS | FIXED5 | KOD | order 45 @ <= 21.05, reserved $947.72 | filled 45 @ 19.5 on 2026-11-18, stop 18.53 | STOP 2026-11-18 @ 18.53 | -$46.24 |
| 2026-11-17 | SGRX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 147.23 + 49.08 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | TGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 147.23 + 48.97 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | AZI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 147.23 + 49.12 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | MPU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 147.23 + 49.04 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | DFSC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 147.23 + 48.97 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-17 | GP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 147.23 + 49.11 would exceed 1.5% of equity 9833.25 | - | - | - |
| 2026-11-18 | CUE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.82 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | HIHO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | CLRO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.73 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | SKYA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.84 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | ANPA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | AZI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.88 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | MPU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | NUR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.90 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | ICU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.88 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | BTOC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.91 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | SVRE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.90 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-18 | AKAN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.90 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | ZKIN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.84 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | MRKR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.89 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | ELOG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | LVWR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.90 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | SEAT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.89 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | BAER | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | HTCR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | MPU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.82 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | RAYA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | POAS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.74 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-19 | VIVS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | LVWR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.89 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | BNAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.80 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | CIGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | NIXX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.83 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | MEDS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | MSS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.91 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | NXAT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | RAYA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.91 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-20 | AMCI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.91 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | RSSS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.85 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | NVDA | FIXED5 | KOD | order 5 @ <= 181.54, reserved $908.15 | filled 5 @ 159.1 on 2026-11-24, stop 151.1 | STOP 2026-11-24 @ 151.1 | -$40.55 |
| 2026-11-23 | CUE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.71 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | BUUU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.76 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | KYMR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 42.20 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | GRRR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.74 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | SCWO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.89 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | PAAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.88 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | INTJ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.85 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | FFR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.89 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | PRFX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | OTLY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.62 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | CELU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | DCGO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | PTHS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.88 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | DTSS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | MRM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | BNAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.80 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | XCH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.76 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | ZSQR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.85 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | AUUD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.88 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | AEON | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | BYSI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | RIME | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.91 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | LINK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | IMCC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.87 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | ALZN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.90 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | SMTK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.92 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | CYAB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.87 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | SCAG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.91 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | ITP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.86 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | VIVS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.90 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | TOPP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | PARA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.93 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-23 | LSTA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 145.29 + 48.31 would exceed 1.5% of equity 9787.01 | - | - | - |
| 2026-11-24 | ALXO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.71 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | ALTG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.71 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | CD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | EMBC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | TNYA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.71 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | SMXT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | IBIO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.69 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | ALDX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.70 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | MTR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.71 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | CCTG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | ISPC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | RMSG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.73 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | APUS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.70 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | BENF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.68 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | LVWR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.66 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | GFAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | GLXG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.70 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | BDRX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.69 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | PLAG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.73 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | RBNE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | PARA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | CODX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.64 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | AKAN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.45 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-24 | LGHL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.68 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | MWYN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.66 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | CGTX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.66 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | SLSN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.64 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | CURR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.66 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | TOPP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.71 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | RADX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.66 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | TMCR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.69 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | ALGS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.64 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | KYNB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.62 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | GLXG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.67 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | TRAW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.72 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | LONA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.73 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | SVRE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.69 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | FCUV | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.66 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | BGLC | FIXED5 | KOD | order 530 @ <= 1.37, reserved $729.73 | filled 530 @ 1.12 on 2026-11-27, stop 1.07 | STOP 2026-11-27 @ 1.07 | -$32.32 |
| 2026-11-25 | BYAH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 138.09 + 48.67 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | BBCI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 138.09 + 48.62 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | NXAT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 138.09 + 48.70 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | NRSN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 138.09 + 48.73 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | RAYA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 138.09 + 48.70 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | FNUC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 138.09 + 48.59 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-25 | RMTX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 138.09 + 47.83 would exceed 1.5% of equity 9746.46 | - | - | - |
| 2026-11-27 | ECX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | PDC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | SIDU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | FISN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.34 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | RAYA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.50 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | LOT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | KIDZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | DOGZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | MNDR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | MPU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.42 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | UFG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.51 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | SCLX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.51 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | FOFO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.41 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | XCUR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.50 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | WXM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | POM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.42 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | AMOD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | BBCI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | AEHL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.29 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | NXAT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | AIIO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.38 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | GOVX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.45 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | HUDI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.34 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-27 | RETO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.37 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | SMMT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.01 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | AIRS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | TLSA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | DAVA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | BTQ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.50 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | WKHS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.43 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | DTCX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | MCRP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | EPSM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | CBIO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 47.76 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | DOGZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | XELB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | KPRX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | DDC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | CNTY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | PWCM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | CIGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | AEI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.38 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | MNDR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | CABO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.45 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | QUCY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | NIPG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.41 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | BGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | APUS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.38 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | CIRC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | TOPS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.36 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-11-30 | SLGL | FIXED5 | KOD | order 4 @ <= 213.21, reserved $853.27 | filled 4 @ 191.7 on 2026-12-01, stop 182.2 | TIME_EXIT_AT_CLOSE 2026-12-08 @ 208.4 | $65.94 |
| 2026-11-30 | RETO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 142.53 + 48.26 would exceed 1.5% of equity 9714.14 | - | - | - |
| 2026-12-01 | DEFT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.03 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | ABTC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.89 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | AMBR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.02 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | SLGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 44.61 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | AIRI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.85 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | FNUC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.76 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | IBG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.00 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | PLUT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.02 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | SCLX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.95 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | CETX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.99 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | EMAT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.97 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | PRFX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.00 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | XCUR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.98 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | BNAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.65 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | DRUG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.44 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | AIOS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.01 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | GLAS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.89 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | LOOP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.03 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | NIPG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.00 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | INHD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.88 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | TPST | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.03 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | SRFM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.01 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | TDIC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.00 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | STEM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.03 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | ARAY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.95 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | HDRN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.02 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | YOUL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.02 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | ADGM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.94 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | BIAF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.88 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | ELPW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.00 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | SLXN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.02 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | XHLD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 50.03 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | OMH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.84 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-01 | LGCL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 430.75 + 49.94 would exceed 1.5% of equity 10006.80 | - | - | - |
| 2026-12-02 | ASPI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.51 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | AGXI | FIXED5 | KOD | declined: NO_PLAN: no whole share fits the risk, capital and liquidity limits | - | - | - |
| 2026-12-02 | NCTY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.44 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | LAES | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.43 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | BTQ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.52 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | SWAG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.49 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | MPU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.37 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | BFRG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.40 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | GNS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.54 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | OXBR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.52 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | TGEN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.43 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | ANPA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.56 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | PAVM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.47 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | CIRC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.56 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | BYAH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.45 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | AIXI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.53 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | GOVX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.54 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | JEM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 48.22 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | VGAS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.44 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | ZNB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.57 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | EZGO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 49.54 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-02 | RETO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 338.59 + 48.58 would exceed 1.5% of equity 9914.64 | - | - | - |
| 2026-12-03 | NTSK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 47.65 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | ARQQ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.16 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | MVST | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 49.01 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | LINK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.91 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | QXL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.91 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | WQEY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.38 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | QNC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.99 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | FNUC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.64 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | SLGB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 49.00 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | GIXI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.76 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | QCLS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.98 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | EDBL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 49.00 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | GP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.99 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | CCTG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.35 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | AUID | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 49.00 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | GOVX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.97 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | SGLY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.87 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-03 | SMX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 226.71 + 48.85 would exceed 1.5% of equity 9802.76 | - | - | - |
| 2026-12-04 | DPU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 48.99 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | EVRL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 49.05 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | VAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 48.96 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | SPWR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 48.89 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | GSIW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 25.14 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | UZX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 48.96 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | EHGO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 49.03 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | ELPW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 49.04 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | FGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 48.95 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-04 | FDVS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 235.51 + 48.98 would exceed 1.5% of equity 9811.56 | - | - | - |
| 2026-12-07 | MOD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 42.41 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | KXIN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.79 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | ELRY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.78 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | ZYN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.97 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | FVN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 47.76 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | MWG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.98 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | REED | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.91 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | IZM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.95 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | XTND | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.94 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | AGXI | FIXED5 | KOD | declined: NO_PLAN: no whole share fits the risk, capital and liquidity limits | - | - | - |
| 2026-12-07 | ICCM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.98 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | UZX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.89 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | JLHL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.72 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-07 | POAS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 224.99 + 48.89 would exceed 1.5% of equity 9801.04 | - | - | - |
| 2026-12-08 | LANV | FIXED5 | KOD | order 495 @ <= 0.8793, reserved $441.78 | filled 495 @ 0.6828 on 2026-12-09, stop 0.6487 | STOP 2026-12-10 @ 0.6489 | -$26.78 |
| 2026-12-08 | CRE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.71 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | MYND | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.86 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | ENLV | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.83 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | SPWR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.59 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | AUID | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.88 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | RAYA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.87 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | CIGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.79 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | MYSE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.84 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | JZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.84 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | RPGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.01 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | ALPS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.83 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | AIAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.89 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | IMCC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.89 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-08 | FAMI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 133.81 + 48.88 would exceed 1.5% of equity 9780.08 | - | - | - |
| 2026-12-09 | AVAV | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 47.15 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | NUS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.03 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | BNAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 48.34 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | MBX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 45.11 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | TRLN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 47.95 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | TANH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 47.68 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | ESLA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.11 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | DTSS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.11 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | RENX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.11 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | BNKK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.13 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | TOPP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.11 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | FAMI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.04 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | PRZO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.13 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | TGE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.08 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | MOBX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 49.12 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-09 | XHG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 173.43 + 48.83 would exceed 1.5% of equity 9827.73 | - | - | - |
| 2026-12-10 | VNDA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.75 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | YDKG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.76 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | AURE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.74 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | SPWR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.46 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | AIOK | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.68 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | APUS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.70 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | JZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.69 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | TOPP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.74 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | YSXT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.76 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | OLOX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.76 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | PDC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.72 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-10 | YXT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.72 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | AUC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | PMEC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.74 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | TANH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.28 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | SFIX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | BLIV | FIXED5 | KOD | order 145 @ <= 3.92, reserved $571.24 | filled 145 @ 3.66 on 2026-12-14, stop 3.48 | STOP 2026-12-14 @ 3.48 | -$31.29 |
| 2026-12-11 | PSIG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.75 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | ZSQR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.63 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | LZMH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.72 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | VEEA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.57 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | FISN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.70 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | AIIO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.61 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | RMSG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.76 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | GVH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.73 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | XTLB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.75 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | PASW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.70 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | ELPW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.76 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | CABO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.66 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-11 | GNLN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 132.26 + 48.74 would exceed 1.5% of equity 9753.30 | - | - | - |
| 2026-12-18 | TRVG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.48 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | ZJYL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | ZDGE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.47 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | TKLF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | JLHL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | PODC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | TVGN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | YSS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | HIT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | CVRX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | EUDA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | BESS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | CITR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.44 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | BGDE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.48 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | FXHO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.42 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | NWCL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | BDRX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | BGLC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | AIFC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.43 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | ARAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | MOBX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | CABO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-18 | PASW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | CARS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.33 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | SANA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | MODD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | JOB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.36 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | DGNX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | GRSD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | BUUU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | MYND | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | DOGZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | LXEH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | WTF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | EUDA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.37 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | XRX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | ATPC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | DPU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 47.06 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | CURX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.43 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | CSBR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.11 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | INVZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.49 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | POWB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | VRAX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | OXBR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | KITT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-21 | MEGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.00 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | SNES | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | UAMY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | SIF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.22 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | DAVA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | DFSC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.36 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | KLXE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | NAMI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | AIMD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | HAIN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | FLD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | SOC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | CELU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.57 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | VBIO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-22 | CPHI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | SIF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 47.95 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | ARMP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.48 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | ALOY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | DAVA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | AVXL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | AOMC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.20 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | HIHO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | DFSC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.36 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | LIQT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | CELU | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | CPHI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | SOC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | LGO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | GRSD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | MDXH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | ATCX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.50 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | VBIO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | CIGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.52 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | CLRO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.37 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | GPRO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | LBGJ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | CSAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.50 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-23 | EHGO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.48 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | RFL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.54 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | RGP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.46 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | CBUS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | FBLG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | WNW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | LGVN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | BQ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | NUCL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | REBN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | MWYN | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | TAOP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | CLRB | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-24 | TEAD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | SPPL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.43 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | FLX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | RFL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | GVAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.36 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | MWG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.50 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | RPGL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.25 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | XRX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | FFR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | MRNO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | SCAG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.51 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | SNWV | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | TMDE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | COOT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | CTW | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | UCAR | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.36 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-28 | BODI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | MMA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | VAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.50 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | RFL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | AUC | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.47 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | BXBL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | SEED | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.55 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | AHMA | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | FOFO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | FLD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 47.84 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | RMSG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | AMBX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 47.78 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | SUNE | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.59 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | TAOP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | CSAI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.44 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | YRD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | OWLS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | YAAS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.33 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | WTF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | NCT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.03 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | LNKS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.60 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-29 | YDDL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | JLHL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.22 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | MWG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.43 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | TVRD | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.53 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | FLL | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | DWTX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | HSCS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.56 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | SGLY | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.58 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | SMX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.11 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | WTF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.47 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | INTZ | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.61 would exceed 1.5% of equity 9722.01 | - | - | - |
| 2026-12-30 | PLUT | FIXED5 | KOD | order 370 @ <= 1.09, reserved $405.32 | filled 370 @ 0.97 on 2026-12-31, stop 0.9216 | STOP 2026-12-31 @ 0.9216 | -$28.42 |
| 2026-12-31 | TONX | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.42 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | MRT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.35 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | NAMI | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.46 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | CDTG | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.43 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | HAO | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.39 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | SSII | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.47 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | YMT | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.42 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | LXEH | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.44 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | POAS | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.39 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | CPOP | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.39 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | WTF | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.37 would exceed 1.5% of equity 9693.59 | - | - | - |
| 2026-12-31 | JEM | FIXED5 | KOD | declined: LIMIT_PLANNED_RISK: 99.01 + 48.19 would exceed 1.5% of equity 9693.59 | - | - | - |
