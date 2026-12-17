# Aviation Operational Intelligence

A Power BI capstone exploring 539,747 scheduled flights in the January 2025 Bureau of Transportation Statistics (BTS) dataset.

## Open the report

Download the [standalone Power BI report](Aviation%20Operational%20Intelligence%20-%20Conditions.pbix) and open it in Power BI Desktop. The January data is included. No refresh is needed for viewing.

For a refresh, extract [the source data](data/January2025.zip) to `C:\Data`. The standalone report retains its original local connection, so use **Change Source** to point it at the extracted CSV.

## Report pages

| Page | What it covers |
| --- | --- |
| Dashboard | Flight volume, punctuality and cancellations |
| Univariate Analysis | Delay distributions, distance and cancellation reasons |
| Bivariate Analysis | Arrival performance by airline, departure time and distance |
| Multivariate Analysis | Day and hour patterns, airport pairs and airline comparisons |
| Conditions | Flight classification, delay thresholds, missing values and rate definitions |
| Business Insights | Five findings, suggested actions and limitations |

## Open the editable project

Download and extract the repository. Keep the `.Report` and `.SemanticModel` folders beside the `.pbip` file. Open the PBIP in Power BI Desktop and select **Refresh** after configuring the CSV.

The project expects `C:\Data\Flight_Delays_January_2025_BTS.csv`. To use another location, choose **Transform data → Data source settings → Change Source**. Local caches and personal Power BI settings are excluded.

## Reading the results

Of 522,269 completed flights, 98,130 arrived at least 15 minutes late (18.79%). The cancellation rate uses all scheduled flights, including 16,312 cancellations (3.02%). Missing arrival delays stay blank.

These comparisons describe a single month. Route mix, carrier mix and seasonality may affect the results, and associations alone cannot establish causes.
