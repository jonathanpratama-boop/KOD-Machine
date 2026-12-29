# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-29T23:10:14Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 97 (FIRE 37, ABSTAIN 60) over 33 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 40, SEALED 97, SKIP_NOT_OPERATING 19, SKIP_LATE 7, SKIP_NO_TICKER 11, SKIP_REPEAT_90D 17; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 20 | 15 | -2.84% | +2.37% | 0.10 | 0.4607 |
| ABSTAIN | 23 | 13 | -12.08% | -0.77% | -0.36 | 0.6386 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 10 of 20 (50.0%), t 0.47: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 150 over 32 signal sessions; events seen: SEALED 150, SKIP_REPEAT_90D 127, SKIP_NO_TICKER 194, SKIP_NOT_IN_UNIVERSE 110, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +2.27% over 73 pairs: **not eligible at the n>=60 look; continues**
- WIN_RATE 36 of 73 (49.3%): **not eligible at the n>=60 look; continues**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 401 over 26 signal sessions; events seen: SEALED 401, SKIP_NOT_IN_UNIVERSE 27, SKIP_NOT_PURCHASE 22977, SKIP_LATE 300, SKIP_NO_TICKER 23, SKIP_NOT_OPERATING 23, SKIP_REPEAT_90D 227; coverage gaps 1.
- MEAN (signed edge over the twins) -0.26% over 297 pairs: **FAIL (futility) at the n>=240 look**
- WIN_RATE 149 of 297 (50.2%): **FAIL (futility) at the n>=240 look**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 401 over 26 signal sessions; events seen: SEALED 401; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 192, FIRE 209
- Descriptive H20_FIRE: -0.22% over 164 pairs
- Descriptive H20_ABSTAIN: +0.50% over 133 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 91 over 31 signal sessions; events seen: SEALED 91; coverage gaps 0.
Decision sample: FIRE sets, window H20, 5 distinct entry week(s).
- MEAN (signed edge over the twins) -13.98% over 20 pairs: **accumulating (no look reached)**
- WIN_RATE 10 of 20 (50.0%): **accumulating (no look reached)**
- Classes: ABSTAIN 49, FIRE 42
- Descriptive H20_ABSTAIN: -3.62% over 20 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=AFTER: -4.02% over 12 pairs
- Descriptive split POSITION=DURING: -28.91% over 8 pairs
- Descriptive split SHARES_SOURCE=COVER_PAGE: -160.52% over 2 pairs
- Descriptive split SHARES_SOURCE=XBRL: +2.31% over 18 pairs
- Descriptive split STRONG_INTENT=False: -15.17% over 19 pairs
- Descriptive split STRONG_INTENT=True: +8.68% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +0.35% over 390 pairs in 17 sessions: **not eligible at the n>=240 look; continues**
- Win rate (descriptive, never a primary): 195 of 390 (50.0%)
- By family: SEC13D 20 (+2.37%), DILUTION_8K 73 (+2.27%), FORM4 297 (-0.26%)
- By price band: close_ge_20 143 (-1.46%), close_lt_20 247 (+1.39%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 43 | 0.37 | 0.55 | 0.34 | 0.265 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 43 | 0.53 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 43 | 0.40 | 0.50 | 0.43 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 43 | 0.12 | 0.50 | 0.13 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 73 | 0.49 | 0.55 | n/a | 0.253 | 0.250 |
| DILUTION_8K | GAIN0_20 | 74 | 0.36 | 0.50 | 0.34 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 74 | 0.41 | 0.50 | 0.44 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 74 | 0.24 | 0.50 | 0.15 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 297 | 0.50 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 297 | 0.36 | 0.50 | 0.38 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 297 | 0.29 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 297 | 0.07 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 297 | 0.52 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 297 | 0.36 | 0.50 | 0.37 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 297 | 0.29 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 297 | 0.07 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 249 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 40 | 0.38 | 0.55 | 0.34 | 0.265 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 40 | 0.50 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 40 | 0.40 | 0.50 | 0.45 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 40 | 0.12 | 0.50 | 0.15 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

808 tags: 206 true, 3 unknown.

## Latest sets

### DILUTION_8K CELU - event `0001493152-26-058506`, accepted 2026-12-28T17:15:15-05:00, sealed 2026-12-28T23:27:15Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-058506`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 0.8801 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): REBN 0.9101, CNET 0.6825, VS 0.7234, MREO 0.2791, RMCF 0.695.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.36; FADE10_20 p=0.41; RUN30_20 p=0.24.

### SEC13D JUNS (JUPITER NEUROSCIENCES, INC.) - accepted 2026-12-28T21:30:03-05:00, sealed 2026-12-29T10:29:10Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-SEC13D-0001193125-26-511070`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 3.75 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-511070` by Ikarian Capital, LLC; Item 4 intent words: board, merger, acquisition, proxy, director, change of control, letter.
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); pre-entry move +0.00%, market value USD 4.9M, dilution filings 1.
Twins (band+liq+mom+dd): DAIO 2.91, AAME 1.72, MOGU 2.06, ATTT 3.5, LOAN 3.51.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12.

