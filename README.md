# Country Data Analysis | Power BI

An interactive country-level analytics project built in Microsoft Power BI Desktop for the DEPI mini project. The report brings economic, demographic, health and infrastructure indicators together to support comparisons across countries and continents.

## Project overview

The goal is to explore how countries differ in economic output, trade, population and health indicators. The report provides an executive overview, focused analytical pages and a country-level detail view. Interactive slicers let readers narrow the report to relevant countries or groups.

## Report pages

| Page | What to explore |
| --- | --- |
| Executive Overview | Review headline indicators, compare countries and explore the geographic distribution using a filled map. |
| Economy & Trade | Compare economic and trade indicators through charts, cards and a detail table. |
| Health & Population | Explore population and health measures with comparisons and relationship charts. |
| Country Detail | Select a country to inspect its indicators in more detail. |
| Tooltip | Supplementary report page for contextual information. |

The report uses cards, bar and column charts, scatter charts, a filled map, tables, slicers and other visuals. The included custom themes provide a consistent color palette.

## Dataset

The cleaned CSV contains 238 country and territory records and indicators grouped into the following areas.

- **Economy and trade** — GDP, GDP per capita, growth, exports, imports, inflation and debt.
- **Population and health** — population, birth and death rates, life expectancy, fertility and health indicators.
- **Infrastructure and energy** — electricity, internet access, roads, railways and oil indicators.
- **Geography** — country, continent and area.

Some indicators have missing values. Interpret comparisons with this coverage in mind. The dataset is a snapshot and should not be treated as current official statistics.

## Repository files

| File | Purpose |
| --- | --- |
| [Country_Dashboard.pbix](Country_Dashboard.pbix) | Editable Power BI Desktop report and data model. |
| [Country Report Dashboard.pdf](Country%20Report%20Dashboard.pdf) | Static export for viewing without Power BI Desktop. |
| [Country_Data_Clean.csv](Country_Data_Clean.csv) | Cleaned country-level dataset. |
| [Country Data Comparison.csv](Country%20Data%20Comparison.csv) | Original comparison dataset included with the project. |
| [Country_Theme_v2.json](Country_Theme_v2.json) | Updated custom Power BI theme. |
| [Country_Theme.json](Country_Theme.json) | Earlier custom theme. |

## Getting started

1. Download the repository or the PBIX file and accompanying CSV files.
2. Open `Country_Dashboard.pbix` in Microsoft Power BI Desktop.
3. If a refresh asks for a source location, open **Transform data** and update the CSV source path to your local copy.
4. Use the report page tabs and slicers to explore the dashboard.
5. For a quick preview, open the PDF export.

To import a theme into a Power BI report, use **View → Themes → Browse for themes** and select one of the JSON files.

## Tools

- Microsoft Power BI Desktop
- Power Query for working with source data
- CSV datasets and JSON report themes

## Author

Abdelrahman Ahmed Abdelshafi
