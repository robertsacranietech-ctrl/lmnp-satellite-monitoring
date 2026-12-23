# Lake Malawi National Park: AlphaEarth Foundations change baseline, 2017-2025

Annual change-intensity screening of Lake Malawi National Park (LMNP, UNESCO WHC 289) from the Google DeepMind AlphaEarth Foundations Satellite Embedding V1 dataset (64-D annual embeddings, 10 m pixels, 2017-2025).

The AlphaEarth Foundations Satellite Embedding dataset is produced by Google and Google DeepMind.
Licence: CC-BY 4.0.

![Lake Malawi National Park: where the land changed most, 2017 to 2025](maps/lmnp_alphaearth_change_2017_2025.svg)

Year-by-year view: [maps/lmnp_alphaearth_change_by_year.svg](maps/lmnp_alphaearth_change_by_year.svg)

## What you are looking at (in plain English)

**What the map shows.** Satellites photograph Lake Malawi National Park every year. Google DeepMind's AlphaEarth system turns each year's pictures into a kind of "fingerprint" for every 10 m x 10 m square of land (about the size of a small house plot). We compared the 2017 fingerprint with the 2025 fingerprint, square by square, and coloured the map by how different they are.

- **Soft green:** the land looks much the same as in 2017.
- **Yellow, orange and bright red:** the land looks very different from 2017. Orange and bright red are the biggest changes.
- **Numbered black-and-white circles (1 to 10):** the ten biggest clusters of change, with 1 the largest. Use the table on the map (or the links below) for their GPS points.
- **Sand colour:** land outside the park, not analysed. **Pale blue:** Lake Malawi, with a thin blue line for the shoreline. A small "Where in Malawi?" map in the corner shows where the park sits in the country.
- **Numbers on the edges of the map:** decimal latitude and longitude (for example -14.05 and 34.85), the same format Google Maps and phone navigation apps use.

