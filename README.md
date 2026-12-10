# Waste Management: Bangladesh vs Sweden

**Question:** How do Bangladesh and Sweden differ in how they generate, collect and treat municipal waste, and what could narrow the gap?

**Status:** In progress (started 1 December 2026)

## Planned data sources
- World Bank, What a Waste (country-level data)
- Eurostat, municipal waste by treatment (Sweden)

## Planned tools
Python, pandas, matplotlib, Jupyter, GitHub


## Setup
1. Clone the repo.
2. Create the environment: `py -m venv .venv`
3. Activate it (PowerShell): `./.venv/Scripts/Activate.ps1`
4. Install packages: `pip install -r requirements.txt`
5. Open `notebooks/waste_analysis.ipynb` and select the `.venv` kernel.

## Data notes
- The main comparison uses the World Bank's What a Waste 2.0 and Eurostat, with reference years that differ between sources. One extra Bangladesh value (2021) comes from What a Waste 3.0 and is shown separately (see `DATA_SOURCES.md`).
- "Unaccounted for" waste in Bangladesh is a data gap, not a measured disposal method.

## Charts

### Chart 1: Where municipal waste goes

![Horizontal stacked bars comparing waste treatment in Bangladesh and Sweden](charts/chart1_waste_treatment.png)

Sweden's waste is documented across treatment types: about 52.5% incineration, 32.5% recycling, 14.3% composting and digestion, and 0.7% landfill (Eurostat, 2012). For Bangladesh, 94.75% is "not documented" in the World Bank data, which is a data gap and not a disposal method. The reference years differ between the two sources.

### Chart 2: Waste per person per day

![Bar chart of municipal waste per person per day, Bangladesh and Sweden, 2012](charts/chart2_waste_per_person.png)

In 2012, a person in Sweden generated about 1.24 kg of municipal waste per day, against an estimated 0.26 to 0.29 kg in Bangladesh, roughly four to five times more. Sweden's figure is measured. Bangladesh's is an estimate, and waste that is never collected cannot be weighed.

### Chart 3: Sweden's waste per person, 2010 to 2024

![Line chart of Sweden's municipal waste per person per year with two marked breaks in the series](charts/chart3_sweden_trend.png)

Eurostat flags breaks in this series in 2020 and 2024, so the three parts of the line are not directly comparable. Changes across a break may reflect counting rules and not real changes in waste.

### Chart 4: Bangladesh estimates from two World Bank editions

![Dot chart of two World Bank estimates for Bangladesh, 2012 and 2021, with no line between them](charts/chart4_bangladesh_estimates.png)

The 2012 value comes from What a Waste 2.0 and the 2021 value from What a Waste 3.0. They rest on different studies and methods, so the difference between them is not a measured trend.

All data sources, licences and changes made are listed in [DATA_SOURCES.md](DATA_SOURCES.md).