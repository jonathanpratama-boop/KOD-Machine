# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-30T23:34:30Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 99 (FIRE 38, ABSTAIN 61) over 34 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 40, SEALED 99, SKIP_NOT_OPERATING 19, SKIP_LATE 7, SKIP_NO_TICKER 11, SKIP_REPEAT_90D 18; coverage gaps 2.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 20 | 15 | -2.84% | +2.37% | 0.10 | 0.4607 |
| ABSTAIN | 24 | 14 | -12.83% | -1.53% | -0.56 | 0.7070 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 10 of 20 (50.0%), t 0.47: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 154 over 33 signal sessions; events seen: SEALED 154, SKIP_REPEAT_90D 130, SKIP_NO_TICKER 199, SKIP_NOT_IN_UNIVERSE 113, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +0.92% over 75 pairs: **not eligible at the n>=60 look; continues**
- WIN_RATE 36 of 75 (48.0%): **not eligible at the n>=60 look; continues**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 401 over 26 signal sessions; events seen: SEALED 401, SKIP_NOT_IN_UNIVERSE 27, SKIP_NOT_PURCHASE 22977, SKIP_LATE 300, SKIP_NO_TICKER 23, SKIP_NOT_OPERATING 23, SKIP_REPEAT_90D 227; coverage gaps 1.
- MEAN (signed edge over the twins) -0.16% over 304 pairs: **FAIL (futility) at the n>=240 look**
- WIN_RATE 152 of 304 (50.0%): **FAIL (futility) at the n>=240 look**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 401 over 26 signal sessions; events seen: SEALED 401; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 192, FIRE 209
- Descriptive H20_FIRE: -0.05% over 167 pairs
- Descriptive H20_ABSTAIN: +0.40% over 137 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 97 over 33 signal sessions; events seen: SEALED 97; coverage gaps 0.
Decision sample: FIRE sets, window H20, 5 distinct entry week(s).
- MEAN (signed edge over the twins) -14.09% over 21 pairs: **accumulating (no look reached)**
- WIN_RATE 10 of 21 (47.6%): **accumulating (no look reached)**
- Classes: ABSTAIN 49, FIRE 48
- Descriptive H20_ABSTAIN: -4.19% over 21 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=AFTER: -4.96% over 13 pairs
- Descriptive split POSITION=DURING: -28.91% over 8 pairs
- Descriptive split SHARES_SOURCE=COVER_PAGE: -160.52% over 2 pairs
- Descriptive split SHARES_SOURCE=XBRL: +1.33% over 19 pairs
- Descriptive split STRONG_INTENT=False: -15.22% over 20 pairs
- Descriptive split STRONG_INTENT=True: +8.68% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +0.17% over 399 pairs in 18 sessions: **not eligible at the n>=240 look; continues**
- Win rate (descriptive, never a primary): 198 of 399 (49.6%)
- By family: SEC13D 20 (+2.37%), DILUTION_8K 75 (+0.92%), FORM4 304 (-0.16%)
- By price band: close_ge_20 145 (-1.49%), close_lt_20 254 (+1.12%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 44 | 0.36 | 0.55 | 0.35 | 0.266 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 44 | 0.52 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 44 | 0.41 | 0.50 | 0.43 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 44 | 0.11 | 0.50 | 0.14 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 75 | 0.48 | 0.55 | n/a | 0.254 | 0.250 |
| DILUTION_8K | GAIN0_20 | 76 | 0.38 | 0.50 | 0.34 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 76 | 0.39 | 0.50 | 0.44 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 76 | 0.25 | 0.50 | 0.15 | 0.250 | 0.250 |
| FORM4 | BEATS_TWINS_20 | 304 | 0.50 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4 | GAIN0_20 | 304 | 0.36 | 0.50 | 0.37 | 0.250 | 0.250 |
| FORM4 | FADE10_20 | 304 | 0.29 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4 | RUN30_20 | 304 | 0.08 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | BEATS_TWINS_60 | 0 | | | | | |
| FORM4_SHARP | GAIN0_60 | 0 | | | | | |
| FORM4_SHARP | BEATS_TWINS_20 | 304 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| FORM4_SHARP | GAIN0_20 | 304 | 0.36 | 0.50 | 0.37 | 0.250 | 0.250 |
| FORM4_SHARP | FADE10_20 | 304 | 0.29 | 0.50 | 0.34 | 0.250 | 0.250 |
| FORM4_SHARP | RUN30_20 | 304 | 0.08 | 0.50 | 0.10 | 0.250 | 0.250 |
| FORM4_SHARP | MECH_SECOND_BUY_20 | 249 | 0.51 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 42 | 0.36 | 0.55 | 0.35 | 0.267 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 42 | 0.48 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 42 | 0.43 | 0.50 | 0.44 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 42 | 0.12 | 0.50 | 0.15 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 2 | 0.00 | 0.50 | n/a | 0.250 | 0.250 |

## DILUTION_RECENT tags on Speculation Register sets

833 tags: 216 true, 3 unknown.

## Latest sets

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

### SEC13D_V2 MFA (MFA FINANCIAL, INC.) - accepted 2026-12-29T12:49:27-05:00, sealed 2026-12-29T23:10:46Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-SEC13D_V2-0000904853-26-000009`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 6.65 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000904853-26-000009` by Amster Howard; cover page max 6.2% of class; strong intent: none; Item 5(c): 50 price(s).
Coverage **FIRE**; market value USD 672.0M from XBRL; parent CAT-SEC13D-0000904853-26-000009.
Twins (band+liq+mom+dd): ORC 5.29, DX 10.08, CALY 17.17, LBTYK 12.03, GTN 8.43, PMT 7.9, DEI 9.9, QFIN 6.63, EQPT 18.205, LBTYA 12.14, NUVB 5.16, VOD 16.11, HTGC 16.13, CHA 13.98, AMPL 19.23, GRND 17.28, NEO 18.38, DOLE 14.24, LILAK 10.42, SGHC 11.72.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 JOUT (JOHNSON OUTDOORS INC) - accepted 2026-12-29T16:08:25-05:00, sealed 2026-12-29T23:10:46Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-SEC13D_V2-0000807249-26-000111`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 26.03 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000807249-26-000111` by GAMCO INVESTORS, INC. ET AL; cover page max 4.5% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 242.8M from COVER_PAGE; parent CAT-SEC13D-0000807249-26-000111.
Twins (band+liq+mom+dd): IMOS 36.63, FLXS 55.27, KRUS 20.01, LGIH 32.99, FNGD 26.63, SGP 26.26, WRLD 112.62, ROOT 37.38, CMPR 50.4, TBN 21.26, ADV 20.94, BXC 51.04, CTRN 36, RAPP 22.24, HVT 21.81, SPRB 34.77, OPY 79.44, INVX 21.85, HOV 49.86.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 UTI (UNIVERSAL TECHNICAL INSTITUTE INC) - accepted 2026-12-29T16:22:01-05:00, sealed 2026-12-29T23:10:46Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-513488`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 28.79 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-513488` by Coliseum Capital Management, LLC; cover page max 6.42% of class; strong intent: none; Item 5(c): 24 price(s).
Coverage **FIRE**; market value USD 1,586.3M from XBRL; parent CAT-SEC13D-0001193125-26-513488.
Twins (band+liq+mom+dd): BEAM 27.03, PRG 46.87, PLUS 107.89, LINC 27.95, BCO 133.67, MYRG 322.74, BATRK 59.68, NHI 64.63, TRMD 40.68, PAGP 26.33, SOBO 37.08, BBNX 25.98, CURB 29.53, TRUP 39.44, COAG 48.7, NP 29.25, TRS 38.31, SGRY 27.69, CARG 32.86, MANE 148.84.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 NAGE (Niagen Bioscience, Inc.) - accepted 2026-12-29T17:00:03-05:00, sealed 2026-12-29T23:10:46Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-SEC13D_V2-0001012975-26-001233`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 1.84 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001012975-26-001233` by Fried Robert N; cover page max 6.1% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 145.7M from XBRL; parent CAT-SEC13D-0001012975-26-001233.
Twins (band+liq+mom+dd): TAOX 1.64, INDP 2.99, TII 1.48, TDUP 1.53, TGEN 1.77, NKLR 1.93, PSNY 2, IFRX 1.15, NTWK 4.06, CIA 3.03, HRZN 3.19, NTHI 3.12, ALGS 1.85, BWEN 2.2, SLI 1.04, LUCK 3.69, NRXS 4.8, SPAI 2.46, RGC 4.59, JRVR 2.78.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### DILUTION_8K AIM - event `0001493152-26-058554`, accepted 2026-12-29T09:28:22-05:00, sealed 2026-12-29T23:11:10Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-058554`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 0.153 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +2.00%.
Twins (band+liq+mom+dd): IBG 0.81, GXAI 0.371, LZMH 0.856, CRGO 0.681, RCON 0.9601.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.36; FADE10_20 p=0.41; RUN30_20 p=0.24.

### DILUTION_8K ONFO - event `0001213900-26-133397`, accepted 2026-12-29T11:00:16-05:00, sealed 2026-12-29T23:11:10Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-DILUTION_8K-0001213900-26-133397`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 0.3632 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move -11.41%.
Twins (band+liq+mom+dd): CDTG 0.7503, MYSE 0.6104, YJ 1, EPSM 0.6253, MNOV 0.4027.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.36; FADE10_20 p=0.41; RUN30_20 p=0.24.

### DILUTION_8K AMBX - event `0001193125-26-513492`, accepted 2026-12-29T16:23:53-05:00, sealed 2026-12-29T23:11:10Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-513492`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 15.5 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): FJDI 10, PBHC 17.855, CLYD 7.59, RACD 11.02, BDCI 10.27.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.36; FADE10_20 p=0.41; RUN30_20 p=0.24.

### DILUTION_8K GNSS - event `0001193125-26-513650`, accepted 2026-12-29T17:07:58-05:00, sealed 2026-12-29T23:11:10Z, cutoff 2026-12-30T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-513650`, scan `SCAN-US-2026-12-29-G2_RET30`; signal close 1.16 on 2026-12-29; entry: the entry session's opening print (2026-12-30). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): VSA 1.36, BJDX 1.41, MDBH 1.07, AEI 1.3117, ALP 1.8.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.36; FADE10_20 p=0.41; RUN30_20 p=0.24.

### SEC13D APO (Apollo Global Management, Inc.) - accepted 2026-12-30T16:47:58-05:00, sealed 2026-12-30T23:34:07Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D-0000950142-26-003394`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 114.14 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Filing `0000950142-26-003394` by Stockholders Agreement ProxyCo LLC; Item 4 intent words: board, acquisition, proxy, nominate, director.
Coverage **FIRE**; pre-entry move +0.00%, market value USD 67,392.0M, dilution filings 0.
Twins (band+liq+mom+dd): AMP 473.82, VRTX 513.85, SUNB 80.72, MKC 46.67, HST 24.17.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.41; RUN30_20 p=0.11.

### SEC13D PSQL (Pasqal Holding SA) - accepted 2026-12-30T16:53:16-05:00, sealed 2026-12-30T23:34:07Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D-0001193125-26-515404`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 5.22 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20.
Filing `0001193125-26-515404` by Plancton; Item 4 intent words: board, director.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move +0.00%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): ALOY 5.11, MUX 9.92, ADIG 10.14, FRNM 10.87, NAVI 6.08.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.41; RUN30_20 p=0.11.

