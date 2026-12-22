# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-22T23:07:47Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 84 (FIRE 32, ABSTAIN 52) over 30 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 38, SEALED 84, SKIP_NOT_OPERATING 17, SKIP_LATE 7, SKIP_NO_TICKER 10, SKIP_REPEAT_90D 16; coverage gaps 2.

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

Sets 382 over 23 signal sessions; events seen: SEALED 382; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 181, FIRE 201
- Descriptive H20_FIRE: +0.91% over 130 pairs
- Descriptive H20_ABSTAIN: +0.62% over 95 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 82 over 29 signal sessions; events seen: SEALED 82; coverage gaps 0.
Decision sample: FIRE sets, window H20, 4 distinct entry week(s).
- MEAN (signed edge over the twins) -15.68% over 16 pairs: **accumulating (no look reached)**
- WIN_RATE 9 of 16 (56.2%): **accumulating (no look reached)**
- Classes: ABSTAIN 45, FIRE 37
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

### FORM4_SHARP NNI (NELNET INC) - filed 2026-12-21, sealed 2026-12-22T10:33:26Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4_SHARP-0001008886-26-000271`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 110.08 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001008886-26-000271` by DUNLAP MICHAEL S (Executive Chairman of Board); purchases USD 171,184,264; top executive no; holding up +287.8%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001008886-26-000271.
Twins (band+liq+mom+dd): BFST 27.65, GSBC 67.76, NTB 50.86, HFWA 23.69, ATLC 73.42, CBNK 34.97, DCOM 33.45, MCBS 29.92, AROW 33.45, TR 34.29, PGC 37.33, CCSI 35.92, FBNC 53.47, FIZZ 34.39, SGP 29.63, SYBT 64.41, PLBC 52.64, IBCP 31.59, MBWM 51.55, SMP 39.86.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04; MECH_SECOND_BUY_20 p=0.57.

### FORM4_SHARP MCHP (MICROCHIP TECHNOLOGY INC) - filed 2026-12-21, sealed 2026-12-22T10:33:26Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4_SHARP-0001181928-26-000044`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 64.93 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001181928-26-000044` by Sanghi Steve (President, CEO and Chair of Bd); purchases USD 1,977,600; top executive yes; holding up +0.3%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001181928-26-000044.
Twins (band+liq+mom+dd): KEYS 329.13, P 137.17, NVMI 313.71, B 35.01, ESI 32.77, SANM 183.08, NTAP 198.4, POWL 168.35, AMD 504.94, SYM 34.42, CMI 440.11, PINS 20.46, ASML 1408.56, NTRA 325.06, TKR 108.13, STM 47.11, TEM 71.22, SPCX 151.77, VSAT 64.2, NEM 106.69.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04; MECH_SECOND_BUY_20 p=0.57.

### FORM4_SHARP NOV (NOV Inc.) - filed 2026-12-21, sealed 2026-12-22T10:33:26Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-505192`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 17.64 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-505192` by MELCHER PATRICIA B (director); purchases USD 103,860; top executive no; holding up +17.2%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-505192.
Twins (band+liq+mom+dd): SKYD 8.44, CNH 11.77, INFQ 10.45, RGTI 12.78, PL 14.14, CLF 12.5, EQX 9.39, SNAP 5.81, RIOT 17.55, DKNG 17.41, NU 12.87, LUNR 11.2, NOK 8.37, IAG 17.08.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04; MECH_SECOND_BUY_20 p=0.57.

### FORM4_SHARP UTI (UNIVERSAL TECHNICAL INSTITUTE INC) - filed 2026-12-21, sealed 2026-12-22T10:33:26Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-505619`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 26.13 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-505619` by Coliseum Capital Management, LLC (director), Shackelton Christopher S (director), Coliseum Capital, LLC (director), COLISEUM CAPITAL PARTNERS, L.P. (director), Gray Adam (director); purchases USD 1,692,004; top executive no; holding up +2.7%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 5; parent CAT-FORM4-0001193125-26-505619.
Twins (band+liq+mom+dd): HRMY 41.21, ORA 91.14, SBLK 28.06, LOAR 80.8, LLYVK 113.52, HROW 37.7, BBNX 26.09, RELX 41.59, BATRK 58.36, VSNT 39.33, NAMS 23.97, XERS 20.74, LIFE 44.58, AMLX 33.44, FRHC 193.3, MMYT 56.18, PACS 51.76, BDC 105.56, PUBM 24.53, GRDN 53.11.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04; MECH_SECOND_BUY_20 p=0.57.

### FORM4_SHARP UEC (URANIUM ENERGY CORP) - filed 2026-12-21, sealed 2026-12-22T10:33:26Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4_SHARP-0001437749-26-040376`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 5.63 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001437749-26-040376` by Abraham Spencer (director); purchases USD 100,122; top executive no; holding up +2.6%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001437749-26-040376.
Twins (band+liq+mom+dd): STNE 7.41, VET 10.15, BTU 16.36, CAI 17.15, OMDA 11.94, PUMP 6.71, SRPT 13.6, FCEL 6.835, GDS 14.09, MLYS 13.68, QURE 19.68, GNL 6.18, RCUS 15.98, PAGS 7.65, NVAX 7.56, TRLV 8.5.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04; MECH_SECOND_BUY_20 p=0.57.

