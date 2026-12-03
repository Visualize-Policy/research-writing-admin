# Issue #19 — Global sources for the World map's metrics

**Issue:** https://github.com/Visualize-Policy/health-dashboard#62

Pick the exact data series (and years) for each World-map metric, compare OECD against WHO/World
Bank figures for a handful of countries, hand-collect coverage % and elective wait times into
`writing/019-world-data/hand_collected.csv`, and write plain-language descriptions of every metric.
Programming counterpart: wtdickens/health-dashboard#62.

---

1. SOURCE SPECIFICATION:
This table lists, for each of the seven map metrics, the exact data series or dataset, the years and countries it covers, the year recommended for the map, and the definition used.

| Metric | Source | Series Code | Years Available | Recommended Year | Countries Covered | Justification for Recommended Year | Definition |
|---|---|---|---|---|---|---|---|
| Life expectancy at birth | World Bank WDI | `SP.DYN.LE00.IN` | 1960–2024 | 2024 | 217 countries | Most recent data with widest range of countries | The average number of years a newborn is expected to live if mortality patterns at the time of its birth remain constant in the future. |
| Health spending per capita | World Bank WDI / WHO GHED | `SH.XPD.CHEX.PP.CD` | 2000–2024 | 2024 | 192 countries | Most recent data with widest range of countries | Current expenditures on health per capita expressed in international dollars at purchasing power parity. |
| Health spending % GDP | World Bank WDI / WHO GHED | `SH.XPD.CHEX.GD.ZS` | 2000–2024 | 2023 | 192 countries | Most recent data with widest range of countries | Current health expenditure as a percentage of GDP. |
| OOP spending % health spending | World Bank WDI / WHO GHED | `SH.XPD.OOPC.CH.ZS` | 2000–2024 | 2023 | 192 countries | Most recent data with widest range of countries | Household out-of-pocket payments as a percentage of current health expenditure. |
| UHC Service Coverage Index | World Bank WDI | `SH_UHC_SCI` | 2000–2023 | 2023 | 193 countries | Most recent data with widest range of countries | The UHC Service Coverage Index combines 14 tracer indicators of service coverage into a single summary measure for SDG Indicator 3.8.1. |
| Life expectancy at birth | World Bank WDI | `SP.DYN.LE00.IN` | 1960–2024 | 2024 | 217 countries | 2024 is the latest year in the series, with 217 countries. | The average number of years a newborn is expected to live if mortality patterns at the time of its birth remain constant in the future. |
| Health spending per capita | World Bank WDI / WHO GHED | `SH.XPD.CHEX.PP.CD` | 2000–2024 | 2023 | 192 countries | 2023 covers 192 countries, while 2024 only covers 22. | Current expenditures on health per capita expressed in international dollars at purchasing power parity. |
| Health spending % GDP | World Bank WDI / WHO GHED | `SH.XPD.CHEX.GD.ZS` | 2000–2024 | 2023 | 192 countries | 2023 covers 192 countries, while 2024 only covers 22. | Current health expenditure as a percentage of GDP. |
| OOP spending % health spending | World Bank WDI / WHO GHED | `SH.XPD.OOPC.CH.ZS` | 2000–2024 | 2023 | 192 countries | 2023 covers 192 countries, while 2024 only covers 22. | Household out-of-pocket payments as a percentage of current health expenditure. |
| UHC Service Coverage Index | World Bank WDI | `SH_UHC_SCI` | 2000–2023 | 2023 | 193 countries | 2023 covers 192 countries, while 2024 only covers 22. | The UHC Service Coverage Index combines 14 tracer indicators of service coverage into a single summary measure for SDG Indicator 3.8.1. |
| Population with health coverage (%) | OECD Health Statistics (OECD Data Explorer) for OECD countries. For non-OECD countries, national or international sources are chosen country by country. | `OECD.ELS.HD:DSD_HEALTH_PROT@DF_HEALTH_PROT(1.1)`, Public and primary voluntary health insurance | 1960–2024 | 2023 for the OECD database and, for non-OECD countries, the latest year available for each country | 42 countries in the OECD database | The 2024 OECD data do not include Japan. Therefore, 2023 is recommended to maintain coverage of Japan, which is one of the standard comparison countries for the US. | Share of the population covered by public health insurance or primary voluntary health insurance, meaning private insurance that individuals use as their main form of coverage. |
| Median wait for elective care (days) | OECD Health Statistics (OECD Data Explorer) for OECD countries. For non-OECD countries, national or international sources are chosen country by country. | `OECD.ELS.HD:DSD_HEALTH_PROC@DF_WAITING(1.1)` | 2000–2024 | 2023 for the OECD database and, for non-OECD countries, the latest year available for each country | 14 countries in the OECD database | OECD's 2023 covers 41 data points, while 2024 only covers 35 data points. For non-OECD countries, reporting years differ by country, so one shared year would leave gaps. | Median days from specialist assessment (being added to the waiting list) to treatment, for hip replacement, knee replacement, and cataract surgery. |