### SEC13D_V2 APO (Apollo Global Management, Inc.) - accepted 2026-12-30T16:47:58-05:00, sealed 2026-12-30T23:34:27Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D_V2-0000950142-26-003394`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 114.14 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0000950142-26-003394` by Stockholders Agreement ProxyCo LLC; cover page max 13.35% of class; strong intent: nominate, proxy; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 67,392.0M from XBRL; parent CAT-SEC13D-0000950142-26-003394.
Twins (band+liq+mom+dd): AMP 473.82, VRTX 513.85, SUNB 80.72, MKC 46.67, HST 24.17, CVCO 643.23, ATO 164.58, TRV 385.44, MKL 1882.14, SNA 348.15, DXCM 82.01, COO 58.32, SONY 26.39, XEL 78.84, OGE 49.85, LNT 70.23, EPAM 159.65, XMTR 115.06, J 143.87, KHC 23.98.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.43; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 PSQL (Pasqal Holding SA) - accepted 2026-12-30T16:53:16-05:00, sealed 2026-12-30T23:34:27Z, cutoff 2026-12-31T14:15:00Z
Set `CAT-SEC13D_V2-0001193125-26-515404`, scan `SCAN-US-2026-12-30-G2_RET30`; signal close 5.22 on 2026-12-30; entry: the entry session's opening print (2026-12-31). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001193125-26-515404` by Plancton; cover page max 10.5% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 1,105.2M from COVER_PAGE; parent CAT-SEC13D-0001193125-26-515404.
Twins (band+liq+mom+dd): ALOY 5.11, MUX 9.92, ADIG 10.14, FRNM 10.87, NAVI 6.08, TSSI 5.44, MNTN 5.84, HMH 13.23, CDNL 5.9, CMCL 17.56, LPTH 6.78, BVS 10.62, PBYI 7.55, FUBO 5.67, APPS 7.73, ABX 6.25, SUPV 5.41.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.43; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

