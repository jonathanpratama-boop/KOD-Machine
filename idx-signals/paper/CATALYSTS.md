# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-01T10:29:07Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 52 (FIRE 22, ABSTAIN 30) over 19 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 29, SEALED 52, SKIP_NOT_OPERATING 11, SKIP_LATE 2, SKIP_NO_TICKER 6, SKIP_REPEAT_90D 6; coverage gaps 1.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 1 | 1 | -1.57% | +5.62% | n/a | n/a |
| ABSTAIN | 3 | 2 | -16.50% | -15.49% | -0.69 | 0.6931 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 1 of 1 (100.0%), t n/a: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 84 over 18 signal sessions; events seen: SEALED 84, SKIP_REPEAT_90D 75, SKIP_NO_TICKER 92, SKIP_NOT_IN_UNIVERSE 53, SKIP_NOT_OPERATING 1; coverage gaps 1.
- MEAN (signed edge over the twins) +10.90% over 4 pairs: **accumulating (no look reached)**
- WIN_RATE 3 of 4 (75.0%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 319 over 16 signal sessions; events seen: SEALED 319, SKIP_NOT_IN_UNIVERSE 11, SKIP_NOT_PURCHASE 10905, SKIP_LATE 41, SKIP_NO_TICKER 5, SKIP_NOT_OPERATING 13, SKIP_REPEAT_90D 150; coverage gaps 1.
- MEAN (signed edge over the twins) -1.96% over 9 pairs: **accumulating (no look reached)**
- WIN_RATE 3 of 9 (33.3%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 319 over 16 signal sessions; events seen: SEALED 319; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 146, FIRE 173
- Descriptive H20_FIRE: -5.15% over 4 pairs
- Descriptive H20_ABSTAIN: +0.30% over 5 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 50 over 18 signal sessions; events seen: SEALED 50; coverage gaps 0.
Decision sample: FIRE sets, window H20, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 26, FIRE 24
- Descriptive H20_ABSTAIN: -9.29% over 2 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +2.26% over 14 pairs in 2 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 7 of 14 (50.0%)
- By family: SEC13D 1 (+5.62%), DILUTION_8K 4 (+10.90%), FORM4 9 (-1.96%)
- By price band: close_ge_20 11 (-0.73%), close_lt_20 3 (+13.23%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 4 | 0.25 | 0.55 | 0.55 | 0.278 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 4 | 0.50 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 4 | 0.50 | 0.50 | 0.25 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 4 | 0.00 | 0.50 | 0.05 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 4 | 0.75 | 0.55 | n/a | 0.227 | 0.250 |
| DILUTION_8K | GAIN0_20 | 4 | 0.00 | 0.50 | 0.35 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 4 | 0.50 | 0.50 | 0.50 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 4 | 0.00 | 0.50 | 0.05 | 0.250 | 0.250 |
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
| SEC13D_V2 | GAIN0_20 | 2 | 0.00 | 0.55 | 0.26 | 0.303 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 2 | 0.50 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 2 | 1.00 | 0.50 | 0.60 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 2 | 0.00 | 0.50 | 0.09 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

459 tags: 110 true, 1 unknown.

## Latest sets

### FORM4_SHARP IESC (IES Holdings, Inc.) - filed 2026-11-27, sealed 2026-11-30T10:32:16Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4_SHARP-0001048268-26-000191`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 178.64 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001048268-26-000191` by Gendell David B. (director); purchases USD 653,000; top executive no; holding up +33.3%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001048268-26-000191.
Twins (band+liq+mom+dd): MSTR 81.62, GRAL 106.54, RDDT 93.83, NTNX 46.5, TWST 109.88, LRCX 192.69, LITE 514.63, P 101.46, KLAC 140.86, TEAM 145.95, PRIM 58.02, KRMN 30.91, HOOD 67.92, AMAT 322.04, AXON 363.48, MTSI 209.55, GLW 105.08, DOCN 73.48, ORCL 107.13, MP 35.81.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP WRD (WeRide Inc.) - filed 2026-11-27, sealed 2026-11-30T10:32:16Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-132349`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 3.16 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-132349` by Han Tony Xu (Chairman and CEO); purchases USD 593,912; top executive yes; holding up +121.2%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001104659-26-132349.
Twins (band+liq+mom+dd): RILY 2.96, SPCE 1.14, DDD 1.5, IAUX 1.17, CRBP 3, NB 2.39, AIOT 1.99, MNTN 4.99, HSLV 3.51, LZ 4.8, RLMD 2.83, GSM 2.47, TOYO 3.62, DUOT 2.775, TLRY 1.9, SLDP 1.43, USDE 4, FWDI 3.56, LTRX 3.65, TBLA 2.01.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP GLBS (GLOBUS MARITIME LTD) - filed 2026-11-27, sealed 2026-11-30T10:32:16Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-132362`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 2.66 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-132362` by Feidakis Georgios (director); purchases USD 220,500; top executive no; holding up +1.4%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001104659-26-132362.
Twins (band+liq+mom+dd): CEPL 2.59, MGNX 2.35, ARMP 3.06, COYA 3.61, IKT 1.65, LODE 1.42, LUCK 3.92, ELTX 1.6, ATLX 1.59, IXHL 2.55, SEV 1.53, NTHI 3.03, GANX 1.035, RGP 2.76, XNET 3.24, CSHR 4.1, EQ 1.27, EDSA 2.34, CVM 1.38, WRAP 1.14.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP BETA (BETA Technologies, Inc.) - filed 2026-11-27, sealed 2026-11-30T10:32:16Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-480448`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 17.16 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-480448` by Stone Michael Robert (director); purchases USD 1,601,932; top executive no; holding up +5.6%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-480448.
Twins (band+liq+mom+dd): NNE 9.54, WOLF 18.63, CMPS 9.57, GRPN 10.88, INIO 13.02, SMMT 10.63, BKV 17.54, VOYG 19.42, XE 8.31, BFLY 5.79, RSI 11.72, SNDX 10.03, SSL 12, EROC 5.37, MUX 9.93, UMAC 9.57, ALM 7.34, WYFI 6.58, SRPT 14.91, UUUU 5.71.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP QTRX (Quanterix Corp) - filed 2026-11-27, sealed 2026-11-30T10:32:16Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4_SHARP-0001207928-26-000012`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 1.875 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001207928-26-000012` by DONNELLY WILLIAM P (director); purchases USD 542,500; top executive no; holding up +251.5%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001207928-26-000012.
Twins (band+liq+mom+dd): NUCL 2.65, RCT 1.49, CNTN 1.29, LICN 1.01, KGEI 4.33, ELVA 3.8, VENU 1.08, NMAD 2.88, OWLT 3.11, SION 3.185, OSTX 1.06, TTGT 2.1, MOB 1.41, VATE 3.78, TLSI 2.28, CABO 2.07, NKLR 1.98, KULR 1.41, ARAI 1.72, PRQR 1.23.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP THFF (FIRST FINANCIAL CORP /IN/) - filed 2026-11-27, sealed 2026-11-30T10:32:16Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4_SHARP-0001300058-26-000002`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 74.13 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001300058-26-000002` by Brighton William Curtis (director); purchases USD 73,239; top executive no; holding up +4.2%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 2; routine owners 0 of 1; parent CAT-FORM4-0001300058-26-000002.
Twins (band+liq+mom+dd): QCRH 98.68, SRCE 87.01, KFRC 56.01, STAA 24.68, WABC 58.5, VEON 82.42, ALX 242.95, PLBC 61.97, VTOL 39.73, CCNE 33.92, WCCB 61.46, AMAL 48.52, OBK 51.93, VTMX 35.29, NBBK 21.55, IBCP 35.45, SMBC 67.91, CSR 56.78, MCBS 35.18, CBU 63.18.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP CCG (Cheche Group Inc.) - filed 2026-11-27, sealed 2026-11-30T10:32:16Z, cutoff 2026-11-30T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-054493`, scan `SCAN-US-2026-11-27-G2_RET30`; signal close 11.2 on 2026-11-27; entry: the entry session's opening print (2026-11-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-054493` by Zhang Lei (Chief Executive Officer); purchases USD 1,243,200; top executive yes; holding up n/a.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-054493.
Twins (band+liq+mom+dd): COE 11.5, ATRA 8.52, MDRR 10.48, MFI 8.575, ASPS 5.58, ONMD 5.72, AEMD 5.72, VHI 15.55, BNR 14.2, AERT 6.19, XLO 8, NSYS 10.99, TVGN 6.74, UG 7.18, MTC 5.35, PHOE 19.5.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### SEC13D AIRS (Airsculpt Technologies, Inc.) - accepted 2026-11-30T16:03:20-05:00, sealed 2026-11-30T23:04:43Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-SEC13D-0000921895-26-003263`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.9187 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Filing `0000921895-26-003263` by Rollins Aaron; Item 4 intent words: board, acquisition, sale of the, director.
Coverage **FIRE**; pre-entry move +0.00%, market value USD 67.9M, dilution filings 0.
Twins (band+liq+mom+dd): BDMD 0.1074, SURG 0.1048, RYDE 0.27, MIST 0.3998, ELPW 0.673.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D AVZO (Avenzo Therapeutics, Inc.) - accepted 2026-11-30T16:13:13-05:00, sealed 2026-11-30T23:04:43Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-SEC13D-0001072613-26-000934`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 5.3 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Filing `0001072613-26-000934` by SR ONE CAPITAL MANAGEMENT, LLC; Item 4 intent words: board, merger, acquisition, director.
Coverage **ABSTAIN** (MICROCAP); pre-entry move +0.00%, market value USD 28.5M, dilution filings 0.
Twins (band+liq+mom+dd): PED 9.38, NREF 11.95, NOA 9, NSLR 5.26, SPCB 6.85.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D ALDX (Aldeyra Therapeutics, Inc.) - accepted 2026-11-30T17:48:56-05:00, sealed 2026-11-30T23:04:43Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-SEC13D-0001193125-26-482346`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.9594 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-482346` by Brady Todd C; Item 4 intent words: board, merger, acquisition, director.
Coverage **FIRE**; pre-entry move +0.00%, market value USD 57.9M, dilution filings 0.
Twins (band+liq+mom+dd): LABT 0.2459, RPID 0.745, LUCD 0.4298, IBIO 0.8718, PZG 0.96.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D CMCT (Creative Media & Community Trust Corp) - accepted 2026-11-30T17:58:36-05:00, sealed 2026-11-30T23:04:43Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-SEC13D-0000921895-26-003268`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 5.82 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Filing `0000921895-26-003268` by McDonald Robert W. IV; Item 4 intent words: board, sale of the, director.
Coverage **ABSTAIN** (MICROCAP); pre-entry move +0.00%, market value USD 19.0M, dilution filings 0.
Twins (band+liq+mom+dd): PNAQ 9.9, LSE 5.206, FMAC 10.16, SCAT 9.96, LBTYB 12.85.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D_V2 AIRS (Airsculpt Technologies, Inc.) - accepted 2026-11-30T16:03:20-05:00, sealed 2026-11-30T23:05:15Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-SEC13D_V2-0000921895-26-003263`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.9187 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000921895-26-003263` by Rollins Aaron; cover page max 19.9% of class; strong intent: sale of the; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 67.9M from XBRL; parent CAT-SEC13D-0000921895-26-003263.
Twins (band+liq+mom+dd): BDMD 0.1074, SURG 0.1048, RYDE 0.27, MIST 0.3998, ELPW 0.673, LASE 0.5633, EU 0.5527, YMAT 0.7003, WWR 0.3569, CGC 0.462, CRMN 0.7662, WETO 0.6101, CRBU 0.355, LX 0.512, BSEM 0.569, CHRS 0.457, THRY 0.8344, RC 0.5401, CENN 0.1011, XTIA 0.7501.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 AVZO (Avenzo Therapeutics, Inc.) - accepted 2026-11-30T16:13:13-05:00, sealed 2026-11-30T23:05:15Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-SEC13D_V2-0001072613-26-000934`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 5.3 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001072613-26-000934` by SR ONE CAPITAL MANAGEMENT, LLC; cover page max 9.7% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (MICROCAP); market value USD 28.5M from XBRL; parent CAT-SEC13D-0001072613-26-000934.
Twins (band+liq+mom+dd): PED 9.38, NREF 11.95, NOA 9, NSLR 5.26, SPCB 6.85, ACFN 14.66, ACR 8.3, MAAS 10.13, OCC 8.64, RVII 12.94, OESX 10.79, SAR 11.05, DMRC 6.02, BALY 9.12, PXS 5.03, BDSX 8.57, KZIA 5.32, TRAK 5.87, BWAY 9.62, FC 13.33.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 ALDX (Aldeyra Therapeutics, Inc.) - accepted 2026-11-30T17:48:56-05:00, sealed 2026-11-30T23:05:15Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-482346`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.9594 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-482346` by Brady Todd C; cover page max 8.5% of class; strong intent: none; Item 5(c): 1 price(s).
Coverage **FIRE**; market value USD 57.9M from XBRL; parent CAT-SEC13D-0001193125-26-482346.
Twins (band+liq+mom+dd): LABT 0.2459, RPID 0.745, LUCD 0.4298, IBIO 0.8718, PZG 0.96, RANI 0.613, NMRA 0.3786, NPWR 0.85, BMEA 0.6575, STXS 0.9589, TNYA 0.4039, ORGO 0.8048, NSPR 0.5101.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 CMCT (Creative Media & Community Trust Corp) - accepted 2026-11-30T17:58:36-05:00, sealed 2026-11-30T23:05:15Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-SEC13D_V2-0000921895-26-003268`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 5.82 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000921895-26-003268` by McDonald Robert W. IV; cover page max 5.1% of class; strong intent: sale of the; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (MICROCAP); market value USD 19.0M from XBRL; parent CAT-SEC13D-0000921895-26-003268.
Twins (band+liq+mom+dd): PNAQ 9.9, LSE 5.206, FMAC 10.16, SCAT 9.96, LBTYB 12.85, KFFB 5.61, COCH 7.09, CLST 17.6, XSLL 10.06, ALPX 10, KPET 10.09, JXG 13.35, QSEA 10.8, ICCC 11.94, XCH 7.3, WSBK 13.78, TLNC 10.3071, FUSB 16.59, TCBS 18.16, NSYS 11.95.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

