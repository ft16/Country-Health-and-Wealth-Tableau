# Country Health and Wealth

An interactive Tableau dashboard and story comparing country level health and economic indicators. The views cover life expectancy, infant mortality, GDP per capita, HIV prevalence and population.

![Country health dashboard](images/dashboard.png)

## Findings

- GDP per capita and life expectancy move together in the cleaned data. Across 225 rows with positive values for both measures, Pearson's correlation is approximately 0.61.
- GDP per capita and infant mortality move in opposite directions across 225 comparable rows, with a correlation of approximately −0.59.
- The heatmap shows lower average life expectancy in the severe HIV band across the income groups with available data. The high income group has no displayed value in that band.

These are descriptive country comparisons. They do not establish that income or HIV prevalence alone causes the observed outcomes.

## Recommendations

- Use the map and scatterplot to identify countries whose health outcomes differ from peers at similar income levels.
- Review infant mortality and HIV indicators alongside local health system data before setting priorities.
- Confirm the source dates, definitions and missing values before using this dataset for current policy decisions.

## Project files

- `Country Health and Wealth.twb` contains the Tableau worksheets, dashboard and story.
- `CountryDataComparisonCleaned.csv` is the data file used by the workbook.
- `Country Data Comparison.csv` is the supplied original data file, delimited by semicolons.
- `images/` contains the dashboard and story screenshots.

## Open in Tableau

Download the repository and keep the workbook and cleaned CSV in the same folder. Open the TWB in Tableau Desktop. If Tableau asks for the data source, select `CountryDataComparisonCleaned.csv`.

The workbook treats zero as missing for GDP per capita, life expectancy and infant mortality. Its HIV band calculation also groups zero with missing values. The source may distinguish genuine zero values from missing values differently, so review this treatment before further analysis.

## Story views

![World map](images/worldmap.png)

![GDP and life expectancy scatterplot](images/scatterplot.png)

![Trend lines](images/trendlines.png)

![Population treemap](images/treemap.png)

![Income and HIV heatmap](images/heatmap.png)

![HIV prevalence ranking](images/barchart.png)

[Fady Tarek's portfolio](https://ft16.github.io/fadyportfolio/)
