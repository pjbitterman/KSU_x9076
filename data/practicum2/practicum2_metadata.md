# Practicum 2 data: `practicum2/`

Three data files and two documentation files for Practicum 2 (GEOG 49076/59076/79076), covering Germany's 401 NUTS-3 districts (Kreise). All three data files describe the same 401 districts and are meant to be used together. They do not share a coordinate reference system; each file's CRS is stated below exactly as it is stored.

| File | What it is | Format | CRS | Size |
|---|---|---|---|---|
| `de_kreise.geojson` | district boundaries, 401 polygons | GeoJSON | EPSG:3035 | 4.8 MB |
| `de_ghs_pop_2020_1km.tif` | 2020 population grid, people per cell, clipped around Germany | GeoTIFF, float32, 1 band | ESRI:54009 | 2.1 MB |
| `de_kreise_census2021.csv` | eight census and demographic variables, one row per district | CSV | none (table) | 28 kB |
| `de_kreise_census2021_dictionary.md` | column definitions for the CSV | Markdown | | |
| `practicum2_metadata.md` | this file | Markdown | | |

All three were built on 2 December 2026 from the public sources listed below. The raw downloads are not included.

## `de_kreise.geojson`

- **Source.** Eurostat GISCO, NUTS 2021 regions, 1:1 million scale, level 3, as published in EPSG:3035 (`NUTS_RG_01M_2021_3035_LEVL_3.geojson`).
- **Processing.** Filtered to Germany (`CNTR_CODE == "DE"`), 401 of the 1,514 European NUTS-3 regions. Attribute names lowercased and shortened; all other attributes dropped; sorted by `nuts_id`. Geometry is untouched: no simplification, no repair. All 401 polygons are valid.
- **Fields.** `nuts_id` (NUTS-3 code, e.g. `DE300`), `name` (district name as GISCO publishes it, with "Kreisfreie Stadt" or "Stadtkreis" appended for cities that are their own district), `name_latn` (the same name in Latin characters), `urbn_type` (Eurostat urban-rural typology: 1 urban, 2 intermediate, 3 rural), `mount_type` (mountain typology code), `coast_type` (coastal typology code).
- **CRS.** EPSG:3035, ETRS89-extended / LAEA Europe. Units are meters. This is an equal-area projection.
- **Join key.** `nuts_id` matches the census table 401 of 401. The `name` column is not a reliable join key.
- **License.** Administrative boundaries © EuroGeographics. Free for non-commercial use with that attribution, under GISCO's terms.

## `de_ghs_pop_2020_1km.tif`

- **Source.** European Commission Joint Research Centre, Global Human Settlement Layer, GHS-POP R2023A, epoch 2020, 1 km resolution, Mollweide (`GHS_POP_E2020_GLOBE_R2023A_54009_1000_V1_0`).
- **Processing.** Cropped from the global grid to the bounding box of the German districts plus 50 km on every side, so the window includes parts of Poland, Czechia, Austria, Switzerland, France, Luxembourg, Belgium, the Netherlands, and Denmark. Cast from float64 to float32 and compressed. Not reprojected and not resampled: the cells are the published cells.
- **Values.** Estimated number of residents in each 1 km cell for 2020, as a decimal. Cells with no estimate (sea, and the area outside the crop) hold the nodata value `-200`.
- **CRS.** ESRI:54009, World Mollweide. Units are meters. Cells are 1,000 m square. This is an equal-area projection, but it is not the same projection as the districts.
- **Extent.** 909 rows by 785 columns; 85,797 nodata cells.
- **License.** CC BY 4.0. Cite as: Schiavina M., Freire S., Carioli A., MacManus K. (2023). GHS-POP R2023A: GHS population grid multitemporal (1975-2030). European Commission, Joint Research Centre (JRC). doi:10.2905/2FF68A52-5B5B-4A22-8F40-C41DA8332CFE.

## `de_kreise_census2021.csv`

- **Source.** Eurostat dissemination API (SDMX-CSV). Census 2021 datasets `cens_21cob_r3` (population by country of birth), `cens_21hhct_r3` (households by tenure), `cens_21dwob_r3` (dwellings by occupancy), `cens_21dwop_r3` (dwellings by period of construction); regional demography datasets `demo_r_pjanind3` (population structure indicators) and `demo_r_d3dens` (population density).
- **Processing.** Filtered to German NUTS-3 codes and the 2021 reference year; totals across sex and age. Each percentage is the published count divided by its published total, times 100, rounded to two decimals. Codes follow the NUTS 2021 classification, the same as the polygon file. No missing values.
- **Fields.** Defined in `de_kreise_census2021_dictionary.md`. In brief: `nuts_id`, `name`, `pop_census_2021` (count), `pct_foreign_born`, `pct_renter_hh`, `pct_vacant_dwellings`, `pct_dwellings_pre1946`, `median_age` (years), `pct_65_plus`, `pop_density_2021` (people per km²).
- **Reference dates.** Census variables: Eurostat's 2021 census round. Germany's count in that round is the Zensus 2022, with a reference date of 15 May 2022, postponed a year by the pandemic. Median age, share aged 65 and over, and density: 1 January 2021.
- **License.** © European Union, Eurostat. Reuse permitted with attribution.

## Notes for use

- The three files are in three different states: two projected coordinate systems and one plain table. Check each file's CRS before combining them; do not assume that "projected" means "the same projection."
- The grid's nodata value is stored in the file and can be read from the raster's metadata.
- The grid is a 2020 model estimate; the census table is a 2021 enumeration. The two will not agree exactly, and the district boundaries do not follow the 1 km cell edges.
