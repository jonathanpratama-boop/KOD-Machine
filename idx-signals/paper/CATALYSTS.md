# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-21T10:58:13Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 81 (FIRE 31, ABSTAIN 50) over 28 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 38, SEALED 81, SKIP_NOT_OPERATING 17, SKIP_LATE 7, SKIP_NO_TICKER 10, SKIP_REPEAT_90D 15; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 13 | 10 | -2.45% | +7.14% | 0.32 | 0.3773 |
| ABSTAIN | 17 | 9 | -14.51% | -1.93% | -0.65 | 0.7338 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 8 of 13 (61.5%), t 1.34: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 128 over 28 signal sessions; events seen: SEALED 128, SKIP_REPEAT_90D 111, SKIP_NO_TICKER 149, SKIP_NOT_IN_UNIVERSE 93, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +3.20% over 59 pairs: **accumulating (no look reached)**
- WIN_RATE 31 of 59 (52.5%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 375 over 22 signal sessions; events seen: SEALED 375, SKIP_NOT_IN_UNIVERSE 25, SKIP_NOT_PURCHASE 20963, SKIP_LATE 300, SKIP_NO_TICKER 15, SKIP_NOT_OPERATING 17, SKIP_REPEAT_90D 209; coverage gaps 1.
- MEAN (signed edge over the twins) +0.39% over 204 pairs: **accumulating (no look reached)**
- WIN_RATE 105 of 204 (51.5%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 369 over 21 signal sessions; events seen: SEALED 369; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 174, FIRE 195
- Descriptive H20_FIRE: +0.46% over 119 pairs
- Descriptive H20_ABSTAIN: +0.69% over 83 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 79 over 27 signal sessions; events seen: SEALED 79; coverage gaps 0.
Decision sample: FIRE sets, window H20, 4 distinct entry week(s).
- MEAN (signed edge over the twins) -16.87% over 14 pairs: **accumulating (no look reached)**
- WIN_RATE 8 of 14 (57.1%): **accumulating (no look reached)**
- Classes: ABSTAIN 43, FIRE 36
- Descriptive H20_ABSTAIN: -4.50% over 14 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=AFTER: +1.87% over 7 pairs
- Descriptive split POSITION=DURING: -35.60% over 7 pairs
- Descriptive split SHARES_SOURCE=COVER_PAGE: -160.52% over 2 pairs
- Descriptive split SHARES_SOURCE=XBRL: +7.08% over 12 pairs
- Descriptive split STRONG_INTENT=False: -18.83% over 13 pairs
- Descriptive split STRONG_INTENT=True: +8.68% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +1.31% over 276 pairs in 12 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 144 of 276 (52.2%)
- By family: SEC13D 13 (+7.14%), DILUTION_8K 59 (+3.20%), FORM4 204 (+0.39%)
- By price band: close_ge_20 100 (-0.97%), close_lt_20 176 (+2.61%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 30 | 0.37 | 0.55 | 0.27 | 0.266 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 30 | 0.63 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 30 | 0.40 | 0.50 | 0.51 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 30 | 0.13 | 0.50 | 0.13 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 59 | 0.53 | 0.55 | n/a | 0.250 | 0.250 |
| DILUTION_8K | GAIN0_20 | 60 | 0.33 | 0.50 | 0.31 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 60 | 0.45 | 0.50 | 0.47 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 60 | 0.20 | 0.50 | 0.13 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 204 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 204 | 0.31 | 0.50 | 0.33 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 204 | 0.31 | 0.50 | 0.39 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 204 | 0.03 | 0.50 | 0.09 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 202 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 202 | 0.31 | 0.50 | 0.31 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 202 | 0.31 | 0.50 | 0.39 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 202 | 0.03 | 0.50 | 0.08 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 2 | 1.00 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 28 | 0.36 | 0.55 | 0.25 | 0.267 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 28 | 0.57 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 28 | 0.43 | 0.50 | 0.55 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 28 | 0.14 | 0.50 | 0.13 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

684 tags: 178 true, 2 unknown.

## Latest sets

### DILUTION_8K NEXT - event `0001612720-26-000066`, accepted 2026-12-17T16:26:30-05:00, sealed 2026-12-18T23:17:37Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-DILUTION_8K-0001612720-26-000066`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 6.15 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +8.47%.
Twins (band+liq+mom+dd): DLO 12.855, MAT 14.02, WU 6.03, DNOW 13.09, BCRX 7.18.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.40; FADE10_20 p=0.33; RUN30_20 p=0.13.

### DILUTION_8K SRXH - event `0001493152-26-057225`, accepted 2026-12-17T16:45:25-05:00, sealed 2026-12-18T23:17:37Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-057225`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 0.567 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move -4.55%.
Twins (band+liq+mom+dd): PLG 0.7382, IHRT 0.3665, AVXL 0.6205, JELD 0.6158, CRDL 0.7625.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.40; FADE10_20 p=0.33; RUN30_20 p=0.13.

### DILUTION_8K PTN - event `0001493152-26-057235`, accepted 2026-12-17T17:00:25-05:00, sealed 2026-12-18T23:17:37Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-057235`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 3.85 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +4.05%.
Twins (band+liq+mom+dd): RNTZ 3.28, ARTW 2.62, CURX 3.82, IOTR 1.421, TNMG 1.52.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.40; FADE10_20 p=0.33; RUN30_20 p=0.13.

### DILUTION_8K DBCA - event `0001213900-26-130594`, accepted 2026-12-17T18:25:31-05:00, sealed 2026-12-18T23:17:37Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-DILUTION_8K-0001213900-26-130594`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 10.15 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.20%.
Twins (band+liq+mom+dd): CEPV 10.26, CHEC 10.38, PACH 10.46, CXII 10.35, CUB 11.02.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.40; FADE10_20 p=0.33; RUN30_20 p=0.13.

### DILUTION_8K JUNS - event `0001493152-26-057454`, accepted 2026-12-18T16:58:54-05:00, sealed 2026-12-18T23:17:37Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-057454`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 3.2 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): IZEA 2.67, SJ 1.08, HUIZ 2.45, AMBO 2.2419, GRAN 1.73.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.40; FADE10_20 p=0.33; RUN30_20 p=0.13.

### DILUTION_8K DTST - event `0001731122-26-001536`, accepted 2026-12-18T17:06:51-05:00, sealed 2026-12-18T23:17:37Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-DILUTION_8K-0001731122-26-001536`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 1.93 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): ATOS 1.545, ANPA 1.18, AGRZ 1.02, CUVL 3.39, SORA 1.65.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.40; FADE10_20 p=0.33; RUN30_20 p=0.13.

### DILUTION_8K SLTE - event `0001193125-26-503413`, accepted 2026-12-18T17:08:15-05:00, sealed 2026-12-18T23:17:37Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-503413`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 10.04 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): SPT 9.27, DNA 7.27, STDN 8.44, KELYA 11.95, LTGO 11.83.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.40; FADE10_20 p=0.33; RUN30_20 p=0.13.

### SEC13D LIMN (Liminatus Pharma, Inc.) - accepted 2026-12-18T21:31:38-05:00, sealed 2026-12-21T10:29:55Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001104659-26-139284`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 4.35 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-139284` by Quantinum Investment Co., Ltd.; Item 4 intent words: board, director.
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); pre-entry move +0.00%, market value USD 5.8M, dilution filings 1.
Twins (band+liq+mom+dd): INTJ 2.545, QTI 2.21, DCM 3.95, NEUP 2.91, CNSP 4.48.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.13.

### SEC13D_V2 LIMN (Liminatus Pharma, Inc.) - accepted 2026-12-18T21:31:38-05:00, sealed 2026-12-21T10:30:09Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D_V2-0001104659-26-139284`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 4.35 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001104659-26-139284` by Quantinum Investment Co., Ltd.; cover page max 7.7% of class; strong intent: none; Item 5(c): no transactions.
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); market value USD 5.8M from XBRL; parent CAT-SEC13D-0001104659-26-139284.
Twins (band+liq+mom+dd): INTJ 2.545, QTI 2.21, DCM 3.95, NEUP 2.91, CNSP 4.48, PN 2.32, CCEL 4.73, BLIV 3.69, KMRK 1.36, ZDAI 1.26, IFBD 1.59, MWC 1.53, LEDS 1.94, AMS 1.13, NICM 4.36, VAI 2.86, GNSS 1.39, SWVL 4.59, SNT 2.07, APYX 2.64.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.43; RUN30_20 p=0.14; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### FORM4 EP (EMPIRE PETROLEUM CORP) - filed 2026-12-18, sealed 2026-12-21T10:58:00Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4-0001072613-26-000974`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 3.21 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Form 4 `0001072613-26-000974` (1 filing(s)) by Mulacek Phil E (director).
Coverage **FIRE**; purchases USD 73,807, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): RDI 1.95, AAME 1.46, PLYX 2.55, SER 1.96, THH 1.72.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03.

