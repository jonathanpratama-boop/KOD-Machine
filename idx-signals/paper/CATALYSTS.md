# Catalyst Register

Protocol `KOD-CATALYST-REGISTER-v1` (sha256 `fd027bbdd1a5`), `research/CATALYST_REGISTER_v1/PROTOCOL.md`. Paper only; derived from `paper/catalysts.jsonl` (generated 2026-12-01T10:32:17Z). Nothing here is a result until a look is reached.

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

### FORM4 CUE (Cue Biopharma, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001193125-26-481994`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 8.16 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-481994` (1 filing(s)) by Sarraf Pasha (director).
Coverage **FIRE**; purchases USD 99,015, owners 1, top executive no, lag 5 days.
Twins (band+liq+mom+dd): HMH 11.94, CIM 6.84, CGEM 10.75, XPRO 12.32, ILPT 5.66.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 PNNT (PENNANTPARK INVESTMENT CORP) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001193125-26-482015`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 3.04 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-482015` (1 filing(s)) by PENN ARTHUR H (Chairman).
Coverage **FIRE**; purchases USD 202,882, owners 1, top executive no, lag 3 days.
Twins (band+liq+mom+dd): HNST 4.7, MLCO 4.4, CLNE 1.58, LRMR 3.29, GAU 1.96.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 PFLT (PennantPark Floating Rate Capital Ltd.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001193125-26-482016`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 6.52 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-482016` (1 filing(s)) by PENN ARTHUR H (Chairman and CEO).
Coverage **FIRE**; purchases USD 206,936, owners 1, top executive yes, lag 3 days.
Twins (band+liq+mom+dd): NEXA 10.86, WLTH 9.89, PAYP 13.38, SENS 8.8, DEC 13.15.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 INR (INFINITY NATURAL RESOURCES, INC.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001193125-26-482017`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 11.8 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-482017` (2 filing(s)) by Cobb Steven Barrow (director), GRAY STEVEN D (director).
Coverage **FIRE**; purchases USD 363,388, owners 2, top executive no, lag 3 days.
Twins (band+liq+mom+dd): TTAM 11.22, GENB 12.34, NTGR 19.88, KRRO 12.37, XZO 14.19.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 KYMR (Kymera Therapeutics, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001193125-26-482201`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 173 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-482201` (1 filing(s)) by BAKER BROS. ADVISORS LP (director), 667, L.P. (director), Baker Bros. Advisors (GP) LLC (director), Baker Brothers Life Sciences LP (director), BAKER FELIX (director), BAKER JULIAN (director), BBA 860W S Fund, L.P. (director), BBA 860W G Fund, L.P. (director).
Coverage **FIRE**; purchases USD 624,999,973, owners 8, top executive no, lag 5 days.
Twins (band+liq+mom+dd): FISV 58.59, TLN 372.4, TSLA 413.73, TROW 105.25, ZBH 108.7.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 MOBI (Mobia Medical, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001193125-26-482442`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 14.47 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001193125-26-482442` (1 filing(s)) by Ellison Douglas T (Chief Commercial Officer).
Coverage **FIRE**; purchases USD 139,440, owners 1, top executive no, lag 0 days.
Twins (band+liq+mom+dd): PROV 18.29, APXT 10.21, VEEA 6.3, III 6.35, LAW 6.18.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 DOCN (DigitalOcean Holdings, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001193846-26-000015`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 76.93 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001193846-26-000015` (1 filing(s)) by JENSON WARREN (director).
Coverage **FIRE**; purchases USD 99,461, owners 1, top executive no, lag 5 days.
Twins (band+liq+mom+dd): DY 179.85, NVDA 152.55, DOX 43.37, NBIS 95.33, FLUT 70.35.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 TPST (Tempest Therapeutics, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001213900-26-124971`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.3032 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001213900-26-124971` (1 filing(s)) by Angel Matthew (President and CEO).
Coverage **FIRE**; purchases USD 1,000,000, owners 1, top executive yes, lag 1 days.
Twins (band+liq+mom+dd): DUO 0.441, BCHT 0.9, COOT 0.2925, MYND 0.2004, DCOY 0.8317.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 LINC (LINCOLN EDUCATIONAL SERVICES CORP) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001286613-26-000102`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 22.33 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001286613-26-000102` (1 filing(s)) by BURKE JAMES J JR (director).
Coverage **FIRE**; purchases USD 318,750, owners 1, top executive no, lag 5 days.
Twins (band+liq+mom+dd): HROW 33.42, GPI 262.87, HLNE 88.88, CLDX 31.365, DPC 35.5.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 RELY (Remitly Global, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001392259-26-000009`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 22.4 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001392259-26-000009` (1 filing(s)) by Gunningham Sebastian J (Chief Executive Officer).
Coverage **FIRE**; purchases USD 1,089,000, owners 1, top executive yes, lag 0 days.
Twins (band+liq+mom+dd): NHC 190.03, NHI 61.87, INGR 88.92, WAFD 26.86, KFY 72.59.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 IPWR (Ideal Power Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001437749-26-038400`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 1.95 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001437749-26-038400` (1 filing(s)) by SOMO DAVID M (President and CEO).
Coverage **FIRE**; purchases USD 59,500, owners 1, top executive yes, lag 10 days.
Twins (band+liq+mom+dd): AMPG 1.86, CYCU 1.61, ATYR 4.43, THM 1.43, PRQR 1.22.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 GDTC (CytoMed Therapeutics Ltd) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001493152-26-054569`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.73 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001493152-26-054569` (1 filing(s)) by Choo Chee Kong (director).
Coverage **FIRE**; purchases USD 104,176, owners 1, top executive no, lag 3 days.
Twins (band+liq+mom+dd): MATH 0.8, YDKG 0.7826, LUCY 0.7133, CLPS 0.801, JZXN 0.975.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 LOOP (Loop Industries, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001733547-26-000004`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 0.125 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001733547-26-000004` (1 filing(s)) by GEYGAN JEFFREY RICHART (director).
Coverage **FIRE**; purchases USD 3,226,569,526, owners 1, top executive no, lag 5 days.
Twins (band+liq+mom+dd): AUID 0.1748, NEXM 0.796, RFL 0.82, MMA 0.241, CELU 0.6907.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 FIVN (Five9, Inc.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001770686-26-000012`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 22.9 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001770686-26-000012` (1 filing(s)) by Mathradas Amit (Chief Executive Officer).
Coverage **FIRE**; purchases USD 1,495,022, owners 1, top executive yes, lag 3 days.
Twins (band+liq+mom+dd): GRAL 110.675, ERO 21.46, CAMT 102.29, LOPE 109.65, BVN 21.53.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

### FORM4 APLD (Applied Digital Corp.) - filed 2026-11-30, sealed 2026-12-01T10:31:51Z, cutoff 2026-12-01T14:15:00Z
Set `CAT-FORM4-0001900445-26-000008`, scan `SCAN-US-2026-11-30-G2_RET30`; signal close 13.88 on 2026-11-30; entry: the entry session's opening print (2026-12-01). Windows: H20: entry +1, hold 20.
Form 4 `0001900445-26-000008` (1 filing(s)) by Zhang Jason Gechen (President).
Coverage **FIRE**; purchases USD 968,250, owners 1, top executive yes, lag 3 days.
Twins (band+liq+mom+dd): PURR 7.74, CIFR 6.32, RDW 6.73, PL 11.75, HIMS 15.42.
Cone: BEATS_TWINS_20 p=0.50; GAIN0_20 p=0.50; FADE10_20 p=0.50; RUN30_20 p=0.50.

