# Waste Management: Bangladesh vs Sweden

**Question:** How do Bangladesh and Sweden differ in how they generate, collect and treat municipal waste, and what could narrow the gap?

**Status:** Analysis, charts and findings complete (December 2026).

## Key findings

- **Collection and records.** In the World Bank data, 100% of Sweden's municipal waste is recorded as collected, against 52% for Bangladesh. For Bangladesh, 94.75% of the waste is unaccounted for.
- **Waste per person (2012).** A person in Sweden generated about 1.24 kg per day, against an estimated 0.26 to 0.29 kg in Bangladesh. Sweden's figure is reported through a national system, and Bangladesh's is an estimate.
- **Sweden over time.** Waste per person stayed between 434 and 455 kg a year from 2010 to 2019. Eurostat flags series breaks in 2020 and 2024.
- **Bangladesh estimates.** The 2012 and 2021 World Bank values come from different studies, so they are not a trend.

The full findings and solution hypotheses are in [reports/findings_and_hypotheses.md](reports/findings_and_hypotheses.md).

## Data sources

- World Bank, What a Waste (country-level data)
- Eurostat, municipal waste by treatment (Sweden)

## Tools

Python, pandas, matplotlib, Jupyter, GitHub

## Setup

1. Clone the repo.
2. Create the environment: `py -m venv .venv`
3. Activate it (PowerShell): `./.venv/Scripts/Activate.ps1`
4. Install packages: `pip install -r requirements.txt`
5. Open `notebooks/waste_analysis.ipynb` and select the `.venv` kernel.

## Data notes

- The main comparison uses the World Bank's What a Waste 2.0 and Eurostat, with reference years that differ between sources. One extra Bangladesh value (2021) comes from What a Waste 3.0 and is shown separately (see `DATA_SOURCES.md`).
- "Unaccounted for" in the World Bank data is the part of the total that is not placed in any treatment category. The codebook notes open dumping as the most common disposal method in Bangladesh but reports no share, so it is a data gap and not a measured disposal route.
- The MIT licence in this repository covers the code and notebook only. Each data source keeps its own licence, listed in `DATA_SOURCES.md`.

## Charts

### Chart 1: Where municipal waste goes

![Horizontal stacked bars comparing waste treatment in Bangladesh and Sweden](charts/chart1_waste_treatment.png)

Sweden's waste is documented across treatment types: about 52.5% incineration, 32.5% recycling, 14.3% composting and digestion, and 0.7% landfill (Eurostat, 2012). For Bangladesh, 94.75% is unaccounted for in the World Bank data. The codebook notes open dumping as the most common disposal method but reports no share, so this is a data gap and not a measured disposal route. The reference years differ between the two sources.

### Chart 2: Waste per person per day

![Bar chart of municipal waste per person per day, Bangladesh and Sweden, 2012](charts/chart2_waste_per_person.png)

In 2012, a person in Sweden generated about 1.24 kg of municipal waste per day, against an estimated 0.26 to 0.29 kg in Bangladesh, roughly four to five times more. Sweden's figure is reported through a national system where nearly all waste is collected. Bangladesh's is an estimate from a study of four local authorities, and waste that is never collected is missing from any weighing.

### Chart 3: Sweden's waste per person, 2010 to 2024

![Line chart of Sweden's municipal waste per person per year with two marked breaks in the series](charts/chart3_sweden_trend.png)

Eurostat flags breaks in this series in 2020 and 2024, so the three parts of the line are not directly comparable. Changes across a break may reflect counting rules and not real changes in waste.

### Chart 4: Bangladesh estimates from two World Bank editions

![Dot chart of two World Bank estimates for Bangladesh, 2012 and 2021, with no line between them](charts/chart4_bangladesh_estimates.png)

The 2012 value comes from What a Waste 2.0 and the 2021 value from What a Waste 3.0. They rest on different studies and methods, so the difference between them is not a measured trend.

All data sources, licences and changes made are listed in [DATA_SOURCES.md](DATA_SOURCES.md).