### FORM4 ELUT (ELUTIA INC.) - filed 2026-12-18, sealed 2026-12-21T10:58:00Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4-0001104659-26-139192`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 1.03 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-139192` (2 filing(s)) by RAKIN KEVIN (director), HighCape Partners GP II, LLC (officer), HighCape Partners GP II, L.P. (officer), HighCape Partners QP II, L.P. (officer), Ferguson Matthew (CHIEF FINANCIAL OFFICER).
Coverage **FIRE**; purchases USD 392,400, owners 5, top executive yes, lag 1 days.
Twins (band+liq+mom+dd): MOGU 2.1, SJ 1.08, FOXX 2.41, JF 1.06, LBGJ 2.89.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03.

### FORM4 SPTX (Seaport Therapeutics, Inc.) - filed 2026-12-18, sealed 2026-12-21T10:58:00Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4-0001193125-26-502097`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 20.7 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-502097` (3 filing(s)) by Gladstein Lana (General Counsel), PETERSON SANDRA E (director), HOMBACH ROBERT J. (director).
Coverage **FIRE**; purchases USD 749,970, owners 3, top executive no, lag 228 days.
Twins (band+liq+mom+dd): TSAT 56.21, ZLAB 25, TRNS 108.21, ATHM 22.64, LLYVA 110.7.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03.

