# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-04T10:33:46Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 56 (FIRE 22, ABSTAIN 34) over 21 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 35, SEALED 56, SKIP_NOT_OPERATING 13, SKIP_LATE 2, SKIP_NO_TICKER 9, SKIP_REPEAT_90D 8; coverage gaps 1.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 2 | 2 | +4.60% | +12.12% | 1.87 | 0.1566 |
| ABSTAIN | 3 | 2 | -16.50% | -15.49% | -0.69 | 0.6931 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 2 of 2 (100.0%), t n/a: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 96 over 21 signal sessions; events seen: SEALED 96, SKIP_REPEAT_90D 80, SKIP_NO_TICKER 110, SKIP_NOT_IN_UNIVERSE 57, SKIP_NOT_OPERATING 1; coverage gaps 1.
- MEAN (signed edge over the twins) +10.08% over 6 pairs: **accumulating (no look reached)**
- WIN_RATE 4 of 6 (66.7%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 365 over 20 signal sessions; events seen: SEALED 365, SKIP_NOT_IN_UNIVERSE 13, SKIP_NOT_PURCHASE 13857, SKIP_LATE 41, SKIP_NO_TICKER 10, SKIP_NOT_OPERATING 15, SKIP_REPEAT_90D 193; coverage gaps 1.
- MEAN (signed edge over the twins) -1.96% over 9 pairs: **accumulating (no look reached)**
- WIN_RATE 3 of 9 (33.3%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 357 over 19 signal sessions; events seen: SEALED 357; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 166, FIRE 191
- Descriptive H20_FIRE: -5.15% over 4 pairs
- Descriptive H20_ABSTAIN: +0.30% over 5 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 54 over 20 signal sessions; events seen: SEALED 54; coverage gaps 0.
Decision sample: FIRE sets, window H20, 1 distinct entry week(s).
- MEAN (signed edge over the twins) +22.47% over 1 pairs: **accumulating (no look reached)**
- WIN_RATE 1 of 1 (100.0%): **accumulating (no look reached)**
- Classes: ABSTAIN 28, FIRE 26
- Descriptive H20_ABSTAIN: -9.29% over 2 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=DURING: +22.47% over 1 pairs
- Descriptive split SHARES_SOURCE=XBRL: +22.47% over 1 pairs
- Descriptive split STRONG_INTENT=False: +22.47% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +3.95% over 17 pairs in 3 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 9 of 17 (52.9%)
- By family: SEC13D 2 (+12.12%), DILUTION_8K 6 (+10.08%), FORM4 9 (-1.96%)
- By price band: close_ge_20 12 (-0.57%), close_lt_20 5 (+14.79%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 5 | 0.40 | 0.55 | 0.52 | 0.263 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 5 | 0.60 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 5 | 0.40 | 0.50 | 0.28 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 5 | 0.00 | 0.50 | 0.04 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 6 | 0.67 | 0.55 | n/a | 0.236 | 0.250 |
| DILUTION_8K | GAIN0_20 | 6 | 0.17 | 0.50 | 0.37 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 6 | 0.33 | 0.50 | 0.40 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 6 | 0.00 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 9 | 0.33 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 9 | 0.22 | 0.50 | 0.51 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 9 | 0.11 | 0.50 | 0.20 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 9 | 0.00 | 0.50 | 0.02 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 9 | 0.33 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 9 | 0.22 | 0.50 | 0.45 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 9 | 0.11 | 0.50 | 0.18 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 9 | 0.00 | 0.50 | 0.01 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 2 | 1.00 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 3 | 0.33 | 0.55 | 0.27 | 0.269 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 3 | 0.67 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 3 | 0.67 | 0.50 | 0.59 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 3 | 0.00 | 0.50 | 0.06 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

548 tags: 138 true, 1 unknown.

## Latest sets

### SEC13D_V2 GRDX (GridAI Power Corp.) - accepted 2026-12-03T09:53:54-05:00, sealed 2026-12-04T00:48:58Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-SEC13D_V2-0001104659-26-134151`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 3.53 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001104659-26-134151` by D'Onofrio Nicholas Robert; cover page max 7.79% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); market value USD 36.2M from XBRL; parent CAT-SEC13D-0001104659-26-134151.
Twins (band+liq+mom+dd): VIVK 1.3, CD 4.5, TAOX 1.99, BRAI 1.39, KLC 1.04, CNXU 1.66, AIXI 2.14, DKI 1.1, REA 4.49, DDL 1.63, SCYX 2.64, HYPD 2.12, BBOT 1.66, KGEI 4.46, ELVA 4.16, CLRO 3.88, LSAK 3.09, NNDM 1.18, UP 1.26, NTCL 1.9.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### DILUTION_8K CNM - event `0001193125-26-485974`, accepted 2026-12-03T07:41:36-05:00, sealed 2026-12-04T00:49:21Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-485974`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 41.24 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move -3.73%.
Twins (band+liq+mom+dd): AFRM 64.11, ETSY 82.12, FIVE 213.97, W 99.18, TTAN 71.32.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### DILUTION_8K BNGO - event `0001411690-26-000062`, accepted 2026-12-03T16:02:58-05:00, sealed 2026-12-04T00:49:21Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-DILUTION_8K-0001411690-26-000062`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 1.01 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): JRVR 2.77, FBYD 4.4, ADAG 1.7, RGP 2.35, HYPD 2.12.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### DILUTION_8K TCI - event `0001628280-26-077125`, accepted 2026-12-03T16:29:31-05:00, sealed 2026-12-04T00:49:21Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-DILUTION_8K-0001628280-26-077125`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 45.21 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): COFS 33.55, HNVR 20.34, WTBA 27.64, ULH 28.56, FDBC 62.53.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### DILUTION_8K FTFT - event `0001213900-26-126486`, accepted 2026-12-03T16:30:14-05:00, sealed 2026-12-04T00:49:21Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-DILUTION_8K-0001213900-26-126486`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 3.31 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): DGNX 1.08, NNDM 1.18, THM 1.44, REA 4.49, OWLT 3.14.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### DILUTION_8K SR - event `0001193125-26-487114`, accepted 2026-12-03T16:51:36-05:00, sealed 2026-12-04T00:49:21Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-487114`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 85.52 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): FUL 50.67, SSD 197.3, PEB 21.89, AVNT 46.42, MAC 24.02.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### DILUTION_8K FBDT - event `0001493152-26-055282`, accepted 2026-12-03T17:00:36-05:00, sealed 2026-12-04T00:49:21Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-055282`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 0.83 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): DXF 0.2352, TMDE 0.4605, GBR 0.5788, TC 0.7987, COOT 0.2819.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 ABTC (American Bitcoin Corp.) - filed 2026-12-03, sealed 2026-12-04T10:33:35Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4-0001193125-26-485881`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 5.01 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-485881` (2 filing(s)) by Mateen Justin (director), Busch Richard (director).
Coverage **FIRE**; purchases USD 4,307,674, owners 2, top executive no, lag 1 days.
Twins (band+liq+mom+dd): ALMU 6.52, ARCT 9.51, CHPT 8.44, HY 19.01, ANGI 5.21.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 ADEA (Adeia Inc.) - filed 2026-12-03, sealed 2026-12-04T10:33:35Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4-0001193125-26-486933`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 15.99 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-486933` (2 filing(s)) by MOLONEY DANIEL M (director), VIJ SANDEEP (director).
Coverage **FIRE**; purchases USD 260,971, owners 2, top executive no, lag 1 days.
Twins (band+liq+mom+dd): MFA 6.12, MBLY 5.04, NNE 9.96, STNE 7.34, CRGY 10.82.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 KRT (Karat Packaging Inc.) - filed 2026-12-03, sealed 2026-12-04T10:33:35Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4-0001213900-26-126457`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 35.07 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Form 4 `0001213900-26-126457` (1 filing(s)) by Yu Alan (Chief Executive Officer).
Coverage **FIRE**; purchases USD 1,136,975, owners 1, top executive yes, lag 0 days.
Twins (band+liq+mom+dd): LQDT 33.36, VLGEA 33.31, CENT 34.93, KRUS 25.09, WRLD 123.76.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 FBDT (First Breach, Inc.) - filed 2026-12-03, sealed 2026-12-04T10:33:35Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4-0001213900-26-126592`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 0.83 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Form 4 `0001213900-26-126592` (1 filing(s)) by BASOLIS ELBERT G JR (director).
Coverage **FIRE**; purchases USD 2,000,000, owners 1, top executive no, lag 3 days.
Twins (band+liq+mom+dd): VTGN 0.1782, TMDE 0.4605, TC 0.7987, YTRA 0.7729, WIMI 0.492.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 JBS (JBS N.V.) - filed 2026-12-03, sealed 2026-12-04T10:33:35Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4-0001213900-26-126612`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 12.64 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Form 4 `0001213900-26-126612` (2 filing(s)) by Batista Joesley Mendonca (director), Batista Wesley Mendonca (director).
Coverage **FIRE**; purchases USD 9,492,210, owners 2, top executive no, lag 2 days.
Twins (band+liq+mom+dd): BEKE 18.46, ERIC 10.43, CAG 14.79, LFST 13.78, VLY 13.31.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 JMSB (John Marshall Bancorp, Inc.) - filed 2026-12-03, sealed 2026-12-04T10:33:35Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4-0001318894-26-000007`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 22.06 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Form 4 `0001318894-26-000007` (1 filing(s)) by Kinney Jonathan Craig (director).
Coverage **FIRE**; purchases USD 54,254, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): USLM 113.16, SCL 68.46, BWFG 67.69, LEGH 29.39, BY 36.33.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 COSM (Cosmos Health Inc.) - filed 2026-12-03, sealed 2026-12-04T10:33:35Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4-0001477932-26-007386`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 2.89 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Form 4 `0001477932-26-007386` (1 filing(s)) by Siokas Grigorios (Chief Executive Officer).
Coverage **FIRE**; purchases USD 165,000, owners 1, top executive yes, lag 1 days.
Twins (band+liq+mom+dd): WKHS 3.48, USEA 3.52, CAMP 4.75, PRLD 4.61, CDXS 1.37.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 BNGO (Bionano Genomics, Inc.) - filed 2026-12-03, sealed 2026-12-04T10:33:35Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4-0001746822-26-000007`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 1.01 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Form 4 `0001746822-26-000007` (1 filing(s)) by Luderer Albert (Interim Chief Executive).
Coverage **FIRE**; purchases USD 110,999, owners 1, top executive yes, lag 2 days.
Twins (band+liq+mom+dd): TLYS 2.91, AUNA 3.89, SDOT 3, EXOD 3.66, DDL 1.63.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

