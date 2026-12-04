# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-04T00:49:01Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 56 (FIRE 22, ABSTAIN 34) over 21 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 35, SEALED 56, SKIP_NOT_OPERATING 13, SKIP_LATE 2, SKIP_NO_TICKER 9, SKIP_REPEAT_90D 6; coverage gaps 1.

| Class | Paired | Sessions | Mean net | Mean diff vs twins | t | p (one-sided) |
|---|---|---|---|---|---|---|
| FIRE | 2 | 2 | +4.60% | +12.12% | 1.87 | 0.1566 |
| ABSTAIN | 3 | 2 | -16.50% | -15.49% | -0.69 | 0.6931 |

Primaries (`research/CATALYST_REGISTER_v1/prereg_2.json`), looks at [60, 120, 240, 480, 960, 1920] FIRE pairs, t at least [3.75, 3.0, 3.0, 3.0, 3.0, 3.0]:
- MEAN (plan net minus twins' mean): **accumulating (no look reached)**
- WIN_RATE (plan beats twins' median): 2 of 2 (100.0%), t n/a: **accumulating (no look reached)**

## IDX_INDEX (descriptive)

Sets 14 over 1 sessions.

- RUNUP: paired 14, mean signed diff +1.16%, share with the flow 64%
- POST20: paired 14, mean signed diff -5.68%, share with the flow 21%

## DILUTION_8K (counted at each look; direction -1; `KOD-CATALYST-FAMILY-DILUTION_8K-v1`)

Sets 90 over 20 signal sessions; events seen: SEALED 90, SKIP_REPEAT_90D 77, SKIP_NO_TICKER 101, SKIP_NOT_IN_UNIVERSE 56, SKIP_NOT_OPERATING 1; coverage gaps 1.
- MEAN (signed edge over the twins) +10.08% over 6 pairs: **accumulating (no look reached)**
- WIN_RATE 4 of 6 (66.7%): **accumulating (no look reached)**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 357 over 19 signal sessions; events seen: SEALED 357, SKIP_NOT_IN_UNIVERSE 11, SKIP_NOT_PURCHASE 12713, SKIP_LATE 41, SKIP_NO_TICKER 9, SKIP_NOT_OPERATING 15, SKIP_REPEAT_90D 184; coverage gaps 1.
- MEAN (signed edge over the twins) -1.96% over 9 pairs: **accumulating (no look reached)**
- WIN_RATE 3 of 9 (33.3%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 357 over 19 signal sessions; events seen: SEALED 357; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 166, FIRE 191
- Descriptive H20_FIRE: -5.15% over 4 pairs
- Descriptive H20_ABSTAIN: +0.30% over 5 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 54 over 20 signal sessions; events seen: SEALED 54; coverage gaps 0.
Decision sample: FIRE sets, window H20, 1 distinct entry week(s).
- MEAN (signed edge over the twins) +22.47% over 1 pairs: **accumulating (no look reached)**
- WIN_RATE 1 of 1 (100.0%): **accumulating (no look reached)**
- Classes: ABSTAIN 28, FIRE 26
- Descriptive H20_ABSTAIN: -9.29% over 2 pairs
- Descriptive H60_FIRE: n/a over 0 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs
- Descriptive split POSITION=DURING: +22.47% over 1 pairs
- Descriptive split SHARES_SOURCE=XBRL: +22.47% over 1 pairs
- Descriptive split STRONG_INTENT=False: +22.47% over 1 pairs

## DOCUMENT_CLASS (pooled, pre-registered; `KOD-CATALYST-REGISTER-v1-PREREG-3-DOCUMENT-CLASS`)

Families SEC13D, DILUTION_8K, FORM4, parents only, one record per set; the paired excess signed by direction; window H20, FIRE sets.
- MEAN (signed edge over the twins) +3.95% over 17 pairs in 3 sessions: **accumulating (no look reached)**
- Win rate (descriptive, never a primary): 9 of 17 (52.9%)
- By family: SEC13D 2 (+12.12%), DILUTION_8K 6 (+10.08%), FORM4 9 (-1.96%)
- By price band: close_ge_20 12 (-0.57%), close_lt_20 5 (+14.79%), close_unknown 0 (n/a)

## Calibration

| Family | Statement | n | Realised | Mean prior | Twins | Brier | Brier at 0.5 |
|---|---|---|---|---|---|---|---|
| SEC13D | GAIN0_20 | 5 | 0.40 | 0.55 | 0.52 | 0.263 | 0.250 |
| SEC13D | BEATS_TWINS_20 | 5 | 0.60 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D | FADE10_20 | 5 | 0.40 | 0.50 | 0.28 | 0.250 | 0.250 |
| SEC13D | RUN30_20 | 5 | 0.00 | 0.50 | 0.04 | 0.250 | 0.250 |
| IDX_INDEX | WITH_FLOW_RUNUP | 14 | 0.64 | 0.50 | n/a | 0.250 | 0.250 |
| IDX_INDEX | REVERSAL_POST20 | 14 | 0.79 | 0.50 | n/a | 0.250 | 0.250 |
| DILUTION_8K | LOSES_TO_TWINS_20 | 6 | 0.67 | 0.55 | n/a | 0.236 | 0.250 |
| DILUTION_8K | GAIN0_20 | 6 | 0.17 | 0.50 | 0.37 | 0.250 | 0.250 |
| DILUTION_8K | FADE10_20 | 6 | 0.33 | 0.50 | 0.40 | 0.250 | 0.250 |
| DILUTION_8K | RUN30_20 | 6 | 0.00 | 0.50 | 0.10 | 0.250 | 0.250 |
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
| SEC13D_V2 | GAIN0_20 | 3 | 0.33 | 0.55 | 0.27 | 0.269 | 0.250 |
| SEC13D_V2 | BEATS_TWINS_20 | 3 | 0.67 | 0.50 | n/a | 0.250 | 0.250 |
| SEC13D_V2 | FADE10_20 | 3 | 0.67 | 0.50 | 0.59 | 0.250 | 0.250 |
| SEC13D_V2 | RUN30_20 | 3 | 0.00 | 0.50 | 0.06 | 0.250 | 0.250 |
| SEC13D_V2 | GAIN0_60 | 0 | | | | | |
| SEC13D_V2 | BEATS_TWINS_60 | 0 | | | | | |
| SEC13D_V2 | MECH_13DA_UP_60 | 0 | | | | | |

## DILUTION_RECENT tags on Speculation Register sets

526 tags: 131 true, 1 unknown.

## Latest sets

### DILUTION_8K ZETA - event `0001193125-26-485185`, accepted 2026-12-02T16:05:14-05:00, sealed 2026-12-02T23:06:34Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-DILUTION_8K-0001193125-26-485185`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 37.05 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20.
Direction -1; protocol `KOD-CATALYST-FAMILY-DILUTION_8K-v1`.
Coverage **FIRE**; pre-entry move +0.00%.
Twins (band+liq+mom+dd): MSI 560.12, TOST 35.08, RPM 106.58, GILD 174.21, RCL 330.65.
Cone: LOSES_TO_TWINS_20 p=0.55; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 VTVT (vTv Therapeutics Inc.) - filed 2026-12-02, sealed 2026-12-03T10:33:06Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4-0001193125-26-485487`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 23 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-485487` (1 filing(s)) by BAKER BROS. ADVISORS LP (director), 667, L.P. (director), Baker Brothers Life Sciences LP (director), BAKER FELIX (director), BAKER JULIAN (director), Baker Bros. Advisors (GP) LLC (director).
Coverage **FIRE**; purchases USD 293,440, owners 6, top executive no, lag 0 days.
Twins (band+liq+mom): BPRN 43.41, ISTR 26.78, CZFS 81.08, FSBW 41.31, COFS 34.06.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 ORBS (Eightco Holdings Inc.) - filed 2026-12-02, sealed 2026-12-03T10:33:06Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4-0001493152-26-054988`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 0.5738 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-054988` (1 filing(s)) by Lee Thomas Jong (director).
Coverage **FIRE**; purchases USD 101,357, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): IQ 0.483, QTEX 0.8213, RR 0.723, AKBA 0.4144, CHSN 0.039.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 CADL (Candel Therapeutics, Inc.) - filed 2026-12-02, sealed 2026-12-03T10:33:06Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4-0001494695-26-000022`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 2.63 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20.
Form 4 `0001494695-26-000022` (1 filing(s)) by Manning Paul B (director).
Coverage **FIRE**; purchases USD 300,000, owners 1, top executive no, lag 1 days.
Twins (band+liq+mom+dd): PCT 1.77, QSI 1.06, GEMI 1.5, RZLV 1.04, TMQ 1.66.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 UCB (UNITED COMMUNITY BANKS INC) - filed 2026-12-02, sealed 2026-12-03T10:33:06Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4-0002026030-26-000004`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 34.99 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20.
Form 4 `0002026030-26-000004` (1 filing(s)) by Davis Sally Pope (director).
Coverage **FIRE**; purchases USD 53,273, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): GVA 131.8, ASB 28.8, NFG 75.41, NIC 165.77, UBSI 45.76.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 GPRE (Green Plains Inc.) - filed 2026-12-02, sealed 2026-12-03T10:33:06Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4-0002066643-26-000004`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 11.77 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20.
Form 4 `0002066643-26-000004` (1 filing(s)) by Sweeney Patrick Francis (director).
Coverage **FIRE**; purchases USD 105,840, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): PAYS 12.06, GENI 5.71, VIR 10.19, LEGN 18.82, CC 11.79.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4_SHARP VTVT (vTv Therapeutics Inc.) - filed 2026-12-02, sealed 2026-12-03T10:34:27Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-485487`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 23 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-485487` by BAKER BROS. ADVISORS LP (director), 667, L.P. (director), Baker Brothers Life Sciences LP (director), BAKER FELIX (director), BAKER JULIAN (director), Baker Bros. Advisors (GP) LLC (director); purchases USD 293,440; top executive no; holding up +10.8%.
Coverage **ABSTAIN** (ROUTINE); dilution filings 0; routine owners 6 of 6; parent CAT-FORM4-0001193125-26-485487.
Twins (band+liq+mom): BPRN 43.41, ISTR 26.78, CZFS 81.08, FSBW 41.31, COFS 34.06, ELMD 25.19, TVC 23.75, PDLB 21.02, PKBK 30.65, AIRT 26.52, BSRR 40.2, HBB 30.47, NECB 28.23, ATMP 35.3113, FUNC 44.16, FNLC 35.12, FNWD 40.61, RBB 24.27, ISBA 36.66, BVFL 20.44.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP ORBS (Eightco Holdings Inc.) - filed 2026-12-02, sealed 2026-12-03T10:34:27Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-054988`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 0.5738 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-054988` by Lee Thomas Jong (director); purchases USD 101,357; top executive no; holding up n/a.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-054988.
Twins (band+liq+mom+dd): IQ 0.483, QTEX 0.8213, RR 0.723, AKBA 0.4144, CHSN 0.039, PSIG 0.2703, URG 0.5043, NAK 0.3217, SES 0.5245, SID 0.5726, SLNH 0.4314, ALLO 0.7532, ABR 0.9471, XRX 0.7286, ZYN 0.377.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP CADL (Candel Therapeutics, Inc.) - filed 2026-12-02, sealed 2026-12-03T10:34:27Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4_SHARP-0001494695-26-000022`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 2.63 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001494695-26-000022` by Manning Paul B (director); purchases USD 300,000; top executive no; holding up +4.5%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001494695-26-000022.
Twins (band+liq+mom+dd): PCT 1.77, QSI 1.06, GEMI 1.5, RZLV 1.04, TMQ 1.66, DDD 1.47, AIRJ 1.705, ALVO 3.8, AMPY 3.41, PARA 2.88, TOYO 3.5, NCPL 1.11, MEDS 1.24, DFDV 2.43, UWMC 1.22, PSFE 2.77, AIV 1.35, CYH 1.6, MITT 3.96, FWDI 3.67.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP UCB (UNITED COMMUNITY BANKS INC) - filed 2026-12-02, sealed 2026-12-03T10:34:27Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4_SHARP-0002026030-26-000004`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 34.99 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0002026030-26-000004` by Davis Sally Pope (director); purchases USD 53,273; top executive no; holding up +25.9%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0002026030-26-000004.
Twins (band+liq+mom+dd): GVA 131.8, ASB 28.8, NFG 75.41, NIC 165.77, UBSI 45.76, HIW 29.64, KRG 24.89, MFC 42.51, NGG 82.21, MWA 23.64, SAIC 150.01, SR 86.12, JXN 132.23, EVER 28.5, IVT 31.25, KRC 34.83, SSB 98.9, SSD 195.37, IBTA 58.93, MAIR 23.83.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP GPRE (Green Plains Inc.) - filed 2026-12-02, sealed 2026-12-03T10:34:27Z, cutoff 2026-12-03T14:15:00Z
Set `CAT-FORM4_SHARP-0002066643-26-000004`, scan `SCAN-US-2026-12-02-G2_RET30`; signal close 11.77 on 2026-12-02; entry: the entry session's opening print (2026-12-03). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0002066643-26-000004` by Sweeney Patrick Francis (director); purchases USD 105,840; top executive no; holding up +17.4%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0002066643-26-000004.
Twins (band+liq+mom+dd): PAYS 12.06, GENI 5.71, VIR 10.19, LEGN 18.82, CC 11.79, AUPH 15.04, PD 14.95, PWP 12.13, CPRI 17.8, DNOW 14.03, BRSL 8.46, SHLS 7.635, UPWK 8.11, ASAN 9.05, AMPX 7.5, FRSH 12.66, GO 10.93, BV 9.4, NWBI 14.17, VOD 14.09.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### SEC13D CCG (Cheche Group Inc.) - accepted 2026-12-03T09:15:01-05:00, sealed 2026-12-04T00:48:40Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-SEC13D-0001493152-26-055182`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 14.5 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Filing `0001493152-26-055182` by Xing Qiang; Item 4 intent words: none.
Coverage **ABSTAIN** (MV_UNKNOWN); pre-entry move -0.68%, market value n/a, dilution filings 0.
Twins (band+liq+mom+dd): GRNQ 9.85, ONMD 5.73, MTC 5.595, VHI 15.47, RACD 10.6.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D GRDX (GridAI Power Corp.) - accepted 2026-12-03T09:53:54-05:00, sealed 2026-12-04T00:48:40Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-SEC13D-0001104659-26-134151`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 3.53 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-134151` by D'Onofrio Nicholas Robert; Item 4 intent words: board, director.
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); pre-entry move -3.55%, market value USD 36.2M, dilution filings 2.
Twins (band+liq+mom+dd): VIVK 1.3, CD 4.5, TAOX 1.99, BRAI 1.39, KLC 1.04.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### SEC13D_V2 CCG (Cheche Group Inc.) - accepted 2026-12-03T09:15:01-05:00, sealed 2026-12-04T00:48:58Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-SEC13D_V2-0001493152-26-055182`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 14.5 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001493152-26-055182` by Xing Qiang; cover page max 12.7% of class; strong intent: none; Item 5(c): 1 price(s).
Coverage **FIRE**; market value USD 61.7M from COVER_PAGE; parent CAT-SEC13D-0001493152-26-055182.
Twins (band+liq+mom+dd): GRNQ 9.85, ONMD 5.73, MTC 5.595, VHI 15.47, RACD 10.6, MXC 9.1071, ELLO 19.2, PHOE 19.5, CUVL 5.02, AERT 6.4, DGZ 5.73, BHM 7.6, MFI 7.7, JG 6.58, UG 7.82.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 GRDX (GridAI Power Corp.) - accepted 2026-12-03T09:53:54-05:00, sealed 2026-12-04T00:48:58Z, cutoff 2026-12-04T14:15:00Z
Set `CAT-SEC13D_V2-0001104659-26-134151`, scan `SCAN-US-2026-12-03-G2_RET30`; signal close 3.53 on 2026-12-03; entry: the entry session's opening print (2026-12-04). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001104659-26-134151` by D'Onofrio Nicholas Robert; cover page max 7.79% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (DILUTION_RECENT, MICROCAP); market value USD 36.2M from XBRL; parent CAT-SEC13D-0001104659-26-134151.
Twins (band+liq+mom+dd): VIVK 1.3, CD 4.5, TAOX 1.99, BRAI 1.39, KLC 1.04, CNXU 1.66, AIXI 2.14, DKI 1.1, REA 4.49, DDL 1.63, SCYX 2.64, HYPD 2.12, BBOT 1.66, KGEI 4.46, ELVA 4.16, CLRO 3.88, LSAK 3.09, NNDM 1.18, UP 1.26, NTCL 1.9.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

