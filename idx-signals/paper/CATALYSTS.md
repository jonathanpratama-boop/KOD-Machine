# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-22T10:29:10Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 82 (FIRE 31, ABSTAIN 51) over 29 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 38, SEALED 82, SKIP_NOT_OPERATING 17, SKIP_LATE 7, SKIP_NO_TICKER 10, SKIP_REPEAT_90D 16; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 15 | 11 | -1.45% | +6.18% | 0.32 | 0.3766 |
| ABSTAIN | 17 | 9 | -14.51% | -1.93% | -0.65 | 0.7338 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 9 of 15 (60.0%), t 1.33: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 132 over 29 signal sessions; events seen: SEALED 132, SKIP_REPEAT_90D 116, SKIP_NO_TICKER 157, SKIP_NOT_IN_UNIVERSE 98, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +3.61% over 62 pairs: **accumulating (no look reached)**
- WIN_RATE 33 of 62 (53.2%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 375 over 22 signal sessions; events seen: SEALED 375, SKIP_NOT_IN_UNIVERSE 25, SKIP_NOT_PURCHASE 20963, SKIP_LATE 300, SKIP_NO_TICKER 15, SKIP_NOT_OPERATING 17, SKIP_REPEAT_90D 209; coverage gaps 1.
- MEAN (signed edge over the twins) +0.57% over 225 pairs: **accumulating (no look reached)**
- WIN_RATE 116 of 225 (51.6%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 375 over 22 signal sessions; events seen: SEALED 375; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 177, FIRE 198
- Descriptive H20_FIRE: +0.91% over 130 pairs
- Descriptive H20_ABSTAIN: +0.62% over 95 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 80 over 28 signal sessions; events seen: SEALED 80; coverage gaps 0.
Decision sample: FIRE sets, window H20, 4 distinct entry week(s).
- MEAN (signed edge over the twins) -15.68% over 16 pairs: **accumulating (no look reached)**
- WIN_RATE 9 of 16 (56.2%): **accumulating (no look reached)**
- Classes: ABSTAIN 44, FIRE 36
- Descriptive H20_ABSTAIN: -4.50% over 14 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=AFTER: -2.45% over 8 pairs
- Descriptive split POSITION=DURING: -28.91% over 8 pairs
- Descriptive split SHARES_SOURCE=COVER_PAGE: -160.52% over 2 pairs
- Descriptive split SHARES_SOURCE=XBRL: +5.02% over 14 pairs
- Descriptive split STRONG_INTENT=False: -17.30% over 15 pairs
- Descriptive split STRONG_INTENT=True: +8.68% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +1.47% over 302 pairs in 13 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 158 of 302 (52.3%)
- By family: SEC13D 15 (+6.18%), DILUTION_8K 62 (+3.61%), FORM4 225 (+0.57%)
- By price band: close_ge_20 109 (-1.79%), close_lt_20 193 (+3.31%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 32 | 0.38 | 0.55 | 0.30 | 0.265 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 32 | 0.62 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 32 | 0.38 | 0.50 | 0.48 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 32 | 0.12 | 0.50 | 0.13 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 62 | 0.53 | 0.55 | n/a | 0.249 | 0.250 |
| DILUTION_8K | GAIN0_20 | 63 | 0.33 | 0.50 | 0.31 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 63 | 0.44 | 0.50 | 0.46 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 63 | 0.19 | 0.50 | 0.13 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 225 | 0.52 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 225 | 0.34 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 225 | 0.29 | 0.50 | 0.38 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 225 | 0.04 | 0.50 | 0.09 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 225 | 0.53 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 225 | 0.34 | 0.50 | 0.33 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 225 | 0.29 | 0.50 | 0.38 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 225 | 0.04 | 0.50 | 0.09 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 189 | 0.57 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 30 | 0.37 | 0.55 | 0.27 | 0.266 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 30 | 0.57 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 30 | 0.40 | 0.50 | 0.52 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 30 | 0.13 | 0.50 | 0.13 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

719 tags: 185 true, 2 unknown.

## Latest sets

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

### FORM4_SHARP EP (EMPIRE PETROLEUM CORP) - filed 2026-12-18, sealed 2026-12-21T10:59:09Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4_SHARP-0001072613-26-000974`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 3.21 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001072613-26-000974` by Mulacek Phil E (director); purchases USD 73,807; top executive no; holding up +2.4%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001072613-26-000974.
Twins (band+liq+mom+dd): RDI 1.95, AAME 1.46, PLYX 2.55, SER 1.96, THH 1.72, HBNB 4.9525, WIMI 2.62, GRAN 1.73, SJ 1.08, CVU 4.78, ANNA 2.58, AWX 2.85, SWAG 1.6, SIEB 2.03, GURE 3.27, LBGJ 2.89, UZX 2.57, WVVI 2.005, MB 4.93, HUIZ 2.45.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP ELUT (ELUTIA INC.) - filed 2026-12-18, sealed 2026-12-21T10:59:09Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-139192`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 1.03 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-139192` by RAKIN KEVIN (director), HighCape Partners GP II, LLC (officer), HighCape Partners GP II, L.P. (officer), HighCape Partners QP II, L.P. (officer), Ferguson Matthew (CHIEF FINANCIAL OFFICER); purchases USD 392,400; top executive yes; holding up +110.1%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 5; parent CAT-FORM4-0001104659-26-139192.
Twins (band+liq+mom+dd): MOGU 2.1, SJ 1.08, FOXX 2.41, JF 1.06, LBGJ 2.89, IPM 1.95, SANG 4.98, MTR 2.56, ANNA 2.58, ABLV 3.28, GLXG 1.34, MB 4.93, YTRA 1.01, BON 1.1199, FEBO 1.02, EVO 1.65, CLPS 1.01, UZX 2.57, SIEB 2.03, CULP 4.44.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP SPTX (Seaport Therapeutics, Inc.) - filed 2026-12-18, sealed 2026-12-21T10:59:09Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-502097`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 20.7 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-502097` by Gladstein Lana (General Counsel), PETERSON SANDRA E (director), HOMBACH ROBERT J. (director); purchases USD 749,970; top executive no; holding up +33.2%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 3; parent CAT-FORM4-0001193125-26-502097.
Twins (band+liq+mom+dd): TSAT 56.21, ZLAB 25, TRNS 108.21, ATHM 22.64, LLYVA 110.7, TATT 44.36, IRLA 69.97, MANU 22.46, AOSL 27.96, SMC 34.43, IA 26.67, IPI 32.04, EROK 22.53, CHT 52.4, RGR 54.02, ASMB 23.52, OSPN 26.9, SI 24.43, NGS 31.49, ENLT 84.26.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP PFX (PhenixFIN Corp) - filed 2026-12-18, sealed 2026-12-21T10:59:09Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4_SHARP-0001213900-26-131061`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 44.48 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001213900-26-131061` by Lorber David A (CHAIRMAN AND CEO); purchases USD 196,836; top executive yes; holding up +1.8%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001213900-26-131061.
Twins (band+liq+mom+dd): MAYS 43.89, AUBN 26.89, FORTY 127.38, PHOE 20.5, DGICB 36.4.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP CLNE (Clean Energy Fuels Corp.) - filed 2026-12-18, sealed 2026-12-21T10:59:09Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4_SHARP-0001411833-26-000016`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 1.24 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001411833-26-000016` by Corbus Barclay (PRESIDENT AND CEO); purchases USD 56,977; top executive yes; holding up +3.6%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001411833-26-000016.
Twins (band+liq+mom+dd): WOOF 1.34, CAPR 1.64, CSHR 3.3, DNUT 2.82, DBI 3.56, MDXG 2.92, WRD 3.08, TARA 2.16, ALMS 3.9, SGML 3.77, EVGO 1.23, BKKT 1.91, AIV 1.22, FWDI 2.65, STAK 1.19, ALOY 3.56, ALVO 3.04, VRRM 1.6, AGNT 2.31, OEC 2.4.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP AMS (AMERICAN SHARED HOSPITAL SERVICES) - filed 2026-12-18, sealed 2026-12-21T10:59:09Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-FORM4_SHARP-0001437749-26-040306`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 1.13 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001437749-26-040306` by Stachowiak Raymond C (Executive Chairman); purchases USD 56,293; top executive no; holding up +6.1%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001437749-26-040306.
Twins (band+liq+mom+dd): INTJ 2.545, CCEL 4.73, SWVL 4.59, DSY 3.03, LEDS 1.94, LITB 2.6403, NVX 2.01, FTEK 1.46, APYX 2.64, DCM 3.95, ATTT 3.11, ACCS 3.95, SNT 2.07, MWC 1.53, JFIN 1.29, QH 3.52, SPHL 2.72, BLIV 3.69, NNNN 4.75, XBP 2.8.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.31; FADE10_20 p=0.31; RUN30_20 p=0.03; MECH_SECOND_BUY_20 p=0.50.

### SEC13D SLTE (Fulcrum Slate Medicines, Inc.) - accepted 2026-12-21T16:49:59-05:00, sealed 2026-12-21T23:09:31Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-SEC13D-0001193125-26-505416`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 8.34 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-505416` by ForGrowth IV PA B.V.; Item 4 intent words: board, merger, acquisition, director.
Coverage **ABSTAIN** (DILUTION_RECENT); pre-entry move +0.00%, market value USD 637.0M, dilution filings 1.
Twins (band+liq+mom+dd): FDMT 9.88, NX 15.35, IMMX 6.06, DAKT 14.16, SPT 9.28.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.13.

### SEC13D_V2 SLTE (Fulcrum Slate Medicines, Inc.) - accepted 2026-12-21T16:49:59-05:00, sealed 2026-12-21T23:09:47Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-505416`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 8.34 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-505416` by ForGrowth IV PA B.V.; cover page max 23.1% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (DILUTION_RECENT); market value USD 637.0M from XBRL; parent CAT-SEC13D-0001193125-26-505416.
Twins (band+liq+mom+dd): FDMT 9.88, NX 15.35, IMMX 6.06, DAKT 14.16, SPT 9.28, KELYA 11.76, GOOD 8.7, TOP 11.13, MEI 7.63, BLSM 12.8, QUAD 6.79, FOR 19.08, LOVE 5.76, SECZ 5.54, TTAM 9.83, SAFE 8.73, DBVT 8.5, VTS 12.61, VNCE 6.21, SSL 11.14.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.43; RUN30_20 p=0.14; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### DILUTION_8K AMOD - event `0001493152-26-057540`, accepted 2026-12-21T06:01:55-05:00, sealed 2026-12-21T23:10:06Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-057540`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 0.0899 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +55.00%.
Twins (band+liq+mom+dd): REI 0.9533, CABA 0.3804, URG 0.3641, ABR 0.7992, SOC 0.4619.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.45; RUN30_20 p=0.20.

### DILUTION_8K RNAZ - event `0001104659-26-139365`, accepted 2026-12-21T07:00:35-05:00, sealed 2026-12-21T23:10:06Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-DILUTION_8K-0001104659-26-139365`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 0.879 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move -29.68%.
Twins (band+liq+mom+dd): CRGO 0.5328, CNTX 0.1342, AIDX 0.1532, VTIX 0.2999, FRGT 0.2647.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.45; RUN30_20 p=0.20.

### DILUTION_8K SINT - event `0001493152-26-057586`, accepted 2026-12-21T09:00:13-05:00, sealed 2026-12-21T23:10:06Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-057586`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 1.16 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): ILAG 1.52, KBSX 1.17, TDIC 1.42, TGE 3.26, WYHG 2.615.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.45; RUN30_20 p=0.20.

### DILUTION_8K ALNT - event `0001104659-26-139646`, accepted 2026-12-21T16:30:27-05:00, sealed 2026-12-21T23:10:06Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-DILUTION_8K-0001104659-26-139646`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 84.23 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): EDRY 40.18, IMOS 39.05, KRT 35.88, KOP 31.3, PSIX 35.53.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.45; RUN30_20 p=0.20.

