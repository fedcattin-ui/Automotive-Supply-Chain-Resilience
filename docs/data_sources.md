
# Data Sources

This project combines observed German automotive-parts import data with simulated supply chain disruption and recovery events to support strategic sourcing and supply chain resilience analysis.

## 1. Observed Trade — Destatis

- **Provider:** Statistisches Bundesamt (Destatis), GENESIS-Online.
- **Source:** [GENESIS table 51000-0012](https://www-genesis.destatis.de/datenbank/online/statistic/51000/table/51000-0012).
- **Commodity:** WA8708 — Parts and accessories for motor vehicles.
- **Reporting period:** January 2019 – December 2025.
- **Frequency:** Monthly.
- **Original file:** `51000-0012_1795296639958.csv`.
- **Licence:** [Data Licence Germany – Attribution – Version 2.0](https://www.govdata.de/dl-de/by-2-0).

### Data Preparation

- Select import values expressed in thousands of EUR.
- Unpivot the twelve monthly columns.
- Convert German numeric formatting.
- Multiply values by 1,000 to obtain EUR.
- Treat missing values and hyphens as null rather than zero.
- Generate a first-of-month date field.
- Map partner countries to geographical macroregions.
- Check country-month uniqueness and geographical coverage.

### Attribution

Data source: Statistisches Bundesamt (Destatis), GENESIS-Online, table 51000-0012, WA8708.

Licensed under Data Licence Germany – Attribution – Version 2.0.

Own calculations and representation, including data transformations, currency unit conversion, geographical classification and KPI calculations.

[Destatis copyright and reuse conditions](https://www.destatis.de/DE/Service/Impressum/copyright-genesis-online.html).

## 2. Simulated Disruption Events — Kaggle

- **Dataset:** Supply Chain Disruption and Recovery Dataset.
- **Publisher:** likithagedipudi.
- **Source:** [Kaggle dataset](https://www.kaggle.com/datasets/likithagedipudi/supply-chain-disruption-and-recovery-dataset).
- **Original file:** `supply_chain_disruption_recovery.csv`.
- **Licence:** [CC0 1.0 Universal — Public Domain](https://creativecommons.org/publicdomain/zero/1.0/).
- **Original dataset size:** 100,000 simulated events.
- **Automotive subset:** Approximately 24,934 events, according to the companion-model documentation.

### Data Preparation

- Promote CSV headers.
- Filter the dataset to the Automotive industry.
- Assign appropriate numerical and Boolean data types.
- Classify backup supplier availability.
- Create 30-day recovery time intervals.
- Check disruption identifier uniqueness.
- Analyze disruption severity, supplier tier, recovery duration and financial losses.

### Methodological Considerations

The dataset contains simulated events rather than observed historical disruptions.

No event-date column is available. Therefore, the disruption dataset is not associated with a verified historical reporting period.

Event frequencies must not be interpreted as actual disruption probabilities. Differences between scenarios with and without backup suppliers represent descriptive associations rather than causal effects.

## 3. Country-to-Region Mapping

- **File:** `Country_Region_Mapping.csv`.
- **Purpose:** Map individual trading partner countries to consistent geographical macroregions.

The geographical classification enables comparative analysis between observed automotive import exposure and simulated regional disruption scenarios.

Unallocated territories remain included in national trade denominators but have no corresponding simulated disruption region.

## 4. Data Model and Relationships

The companion semantic model uses dimension-to-fact relationships with single-direction filtering.

| Dimension | Fact Table | Purpose |
| --- | --- | --- |
| Calendar.Date | Imports.Date | Monthly trade analysis |
| Country.CountryKey | Imports.CountryKey | Partner-country analysis |
| Region.Region | Imports.Region | Regional import exposure |
| Region.Region | Disruptions.supplier_region | Regional disruption analysis |

The Imports table uses Date and CountryKey as its analytical grain.

The Disruptions table uses disruption_id as its event identifier.

Calendar and Country dimensions do not filter the Disruptions table.

Recovery threshold and Recovery metric are disconnected parameter tables used for interactive analysis.

There is no direct fact-to-fact relationship between Imports and Disruptions.

## 5. Data Refresh and Reproducibility

To refresh the project on another computer:

1. Download or clone the repository.
2. Open the Power BI project in Power BI Desktop.
3. Select Transform Data.
4. Update the local CSV paths using Data Source Settings or the Power Query Advanced Editor.
5. Preserve the expected file structure, column names, data types, delimiters and encoding.
6. Apply the transformations and refresh the semantic model.
7. Validate row counts, date coverage, relationships and KPI calculations.

The original datasets represent a saved analytical snapshot. Newly downloaded Destatis data may contain historical revisions.

The documented transformations and row counts should be validated after refreshing the project.

## 6. Licensing and Redistribution

The Destatis dataset permits redistribution and modification under Data Licence Germany – Attribution – Version 2.0, subject to the applicable attribution requirements.

The Kaggle disruption dataset is distributed under CC0 1.0 Universal, permitting reuse and redistribution.

The respective source licences remain applicable to the original datasets and data embedded in the Power BI report.

The combined analysis, visualizations and KPI calculations were developed for academic and portfolio purposes.

