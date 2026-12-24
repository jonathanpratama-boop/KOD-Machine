# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-24T10:30:30Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 90 (FIRE 33, ABSTAIN 57) over 31 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 39, SEALED 90, SKIP_NOT_OPERATING 18, SKIP_LATE 7, SKIP_NO_TICKER 11, SKIP_REPEAT_90D 16; coverage gaps 2.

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

Sets 144 over 31 signal sessions; events seen: SEALED 144, SKIP_REPEAT_90D 124, SKIP_NO_TICKER 186, SKIP_NOT_IN_UNIVERSE 107, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +2.97% over 66 pairs: **accumulating (no look reached)**
- WIN_RATE 35 of 66 (53.0%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 397 over 25 signal sessions; events seen: SEALED 397, SKIP_NOT_IN_UNIVERSE 27, SKIP_NOT_PURCHASE 22581, SKIP_LATE 300, SKIP_NO_TICKER 22, SKIP_NOT_OPERATING 21, SKIP_REPEAT_90D 223; coverage gaps 1.
- MEAN (signed edge over the twins) +0.10% over 244 pairs: **accumulating (no look reached)**
- WIN_RATE 122 of 244 (50.0%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 390 over 24 signal sessions; events seen: SEALED 390; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 185, FIRE 205
- Descriptive H20_FIRE: +0.70% over 140 pairs
- Descriptive H20_ABSTAIN: +0.16% over 103 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 88 over 30 signal sessions; events seen: SEALED 88; coverage gaps 0.
Decision sample: FIRE sets, window H20, 4 distinct entry week(s).
- MEAN (signed edge over the twins) -16.54% over 18 pairs: **accumulating (no look reached)**
- WIN_RATE 9 of 18 (50.0%): **accumulating (no look reached)**
- Classes: ABSTAIN 47, FIRE 41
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
| FORM4_SHARP | MECH_SECOND_BUY_20 | 229 | 0.54 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_20 | 33 | 0.33 | 0.55 | 0.29 | 0.269 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 33 | 0.52 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 33 | 0.42 | 0.50 | 0.50 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 33 | 0.12 | 0.50 | 0.14 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

766 tags: 195 true, 3 unknown.

## Latest sets

### DILUTION_8K MTNB - event `0001493152-26-058007`, accepted 2026-12-23T08:00:39-05:00, sealed 2026-12-23T23:08:35Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-058007`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 0.8561 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move -30.96%.
Twins (band+liq+mom+dd): DXF 0.2499, VNTG 0.464, OXBR 0.6282, SDA 0.2798, VS 0.6951.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.43; RUN30_20 p=0.21.

### DILUTION_8K LONA - event `0001193125-26-507407`, accepted 2026-12-23T08:10:26-05:00, sealed 2026-12-23T23:08:35Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-507407`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 2.14 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move -15.42%.
Twins (band+liq+mom+dd): XTLB 1.43, INTS 2.655, XCH 4.55, NDRA 4.26, FRSX 4.87.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.43; RUN30_20 p=0.21.

### DILUTION_8K RIME - event `0001493152-26-058143`, accepted 2026-12-23T16:05:24-05:00, sealed 2026-12-23T23:08:35Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-058143`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 0.1098 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): AUST 0.5, GUTS 0.6807, BRAG 0.4846, UONEK 0.776, BRLS 0.67.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.43; RUN30_20 p=0.21.

### DILUTION_8K LHAI - event `0001213900-26-132470`, accepted 2026-12-23T16:10:52-05:00, sealed 2026-12-23T23:08:35Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-DILUTION_8K-0001213900-26-132470`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 0.6588 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): MYO 0.8351, GBR 0.5087, TC 0.6721, ELBM 0.3588, TMDE 0.4662.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.43; RUN30_20 p=0.21.

### DILUTION_8K RACC - event `0001193125-26-508575`, accepted 2026-12-23T16:13:42-05:00, sealed 2026-12-23T23:08:35Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-508575`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 10.6 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): MBRX 5.99, ATGL 7.36, RYM 10.15, EUDA 5.37, SOGP 7.64.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.43; RUN30_20 p=0.21.

### DILUTION_8K CNSP - event `0001683168-26-009769`, accepted 2026-12-23T16:15:32-05:00, sealed 2026-12-23T23:08:35Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-DILUTION_8K-0001683168-26-009769`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 4.25 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): ABLV 2.99, NPT 2.01, NVX 1.99, CNVS 1.9, PETZ 1.13.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.43; RUN30_20 p=0.21.

### DILUTION_8K CLDI - event `0001193125-26-508758`, accepted 2026-12-23T17:00:17-05:00, sealed 2026-12-23T23:08:35Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-508758`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 1.03 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): JF 1.06, MOGU 2.14, ATTT 3.44, ANNA 2.68, PLYX 2.51.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.43; RUN30_20 p=0.21.

### DILUTION_8K AMPG - event `0001493152-26-058202`, accepted 2026-12-23T17:00:25-05:00, sealed 2026-12-23T23:08:35Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-DILUTION_8K-0001493152-26-058202`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 1.84 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): USIO 1.91, ZONE 3.43, PEW 1.31, ELVA 3.46, NEWP 4.27.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.33; FADE10_20 p=0.43; RUN30_20 p=0.21.

### FORM4 APEI (AMERICAN PUBLIC EDUCATION INC) - filed 2026-12-23, sealed 2026-12-24T10:30:23Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4-0000921895-26-003389`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 46.79 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Form 4 `0000921895-26-003389` (1 filing(s)) by 325 CAPITAL LLC (officer), 325 Capital Master Fund LP (officer), 325 Capital GP, LLC (officer), FRIEDBERG DANIEL M. (officer), Shrivastava Anil K (officer), Braner Michael David (director).
Coverage **FIRE**; purchases USD 6,477,384, owners 6, top executive no, lag 33 days.
Twins (band+liq+mom+dd): WOR 67.01, GBC 36.98, VTMX 36.23, AAUC 21.43, TCMD 29.44.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 PRLD (Prelude Therapeutics Inc) - filed 2026-12-23, sealed 2026-12-24T10:30:23Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4-0000947871-26-001130`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 4.28 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Form 4 `0000947871-26-001130` (2 filing(s)) by ORBIMED ADVISORS LLC (director), OrbiMed Capital GP VI LLC (director), ORBIMED CAPITAL LLC (director), OrbiMed Genesis GP LLC (director), Bonita David P (director).
Coverage **FIRE**; purchases USD 16,000,000, owners 5, top executive no, lag 2 days.
Twins (band+liq+mom+dd): MIND 3.97, INVE 2.16, CCLD 2.22, HOVR 1.34, NEPH 3.22.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 ESOA (Energy Services of America CORP) - filed 2026-12-23, sealed 2026-12-24T10:30:23Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4-0001104659-26-140490`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 9.01 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Form 4 `0001104659-26-140490` (2 filing(s)) by REYNOLDS MARSHALL T (director), REYNOLDS DOUGLAS V (President).
Coverage **FIRE**; purchases USD 966,001, owners 2, top executive yes, lag 2 days.
Twins (band+liq+mom+dd): SOPH 6.71, VINP 8.86, MRBK 14.7, GWRS 6.51, BOC 13.12.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 RAVE (RAVE RESTAURANT GROUP, INC.) - filed 2026-12-23, sealed 2026-12-24T10:30:23Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4-0001140361-26-049487`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 2.27 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Form 4 `0001140361-26-049487` (1 filing(s)) by Rooney Jay (Interim President and CFO).
Coverage **FIRE**; purchases USD 112,400, owners 1, top executive yes, lag 0 days.
Twins (band+liq+mom+dd): LOAN 3.57, XBIT 2.1, FENG 1.33, FLX 1.59, CCEL 5.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 GLSI (Greenwich LifeSciences, Inc.) - filed 2026-12-23, sealed 2026-12-24T10:30:23Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4-0001493152-26-057972`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 15.86 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-057972` (1 filing(s)) by Hallock Kenneth (CEO and CFO).
Coverage **FIRE**; purchases USD 999,995, owners 1, top executive yes, lag 2 days.
Twins (band+liq+mom+dd): TOP 8.67, BETR 10.65, KELYA 11.46, STDN 7.81, TTAM 9.96.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 RCT (RedCloud Holdings plc) - filed 2026-12-23, sealed 2026-12-24T10:30:23Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4-0001493152-26-058093`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 1.08 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-058093` (1 filing(s)) by Senn Nikolaus Beat (director).
Coverage **FIRE**; purchases USD 398,234, owners 1, top executive no, lag 13 days.
Twins (band+liq+mom+dd): LABT 3.15, ROLR 1.85, YJ 1.015, CUVL 3.94, FTFT 2.94.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

### FORM4 GLNG (GOLAR LNG LTD) - filed 2026-12-23, sealed 2026-12-24T10:30:23Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4-0001709630-26-000007`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 44.05 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20.
Form 4 `0001709630-26-000007` (2 filing(s)) by Troim Tor Olav (director), Staubo Karl Fredrik (Chief Executive Officer).
Coverage **FIRE**; purchases USD 5,197,000, owners 2, top executive yes, lag 1 days.
Twins (band+liq+mom+dd): AUGO 67.03, AMR 152.98, VERA 30.46, SDRL 45.35, HXL 81.71.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05.

