# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-28T23:26:46Z). Nothing here is a result until a look is reached.

## SEC13D (counted at each look)

Sets 92 (FIRE 34, ABSTAIN 58) over 32 signal sessions; events seen: SKIP_NOT_IN_UNIVERSE 40, SEALED 92, SKIP_NOT_OPERATING 19, SKIP_LATE 7, SKIP_NO_TICKER 11, SKIP_REPEAT_90D 16; coverage gaps 2.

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

Sets 144 over 31 signal sessions; events seen: SEALED 144, SKIP_REPEAT_90D 124, SKIP_NO_TICKER 186, SKIP_NOT_IN_UNIVERSE 107, SKIP_NOT_OPERATING 1, SKIP_LATE 12; coverage gaps 2.
- MEAN (signed edge over the twins) +2.27% over 73 pairs: **not eligible at the n>=60 look; continues**
- WIN_RATE 36 of 73 (49.3%): **not eligible at the n>=60 look; continues**

## FORM4 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4-v1`)

Sets 397 over 25 signal sessions; events seen: SEALED 397, SKIP_NOT_IN_UNIVERSE 27, SKIP_NOT_PURCHASE 22581, SKIP_LATE 300, SKIP_NO_TICKER 22, SKIP_NOT_OPERATING 21, SKIP_REPEAT_90D 223; coverage gaps 1.
- MEAN (signed edge over the twins) -0.26% over 297 pairs: **FAIL (futility) at the n>=240 look**
- WIN_RATE 149 of 297 (50.2%): **FAIL (futility) at the n>=240 look**

## FORM4_SHARP (counted at each look; direction +1; `KOD-CATALYST-FAMILY-FORM4_SHARP-v1`)

Sets 397 over 25 signal sessions; events seen: SEALED 397; coverage gaps 0.
Decision sample: FIRE sets, window H60, 0 distinct entry week(s).
- MEAN (signed edge over the twins) n/a over 0 pairs: **accumulating (no look reached)**
- WIN_RATE 0 of 0 (n/a): **accumulating (no look reached)**
- Classes: ABSTAIN 189, FIRE 208
- Descriptive H20_FIRE: -0.22% over 164 pairs
- Descriptive H20_ABSTAIN: +0.50% over 133 pairs
- Descriptive H60_ABSTAIN: n/a over 0 pairs

## SEC13D_V2 (counted at each look; direction +1; `KOD-CATALYST-FAMILY-SEC13D_V2-v1`)

Sets 90 over 31 signal sessions; events seen: SEALED 90; coverage gaps 0.
Decision sample: FIRE sets, window H20, 5 distinct entry week(s).
- MEAN (signed edge over the twins) -13.98% over 20 pairs: **accumulating (no look reached)**
- WIN_RATE 10 of 20 (50.0%): **accumulating (no look reached)**
- Classes: ABSTAIN 48, FIRE 42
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

785 tags: 199 true, 3 unknown.

## Latest sets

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