2. OECD DATASET IDS FOR THE MAP'S "OECD COUNTRIES" VIEW:
The map opens with a World Bank default view, but there is the option to switch to an "OECD countries, latest OECD data" view. The same three spending metrics from the World Bank are below, but from the OECD's database.

| Metric | OECD Dataset ID | Matches WDI Series | OECD Filter to Select |
|---|---|---|---|
| Health spending per person | `OECD.ELS.HD:DSD_SHA@DF_SHA(1.1)` | `SH.XPD.CHEX.PP.CD` | Unit = US dollars, PPP, per person; financing scheme = total |
| Health spending as % of GDP | `OECD.ELS.HD:DSD_SHA@DF_SHA(1.1)` | `SH.XPD.CHEX.GD.ZS` | Unit = Percentage of GDP; financing scheme = total |
| Out-of-pocket share of health spending | `OECD.ELS.HD:DSD_SHA@DF_SHA(1.1)` | `SH.XPD.OOPC.CH.ZS` | Unit = Percentage of expenditure on health; financing scheme = Household out-of-pocket payments |


3. OECD vs WHO/WORLD BANK COMPARISON TABLE:
This table compares the OECD's figures with the WHO/World Bank figures for ten countries in the same year (2023), for spending per person and spending as a % of GDP. Differences are OECD minus WDI/WHO, and percentages are shown to one decimal. Below the table, a short paragraph covers how large the differences are, which countries differ most, and why.

| Country | Year | OECD: Spending/person (USD PPP) | WDI/WHO: Spending/person (USD PPP) | Difference ($) | OECD: Spending/GDP (%) | WDI/WHO: Spending/GDP (%) | Difference (percentage points) | Notes |
|---|---:|---:|---:|---:|---:|---:|---:|---|
| United States | 2024 | $14,885 | $13,473 | $1,412 | 17.6 | 17 | 0.6 | |
| Canada | 2024 | $7,301 | $7,646 | –$345 | 11.5 | 11 | 0.5 | |
| United Kingdom | 2024 | $6,747 | $6,606 | $141 | 11.4 | 11 | 0.4 | |
| Japan | 2024 | $5,790 | $5,365 | $425 | 10.1 | 11 | -0.9 | |
| Switzerland | 2024 | $9,963 | $10,602 | –$639 | 11.6 | 12 | -0.4 | |
| Germany | 2024 | $9,365 | $8,826 | $539 | 12.7 | 12 | 0.7 | |
| France | 2024 | $7,367 | $6,868 | $499 | 11.4 | 12 | -0.6 | |
| Australia | 2024 | $7,469 | $7,691 | –$222 | 11.1 | 10 | 1.1 | |
| Netherlands | 2024 | $8,436 | $8,195 | $241 | 10.2 | 10 | 0.2 | |
| Sweden | 2024 | $7,871 | $7,770 | $101 | 10.9 | 11 | -0.1 | |
| United States | 2023 | $13,933 | $13,473 | $459 | 16.9 | 16.7 | 0.2 | |
| Canada | 2023 | $7,208 | $7,355 | –$147 | 11.4 | 11.2 | 0.2 | |
| United Kingdom | 2023 | $6,665 | $6,365 | $300 | 10.8 | 11.0 | -0.2 | |
| Japan | 2023 | $5,964 | $5,365 | $599 | 10.8 | 10.7 | 0.1 | |
| Switzerland | 2023 | $9,246 | $10,602 | – $1,356 | 11.2 | 11.7 | -0.5 | |
| Germany | 2023 | $8,927 | $8,306 | $621 | 11.6 | 11.7 | -0.1 | |
| France | 2023 | $7,165 | $6,719 | $446 | 11.3 | 11.5 | -0.2 | |
| Australia | 2023 | $7,574 | $7,691| – $117 | 10.4 | 10.4 | 0.0 | |
| Netherlands | 2023 | $8,151 | $7,727 | $424 | 10.0 | 9.8 | 0.2 | |
| Sweden | 2023 | $7,655 | $7,512 | $143 | 11.2 | 11.2 | 0.0 | |

