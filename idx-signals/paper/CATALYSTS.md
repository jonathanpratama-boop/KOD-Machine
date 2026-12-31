# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-31T23:09:11Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 101 (FIRE 38, ABSTAIN 63) over 34 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 40, SEALED 101, SKIP_NOT_OPERATING 19, SKIP_LATE 7, SKIP_NO_TICKER 11, SKIP_REPEAT_90D 18; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 22 | 16 | -2.33% | +3.42% | 0.23 | 0.4111 |
| ABSTAIN | 25 | 15 | -11.53% | -0.43% | -0.27 | 0.6060 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 12 of 22 (54.5%), t 0.73: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 158 over 34 signal sessions; events seen: SEALED 158, SKIP_REPEAT_90D 135, SKIP_NO_TICKER 207, SKIP_NOT_IN_UNIVERSE 119, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +0.92% over 75 pairs: **not eligible at the n>=60 look; continues**
- WIN_RATE 36 of 75 (48.0%): **not eligible at the n>=60 look; continues**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 404 over 27 signal sessions; events seen: SEALED 404, SKIP_NOT_IN_UNIVERSE 28, SKIP_NOT_PURCHASE 23595, SKIP_LATE 308, SKIP_NO_TICKER 24, SKIP_NOT_OPERATING 24, SKIP_REPEAT_90D 231; coverage gaps 2.
- MEAN (signed edge over the twins) -0.17% over 321 pairs: **FAIL (futility) at the n>=240 look**
- WIN_RATE 160 of 321 (49.8%): **FAIL (futility) at the n>=240 look**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 404 over 27 signal sessions; events seen: SEALED 404; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 193, FIRE 211
- Descriptive H20_FIRE: +0.37% over 175 pairs
- Descriptive H20_ABSTAIN: -0.38% over 146 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 99 over 33 signal sessions; events seen: SEALED 99; coverage gaps 0.
Decision sample: FIRE sets, window H20, 6 distinct entry week(s).
- MEAN (signed edge over the twins) -11.34% over 23 pairs: **accumulating (no look reached)**
- WIN_RATE 12 of 23 (52.2%): **accumulating (no look reached)**
- Classes: ABSTAIN 51, FIRE 48
- Descriptive H20_ABSTAIN: -2.78% over 22 pairs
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
- MEAN (signed edge over the twins) +0.22% over 418 pairs in 19 sessions: **not eligible at the n>=240 look; continues**
- Win rate (descriptive, never a primary): 208 of 418 (49.8%)
- By family: SEC13D 22 (+3.42%), DILUTION_8K 75 (+0.92%), FORM4 321 (-0.17%)
- By price band: close_ge_20 151 (-1.06%), close_lt_20 267 (+0.94%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 47 | 0.38 | 0.55 | 0.34 | 0.264 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 47 | 0.55 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 47 | 0.38 | 0.50 | 0.44 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 47 | 0.13 | 0.50 | 0.15 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 75 | 0.48 | 0.55 | n/a | 0.254 | 0.250 |
| DILUTION_8K | GAIN0_20 | 76 | 0.38 | 0.50 | 0.34 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 76 | 0.39 | 0.50 | 0.44 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 76 | 0.25 | 0.50 | 0.15 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 321 | 0.50 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 321 | 0.36 | 0.50 | 0.37 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 321 | 0.30 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 321 | 0.08 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 321 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 321 | 0.36 | 0.50 | 0.37 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 321 | 0.30 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 321 | 0.08 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 249 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 45 | 0.38 | 0.55 | 0.34 | 0.265 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 45 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 45 | 0.40 | 0.50 | 0.46 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 45 | 0.13 | 0.50 | 0.15 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 3 | 0.00 | 0.50 | n/a | 0.250 | 0.250 |

## DILUTION_RECENT tags on Speculation Register sets

848 tags: 219 true, 3 unknown.

## Latest sets

### SEC13D_V2 PSQL (Pasqal Holding SA) - accepted 2026-12-30T16:53:16-05:00, sealed 2026-12-30T23:34:27Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-515404`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 5.22 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-515404` by Plancton; cover page max 10.5% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 1,105.2M from COVER_PAGE; parent CAT-SEC13D-0001193125-26-515404.
Twins (band+liq+mom+dd): ALOY 5.11, MUX 9.92, ADIG 10.14, FRNM 10.87, NAVI 6.08, TSSI 5.44, MNTN 5.84, HMH 13.23, CDNL 5.9, CMCL 17.56, LPTH 6.78, BVS 10.62, PBYI 7.55, FUBO 5.67, APPS 7.73, ABX 6.25, SUPV 5.41.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.43; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### DILUTION_8K SHAZ - event `0001493152-26-058703`, accepted 2026-12-30T07:32:08-05:00, sealed 2026-12-30T23:34:47Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-058703`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 28.39 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move -6.95%.
Twins (band+liq+mom+dd): KALU 103.01, VOYG 21.44, CLMT 29.005, ECG 92.56, BAND 42.67.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### DILUTION_8K EFOI - event `0001628280-26-081478`, accepted 2026-12-30T11:37:06-05:00, sealed 2026-12-30T23:34:47Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-DILUTION_8K-0001628280-26-081478`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 2.565 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.98%.
Twins (band+liq+mom+dd): KNDI 2.965, CMND 2.72, CMCM 1.78, BTOC 1.51, RYOJ 1.94.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### DILUTION_8K BZAI - event `0001871638-26-000098`, accepted 2026-12-30T17:13:43-05:00, sealed 2026-12-30T23:34:47Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-DILUTION_8K-0001871638-26-000098`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 0.2216 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom): WETO 0.6798, TAOP 0.2821, PSIG 0.374, OPAL 0.86, CNTY 0.588.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### DILUTION_8K SRFM - event `0001193125-26-515459`, accepted 2026-12-30T17:16:18-05:00, sealed 2026-12-30T23:34:47Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-515459`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 0.3111 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): CRBU 0.2842, DEFT 0.2529, OXSQ 0.5723, CGTX 0.605, CMPX 0.7195.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.39; RUN30_20 p=0.25.

### SEC13D CNTY (CENTURY CASINOS INC /CO/) - accepted 2026-12-30T19:43:10-05:00, sealed 2026-12-31T10:27:51Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D-0000911916-26-000083`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 0.588 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Filing `0000911916-26-000083` by HOETZINGER PETER; Item 4 intent words: none.
Coverage **ABSTAIN** (MICROCAP); pre-entry move +0.00%, market value USD 16.5M, dilution filings 0.
Twins (band+liq+mom+dd): MBOT 0.7848, PETS 0.8934, AUID 0.31, RUBI 0.8175, OPAL 0.86.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.38; RUN30_20 p=0.13.

### SEC13D MTXL (Eos SENOLYTIX, Inc.) - accepted 2026-12-30T20:09:23-05:00, sealed 2026-12-31T10:27:51Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D-0001493152-26-058925`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 10.51 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Filing `0001493152-26-058925` by Winograd Jerold; Item 4 intent words: none.
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); pre-entry move +0.00%, market value USD 38.4M, dilution filings 1.
Twins (band+liq+mom+dd): ACFN 15.9, RDIB 12.34, AKA 8.79, PCSA 15.43, CSBR 9.31.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.38; RUN30_20 p=0.13.

