# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-04T10:34:56Z). Nothing here is a result until a look is reached.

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

Sets 365 over 20 signal sessions; events seen: SEALED 365; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 171, FIRE 194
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

### FORM4_SHARP ABTC (American Bitcoin Corp.) - filed 2026-12-03, sealed 2026-12-04T10:34:46Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-485881`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 5.01 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-485881` by Mateen Justin (director), Busch Richard (director); purchases USD 4,307,674; top executive no; holding up +137.1%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 2; parent CAT-FORM4-0001193125-26-485881.
Twins (band+liq+mom+dd): ALMU 6.52, ARCT 9.51, CHPT 8.44, HY 19.01, ANGI 5.21, VRA 5.45, STDN 8.09, NMAX 7.32, NXRT 15.02, EAF 7.56, CUE 8.71, LYTS 15.34, ADIG 9.96, TSSI 5.44, SIND 10.7, PRAA 10.79, ILPT 5.52, NLOP 6.86, XRPN 8, PAYP 13.35.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP ADEA (Adeia Inc.) - filed 2026-12-03, sealed 2026-12-04T10:34:46Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-486933`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 15.99 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-486933` by MOLONEY DANIEL M (director), VIJ SANDEEP (director); purchases USD 260,971; top executive no; holding up +29.1%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 2; parent CAT-FORM4-0001193125-26-486933.
Twins (band+liq+mom+dd): MFA 6.12, MBLY 5.04, NNE 9.96, STNE 7.34, CRGY 10.82, EROC 7.92, SBSW 8.7, FLNC 5.56, AADX 8.65, ALKT 12.49, AESI 6.25, QUBT 6.21, NRIX 15.36, XE 9.39, TAL 9.36, BFLY 6.15, ALM 8.15, NESR 19.92, UGP 5.34, EXK 7.13.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP KRT (Karat Packaging Inc.) - filed 2026-12-03, sealed 2026-12-04T10:34:46Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001213900-26-126457`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 35.07 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001213900-26-126457` by Yu Alan (Chief Executive Officer); purchases USD 1,136,975; top executive yes; holding up +0.5%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001213900-26-126457.
Twins (band+liq+mom+dd): LQDT 33.36, VLGEA 33.31, CENT 34.93, KRUS 25.09, WRLD 123.76, TGS 20.27, DGP 108.451, HOV 74.57, TBN 25.16, CTRN 36.63, BXC 60.06, NGNE 24.43, KOP 31.85.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP FBDT (First Breach, Inc.) - filed 2026-12-03, sealed 2026-12-04T10:34:46Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001213900-26-126592`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 0.83 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001213900-26-126592` by BASOLIS ELBERT G JR (director); purchases USD 2,000,000; top executive no; holding up +43.2%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001213900-26-126592.
Twins (band+liq+mom+dd): VTGN 0.1782, TMDE 0.4605, TC 0.7987, YTRA 0.7729, WIMI 0.492, COOT 0.2819, INAB 0.8912, SLND 0.6862, DXF 0.2352, WETH 0.85, IVDA 0.2138, HTLM 1, TELA 0.82, AXNX 0.9401, CNTX 0.1956, CRGO 0.6, GBR 0.5788, MKZR 0.9919, AIFF 0.94, NYXH 0.8498.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP JBS (JBS N.V.) - filed 2026-12-03, sealed 2026-12-04T10:34:46Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001213900-26-126612`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 12.64 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001213900-26-126612` by Batista Joesley Mendonca (director), Batista Wesley Mendonca (director); purchases USD 9,492,210; top executive no; holding up +8.5%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 2; routine owners 0 of 2; parent CAT-FORM4-0001213900-26-126612.
Twins (band+liq+mom+dd): BEKE 18.46, ERIC 10.43, CAG 14.79, LFST 13.78, VLY 13.31, OWL 10.09, RKT 14.9, CPNG 16.68.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP JMSB (John Marshall Bancorp, Inc.) - filed 2026-12-03, sealed 2026-12-04T10:34:46Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001318894-26-000007`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 22.06 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001318894-26-000007` by Kinney Jonathan Craig (director); purchases USD 54,254; top executive no; holding up +0.9%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001318894-26-000007.
Twins (band+liq+mom+dd): USLM 113.16, SCL 68.46, BWFG 67.69, LEGH 29.39, BY 36.33, WABC 56.93, AIN 68.29, BHRB 67.88, RRBI 98.92, UVE 46.54, UNTY 55.39, AVBH 34.1, KFRC 55.22, MSEX 58.7, BCAL 21.16, CBU 60.22, OSBC 23.56, TRST 54.65, CCBG 47.91, SAFT 103.91.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP COSM (Cosmos Health Inc.) - filed 2026-12-03, sealed 2026-12-04T10:34:46Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001477932-26-007386`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 2.89 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001477932-26-007386` by Siokas Grigorios (Chief Executive Officer); purchases USD 165,000; top executive yes; holding up +8.3%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001477932-26-007386.
Twins (band+liq+mom+dd): WKHS 3.48, USEA 3.52, CAMP 4.75, PRLD 4.61, CDXS 1.37, SABS 3.42, ANVS 1.36, ELOG 2.42, SAGT 1.04, SPWH 1.41, DH 1.49, SHIM 3.36, GCL 1.62, KXIN 3.13, RSSS 3.16, SMRT 1.62, AYTU 2.68, OKUR 3.36, CGEN 2.39, FLX 1.52.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP BNGO (Bionano Genomics, Inc.) - filed 2026-12-03, sealed 2026-12-04T10:34:46Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001746822-26-000007`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 1.01 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001746822-26-000007` by Luderer Albert (Interim Chief Executive); purchases USD 110,999; top executive yes; holding up n/a.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001746822-26-000007.
Twins (band+liq+mom+dd): TLYS 2.91, AUNA 3.89, SDOT 3, EXOD 3.66, DDL 1.63, KGEI 4.46, TLSI 2.49, SEV 1.55, DGNX 1.08, EVEX 1.43, WFF 1.05, GSIT 3.18, HSDT 1.58, SRTS 2.21, TRUG 1.73, PEW 1.36, AIXI 2.14, IMDX 2.09, ELDN 1.97, TSQ 1.32.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

