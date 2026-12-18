# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-18T23:17:01Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 80 (FIRE 31, ABSTAIN 49) over 28 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 38, SEALED 80, SKIP_NOT_OPERATING 17, SKIP_LATE 7, SKIP_NO_TICKER 10, SKIP_REPEAT_90D 14; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 8 | 6 | -14.54% | -5.23% | -0.55 | 0.6973 |
| ABSTAIN | 11 | 6 | -17.91% | -6.77% | -0.85 | 0.7840 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 4 of 8 (50.0%), t 0.27: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 119 over 27 signal sessions; events seen: SEALED 119, SKIP_REPEAT_90D 106, SKIP_NO_TICKER 133, SKIP_NOT_IN_UNIVERSE 82, SKIP_NOT_OPERATING 1; coverage gaps 1.
- MEAN (signed edge over the twins) +2.65% over 30 pairs: **accumulating (no look reached)**
- WIN_RATE 15 of 30 (50.0%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 369 over 21 signal sessions; events seen: SEALED 369, SKIP_NOT_IN_UNIVERSE 13, SKIP_NOT_PURCHASE 14364, SKIP_LATE 41, SKIP_NO_TICKER 11, SKIP_NOT_OPERATING 15, SKIP_REPEAT_90D 204; coverage gaps 1.
- MEAN (signed edge over the twins) +2.23% over 78 pairs: **accumulating (no look reached)**
- WIN_RATE 40 of 78 (51.3%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 369 over 21 signal sessions; events seen: SEALED 369; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 174, FIRE 195
- Descriptive H20_FIRE: +1.90% over 48 pairs
- Descriptive H20_ABSTAIN: +0.17% over 30 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 78 over 27 signal sessions; events seen: SEALED 78; coverage gaps 0.
Decision sample: FIRE sets, window H20, 3 distinct entry week(s).
- MEAN (signed edge over the twins) -40.11% over 9 pairs: **accumulating (no look reached)**
- WIN_RATE 4 of 9 (44.4%): **accumulating (no look reached)**
- Classes: ABSTAIN 42, FIRE 36
- Descriptive H20_ABSTAIN: -11.32% over 8 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=AFTER: -2.00% over 3 pairs
- Descriptive split POSITION=DURING: -59.16% over 6 pairs
- Descriptive split SHARES_SOURCE=COVER_PAGE: -160.52% over 2 pairs
- Descriptive split SHARES_SOURCE=XBRL: -5.70% over 7 pairs
- Descriptive split STRONG_INTENT=False: -46.21% over 8 pairs
- Descriptive split STRONG_INTENT=True: +8.68% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +1.82% over 116 pairs in 7 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 59 of 116 (50.9%)
- By family: SEC13D 8 (-5.23%), DILUTION_8K 30 (+2.65%), FORM4 78 (+2.23%)
- By price band: close_ge_20 52 (+0.83%), close_lt_20 64 (+2.62%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 19 | 0.26 | 0.55 | 0.29 | 0.276 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 19 | 0.53 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 19 | 0.53 | 0.50 | 0.52 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 19 | 0.11 | 0.50 | 0.14 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 30 | 0.50 | 0.55 | n/a | 0.253 | 0.250 |
| DILUTION_8K | GAIN0_20 | 30 | 0.40 | 0.50 | 0.36 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 30 | 0.33 | 0.50 | 0.46 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 30 | 0.13 | 0.50 | 0.18 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 78 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 78 | 0.33 | 0.50 | 0.36 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 78 | 0.27 | 0.50 | 0.36 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 78 | 0.04 | 0.50 | 0.07 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 78 | 0.49 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 78 | 0.33 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 78 | 0.27 | 0.50 | 0.33 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 78 | 0.04 | 0.50 | 0.06 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 2 | 1.00 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 17 | 0.24 | 0.55 | 0.25 | 0.279 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 17 | 0.41 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 17 | 0.59 | 0.50 | 0.56 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 17 | 0.12 | 0.50 | 0.15 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

657 tags: 169 true, 2 unknown.

## Latest sets

### DILUTION_8K ARTV - event `0001193125-26-493831`, accepted 2026-12-11T06:47:25-05:00, sealed 2026-12-11T23:06:51Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-493831`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 4.62 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +17.56%.
Twins (band+liq+mom+dd): PCT 1.96, AREC 1.18, XTND 2.76, BTQ 1.905, GLAS 1.78.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.34; RUN30_20 p=0.10.

### DILUTION_8K MTVA - event `0001104659-26-136435`, accepted 2026-12-11T09:05:15-05:00, sealed 2026-12-11T23:06:51Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-DILUTION_8K-0001104659-26-136435`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 0.7532 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.03%.
Twins (band+liq+mom+dd): UPLD 0.9, SNES 0.6448, LIQT 0.2154, IHT 0.86, TWAV 0.975.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.34; RUN30_20 p=0.10.

### DILUTION_8K PLBY - event `0001193125-26-494477`, accepted 2026-12-11T16:20:06-05:00, sealed 2026-12-11T23:06:51Z, cutoff 2026-12-14T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-494477`, scan `SCAN-US-2026-12-11-G2_RET30`; signal close 0.77 on 2026-12-11; entry: the entry session's opening print (2026-12-14). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): OPTU 0.53, PALI 0.9989, ZYN 0.28, QSI 0.9921, ABR 0.7397.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.38; FADE10_20 p=0.34; RUN30_20 p=0.10.

### SEC13D NEWP (NEW PACIFIC METALS CORP) - accepted 2026-12-17T16:31:24-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001104659-26-138490`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 4.12 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-138490` by Feng Rui; Item 4 intent words: board, merger, acquisition, director.
Coverage **FIRE**; pre-entry move +1.23%, market value USD 708.2M, dilution filings 0.
Twins (band+liq+mom+dd): UROY 2.29, EPRX 2.74, EGY 4.51, OEC 2.4, SERV 2.16.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D SVM (SILVERCORP METALS INC) - accepted 2026-12-17T16:32:18-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001104659-26-138496`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 6.94 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-138496` by Feng Rui; Item 4 intent words: board, merger, acquisition, director.
Coverage **FIRE**; pre-entry move -0.86%, market value USD 1,511.1M, dilution filings 0.
Twins (band+liq+mom+dd): RCUS 16.05, PPTA 16.05, UEC 5.7, PUMP 6.76, OCUL 5.96.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D WATR (Air Water Ventures Ltd) - accepted 2026-12-17T18:42:23-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0000929638-26-004744`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 0.9231 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0000929638-26-004744` by Tau Capital Holding Ltd; Item 4 intent words: board.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.23%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): DYAI 0.2649, CTW 0.8951, YJ 0.98, MNDR 0.7803, XTNT 0.193.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D FUSE (Fusemachines Inc.) - accepted 2026-12-18T14:40:38-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001213900-26-130845`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 0.1474 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001213900-26-130845` by Consilium Investment Management, LLC; Item 4 intent words: board, letter.
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); pre-entry move -6.11%, market value USD 4.8M, dilution filings 1.
Twins (band+liq+mom+dd): PRPL 0.7709, LITS 0.7771, FMST 0.29, KTTA 0.37, MBIO 0.2354.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D FBYD (Falcon's Beyond Global, Inc.) - accepted 2026-12-18T16:05:03-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001193125-26-503215`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 7.53 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-503215` by Infinite Acquisitions Partners LLC; Item 4 intent words: board, merger, acquisition.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.00%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): REFI 8.77, AP 7.03, VMET 7.57, NCT 8.05, AUDC 9.8.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D AVRX (Avere Therapeutics, Inc.) - accepted 2026-12-18T16:15:03-05:00, sealed 2026-12-18T23:16:07Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D-0001193125-26-503277`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 28 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-503277` by Fairmount Funds Management LLC; Item 4 intent words: board, merger, proxy, director, change of control.
Coverage **ABSTAIN** (DILUTION_RECENT); pre-entry move +0.00%, market value USD 128.2M, dilution filings 2.
Twins (band+liq+mom+dd): RGCO 23.1, CCEC 20.5, RPGL 40.74, TAYD 58.95, MAAS 20.23.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D_V2 NEWP (NEW PACIFIC METALS CORP) - accepted 2026-12-17T16:31:24-05:00, sealed 2026-12-18T23:16:53Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D_V2-0001104659-26-138490`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 4.12 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001104659-26-138490` by Feng Rui; cover page max 8.9% of class; strong intent: none; Item 5(c): no transactions.
Coverage **FIRE**; market value USD 708.2M from XBRL; parent CAT-SEC13D-0001104659-26-138490.
Twins (band+liq+mom+dd): UROY 2.29, EPRX 2.74, EGY 4.51, OEC 2.4, SERV 2.16, AKAN 1.235, ALMS 3.9, MDXG 2.92, DDD 1.32, ALVO 3.04, SGML 3.77, LZ 4.12, CDZI 2.95, GDRX 2.03, EH 2.6, FWDI 2.65, TARA 2.16, AIV 1.22, CSHR 3.3, STTK 4.25.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 SVM (SILVERCORP METALS INC) - accepted 2026-12-17T16:32:18-05:00, sealed 2026-12-18T23:16:53Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D_V2-0001104659-26-138496`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 6.94 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001104659-26-138496` by Feng Rui; cover page max 7.6% of class; strong intent: none; Item 5(c): no transactions.
Coverage **FIRE**; market value USD 1,511.1M from XBRL; parent CAT-SEC13D-0001104659-26-138496.
Twins (band+liq+mom+dd): RCUS 16.05, PPTA 16.05, UEC 5.7, PUMP 6.76, OCUL 5.96, VET 10.01, GNL 6.09, SHLS 6.94, XE 9.51, SRPT 13.795, PAGS 7.34, HOS 5.52, BTU 15.83, STNE 7.21.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 WATR (Air Water Ventures Ltd) - accepted 2026-12-17T18:42:23-05:00, sealed 2026-12-18T23:16:53Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D_V2-0000929638-26-004744`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 0.9231 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000929638-26-004744` by Tau Capital Holding Ltd; cover page max 35.7% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (MICROCAP); market value USD 30.6M from COVER_PAGE; parent CAT-SEC13D-0000929638-26-004744.
Twins (band+liq+mom+dd): DYAI 0.2649, CTW 0.8951, YJ 0.98, MNDR 0.7803, XTNT 0.193, VHUB 0.17, SEGG 0.5529, DOMH 0.8206, RFL 0.5301, HUHU 0.1468, LITS 0.7771, REBN 0.71, SVRE 0.8599, BRAG 0.4215, OWLS 0.5385, ALZN 0.8762, NYXH 0.7603, SAEN 0.3807, CDLX 0.9208, DAIC 0.3927.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 FUSE (Fusemachines Inc.) - accepted 2026-12-18T14:40:38-05:00, sealed 2026-12-18T23:16:53Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D_V2-0001213900-26-130845`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 0.1474 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001213900-26-130845` by Consilium Investment Management, LLC; cover page max 36.48% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); market value USD 4.8M from XBRL; parent CAT-SEC13D-0001213900-26-130845.
Twins (band+liq+mom+dd): PRPL 0.7709, LITS 0.7771, FMST 0.29, KTTA 0.37, MBIO 0.2354, LOBO 0.9998, LGCL 0.92, SPRU 0.91, BHST 0.91, XTNT 0.193, AXG 0.563, GROV 0.4386, BLNE 0.238, EVGN 0.2757, OGEN 0.82, DYAI 0.2649, VTGN 0.1521, ICU 0.5821, GVH 0.7366, PAVM 1.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 FBYD (Falcon's Beyond Global, Inc.) - accepted 2026-12-18T16:05:03-05:00, sealed 2026-12-18T23:16:53Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-503215`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 7.53 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-503215` by Infinite Acquisitions Partners LLC; cover page max 42.88% of class; strong intent: none; Item 5(c): 1 price(s).
Coverage **FIRE**; market value USD 51.9M from COVER_PAGE; parent CAT-SEC13D-0001193125-26-503215.
Twins (band+liq+mom+dd): REFI 8.77, AP 7.03, VMET 7.57, NCT 8.05, AUDC 9.8, FORR 9.62, OPRX 8.33, PPHC 10.89, AMWL 12.36, MAKO 7.51, ANTX 5.62, SKIN 14, RAIL 5.41, BWAY 10.71, TIL 5.78, CODA 8.76, HQI 17.08, SBC 6.46, INGN 6.11, EDN 15.36.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 AVRX (Avere Therapeutics, Inc.) - accepted 2026-12-18T16:15:03-05:00, sealed 2026-12-18T23:16:53Z, cutoff 2026-12-21T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-503277`, scan `SCAN-US-2026-12-18-G2_RET30`; signal close 28 on 2026-12-18; entry: the entry session's opening print (2026-12-21). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-503277` by Fairmount Funds Management LLC; cover page max 19.99% of class; strong intent: proxy, change of control; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (DILUTION_RECENT); market value USD 128.2M from XBRL; parent CAT-SEC13D-0001193125-26-503277.
Twins (band+liq+mom+dd): RGCO 23.1, CCEC 20.5, RPGL 40.74, TAYD 58.95, MAAS 20.23, PDEX 73.16, TISI 27.58, SMID 29.685, MGRT 159.89, KEN 66.1, PRPO 24.01, FRD 40.72, EML 34.45, SIF 21.67.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

