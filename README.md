# PSX KSE-100 Market Analysis (Power BI)

An interactive 4-page Power BI dashboard analyzing the Pakistan Stock Exchange (KSE-100), 2010 to 2026.

It answers one question: **did the KSE-100 really grow, or did the Rupee just fall?**

## Dashboard Pages

### 1. Market Overview
KSE-100 index trend, latest value, year-on-year return, and the index in USD.

![Market Overview](images/1-market-overview.png)

### 2. Rupee vs Dollar
KSE-100 in PKR vs USD, USD/PKR exchange rate, and real return after inflation.

![Rupee vs Dollar](images/2-rupee-vs-dollar.png)

### 3. Economy Effect
How inflation and SBP policy rate moved the market, and yearly real return.

![Economy Effect](images/3-economy-effect.png)

### 4. Sectors & Companies
Top sectors by median CAGR, risk vs return scatter, and top stocks by growth, with Status and Sector slicers.

![Sectors and Companies](images/4-sectors-and-companies.png)

## Skills Used
- Data modeling (multiple related tables)
- DAX measures (time intelligence, real return, median, outlier-safe CAGR)
- Data cleaning and outlier handling
- Interactive design: slicers, page navigator, custom theme

## Files
- `PSX_KSE100_Analysis.pbix`: Power BI report (open with Power BI Desktop)
- `PSX_KSE100_Analysis.pdf`: PDF export of all 4 pages
- `PSX_Data/`: source data
- `PSX_Theme.json`: custom colour theme
- `images/`: dashboard screenshots
