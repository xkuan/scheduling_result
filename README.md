# Scheduling solutions and lower-bound certificates

The reference is the public benchmark snapshot of 17 October 2026 (UTC+8). The main study covers 376 JSP and 336 FJSP instances. The separate SDST-HUdata comparison uses the published bounds in the manuscript's setup-time table.

The local results include all available verified schedules and certificate-backed bounds that strictly improve the reference, across runs and projects. Results that merely match or fall short of values reported publicly before the snapshot date, but not yet entered in the records, are not counted. They are listed under [Results not counted](#results-not-counted). Each instance contributes at most one result per direction. The manuscript's main experiment uses a narrower set of runs.

Further results have appeared since the snapshot. To the best of our knowledge, most of the reported bounds remain best known or tied for best known. All counts here use the fixed reference.

## Snapshot and local results

| Problem | Open at snapshot | Lower UB | Higher LB | Both | Either | Gaps closed |
|---|---:|---:|---:|---:|---:|---:|
| JSP | 91 | 40 | 14 | 14 | 40 | 0 |
| FJSP | 59 | 30 | 11 | 7 | 34 | 10 |
| FJSP-SDST | 9 | 7 | 9 | 7 | 9 | 9 |
| Total | 159 | 77 | 34 | 28 | 83 | 19 |

A gap closes when our schedule meets a valid lower bound from the snapshot, from our own results, or from a public update after the snapshot. The last case applies to `behnke13` (224), `behnke36` (382), and `behnke53` (212). The schedule for `dct-short-1000-100000-1` reaches the lower bound, but its optimum was known by construction, so it is not counted as closed. A dash indicates no strict improvement in that direction.

## Files

The tables cover both archives. The main archive contains 80 schedules, of which 77 are counted above, and 34 lower-bound certificates. The separate supplement, `mk13-proof.zip`, contains the Mk13 lower-bound certificate and its model. Extract both archives into the same directory for the full collection.

- `UB/` contains machine orders and makespans. IDs start at zero. JSP operations follow job order, then route order. Flexible operations use the original operation IDs. SDST setups are anticipatory.
- `LB/` contains certificates excluding makespan LB − 1. JSP files contain integer tariffs. Flexible files contain replay parameters, load and conflict data, or a VIPR proof. SDST files partition the routing proof across numbered gzip files. Replay specifications require exhaustive verification. Checker software is omitted.

After extracting the supplement, to reconstruct the Mk13 proof, run `cat LB/fjsp/mk13/382.vipr.zst.* | zstd -dc > mk13.vipr` from the repository root.

## JSP

| Instance | Snapshot LB | Snapshot UB | Our LB | Our UB |
|---|---:|---:|---:|---:|
| `dct-short-1000-100000-1` | 600000 | 600019 | — | [600000](UB/jsp/dct-short-1000-100000-1.json) |
| `dmu20` | 3632 | 3699 | — | [3696](UB/jsp/dmu20.json) |
| `dmu61` | 5038 | 5166 | — | [5159](UB/jsp/dmu61.json) |
| `dmu66` | 5526 | 5692 | — | [5685](UB/jsp/dmu66.json) |
| `dmu67` | 5661 | 5774 | — | [5768](UB/jsp/dmu67.json) |
| `dmu68` | 5513 | 5749 | — | [5733](UB/jsp/dmu68.json) |
| `dmu70` | 5633 | 5868 | — | [5855](UB/jsp/dmu70.json) |
| `dmu71` | 6129 | 6206 | — | [6201](UB/jsp/dmu71.json) |
| `dmu73` | 6107 | 6132 | — | [6121](UB/jsp/dmu73.json) |
| `dmu75` | 6123 | 6186 | — | [6162](UB/jsp/dmu75.json) |
| `dmu76` | 6479 | 6708 | — | [6705](UB/jsp/dmu76.json) |
| `dmu77` | 6520 | 6739 | — | [6723](UB/jsp/dmu77.json) |
| `dmu78` | 6643 | 6744 | — | [6723](UB/jsp/dmu78.json) |
| `dmu79` | 6720 | 6899 | — | [6876](UB/jsp/dmu79.json) |
| `ta49js` | 1938 | 1960 | — | [1958](UB/jsp/ta49js.json) |
| `tai_100_100_1` | 62843 | 76926 | — | [75452](UB/jsp/tai_100_100_1.json) |
| `tai_100_100_2` | 62814 | 76613 | — | [75046](UB/jsp/tai_100_100_2.json) |
| `tai_100_100_3` | 61533 | 76607 | [61741](LB/jsp/tai_100_100_3.npz) | [75020](UB/jsp/tai_100_100_3.json) |
| `tai_100_100_4` | 64742 | 78604 | — | [76552](UB/jsp/tai_100_100_4.json) |
| `tai_100_100_5` | 61766 | 77297 | [62917](LB/jsp/tai_100_100_5.npz) | [75852](UB/jsp/tai_100_100_5.json) |
| `tai_100_100_6` | 61360 | 77258 | [62786](LB/jsp/tai_100_100_6.npz) | [75771](UB/jsp/tai_100_100_6.json) |
| `tai_100_100_7` | 64040 | 77670 | — | [76234](UB/jsp/tai_100_100_7.json) |
| `tai_100_100_8` | 63224 | 76956 | — | [76316](UB/jsp/tai_100_100_8.json) |
| `tai_100_100_9` | 62631 | 78219 | [63753](LB/jsp/tai_100_100_9.npz) | [76755](UB/jsp/tai_100_100_9.json) |
| `tai_100_100_10` | 64866 | 76869 | — | [75391](UB/jsp/tai_100_100_10.json) |
| `tai_100_1000_1` | 522298 | 533080 | — | [523822](UB/jsp/tai_100_1000_1.json) |
| `tai_100_1000_5` | 517728 | 529580 | — | [523714](UB/jsp/tai_100_1000_5.json) |
| `tai_100_1000_6` | 522907 | 534969 | — | [523440](UB/jsp/tai_100_1000_6.json) |
| `tai_100_1000_7` | 522537 | 534974 | — | [525027](UB/jsp/tai_100_1000_7.json) |
| `tai_100_1000_10` | 521766 | 529918 | — | [524163](UB/jsp/tai_100_1000_10.json) |
| `tai_1000_1000_1` | 549392 | 811195 | [563692](LB/jsp/tai_1000_1000_1.npz) | [795381](UB/jsp/tai_1000_1000_1.json) |
| `tai_1000_1000_2` | 549043 | 813044 | [563143](LB/jsp/tai_1000_1000_2.npz) | [795841](UB/jsp/tai_1000_1000_2.json) |
| `tai_1000_1000_3` | 552580 | 811269 | [564176](LB/jsp/tai_1000_1000_3.npz) | [796165](UB/jsp/tai_1000_1000_3.json) |
| `tai_1000_1000_4` | 547670 | 809549 | [563214](LB/jsp/tai_1000_1000_4.npz) | [793999](UB/jsp/tai_1000_1000_4.json) |
| `tai_1000_1000_5` | 545193 | 811467 | [563969](LB/jsp/tai_1000_1000_5.npz) | [796699](UB/jsp/tai_1000_1000_5.json) |
| `tai_1000_1000_6` | 547286 | 813117 | [562385](LB/jsp/tai_1000_1000_6.npz) | [793604](UB/jsp/tai_1000_1000_6.json) |
| `tai_1000_1000_7` | 545877 | 809043 | [563225](LB/jsp/tai_1000_1000_7.npz) | [795056](UB/jsp/tai_1000_1000_7.json) |
| `tai_1000_1000_8` | 549220 | 812442 | [563633](LB/jsp/tai_1000_1000_8.npz) | [796061](UB/jsp/tai_1000_1000_8.json) |
| `tai_1000_1000_9` | 543559 | 810111 | [562585](LB/jsp/tai_1000_1000_9.npz) | [795042](UB/jsp/tai_1000_1000_9.json) |
| `tai_1000_1000_10` | 549075 | 809421 | [561921](LB/jsp/tai_1000_1000_10.npz) | [793531](UB/jsp/tai_1000_1000_10.json) |

## FJSP

| Instance | Snapshot LB | Snapshot UB | Our LB | Our UB |
|---|---:|---:|---:|---:|
| `abz7_rdata` | 497 | 522 | [505](LB/fjsp/abz7_rdata.json) | [521](UB/fjsp/abz7_rdata.json) |
| `abz8_rdata` | 509 | 535 | [517](LB/fjsp/abz8_rdata.json) | — |
| `abz8_vdata` | 506 | 507 | — | [506](UB/fjsp/abz8_vdata.json) |
| `behnke11` | 223 | 228 | — | [226](UB/fjsp/behnke11.json) |
| `behnke12` | 213 | 219 | — | [215](UB/fjsp/behnke12.json) |
| `behnke13` | 223 | 229 | — | [224](UB/fjsp/behnke13.json) |
| `behnke14` | 221 | 230 | — | [226](UB/fjsp/behnke14.json) |
| `behnke15` | 219 | 228 | — | [224](UB/fjsp/behnke15.json) |
| `behnke16` | 391 | 412 | [393](LB/fjsp/behnke16.json) | [397](UB/fjsp/behnke16.json) |
| `behnke17` | 392 | 401 | — | [396](UB/fjsp/behnke17.json) |
| `behnke18` | 390 | 396 | [391](LB/fjsp/behnke18.json) | [393](UB/fjsp/behnke18.json) |
| `behnke19` | 395 | 400 | [396](LB/fjsp/behnke19.json) | [399](UB/fjsp/behnke19.json) |
| `behnke20` | 391 | 398 | [393](LB/fjsp/behnke20.json) | [396](UB/fjsp/behnke20.json) |
| `behnke34` | 219 | 223 | — | [219](UB/fjsp/behnke34.json) |
| `behnke35` | 211 | 214 | — | [213](UB/fjsp/behnke35.json) |
| `behnke36` | 381 | 388 | — | [382](UB/fjsp/behnke36.json) |
| `behnke37` | 387 | 391 | — | [387](UB/fjsp/behnke37.json) |
| `behnke39` | 384 | 389 | — | [384](UB/fjsp/behnke39.json) |
| `behnke53` | 211 | 215 | — | [212](UB/fjsp/behnke53.json) |
| `behnke55` | 221 | 223 | — | [221](UB/fjsp/behnke55.json) |
| `behnke56` | 384 | 390 | — | [384](UB/fjsp/behnke56.json) |
| `behnke57` | 385 | 390 | — | [387](UB/fjsp/behnke57.json) |
| `behnke58` | 392 | 397 | — | [392](UB/fjsp/behnke58.json) |
| `behnke59` | 392 | 398 | — | [394](UB/fjsp/behnke59.json) |
| `dpp11a` | 2019 | 2037 | [2020](LB/fjsp/dpp11a.json) | [2034](UB/fjsp/dpp11a.json) |
| `dpp12a` | 1969 | 1984 | [1970](LB/fjsp/dpp12a.json) | [1982](UB/fjsp/dpp12a.json) |
| `dpp13a` | 2206 | 2236 | — | [2227](UB/fjsp/dpp13a.json) |
| `dpp16a` | 2202 | 2231 | — | [2222](UB/fjsp/dpp16a.json) |
| `dpp18a` | 2057 | 2070 | — | [2068](UB/fjsp/dpp18a.json) |
| `la21_rdata` | 809 | 825 | [814](LB/fjsp/la21_rdata.json) | — |
| `la23_rdata` | 820 | 831 | [823](LB/fjsp/la23_rdata.json) | — |
| `la24_rdata` | 780 | 795 | [785](LB/fjsp/la24_rdata.json) | — |
| `la30_rdata` | 1068 | 1071 | — | [1070](UB/fjsp/la30_rdata.json) |
| `mk10` | 189 | 193 | — | [192](UB/fjsp/mk10.json) |

## FJSP-SDST

| Instance | Snapshot LB | Snapshot UB | Our LB | Our UB |
|---|---:|---:|---:|---:|
| `la06_sdst` | 864 | 945 | [943](LB/fjsp_sdst/la06_sdst/) | [943](UB/fjsp_sdst/la06_sdst.json) |
| `la07_sdst` | 762 | 902 | [893](LB/fjsp_sdst/la07_sdst/) | [893](UB/fjsp_sdst/la07_sdst.json) |
| `la08_sdst` | 845 | 940 | [937](LB/fjsp_sdst/la08_sdst/) | [937](UB/fjsp_sdst/la08_sdst.json) |
| `la09_sdst` | 878 | 984 | [984](LB/fjsp_sdst/la09_sdst/) | — |
| `la11_sdst` | 1104 | 1232 | [1216](LB/fjsp_sdst/la11_sdst/) | [1216](UB/fjsp_sdst/la11_sdst.json) |
| `la12_sdst` | 960 | 1062 | [1062](LB/fjsp_sdst/la12_sdst/) | — |
| `la13_sdst` | 1065 | 1172 | [1163](LB/fjsp_sdst/la13_sdst/) | [1163](UB/fjsp_sdst/la13_sdst.json) |
| `la14_sdst` | 1125 | 1234 | [1217](LB/fjsp_sdst/la14_sdst/) | [1217](UB/fjsp_sdst/la14_sdst.json) |
| `la15_sdst` | 1153 | 1258 | [1229](LB/fjsp_sdst/la15_sdst/) | [1229](UB/fjsp_sdst/la15_sdst.json) |

## Results not counted

These results improve the snapshot table, but values at least as good had been reported publicly before the snapshot date. Their files remain in the archives.

| Instance | Snapshot LB | Snapshot UB | Our LB | Our UB | Reason |
|---|---:|---:|---:|---:|---|
| `dmu16` | 3734 | 3750 | — | [3744](UB/jsp/dmu16.json) | The same makespan was reported publicly on 12 October 2026. |
| `behnke60` | 397 | 402 | — | [398](UB/fjsp/behnke60.json) | A schedule with makespan 397 was reported publicly on 12 October 2026. |
| `mk13` | 382 | 390 | 383 (supplement) | [383](UB/fjsp/mk13.json) | The optimum of 383 was reported publicly on 12 October 2026 and confirmed on 14 October. |
