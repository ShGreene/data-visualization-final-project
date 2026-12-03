# Have low-income countries caught up with high-income countries on maternal deaths?

An interactive D3.js line chart of maternal deaths per 100,000 live births from 1985 to 2020. It compares low-income and high-income countries, with the world average and every country shown for context.

**Live chart:** https://shgreene.github.io/data-visualization-final-project/

## How to run it locally

The page loads a CSV file, so it must be opened through a local web server. Double-clicking `index.html` will not load the data.

**Option 1: VS Code**
1. Open the project folder in VS Code.
2. Install the **Live Server** extension.
3. Right-click `index.html` and choose **Open with Live Server** (or click **Go Live** at the bottom right).

**Option 2: Terminal**
1. Open a terminal in the project folder.
2. Run `python3 -m http.server 8000`
3. Open http://localhost:8000 in a browser.

An internet connection is needed to load D3 from the jsDelivr CDN.

## Files

- `index.html`: the whole project (page layout, styles, and D3 chart code)
- `data/maternal-mortality-1985-2020.csv`: the cleaned data the chart uses
- `data/original/`: the original, unchanged downloads from Our World in Data

## How to use the chart

- **Number of deaths / Relative risk (log scale):** switch between the normal scale and the log scale.
- **Hover** over any line to see the country or group, its income group, and its value for that year.
- **Choose a country** from the dropdown to highlight its line.

## Data

**Maternal mortality:** UN Maternal Mortality Estimation Inter-Agency Group (WHO, UNICEF, UNFPA, World Bank Group, UN Population Division), *Trends in maternal mortality 2000 to 2020* (2023), via Our World in Data: https://ourworldindata.org/grapher/maternal-mortality

**Income groups:** World Bank (2026), World Bank Country and Lending Groups, via Our World in Data: https://ourworldindata.org/grapher/world-bank-income-groups

### Changes made to the data

1. Kept only the years 1985 to 2020. Before 1985, the dataset uses older reported figures that undercount deaths and create a false jump in 1985.
2. Kept the 189 countries plus three groups: low-income countries, high-income countries, and the world. Removed continents and middle-income group totals.
3. Renamed the columns to `entity, code, year, mmr, region, type` and rounded values to one decimal.
4. Added an `income` column with each country's World Bank income group from 2025 (the latest available). Mayotte uses its last group (2010). Réunion has no group.

## Libraries

- D3.js version 7 (https://d3js.org)

## Use of AI

Claude was used to help with some of the D3 code, and draft this README.