### SEC13D_V2 JUNS (JUPITER NEUROSCIENCES, INC.) - accepted 2026-12-28T21:30:03-05:00, sealed 2026-12-29T10:29:27Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-511070`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 3.75 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-511070` by Ikarian Capital, LLC; cover page max 12.7% of class; strong intent: proxy, change of control; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); market value USD 4.9M from XBRL; parent CAT-SEC13D-0001193125-26-511070.
Twins (band+liq+mom+dd): DAIO 2.91, AAME 1.72, MOGU 2.06, ATTT 3.5, LOAN 3.51, MCHX 1.47, AMBO 2.24, MTEK 2.99, CSAI 2.58, NTIP 1.54, HBNB 4.98, AIRI 3.05, THH 2.23, FEBO 1.45, BGLC 1.29, THCH 1.355, CCEL 4.96, AENT 4.75, ABVC 1.0497, BMHL 4.29.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### FORM4 GEMI (Gemini Space Station, Inc.) - filed 2026-12-28, sealed 2026-12-29T10:31:53Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-FORM4-0001104659-26-141053`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 1.335 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-141053` (1 filing(s)) by Winklevoss Capital Fund, LLC (director), Winklevoss Cameron Howard (director), Winklevoss Tyler Howard (director).
Coverage **FIRE**; purchases USD 1,479,328, owners 3, top executive no, lag 5 days.
Twins (band+liq+mom+dd): STIM 1.67, DUOT 2.78, LWLG 2.97, GILT 4.96, KOPN 2.75.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.29; RUN30_20 p=0.07.

### FORM4 CLDI (Calidi Biotherapeutics, Inc.) - filed 2026-12-28, sealed 2026-12-29T10:31:53Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-FORM4-0001493152-26-058526`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 1.01 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-058526` (3 filing(s)) by Leftwich Scott (director), Poma Eric E (Chief Executive Officer), Schoeneck James A (director).
Coverage **FIRE**; purchases USD 950,000, owners 3, top executive yes, lag 5 days.
Twins (band+liq+mom+dd): CVV 4.56, LXEH 2.52, PLYX 2.59, MTEK 2.99, HBNB 4.98.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.29; RUN30_20 p=0.07.

### FORM4 FCHL (Fitness Champs Holdings Ltd) - filed 2026-12-28, sealed 2026-12-29T10:31:53Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-FORM4-0001493152-26-058540`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 0.6749 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-058540` (1 filing(s)) by Lee Joyce Jue Hui (CEO & Director).
Coverage **FIRE**; purchases USD 72,800, owners 1, top executive yes, lag 11 days.
Twins (band+liq+mom+dd): NXAT 0.2504, MRLN 0.5647, VENU 0.952, RANI 0.537, TRUG 0.5025.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.29; RUN30_20 p=0.07.

### FORM4 MITT (TPG Mortgage Investment Trust, Inc.) - filed 2026-12-28, sealed 2026-12-29T10:31:53Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-FORM4-0001628280-26-081305`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 4.12 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20.
Form 4 `0001628280-26-081305` (1 filing(s)) by Smith Nicholas P (Chief Investment Officer).
Coverage **FIRE**; purchases USD 792,756, owners 1, top executive no, lag 4 days.
Twins (band+liq+mom+dd): SIDU 1.02, TBLA 1.98, ASPN 4.48, WRD 3.06, SGML 3.98.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.29; RUN30_20 p=0.07.

### FORM4_SHARP GEMI (Gemini Space Station, Inc.) - filed 2026-12-28, sealed 2026-12-29T10:32:33Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-141053`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 1.335 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-141053` by Winklevoss Capital Fund, LLC (director), Winklevoss Cameron Howard (director), Winklevoss Tyler Howard (director); purchases USD 1,479,328; top executive no; holding up +16.6%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 2; routine owners 0 of 3; parent CAT-FORM4-0001104659-26-141053.
Twins (band+liq+mom+dd): STIM 1.67, DUOT 2.78, LWLG 2.97, GILT 4.96, KOPN 2.75, NXH 1.19, SLDP 1.41, USAS 2.15, TWI 4.58, DDD 1.46, WTI 2.74, BNC 2.9, XXI 4.18, SIDU 1.02, BLDP 1.11, SGML 3.98, WRD 3.06, TBLA 1.98, ASPN 4.48, SATL 2.63.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.29; RUN30_20 p=0.07; MECH_SECOND_BUY_20 p=0.51.