### FORM4_SHARP FBLG (FibroBiologics, Inc.) - filed 2026-12-21, sealed 2026-12-22T10:33:26Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-057727`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 0.0403 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-057727` by Khoja Hamid (Chief Scientific Officer); purchases USD 50,570; top executive no; holding up +315.2%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 3; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-057727.
Twins (band+liq+mom+dd): SOWG 0.95, GSUN 0.1146, CLRB 0.4742, HYFM 0.2427, TELO 0.22, NCNA 0.4726, BEAT 0.254, GBR 0.48, DYAI 0.268, JAGU 0.514, INAB 0.233, BLNE 0.262, PLUT 0.6, ONEG 0.933, DAIC 0.3741, RKTO 0.2266, NEXM 0.6605, BIOX 0.159, YDDL 0.7819, RADX 0.591.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04; MECH_SECOND_BUY_20 p=0.57.

### FORM4_SHARP VRA (Vera Bradley, Inc.) - filed 2026-12-21, sealed 2026-12-22T10:33:26Z, cutoff 2026-12-22T14:15:00Z
Set `CAT-FORM4_SHARP-0001812044-26-000007`, scan `SCAN-US-2026-12-21-G2_RET30`; signal close 5.03 on 2026-12-21; entry: the entry session's opening print (2026-12-22). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001812044-26-000007` by Meslow Andrew (director); purchases USD 79,150; top executive no; holding up +2.3%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001812044-26-000007.
Twins (band+liq+mom+dd): OFIX 6.24, DSP 10.35, CGEM 8.86, OBE 8.52, FUBO 5.62, NLOP 6.82, STRO 8.9, CLPT 7.06, MGTX 7.92, NMAX 7.02, SSYS 5.42, IDR 14.37, YARW 13.57, PRAA 11.13, LAND 6.23, NAVI 6.45, DNA 7.63, DSGN 8.83, RNGR 11.18, FTH 7.7.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.34; FADE10_20 p=0.29; RUN30_20 p=0.04; MECH_SECOND_BUY_20 p=0.57.

### SEC13D FLO (FLOWERS FOODS INC) - accepted 2026-12-22T08:20:58-05:00, sealed 2026-12-22T23:07:21Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-SEC13D-0001193805-26-001666`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 5.33 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Filing `0001193805-26-001666` by Hestia Capital Management, LLC; Item 4 intent words: board, nominate, director, letter.
Coverage **ABSTAIN** (MOVED_ALREADY); pre-entry move +16.89%, market value USD 1,130.4M, dilution filings 0.
Twins (band+liq+mom+dd): UPST 18.22, VSTM 8.18, HMY 14.37, TAL 10.12, MITK 17.49.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.38; RUN30_20 p=0.12.

### SEC13D CSV (CARRIAGE SERVICES INC) - accepted 2026-12-22T18:05:05-05:00, sealed 2026-12-22T23:07:21Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-SEC13D-0000921895-26-003369`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 32.62 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20.
Filing `0000921895-26-003369` by ENGINE CAPITAL, L.P.; Item 4 intent words: board, strategic alternatives.
Coverage **FIRE**; pre-entry move +0.00%, market value USD 517.9M, dilution filings 0.
Twins (band+liq+mom+dd): PXED 20.69, DRD 21.89, CTEV 25.28, PKX 51.35, FTK 23.96.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.38; RUN30_20 p=0.12.

### SEC13D_V2 FLO (FLOWERS FOODS INC) - accepted 2026-12-22T08:20:58-05:00, sealed 2026-12-22T23:07:43Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-SEC13D_V2-0001193805-26-001666`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 5.33 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193805-26-001666` by Hestia Capital Management, LLC; cover page max 7.2% of class; strong intent: nominate; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (MOVED_ALREADY); market value USD 1,130.4M from XBRL; parent CAT-SEC13D-0001193805-26-001666.
Twins (band+liq+mom+dd): UPST 18.22, VSTM 8.18, HMY 14.37, TAL 10.12, MITK 17.49, TDOC 8.46, NUAI 5.11, MFA 6.66, WTTR 15.96, FLNC 6.07, RUN 7.92, ALHC 6.94, BKSY 18.85, ARR 11.94, NXE 7.34, ARQQ 18.94, BZ 15.42, HYMC 16.14, AMPX 8.34, FSM 8.18.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.13; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 CSV (CARRIAGE SERVICES INC) - accepted 2026-12-22T18:05:05-05:00, sealed 2026-12-22T23:07:43Z, cutoff 2026-12-23T14:15:00Z
Set `CAT-SEC13D_V2-0000921895-26-003369`, scan `SCAN-US-2026-12-22-G2_RET30`; signal close 32.62 on 2026-12-22; entry: the entry session's opening print (2026-12-23). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000921895-26-003369` by ENGINE CAPITAL, L.P.; cover page max 7.3% of class; strong intent: strategic alternatives; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 517.9M from XBRL; parent CAT-SEC13D-0000921895-26-003369.
Twins (band+liq+mom+dd): PXED 20.69, DRD 21.89, CTEV 25.28, PKX 51.35, FTK 23.96, AORT 21.49, TEN 47.81, PDS 95.46, IAM 20.35, LQDT 34.68, NSSC 31.63, BGSI 77.18, IMCR 28.9, EFXT 23.05, ZLAB 23.93, GNK 24.79, GHM 79.93, YSWY 22.56, PKE 25.07.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.13; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