### SEC13D_V2 CNTY (CENTURY CASINOS INC /CO/) - accepted 2026-12-30T19:43:10-05:00, sealed 2026-12-31T10:28:57Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D_V2-0000911916-26-000083`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 0.588 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000911916-26-000083` by HOETZINGER PETER; cover page max 4.9% of class; strong intent: none; Item 5(c): no transactions.
Coverage **ABSTAIN** (MICROCAP); market value USD 16.5M from XBRL; parent CAT-SEC13D-0000911916-26-000083.
Twins (band+liq+mom+dd): MBOT 0.7848, PETS 0.8934, AUID 0.31, RUBI 0.8175, OPAL 0.86, PSIG 0.374, NMG 0.7777, IHRT 0.4457, GRSD 0.5047, CHRS 0.5399, TAOP 0.2821, BZFD 0.545, WETO 0.6798, AIAI 0.4608, FTCI 0.9067, FFR 0.7046, FAMI 0.2406, PLAG 0.4105.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.13; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 MTXL (Eos SENOLYTIX, Inc.) - accepted 2026-12-30T20:09:23-05:00, sealed 2026-12-31T10:28:57Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D_V2-0001493152-26-058925`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 10.51 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001493152-26-058925` by Winograd Jerold; cover page max 9.9905% of class; strong intent: none; Item 5(c): 4 price(s).
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); market value USD 38.4M from XBRL; parent CAT-SEC13D-0001493152-26-058925.
Twins (band+liq+mom+dd): JG 6.3, PLRZ 9.61, APLM 17.86, VHC 8.83, RDIB 12.34, AERT 6.75, ONMD 6, AIIR 7.25, PCSA 15.43, ELOX 13, MXC 8.94, GSIW 11.33, ACFN 15.9, UG 8, AKA 8.79, HDL 9.475, XLO 8.1.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.13; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### FORM4 STRL (STERLING INFRASTRUCTURE, INC.) - filed 2026-12-30, sealed 2026-12-31T10:31:45Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-FORM4-0000874238-26-000130`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 285.62 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Form 4 `0000874238-26-000130` (1 filing(s)) by ROSE B ANDREW (director).
Coverage **FIRE**; purchases USD 296,607, owners 1, top executive no, lag 7 days.
Twins (band+liq+mom+dd): DINO 89.55, FIX 1174.53, CCJ 65.48, DY 174.19, SMTC 106.79.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.08.

### FORM4 VTS (Vitesse Energy, Inc.) - filed 2026-12-30, sealed 2026-12-31T10:31:45Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-FORM4-0001400706-26-000013`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 13.07 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Form 4 `0001400706-26-000013` (1 filing(s)) by Henderson James P (Chief Financial Officer).
Coverage **FIRE**; purchases USD 131,700, owners 1, top executive yes, lag 0 days.
Twins (band+liq+mom+dd): MBUU 19.76, FVRR 6.95, FPI 9.47, AMCX 9.26, CNNE 16.13.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.30; RUN30_20 p=0.08.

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