FINDINGS: Once the years match, the two sources show similar data points. For health spending as a % of GDP, nine of the ten countries are within 0.2 percentage points of each other. Only Switzerland is further apart, with the OECD data point being 0.5 points lower than the one from WHO/World Bank. Meanwhile, for health spending per person, the differences are bigger. Canada, Australia and Sweden are within 2%. The US, UK, Netherlands, France and Germany differ by about 3% to 8%. Japan and Switzerland differ the most. The OECD figure is 11% higher for Japan and 13% lower for Switzerland. The two sources use the same framework, so most of the differences come from timing and revisions. The OECD publishes sooner and updates its numbers as new data come in. Dollars per person also depend on how each source converts currencies (PPP) and counts population. Japan is a good example. Its % of GDP differs by only 0.1 points, but its dollars per person differ by 11%, so the gap likely comes from the conversion and not from different spending totals. Switzerland probably has both revisions and conversion contributing.


4. MAP METRICS DESCRIPTION TABLE:
Each description says what the metric measures, what it does not measure, and one caution for comparing countries. This text feeds the map's notes and the methodology page.

| Metric | Explainer |
|---|---|
| Life expectancy at birth | It is an estimate for a baby born today if current death rates stayed the same. It is not how long today's older adults will live, and it says nothing about quality of life. |
| Health spending per person (PPP dollars) | It is the amount spent on health care for each person in a country in a year, including both government and private spending. The amounts are adjusted for differences in prices between countries (Purchasing Power Parity adjustment), so that a dollar buys about the same amount of goods and services everywhere. It does not show how good the care is or how healthy people are, and a higher number does not mean better care. |
| Health spending as % of GDP | It is the percentage of the economy that is spent on healthcare. Developed and developing countries can share the same percentage, but the actual amount spent can still vary. |
| Health spending as % of GDP | It is the percentage of the economy that is spent on healthcare. Developed and developing countries can share the same percentage, but the actual amount still varies as economies differ in size and wealth. |
| Out-of-pocket spending (% of health spending) | It is the share of a country's total health spending that is paid directly from households rather than from government budgets, private health insurance, or external aid. It does not show how much care people skip because they cannot afford it. |
| UHC service coverage index | It is a score from 0 to 100 that measures how well a country provides essential health services to its people. It is not the share of people who are insured. It is built from 14 indicators. |
| Population with health coverage (%) | It is the share of a given population that has public or private health insurance, or is eligible for essential healthcare services at any point within a specific time period. Health coverage refers to government/compulsory coverage data only. |
| Median wait for elective care (days) | It is the number of calendar days it takes for the middle patient (50th percentile) on an elective treatment waiting list to receive the scheduled care after assessment. |
| Purchasing Power Parity (USD) | It is an economic metric that measures the amount of foreign currency needed to purchase the same basket of goods and services that $1 USD would buy in the United States. |
| UHC service coverage index | It is a score from 0 to 100 that measures how well a country provides essential health services to its people. It is built from 14 indicators. It measures access to essential services, not the share of people who are insured. |
| Population with health coverage (%) | It is the share of a country's population covered by health insurance for a core set of essential services. This includes both government or compulsory coverage (such as national health services and mandatory insurance) and private insurance that people use as their main coverage. It does not show how good or affordable the care is, and countries define "covered" differently, so compare with caution. |
| Median wait for elective care (days) | It is the number of calendar days the middle patient waits, from specialist assessment (being added to the waiting list) to treatment, for three procedures: hip replacement, knee replacement, and cataract surgery. It does not include the wait to see a specialist in the first place. Some countries, including the U.S., do not report waiting-list data at all, so a country with no data does not mean a country with no wait. |


5. GLOSSARY TABLE:
Definitions of terms that the metrics used on the map heavily rely on.

| Term | Explainer |
|---|---|
| Purchasing Power Parity (USD) | An economic metric that measures the amount of foreign currency needed to purchase the same basket of goods and services that $1 USD would buy in the United States. |
| Gross Domestic Product | The total market value of all final goods and services produced within a country's borders during a specific period of time. |
