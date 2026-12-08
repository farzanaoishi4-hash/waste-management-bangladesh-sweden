# Data dictionary

Columns kept for the analysis. The raw files in data/raw are not changed. Cleaning is done in the notebook and the cleaned files are saved in data/cleaned.

## World Bank What a Waste 2.0 (waste2_country_level_data.csv)

| Column | Meaning | Unit | Reference year (Bangladesh / Sweden) | Notes |
|---|---|---|---|---|
| iso3c | 3-letter country code | text | n/a | BGD, SWE |
| country_name | Country name | text | n/a | Used to match countries across files |
| income_id | World Bank income group | code | n/a | LMC = lower middle income, HIC = high income |
| gdp | GDP per person | unit and year not stated in the codebook | not stated | Context only, not used in calculations |
| total_msw_total_msw_generated_tons_year | Total municipal solid waste generated | tonnes per year | 2012 / 2019 | Bangladesh is an estimate (see DATA_SOURCES.md, note 5) |
| waste_collection_coverage_total_percent_of_waste | Share of waste that is collected | % | 2012 / 2015 | |
| composition_*_percent (8 columns: food_organic_waste, glass, metal, other, paper_cardboard, plastic, rubber_leather, yard_garden_green_waste) | Share of each material in the waste | % | 2012 / 2014 | Empty means not reported, not zero |
| waste_treatment_compost_percent | Share of waste composted | % | 2011 / 2015 | |
| waste_treatment_incineration_percent | Share of waste incinerated | % | no value / 2015 | Empty for Bangladesh |
| waste_treatment_landfill_unspecified_percent | Share of waste landfilled (type unspecified) | % | no value / 2015 | Empty for Bangladesh |
| waste_treatment_recycling_percent | Share of waste recycled | % | no value / 2015 | Empty for Bangladesh |
| waste_treatment_unaccounted_for_percent | Share of waste with no documented treatment | % | not stated in the codebook | A data gap, not a disposal method |

## Eurostat env_wasmun, Sweden (eurostat_env_wasmun_sweden.csv)

| Column | Meaning | Unit | Notes |
|---|---|---|---|
| wst_oper | Waste management operation | text label | 5 values: Waste generated, Recycling - material, Recycling - composting and digestion, Disposal - incineration (D10) and recovery - energy recovery (R1), Disposal - landfill and other (D1-D7, D12) |
| geo | Country | text | Sweden |
| TIME_PERIOD | Year | year | 2010 to 2024 |
| OBS_VALUE | Municipal waste | kg per person per year | |
|b = break in time series, e = estimated, be = both, empty = none|
Dropped Eurostat columns, because they hold one value only: DATAFLOW, LAST UPDATE, freq (Annual), unit (Kilograms per capita), CONF_STATUS (empty).

## OWID share of waste collected (owid_share_waste_collected.csv)

| Column | Meaning | Unit | Notes |
|---|---|---|---|
| Entity | Country | text | |
| Code | 3-letter country code | text | |
| Year | Year of the value | year | 2020 is a projection from 2016 data, not a measurement year |
| Share of total municipal solid waste collected | Share of waste that is collected | % | Based on the same What a Waste data as the World Bank file |


## Cleaned files (data/cleaned)

- waste_worldbank_clean.csv: World Bank values for Bangladesh and Sweden, one row per measurement (30 rows), with reference year and source. Empty value means not reported.
- waste_eurostat_sweden_clean.csv: Eurostat values for Sweden 2010 to 2024, one row per operation and year (75 rows), with quality flags and a period column (2010-2019 and 2020-2024, because of the break in the series).
- category_mapping.csv: how the World Bank and Eurostat treatment categories are matched to common names. Both files carry the common name in the column common_category.
- result_waste_per_person.csv: waste per person per day and share of waste collected for both countries. Bangladesh's per-person figures are estimates (see DATA_SOURCES.md, notes 5 and 6).
- result_treatment_shares.csv: share of waste by treatment, Bangladesh (World Bank 2011-2012) and Sweden (Eurostat 2012). Empty means not reported. For Bangladesh, 94.75% is "not documented", not a disposal method.
- `bangladesh_estimates_world_bank.csv`: two hand-entered World Bank estimates for Bangladesh (columns: reference_year, kg_per_person_per_day, upper_value, source, licence, note). Different studies, not a consistent series.