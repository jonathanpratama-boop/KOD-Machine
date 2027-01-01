# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2027-01-01T23:03:13Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 101 (FIRE 38, ABSTAIN 63) over 34 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 40, SEALED 101, SKIP_NOT_OPERATING 19, SKIP_LATE 7, SKIP_NO_TICKER 11, SKIP_REPEAT_90D 18; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 22 | 16 | -2.33% | +3.42% | 0.23 | 0.4111 |
| ABSTAIN | 27 | 16 | -12.34% | -2.03% | -0.80 | 0.7820 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 12 of 22 (54.5%), t 0.73: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 163 over 35 signal sessions; events seen: SEALED 163, SKIP_REPEAT_90D 139, SKIP_NO_TICKER 210, SKIP_NOT_IN_UNIVERSE 124, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +0.94% over 76 pairs: **not eligible at the n>=60 look; continues**
- WIN_RATE 37 of 76 (48.7%): **not eligible at the n>=60 look; continues**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 407 over 28 signal sessions; events seen: SEALED 407, SKIP_NOT_IN_UNIVERSE 28, SKIP_NOT_PURCHASE 23880, SKIP_LATE 308, SKIP_NO_TICKER 24, SKIP_NOT_OPERATING 25, SKIP_REPEAT_90D 232; coverage gaps 2.
- MEAN (signed edge over the twins) -0.29% over 337 pairs: **FAIL (futility) at the n>=240 look**
- WIN_RATE 170 of 337 (50.4%): **FAIL (futility) at the n>=240 look**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 407 over 28 signal sessions; events seen: SEALED 407; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 195, FIRE 212
- Descriptive H20_FIRE: +0.41% over 183 pairs
- Descriptive H20_ABSTAIN: -0.23% over 154 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 99 over 33 signal sessions; events seen: SEALED 99; coverage gaps 0.
Decision sample: FIRE sets, window H20, 6 distinct entry week(s).
- MEAN (signed edge over the twins) -11.34% over 23 pairs: **accumulating (no look reached)**
- WIN_RATE 12 of 23 (52.2%): **accumulating (no look reached)**
- Classes: ABSTAIN 51, FIRE 48
- Descriptive H20_ABSTAIN: -4.24% over 24 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=AFTER: -1.96% over 15 pairs
- Descriptive split POSITION=DURING: -28.91% over 8 pairs
- Descriptive split SHARES_SOURCE=COVER_PAGE: -160.52% over 2 pairs
- Descriptive split SHARES_SOURCE=XBRL: +2.87% over 21 pairs
- Descriptive split STRONG_INTENT=False: -13.03% over 21 pairs
- Descriptive split STRONG_INTENT=True: +6.45% over 2 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +0.12% over 435 pairs in 20 sessions: **not eligible at the n>=240 look; continues**
- Win rate (descriptive, never a primary): 219 of 435 (50.3%)
- By family: SEC13D 22 (+3.42%), DILUTION_8K 76 (+0.94%), FORM4 337 (-0.29%)
- By price band: close_ge_20 154 (-0.86%), close_lt_20 281 (+0.65%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 49 | 0.37 | 0.55 | 0.35 | 0.266 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 49 | 0.53 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 49 | 0.39 | 0.50 | 0.43 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 49 | 0.12 | 0.50 | 0.15 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 76 | 0.49 | 0.55 | n/a | 0.254 | 0.250 |
| DILUTION_8K | GAIN0_20 | 77 | 0.38 | 0.50 | 0.34 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 77 | 0.40 | 0.50 | 0.44 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 77 | 0.25 | 0.50 | 0.15 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 337 | 0.50 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 337 | 0.36 | 0.50 | 0.36 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 337 | 0.30 | 0.50 | 0.35 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 337 | 0.09 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 337 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 337 | 0.36 | 0.50 | 0.36 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 337 | 0.30 | 0.50 | 0.35 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 337 | 0.09 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 272 | 0.56 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 47 | 0.36 | 0.55 | 0.35 | 0.266 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 47 | 0.49 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 47 | 0.40 | 0.50 | 0.44 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 47 | 0.13 | 0.50 | 0.15 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 3 | 0.00 | 0.50 | n/a | 0.250 | 0.250 |

## DILUTION_RECENT tags on Speculation Register sets

867 tags: 228 true, 3 unknown.

## Latest sets

### FORM4 OFG (OFG BANCORP) - filed 2026-12-30, sealed 2026-12-31T10:31:45Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-FORM4-0001434653-26-000010`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 43.06 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Form 4 `0001434653-26-000010` (1 filing(s)) by Garcia Rodriguez Roberto (director).
Coverage **FIRE**; purchases USD 79,574, owners 1, top executive no, lag 2 days.
Twins (band+liq+mom+dd): SNDR 27.26, LFUS 387.82, SFBS 35.23, HTFL 43.18, BC 69.9.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.08.

### FORM4_SHARP STRL (STERLING INFRASTRUCTURE, INC.) - filed 2026-12-30, sealed 2026-12-31T10:32:19Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-FORM4_SHARP-0000874238-26-000130`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 285.62 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0000874238-26-000130` by ROSE B ANDREW (director); purchases USD 296,607; top executive no; holding up +152.9%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0000874238-26-000130.
Twins (band+liq+mom+dd): DINO 89.55, FIX 1174.53, CCJ 65.48, DY 174.19, SMTC 106.79, ENPH 21.63, CBRS 114.18, SNDK 85.55, MTSI 229.15, SFM 48.52, FN 335.39, PAAS 31.88, HOOD 70.28, FCX 50.03, TWLO 177.04, CAT 574.12, CLS 225.45, OSCR 24.38, AEIS 214.95, DOCN 79.5.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.08; MECH_SECOND_BUY_20 p=0.51.

### FORM4_SHARP VTS (Vitesse Energy, Inc.) - filed 2026-12-30, sealed 2026-12-31T10:32:19Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-FORM4_SHARP-0001400706-26-000013`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 13.07 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001400706-26-000013` by Henderson James P (Chief Financial Officer); purchases USD 131,700; top executive yes; holding up +4.9%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001400706-26-000013.
Twins (band+liq+mom+dd): MBUU 19.76, FVRR 6.95, FPI 9.47, AMCX 9.26, CNNE 16.13, SLDB 6.56, MATV 10.5, CPS 17.72, WBTN 8.69, SPIR 8.05, SWIM 8.26, MASS 9.6, HTLD 9.86, DBVT 8.48, OPRT 10.76, RES 5.53, WNC 11.19, OCSL 10.96, AVBC 19.53, GRFS 7.06.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.08; MECH_SECOND_BUY_20 p=0.51.

### FORM4_SHARP OFG (OFG BANCORP) - filed 2026-12-30, sealed 2026-12-31T10:32:19Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-FORM4_SHARP-0001434653-26-000010`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 43.06 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001434653-26-000010` by Garcia Rodriguez Roberto (director); purchases USD 79,574; top executive no; holding up +584.8%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001434653-26-000010.
Twins (band+liq+mom+dd): SNDR 27.26, LFUS 387.82, SFBS 35.23, HTFL 43.18, BC 69.9, AVA 35.92, OXM 23.29, CNX 34.01, IBOC 57.87, GIL 33.96, INGR 85.12, HHH 72.66, SR 78.53, HTO 54.05, GLBE 37.09, SEB 3551.58, BOKF 112.02, TNET 60.82, PEGA 28.39, NGVT 54.99.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.08; MECH_SECOND_BUY_20 p=0.51.

### DILUTION_8K CEPO - event `0001213900-26-134579`, accepted 2026-12-31T16:05:29-05:00, sealed 2026-12-31T23:09:29Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-DILUTION_8K-0001213900-26-134579`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 10.9 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): HQI 17.22, ICCC 14.11, SEVN 6.86, APT 6.58, LBGJ 6.22.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### DILUTION_8K PURR - event `0001193125-26-516388`, accepted 2026-12-31T16:13:02-05:00, sealed 2026-12-31T23:09:29Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-516388`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 7.96 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom): CCC 7.76, BB 14.34, PBR 16.53, BEKE 18.52, NU 12.73.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### DILUTION_8K DMRA - event `0001193125-26-516407`, accepted 2026-12-31T16:28:38-05:00, sealed 2026-12-31T23:09:29Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-516407`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 32.54 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): JOYY 82.44, TXNM 59.2, RELX 42.54, SBRA 21.68, SEPN 52.81.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### DILUTION_8K DFLI - event `0001493152-26-059072`, accepted 2026-12-31T16:30:38-05:00, sealed 2026-12-31T23:09:29Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-059072`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 5.15 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): XLO 8.21, ETSS 10.06, OBA 10.49, MBBC 14.53, OTAI 10.22.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### DILUTION_8K MTXL - event `0001493152-26-059136`, accepted 2026-12-31T17:28:55-05:00, sealed 2026-12-31T23:09:29Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-059136`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 11.2 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): ORIQ 10.55, ETSS 10.06, PLCI 10.02, HBIO 8.77, AIFU 13.86.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### FORM4 NESR (National Energy Services Reunited Corp.) - filed 2026-12-31, sealed 2027-01-01T10:30:12Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-FORM4-0000947871-26-001151`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 21.21 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20.
Form 4 `0000947871-26-001151` (1 filing(s)) by Al-Nowais Yousif Mohammed Ali Nasser (director).
Coverage **FIRE**; purchases USD 10,126,325, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): GPI 250.64, ECO 96.16, ARQT 32.21, LNTH 102.35, CWST 96.39.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.09.