**What is a "hotspot cluster"?** It is a patch of neighbouring squares that all changed a lot (in the top 1% of the park). We found 23 clusters, adding up to 59.6 hectares (1 hectare is a square of 100 m x 100 m, about 1.4 football pitches). The biggest is 13.11 hectares (about 18 football pitches) at -14.085294, 34.877597 ([open in Google Maps](https://www.google.com/maps?q=-14.085294,34.877597)). Together the 23 clusters cover about 83 football pitches. For most of the park the 2017-to-2025 change was small, but a low 2025 score does not always mean nothing happened (see the Nkhudzi Hills note below).

**Why can land change? Common causes in Malawi:**

- Cutting trees for charcoal, firewood or building poles
- Bushfires and burning
- New gardens and farmland creeping into protected land
- Seasonal changes in wetlands, dambos, river mouths and lake level (shorelines move between wet and dry years)
- New buildings, lodges, roads and paths
- Natural regrowth or tree planting, which also shows up as change

**Nkhudzi Hills: a low 2025 score can hide earlier change.** The year-by-year chart on the map shows that Nkhudzi Hills moved further from its 2017 state than the park as a whole in 2021 and 2022 (typical spot 0.0537 in 2022, against 0.0401 for the whole park). By 2025 fast-growing scrub, grass and bush had covered the cleared ground, which pulled the Nkhudzi score back down to 0.0213. A satellite snapshot at 10 m sees green vegetation returning, but it cannot tell young regrowth from the mature trees that were lost. This is a concrete example of why satellite screening must always be paired with local knowledge and checks on the ground.

**Important: this is an early-warning map, not proof.** It shows WHERE the land changed, not WHY. A bright spot is a reason to go and look, not evidence that anyone did something wrong. The satellite data has not been checked on the ground.

**How rangers, village committees and partners can use the GPS points.**

1. Open the table below, `data/lmnp_alphaearth_hotspots.csv` or the table on the map. Each row gives a latitude and longitude in decimal degrees, for example -14.085294, 34.877597. The minus sign means south of the equator.
2. Tap a link in the table to open the spot in Google Maps, or copy the two numbers (with the comma) and paste them into the Google Maps search box or any phone navigation app. You can also open `data/lmnp_alphaearth_hotspots.geojson` in QGIS or Google Earth to see the outlines.
3. Look at the place: is there new cutting, burning, farming, building or a shoreline shift? Take dated photos, note the GPS point, and who you spoke to.
4. Report what you find to the park management, so the cause is recorded and the map can be improved.

**The 10 biggest places to check first (tap a link to open Google Maps).** 1 hectare is about 1.4 football pitches.

| Place | GPS point (copy and paste into Google Maps) | Open in Google Maps | Size (ha) | About this many football pitches |
|---|---|---|---|---|
| 1 | -14.085294, 34.877597 | [Open map](https://www.google.com/maps?q=-14.085294,34.877597) | 13.11 | 18 |
| 2 | -14.062077, 34.907302 | [Open map](https://www.google.com/maps?q=-14.062077,34.907302) | 5.33 | 7 |
| 3 | -14.053815, 34.88488 | [Open map](https://www.google.com/maps?q=-14.053815,34.88488) | 5.29 | 7 |
| 4 | -14.059898, 34.854937 | [Open map](https://www.google.com/maps?q=-14.059898,34.854937) | 3.79 | 5 |
| 5 | -14.081771, 34.884304 | [Open map](https://www.google.com/maps?q=-14.081771,34.884304) | 3.54 | 5 |
| 6 | -14.013603, 34.866572 | [Open map](https://www.google.com/maps?q=-14.013603,34.866572) | 3.50 | 5 |
| 7 | -14.053624, 34.855001 | [Open map](https://www.google.com/maps?q=-14.053624,34.855001) | 3.27 | 5 |
| 8 | -14.052662, 34.851264 | [Open map](https://www.google.com/maps?q=-14.052662,34.851264) | 3.17 | 4 |
| 9 | -14.095513, 34.881694 | [Open map](https://www.google.com/maps?q=-14.095513,34.881694) | 2.56 | 4 |
| 10 | -14.013474, 34.862562 | [Open map](https://www.google.com/maps?q=-14.013474,34.862562) | 2.25 | 3 |

**Landmarks named on the map** (copy and paste into Google Maps):

| Place on the map | Latitude, longitude (copy and paste) | Open in Google Maps |
|---|---|---|
| Cape Maclear (Chembe) | -14.01659, 34.84926 | [Open map](https://www.google.com/maps?q=-14.01659,34.84926) |
| Monkey Bay | -14.08315, 34.91454 | [Open map](https://www.google.com/maps?q=-14.08315,34.91454) |
| Domwe Island | -13.9839, 34.83451 | [Open map](https://www.google.com/maps?q=-13.9839,34.83451) |
| Thumbi West | -14.01897, 34.81631 | [Open map](https://www.google.com/maps?q=-14.01897,34.81631) |

Nkhudzi Hills is labelled at the centre of the OSM Nkhudzi Hills and Spit outlines used in the analysis.

Base map and place names: land is shown in soft sand, Lake Malawi in pale blue. Natural Earth (public domain) supplies the country outlines, the Malawi-Zambia border (approximate) and the lake outline; the shoreline close to the park comes from a Sentinel-2 water mask (10 m, August 2026; contains modified Copernicus Sentinel data 2026). Place positions were checked against OpenStreetMap on 23 December 2026 (c) OpenStreetMap contributors, ODbL.

**Words used in the technical sections below.** "Change score" (also called cosine distance) is a number from 0 (identical) upwards (very different); in this park, scores above 0.131 are in the top 1%. "p95" and "p99" mean the level that the top 5% and top 1% of squares reach. "Embedding" means the 64-number fingerprint for each square.

## Headline numbers (technical)

- Area analysed: 8,708.39 ha (870,848 pixels at 10 m); valid pixels in all years: 870,848 (100%).
- Boundary: provisional composite (WDPA 10904 plus OSM supplements for UNESCO-listed islands). Treat as provisional.
- Metric: cosine distance between the yearly 64-number embeddings (the change score).
- 2017 vs 2025 whole-park change: median 0.0219, mean 0.0301, p95 0.0817, p99 0.1312.
- Area at or above the park p99: 87.09 ha (1.0% of pixels).
- Median change vs the 2017 embedding by year: 2018 0.0215, 2019 0.0174, 2020 0.0193, 2021 0.0324, 2022 0.0401 (peak), 2023 0.0333, 2024 0.0326, 2025 0.0219.
- Largest year-to-year median step: 2024-2025 (0.0285); smallest: 2022-2023 (0.0141).
- Hotspot clusters (top 1% of change, at least 0.5 ha): 23 clusters, 59.6 ha in total.
- Top cluster: 13.11 ha at -14.085294, 34.877597, mean change 0.192, largest yearly step 2017-2018. Next: 5.33 ha, 5.29 ha, 3.79 ha, 3.54 ha.
- Nkhudzi Hills (analysed 387.17 ha): typical change vs 2017 was 0.0435 in 2021 and 0.0537 in 2022 (above the whole-park 0.0324 and 0.0401 in those years), then fell to 0.0213 by 2025 as scrub and bush regrew. 2017-2025 median 0.0213, p99 0.0567; the 2025 snapshot understates the earlier spike. Nkhudzi Spit (27.24 ha): median 0.0211, p99 0.0417.

## Files in this repository

- maps/lmnp_alphaearth_change_2017_2025.svg: overview map of change 2017 to 2025.
- maps/lmnp_alphaearth_change_by_year.svg: year-by-year view.
- data/lmnp_alphaearth_hotspots.csv: ranked change clusters with GPS points (latitude, longitude in decimal degrees).
- data/lmnp_alphaearth_hotspots.geojson: the outlines of the same clusters, for QGIS, Google Earth or other mapping tools.

## Caveats

Indicative screening only. Annual embeddings are not ground-truthed, and a cluster is a candidate change zone, not confirmed clearing or encroachment. A high value can come from clearing, planting, flooding, fire, agriculture or sensor effects. Field checks are needed before drawing conclusions.

## Data sources and attribution

- **AlphaEarth Foundations Satellite Embedding dataset (V1, annual, 2017-2025):** produced by Google and Google DeepMind, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit "Google / Google DeepMind, AlphaEarth Foundations Satellite Embedding dataset". Reference: Brown, C. F. et al. (2025), "AlphaEarth Foundations: An embedding field model for accurate and efficient global mapping from sparse label data", arXiv:2507.22291. The maps and tables in this repository are our own derived change screening based on that dataset.
- **Natural Earth** (public domain): country outlines, the Malawi-Zambia border (approximate) and the Lake Malawi outline.
- **Copernicus Sentinel-2** (contains modified Copernicus Sentinel data 2026): the 10 m water mask used to draw the shoreline close to the park.
- **OpenStreetMap** (c) OpenStreetMap contributors, licensed under the [ODbL](https://www.openstreetmap.org/copyright): park boundary parts and place positions.
- Park boundaries are provisional (World Database on Protected Areas and OpenStreetMap) and are not an official survey.

## Contact

Robert Sacranie Tech, Monkey Bay, Lake Malawi. Email: robert.sacranie.tech@gmail.com
