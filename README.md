
# Stocks vs. Real Estate: 98 Years of Inflation-Adjusted Growth

## Project Overview

A Python-based empirical analysis of the long-term performance of US large-cap stocks and US residential real estate between 1928 and 2025, based on Professor Aswath Damodaran's historical returns dataset.

The project focuses on inflation-adjusted wealth accumulation, the long-term contribution of reinvested dividends, and the importance of methodological consistency when comparing asset classes.

## Key Research Questions

- How has the purchasing power of USD 100 invested at the beginning of 1928 evolved over 98 years?
- How does inflation-adjusted stock price appreciation compare with residential real estate price appreciation?
- What has been the long-term contribution of reinvested dividends?
- How can methodological and computational risks be mitigated through programmatic data validation?

## Historical Performance Visualization

![Stocks vs. Real Estate – 98 Years of Inflation-Adjusted Growth](output/stocks_vs_real_estate_real_returns.png)

*Source: Aswath Damodaran, Historical Returns dataset (1928–2025). The S&P 500 real price-only series is derived from the original index levels and inflation data.*



## Key Findings

| Asset / Return Type | Initial Value | Final Real Value | Real CAGR |
|---|---:|---:|---:|
| S&P 500 – Total Return | $100 | $61,733.44 | 6.78% |
| S&P 500 – Price Return | $100 | Approx. $2,068 | 3.14% |
| US Residential Real Estate – Price Appreciation | $100 | $300.18 | 1.13% |

Period: 1928–2025 (98 years).

All values are inflation-adjusted and expressed in beginning-of-1928 US dollars.

The price-only stock and residential real estate series provide a more consistent comparison of historical asset price appreciation, as both exclude income distributions.

## Data Source

Aswath Damodaran – Historical Returns on Stocks, Bonds and Bills.

Dataset version: January 1, 2026.

[Original Dataset](https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/histretSP.html)

All underlying financial and inflation data originate from Damodaran's historical returns workbook.

No additional external datasets or estimated rental yields are introduced.

## Methodology

The analysis distinguishes between three historical data series:

1. S&P 500 Real Total Return, including reinvested dividends.
2. S&P 500 Real Price Return, excluding dividends.
3. US Residential Real Estate Real Price Appreciation, excluding rental income.

The first and third series are extracted directly from Damodaran's workbook.

The second series is derived from Damodaran's original year-end stock index levels and annual inflation rates, applying his inflation-adjustment methodology.

Long-term annualized performance is measured using the Compound Annual Growth Rate (CAGR), which is mathematically equivalent to Damodaran's Geometric Average Return over the same observation period.

## Data Validation

The notebook incorporates programmatic validation procedures covering:

- Historical data completeness and chronological consistency.
- Detection of missing and invalid numerical values.
- Verification of cumulative investment values.
- Alternative mathematical verification of the derived stock price-only series.
- Comparison of Python-calculated CAGRs against Damodaran's original Geometric Average Return figures.

These validation procedures are designed to mitigate computational and methodological risk.

They do not constitute an independent audit of the underlying historical dataset.

### External Cross-Validation

To further mitigate methodological and computational risk,
the derived S&P 500 inflation-adjusted price-only return
was cross-checked against external data sources.

#### Published External Results

History of Market reports an annualized real price-only
return of 3.14% for the S&P 500 over the same
98-year period (1928–2025).

[History of Market – Inflation-Adjusted S&P 500](https://historyofmarket.com/sp500/inflation-adjusted/)

#### Additional Cross-Check Using External Data

An alternative calculation was performed using historical
stock index levels and official US Consumer Price Index
(CPI-U) data.

| Input | Value | Source |
|---|---:|---|
| S&P 500 index, year-end 1927 | 17.66 | StatMuse |
| S&P 500 index, year-end 2025 | 6,845.50 | FRED |
| US CPI-U, December 1927 | 17.300 | FRED |
| US CPI-U, December 2025 | 324.054 | BLS |

The cumulative inflation-adjusted price-only investment
value was calculated as:

Real Final Value = 100 × (6845.50 / 17.66) × (17.300 / 324.054)

#### Validation Results

| Calculation | Final Real Value | Real CAGR |
|---|---:|---:|
| Original Damodaran-based calculation | $2,068.23 | 3.13937% |
| History of Market | — | 3.14% |
| External index and CPI cross-check | $2,069.39 | 3.13996% |

The difference between the two calculated cumulative
real investment values is approximately 0.056%.

All three approaches produce the same annualized
real price-only return when rounded to two decimal
places: 3.14%.

These results demonstrate numerical consistency across
data sources. However, the underlying historical data
may partially overlap, and this endpoint cross-check
does not constitute an independent audit of the entire
historical time series.

#### External Data Sources

- [History of Market – Inflation-Adjusted S&P 500](https://historyofmarket.com/sp500/inflation-adjusted/)
- [StatMuse – Historical S&P 500 Index Data](https://www.statmuse.com/money/ask/sandp-500-chart-1926-to-1927)
- [FRED – S&P 500 Index](https://fred.stlouisfed.org/data/SP500)
- [FRED – Consumer Price Index for All Urban Consumers](https://fred.stlouisfed.org/data/CPIAUCNS)
- [US Bureau of Labor Statistics – Historical CPI Data](https://www.bls.gov/regions/mid-atlantic/data/consumerpriceindexhistorical_us_table.htm)

The external cross-check supplements the original
programmatic validation procedures documented in the notebook.


## Full Project Documentation

The complete project documentation, including all Python code, methodological explanations, calculation procedures and validation steps, is available in two formats:

- [PDF Documentation](documentation/damodaran_asset_returns_final.pdf)
- [Markdown Documentation](documentation/damodaran_asset_returns_final.md)

The documentation provides a step-by-step guide to reproducing the entire analysis in Google Colab.


## Technology Stack

- Python
- Google Colab
- Pandas
- NumPy
- OpenPyXL
- Plotly
- Matplotlib

All charts are generated programmatically from numerical data rather than through generative AI image-generation techniques.

## Reproduce the Analysis

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/gombas-ds/damodaran-asset-returns/blob/main/damodaran_asset_returns.ipynb)

1. Download the January 2026 version of Damodaran's historical returns workbook.
2. Save or convert the workbook to `.xlsx` format if necessary.
3. Open the notebook in Google Colab.
4. Upload the Excel workbook when prompted.
5. Execute the notebook cells sequentially.
6. Review the validation results and generated visualizations.
7. Export and download the analytical outputs.

The notebook does not require access to your personal Google Drive files.

## Methodological Limitations

- Residential real estate returns exclude rental income.
- The stock price-only series excludes dividends.
- Total stock returns include reinvested dividends.
- Investor-specific taxes, transaction costs, management fees, property maintenance costs and leverage are excluded.
- The S&P 500 was introduced in 1957. Earlier observations are based on historical US large-cap stock indices compiled by Damodaran.
- Aggregate residential real estate price appreciation does not represent the performance of individual properties.
- Inflation-adjusted returns are not equivalent to net, after-tax investment returns.

Historical performance is not a guarantee of future returns.

## Author

László Gombás

Research interests:

- Fundamental Equity Analysis
- Data Science
- Data-Driven Decision-Making
- Investment Strategy
- Methodological Risk Mitigation
- AI-Assisted Financial Analysis

## Disclaimer

This project is intended for educational, analytical and research purposes only. It does not constitute investment advice or a recommendation to buy or sell any financial asset.