### FORM4 MPU (Mega Matrix Inc) - filed 2026-12-31, sealed 2027-01-01T10:30:12Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-FORM4-0001213900-26-134633`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 6.765 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20.
Form 4 `0001213900-26-134633` (1 filing(s)) by Demir Yaman (director).
Coverage **FIRE**; purchases USD 114,950, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): RNAC 5.54, PCYO 8.67, CMT 18, JRSH 5.92, LMNR 9.29.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.09.

### FORM4 BBTX (Bambusa Therapeutics, Inc.) - filed 2026-12-31, sealed 2027-01-01T10:30:12Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-FORM4-0001231919-26-001805`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 13.88 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20.
Form 4 `0001231919-26-001805` (1 filing(s)) by RA CAPITAL MANAGEMENT, L.P. (director), RA Capital Healthcare Fund LP (director), RA Capital Nexus Fund III, L.P. (director), Kolchinsky Peter (director), Shah Rajeev M. (director).
Coverage **FIRE**; purchases USD 1,862,337, owners 5, top executive no, lag 0 days.
Twins (band+liq+mom+dd): AVBP 10.03, DBVT 8.28, MGTX 7.43, LOVE 6.2, QVCG 7.72.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.09.

### FORM4_SHARP NESR (National Energy Services Reunited Corp.) - filed 2026-12-31, sealed 2027-01-01T10:30:53Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-FORM4_SHARP-0000947871-26-001151`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 21.21 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0000947871-26-001151` by Al-Nowais Yousif Mohammed Ali Nasser (director); purchases USD 10,126,325; top executive no; holding up +204.4%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0000947871-26-001151.
Twins (band+liq+mom+dd): GPI 250.64, ECO 96.16, ARQT 32.21, LNTH 102.35, CWST 96.39, BATRK 58.195, PSN 55.38, MLAB 147.97, NOVT 140.63, TDS 33.5, CHEF 116.28, CTRI 24.29, RELX 42.54, FMS 21.23, ATRO 71.925, FOX 65.56, XERS 20.95, DNLI 21.72, HNI 49.3, OPLN 36.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.09; MECH_SECOND_BUY_20 p=0.55.