### FORM4_SHARP APEI (AMERICAN PUBLIC EDUCATION INC) - filed 2026-12-23, sealed 2026-12-24T10:31:32Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4_SHARP-0000921895-26-003389`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 46.79 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0000921895-26-003389` by 325 CAPITAL LLC (officer), 325 Capital Master Fund LP (officer), 325 Capital GP, LLC (officer), FRIEDBERG DANIEL M. (officer), Shrivastava Anil K (officer), Braner Michael David (director); purchases USD 6,477,384; top executive no; holding up +74.1%.
Coverage **ABSTAIN** (NOT_SHARP); dilution filings 0; routine owners 0 of 6; parent CAT-FORM4-0000921895-26-003389.
Twins (band+liq+mom+dd): WOR 67.01, GBC 36.98, VTMX 36.23, AAUC 21.43, TCMD 29.44, VTOL 39.95, NGS 31.69, FWRD 22.21, PAHC 35.7, SLVM 37.24, BATRA 63.6, MTW 24.01, ITRN 52.46, TFPM 30.71, LLYVA 112.49, FLOC 22.84, IRLA 66.4, PKX 52.66, EROK 22.75, ELMT 24.77.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP PRLD (Prelude Therapeutics Inc) - filed 2026-12-23, sealed 2026-12-24T10:31:32Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4_SHARP-0000947871-26-001130`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 4.28 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0000947871-26-001130` by ORBIMED ADVISORS LLC (director), OrbiMed Capital GP VI LLC (director), ORBIMED CAPITAL LLC (director), OrbiMed Genesis GP LLC (director), Bonita David P (director); purchases USD 16,000,000; top executive no; holding up +531.7%.
Coverage **ABSTAIN** (NOT_SHARP, DILUTION_RECENT); dilution filings 2; routine owners 1 of 5; parent CAT-FORM4-0000947871-26-001130.
Twins (band+liq+mom+dd): MIND 3.97, INVE 2.16, CCLD 2.22, HOVR 1.34, NEPH 3.22, DHX 4.1, PACK 3.15, SABS 3.09, LSAK 3.655, CDXS 1.13, AISP 1.89, SIGA 2.73, ZKH 2.33, CURI 2.7, EPM 3.29, NFGC 1.37, CAMP 4.13, NRXP 2.51, PROK 1.28, SWRD 2.48.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP ESOA (Energy Services of America CORP) - filed 2026-12-23, sealed 2026-12-24T10:31:32Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4_SHARP-0001104659-26-140490`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 9.01 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001104659-26-140490` by REYNOLDS MARSHALL T (director), REYNOLDS DOUGLAS V (President); purchases USD 966,001; top executive yes; holding up +8.2%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 2; parent CAT-FORM4-0001104659-26-140490.
Twins (band+liq+mom+dd): SOPH 6.71, VINP 8.86, MRBK 14.7, GWRS 6.51, BOC 13.12, AMRN 10.71, GAIN 13.73, TLX 8.62, ACNT 12.31, JYNT 6.07, XZO 14.13, WAFDP 13.77, LWAY 19.58, HURC 18.62, LIEN 8.48, BBCP 9.43, PROF 6.54, BRT 12.09, MTLS 6.29, NATR 10.26.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP RAVE (RAVE RESTAURANT GROUP, INC.) - filed 2026-12-23, sealed 2026-12-24T10:31:32Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4_SHARP-0001140361-26-049487`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 2.27 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001140361-26-049487` by Rooney Jay (Interim President and CFO); purchases USD 112,400; top executive yes; holding up n/a.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001140361-26-049487.
Twins (band+liq+mom+dd): LOAN 3.57, XBIT 2.1, FENG 1.33, FLX 1.59, CCEL 5, PPCB 4.66, IPM 2.115, LANV 1.1, EVO 1.64, PLYX 2.51, CVV 4.71, QH 3.6, CULP 4.52, CAAS 4.31, AAME 1.73, ABVC 1.06, AIRI 3.02, ETS 3.5, PULM 1.4399, SNTG 1.65.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP GLSI (Greenwich LifeSciences, Inc.) - filed 2026-12-23, sealed 2026-12-24T10:31:32Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-057972`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 15.86 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-057972` by Hallock Kenneth (CEO and CFO); purchases USD 999,995; top executive yes; holding up +15.7%.
Coverage **ABSTAIN** (DILUTION_RECENT); dilution filings 1; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-057972.
Twins (band+liq+mom+dd): TOP 8.67, BETR 10.65, KELYA 11.46, STDN 7.81, TTAM 9.96, GPRK 7.68, DNA 6.6, NX 15.45, ARCT 7.84, SAFE 8.19, MAMA 9.68, MEI 7.58, GOSS 9.77, IMMX 6.17, LIME 16.24, ODD 11.99, SPT 8.87, DSP 9.66, LTGO 11.47, LE 7.05.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP RCT (RedCloud Holdings plc) - filed 2026-12-23, sealed 2026-12-24T10:31:32Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4_SHARP-0001493152-26-058093`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 1.08 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001493152-26-058093` by Senn Nikolaus Beat (director); purchases USD 398,234; top executive no; holding up +96.0%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 1; parent CAT-FORM4-0001493152-26-058093.
Twins (band+liq+mom+dd): LABT 3.15, ROLR 1.85, YJ 1.015, CUVL 3.94, FTFT 2.94, IPW 1.04, NXGL 2.02, HLP 3.18, AEI 1.32, MDBH 1.105, SNTI 1.11, CNF 1.48, YAAS 3.77, WORX 1.02, KLRS 1.03, LVLU 3.97, ASTC 3.37, VIRC 4.78, CHOW 2.4, INCR 3.11.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### FORM4_SHARP GLNG (GOLAR LNG LTD) - filed 2026-12-23, sealed 2026-12-24T10:31:32Z, cutoff 2026-12-24T14:15:00Z
Set `CAT-FORM4_SHARP-0001709630-26-000007`, scan `SCAN-US-2026-12-23-G2_RET30`; signal close 44.05 on 2026-12-23; entry: the entry session's opening print (2026-12-24). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M20: 20 sessions.
Form 4 `0001709630-26-000007` by Troim Tor Olav (director), Staubo Karl Fredrik (Chief Executive Officer); purchases USD 5,197,000; top executive yes; holding up +46.9%.
Coverage **FIRE**; dilution filings 0; routine owners 0 of 2; parent CAT-FORM4-0001709630-26-000007.
Twins (band+liq+mom+dd): AUGO 67.03, AMR 152.98, VERA 30.46, SDRL 45.35, HXL 81.71, AMSC 25.64, VOYG 22.93, TRMD 38.01, KBR 35.84, NWS 30.14, BEAM 26.23, INSW 108.83, PAM 72.33, MBX 69.39, KMT 25.35, REPL 23.43, CBIO 21.69, EGO 28.88, BLSH 25.8, HRI 151.47.
Cone: BEATS_TWINS_60 p=0.50; GAIN0_60 p=0.50; BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.33; FADE10_20 p=0.30; RUN30_20 p=0.05; MECH_SECOND_BUY_20 p=0.54.

