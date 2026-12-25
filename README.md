# Data Professional Survey Dashboard

An end-to-end Power BI project analysing a survey of 630 data professionals, taken in June 2022.

![Dashboard](Dashboard.png.png)

## Key findings

- **Pay:** Data Scientists have the highest average salary (about $93.8k), compared with about $55.3k for Data Analysts. Only 25 Data Scientists responded, so treat that figure with caution.
- **Languages:** Python is the favourite for 420 of 630 people (67%), followed by R with 101.
- **Job satisfaction:** people rate their salary 4.3 out of 10 and their work/life balance 5.7 out of 10.
- **Breaking into data:** 200 people found it difficult or very difficult, and 161 found it easy or very easy.

## How I cleaned the data (Power Query)

- Removed empty columns such as Browser, OS and City.
- Grouped free-text "Other" answers, reducing 83 job titles to 7, 43 languages to 6 and 98 countries to 5.
- Converted salary bands into numbers using the midpoint of each band (225k+ is counted as 225k).

## Tools

Power BI, Power Query, Excel

## Files

- `Dashboard.png.png`: picture of the dashboard
- `.pbix` file: the interactive report (open in Power BI Desktop)
- `.xlsx` file: the raw survey data