### FORM4_SHARP MPU (Mega Matrix Inc) - filed 2026-12-31, sealed 2027-01-01T10:30:53Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001213900-26-134633`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 6.765 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001213900-26-134633` by Demir Yaman (director); purchases USD 114,950; top executive no; holding up n/a.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001213900-26-134633.
Twins (band+liq+mom+dd): RNAC 5.54, PCYO 8.67, CMT 18, JRSH 5.92, LMNR 9.29, RMBI 12.76, ACOG 8.06, INBK 19.94, FNRN 13.74, OPHC 7.38, OPTX 7.29, BSET 17.1, AFRI 11.23, KWY 7.26, RNA 6.31, AMBX 14.15, KRO 6.48, EVI 17.18, PHAR 10.85, MKTW 17.56.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.09; MECH_SECOND_BUY_20 p=0.55.

### FORM4_SHARP BBTX (Bambusa Therapeutics, Inc.) - filed 2026-12-31, sealed 2027-01-01T10:30:53Z, cutoff 2027-01-04T14:15:00Z
Set `CAT-FORM4_SHARP-0001231919-26-001805`, scan `SCAN-US-2026-12-31-G2_RET30`; signal close 13.88 on 2026-12-31; entry: the entry session's opening print (2027-01-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001231919-26-001805` by RA CAPITAL MANAGEMENT, L.P. (director), RA Capital Healthcare Fund LP (director), RA Capital Nexus Fund III, L.P. (director), Kolchinsky Peter (director), Shah Rajeev M. (director); purchases USD 1,862,337; top executive no; holding up +2.1%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 5; parent CAT-FORM4-0001231919-26-001805.
Twins (band+liq+mom+dd): AVBP 10.03, DBVT 8.28, MGTX 7.43, LOVE 6.2, QVCG 7.72, KURA 6.68, DSGN 8.13, CLPT 6.28, HELP 7.675, AEVA 9.175, BETR 9.89, IPX 11.85, SES 6.4, LTGO 11.15, GPRK 7.74, HNRG 9.2, ZUMZ 10.73, ARVN 5.78, GLSI 15.46, CAL 9.07.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.09; MECH_SECOND_BUY_20 p=0.55.

