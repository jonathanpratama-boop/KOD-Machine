# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-01T10:34:48Z). Nothing here is a result until a look is reached.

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

Sets 337 over 17 signal sessions; events seen: SEALED 337, SKIP_NOT_IN_UNIVERSE 11, SKIP_NOT_PURCHASE 11420, SKIP_LATE 41, SKIP_NO_TICKER 5, SKIP_NOT_OPERATING 14, SKIP_REPEAT_90D 162; coverage gaps 1.
- MEAN (signed edge over the twins) -1.96% over 9 pairs: **accumulating (no look reached)**
- WIN_RATE 3 of 9 (33.3%): **accumulating (no look reached)**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 337 over 17 signal sessions; events seen: SEALED 337; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 156, FIRE 181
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

### FORM4_SHARP CUE (Cue Biopharma, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-481994`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 8.16 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-481994` by Sarraf Pasha (director); purchases USD 99,015; top executive no; holding up +46.9%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-481994.
Twins (band+liq+mom+dd): HMH 11.94, CIM 6.84, CGEM 10.75, XPRO 12.32, ILPT 5.66, ADUR 8.42, FTH 9.32, PXED 18.95, SUPV 5.26, AGRO 8.37, ADIG 9.95, HPP 8.36, ODD 13.75, STDN 8.23, JANX 11.37, GLUE 9.23, ARCT 8.89, CLPT 7.47, NMAX 7.18, PRE 10.36.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP PNNT (PENNANTPARK INVESTMENT CORP) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-482015`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 3.04 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-482015` by PENN ARTHUR H (Chairman); purchases USD 202,882; top executive no; holding up +6.3%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-482015.
Twins (band+liq+mom+dd): HNST 4.7, MLCO 4.4, CLNE 1.58, LRMR 3.29, GAU 1.96, ACB 4.23, EVGO 1.5, SABR 1.84, GEVO 1.68, GOGO 2.81, GROY 2.69, PLTK 2.31, HUCK 3.23, IRD 4.45, CIG 2.03, LXEO 3.97, AKAN 4.62, TSHA 4.19, IMRX 4.18, TV 2.1.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP PFLT (PennantPark Floating Rate Capital Ltd.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-482016`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 6.52 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-482016` by PENN ARTHUR H (Chairman and CEO); purchases USD 206,936; top executive yes; holding up +9.3%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-482016.
Twins (band+liq+mom+dd): NEXA 10.86, WLTH 9.89, PAYP 13.38, SENS 8.8, DEC 13.15, NVGS 19.98, SLRC 11.03, MAX 13.59, KYIV 11.88, INMD 12.88, DHC 7.28, ZUMZ 14.27, DAKT 18.49, GAIN 14.14, BBNX 16.16, EVI 19.81, BCSF 10.58, AVO 10.96, APC 14.57, HLIT 10.24.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP INR (INFINITY NATURAL RESOURCES, INC.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-482017`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 11.8 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-482017` by Cobb Steven Barrow (director), GRAY STEVEN D (director); purchases USD 363,388; top executive no; holding up +52.7%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 2; parent CAT-FORM4-0001193125-26-482017.
Twins (band+liq+mom+dd): TTAM 11.22, GENB 12.34, NTGR 19.88, KRRO 12.37, XZO 14.19, RELL 16.39, EBS 5.4, KRNT 15.28, SVC 5.58, FVRR 7.3, OIS 8.04, EAF 8.99, SD 12.18, SOPH 6.66, MTUS 16.78, MEI 11.15, GPRK 8.93, MTRX 8.02, MBUU 19.71, CMRE 12.57.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP KYMR (Kymera Therapeutics, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-482201`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 173 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-482201` by BAKER BROS. ADVISORS LP (director), 667, L.P. (director), Baker Bros. Advisors (GP) LLC (director), Baker Brothers Life Sciences LP (director), BAKER FELIX (director), BAKER JULIAN (director), BBA 860W S Fund, L.P. (director), BBA 860W G Fund, L.P. (director); purchases USD 624,999,973; top executive no; holding up n/a.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 2; routine owners 0 of 8; parent CAT-FORM4-0001193125-26-482201.
Twins (band+liq+mom+dd): FISV 58.59, TLN 372.4, TSLA 413.73, TROW 105.25, ZBH 108.7, CRUS 116.62, NI 45.02, EVR 296.25, DKS 150.55, SOLS 65.59, TMUS 169.1, MET 100.86, HTHT 51.88, CELH 32.16, PH 930.88, CTRE 37.77, ELAN 26.33, G 45.24, ABNB 178.11, ALGN 161.7.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP MOBI (Mobia Medical, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001193125-26-482442`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 14.47 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193125-26-482442` by Ellison Douglas T (Chief Commercial Officer); purchases USD 139,440; top executive no; holding up +763.4%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001193125-26-482442.
Twins (band+liq+mom+dd): PROV 18.29, APXT 10.21, VEEA 6.3, III 6.35, LAW 6.18, JENA 10.49, BIII 10.28, ADSE 11.05, AFRI 12.79, PACH 10.44, SGC 13.96, TVAI 10.545, GLRE 16.11, GENC 17.51, EGAN 6.1, GNE 18.38, BNAI 10.73, FNRN 17.23, JRSH 7.51, BOC 14.36.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP DOCN (DigitalOcean Holdings, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001193846-26-000015`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 76.93 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001193846-26-000015` by JENSON WARREN (director); purchases USD 99,461; top executive no; holding up +4.1%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001193846-26-000015.
Twins (band+liq+mom+dd): DY 179.85, NVDA 152.55, DOX 43.37, NBIS 95.33, FLUT 70.35, SIMO 165.47, TSEM 133.69, KTOS 30.7, DK 54.14, IONQ 26.26, CRCL 48.35, FCX 50.71, MRVL 144.93, CRDO 120.43, CLS 220.35, P 106.15, AMAT 331.63, ENPH 21.89, VICR 138.35, STRL 281.88.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP TPST (Tempest Therapeutics, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001213900-26-124971`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.3032 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001213900-26-124971` by Angel Matthew (President and CEO); purchases USD 1,000,000; top executive yes; holding up +1591.2%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001213900-26-124971.
Twins (band+liq+mom+dd): DUO 0.441, BCHT 0.9, COOT 0.2925, MYND 0.2004, DCOY 0.8317, CNET 0.663, SAEN 0.45, TEAD 0.154, TGHL 0.16, VIDA 0.563, IPDN 0.85, REBN 0.908, USBC 0.3572, FFR 0.5486, CMTL 0.96, LIQT 0.1981, IRIX 0.4495, AIRE 0.378, TOON 0.44, FLYX 0.9298.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP LINC (LINCOLN EDUCATIONAL SERVICES CORP) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001286613-26-000102`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 22.33 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001286613-26-000102` by BURKE JAMES J JR (director); purchases USD 318,750; top executive no; holding up +33.9%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001286613-26-000102.
Twins (band+liq+mom+dd): HROW 33.42, GPI 262.87, HLNE 88.88, CLDX 31.365, DPC 35.5, TVTX 56.01, COCO 59.29, VC 82.08, ACLS 106.69, RYAAY 55.57, VIRT 58.13, SII 102.41, THO 75.83, CNMD 47.6, BBVA 24.16, MIAX 38.3, MAN 46.55, TFPM 30.15, CELC 72.43, COAG 42.95.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP RELY (Remitly Global, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001392259-26-000009`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 22.4 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001392259-26-000009` by Gunningham Sebastian J (Chief Executive Officer); purchases USD 1,089,000; top executive yes; holding up +7.0%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001392259-26-000009.
Twins (band+liq+mom+dd): NHC 190.03, NHI 61.87, INGR 88.92, WAFD 26.86, KFY 72.59, POWI 43.47, GPOR 157.42, LMND 41.34, BDC 101.55, BOH 66.23, PLAB 26.85, EMN 61.93, FRHC 168.94, SHG 64.24, DDS 581.64, CNS 68.89, SFNC 21.45, BELFA 176.77, STAA 24.47, HURN 176.42.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP IPWR (Ideal Power Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001437749-26-038400`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 1.95 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001437749-26-038400` by SOMO DAVID M (President and CEO); purchases USD 59,500; top executive yes; holding up +9.2%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001437749-26-038400.
Twins (band+liq+mom+dd): AMPG 1.86, CYCU 1.61, ATYR 4.43, THM 1.43, PRQR 1.22, WRN 1.31, BWEN 2.22, AIRJ 1.685, GEOS 2.45, HRZN 3.37, BIRD 1.06, BMM 2.67, MOB 1.57, LNSR 4.17, GLOO 2.5, EXFY 1.72, SION 3.23, IFRX 1.19, LONA 3.56, XLAB 1.79.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP GDTC (CytoMed Therapeutics Ltd) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-054569`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.73 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-054569` by Choo Chee Kong (director); purchases USD 104,176; top executive no; holding up +13.0%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-054569.
Twins (band+liq+mom+dd): MATH 0.8, YDKG 0.7826, LUCY 0.7133, CLPS 0.801, JZXN 0.975.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP LOOP (Loop Industries, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001733547-26-000004`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.125 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001733547-26-000004` by GEYGAN JEFFREY RICHART (director); purchases USD 3,226,569,526; top executive no; holding up n/a.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001733547-26-000004.
Twins (band+liq+mom+dd): AUID 0.1748, NEXM 0.796, RFL 0.82, MMA 0.241, CELU 0.6907, CHGA 0.7397, NHTC 0.57, CSAI 0.499, XWEL 0.42, TELO 0.34, CABR 0.5473, KIDZ 0.703, FMST 0.43, IBG 0.6537, GNLN 0.6697, ESYN 0.866, AZI 0.3048, JAGU 0.71, SXTP 0.3181, FEBO 0.4899.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP FIVN (Five9, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001770686-26-000012`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 22.9 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001770686-26-000012` by Mathradas Amit (Chief Executive Officer); purchases USD 1,495,022; top executive yes; holding up +8.6%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001770686-26-000012.
Twins (band+liq+mom+dd): GRAL 110.675, ERO 21.46, CAMT 102.29, LOPE 109.65, BVN 21.53, SA 21.1, PSIX 36.01, BAND 38.86, TPB 50.18, STRA 50.79, OII 34.4, KMT 23.12, PARR 61.85, SEDG 21.04, COHU 41.26, SNEX 37.98, KLIC 62.78, PS 32.16, UCTT 38.54, QURE 21.82.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

### FORM4_SHARP APLD (Applied Digital Corp.) - filed 2026-11-30, sealed 2026-12-01T10:34:24Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4_SHARP-0001900445-26-000008`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 13.88 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001900445-26-000008` by Zhang Jason Gechen (President); purchases USD 968,250; top executive yes; holding up +2.6%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001900445-26-000008.
Twins (band+liq+mom+dd): PURR 7.74, CIFR 6.32, RDW 6.73, PL 11.75, HIMS 15.42, CLSK 5.1, QBTS 8.12, FSLY 17.72, MARA 5.77, SKYD 6.54, CAI 18.18, BMNR 13.46, HBM 18.92, ASST 14.87, IOVA 7.19, FIG 17.07, EMBJ 19.1, IBRX 5.62, UMC 13.8, RGTI 8.91.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50; MECH_SECOND_BUY_20 p=0.50.

