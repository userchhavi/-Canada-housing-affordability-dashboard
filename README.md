# -Canada-housing-affordability-dashboard
 Power BI and Tableau dashboard on Canadian shelter costs, housing supply and a Canada vs US comparison, 2014 to 2025.
Canada Housing Affordability Dashboard
An interactive Power BI dashboard, with a Tableau companion chart, on shelter costs, housing supply and
a Canada vs United States comparison, 2014 to 2025. It was built for a university data visualization course
for a fictional client, the Prairie Policy Lab.
Key findings
•  Shelter costs in Canada rose 42.1% between 2014 and 2025 (index 100 to 142.1).
•  The rise was uneven: about +51% in Yukon and +49% in Manitoba, against about +32% in the
Northwest Territories and +33% in Prince Edward Island.
•  Housing starts alone do not explain the gap. Manitoba and Saskatchewan build at similar rates (about
5 starts per 1,000 people), but Manitoba's shelter costs rose about 49% against about 34%.
•  On the OECD price-to-income index (2015 = 100), Canada reached 130.2 in 2025 and the United
States 126.1.
What is in this repository
•  powerbi/: the dashboard, with Power Query steps, a star schema, DAX measures and a report-page
tooltip.
•  tableau/: a rebuild of the latest-year shelter cost ranking bar chart.
•  images/: screenshots of the dashboard, the data model and the Tableau chart.
Data sources
•  Statistics Canada, Table 18-10-0004-01, Consumer Price Index, monthly, not seasonally adjusted.
https://doi.org/10.25318/1810000401-eng
•  Statistics Canada, Table 34-10-0135-01, Canada Mortgage and Housing Corporation, housing starts,
under construction and completions, all areas, quarterly. https://doi.org/10.25318/3410013501-eng
•  Statistics Canada, Table 17-10-0005-01, Population estimates on July 1, by age and gender.
https://doi.org/10.25318/1710000501-eng
•  OECD, Analytical house price indicators (house price-to-income ratio), OECD Data Explorer.
https://data-explorer.oecd.org/
Statistics Canada data are used under the Statistics Canada Open Licence. OECD data are used under
the OECD Terms and Conditions with attribution. Data were retrieved between November 30 and
December 11, 2026.
Method in brief
•  Power Query: filtered, typed and cleaned each table; annual average of the monthly CPI rebased to
2014 = 100; quarterly housing starts summed to annual; blank rows removed; quality flags checked
(none present).
Page 1
Canada Housing Affordability Dashboard
•  Model: a star schema. DimGeography and DimYear relate to four fact tables (shelter CPI, housing
starts, population, price-to-income); all relationships are many-to-one with single-direction filtering.
•  DAX: explicit measures, including a shelter index (2014 = 100), shelter % change since 2014, housing
starts per 1,000 people, and a shelter gap versus Canada.
•  Visuals: KPI card, small-multiples line chart, ranked bar chart, scatter chart, OECD line chart and a
report-page tooltip, with year and place slicers.
Limitations
•  No shelter CPI is published for Nunavut, and the housing starts table has no territories.
•  Yukon and Northwest Territories CPI cover Whitehorse and Yellowknife only.
•  The OECD index uses 2015 as its base year. It shows how fast prices moved compared with incomes,
not how affordable housing is in absolute terms, so it is not on the same scale as the 2014-based
shelter index.
•  Only one peer country (the United States) is used.
•  The scatter chart shows association, not causation.
About this project
An academic exercise. The Prairie Policy Lab is a fictional client. It is not an official analysis and should
not be used for policy or financial decisions.
Author
Chhavi Chhavi
Page 2
Canada Housing Affordability Dashboard
