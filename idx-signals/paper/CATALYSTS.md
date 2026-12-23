# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-23T23:08:04Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 90 (FIRE 33, ABSTAIN 57) over 31 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 38, SEALED 90, SKIP_NOT_OPERATING 18, SKIP_LATE 7, SKIP_NO_TICKER 11, SKIP_REPEAT_90D 16; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 17 | 12 | -3.78% | +2.73% | 0.09 | 0.4636 |
| ABSTAIN | 18 | 10 | -15.44% | -2.52% | -0.80 | 0.7792 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 9 of 17 (52.9%), t 0.87: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 135 over 30 signal sessions; events seen: SEALED 135, SKIP_REPEAT_90D 118, SKIP_NO_TICKER 167, SKIP_NOT_IN_UNIVERSE 104, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +2.97% over 66 pairs: **accumulating (no look reached)**
- WIN_RATE 35 of 66 (53.0%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 390 over 24 signal sessions; events seen: SEALED 390, SKIP_NOT_IN_UNIVERSE 26, SKIP_NOT_PURCHASE 22179, SKIP_LATE 300, SKIP_NO_TICKER 20, SKIP_NOT_OPERATING 20, SKIP_REPEAT_90D 219; coverage gaps 1.
- MEAN (signed edge over the twins) +0.10% over 244 pairs: **accumulating (no look reached)**
- WIN_RATE 122 of 244 (50.0%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 390 over 24 signal sessions; events seen: SEALED 390; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 185, FIRE 205
- Descriptive H20_FIRE: +0.70% over 140 pairs
- Descriptive H20_ABSTAIN: +0.16% over 103 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 88 over 30 signal sessions; events seen: SEALED 88; coverage gaps 0.
Decision sample: FIRE sets, window H20, 4 distinct entry week(s).
- MEAN (signed edge over the twins) -16.54% over 18 pairs: **accumulating (no look reached)**
- WIN_RATE 9 of 18 (50.0%): **accumulating (no look reached)**
- Classes: ABSTAIN 47, FIRE 41
- Descriptive H20_ABSTAIN: -5.40% over 15 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=AFTER: -6.65% over 10 pairs
- Descriptive split POSITION=DURING: -28.91% over 8 pairs
- Descriptive split SHARES_SOURCE=COVER_PAGE: -160.52% over 2 pairs
- Descriptive split SHARES_SOURCE=XBRL: +1.46% over 16 pairs
- Descriptive split STRONG_INTENT=False: -18.02% over 17 pairs
- Descriptive split STRONG_INTENT=True: +8.68% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +0.82% over 327 pairs in 14 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 166 of 327 (50.8%)
- By family: SEC13D 17 (+2.73%), DILUTION_8K 66 (+2.97%), FORM4 244 (+0.10%)
- By price band: close_ge_20 120 (-1.96%), close_lt_20 207 (+2.43%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 35 | 0.34 | 0.55 | 0.31 | 0.268 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 35 | 0.57 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 35 | 0.40 | 0.50 | 0.46 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 35 | 0.11 | 0.50 | 0.13 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 66 | 0.53 | 0.55 | n/a | 0.249 | 0.250 |
| DILUTION_8K | GAIN0_20 | 67 | 0.33 | 0.50 | 0.32 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 67 | 0.43 | 0.50 | 0.46 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 67 | 0.21 | 0.50 | 0.14 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 244 | 0.50 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 244 | 0.33 | 0.50 | 0.36 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 244 | 0.30 | 0.50 | 0.36 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 244 | 0.05 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 243 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 243 | 0.33 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 243 | 0.30 | 0.50 | 0.37 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 243 | 0.05 | 0.50 | 0.09 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 209 | 0.54 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 33 | 0.33 | 0.55 | 0.29 | 0.269 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 33 | 0.52 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 33 | 0.42 | 0.50 | 0.50 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 33 | 0.12 | 0.50 | 0.14 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

739 tags: 190 true, 3 unknown.

## Latest sets

### FORM4_SHARP XZO (Exzeo Group, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:34:17Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-506871`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 14.07 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-506871` by Mitchell Kevin Andrew (President), Bulku Suela (Chief Financial Officer), Baker Brook Armstrong (General Counsel); purchases USD 453,747; top executive yes; holding up +4.2%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 3; parent CAT-FORM4-0001193125-26-506871.
Twins (band+liq+mom+dd): MED 11.03, JRSH 6.21, PHAR 11.1, MFIN 8.7, ACOG 8.345, BSET 17.52, FNRN 14.71, FBLA 15.14, AFRI 10.82, HNVR 18.96, WSBF 16.19, WNEB 11.99, CCU 9.36, BWMX 13.8, BVFL 19.83, PLBL 7.4, RMBI 13.5, OPHC 7.78, FNWB 7.65, ESOA 8.32.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP UBCP (UNITED BANCORP INC /OH/) - filed 2026-12-22, sealed 2026-12-23T10:34:17Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4_SHARP-0001199012-26-000017`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 15.96 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001199012-26-000017` by Glessner Gary W (director); purchases USD 58,307; top executive no; holding up +3.7%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001199012-26-000017.
Twins (band+liq+mom+dd): ADSE 11.02, JXG 16.35, NXTT 5.8, JOB 7.13, WSBK 14.57, LBTYB 16.795, IOR 18.75, AAPG 15.77, TCBS 18.46, MDRR 10.65, PBHC 17.56, GRNQ 10.05, SKIL 6.36, UG 9.06, NSYS 12.93, LGL 6.86.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP DCM (DeFi Capital Markets, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:34:17Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4_SHARP-0001214659-26-015707`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 4.26 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001214659-26-015707` by AULT MILTON C III (director); purchases USD 50,454; top executive no; holding up +14.6%.
Coverage **ABSTAIN** (NOT_SHARP, ROUTINE); dilution filings 0; routine owners 1 of 1; parent CAT-FORM4-0001214659-26-015707.
Twins (band+liq+mom+dd): ACCS 3.9, UCAR 3.8, ZKIN 1.68, HUIZ 2.33, CITR 2.59, THCH 1.11, QTI 2.04, TOUR 3.9, WIMI 2.12, CVKD 1.83, ABLV 3.01, CRE 2.58, PETZ 1.11, TKLF 1.89, TACT 4.92, BGLC 1.11, PN 2.26, NVX 1.955, SER 1.72, MOGU 1.97.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP GBDC (GOLUB CAPITAL BDC, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:34:17Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4_SHARP-0001476765-26-000098`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 11.65 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001476765-26-000098` by Rival Anita J. (director); purchases USD 171,000; top executive no; holding up +13.0%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001476765-26-000098.
Twins (band+liq+mom+dd): RLJ 11.84, CXM 5.92, PZZA 16.6, QURE 19.18, BOBS 18.81, OCFC 15.66, PFS 19.08, NWL 5.16, VIPS 11.78, SFNC 17.745, FG 18.9, WT 17.7, FCF 17.76, TFSL 13.88, NWBI 12.66, ULCC 8.07, TNDM 16.67, TALO 13.75, ALKT 12.07, VYX 8.27.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP BNC (BNB Standard Corp) - filed 2026-12-22, sealed 2026-12-23T10:34:17Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4_SHARP-0001482541-26-000105`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 2.9 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001482541-26-000105` by Scaramucci Anthony (director); purchases USD 99,974; top executive no; holding up n/a.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001482541-26-000105.
Twins (band+liq+mom+dd): OEC 2.41, EPRX 2.55, PONY 2.89, CADL 2.5, AGNT 2.37, STTK 4.08, GTM 2.32, UWMC 1.04, CSHR 3.14, AIV 1.23, CDZI 2.77, BKKT 2.25, VELO 2.62, CAPR 1.36, BTGO 3.57, DFDV 1.96, FWDI 2.66, AIOT 1.58, PACB 1.61, OGG 1.8.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP AOUT (American Outdoor Brands, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:34:17Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4_SHARP-0001645593-26-000004`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 16.92 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001645593-26-000004` by Gluchowski Gregory J. Jr. (director); purchases USD 167,400; top executive no; holding up +10.7%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001645593-26-000004.
Twins (band+liq+mom+dd): OCSL 11.24, CLDT 13.36, GDOT 10.36, FMNB 12.62, FOR 19.49, PDLB 19.23, MDWD 12.85, PRTA 7.7, NBBK 19.9, GRFS 6.72, OPFI 5.39, RGNX 6.67, BCAL 19.61, OIS 7.03, AVBC 19.66, KRO 6.69, CASK 15.53, PTLO 5.16, NPB 13.55, AAT 19.38.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP IE (Ivanhoe Electric Inc.) - filed 2026-12-22, sealed 2026-12-23T10:34:17Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4_SHARP-0001654954-26-010797`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 5.51 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001654954-26-010797` by Neeser Jordan (Chief Financial Officer); purchases USD 66,125; top executive yes; holding up +10.7%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001654954-26-010797.
Twins (band+liq+mom+dd): CUE 5.95, LYTS 13.51, GILT 5.17, OFIX 6.18, IDR 14.65, LAND 6.18, NLOP 6.86, PICS 5.18, NMAX 6.93, ADIG 9.65, CIM 6.76, QVCG 8.56, SSYS 5.33, ABX 6.49, NAVI 6.27, HIMX 7.76, CTNM 9.47, KE 18.75, YARW 12.72, HNRG 9.69.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### SEC13D ITOC (iTonic Holdings Ltd) - accepted 2026-12-23T06:06:35-05:00, sealed 2026-12-23T23:07:16Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-SEC13D-0001213900-26-132089`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 1.45 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Filing `0001213900-26-132089` by ZJW (BVI) LTD; Item 4 intent words: board, director.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +3.57%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): ATOS 1.56, ADXN 3, CTSO 3.385, RMCO 1.8, HLP 3.18.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.11.

### SEC13D RNGR (Ranger Energy Services, Inc.) - accepted 2026-12-23T16:05:04-05:00, sealed 2026-12-23T23:07:16Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-SEC13D-0001493152-26-058138`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 11.24 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Filing `0001493152-26-058138` by IES Holdings, Inc.; Item 4 intent words: board, director.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.00%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): HELP 7.92, IDR 15.63, ORIC 8.89, CDNL 6.34, APPS 7.99.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.11.

### SEC13D SCAT (Southern Cross Acquisition II Corp.) - accepted 2026-12-23T16:15:20-05:00, sealed 2026-12-23T23:07:16Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-SEC13D-0001929980-26-000669`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 10 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Filing `0001929980-26-000669` by XIAO Yanbing; Item 4 intent words: board, merger, acquisition, director.
Coverage **FIRE**; pre-entry move +0.00%, market value USD 105.8M, dilution filings 0.
Twins (band+liq+mom+dd): TVAI 10.59, FMAC 10.22, DNMX 10.21, PNAQ 9.94, TWLV 10.21.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.11.

### SEC13D MINE (MAYFAIR GOLD CORP.) - accepted 2026-12-23T17:54:12-05:00, sealed 2026-12-23T23:07:16Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-SEC13D-0001104659-26-140686`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 1.88 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-140686` by Muddy Waters Capital LLC; Item 4 intent words: board, strategic alternatives, director.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.00%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): OFAL 1.4101, LVO 2.2, AEC 2.09, ARBB 2.8, MYND 1.3.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.11.

### SEC13D_V2 ITOC (iTonic Holdings Ltd) - accepted 2026-12-23T06:06:35-05:00, sealed 2026-12-23T23:08:01Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-SEC13D_V2-0001213900-26-132089`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 1.45 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001213900-26-132089` by ZJW (BVI) LTD; cover page max 59.4% of class; strong intent: none; Item 5(c): 2 price(s).
Coverage **ABSTAIN** (MICROCAP); market value USD 24.4M from COVER_PAGE; parent CAT-SEC13D-0001213900-26-132089.
Twins (band+liq+mom+dd): ATOS 1.56, ADXN 3, CTSO 3.385, RMCO 1.8, HLP 3.18, FXHO 4.52, ELWT 2.91, AIFA 2.75, FEMY 1.165, HSCS 1.3, EXOZ 2.315, EBON 1.02, BGSF 3.23, KLRS 1.03, MTC 2.54, KUST 2.06, IMTE 1.845, POWB 1.36, BDAI 1.42, HAO 1.54.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.42; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 RNGR (Ranger Energy Services, Inc.) - accepted 2026-12-23T16:05:04-05:00, sealed 2026-12-23T23:08:01Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-SEC13D_V2-0001493152-26-058138`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 11.24 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001493152-26-058138` by IES Holdings, Inc.; cover page max 8.9% of class; strong intent: none; Item 5(c): no transactions.
Coverage **FIRE**; market value USD 267.7M from COVER_PAGE; parent CAT-SEC13D-0001493152-26-058138.
Twins (band+liq+mom+dd): HELP 7.92, IDR 15.63, ORIC 8.89, CDNL 6.34, APPS 7.99, MNTN 6.03, HY 18.85, AVTX 7.44, FRNM 10.41, ANGI 5.17, TSSI 5.41, AADX 8.65, MUX 10.44, NPCE 9.05, USDE 5.23, MRAM 12.6, ENTA 8.815, REAX 9.295, OSS 6.05, MTA 6.81.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.42; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 SCAT (Southern Cross Acquisition II Corp.) - accepted 2026-12-23T16:15:20-05:00, sealed 2026-12-23T23:08:01Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-SEC13D_V2-0001929980-26-000669`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 10 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001929980-26-000669` by XIAO Yanbing; cover page max 25.53% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 105.8M from XBRL; parent CAT-SEC13D-0001929980-26-000669.
Twins (band+liq+mom+dd): TVAI 10.59, FMAC 10.22, DNMX 10.21, PNAQ 9.94, TWLV 10.21, KBON 10.25, ARCL 10.08, MTNE 9.98, CXII 10.38, HNNA 9.87, JENA 10.51, MBBC 14.71, CRT 13.72, DBCA 10.14, GJH 9.4, APUR 10.16, TVA 10.73, FDSB 17.48, SOUL 10.62, OCAC 10.07.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.42; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 MINE (MAYFAIR GOLD CORP.) - accepted 2026-12-23T17:54:12-05:00, sealed 2026-12-23T23:08:01Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-SEC13D_V2-0001104659-26-140686`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 1.88 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001104659-26-140686` by Muddy Waters Capital LLC; cover page max 18.9% of class; strong intent: strategic alternatives; Item 5(c): no transactions.
Coverage **FIRE**; market value USD 162.3M from COVER_PAGE; parent CAT-SEC13D-0001104659-26-140686.
Twins (band+liq+mom+dd): OFAL 1.4101, LVO 2.2, AEC 2.09, ARBB 2.8, MYND 1.3, CANF 1.32, ALP 2.04, FBGL 1.35, HEPS 1.75, DLHC 1.935, KUST 2.06, DFLI 1.36, BMGL 2.82, LSF 1.55, AZI 2.8, ILAG 1.35, YQ 2.24, PWCM 1.9, SGLY 1.87, BODI 1.86.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.42; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

