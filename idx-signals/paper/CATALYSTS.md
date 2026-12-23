# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-23T10:29:51Z). Nothing here is a result until a look is reached.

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

Sets 382 over 23 signal sessions; events seen: SEALED 382, SKIP_NOT_IN_UNIVERSE 25, SKIP_NOT_PURCHASE 21607, SKIP_LATE 300, SKIP_NO_TICKER 20, SKIP_NOT_OPERATING 19, SKIP_REPEAT_90D 215; coverage gaps 1.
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

