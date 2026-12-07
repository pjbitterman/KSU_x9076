# `de_kreise_census2021.csv`

One row per German NUTS-3 district (Kreis), 401 rows, NUTS 2021 codes. Joins to `de_kreise.geojson` on `nuts_id` at 401 of 401. No missing values.

| Column | Meaning | Source |
|---|---|---|
| `nuts_id` | NUTS-3 code, e.g. `DE300` (Berlin) | Eurostat |
| `name` | district name, as in the polygon file | GISCO |
| `pop_census_2021` | usual resident population, 2021 census reference date | Census 2021, `cens_21cob_r3` |
| `pct_foreign_born` | percent of residents born outside Germany | Census 2021, `cens_21cob_r3` (FOR / TOTAL) |
| `pct_renter_hh` | percent of private households that rent their dwelling | Census 2021, `cens_21hhct_r3` (RENT / TOTAL) |
| `pct_vacant_dwellings` | percent of conventional dwellings with no occupant | Census 2021, `cens_21dwob_r3` (DW_NOC / DW) |
| `pct_dwellings_pre1946` | percent of dwellings in buildings constructed before 1946 | Census 2021, `cens_21dwop_r3` ((Y_LT1919 + Y1919-1945) / TOTAL) |
| `median_age` | median age of the population, 1 January 2021, years | `demo_r_pjanind3` (MEDAGEPOP) |
| `pct_65_plus` | percent of the population aged 65 and over, 1 January 2021 | `demo_r_pjanind3` (PC_Y65_MAX) |
| `pop_density_2021` | official population density, people per km², 2021 | `demo_r_d3dens` |

Percentages are computed from Eurostat's published counts and rounded to two decimals. "Kreisfreie Stadt" and "Stadtkreis" in a name mean a city that is its own district.

Source: Eurostat, Census 2021 hub and regional statistics, retrieved 2 December 2026. © European Union, reuse permitted with attribution.