### SEC13D OAKH (Oak Hill Bio Inc.) - accepted 2026-12-28T16:27:13-05:00, sealed 2026-12-28T23:26:23Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-SEC13D-0001346824-26-000320`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 12.49 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20.
Filing `0001346824-26-000320` by RA CAPITAL MANAGEMENT, L.P.; Item 4 intent words: board, director.
Coverage **ABSTAIN** (DILUTION_RECENT, MV_UNKNOWN); pre-entry move +0.00%, market value n/a, dilution filings 2.
Twins (band+liq+mom+dd): AMTD 10.87, PCLA 5.655, FTLF 6.28, NRT 6.13, AKTX 6.21.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12.

### SEC13D KREF (KKR Real Estate Finance Trust Inc.) - accepted 2026-12-28T17:20:12-05:00, sealed 2026-12-28T23:26:23Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-SEC13D-0001104659-26-141043`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 4.78 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20.
Filing `0001104659-26-141043` by Terra Capital Partners, LLC; Item 4 intent words: board, strategic alternatives, director.
Coverage **FIRE**; pre-entry move +0.00%, market value USD 273.9M, dilution filings 0.
Twins (band+liq+mom+dd): LRMR 2.85, CCCC 3.03, LXEO 3.21, CRON 2.92, CTMX 2.01.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12.

### SEC13D_V2 OAKH (Oak Hill Bio Inc.) - accepted 2026-12-28T16:27:13-05:00, sealed 2026-12-28T23:26:41Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-SEC13D_V2-0001346824-26-000320`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 12.49 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001346824-26-000320` by RA CAPITAL MANAGEMENT, L.P.; cover page max 27.0% of class; strong intent: none; Item 5(c): 0 price(s).
Coverage **ABSTAIN** (DILUTION_RECENT); market value USD 419.1M from COVER_PAGE; parent CAT-SEC13D-0001346824-26-000320.
Twins (band+liq+mom+dd): AMTD 10.87, PCLA 5.655, FTLF 6.28, NRT 6.13, AKTX 6.21, NINE 5.79, LSTA 13.75, NVNO 5.51, JG 5.82, FEDU 8.601.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

### SEC13D_V2 KREF (KKR Real Estate Finance Trust Inc.) - accepted 2026-12-28T17:20:12-05:00, sealed 2026-12-28T23:26:41Z, cutoff 2026-12-29T14:15:00Z
Set `CAT-SEC13D_V2-0001104659-26-141043`, scan `SCAN-US-2026-12-28-G2_RET30`; signal close 4.78 on 2026-12-28; entry: the entry session's opening print (2026-12-29). Windows: H20: entry +1, hold 20; H60: entry +1, hold 60; M60: 60 calendar days.
Filing `0001104659-26-141043` by Terra Capital Partners, LLC; cover page max 9.6% of class; strong intent: strategic alternatives; Item 5(c): 0 price(s).
Coverage **FIRE**; market value USD 273.9M from XBRL; parent CAT-SEC13D-0001104659-26-141043.
Twins (band+liq+mom+dd): LRMR 2.85, CCCC 3.03, LXEO 3.21, CRON 2.92, CTMX 2.01, SVRA 4.19, VGZ 2.2, RZLT 3.57, FIP 3.18, RCKT 2.2, EGHT 1.88, MLCO 3.72, RERE 3.61, ABUS 3.845, OABI 4.68, INO 1.39, JBI 3.63, ACCO 4.84, OPK 1.62, BUR 3.16.
Cone: GAIN0_20 p=0.55; BEATS_TWINS_20 p=0.50; FADE10_20 p=0.40; RUN30_20 p=0.12; GAIN0_60 p=0.50; BEATS_TWINS_60 p=0.50; MECH_13DA_UP_60 p=0.50.

