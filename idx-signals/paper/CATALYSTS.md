# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-23T10:32:57Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 86 (FIRE 32, ABSTAIN 54) over 30 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 38, SEALED 86, SKIP_NOT_OPERATING 18, SKIP_LATE 7, SKIP_NO_TICKER 10, SKIP_REPEAT_90D 16; coverage gaps 2.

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

Sets 382 over 23 signal sessions; events seen: SEALED 382; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 181, FIRE 201
- Descriptive H20_FIRE: +0.70% over 140 pairs
- Descriptive H20_ABSTAIN: +0.16% over 103 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 84 over 29 signal sessions; events seen: SEALED 84; coverage gaps 0.
Decision sample: FIRE sets, window H20, 4 distinct entry week(s).
- MEAN (signed edge over the twins) -16.54% over 18 pairs: **accumulating (no look reached)**
- WIN_RATE 9 of 18 (50.0%): **accumulating (no look reached)**
- Classes: ABSTAIN 46, FIRE 38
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

### DILUTION_8K GLSI - event `0001493152-26-057775`, accepted 2026-12-22T07:00:25-05:00, sealed 2026-12-22T23:08:12Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-057775`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 15.01 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move -7.69%.
Twins (band+liq+mom+dd): LIME 16.05, KELYA 11.75, DNA 6.71, GOOD 8.75, VTS 12.62.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.44; RUN30_20 p=0.19.

### DILUTION_8K CRCL - event `0001876042-26-000331`, accepted 2026-12-22T08:02:34-05:00, sealed 2026-12-22T23:08:12Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-DILUTION_8K-0001876042-26-000331`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 46.59 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.89%.
Twins (band+liq+mom+dd): COIN 97.08, FIS 24.55, CRDO 93.31, NTNX 50.35, DDS 450.6.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.44; RUN30_20 p=0.19.

### DILUTION_8K AIRE - event `0001213900-26-131975`, accepted 2026-12-22T17:00:14-05:00, sealed 2026-12-22T23:08:12Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-DILUTION_8K-0001213900-26-131975`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 0.218 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): SSM 0.5723, FUFU 0.821, BRN 0.6999, OPAD 0.7797, GBR 0.475.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.44; RUN30_20 p=0.19.

### SEC13D EVGO (EVgo Inc.) - accepted 2026-12-22T20:33:38-05:00, sealed 2026-12-23T10:29:25Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-SEC13D-0000902664-26-004953`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 1.24 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Filing `0000902664-26-004953` by SOROS FUND MANAGEMENT LLC; Item 4 intent words: board, director, change of control.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.00%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): DC 4.1, DUOT 2.62, MDXG 2.92, GTM 2.32, CAPR 1.36.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.11.

### SEC13D CVI (CVR ENERGY INC) - accepted 2026-12-22T21:52:29-05:00, sealed 2026-12-23T10:29:25Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-SEC13D-0001193125-26-507184`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 25.53 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-507184` by Trafigura US Holdings, Inc.; Item 4 intent words: board, merger, acquisition, sale of the, director.
Coverage **ABSTAIN** (DILUTION_RECENT); pre-entry move +0.00%, market value USD 2,566.5M, dilution filings 2.
Twins (band+liq+mom+dd): CRSP 39.24, BCC 54.71, ANDE 42.57, DJCO 455.41, BLBD 36.89.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.11.

