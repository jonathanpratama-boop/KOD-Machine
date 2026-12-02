# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-02T10:32:40Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 54 (FIRE 22, ABSTAIN 32) over 20 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 31, SEALED 54, SKIP_NOT_OPERATING 12, SKIP_LATE 2, SKIP_NO_TICKER 7, SKIP_REPEAT_90D 6; coverage gaps 1.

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

Sets 337 over 17 signal sessions; events seen: SEALED 337; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 156, FIRE 181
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

### FORM4 NAT (NORDIC AMERICAN TANKERS Ltd) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0000919574-26-008314`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 6.78 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0000919574-26-008314` (1 filing(s)) by Hansson Alexander (director).
Coverage **FIRE**; purchases USD 1,374,000, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): ARR 11.74, FLG 10.17, NTLA 10.86, BXMT 10.54, DXC 14.71.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 TRMD (TORM plc) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0000919574-26-008320`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 35.38 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0000919574-26-008320` (1 filing(s)) by Smith Simon Mackenzie (director).
Coverage **FIRE**; purchases USD 100,491, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): GRBK 57.1, AX 86.17, DGII 57.46, WOR 58.6, CXT 54.5.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 PLUG (PLUG POWER INC) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001104659-26-133110`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 1.15 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-133110` (1 filing(s)) by Crespo Jose Luis (CEO & President).
Coverage **FIRE**; purchases USD 108,500, owners 1, top executive yes, lag 1 days.
Twins (band+liq+mom+dd): SMR 3.85, STLA 3.7, BTDR 3.94, NIO 2.68, ACHR 3.51.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 BHR (Braemar Hotels & Resorts Inc.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001104659-26-133376`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 1.72 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-133376` (1 filing(s)) by Stockton Richard J (President and CEO).
Coverage **FIRE**; purchases USD 88,000, owners 1, top executive yes, lag 4 days.
Twins (band+liq+mom+dd): ENTX 3.62, POWW 2.79, VANI 1.34, IPSC 1.97, ELOG 2.49.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 FLNC (Fluence Energy, Inc.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001104659-26-133458`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 5.84 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-133458` (1 filing(s)) by BULLS HERMAN E (director).
Coverage **FIRE**; purchases USD 131,750, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): STNE 8.09, PPTA 17.04, CMPS 9.68, ATEC 7.44, NUAI 5.01.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 EPSN (Epsilon Energy Ltd.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001104659-26-133488`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 5.315 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-133488` (1 filing(s)) by Stabell Jason (Chief Executive Officer).
Coverage **FIRE**; purchases USD 179,114, owners 1, top executive yes, lag 0 days.
Twins (band+liq+mom+dd): INTT 12.69, ONEW 8.7, DAO 17.58, LCUT 7.47, LGCY 8.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 YSG (Yatsen Holding Ltd) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001193125-26-482797`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 2.59 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-482797` (1 filing(s)) by Yang Donghao (Chief Financial Officer).
Coverage **FIRE**; purchases USD 86,230, owners 1, top executive yes, lag 1 days.
Twins (band+liq+mom+dd): SGRX 2.44, BLIV 2.6, MLCI 3.53, DSWL 3.14, VRXA 1.91.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 BPRN (Princeton Bancorp, Inc.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001193125-26-483498`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 43.46 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-483498` (1 filing(s)) by TUCHMAN MARTIN (director).
Coverage **FIRE**; purchases USD 250,758, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): TVC 23.69, JOUT 45.24, ATLO 32.67, BVFL 20.62, OBT 38.2.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 UVV (UNIVERSAL CORP /VA/) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001193125-26-483738`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 33.45 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-483738` (1 filing(s)) by Wigner Preston Douglas (Chairman, President & CEO).
Coverage **FIRE**; purchases USD 200,861, owners 1, top executive yes, lag 4 days.
Twins (band+liq+mom+dd): BKE 42.95, SPB 77.43, TDS 30.96, OTTR 77.6, BFH 89.35.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 CRML (Critical Metals Corp.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001213900-26-125461`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 3.18 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001213900-26-125461` (1 filing(s)) by Sage Antony William Paul (Chief Executive Officer).
Coverage **FIRE**; purchases USD 391,230, owners 1, top executive yes, lag 1 days.
Twins (band+liq+mom+dd): LAC 1.39, SBET 4.95, VISN 4.26, SPCE 1.17, RXRX 3.33.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 EONR (EON Resources Inc.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001213900-26-125646`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 0.216 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001213900-26-125646` (1 filing(s)) by Salvucci Joseph V Sr (director).
Coverage **FIRE**; purchases USD 82,168, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): PLG 0.9, CAN 0.1306, JDZG 0.0834, NMRA 0.3879, CGC 0.4898.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 CHRN (ChronoScale Holdings Corp) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001493152-26-054803`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 11.52 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-054803` (1 filing(s)) by Cummins Wes (director).
Coverage **FIRE**; purchases USD 994,200, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): RGS 17.07, RYM 12.23, MRDN 5.67, SIF 15.62, TRAK 5.97.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 BMNR (BITMINE IMMERSION TECHNOLOGIES, INC.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001493152-26-054862`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 14.21 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-054862` (1 filing(s)) by Lee Thomas Jong (Executive Chairman).
Coverage **FIRE**; purchases USD 98,880, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): PURR 8.3, IBRX 5.6, PBR 16.87, QBTS 8.8, STWD 11.03.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 SRTA (Strata Critical Medical, Inc.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001628280-26-076348`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 5.22 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001628280-26-076348` (1 filing(s)) by Heyburn William A. (Co-CEO and CFO).
Coverage **FIRE**; purchases USD 99,996, owners 1, top executive yes, lag 4 days.
Twins (band+liq+mom+dd): OPTX 8.39, FOXF 17.595, SSMR 13.19, CRVS 11.82, IAM 18.99.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 UMAC (Unusual Machines, Inc.) - filed 2026-12-01, sealed 2026-12-02T10:32:20Z, cutoff 2026-12-02T14:15:00Z
Set `CAT-FORM4-0001683168-26-009210`, scan `SCAN-US-2026-12-01-G2_RET30`; signal close 10.98 on 2026-12-01; entry: the entry session's opening print (2026-12-02). Windows: H20: entry +1, hold 20.
Form 4 `0001683168-26-009210` (1 filing(s)) by Evans Allan Thomas (Chief Executive Officer).
Coverage **FIRE**; purchases USD 991,590, owners 1, top executive yes, lag 1 days.
Twins (band+liq+mom+dd): QMCO 13.79, AESI 5.77, DNA 7.66, XE 9.41, ETOR 19.37.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

