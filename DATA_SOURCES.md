# Data sources and licences

## 1. World Bank: What a Waste 2.0 (country level)
- **Files:** `data/raw/waste2_country_level_data.csv` and `data/raw/waste2_country_level_codebook.csv` (originally `country_level_data.csv` and `country_level_codebook.csv`)
- **Publisher:** World Bank, "What a Waste" global database
- **Catalog page:** https://datacatalog.worldbank.org/search/dataset/0039597/what-a-waste-global-database
- **Edition:** 2.0 (2018). Values refer to different years per country; the codebook file gives the year and source for each value.
- **Licence:** Creative Commons Attribution 4.0 (CC BY 4.0) according to the World Bank Data Catalog, with the World Bank's additional terms
- **Downloaded:** 2026-12-02
- **Changes made:** None to the raw files. Cleaning is done in the notebook.
- **Note:** This project is not endorsed by the World Bank.

## 2. Our World in Data: share of municipal solid waste collected (not used)
- **Status:** Reviewed, then removed from the project. The raw files are no longer in the repository.
- **Page:** https://ourworldindata.org/grapher/share-waste-collected
- **Reason:** OWID says that data from third-party providers keeps the providers' own licence terms. This indicator combines World Bank data with figures from another study, and the licence for the combined dataset could not be confirmed. The project rule is that a source without a confirmed licence is not reused.
- **Use in the analysis:** It was only inspected in the notebook, and no chart or result file depends on it. Collection shares come from the World Bank What a Waste 2.0 data.

## 3. Eurostat: Municipal waste by waste management operations (Sweden)

- **File:** `data/raw/eurostat_env_wasmun_sweden.csv`
- **Dataset:** `env_wasmun`, Municipal waste by waste management operations
- **Publisher:** Eurostat (European Commission)
- **Selection:** Sweden; total waste generation, material recycling, composting and digestion, incineration (including energy recovery), landfill and other disposal; kilograms per capita; annual, 2010 to 2024.
- **Format:** SDMX-CSV 1.0. Eurostat delivered it as a .gz file, which was unpacked without changing the contents.
- **Downloaded:** 2026-12-03
- **Reuse:** Eurostat allows reuse with acknowledgement of the source. Changes made to the data must be stated.
- **Flags:** some years carry flag (b), a break in the time series. It is shown in the `OBS_FLAG` column.

## 4. World Bank: What a Waste 3.0 (Bangladesh, 2021 estimate)

- **Publisher:** World Bank Group
- **Used for:** one Bangladesh value, municipal waste per person per day, reference year 2021 (report Appendix A, Tables A.1 and A.2)
- **Licence:** report CC BY 3.0 IGO; online dataset CC BY 4.0
- **Cite as:** Cook, E., Ionkova, K., Bhada-Tata, P., Yadav, S. and van Woerden, F. (2026). What a Waste 3.0: Global Snapshot of Solid Waste Management toward Circularity until 2050. World Bank. https://hdl.handle.net/10986/44141
- **Changes made:** value entered by hand from the report table (30,472,833 tonnes per year, population 166,974 thousand, about 0.50 kg per person per day). Not endorsed by the World Bank.
- **Note:** news coverage quotes 0.52 kg for 2022. That is a projection and is not used.
- **Third-party content:** the World Bank compiles data from other bodies. The source behind the 0.5 figure should be checked in Table A.2 of the report.
Eurostat also flags a break in the 2024 total (flag b); the reason is not stated in the downloaded file.

## 5. Sources reviewed but not used

- Bangladesh Bureau of Statistics, slides at UN Statistics Division (EGES10, 2023): no licence or terms stated.
- Waste Concern, Bangladesh Waste Database 2021: no licence or terms stated.
- News articles (for example TBS News): used only to find leads, never as data.
- Rule for this project: a source with no stated licence is not reused in charts or data files.

## Data notes (comparability)
1. **Different reference years.** The codebook shows that Bangladesh's values come mainly from around 2011 to 2012, and Sweden's from around 2014 to 2019. This project compares the latest figures in What a Waste 2.0, not figures for the same year.

2. **"Unaccounted for" is a data gap.** For Bangladesh, most waste (94.75%) is classed as "unaccounted for" in this source. It means the waste is not recorded as composted, recycled, burned or landfilled. It does not prove a particular disposal method.

3. **Edition.** All World Bank figures used here are from What a Waste 2.0 (2018), not the newer 3.0.

4. Sweden's Eurostat figures and the World Bank What a Waste 2.0 figures use different definitions and reporting rules. Eurostat also changed its recycling reporting rules from reference year 2020, which can cause a break in the series (flag b). Eurostat also flags a break in the 2024 total (flag b); the reason is not stated in the downloaded file. Sweden's trend charts will mention both breaks.

5. **Bangladesh's total is an estimate.** The World Bank codebook cites a 2012 study by the Bangladesh Municipal Development Fund (BMDF) of four local authorities (Chittagong City Corporation, Rajshahi City Corporation, Rangpur Municipality and Patuakhali Municipality), with a rate of 0.29 kg per person per day. It is not a national measurement. The file's total works out to about 0.26 kg per person per day. Waste that is never collected is also missing from any weighing, so the true total may differ. Sweden's figures are reported through a national system where nearly all waste is collected.

6. The World Bank file contains a population count for each country, but the codebook does not state which year it refers to. It is not used in the analysis.
7. For Bangladesh's waste per person, the 2012 population (155,070,101) comes from World Bank World Development Indicators (SP.POP.TOTL), checked on 2026-12-08. Other World Bank releases give slightly different values for 2012 (for example 154,695,368 in a 2014 release).