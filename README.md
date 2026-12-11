
# Automotive Supply Chain Resilience

## Project Overview

An end-to-end Business Intelligence project developed in Microsoft Power BI to analyze German automotive-parts sourcing dependencies, supply chain disruption scenarios, and supplier diversification opportunities.

The project combines historical international trade data with simulated supply chain disruption events to support strategic sourcing, supplier risk assessment, and supply chain resilience decisions.

## Business Objectives

- Analyze German automotive-parts import trends between 2019 and 2025.
- Identify geographical sourcing dependencies and supplier concentration.
- Compare disruption severity, financial losses, and recovery times.
- Assess differences between scenarios with and without backup suppliers.
- Identify macroregions requiring further supplier diversification assessment.
- Support data-driven supply chain risk management decisions.

## Data Sources

| Source | Description | Licence |
| --- | --- | --- |
| Destatis GENESIS – 51000-0012 | Historical German automotive-parts import data (WA8708, 2019–2025) | Data Licence Germany – Attribution 2.0 |
| Kaggle – Supply Chain Disruption and Recovery Dataset | Simulated supply chain disruption and recovery events, filtered for the automotive sector | CC0 1.0 Universal |
| Country Region Mapping | Classification of countries into geographical macroregions | See source documentation |

Historical trade data and simulated disruption events are analyzed together at the macroregional level while maintaining their distinct methodological purposes.

### Original Sources