### SEC13D_V2 EVGO (EVgo Inc.) - accepted 2026-12-22T20:33:38-05:00, sealed 2026-12-23T10:29:48Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-SEC13D_V2-0000902664-26-004953`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 1.24 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000902664-26-004953` by SOROS FUND MANAGEMENT LLC; cover page max 5.8% of class; strong intent: change of control; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 177.0M from COVER_PAGE; parent CAT-SEC13D-0000902664-26-004953.
Twins (band+liq+mom+dd): OEC 2.41, GDRX 2.1, TARA 2.06, IMRX 3.05, IAUX 1.02, BTGO 3.57, TLRY 1.74, CYH 1.39, STTK 4.08, DBI 3.78, DFDV 1.96, AIV 1.23, MDXG 2.92, CD 3.02, DDD 1.42, OGG 1.8, PONY 2.89, CSHR 3.14, SERV 2.105, BKKT 2.25.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.42; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 CVI (CVR ENERGY INC) - accepted 2026-12-22T21:52:29-05:00, sealed 2026-12-23T10:29:48Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-507184`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 25.53 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-507184` by Trafigura US Holdings, Inc.; cover page max 9.5% of class; strong intent: sale of the; Item 5(c): no transactions.
Coverage **ABSTAIN** (DILUTION_RECENT); market value USD 2,566.5M from XBRL; parent CAT-SEC13D-0001193125-26-507184.
Twins (band+liq+mom+dd): CRSP 39.24, BCC 54.71, ANDE 42.57, DJCO 455.41, BLBD 36.89, MNDY 68.17, HTFL 42.98, SHOO 30.29, ROCK 24.74, GEF 59.21, HWC 50.52, NKTR 27.59, GRAL 86.96, WGO 22.06, BFAM 46.88, AAP 35.85, MUR 28.86, AMN 31.98, CCS 43, EZPW 22.41.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.42; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### FORM4 DMRA (Damora Therapeutics, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:32:44Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4-0001104659-26-140122`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 33.07 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-140122` (1 filing(s)) by Fairmount Funds Management LLC (director), Fairmount Healthcare Fund II L.P. (director), Fairmount Healthcare Co-Invest V L.P. (director), Kiselak Tomas (director), Harwin Peter Evan (director).
Coverage **FIRE**; purchases USD 9,999,990, owners 5, top executive no, lag 4 days.
Twins (band+liq+mom+dd): WFRD 83.53, AMRX 22.96, ATEN 45.31, COLL 27.13, TARS 79.28.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 XZO (Exzeo Group, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:32:44Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4-0001193125-26-506871`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 14.07 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-506871` (3 filing(s)) by Mitchell Kevin Andrew (President), Bulku Suela (Chief Financial Officer), Baker Brook Armstrong (General Counsel).
Coverage **FIRE**; purchases USD 453,747, owners 3, top executive yes, lag 4 days.
Twins (band+liq+mom+dd): MED 11.03, JRSH 6.21, PHAR 11.1, MFIN 8.7, ACOG 8.345.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 UBCP (UNITED BANCORP INC /OH/) - filed 2026-12-22, sealed 2026-12-23T10:32:44Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4-0001199012-26-000017`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 15.96 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Form 4 `0001199012-26-000017` (1 filing(s)) by Glessner Gary W (director).
Coverage **FIRE**; purchases USD 58,307, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): ADSE 11.02, JXG 16.35, NXTT 5.8, JOB 7.13, WSBK 14.57.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 DCM (DeFi Capital Markets, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:32:44Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4-0001214659-26-015707`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 4.26 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Form 4 `0001214659-26-015707` (1 filing(s)) by AULT MILTON C III (director).
Coverage **FIRE**; purchases USD 50,454, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): ACCS 3.9, UCAR 3.8, ZKIN 1.68, HUIZ 2.33, CITR 2.59.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 GBDC (GOLUB CAPITAL BDC, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:32:44Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4-0001476765-26-000098`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 11.65 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Form 4 `0001476765-26-000098` (1 filing(s)) by Rival Anita J. (director).
Coverage **FIRE**; purchases USD 171,000, owners 1, top executive no, lag 4 days.
Twins (band+liq+mom+dd): RLJ 11.84, CXM 5.92, PZZA 16.6, QURE 19.18, BOBS 18.81.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 BNC (BNB Standard Corp) - filed 2026-12-22, sealed 2026-12-23T10:32:44Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4-0001482541-26-000105`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 2.9 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Form 4 `0001482541-26-000105` (1 filing(s)) by Scaramucci Anthony (director).
Coverage **FIRE**; purchases USD 99,974, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): OEC 2.41, EPRX 2.55, PONY 2.89, CADL 2.5, AGNT 2.37.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 AOUT (American Outdoor Brands, Inc.) - filed 2026-12-22, sealed 2026-12-23T10:32:44Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4-0001645593-26-000004`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 16.92 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Form 4 `0001645593-26-000004` (1 filing(s)) by Gluchowski Gregory J. Jr. (director).
Coverage **FIRE**; purchases USD 167,400, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): OCSL 11.24, CLDT 13.36, GDOT 10.36, FMNB 12.62, FOR 19.49.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 IE (Ivanhoe Electric Inc.) - filed 2026-12-22, sealed 2026-12-23T10:32:44Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-FORM4-0001654954-26-010797`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 5.51 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Form 4 `0001654954-26-010797` (1 filing(s)) by Neeser Jordan (Chief Financial Officer).
Coverage **FIRE**; purchases USD 66,125, owners 1, top executive yes, lag 4 days.
Twins (band+liq+mom+dd): CUE 5.95, LYTS 13.51, GILT 5.17, OFIX 6.18, IDR 14.65.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

