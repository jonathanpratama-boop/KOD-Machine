# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-22T10:32:21Z). Nothing here is a result until a look is reached.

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

Sets 382 over 23 signal sessions; events seen: SEALED 382, SKIP_NOT_IN_UNIVERSE 25, SKIP_NOT_PURCHASE 21607, SKIP_LATE 300, SKIP_NO_TICKER 20, SKIP_NOT_OPERATING 19, SKIP_REPEAT_90D 215; coverage gaps 1.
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

### FORM4 NNI (NELNET INC) - filed 2026-12-21, sealed 2026-12-22T10:32:07Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4-0001008886-26-000271`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 110.08 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Form 4 `0001008886-26-000271` (2 filing(s)) by DUNLAP MICHAEL S (Executive Chairman of Board).
Coverage **FIRE**; purchases USD 171,184,264, owners 1, top executive no, lag 4 days.
Twins (band+liq+mom+dd): BFST 27.65, GSBC 67.76, NTB 50.86, HFWA 23.69, ATLC 73.42.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04.

### FORM4 MCHP (MICROCHIP TECHNOLOGY INC) - filed 2026-12-21, sealed 2026-12-22T10:32:07Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4-0001181928-26-000044`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 64.93 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Form 4 `0001181928-26-000044` (1 filing(s)) by Sanghi Steve (President, CEO and Chair of Bd).
Coverage **FIRE**; purchases USD 1,977,600, owners 1, top executive yes, lag 3 days.
Twins (band+liq+mom+dd): KEYS 329.13, P 137.17, NVMI 313.71, B 35.01, ESI 32.77.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04.

### FORM4 NOV (NOV Inc.) - filed 2026-12-21, sealed 2026-12-22T10:32:07Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4-0001193125-26-505192`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 17.64 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-505192` (1 filing(s)) by MELCHER PATRICIA B (director).
Coverage **FIRE**; purchases USD 103,860, owners 1, top executive no, lag 3 days.
Twins (band+liq+mom+dd): SKYD 8.44, CNH 11.77, INFQ 10.45, RGTI 12.78, PL 14.14.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04.

### FORM4 UTI (UNIVERSAL TECHNICAL INSTITUTE INC) - filed 2026-12-21, sealed 2026-12-22T10:32:07Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4-0001193125-26-505619`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 26.13 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-505619` (1 filing(s)) by Coliseum Capital Management, LLC (director), Shackelton Christopher S (director), Coliseum Capital, LLC (director), COLISEUM CAPITAL PARTNERS, L.P. (director), Gray Adam (director).
Coverage **FIRE**; purchases USD 1,692,004, owners 5, top executive no, lag 4 days.
Twins (band+liq+mom+dd): HRMY 41.21, ORA 91.14, SBLK 28.06, LOAR 80.8, LLYVK 113.52.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04.

### FORM4 UEC (URANIUM ENERGY CORP) - filed 2026-12-21, sealed 2026-12-22T10:32:07Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4-0001437749-26-040376`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 5.63 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Form 4 `0001437749-26-040376` (1 filing(s)) by Abraham Spencer (director).
Coverage **FIRE**; purchases USD 100,122, owners 1, top executive no, lag 4 days.
Twins (band+liq+mom+dd): STNE 7.41, VET 10.15, BTU 16.36, CAI 17.15, OMDA 11.94.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04.

### FORM4 FBLG (FibroBiologics, Inc.) - filed 2026-12-21, sealed 2026-12-22T10:32:07Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4-0001493152-26-057727`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 0.0403 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-057727` (1 filing(s)) by Khoja Hamid (Chief Scientific Officer).
Coverage **FIRE**; purchases USD 50,570, owners 1, top executive no, lag 4 days.
Twins (band+liq+mom+dd): SOWG 0.95, GSUN 0.1146, CLRB 0.4742, HYFM 0.2427, TELO 0.22.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04.

### FORM4 VRA (Vera Bradley, Inc.) - filed 2026-12-21, sealed 2026-12-22T10:32:07Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4-0001812044-26-000007`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 5.03 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20.
Form 4 `0001812044-26-000007` (1 filing(s)) by Meslow Andrew (director).
Coverage **FIRE**; purchases USD 79,150, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): OFIX 6.24, DSP 10.35, CGEM 8.86, OBE 8.52, FUBO 5.62.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04.