- [Destatis – GENESIS-Online](https://www-genesis.destatis.de/datenbank/online/statistic/51000/table/51000-0012)
- [Kaggle – Supply Chain Disruption and Recovery Dataset](https://www.kaggle.com/datasets/likithagedipudi/supply-chain-disruption-and-recovery-dataset)

Further information on data preparation, licensing, attribution, and model relationships is available in the [Data Sources documentation](docs/data_sources.md).

## Dashboard Overview

### 1. Executive Overview

Provides a consolidated view of German automotive-parts imports, annual growth, sourcing concentration, and geographical import exposure.

Key indicators include:

- Total annual import value.
- Year-over-year import growth.
- Top three trading partners' share.
- Historical import trends.
- Macroregional sourcing distribution.

### 2. Sourcing Map

Analyzes sourcing dependencies across countries and macroregions, highlighting the geographical distribution and concentration of German automotive-parts imports.

Supports the identification of regions and trading partners requiring closer strategic sourcing assessment.

### 3. Disruption Risk

Explores simulated supply chain disruptions across multiple dimensions:

- Geographical macroregion.
- Disruption type.
- Disruption severity.
- Supplier tier.
- Financial impact.
- Recovery duration.

The dashboard supports comparative analysis of simulated disruption patterns and potential supply chain vulnerabilities.

### 4. Mitigation & Recovery

Compares recovery times and financial losses across simulated disruption scenarios with and without backup suppliers.

Interactive filters enable comparisons by macroregion, supplier tier, disruption cause, and severity.

The analysis supports the assessment of mitigation strategies while distinguishing descriptive associations from causal effects.

### 5. Strategic Priorities

Combines observed sourcing exposure with simulated recovery indicators to identify macroregions requiring further investigation.

The dashboard provides a starting point for evaluating alternative sourcing opportunities and supplier diversification priorities.

### 6. Regional Detail

An additional drill-through page enabling detailed regional analysis and supporting deeper exploration of sourcing exposure and simulated disruption indicators.

## Key Insights

- German automotive-parts imports reached approximately €44.65 billion in 2025.
- Import value increased by approximately 6.0% compared with 2024.
- The three largest trading partner countries accounted for 36.5% of total imports in 2025.
- Europe represents the dominant sourcing macroregion.
- Simulated disruption scenarios enable comparative analysis of recovery performance and financial exposure.
- Backup supplier availability can be investigated across disruption types, severity levels, and supplier tiers.
- Combining sourcing exposure with recovery indicators supports the prioritization of further supplier diversification assessments.

## Methodology

The project follows a structured Business Intelligence workflow:

1. Data collection from external sources.
2. Data cleaning and transformation using Power Query.
3. Country-to-region mapping.
4. Relational data modeling.
5. Development of calculated measures and KPIs using DAX.
6. Interactive dashboard design.
7. Comparative disruption and recovery analysis.
8. Strategic sourcing and resilience assessment.

## Data Model

The semantic model integrates two distinct fact tables:

- Imports: observed historical German automotive-parts trade data.
- Disruptions: simulated automotive supply chain disruption events.

The model uses Calendar, Country, and Region dimensions to support analytical filtering.

The Region dimension provides a common analytical level for comparing sourcing exposure and simulated disruption indicators.

Disconnected parameter tables support interactive recovery metric and threshold selection.

Further technical details are available in the [Data Sources documentation](docs/data_sources.md) and the [KPI and DAX Measure Inventory](docs/measures.md).

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX
- Relational Data Modeling
- CSV Data Processing
- Data Visualization
- Business Intelligence
- GitHub

## Report Preview

The complete dashboard report is available in PDF format for users who do not have Microsoft Power BI Desktop.

[View the complete Power BI report (PDF)](Automotive_Supply_Chain_Resilience.pdf)

For interactive exploration, download the original Power BI Desktop file:

[Download the Power BI report (.pbix)](Automotive_Supply_Chain_Resilience.pbix)

## Repository Structure

```
Automotive-Supply-Chain-Resilience/
├── Automotive.pbip
├── Automotive.Report/
├── Automotive.SemanticModel/
├── Automotive_Supply_Chain_Resilience.pbix
├── Automotive_Supply_Chain_Resilience.pdf
├── data/
│   ├── 51000-0012_1795296639958.csv
│   ├── Country_Region_Mapping.csv
│   └── supply_chain_disruption_recovery.csv
├── docs/
│   ├── data_sources.md
│   └── measures.md
├── README.md
└── .gitignore
```

## How to Open the Project

### Option 1 — View the PDF

Open Automotive_Supply_Chain_Resilience.pdf to review the dashboard pages without installing additional software.

### Option 2 — Explore the Interactive Report

1. Download Automotive_Supply_Chain_Resilience.pbix.
2. Open the file using a compatible version of Microsoft Power BI Desktop.
3. Explore the dashboards, filters, KPIs, and drill-through functionality.

### Option 3 — Explore the Power BI Project

1. Download or clone the complete repository.
2. Open Automotive.pbip using a compatible version of Microsoft Power BI Desktop.
3. Inspect the report definitions, semantic model, relationships, and DAX measures.
4. Update the local data source paths before refreshing the model.

## Data Refresh and Reproducibility

The data directory contains the analytical source files used in the project.

To refresh the model on another computer:

1. Open the report in Power BI Desktop.
2. Select Transform Data.
3. Update the local CSV paths using Data Source Settings or the Power Query Advanced Editor.
4. Preserve the expected file structure, column names, data types, delimiters, and encoding.
5. Apply the transformations and refresh the semantic model.
6. Validate row counts, date coverage, relationships, and KPI calculations.

The datasets represent a saved analytical snapshot. Newly downloaded historical trade data may contain revisions.

## Methodological Limitations

- The disruption dataset contains simulated events rather than observed historical disruptions.
- Simulated event frequencies do not represent actual disruption probabilities.
- Differences between scenarios with and without backup suppliers represent descriptive associations rather than causal effects.
- Historical trade data and simulated disruption events are compared at the macroregional level, not at the individual supplier level.
- The disruption dataset has no verified historical reporting period.
- Alternative sourcing opportunities require additional validation of supplier availability, production capacity, costs, quality, and operational feasibility.

The project is intended as an exploratory decision-support tool rather than a predictive supply chain risk model.

## Business Value

The project demonstrates how Business Intelligence can support supply chain and strategic sourcing decisions by:

- Improving visibility into geographical sourcing dependencies.
- Identifying potential concentration risks.
- Comparing simulated disruption and recovery performance.
- Supporting the assessment of backup supplier strategies.
- Prioritizing regions for further supplier diversification investigation.
- Translating complex datasets into actionable managerial insights.

## Documentation

- [Data Sources, Preparation and Licensing](docs/data_sources.md)
- [KPI and DAX Measure Inventory](docs/measures.md)

## Data Availability and Licensing

The original trade and disruption datasets are included in the repository to support transparency and reproducibility.

### Destatis

Data source: Statistisches Bundesamt (Destatis), GENESIS-Online, table 51000-0012, WA8708.

Licensed under the [Data Licence Germany – Attribution – Version 2.0](https://www.govdata.de/dl-de/by-2-0).

Own calculations and representation, including data transformations, currency unit conversion, geographical classification, and KPI calculations.

### Kaggle

Supply Chain Disruption and Recovery Dataset, published by likithagedipudi.

Licensed under [CC0 1.0 Universal – Public Domain](https://creativecommons.org/publicdomain/zero/1.0/).

The respective source licences remain applicable to the original datasets and the data embedded in the Power BI report.

## Author

**Federico Cattin**

MSc Management Engineering – Politecnico di Milano

Major in Industrial Management

Academic Business Intelligence Project – MCI Innsbruck, 2026

**Areas of interest:** Supply Chain Management, Industrial Management, Operations Management, Business Intelligence, Strategic Sourcing and Data Analytics.
