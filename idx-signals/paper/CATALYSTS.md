# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-02T23:06:11Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 54 (FIRE 22, ABSTAIN 32) over 20 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 35, SEALED 54, SKIP_NOT_OPERATING 13, SKIP_LATE 2, SKIP_NO_TICKER 9, SKIP_REPEAT_90D 6; coverage gaps 1.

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

Sets 86 over 19 signal sessions; events seen: SEALED 86, SKIP_REPEAT_90D 77, SKIP_NO_TICKER 99, SKIP_NOT_IN_UNIVERSE 53, SKIP_NOT_OPERATING 1; coverage gaps 1.
- MEAN (signed edge over the twins) +10.08% over 6 pairs: **accumulating (no look reached)**
- WIN_RATE 4 of 6 (66.7%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 352 over 18 signal sessions; events seen: SEALED 352, SKIP_NOT_IN_UNIVERSE 11, SKIP_NOT_PURCHASE 11875, SKIP_LATE 41, SKIP_NO_TICKER 6, SKIP_NOT_OPERATING 14, SKIP_REPEAT_90D 170; coverage gaps 1.
- MEAN (signed edge over the twins) -1.96% over 9 pairs: **accumulating (no look reached)**
- WIN_RATE 3 of 9 (33.3%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 352 over 18 signal sessions; events seen: SEALED 352; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 163, FIRE 189
- Descriptive H20_FIRE: -5.15% over 4 pairs
- Descriptive H20_ABSTAIN: +0.30% over 5 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 52 over 19 signal sessions; events seen: SEALED 52; coverage gaps 0.
Decision sample: FIRE sets, window H20, 1 distinct entry week(s).
- MEAN (signed edge over the twins) +22.47% over 1 pairs: **accumulating (no look reached)**
- WIN_RATE 1 of 1 (100.0%): **accumulating (no look reached)**
- Classes: ABSTAIN 27, FIRE 25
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

502 tags: 127 true, 1 unknown.

## Latest sets

### FORM4_SHARP NAT (NORDIC AMERICAN TANKERS Ltd) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0000919574-26-008314`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 6.78 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0000919574-26-008314` by Hansson Alexander (director); purchases USD 1,374,000; top executive no; holding up +3.2%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0000919574-26-008314.
Twins (band+liq+mom+dd): ARR 11.74, FLG 10.17, NTLA 10.86, BXMT 10.54, DXC 14.71, TIC 10.07, MRVI 6.88, JMKE 17.85, SRAD 12.21, NOV 17.59, SBH 18.08, YELP 19.61, LKQ 19.41, CRK 12.98, HAPN 15.1, KT 16.35, BXDC 15.79, TALO 15.56, VIR 10.07, DOLE 12.89.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP TRMD (TORM plc) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0000919574-26-008320`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 35.38 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0000919574-26-008320` by Smith Simon Mackenzie (director); purchases USD 100,491; top executive no; holding up n/a.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0000919574-26-008320.
Twins (band+liq+mom+dd): GRBK 57.1, AX 86.17, DGII 57.46, WOR 58.6, CXT 54.5, NCNO 20.19, BL 26.37, NGVT 59.4, MC 52.79, YETI 36.91, OPLN 34.46, LEA 105.25, ROAD 76.52, SLDE 24.3, WK 67.21, TILE 31.05, OTEX 23.12, RHI 36.01, LINE 32.71, INSP 56.31.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP PLUG (PLUG POWER INC) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-133110`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 1.15 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-133110` by Crespo Jose Luis (CEO & President); purchases USD 108,500; top executive yes; holding up +32.5%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001104659-26-133110.
Twins (band+liq+mom+dd): SMR 3.85, STLA 3.7, BTDR 3.94, NIO 2.68, ACHR 3.51, ONDS 4.31, JOBY 4.09.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP BHR (Braemar Hotels & Resorts Inc.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-133376`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 1.72 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-133376` by Stockton Richard J (President and CEO); purchases USD 88,000; top executive yes; holding up +4.3%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001104659-26-133376.
Twins (band+liq+mom+dd): ENTX 3.62, POWW 2.79, VANI 1.34, IPSC 1.97, ELOG 2.49, LVWR 1.83, USEA 3.59, SABS 3.44, ARQ 3.06, NGEN 2.24, CMRC 3.49, AFCG 3.545, COSM 2.85, VTSI 4.35, RSSS 3.14, WKHS 3.6, SAGT 1.03, BOLD 2.67, SNDL 1.33, SJT 4.89.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP FLNC (Fluence Energy, Inc.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-133458`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 5.84 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-133458` by BULLS HERMAN E (director); purchases USD 131,750; top executive no; holding up +14.7%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001104659-26-133458.
Twins (band+liq+mom+dd): STNE 8.09, PPTA 17.04, CMPS 9.68, ATEC 7.44, NUAI 5.01, NN 11.19, AEVA 10.86, ALKT 13.61, RSI 11.8, RCUS 19.22, BFLY 6.27.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP EPSN (Epsilon Energy Ltd.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-133488`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 5.315 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-133488` by Stabell Jason (Chief Executive Officer); purchases USD 179,114; top executive yes; holding up +5.2%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001104659-26-133488.
Twins (band+liq+mom+dd): INTT 12.69, ONEW 8.7, DAO 17.58, LCUT 7.47, LGCY 8, GASS 7.1, OPHC 8.21, OBMT 19.5, WSBF 18.09, BWMX 15.46, USNA 13.09, MRBK 15.71, SOHU 11.72, CPSS 8.33, GWRS 6.88, AUDC 9.67, CHCI 15.32, OPRX 7.77, JYNT 6.4, SCM 6.21.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP YSG (Yatsen Holding Ltd) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-482797`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 2.59 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-482797` by Yang Donghao (Chief Financial Officer); purchases USD 86,230; top executive yes; holding up +1.0%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-482797.
Twins (band+liq+mom+dd): SGRX 2.44, BLIV 2.6, MLCI 3.53, DSWL 3.14, VRXA 1.91, GRAN 1.44, BRIA 1.47, XBIT 2.16, GIGM 1.39, PMA 1.49, TOPS 3.24, AMBO 2.13, RECT 1.4, DAIO 2.71, DFSC 4.05, BCG 1.84, THCH 1.3, AYTU 2.685, MOGU 2.15, WNW 2.4.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP BPRN (Princeton Bancorp, Inc.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-483498`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 43.46 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-483498` by TUCHMAN MARTIN (director); purchases USD 250,758; top executive no; holding up +23.8%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-483498.
Twins (band+liq+mom+dd): TVC 23.69, JOUT 45.24, ATLO 32.67, BVFL 20.62, OBT 38.2, WTBA 28.43, PDLB 21.21, RBB 24.57, RGCO 22.13, EFSI 44.6, FUNC 44.37, FXNC 28.8, COSO 27.48, CBK 32.6, MGYR 22.29, ATMP 34.84, CFBK 34.93, FNLC 35.31, FNWD 41.2, OVLY 32.73.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP UVV (UNIVERSAL CORP /VA/) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-483738`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 33.45 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-483738` by Wigner Preston Douglas (Chairman, President & CEO); purchases USD 200,861; top executive yes; holding up +5.0%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-483738.
Twins (band+liq+mom+dd): BKE 42.95, SPB 77.43, TDS 30.96, OTTR 77.6, BFH 89.35, MMS 59.94, WOR 58.6, IDYA 28.8, BRC 75.3, LZB 28.57, NUTX 164.15, GEF 69.66, TILE 31.05, LIFE 33.99, DDS 580.97, PLSE 47.77, NMIH 37.59, CNR 74.55, AGM 172.38, PRGS 36.24.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP CRML (Critical Metals Corp.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001213900-26-125461`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 3.18 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001213900-26-125461` by Sage Antony William Paul (Chief Executive Officer); purchases USD 391,230; top executive yes; holding up +1.7%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 2; routine owners 0 of 1; parent CAT-FORM4-0001213900-26-125461.
Twins (band+liq+mom+dd): LAC 1.39, SBET 4.95, VISN 4.26, SPCE 1.17, RXRX 3.33, TE 1.45, BRUN 4.51, CAPR 1.925, OI 4.74, LWLG 3.35, ASM 3.99, UAMY 2.58, RCAT 2.52, RUM 4.08, NG 4.92, CYPH 1.81, IAUX 1.14, STLN 3.21, VNET 2.13, HIVE 1.53.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP EONR (EON Resources Inc.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001213900-26-125646`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 0.216 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001213900-26-125646` by Salvucci Joseph V Sr (director); purchases USD 82,168; top executive no; holding up +16.2%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001213900-26-125646.
Twins (band+liq+mom+dd): PLG 0.9, CAN 0.1306, JDZG 0.0834, NMRA 0.3879, CGC 0.4898, FGL 0.5481, CAST 0.862, ASTI 0.9501, WETO 0.6496, BLNK 0.245, LASE 0.5693, BTCS 0.6821, CDT 0.199, TYGO 0.48, VWAV 0.014, GUTS 0.8409, EYPT 0.3, BDMD 0.106, AIB 0.5216, RYDE 0.241.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP CHRN (ChronoScale Holdings Corp) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-054803`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 11.52 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-054803` by Cummins Wes (director); purchases USD 994,200; top executive no; holding up n/a.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-054803.
Twins (band+liq+mom+dd): RGS 17.07, RYM 12.23, MRDN 5.67, SIF 15.62, TRAK 5.97, OESX 12.08, MAAS 10.12, RVII 13.41, OCC 9.35, CRESY 8.34, BRCC 7.09, YARW 15.72, BWAY 9.78, RGC 5.29, MSB 14.14, TIL 5.51, BALY 9.03, RRGB 6.57, NSLR 5.4, TG 5.59.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP BMNR (BITMINE IMMERSION TECHNOLOGIES, INC.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-054862`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 14.21 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-054862` by Lee Thomas Jong (Executive Chairman); purchases USD 98,880; top executive no; holding up +1.4%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-054862.
Twins (band+liq+mom+dd): PURR 8.3, IBRX 5.6, PBR 16.87, QBTS 8.8, STWD 11.03, UMC 14.62, RDW 7.06, GLXY 12.68, IREN 15.78, UPST 17.57, GDS 13.62, CAI 17.97, CLSK 5.39, HIMS 15.51, FSLY 17.84, SKYD 6.57, EMBJ 19.09, ASST 15.5, DKNG 17.7, HBM 19.42.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP SRTA (Strata Critical Medical, Inc.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001628280-26-076348`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 5.22 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001628280-26-076348` by Heyburn William A. (Co-CEO and CFO); purchases USD 99,996; top executive yes; holding up +1.2%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001628280-26-076348.
Twins (band+liq+mom+dd): OPTX 8.39, FOXF 17.595, SSMR 13.19, CRVS 11.82, IAM 18.99, ASTL 5.24, SHIP 15.88, GMRS 11.23, PAX 9.97, PTLO 6.24, TKNO 7.88, AMCX 9.45, TBI 11.28, OLMA 8.96, PESI 13.7, DFH 11.31, PRTA 8.59, HLIT 10.86, FDMT 12.01, CEPU 10.93.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP UMAC (Unusual Machines, Inc.) - filed 2026-12-01, sealed 2026-12-02T10:34:13Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4_SHARP-0001683168-26-009210`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 10.98 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001683168-26-009210` by Evans Allan Thomas (Chief Executive Officer); purchases USD 991,590; top executive yes; holding up +60.4%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 3; routine owners 0 of 1; parent CAT-FORM4-0001683168-26-009210.
Twins (band+liq+mom+dd): QMCO 13.79, AESI 5.77, DNA 7.66, XE 9.41, ETOR 19.37, QUBT 5.33, NVCR 10.975, OMDA 12.3, HMY 13.85, AADX 8.83, BETA 18.6, GPRE 11.08, SSL 11.9, ACCV 11.88, IE 6.19, NRIX 14.85, UEC 6.39, ALHC 6.155, CSIQ 5.3, OMER 14.7.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

