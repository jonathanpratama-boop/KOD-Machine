# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-11-30T10:31:32Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 48 (FIRE 20, ABSTAIN 28) over 18 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 27, SEALED 48, SKIP_NOT_OPERATING 11, SKIP_LATE 2, SKIP_NO_TICKER 6, SKIP_REPEAT_90D 4; coverage gaps 1.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 1 | 1 | -1.57% | +5.62% | n/a | n/a |
| ABSTAIN | 1 | 1 | +7.16% | +4.61% | n/a | n/a |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 1 of 1 (100.0%), t n/a: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 84 over 18 signal sessions; events seen: SEALED 84, SKIP_REPEAT_90D 71, SKIP_NO_TICKER 84, SKIP_NOT_IN_UNIVERSE 50, SKIP_NOT_OPERATING 1; coverage gaps 1.
- MEAN (signed edge over the twins) +1.67% over 1 pairs: **accumulating (no look reached)**
- WIN_RATE 1 of 1 (100.0%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 319 over 16 signal sessions; events seen: SEALED 319, SKIP_NOT_IN_UNIVERSE 11, SKIP_NOT_PURCHASE 10905, SKIP_LATE 41, SKIP_NO_TICKER 5, SKIP_NOT_OPERATING 13, SKIP_REPEAT_90D 150; coverage gaps 1.
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 312 over 15 signal sessions; events seen: SEALED 312; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 142, FIRE 170
- Descriptive H20_FIRE: n/a over 0 pairs
- Descriptive H20_ABSTAIN: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 46 over 17 signal sessions; events seen: SEALED 46; coverage gaps 0.
Decision sample: FIRE sets, window H20, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 24, FIRE 22
- Descriptive H20_ABSTAIN: n/a over 0 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +3.65% over 2 pairs in 1 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 2 of 2 (100.0%)
- By family: SEC13D 1 (+5.62%), DILUTION_8K 1 (+1.67%), FORM4 0 (n/a)
- By price band: close_ge_20 2 (+3.65%), close_lt_20 0 (n/a), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 2 | 0.50 | 0.55 | 0.50 | 0.253 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 2 | 1.00 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 2 | 0.00 | 0.50 | 0.20 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 2 | 0.00 | 0.50 | 0.10 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 1 | 1.00 | 0.55 | n/a | 0.202 | 0.250 |
| DILUTION_8K | GAIN0_20 | 1 | 0.00 | 0.50 | 0.60 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 1 | 0.00 | 0.50 | 0.20 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 1 | 0.00 | 0.50 | 0.00 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 0 | | | | | |
| FORM4 | GAIN0_20 | 0 | | | | | |
| FORM4 | FADE10_20 | 0 | | | | | |
| FORM4 | RUN30_20 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 0 | | | | | |
| FORM4_SHARP | GAIN0_20 | 0 | | | | | |
| FORM4_SHARP | FADE10_20 | 0 | | | | | |
| FORM4_SHARP | RUN30_20 | 0 | | | | | |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 0 | | | | | |
| SEC13D_V2 | GAIN0_20 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_20 | 0 | | | | | |
| SEC13D_V2 | FADE10_20 | 0 | | | | | |
| SEC13D_V2 | RUN30_20 | 0 | | | | | |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

423 tags: 100 true, 1 unknown.

## Latest sets

### FORM4_SHARP BFS (SAUL CENTERS, INC.) - filed 2026-11-25, sealed 2026-11-26T10:36:34Z, cutoff 2026-11-27T14:15:00Z
Set `CAT-FORM4_SHARP-0001804456-26-000004`, scan `SCAN-US-2026-11-25-G2_RET30`; signal close 28.45 on 2026-11-25; entry: the entry session's opening print (2026-11-27). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001804456-26-000004` by Pearson David Todd (President & COO); purchases USD 99,719; top executive yes; holding up +4.7%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001804456-26-000004.
Twins (band+liq+mom+dd): BGSI 75.87, NBTX 29.15, USLM 104.68, MSBI 29.13, MLR 47.69, IMKTA 74.57, IIIN 26.7, BAR 35.19, FTK 23.88, EIG 45.84, CMP 22.1, VTOL 38.43, PBAM 80.14, REX 33.74, PLOW 37.62, FSBC 41.94, PKE 23.27, ZBIO 27.13, RIGL 44.63, CWCO 24.74.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP NRGV (Energy Vault Holdings, Inc.) - filed 2026-11-25, sealed 2026-11-26T10:36:34Z, cutoff 2026-11-27T14:15:00Z
Set `CAT-FORM4_SHARP-0001898769-26-000011`, scan `SCAN-US-2026-11-25-G2_RET30`; signal close 3.06 on 2026-11-25; entry: the entry session's opening print (2026-11-27). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001898769-26-000011` by Piconi Robert (Chief Executive Officer); purchases USD 60,750; top executive yes; holding up +0.2%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001898769-26-000011.
Twins (band+liq+mom+dd): DCH 4.2, INTR 4.01, VZLA 2.86, NUVB 4.31.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP KDK (Kodiak AI, Inc.) - filed 2026-11-25, sealed 2026-11-26T10:36:34Z, cutoff 2026-11-27T14:15:00Z
Set `CAT-FORM4_SHARP-0002080471-26-000003`, scan `SCAN-US-2026-11-25-G2_RET30`; signal close 1.23 on 2026-11-25; entry: the entry session's opening print (2026-11-27). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0002080471-26-000003` by Burnette Donald L. (Chief Executive Officer); purchases USD 2,213,400; top executive yes; holding up +7.4%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 2; routine owners 0 of 1; parent CAT-FORM4-0002080471-26-000003.
Twins (band+liq+mom+dd): ARTV 3.95, LENZ 2.99, CTMX 2.24, TOYO 3.41, AIV 1.46, SPRY 3.1, PSEC 1.43, CWH 4.41, INDI 1.56, RLMD 2.89, ACRS 3.735, RCKT 2.43.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP SHMD (SCHMID Group N.V.) - filed 2026-11-25, sealed 2026-11-26T10:36:34Z, cutoff 2026-11-27T14:15:00Z
Set `CAT-FORM4_SHARP-0002125667-26-000005`, scan `SCAN-US-2026-11-25-G2_RET30`; signal close 1.89 on 2026-11-25; entry: the entry session's opening print (2026-11-27). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0002125667-26-000005` by Schuetz Arthur Josef Hermann (CFO Schmid Group N.V.); purchases USD 103,885,740,000; top executive yes; holding up +142.5%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0002125667-26-000005.
Twins (band+liq+mom+dd): GYRE 4.14, PSNY 2.4, IMDX 2.265, CNXU 1.55, TTGT 2.08, PODC 1.77, BMM 2.47, IXHL 2.16, FRMM 2.35, HOVR 1.07, SSII 1.24, HURA 1.28, ALTI 1.31, OWLT 3.08, GSIT 2.605, AIXI 1.46, UPLD 1.53, GEOS 2.23, DFNS 1.21, CYAB 1.53.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### SEC13D XGPU (Reliance Global Group, Inc.) - accepted 2026-11-27T16:09:56-05:00, sealed 2026-11-27T23:04:06Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-SEC13D-0001493152-26-054496`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 1.62 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Filing `0001493152-26-054496` by Beyman Ezra; Item 4 intent words: board, director.
Coverage **ABSTAIN** (MICROCAP); pre-entry move +0.00%, market value USD 2.9M, dilution filings 0.
Twins (band+liq+mom+dd): UK 1.03, ANTA 1.19, CITR 1.9435, YHC 1.56, EEIQ 3.04.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D_V2 XGPU (Reliance Global Group, Inc.) - accepted 2026-11-27T16:09:56-05:00, sealed 2026-11-27T23:04:23Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-SEC13D_V2-0001493152-26-054496`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 1.62 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001493152-26-054496` by Beyman Ezra; cover page max 17.9% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (MICROCAP); market value USD 2.9M from XBRL; parent CAT-SEC13D-0001493152-26-054496.
Twins (band+liq+mom+dd): UK 1.03, ANTA 1.19, CITR 1.9435, YHC 1.56, EEIQ 3.04, ASTC 3.06, KLRS 1.33, BTOC 1.45, NCI 3.5395, AHT 1.81, AIFA 2.81, KYNB 2.29, ELWT 3.02, CTRM 1.06, SUNE 1.78, TNON 1.1, ISPC 3.18, BIAF 1.46, NNVC 1.16, ARBK 1.048.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### DILUTION_8K PPCB - event `0001493152-26-054492`, accepted 2026-11-27T16:01:33-05:00, sealed 2026-11-27T23:04:38Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-054492`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 1.86 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): LFT 3.65, SCOR 3.3, SIEB 1.75, RAVE 2.01, NXTT 4.31.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### DILUTION_8K GURE - event `0001493152-26-054508`, accepted 2026-11-27T16:45:12-05:00, sealed 2026-11-27T23:04:38Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-054508`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 2.7 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): OKYO 1.35, TXMD 1.79, MGIH 1.17, ISPR 1.27, LND 3.15.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 IESC (IES Holdings, Inc.) - filed 2026-11-27, sealed 2026-11-30T10:31:23Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4-0001048268-26-000191`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 178.64 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Form 4 `0001048268-26-000191` (1 filing(s)) by Gendell David B. (director).
Coverage **FIRE**; purchases USD 653,000, owners 1, top executive no, lag 3 days.
Twins (band+liq+mom+dd): MSTR 81.62, GRAL 106.54, RDDT 93.83, NTNX 46.5, TWST 109.88.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 WRD (WeRide Inc.) - filed 2026-11-27, sealed 2026-11-30T10:31:23Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4-0001104659-26-132349`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 3.16 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-132349` (1 filing(s)) by Han Tony Xu (Chairman and CEO).
Coverage **FIRE**; purchases USD 593,912, owners 1, top executive yes, lag 3 days.
Twins (band+liq+mom+dd): RILY 2.96, SPCE 1.14, DDD 1.5, IAUX 1.17, CRBP 3.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 GLBS (GLOBUS MARITIME LTD) - filed 2026-11-27, sealed 2026-11-30T10:31:23Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4-0001104659-26-132362`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 2.66 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-132362` (1 filing(s)) by Feidakis Georgios (director).
Coverage **FIRE**; purchases USD 220,500, owners 1, top executive no, lag 3 days.
Twins (band+liq+mom+dd): CEPL 2.59, MGNX 2.35, ARMP 3.06, COYA 3.61, IKT 1.65.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 BETA (BETA Technologies, Inc.) - filed 2026-11-27, sealed 2026-11-30T10:31:23Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4-0001193125-26-480448`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 17.16 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-480448` (1 filing(s)) by Stone Michael Robert (director).
Coverage **FIRE**; purchases USD 1,601,932, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): NNE 9.54, WOLF 18.63, CMPS 9.57, GRPN 10.88, INIO 13.02.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 QTRX (Quanterix Corp) - filed 2026-11-27, sealed 2026-11-30T10:31:23Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4-0001207928-26-000012`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 1.875 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Form 4 `0001207928-26-000012` (1 filing(s)) by DONNELLY WILLIAM P (director).
Coverage **FIRE**; purchases USD 542,500, owners 1, top executive no, lag 3 days.
Twins (band+liq+mom+dd): NUCL 2.65, RCT 1.49, CNTN 1.29, LICN 1.01, KGEI 4.33.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 THFF (FIRST FINANCIAL CORP /IN/) - filed 2026-11-27, sealed 2026-11-30T10:31:23Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4-0001300058-26-000002`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 74.13 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Form 4 `0001300058-26-000002` (1 filing(s)) by Brighton William Curtis (director).
Coverage **FIRE**; purchases USD 73,239, owners 1, top executive no, lag 2 days.
Twins (band+liq+mom+dd): QCRH 98.68, SRCE 87.01, KFRC 56.01, STAA 24.68, WABC 58.5.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 CCG (Cheche Group Inc.) - filed 2026-11-27, sealed 2026-11-30T10:31:23Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4-0001493152-26-054493`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 11.2 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-054493` (1 filing(s)) by Zhang Lei (Chief Executive Officer).
Coverage **FIRE**; purchases USD 1,243,200, owners 1, top executive yes, lag 2 days.
Twins (band+liq+mom+dd): COE 11.5, ATRA 8.52, MDRR 10.48, MFI 8.575, ASPS 5.58.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

