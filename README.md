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
- Figures come from the World Bank's What a Waste 2.0 and refer to different years for each country (see `DATA_SOURCES.md`).
- "Unaccounted for" waste in Bangladesh is a data gap, not a measured disposal method.