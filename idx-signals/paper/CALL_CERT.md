# Certified dump calls (shadow, beside LEARNER v2.4)

Generated 2026-12-11T23:02:50Z from paper/learner_v3.jsonl and the registers. Method and history check: `research/CALL_CERT_v1` (the certificate held on 2023: 44 calls, right 70.5%). This report changes nothing in v2.4.

## The three plain answers

- **What is predicted:** for a US stock that just closed +30% or more, that it closes at least 10% lower at the next session while most of its twins do not. A call is made only when the shadow score clears a bar certified by Learn then Test.
- **What counts as success:** the calls are wrong at most half the time (certified level 50%, confidence 95%); the realised losing rate stays at or under it.
- **Evidence so far:** 547 live forecasts, 86 calls, 34 wrong of 79 (43.0%); p that the true rate exceeds 50%: 0.912.

## The bar

- From history alone (2022 and 2023 scores of models that never saw those years, 2599 events): threshold 0.555.
- Each live forecast uses the bar certified from history plus every live outcome resolved before it was made; the bar moves as outcomes resolve (the history check found the 2022 bar fired 3.1% of 2023's events, not 1%).
- 2023 on its own does not certify (strictest 1%: 15 calls, 4 wrong, p 0.059 against 0.05); pooled with 2022 it does, at about the top 5% of spikes. Expect few calls.

## Live forecasts

| Signal session | Ticker | Shadow score | Bar | Call | v2.4 raw | Outcome |
|---|---|---|---|---|---|---|
| 2026-12-11 | ZSQR | 0.301 | 0.549 | - | 0.241 | pending |
| 2026-12-11 | XTLB | 0.412 | 0.549 | - | 0.314 | pending |
| 2026-12-11 | VEEA | 0.384 | 0.549 | - | 0.272 | pending |
| 2026-12-11 | TANH | 0.273 | 0.549 | - | 0.191 | pending |
| 2026-12-11 | SFIX | 0.333 | 0.549 | - | 0.195 | pending |
| 2026-12-11 | RMSG | 0.469 | 0.549 | - | 0.300 | pending |
| 2026-12-11 | PSIG | 0.425 | 0.549 | - | 0.232 | pending |
| 2026-12-11 | PMEC | 0.395 | 0.549 | - | 0.183 | pending |
| 2026-12-11 | PASW | 0.381 | 0.549 | - | 0.387 | pending |
| 2026-12-11 | LZMH | 0.364 | 0.549 | - | 0.246 | pending |
| 2026-12-11 | HPAI | 0.653 | 0.549 | **DUMP** | 0.497 | pending |
| 2026-12-11 | GVH | 0.454 | 0.549 | - | 0.301 | pending |
| 2026-12-11 | GNLN | 0.440 | 0.549 | - | 0.439 | pending |
| 2026-12-11 | FISN | 0.320 | 0.549 | - | 0.289 | pending |
| 2026-12-11 | ELPW | 0.429 | 0.549 | - | 0.399 | pending |
| 2026-12-11 | CABO | 0.401 | 0.549 | - | 0.438 | pending |
| 2026-12-11 | BLIV | 0.349 | 0.549 | - | 0.199 | pending |
| 2026-12-11 | AUC | 0.285 | 0.549 | - | 0.153 | pending |
| 2026-12-11 | AIIO | 0.293 | 0.549 | - | 0.299 | pending |
| 2026-12-10 | YXT | 0.474 | 0.548 | - | 0.447 | dumped |
| 2026-12-10 | YSXT | 0.728 | 0.548 | **DUMP** | 0.402 | dumped |
| 2026-12-10 | YDKG | 0.350 | 0.548 | - | 0.180 | did not dump |
| 2026-12-10 | VNDA | 0.310 | 0.548 | - | 0.176 | did not dump |
| 2026-12-10 | TOPP | 0.535 | 0.548 | - | 0.386 | dumped |
| 2026-12-10 | SPWR | 0.480 | 0.548 | - | 0.323 | dumped |
| 2026-12-10 | PDC | 0.493 | 0.548 | - | 0.436 | dumped |
| 2026-12-10 | OLOX | 0.464 | 0.548 | - | 0.434 | pending |
| 2026-12-10 | NXL | 0.436 | 0.548 | - | 0.508 | did not dump |
| 2026-12-10 | NCT | 0.567 | 0.548 | **DUMP** | 0.498 | did not dump |
| 2026-12-10 | LICN | 0.543 | 0.548 | - | 0.610 | dumped |
| 2026-12-10 | JZ | 0.536 | 0.548 | - | 0.382 | dumped |
| 2026-12-10 | JUNS | 0.511 | 0.548 | - | 0.470 | dumped |
| 2026-12-10 | HDRN | 0.435 | 0.548 | - | 0.466 | dumped |
| 2026-12-10 | CNEY | 0.813 | 0.548 | **DUMP** | 0.592 | did not dump |
| 2026-12-10 | AXG | 0.486 | 0.548 | - | 0.535 | did not dump |
| 2026-12-10 | AURE | 0.437 | 0.548 | - | 0.262 | did not dump |
| 2026-12-10 | APUS | 0.430 | 0.548 | - | 0.364 | dumped |
| 2026-12-10 | AIOK | 0.464 | 0.548 | - | 0.360 | did not dump |
| 2026-12-09 | XHG | 0.727 | 0.549 | **DUMP** | 0.458 | dumped |
| 2026-12-09 | TRLN | 0.216 | 0.549 | - | 0.201 | dumped |
| 2026-12-09 | TOPP | 0.418 | 0.549 | - | 0.315 | did not dump |
| 2026-12-09 | TGE | 0.586 | 0.549 | **DUMP** | 0.412 | dumped |
| 2026-12-09 | TANH | 0.321 | 0.549 | - | 0.223 | did not dump |
| 2026-12-09 | RENX | 0.355 | 0.549 | - | 0.281 | did not dump |
| 2026-12-09 | PRZO | 0.512 | 0.549 | - | 0.323 | dumped |
| 2026-12-09 | NUS | 0.212 | 0.549 | - | 0.148 | did not dump |
| 2026-12-09 | MOBX | 0.416 | 0.549 | - | 0.421 | did not dump |
| 2026-12-09 | MBX | 0.242 | 0.549 | - | 0.177 | did not dump |
| 2026-12-09 | FFAI | 0.473 | 0.549 | - | 0.472 | pending |
| 2026-12-09 | FAMI | 0.553 | 0.549 | **DUMP** | 0.322 | dumped |
| 2026-12-09 | ESLA | 0.248 | 0.549 | - | 0.231 | did not dump |
| 2026-12-09 | DTSS | 0.473 | 0.549 | - | 0.237 | did not dump |
| 2026-12-09 | BNKK | 0.350 | 0.549 | - | 0.291 | did not dump |
| 2026-12-09 | BNAI | 0.263 | 0.549 | - | 0.176 | did not dump |
| 2026-12-09 | AVAV | 0.175 | 0.549 | - | 0.131 | did not dump |
| 2026-12-08 | SPWR | 0.502 | 0.547 | - | 0.317 | did not dump |
| 2026-12-08 | RPGL | 0.416 | 0.547 | - | 0.404 | did not dump |
| 2026-12-08 | RAYA | 0.418 | 0.547 | - | 0.329 | did not dump |
| 2026-12-08 | MYSE | 0.435 | 0.547 | - | 0.349 | dumped |
| 2026-12-08 | MYND | 0.406 | 0.547 | - | 0.274 | did not dump |
| 2026-12-08 | LANV | 0.411 | 0.547 | - | 0.218 | did not dump |
| 2026-12-08 | JZ | 0.539 | 0.547 | - | 0.383 | did not dump |
| 2026-12-08 | IMCC | 0.446 | 0.547 | - | 0.448 | did not dump |
| 2026-12-08 | FAMI | 0.690 | 0.547 | **DUMP** | 0.448 | pending |
| 2026-12-08 | ENLV | 0.345 | 0.547 | - | 0.293 | dumped |
| 2026-12-08 | CRE | 0.320 | 0.547 | - | 0.220 | dumped |
| 2026-12-08 | CIGL | 0.441 | 0.547 | - | 0.343 | dumped |
| 2026-12-08 | AUID | 0.497 | 0.547 | - | 0.325 | did not dump |
| 2026-12-08 | ALPS | 0.493 | 0.547 | - | 0.413 | did not dump |
| 2026-12-08 | AIAI | 0.446 | 0.547 | - | 0.447 | pending |
| 2026-12-07 | ZYN | 0.356 | 0.546 | - | 0.206 | pending |
| 2026-12-07 | XTND | 0.345 | 0.546 | - | 0.233 | did not dump |
| 2026-12-07 | WFF | 0.582 | 0.546 | **DUMP** | 0.619 | dumped |
| 2026-12-07 | UZX | 0.443 | 0.546 | - | 0.333 | did not dump |
| 2026-12-07 | TWG | 0.569 | 0.546 | **DUMP** | 0.590 | did not dump |
| 2026-12-07 | REED | 0.389 | 0.546 | - | 0.229 | did not dump |
| 2026-12-07 | POAS | 0.482 | 0.546 | - | 0.376 | did not dump |
| 2026-12-07 | OPNW | 0.672 | 0.546 | **DUMP** | 0.651 | dumped |
| 2026-12-07 | MWG | 0.435 | 0.546 | - | 0.228 | did not dump |
| 2026-12-07 | MOD | 0.215 | 0.546 | - | 0.122 | did not dump |
| 2026-12-07 | KXIN | 0.357 | 0.546 | - | 0.175 | dumped |
| 2026-12-07 | JLHL | 0.579 | 0.546 | **DUMP** | 0.370 | did not dump |
| 2026-12-07 | IZM | 0.356 | 0.546 | - | 0.231 | did not dump |
| 2026-12-07 | ICCM | 0.408 | 0.546 | - | 0.274 | did not dump |
| 2026-12-07 | FVN | 0.414 | 0.546 | - | 0.216 | dumped |
| 2026-12-07 | ELRY | 0.373 | 0.546 | - | 0.176 | dumped |
| 2026-12-07 | CHGA | 0.557 | 0.546 | **DUMP** | 0.464 | did not dump |
| 2026-12-07 | BDMD | 0.470 | 0.546 | - | 0.487 | pending |
| 2026-12-07 | AGXI | 0.465 | 0.546 | - | 0.250 | dumped |
| 2026-12-04 | VAI | 0.394 | 0.546 | - | 0.220 | did not dump |
| 2026-12-04 | UZX | 0.418 | 0.546 | - | 0.344 | did not dump |
| 2026-12-04 | SPWR | 0.507 | 0.546 | - | 0.297 | did not dump |
| 2026-12-04 | POLA | 0.475 | 0.546 | - | 0.463 | pending |
| 2026-12-04 | NCI | 0.502 | 0.546 | - | 0.523 | did not dump |
| 2026-12-04 | JAGX | 0.451 | 0.546 | - | 0.500 | dumped |
| 2026-12-04 | GSIW | 0.646 | 0.546 | **DUMP** | 0.336 | dumped |
| 2026-12-04 | GOVX | 0.641 | 0.546 | **DUMP** | 0.466 | dumped |
| 2026-12-04 | FGL | 0.438 | 0.546 | - | 0.428 | dumped |
| 2026-12-04 | FDVS | 0.505 | 0.546 | - | 0.432 | did not dump |
| 2026-12-04 | EVRL | 0.414 | 0.546 | - | 0.214 | dumped |
| 2026-12-04 | ELPW | 0.471 | 0.546 | - | 0.421 | dumped |
| 2026-12-04 | EHGO | 0.485 | 0.546 | - | 0.417 | dumped |
| 2026-12-04 | DPU | 0.329 | 0.546 | - | 0.183 | dumped |
| 2026-12-03 | WQEY | 0.419 | 0.546 | - | 0.235 | did not dump |
| 2026-12-03 | SMX | 0.524 | 0.546 | - | 0.440 | dumped |
| 2026-12-03 | SLGB | 0.377 | 0.546 | - | 0.257 | dumped |
| 2026-12-03 | SGLY | 0.487 | 0.546 | - | 0.397 | dumped |
| 2026-12-03 | QXL | 0.447 | 0.546 | - | 0.234 | did not dump |
| 2026-12-03 | QNC | 0.415 | 0.546 | - | 0.240 | dumped |
| 2026-12-03 | QCLS | 0.423 | 0.546 | - | 0.312 | dumped |
| 2026-12-03 | NTSK | 0.217 | 0.546 | - | 0.119 | did not dump |
| 2026-12-03 | MVST | 0.294 | 0.546 | - | 0.196 | did not dump |
| 2026-12-03 | LINK | 0.356 | 0.546 | - | 0.233 | did not dump |
| 2026-12-03 | LICN | 0.546 | 0.546 | **DUMP** | 0.543 | dumped |
| 2026-12-03 | INV | 0.547 | 0.546 | **DUMP** | 0.476 | dumped |
| 2026-12-03 | GP | 0.443 | 0.546 | - | 0.344 | did not dump |
| 2026-12-03 | GOVX | 0.432 | 0.546 | - | 0.383 | did not dump |
| 2026-12-03 | GIXI | 0.390 | 0.546 | - | 0.260 | dumped |
| 2026-12-03 | FNUC | 0.306 | 0.546 | - | 0.252 | dumped |
| 2026-12-03 | FGL | 0.425 | 0.546 | - | 0.467 | did not dump |
| 2026-12-03 | EDBL | 0.403 | 0.546 | - | 0.322 | did not dump |
| 2026-12-03 | CYAB | 0.600 | 0.546 | **DUMP** | 0.465 | dumped |
| 2026-12-03 | CCTG | 0.529 | 0.546 | - | 0.372 | did not dump |
| 2026-12-03 | AUID | 0.603 | 0.546 | **DUMP** | 0.378 | did not dump |
| 2026-12-03 | ARQQ | 0.355 | 0.546 | - | 0.192 | did not dump |
| 2026-12-02 | ZNB | 0.496 | 0.545 | - | 0.379 | pending |
| 2026-12-02 | VGAS | 0.597 | 0.545 | **DUMP** | 0.374 | did not dump |
| 2026-12-02 | TWG | 0.563 | 0.545 | **DUMP** | 0.620 | dumped |
| 2026-12-02 | TGEN | 0.424 | 0.545 | - | 0.273 | did not dump |
| 2026-12-02 | SWAG | 0.341 | 0.545 | - | 0.197 | did not dump |
| 2026-12-02 | RETO | 0.517 | 0.545 | - | 0.408 | dumped |
| 2026-12-02 | PAVM | 0.436 | 0.545 | - | 0.308 | did not dump |
| 2026-12-02 | OXBR | 0.423 | 0.545 | - | 0.258 | did not dump |
| 2026-12-02 | NCTY | 0.275 | 0.545 | - | 0.175 | did not dump |
| 2026-12-02 | MPU | 0.351 | 0.545 | - | 0.222 | did not dump |
| 2026-12-02 | LAES | 0.341 | 0.545 | - | 0.179 | did not dump |
| 2026-12-02 | JEM | 0.509 | 0.545 | - | 0.367 | dumped |
| 2026-12-02 | GOVX | 0.411 | 0.545 | - | 0.357 | did not dump |
| 2026-12-02 | GNS | 0.455 | 0.545 | - | 0.245 | did not dump |
| 2026-12-02 | EZGO | 0.541 | 0.545 | - | 0.399 | did not dump |
| 2026-12-02 | CIRC | 0.467 | 0.545 | - | 0.311 | did not dump |
| 2026-12-02 | BYAH | 0.444 | 0.545 | - | 0.341 | did not dump |
| 2026-12-02 | BTQ | 0.315 | 0.545 | - | 0.186 | did not dump |
| 2026-12-02 | BFRG | 0.343 | 0.545 | - | 0.230 | dumped |
| 2026-12-02 | ASPI | 0.227 | 0.545 | - | 0.162 | did not dump |
| 2026-12-02 | ANPA | 0.448 | 0.545 | - | 0.276 | did not dump |
| 2026-12-02 | AIXI | 0.454 | 0.545 | - | 0.346 | did not dump |
| 2026-12-02 | AGXI | 0.244 | 0.545 | - | 0.175 | did not dump |
| 2026-12-01 | YOUL | 0.411 | 0.545 | - | 0.292 | did not dump |
| 2026-12-01 | XHLD | 0.448 | 0.545 | - | 0.378 | did not dump |
| 2026-12-01 | XCUR | 0.372 | 0.545 | - | 0.194 | dumped |
| 2026-12-01 | TRUG | 0.438 | 0.545 | - | 0.502 | did not dump |
| 2026-12-01 | TPST | 0.383 | 0.545 | - | 0.249 | did not dump |
| 2026-12-01 | TDIC | 0.408 | 0.545 | - | 0.271 | did not dump |
| 2026-12-01 | STEM | 0.515 | 0.545 | - | 0.274 | did not dump |
| 2026-12-01 | SRFM | 0.460 | 0.545 | - | 0.270 | did not dump |
| 2026-12-01 | SMX | 0.676 | 0.545 | **DUMP** | 0.518 | did not dump |
| 2026-12-01 | SLXN | 0.505 | 0.545 | - | 0.344 | dumped |
| 2026-12-01 | SLGL | 0.324 | 0.545 | - | 0.164 | did not dump |
| 2026-12-01 | SCLX | 0.323 | 0.545 | - | 0.187 | did not dump |
| 2026-12-01 | PRFX | 0.396 | 0.545 | - | 0.193 | did not dump |
| 2026-12-01 | PLUT | 0.329 | 0.545 | - | 0.185 | dumped |
| 2026-12-01 | OMH | 0.596 | 0.545 | **DUMP** | 0.412 | dumped |
| 2026-12-01 | NIPG | 0.338 | 0.545 | - | 0.233 | dumped |
| 2026-12-01 | LOOP | 0.298 | 0.545 | - | 0.214 | did not dump |
| 2026-12-01 | LICN | 0.688 | 0.545 | **DUMP** | 0.645 | dumped |
| 2026-12-01 | LGCL | 0.498 | 0.545 | - | 0.429 | dumped |
| 2026-12-01 | JEM | 0.753 | 0.545 | **DUMP** | 0.656 | did not dump |
| 2026-12-01 | INHD | 0.451 | 0.545 | - | 0.244 | dumped |
| 2026-12-01 | IBG | 0.356 | 0.545 | - | 0.185 | did not dump |
| 2026-12-01 | HDRN | 0.427 | 0.545 | - | 0.284 | did not dump |
| 2026-12-01 | GLAS | 0.321 | 0.545 | - | 0.209 | did not dump |
| 2026-12-01 | FNUC | 0.318 | 0.545 | - | 0.182 | did not dump |
| 2026-12-01 | EMAT | 0.303 | 0.545 | - | 0.190 | dumped |
| 2026-12-01 | ELPW | 0.424 | 0.545 | - | 0.312 | dumped |
| 2026-12-01 | DRUG | 0.332 | 0.545 | - | 0.203 | did not dump |
| 2026-12-01 | DEFT | 0.283 | 0.545 | - | 0.155 | did not dump |
| 2026-12-01 | CRIS | 0.573 | 0.545 | **DUMP** | 0.474 | did not dump |
| 2026-12-01 | CETX | 0.270 | 0.545 | - | 0.188 | did not dump |
| 2026-12-01 | BNAI | 0.386 | 0.545 | - | 0.196 | did not dump |
| 2026-12-01 | BIAF | 0.416 | 0.545 | - | 0.309 | dumped |
| 2026-12-01 | ARAY | 0.408 | 0.545 | - | 0.275 | did not dump |
| 2026-12-01 | AMBR | 0.382 | 0.545 | - | 0.164 | did not dump |
| 2026-12-01 | AIRI | 0.331 | 0.545 | - | 0.164 | did not dump |
| 2026-12-01 | AIOS | 0.416 | 0.545 | - | 0.208 | did not dump |
| 2026-12-01 | ADGM | 0.357 | 0.545 | - | 0.306 | did not dump |
| 2026-12-01 | ABTC | 0.253 | 0.545 | - | 0.157 | did not dump |
| 2026-11-30 | XELB | 0.342 | 0.544 | - | 0.199 | dumped |
| 2026-11-30 | WKHS | 0.416 | 0.544 | - | 0.163 | did not dump |
| 2026-11-30 | WHLR | 0.478 | 0.544 | - | 0.529 | dumped |
| 2026-11-30 | TOPS | 0.500 | 0.544 | - | 0.274 | did not dump |
| 2026-11-30 | TLSA | 0.322 | 0.544 | - | 0.151 | dumped |
| 2026-11-30 | SMMT | 0.263 | 0.544 | - | 0.136 | did not dump |
| 2026-11-30 | SLGL | 0.575 | 0.544 | **DUMP** | 0.372 | did not dump |
| 2026-11-30 | RETO | 0.622 | 0.544 | **DUMP** | 0.449 | did not dump |
| 2026-11-30 | QUCY | 0.449 | 0.544 | - | 0.254 | did not dump |
| 2026-11-30 | PWCM | 0.418 | 0.544 | - | 0.223 | dumped |
| 2026-11-30 | NIVF | 0.773 | 0.544 | **DUMP** | 0.765 | dumped |
| 2026-11-30 | NIPG | 0.400 | 0.544 | - | 0.259 | did not dump |
| 2026-11-30 | MNDR | 0.374 | 0.544 | - | 0.234 | dumped |
| 2026-11-30 | MCRP | 0.330 | 0.544 | - | 0.166 | dumped |
| 2026-11-30 | LICN | 0.597 | 0.544 | **DUMP** | 0.589 | did not dump |
| 2026-11-30 | KPRX | 0.404 | 0.544 | - | 0.200 | did not dump |
| 2026-11-30 | HCAI | 0.526 | 0.544 | - | 0.534 | did not dump |
| 2026-11-30 | EPSM | 0.361 | 0.544 | - | 0.166 | did not dump |
| 2026-11-30 | DTCX | 0.301 | 0.544 | - | 0.166 | dumped |
| 2026-11-30 | DOGZ | 0.403 | 0.544 | - | 0.192 | did not dump |
| 2026-11-30 | DDC | 0.259 | 0.544 | - | 0.207 | did not dump |
| 2026-11-30 | DAVA | 0.323 | 0.544 | - | 0.155 | dumped |
| 2026-11-30 | CNTY | 0.444 | 0.544 | - | 0.222 | did not dump |
| 2026-11-30 | CIRC | 0.458 | 0.544 | - | 0.267 | did not dump |
| 2026-11-30 | CIGL | 0.420 | 0.544 | - | 0.224 | pending |
| 2026-11-30 | CBIO | 0.330 | 0.544 | - | 0.181 | did not dump |
| 2026-11-30 | CABO | 0.381 | 0.544 | - | 0.253 | dumped |
| 2026-11-30 | BTQ | 0.324 | 0.544 | - | 0.157 | did not dump |
| 2026-11-30 | BGL | 0.516 | 0.544 | - | 0.264 | pending |
| 2026-11-30 | APUS | 0.455 | 0.544 | - | 0.265 | did not dump |
| 2026-11-30 | AIRS | 0.285 | 0.544 | - | 0.146 | did not dump |
| 2026-11-30 | AEI | 0.403 | 0.544 | - | 0.229 | dumped |
| 2026-11-27 | YAAS | 0.604 | 0.543 | **DUMP** | 0.466 | did not dump |
| 2026-11-27 | XCUR | 0.381 | 0.543 | - | 0.248 | did not dump |
| 2026-11-27 | WXM | 0.333 | 0.543 | - | 0.264 | dumped |
| 2026-11-27 | UFG | 0.279 | 0.543 | - | 0.238 | dumped |
| 2026-11-27 | SPRC | 0.629 | 0.543 | **DUMP** | 0.603 | dumped |
| 2026-11-27 | SIDU | 0.284 | 0.543 | - | 0.166 | did not dump |
| 2026-11-27 | SGLY | 0.671 | 0.543 | **DUMP** | 0.546 | dumped |
| 2026-11-27 | SCLX | 0.375 | 0.543 | - | 0.244 | did not dump |
| 2026-11-27 | RETO | 0.504 | 0.543 | - | 0.425 | did not dump |
| 2026-11-27 | RAYA | 0.373 | 0.543 | - | 0.208 | dumped |
| 2026-11-27 | POM | 0.401 | 0.543 | - | 0.268 | did not dump |
| 2026-11-27 | PDC | 0.270 | 0.543 | - | 0.161 | did not dump |
| 2026-11-27 | NXAT | 0.441 | 0.543 | - | 0.310 | dumped |
| 2026-11-27 | MPU | 0.403 | 0.543 | - | 0.232 | dumped |
| 2026-11-27 | MNDR | 0.271 | 0.543 | - | 0.221 | did not dump |
| 2026-11-27 | LOT | 0.337 | 0.543 | - | 0.214 | pending |
| 2026-11-27 | KIDZ | 0.318 | 0.543 | - | 0.219 | dumped |
| 2026-11-27 | HUDI | 0.564 | 0.543 | **DUMP** | 0.381 | did not dump |
| 2026-11-27 | GOVX | 0.451 | 0.543 | - | 0.374 | did not dump |
| 2026-11-27 | GMEX | 0.585 | 0.543 | **DUMP** | 0.525 | dumped |
| 2026-11-27 | FOFO | 0.442 | 0.543 | - | 0.245 | did not dump |
| 2026-11-27 | FISN | 0.220 | 0.543 | - | 0.195 | did not dump |
| 2026-11-27 | ECX | 0.191 | 0.543 | - | 0.107 | did not dump |
| 2026-11-27 | DOGZ | 0.386 | 0.543 | - | 0.219 | did not dump |
| 2026-11-27 | DCX | 0.586 | 0.543 | **DUMP** | 0.553 | dumped |
| 2026-11-27 | BBCI | 0.358 | 0.543 | - | 0.290 | did not dump |
| 2026-11-27 | AMOD | 0.378 | 0.543 | - | 0.275 | dumped |
| 2026-11-27 | AIIO | 0.421 | 0.543 | - | 0.369 | did not dump |
| 2026-11-27 | AEHL | 0.493 | 0.543 | - | 0.292 | did not dump |
| 2026-11-25 | TRAW | 0.367 | 0.538 | - | 0.239 | pending |
| 2026-11-25 | TOPP | 0.332 | 0.538 | - | 0.213 | did not dump |
| 2026-11-25 | TMCR | 0.317 | 0.538 | - | 0.218 | did not dump |
| 2026-11-25 | SVRE | 0.376 | 0.538 | - | 0.278 | dumped |
| 2026-11-25 | SLSN | 0.348 | 0.538 | - | 0.180 | did not dump |
| 2026-11-25 | RMTX | 0.521 | 0.538 | - | 0.426 | pending |
| 2026-11-25 | RAYA | 0.504 | 0.538 | - | 0.379 | did not dump |
| 2026-11-25 | RADX | 0.267 | 0.538 | - | 0.214 | did not dump |
| 2026-11-25 | NXAT | 0.486 | 0.538 | - | 0.326 | did not dump |
| 2026-11-25 | NRSN | 0.352 | 0.538 | - | 0.347 | did not dump |
| 2026-11-25 | MWYN | 0.208 | 0.538 | - | 0.119 | did not dump |
| 2026-11-25 | LONA | 0.383 | 0.538 | - | 0.245 | did not dump |
| 2026-11-25 | KYNB | 0.344 | 0.538 | - | 0.229 | did not dump |
| 2026-11-25 | JDZG | 0.616 | 0.538 | **DUMP** | 0.612 | dumped |
| 2026-11-25 | GLXG | 0.430 | 0.538 | - | 0.238 | did not dump |
| 2026-11-25 | FNUC | 0.572 | 0.538 | **DUMP** | 0.380 | did not dump |
| 2026-11-25 | FCUV | 0.395 | 0.538 | - | 0.285 | did not dump |
| 2026-11-25 | DKI | 0.464 | 0.538 | - | 0.534 | did not dump |
| 2026-11-25 | CURR | 0.295 | 0.538 | - | 0.185 | did not dump |
| 2026-11-25 | CGTX | 0.331 | 0.538 | - | 0.178 | dumped |
| 2026-11-25 | BYAH | 0.465 | 0.538 | - | 0.310 | did not dump |
| 2026-11-25 | BGLC | 0.523 | 0.538 | - | 0.303 | did not dump |
| 2026-11-25 | BBCI | 0.350 | 0.538 | - | 0.316 | did not dump |
| 2026-11-25 | ALGS | 0.416 | 0.538 | - | 0.227 | did not dump |
| 2026-11-24 | TNYA | 0.282 | 0.537 | - | 0.144 | did not dump |
| 2026-11-24 | SMXT | 0.281 | 0.537 | - | 0.160 | did not dump |
| 2026-11-24 | RMSG | 0.375 | 0.537 | - | 0.223 | dumped |
| 2026-11-24 | RBNE | 0.602 | 0.537 | **DUMP** | 0.345 | dumped |
| 2026-11-24 | PLAG | 0.453 | 0.537 | - | 0.300 | pending |
| 2026-11-24 | PARA | 0.699 | 0.537 | **DUMP** | 0.370 | dumped |
| 2026-11-24 | ONFO | 0.592 | 0.537 | **DUMP** | 0.509 | dumped |
| 2026-11-24 | MTR | 0.321 | 0.537 | - | 0.196 | did not dump |
| 2026-11-24 | LVWR | 0.469 | 0.537 | - | 0.262 | did not dump |
| 2026-11-24 | LGHL | 0.419 | 0.537 | - | 0.448 | did not dump |
| 2026-11-24 | JAGX | 0.813 | 0.537 | **DUMP** | 0.654 | did not dump |
| 2026-11-24 | ISPC | 0.481 | 0.537 | - | 0.221 | did not dump |
| 2026-11-24 | IBIO | 0.353 | 0.537 | - | 0.169 | pending |
| 2026-11-24 | GLXG | 0.450 | 0.537 | - | 0.265 | did not dump |
| 2026-11-24 | GFAI | 0.574 | 0.537 | **DUMP** | 0.264 | did not dump |
| 2026-11-24 | FGL | 0.446 | 0.537 | - | 0.505 | did not dump |
| 2026-11-24 | EMBC | 0.267 | 0.537 | - | 0.142 | did not dump |
| 2026-11-24 | CODX | 0.686 | 0.537 | **DUMP** | 0.407 | dumped |
| 2026-11-24 | CD | 0.307 | 0.537 | - | 0.133 | did not dump |
| 2026-11-24 | CCTG | 0.500 | 0.537 | - | 0.205 | dumped |
| 2026-11-24 | BENF | 0.391 | 0.537 | - | 0.246 | did not dump |
| 2026-11-24 | BDRX | 0.372 | 0.537 | - | 0.281 | dumped |
| 2026-11-24 | APUS | 0.342 | 0.537 | - | 0.245 | did not dump |
| 2026-11-24 | ALXO | 0.273 | 0.537 | - | 0.119 | did not dump |
| 2026-11-24 | ALTG | 0.230 | 0.537 | - | 0.129 | did not dump |
| 2026-11-24 | ALDX | 0.337 | 0.537 | - | 0.194 | did not dump |
| 2026-11-24 | AKAN | 0.579 | 0.537 | **DUMP** | 0.420 | did not dump |
| 2026-11-23 | ZSQR | 0.312 | 0.536 | - | 0.201 | dumped |
| 2026-11-23 | XCH | 0.344 | 0.536 | - | 0.191 | did not dump |
| 2026-11-23 | VIVS | 0.492 | 0.536 | - | 0.276 | pending |
| 2026-11-23 | TOPP | 0.634 | 0.536 | **DUMP** | 0.277 | dumped |
| 2026-11-23 | SRTM | 0.655 | 0.536 | **DUMP** | 0.467 | dumped |
| 2026-11-23 | SMTK | 0.420 | 0.536 | - | 0.229 | dumped |
| 2026-11-23 | SCWO | 0.293 | 0.536 | - | 0.137 | dumped |
| 2026-11-23 | SCAG | 0.437 | 0.536 | - | 0.238 | did not dump |
| 2026-11-23 | RSSS | 0.199 | 0.536 | - | 0.078 | did not dump |
| 2026-11-23 | RIME | 0.531 | 0.536 | - | 0.218 | pending |
| 2026-11-23 | PTHS | 0.267 | 0.536 | - | 0.174 | did not dump |
| 2026-11-23 | PRFX | 0.259 | 0.536 | - | 0.151 | did not dump |
| 2026-11-23 | PARA | 0.625 | 0.536 | **DUMP** | 0.287 | pending |
| 2026-11-23 | PAAI | 0.268 | 0.536 | - | 0.143 | pending |
| 2026-11-23 | OTLY | 0.357 | 0.536 | - | 0.160 | dumped |
| 2026-11-23 | NVDA | 0.149 | 0.536 | - | 0.080 | did not dump |
| 2026-11-23 | MRM | 0.286 | 0.536 | - | 0.187 | did not dump |
| 2026-11-23 | LSTA | 0.542 | 0.536 | **DUMP** | 0.298 | did not dump |
| 2026-11-23 | LINK | 0.317 | 0.536 | - | 0.221 | did not dump |
| 2026-11-23 | KYMR | 0.198 | 0.536 | - | 0.111 | did not dump |
| 2026-11-23 | ITP | 0.584 | 0.536 | **DUMP** | 0.265 | dumped |
| 2026-11-23 | INTJ | 0.325 | 0.536 | - | 0.149 | did not dump |
| 2026-11-23 | IMCC | 0.434 | 0.536 | - | 0.224 | dumped |
| 2026-11-23 | GRRR | 0.231 | 0.536 | - | 0.130 | did not dump |
| 2026-11-23 | FFR | 0.258 | 0.536 | - | 0.150 | did not dump |
| 2026-11-23 | DTSS | 0.301 | 0.536 | - | 0.183 | pending |
| 2026-11-23 | DCGO | 0.367 | 0.536 | - | 0.169 | did not dump |
| 2026-11-23 | CYAB | 0.573 | 0.536 | **DUMP** | 0.235 | dumped |
| 2026-11-23 | CUE | 0.180 | 0.536 | - | 0.097 | did not dump |
| 2026-11-23 | CELU | 0.255 | 0.536 | - | 0.167 | did not dump |
| 2026-11-23 | BYSI | 0.354 | 0.536 | - | 0.217 | did not dump |
| 2026-11-23 | BUUU | 0.203 | 0.536 | - | 0.111 | dumped |
| 2026-11-23 | BNAI | 0.379 | 0.536 | - | 0.187 | did not dump |
| 2026-11-23 | AUUD | 0.469 | 0.536 | - | 0.201 | did not dump |
| 2026-11-23 | ALZN | 0.359 | 0.536 | - | 0.226 | did not dump |
| 2026-11-23 | AEON | 0.386 | 0.536 | - | 0.214 | pending |
| 2026-11-20 | YOUL | 0.630 | 0.536 | **DUMP** | 0.469 | did not dump |
| 2026-11-20 | RAYA | 0.586 | 0.536 | **DUMP** | 0.408 | dumped |
| 2026-11-20 | NXAT | 0.518 | 0.536 | - | 0.401 | dumped |
| 2026-11-20 | NIXX | 0.630 | 0.536 | **DUMP** | 0.312 | did not dump |
| 2026-11-20 | MSS | 0.464 | 0.536 | - | 0.329 | did not dump |
| 2026-11-20 | MEDS | 0.470 | 0.536 | - | 0.323 | did not dump |
| 2026-11-20 | LVWR | 0.429 | 0.536 | - | 0.236 | did not dump |
| 2026-11-20 | CIGL | 0.434 | 0.536 | - | 0.290 | pending |
| 2026-11-20 | BNAI | 0.353 | 0.536 | - | 0.251 | did not dump |
| 2026-11-20 | AMCI | 0.546 | 0.536 | **DUMP** | 0.429 | did not dump |
| 2026-11-19 | ZKIN | 0.332 | 0.563 | - | 0.153 | did not dump |
| 2026-11-19 | VIVS | 0.672 | 0.563 | **DUMP** | 0.423 | pending |
| 2026-11-19 | SEAT | 0.352 | 0.563 | - | 0.206 | dumped |
| 2026-11-19 | RAYA | 0.444 | 0.563 | - | 0.300 | did not dump |
| 2026-11-19 | POAS | 0.482 | 0.563 | - | 0.313 | dumped |
| 2026-11-19 | MRKR | 0.415 | 0.563 | - | 0.204 | dumped |
| 2026-11-19 | MPU | 0.521 | 0.563 | - | 0.279 | did not dump |
| 2026-11-19 | LVWR | 0.375 | 0.563 | - | 0.206 | did not dump |
| 2026-11-19 | HTCR | 0.448 | 0.563 | - | 0.271 | dumped |
| 2026-11-19 | ELOG | 0.400 | 0.563 | - | 0.205 | did not dump |
| 2026-11-19 | BDMD | 0.586 | 0.563 | **DUMP** | 0.516 | did not dump |
| 2026-11-19 | BAER | 0.396 | 0.563 | - | 0.260 | pending |
| 2026-11-18 | VWAV | 0.590 | 0.562 | **DUMP** | 0.510 | dumped |
| 2026-11-18 | SVRE | 0.372 | 0.562 | - | 0.305 | did not dump |
| 2026-11-18 | SKYA | 0.407 | 0.562 | - | 0.191 | did not dump |
| 2026-11-18 | NUR | 0.392 | 0.562 | - | 0.240 | pending |
| 2026-11-18 | MPU | 0.400 | 0.562 | - | 0.216 | did not dump |
| 2026-11-18 | ICU | 0.356 | 0.562 | - | 0.244 | did not dump |
| 2026-11-18 | HIHO | 0.389 | 0.562 | - | 0.186 | did not dump |
| 2026-11-18 | CUE | 0.297 | 0.562 | - | 0.176 | did not dump |
| 2026-11-18 | CLRO | 0.410 | 0.562 | - | 0.189 | dumped |
| 2026-11-18 | BTOC | 0.462 | 0.562 | - | 0.276 | dumped |
| 2026-11-18 | AZI | 0.399 | 0.562 | - | 0.213 | did not dump |
| 2026-11-18 | ANPA | 0.334 | 0.562 | - | 0.204 | did not dump |
| 2026-11-18 | AKAN | 0.557 | 0.562 | - | 0.317 | dumped |
| 2026-11-17 | VAI | 0.385 | 0.561 | - | 0.174 | dumped |
| 2026-11-17 | TGL | 0.568 | 0.561 | **DUMP** | 0.228 | did not dump |
| 2026-11-17 | SYPR | 0.241 | 0.561 | - | 0.103 | pending |
| 2026-11-17 | SMTK | 0.642 | 0.561 | **DUMP** | 0.488 | dumped |
| 2026-11-17 | SLS | 0.454 | 0.561 | - | 0.219 | did not dump |
| 2026-11-17 | SGRX | 0.441 | 0.561 | - | 0.223 | did not dump |
| 2026-11-17 | NCT | 0.765 | 0.561 | **DUMP** | 0.608 | dumped |
| 2026-11-17 | MPU | 0.434 | 0.561 | - | 0.230 | did not dump |
| 2026-11-17 | KALA | 0.433 | 0.561 | - | 0.147 | did not dump |
| 2026-11-17 | GP | 0.372 | 0.561 | - | 0.275 | did not dump |
| 2026-11-17 | GLSI | 0.286 | 0.561 | - | 0.127 | did not dump |
| 2026-11-17 | FRTT | 0.376 | 0.561 | - | 0.187 | pending |
| 2026-11-17 | DFSC | 0.578 | 0.561 | **DUMP** | 0.246 | dumped |
| 2026-11-17 | CVKD | 0.392 | 0.561 | - | 0.156 | dumped |
| 2026-11-17 | AZI | 0.438 | 0.561 | - | 0.228 | did not dump |
| 2026-11-17 | AYTU | 0.333 | 0.561 | - | 0.134 | did not dump |
| 2026-11-16 | VIVK | 0.665 | 0.560 | **DUMP** | 0.552 | dumped |
| 2026-11-16 | TDTH | 0.492 | 0.560 | - | 0.283 | did not dump |
| 2026-11-16 | HIHO | 0.484 | 0.560 | - | 0.218 | did not dump |
| 2026-11-16 | GMM | 0.671 | 0.560 | **DUMP** | 0.442 | dumped |
| 2026-11-16 | GDHG | 0.681 | 0.560 | **DUMP** | 0.320 | dumped |
| 2026-11-16 | ETS | 0.263 | 0.560 | - | 0.130 | dumped |
| 2026-11-16 | CYAB | 0.459 | 0.560 | - | 0.293 | pending |
| 2026-11-16 | COSM | 0.560 | 0.560 | - | 0.262 | did not dump |
| 2026-11-16 | CLRO | 0.512 | 0.560 | - | 0.311 | did not dump |
| 2026-11-16 | BGIN | 0.457 | 0.560 | - | 0.183 | did not dump |
| 2026-11-16 | AKAN | 0.495 | 0.560 | - | 0.310 | did not dump |
| 2026-11-13 | ZBAO | 0.527 | 0.559 | - | 0.434 | pending |
| 2026-11-13 | VTSI | 0.405 | 0.559 | - | 0.128 | did not dump |
| 2026-11-13 | TGHL | 0.440 | 0.559 | - | 0.156 | dumped |
| 2026-11-13 | SLSN | 0.452 | 0.559 | - | 0.154 | did not dump |
| 2026-11-13 | SLND | 0.325 | 0.559 | - | 0.095 | dumped |
| 2026-11-13 | SHIM | 0.300 | 0.559 | - | 0.100 | did not dump |
| 2026-11-13 | SHFS | 0.620 | 0.559 | **DUMP** | 0.432 | pending |
| 2026-11-13 | SBC | 0.278 | 0.559 | - | 0.086 | dumped |
| 2026-11-13 | RAIN | 0.368 | 0.559 | - | 0.126 | did not dump |
| 2026-11-13 | ONFO | 0.643 | 0.559 | **DUMP** | 0.381 | did not dump |
| 2026-11-13 | NMAX | 0.228 | 0.559 | - | 0.089 | did not dump |
| 2026-11-13 | LFTO | 0.248 | 0.559 | - | 0.083 | did not dump |
| 2026-11-13 | LFMD | 0.205 | 0.559 | - | 0.086 | pending |
| 2026-11-13 | FCUV | 0.570 | 0.559 | **DUMP** | 0.343 | dumped |
| 2026-11-13 | FCDH | 0.356 | 0.559 | - | 0.140 | pending |
| 2026-11-13 | BKHA | 0.414 | 0.559 | - | 0.222 | did not dump |
| 2026-11-13 | BGIN | 0.420 | 0.559 | - | 0.143 | did not dump |
| 2026-11-13 | AKAN | 0.538 | 0.559 | - | 0.282 | did not dump |
| 2026-11-13 | AEI | 0.326 | 0.559 | - | 0.139 | did not dump |
| 2026-11-12 | XLAB | 0.536 | 0.557 | - | 0.279 | did not dump |
| 2026-11-12 | TGHL | 0.396 | 0.557 | - | 0.169 | did not dump |
| 2026-11-12 | TGEN | 0.369 | 0.557 | - | 0.136 | dumped |
| 2026-11-12 | RIME | 0.394 | 0.557 | - | 0.150 | pending |
| 2026-11-12 | POAS | 0.645 | 0.557 | **DUMP** | 0.317 | did not dump |
| 2026-11-12 | PLCE | 0.445 | 0.557 | - | 0.278 | pending |
| 2026-11-12 | PARA | 0.433 | 0.557 | - | 0.287 | pending |
| 2026-11-12 | ICMB | 0.440 | 0.557 | - | 0.160 | did not dump |
| 2026-11-12 | GP | 0.505 | 0.557 | - | 0.246 | did not dump |
| 2026-11-12 | DBGI | 0.524 | 0.557 | - | 0.349 | dumped |
| 2026-11-12 | BGIN | 0.477 | 0.557 | - | 0.161 | did not dump |
| 2026-11-12 | ARAI | 0.695 | 0.557 | **DUMP** | 0.329 | did not dump |
| 2026-11-12 | AIMD | 0.576 | 0.557 | **DUMP** | 0.223 | did not dump |
| 2026-11-12 | ADXN | 0.470 | 0.557 | - | 0.185 | dumped |
| 2026-11-12 | ADVB | 0.407 | 0.557 | - | 0.168 | dumped |
| 2026-11-11 | WHLR | 0.701 | 0.557 | **DUMP** | 0.410 | dumped |
| 2026-11-11 | TANH | 0.382 | 0.557 | - | 0.161 | did not dump |
| 2026-11-11 | SLXN | 0.665 | 0.557 | **DUMP** | 0.315 | dumped |
| 2026-11-11 | SHFS | 0.568 | 0.557 | **DUMP** | 0.405 | pending |
| 2026-11-11 | SFWL | 0.339 | 0.557 | - | 0.140 | did not dump |
| 2026-11-11 | SCKT | 0.440 | 0.557 | - | 0.175 | pending |
| 2026-11-11 | RKDA | 0.431 | 0.557 | - | 0.167 | did not dump |
| 2026-11-11 | RETO | 0.516 | 0.557 | - | 0.368 | did not dump |
| 2026-11-11 | REED | 0.294 | 0.557 | - | 0.077 | did not dump |
| 2026-11-11 | OPTT | 0.472 | 0.557 | - | 0.251 | pending |
| 2026-11-11 | NWTG | 0.301 | 0.557 | - | 0.101 | did not dump |
| 2026-11-11 | NCT | 0.412 | 0.557 | - | 0.246 | did not dump |
| 2026-11-11 | GOVX | 0.711 | 0.557 | **DUMP** | 0.361 | did not dump |
| 2026-11-11 | GEVO | 0.245 | 0.557 | - | 0.084 | did not dump |
| 2026-11-11 | ELOG | 0.389 | 0.557 | - | 0.136 | did not dump |
| 2026-11-11 | CANG | 0.375 | 0.557 | - | 0.144 | did not dump |
| 2026-11-11 | BURU | 0.575 | 0.557 | **DUMP** | 0.332 | dumped |
| 2026-11-11 | BSEM | 0.371 | 0.557 | - | 0.160 | dumped |
| 2026-11-11 | BGS | 0.268 | 0.557 | - | 0.078 | did not dump |
| 2026-11-10 | ZIP | 0.296 | 0.557 | - | 0.111 | dumped |
| 2026-11-10 | TTEC | 0.387 | 0.557 | - | 0.154 | did not dump |
| 2026-11-10 | TREO | 0.346 | 0.557 | - | 0.178 | did not dump |
| 2026-11-10 | TANH | 0.490 | 0.557 | - | 0.304 | did not dump |
| 2026-11-10 | SMX | 0.385 | 0.557 | - | 0.259 | dumped |
| 2026-11-10 | PXLW | 0.405 | 0.557 | - | 0.171 | dumped |
| 2026-11-10 | PEPG | 0.461 | 0.557 | - | 0.256 | did not dump |
| 2026-11-10 | NNOX | 0.304 | 0.557 | - | 0.158 | did not dump |
| 2026-11-10 | NCI | 0.430 | 0.557 | - | 0.327 | dumped |
| 2026-11-10 | MNDO | 0.378 | 0.557 | - | 0.160 | did not dump |
| 2026-11-10 | MI | 0.472 | 0.557 | - | 0.309 | pending |
| 2026-11-10 | LGVN | 0.365 | 0.557 | - | 0.189 | did not dump |
| 2026-11-10 | INLF | 0.642 | 0.557 | **DUMP** | 0.487 | did not dump |
| 2026-11-10 | ESLA | 0.531 | 0.557 | - | 0.306 | did not dump |
| 2026-11-10 | AACG | 0.398 | 0.557 | - | 0.180 | did not dump |
| 2026-11-09 | XHLD | 0.360 | 0.557 | - | 0.337 | did not dump |
| 2026-11-09 | WOK | 0.348 | 0.557 | - | 0.295 | did not dump |
| 2026-11-09 | UG | 0.233 | 0.557 | - | 0.165 | did not dump |
| 2026-11-09 | TVRD | 0.431 | 0.557 | - | 0.321 | did not dump |
| 2026-11-09 | TOPS | 0.611 | 0.557 | **DUMP** | 0.479 | did not dump |
| 2026-11-09 | TLS | 0.217 | 0.557 | - | 0.165 | did not dump |
| 2026-11-09 | TANH | 0.425 | 0.557 | - | 0.357 | did not dump |
| 2026-11-09 | OMH | 0.574 | 0.557 | **DUMP** | 0.494 | dumped |
| 2026-11-09 | NCPL | 0.250 | 0.557 | - | 0.212 | did not dump |
| 2026-11-09 | MODD | 0.147 | 0.557 | - | 0.143 | did not dump |
| 2026-11-09 | MF | 0.316 | 0.557 | - | 0.313 | did not dump |
| 2026-11-09 | JZ | 0.345 | 0.557 | - | 0.323 | did not dump |
| 2026-11-09 | INLF | 0.438 | 0.557 | - | 0.396 | did not dump |
| 2026-11-09 | GPUS | 0.304 | 0.557 | - | 0.285 | pending |
| 2026-11-09 | GFR | 0.160 | 0.557 | - | 0.151 | did not dump |
| 2026-11-09 | FJET | 0.245 | 0.557 | - | 0.227 | dumped |
| 2026-11-09 | FISN | 0.304 | 0.557 | - | 0.281 | dumped |
| 2026-11-09 | ESLA | 0.384 | 0.557 | - | 0.361 | did not dump |
| 2026-11-09 | DCTH | 0.243 | 0.557 | - | 0.170 | did not dump |
| 2026-11-09 | CVKD | 0.303 | 0.557 | - | 0.266 | did not dump |
| 2026-11-09 | CKX | 0.433 | 0.557 | - | 0.326 | did not dump |
| 2026-11-09 | AKBA | 0.244 | 0.557 | - | 0.218 | did not dump |
| 2026-11-06 | VSA | 0.349 | 0.557 | - | 0.168 | did not dump |
| 2026-11-06 | VIVK | 0.438 | 0.557 | - | 0.290 | dumped |
| 2026-11-06 | VAI | 0.291 | 0.557 | - | 0.145 | did not dump |
| 2026-11-06 | STAK | 0.383 | 0.557 | - | 0.202 | did not dump |
| 2026-11-06 | SNT | 0.326 | 0.557 | - | 0.158 | did not dump |
| 2026-11-06 | SMX | 0.395 | 0.557 | - | 0.228 | pending |
| 2026-11-06 | SKIN | 0.306 | 0.557 | - | 0.150 | did not dump |
| 2026-11-06 | SERV | 0.192 | 0.557 | - | 0.102 | did not dump |
| 2026-11-06 | SDA | 0.415 | 0.557 | - | 0.201 | pending |
| 2026-11-06 | RDGT | 0.318 | 0.557 | - | 0.142 | did not dump |
| 2026-11-06 | RCT | 0.448 | 0.557 | - | 0.253 | pending |
| 2026-11-06 | POM | 0.395 | 0.557 | - | 0.218 | dumped |
| 2026-11-06 | OPTU | 0.266 | 0.557 | - | 0.144 | did not dump |
| 2026-11-06 | OBX | 0.292 | 0.557 | - | 0.164 | did not dump |
| 2026-11-06 | MTVA | 0.285 | 0.557 | - | 0.137 | did not dump |
| 2026-11-06 | KRMN | 0.162 | 0.557 | - | 0.095 | did not dump |
| 2026-11-06 | KDK | 0.234 | 0.557 | - | 0.139 | did not dump |
| 2026-11-06 | INDI | 0.184 | 0.557 | - | 0.108 | did not dump |
| 2026-11-06 | HTCO | 0.362 | 0.557 | - | 0.188 | dumped |
| 2026-11-06 | HPAI | 0.459 | 0.557 | - | 0.228 | did not dump |
| 2026-11-06 | GOGO | 0.348 | 0.557 | - | 0.176 | did not dump |
| 2026-11-06 | GIBO | 0.265 | 0.557 | - | 0.139 | did not dump |
| 2026-11-06 | FROG | 0.150 | 0.557 | - | 0.083 | did not dump |
| 2026-11-06 | FLY | 0.269 | 0.557 | - | 0.144 | did not dump |
| 2026-11-06 | CIIT | 0.349 | 0.557 | - | 0.164 | did not dump |
| 2026-11-06 | CABR | 0.407 | 0.557 | - | 0.196 | did not dump |
| 2026-11-05 | ZNB | 0.505 | 0.557 | - | 0.221 | did not dump |
| 2026-11-05 | XXII | 0.675 | 0.557 | **DUMP** | 0.355 | dumped |
| 2026-11-05 | VXX | 0.329 | 0.557 | - | 0.112 | did not dump |
| 2026-11-05 | PLCE | 0.361 | 0.557 | - | 0.142 | pending |
| 2026-11-05 | LABT | 0.640 | 0.557 | **DUMP** | 0.333 | pending |
| 2026-11-05 | JDZG | 0.388 | 0.557 | - | 0.151 | dumped |
| 2026-11-05 | HTCR | 0.372 | 0.557 | - | 0.126 | dumped |
| 2026-11-05 | FLYE | 0.339 | 0.557 | - | 0.148 | did not dump |
| 2026-11-05 | DNUT | 0.363 | 0.557 | - | 0.130 | did not dump |
| 2026-11-05 | BDMD | 0.420 | 0.557 | - | 0.154 | pending |
| 2026-11-05 | APP | 0.256 | 0.557 | - | 0.087 | did not dump |
| 2026-11-05 | AMTX | 0.327 | 0.557 | - | 0.131 | did not dump |
| 2026-11-05 | AEHL | 0.655 | 0.557 | **DUMP** | 0.303 | dumped |
| 2026-10-30 | WHLR | 0.601 | 0.555 | **DUMP** | 0.623 | dumped |
| 2026-10-30 | SLGB | 0.378 | 0.555 | - | 0.519 | did not dump |
| 2026-10-30 | SGRX | 0.446 | 0.555 | - | 0.581 | did not dump |
| 2026-10-30 | ONEG | 0.516 | 0.555 | - | 0.609 | did not dump |
| 2026-10-30 | OMEX | 0.626 | 0.555 | **DUMP** | 0.700 | did not dump |
| 2026-10-30 | MASK | 0.521 | 0.555 | - | 0.631 | dumped |
| 2026-10-30 | GDYN | 0.333 | 0.555 | - | 0.466 | did not dump |
| 2026-10-30 | FMC | 0.255 | 0.555 | - | 0.382 | did not dump |
| 2026-10-30 | CHOW | 0.562 | 0.555 | **DUMP** | 0.681 | did not dump |
| 2026-10-30 | ATYR | 0.548 | 0.555 | - | 0.651 | did not dump |
| 2026-10-30 | ASUR | 0.301 | 0.555 | - | 0.430 | did not dump |
| 2026-10-29 | XCH | 0.336 | 0.555 | - | 0.507 | did not dump |
| 2026-10-29 | SGLY | 0.454 | 0.555 | - | 0.575 | pending |
| 2026-10-29 | PCLA | 0.479 | 0.555 | - | 0.599 | dumped |
| 2026-10-29 | NCPL | 0.303 | 0.555 | - | 0.423 | dumped |
| 2026-10-29 | KPLT | 0.336 | 0.555 | - | 0.498 | dumped |
| 2026-10-29 | JFIN | 0.342 | 0.555 | - | 0.499 | did not dump |
| 2026-10-29 | INLF | 0.740 | 0.555 | **DUMP** | 0.744 | dumped |
| 2026-10-29 | GKOS | 0.204 | 0.555 | - | 0.357 | did not dump |
| 2026-10-29 | BURU | 0.413 | 0.555 | - | 0.528 | dumped |
| 2026-10-29 | ADT | 0.177 | 0.555 | - | 0.384 | did not dump |

## Limits

- The bound treats events as independent; spikes cluster, so it is optimistic, and the realised rate is the check.
- History prices are survivor-only; the live record is the honest one.
- A shadow report: no order, no change to the frozen challenger.