### FORM4 PFX (PhenixFIN Corp) - filed 2026-12-18, sealed 2026-12-21T10:58:00Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4-0001213900-26-131061`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 44.48 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Form 4 `0001213900-26-131061` (1 filing(s)) by Lorber David A (CHAIRMAN AND CEO).
Coverage **FIRE**; purchases USD 196,836, owners 1, top executive yes, lag 0 days.
Twins (band+liq+mom+dd): MAYS 43.89, AUBN 26.89, FORTY 127.38, PHOE 20.5, DGICB 36.4.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03.

### FORM4 CLNE (Clean Energy Fuels Corp.) - filed 2026-12-18, sealed 2026-12-21T10:58:00Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4-0001411833-26-000016`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 1.24 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Form 4 `0001411833-26-000016` (1 filing(s)) by Corbus Barclay (PRESIDENT AND CEO).
Coverage **FIRE**; purchases USD 56,977, owners 1, top executive yes, lag 0 days.
Twins (band+liq+mom+dd): WOOF 1.34, CAPR 1.64, CSHR 3.3, DNUT 2.82, DBI 3.56.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03.

### FORM4 AMS (AMERICAN SHARED HOSPITAL SERVICES) - filed 2026-12-18, sealed 2026-12-21T10:58:00Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4-0001437749-26-040306`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 1.13 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Form 4 `0001437749-26-040306` (1 filing(s)) by Stachowiak Raymond C (Executive Chairman).
Coverage **FIRE**; purchases USD 56,293, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): INTJ 2.545, CCEL 4.73, SWVL 4.59, DSY 3.03, LEDS 1.94.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03.

