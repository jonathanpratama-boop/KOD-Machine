# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-18T23:16:17Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 80 (FIRE 31, ABSTAIN 49) over 28 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 38, SEALED 80, SKIP_NOT_OPERATING 17, SKIP_LATE 7, SKIP_NO_TICKER 10, SKIP_REPEAT_90D 14; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 8 | 6 | -14.54% | -5.23% | -0.55 | 0.6973 |
| ABSTAIN | 11 | 6 | -17.91% | -6.77% | -0.85 | 0.7840 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 4 of 8 (50.0%), t 0.27: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 119 over 27 signal sessions; events seen: SEALED 119, SKIP_REPEAT_90D 106, SKIP_NO_TICKER 133, SKIP_NOT_IN_UNIVERSE 82, SKIP_NOT_OPERATING 1; coverage gaps 1.
- MEAN (signed edge over the twins) +2.65% over 30 pairs: **accumulating (no look reached)**
- WIN_RATE 15 of 30 (50.0%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 369 over 21 signal sessions; events seen: SEALED 369, SKIP_NOT_IN_UNIVERSE 13, SKIP_NOT_PURCHASE 14364, SKIP_LATE 41, SKIP_NO_TICKER 11, SKIP_NOT_OPERATING 15, SKIP_REPEAT_90D 204; coverage gaps 1.
- MEAN (signed edge over the twins) +2.23% over 78 pairs: **accumulating (no look reached)**
- WIN_RATE 40 of 78 (51.3%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 369 over 21 signal sessions; events seen: SEALED 369; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 174, FIRE 195
- Descriptive H20_FIRE: +1.90% over 48 pairs
- Descriptive H20_ABSTAIN: +0.17% over 30 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 72 over 26 signal sessions; events seen: SEALED 72; coverage gaps 0.
Decision sample: FIRE sets, window H20, 3 distinct entry week(s).
- MEAN (signed edge over the twins) -40.11% over 9 pairs: **accumulating (no look reached)**
- WIN_RATE 4 of 9 (44.4%): **accumulating (no look reached)**
- Classes: ABSTAIN 39, FIRE 33
- Descriptive H20_ABSTAIN: -11.32% over 8 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=AFTER: -2.00% over 3 pairs
- Descriptive split POSITION=DURING: -59.16% over 6 pairs
- Descriptive split SHARES_SOURCE=COVER_PAGE: -160.52% over 2 pairs
- Descriptive split SHARES_SOURCE=XBRL: -5.70% over 7 pairs
- Descriptive split STRONG_INTENT=False: -46.21% over 8 pairs
- Descriptive split STRONG_INTENT=True: +8.68% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +1.82% over 116 pairs in 7 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 59 of 116 (50.9%)
- By family: SEC13D 8 (-5.23%), DILUTION_8K 30 (+2.65%), FORM4 78 (+2.23%)
- By price band: close_ge_20 52 (+0.83%), close_lt_20 64 (+2.62%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 19 | 0.26 | 0.55 | 0.29 | 0.276 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 19 | 0.53 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 19 | 0.53 | 0.50 | 0.52 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 19 | 0.11 | 0.50 | 0.14 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 30 | 0.50 | 0.55 | n/a | 0.253 | 0.250 |
| DILUTION_8K | GAIN0_20 | 30 | 0.40 | 0.50 | 0.36 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 30 | 0.33 | 0.50 | 0.46 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 30 | 0.13 | 0.50 | 0.18 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 78 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 78 | 0.33 | 0.50 | 0.36 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 78 | 0.27 | 0.50 | 0.36 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 78 | 0.04 | 0.50 | 0.07 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 78 | 0.49 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 78 | 0.33 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 78 | 0.27 | 0.50 | 0.33 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 78 | 0.04 | 0.50 | 0.06 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 2 | 1.00 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 17 | 0.24 | 0.55 | 0.25 | 0.279 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 17 | 0.41 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 17 | 0.59 | 0.50 | 0.56 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 17 | 0.12 | 0.50 | 0.15 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

657 tags: 169 true, 2 unknown.

## Latest sets

### DILUTION_8K RNAQ - event `0001104659-26-136116`, accepted 2026-12-10T08:53:57-05:00, sealed 2026-12-10T23:06:12Z, cutoff 2026-12-11T14:15:00Z
Set `CAT-DILUTION_8K-0001104659-26-136116`, scan `SCAN-US-2026-12-10-G2_RET30`; signal close 10.05 on 2026-12-10; entry: the entry session's opening print (2026-12-11). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.50%.
Twins (band+liq+mom+dd): ARCI 10.1, DMII 10.3, BNED 15.6, YB 12.11, BOC 13.36.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.35; FADE10_20 p=0.30; RUN30_20 p=0.04.

### DILUTION_8K CRL - event `0000950103-26-019111`, accepted 2026-12-10T16:35:03-05:00, sealed 2026-12-10T23:06:12Z, cutoff 2026-12-11T14:15:00Z
Set `CAT-DILUTION_8K-0000950103-26-019111`, scan `SCAN-US-2026-12-10-G2_RET30`; signal close 327.65 on 2026-12-10; entry: the entry session's opening print (2026-12-11). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): ORKA 94.72, KMX 50.04, LECO 252.22, IRM 102.16, NTAP 172.75.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.35; FADE10_20 p=0.30; RUN30_20 p=0.04.

### SEC13D GLNG (GOLAR LNG LTD) - accepted 2026-12-11T12:20:08-05:00, sealed 2026-12-11T23:06:24Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-SEC13D-0001104659-26-136489`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 42.9 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-136489` by Rubric Capital Management LP; Item 4 intent words: board, merger, acquisition, director.
Coverage **FIRE**; pre-entry move -1.29%, market value USD 4,346.6M, dilution filings 0.
Twins (band+liq+mom+dd): COHR 255.83, FR 53.91, ZS 257.98, AGI 28.28, SCHW 90.36.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D_V2 GLNG (GOLAR LNG LTD) - accepted 2026-12-11T12:20:08-05:00, sealed 2026-12-11T23:06:33Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-SEC13D_V2-0001104659-26-136489`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 42.9 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001104659-26-136489` by Rubric Capital Management LP; cover page max 9.0% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 4,346.6M from XBRL; parent CAT-SEC13D-0001104659-26-136489.
Twins (band+liq+mom+dd): COHR 255.83, FR 53.91, ZS 257.98, AGI 28.28, SCHW 90.36, RVMD 178.87, FCFS 180.63, MELI 1456.27, AVAV 135.82, BROS 33.83, CW 480.83, CRS 312.26, CRWD 231.4, LQDA 60.98, VXX 22.31, NEU 693.14, Z 29.47, PWR 596.07, SMMT 23.96, XYL 96.09.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### DILUTION_8K GDDY - event `0001609711-26-000141`, accepted 2026-12-10T17:47:24-05:00, sealed 2026-12-11T23:06:51Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-DILUTION_8K-0001609711-26-000141`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 102.85 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +3.37%.
Twins (band+liq+mom+dd): ISRG 402.67, UNM 71.64, AIT 288.35, CGNX 46.76, SU 64.17.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.34; RUN30_20 p=0.10.

### DILUTION_8K FLUX - event `0001493152-26-056271`, accepted 2026-12-10T21:52:44-05:00, sealed 2026-12-11T23:06:51Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-056271`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 0.2394 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +12.92%.
Twins (band+liq+mom+dd): SMJF 0.743, KAPA 0.321, INAB 0.7076, OXBR 0.606, UPLD 0.9.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.34; RUN30_20 p=0.10.

### DILUTION_8K ARTV - event `0001193125-26-493831`, accepted 2026-12-11T06:47:25-05:00, sealed 2026-12-11T23:06:51Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-493831`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 4.62 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +17.56%.
Twins (band+liq+mom+dd): PCT 1.96, AREC 1.18, XTND 2.76, BTQ 1.905, GLAS 1.78.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.34; RUN30_20 p=0.10.

### DILUTION_8K MTVA - event `0001104659-26-136435`, accepted 2026-12-11T09:05:15-05:00, sealed 2026-12-11T23:06:51Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-DILUTION_8K-0001104659-26-136435`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 0.7532 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.03%.
Twins (band+liq+mom+dd): UPLD 0.9, SNES 0.6448, LIQT 0.2154, IHT 0.86, TWAV 0.975.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.34; RUN30_20 p=0.10.

### DILUTION_8K PLBY - event `0001193125-26-494477`, accepted 2026-12-11T16:20:06-05:00, sealed 2026-12-11T23:06:51Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-494477`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 0.77 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): OPTU 0.53, PALI 0.9989, ZYN 0.28, QSI 0.9921, ABR 0.7397.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.34; RUN30_20 p=0.10.

### SEC13D NEWP (NEW PACIFIC METALS CORP) - accepted 2026-12-17T16:31:24-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001104659-26-138490`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 4.12 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-138490` by Feng Rui; Item 4 intent words: board, merger, acquisition, director.
Coverage **FIRE**; pre-entry move +1.23%, market value USD 708.2M, dilution filings 0.
Twins (band+liq+mom+dd): UROY 2.29, EPRX 2.74, EGY 4.51, OEC 2.4, SERV 2.16.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D SVM (SILVERCORP METALS INC) - accepted 2026-12-17T16:32:18-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001104659-26-138496`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 6.94 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-138496` by Feng Rui; Item 4 intent words: board, merger, acquisition, director.
Coverage **FIRE**; pre-entry move -0.86%, market value USD 1,511.1M, dilution filings 0.
Twins (band+liq+mom+dd): RCUS 16.05, PPTA 16.05, UEC 5.7, PUMP 6.76, OCUL 5.96.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D WATR (Air Water Ventures Ltd) - accepted 2026-12-17T18:42:23-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0000929638-26-004744`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 0.9231 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0000929638-26-004744` by Tau Capital Holding Ltd; Item 4 intent words: board.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.23%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): DYAI 0.2649, CTW 0.8951, YJ 0.98, MNDR 0.7803, XTNT 0.193.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D FUSE (Fusemachines Inc.) - accepted 2026-12-18T14:40:38-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001213900-26-130845`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 0.1474 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001213900-26-130845` by Consilium Investment Management, LLC; Item 4 intent words: board, letter.
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); pre-entry move -6.11%, market value USD 4.8M, dilution filings 1.
Twins (band+liq+mom+dd): PRPL 0.7709, LITS 0.7771, FMST 0.29, KTTA 0.37, MBIO 0.2354.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D FBYD (Falcon's Beyond Global, Inc.) - accepted 2026-12-18T16:05:03-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001193125-26-503215`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 7.53 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-503215` by Infinite Acquisitions Partners LLC; Item 4 intent words: board, merger, acquisition.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.00%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): REFI 8.77, AP 7.03, VMET 7.57, NCT 8.05, AUDC 9.8.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D AVRX (Avere Therapeutics, Inc.) - accepted 2026-12-18T16:15:03-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001193125-26-503277`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 28 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-503277` by Fairmount Funds Management LLC; Item 4 intent words: board, merger, proxy, director, change of control.
Coverage **ABSTAIN** (DILUTION_RECENT); pre-entry move +0.00%, market value USD 128.2M, dilution filings 2.
Twins (band+liq+mom+dd): RGCO 23.1, CCEC 20.5, RPGL 40.74, TAYD 58.95, MAAS 20.23.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