### FORM4_SHARP CLDI (Calidi Biotherapeutics, Inc.) - filed 2026-12-28, sealed 2026-12-29T10:32:33Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-058526`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 1.01 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-058526` by Leftwich Scott (director), Poma Eric E (Chief Executive Officer), Schoeneck James A (director); purchases USD 950,000; top executive yes; holding up +10102.0%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 3; parent CAT-FORM4-0001493152-26-058526.
Twins (band+liq+mom+dd): CVV 4.56, LXEH 2.52, PLYX 2.59, MTEK 2.99, HBNB 4.98, ABVC 1.0497, LANV 1.01, NTIP 1.54, AENT 4.75, IMRN 1.266, EHGO 4.23, EDTK 1.04, THCH 1.355, BMHL 4.29, MWC 1.67, QH 3.71, MB 4.92, BGLC 1.29, GURE 3.24, AMBO 2.24.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.29; RUN30_20 p=0.07; MECH_SECOND_BUY_20 p=0.51.

### FORM4_SHARP FCHL (Fitness Champs Holdings Ltd) - filed 2026-12-28, sealed 2026-12-29T10:32:33Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-058540`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 0.6749 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-058540` by Lee Joyce Jue Hui (CEO & Director); purchases USD 72,800; top executive yes; holding up n/a.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-058540.
Twins (band+liq+mom+dd): NXAT 0.2504, MRLN 0.5647, VENU 0.952, RANI 0.537, TRUG 0.5025, AIB 0.3641, GANX 0.731, RDZN 0.778, BIRD 0.9381, EMAT 0.6752, CURR 0.67, JELD 0.5491, SID 0.5551, QTEX 0.7447, ELTX 0.8012, AXG 0.1058, GLDG 0.5837, CRBU 0.284, CHGG 0.4722, GMM 0.8517.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.29; RUN30_20 p=0.07; MECH_SECOND_BUY_20 p=0.51.

### FORM4_SHARP MITT (TPG Mortgage Investment Trust, Inc.) - filed 2026-12-28, sealed 2026-12-29T10:32:33Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-FORM4_SHARP-0001628280-26-081305`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 4.12 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001628280-26-081305` by Smith Nicholas P (Chief Investment Officer); purchases USD 792,756; top executive no; holding up +109.8%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001628280-26-081305.
Twins (band+liq+mom+dd): SIDU 1.02, TBLA 1.98, ASPN 4.48, WRD 3.06, SGML 3.98, ASM 3.93, KOPN 2.75, NXH 1.19, GILT 4.96, SATL 2.63, VRRM 1.68, ITRG 1.47, XXI 4.18, TWI 4.58, SLDP 1.41, INDI 1.63, EGY 4.64, DUOT 2.78, VUZI 1.26, USAS 2.15.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.36; FADE10_20 p=0.29; RUN30_20 p=0.07; MECH_SECOND_BUY_20 p=0.51.

### SEC13D MFA (MFA FINANCIAL, INC.) - accepted 2026-12-29T12:49:27-05:00, sealed 2026-12-29T23:10:08Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-SEC13D-0000904853-26-000009`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 6.65 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20.
Filing `0000904853-26-000009` by Amster Howard; Item 4 intent words: board, merger, acquisition, director.
Coverage **FIRE**; pre-entry move +1.53%, market value USD 672.0M, dilution filings 0.
Twins (band+liq+mom+dd): ORC 5.29, DX 10.08, CALY 17.17, LBTYK 12.03, GTN 8.43.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12.

### SEC13D JOUT (JOHNSON OUTDOORS INC) - accepted 2026-12-29T16:08:25-05:00, sealed 2026-12-29T23:10:08Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-SEC13D-0000807249-26-000111`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 26.03 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20.
Filing `0000807249-26-000111` by GAMCO INVESTORS, INC. ET AL; Item 4 intent words: director.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.00%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): IMOS 36.63, FLXS 55.27, KRUS 20.01, LGIH 32.99, FNGD 26.63.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12.

### SEC13D UTI (UNIVERSAL TECHNICAL INSTITUTE INC) - accepted 2026-12-29T16:22:01-05:00, sealed 2026-12-29T23:10:08Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-SEC13D-0001193125-26-513488`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 28.79 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-513488` by Coliseum Capital Management, LLC; Item 4 intent words: merger, director.
Coverage **FIRE**; pre-entry move +0.00%, market value USD 1,586.3M, dilution filings 0.
Twins (band+liq+mom+dd): BEAM 27.03, PRG 46.87, PLUS 107.89, LINC 27.95, BCO 133.67.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12.

### SEC13D NAGE (Niagen Bioscience, Inc.) - accepted 2026-12-29T17:00:03-05:00, sealed 2026-12-29T23:10:08Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-SEC13D-0001012975-26-001233`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 1.84 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20.
Filing `0001012975-26-001233` by Fried Robert N; Item 4 intent words: board, director.
Coverage **FIRE**; pre-entry move +0.00%, market value USD 145.7M, dilution filings 0.
Twins (band+liq+mom+dd): TAOX 1.64, INDP 2.99, TII 1.48, TDUP 1.53, TGEN 1.77.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12.

