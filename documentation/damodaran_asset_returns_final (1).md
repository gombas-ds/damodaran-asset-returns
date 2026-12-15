# Stocks vs. Real Estate: 98 Years of Inflation-Adjusted Growth

## Reproducible Data Science Project — Google Colab / Python

**Analysis period:** 1928–2025 | **Source version:** January 1, 2026  
**Primary source:** Aswath Damodaran, Historical Returns on Stocks, Bonds and Bills  
https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/histretSP.html

This notebook compares the purchasing power of a hypothetical USD 100 investment at the beginning of 1928 using three cumulative real-value series: US large-cap stocks with reinvested dividends, US large-cap stock prices excluding dividends, and US residential real estate prices excluding rental income. Two series are extracted directly from Damodaran's workbook; the price-only stock series is derived from his original index and inflation data.

## 00 — Project Setup

Keep the notebook and original workbook in Google Drive if desired, with the following structure:

```text
My Drive/
  Colab Notebooks/
    damodaran_asset_returns/
      damodaran_asset_returns.ipynb
      data/
        histretSP_02.xlsx
      output/
```

The notebook belongs in the project root, not in `output`. The original workbook remains unchanged in `data`. Create a new notebook in Google Colab and name it `damodaran_asset_returns.ipynb`. For each numbered step below, create a text cell for the heading/explanation and a separate code cell for the Python block. Run the cells in order.

**Final input workflow:** Direct file upload from your computer into the Colab runtime replaces Google Drive mounting because the mount failed during setup. No broad Drive permissions are required. The notebook itself can remain saved in Drive. Runtime files are temporary: upload the workbook again when starting a fresh runtime, and download the generated outputs before disconnecting. Copy the downloaded outputs to the project `output` folder manually.

## 01 — Import Libraries

Import the libraries for reading the workbook, numerical analysis, validation, visualization, and exporting results.

```python
import pandas as pd
import numpy as np
import openpyxl
import matplotlib.pyplot as plt
import matplotlib.ticker as mticker
import plotly.graph_objects as go
from pathlib import Path
from IPython.display import display

print("Libraries successfully imported.")
```

## 02 — Upload Excel File

Upload `histretSP_02.xlsx` from your local computer using the file picker. Upload only the intended workbook. This step does not mount Google Drive.

```python
from google.colab import files

uploaded = files.upload()
assert len(uploaded) == 1, "Upload exactly one Excel workbook."
```

## 03 — Define Project Paths

The input and output files are stored in the temporary Colab runtime. Create a separate output directory and verify the input file.

```python
PROJECT_PATH = Path('/content')
EXCEL_FILE = PROJECT_PATH / next(iter(uploaded))
OUTPUT_PATH = PROJECT_PATH / 'output'
OUTPUT_PATH.mkdir(parents=True, exist_ok=True)

assert EXCEL_FILE.suffix.lower() == '.xlsx', 'An .xlsx workbook is required.'
assert EXCEL_FILE.is_file(), f'File not found: {EXCEL_FILE}'
print('Excel file found:', EXCEL_FILE.exists())
print('Excel file:', EXCEL_FILE)
print('Output directory:', OUTPUT_PATH)
```

Expected: `Excel file found: True`.

## 04 — Data Loading & Inspection

Open the workbook using its cached calculated values. `data_only=True` reads stored formula results, not formulas, and does not recalculate Excel formulas. The second workbook handle reads formulas for inspection only. Neither handle modifies the source file.

```python
workbook = openpyxl.load_workbook(EXCEL_FILE, data_only=True)
formula_workbook = openpyxl.load_workbook(EXCEL_FILE, data_only=False)

print('Available worksheets:')
for i, sheet in enumerate(workbook.sheetnames, start=1):
    print(f'{i:02d}. {sheet}')

returns_sheet = workbook['Returns by year']
raw_sheet = workbook['S&P 500 & Raw Data']
formula_sheet = formula_workbook['Returns by year']

print('Dataset update:', returns_sheet['B1'].value)
for cell in ['B20', 'G20', 'U20', 'V20', 'AA20', 'AC20', 'AH20']:
    print(cell, returns_sheet[cell].value)
```

The two principal sheets are `Returns by year` and `S&P 500 & Raw Data`. Cell references in this notebook are specific to the January 1, 2026 workbook and must be reviewed if a newer version is used.

## 05 — Original Data Extraction

| Worksheet | Range | Description |
|---|---|---|
| Returns by year | A21:A118 | Calendar year |
| Returns by year | B21:B118 | Nominal stock total return |
| Returns by year | G21:G118 | Nominal residential real estate price return |
| Returns by year | I21:I118 | Cumulative nominal stock total value |
| Returns by year | N21:N118 | Cumulative nominal home price value |
| Returns by year | U21:U118 | Annual inflation |
| Returns by year | V21:V118 | Annual real stock total return |
| Returns by year | AA21:AA118 | Annual real home price return |
| Returns by year | AC21:AC118 | Cumulative real stock total value |
| Returns by year | AH21:AH118 | Cumulative real home price value |

The AC and AH values are copied unchanged. Nominal values and annual returns are retained as additional validation references.

```python
column_map = {
    'Year': 'A',
    'Inflation': 'U',
    'SP500_Real_Total_Value': 'AC',
    'Real_Estate_Real_Value': 'AH',
    'SP500_Nominal_Total_Return': 'B',
    'Real_Estate_Nominal_Return': 'G',
    'SP500_Nominal_Total_Value': 'I',
    'Real_Estate_Nominal_Value': 'N',
    'SP500_Real_Total_Return': 'V',
    'Real_Estate_Real_Return': 'AA',
}

records = [
    {name: returns_sheet[f'{col}{row}'].value
     for name, col in column_map.items()}
    for row in range(21, 119)
]

df = pd.DataFrame(records)
for col in df.columns:
    df[col] = pd.to_numeric(df[col], errors='raise')

assert df['Year'].tolist() == list(range(1928, 2026))
display(df.head())
display(df.tail())
print('Number of observations:', len(df))
```

Expected: 98 annual observations.

## 06 — S&P 500 Price Data Extraction

The year-end stock index levels appear in column B of `S&P 500 & Raw Data`; column C contains dividends separately. The year-end 1927 index level is required as the beginning-of-1928 baseline.

```python
price_records = [
    {'Year': raw_sheet[f'A{row}'].value,
     'SP500_Index': raw_sheet[f'B{row}'].value}
    for row in range(3, 102)
]

df_prices = pd.DataFrame(price_records)
for col in df_prices.columns:
    df_prices[col] = pd.to_numeric(df_prices[col], errors='raise')

assert df_prices['Year'].tolist() == list(range(1927, 2026))
assert np.isfinite(df_prices['SP500_Index']).all()
assert (df_prices['SP500_Index'] > 0).all()

display(df_prices.head())
display(df_prices.tail())
print('Number of index observations:', len(df_prices))
```

Expected: 99 observations; B3 = 17.66 (1927), B4 = 24.35 (1928), B101 = 6845.50 (2025).

## 07 — S&P 500 Real Price Return Calculation

This is the only additional cumulative series not directly reported in the source workbook. Calculate annual nominal price return from consecutive year-end index levels, apply Damodaran's inflation correction, and compound the real returns from USD 100.

- Nominal price return: `P_t / P_(t-1) - 1`
- Real price return: `(1 + nominal price return) / (1 + inflation) - 1`
- Cumulative real value: `100 × cumulative product of (1 + real price return)`

```python
INITIAL_VALUE = 100.0

# Nominal annual price return; 1927 is the baseline, not a return year.
df_prices['SP500_Nominal_Price_Return'] = (
    df_prices['SP500_Index'].pct_change(fill_method=None)
)

# Rebuild from the extracted source records to make this cell rerunnable.
df = pd.DataFrame(records)
for col in df.columns:
    df[col] = pd.to_numeric(df[col], errors='raise')

df = df.merge(df_prices, on='Year', how='left', validate='one_to_one')
assert np.isfinite(df['Inflation']).all()
assert (1 + df['Inflation'] > 0).all()

df['SP500_Real_Price_Return'] = (
    (1 + df['SP500_Nominal_Price_Return']) / (1 + df['Inflation']) - 1
)
df['SP500_Real_Price_Value'] = (
    INITIAL_VALUE * (1 + df['SP500_Real_Price_Return']).cumprod()
)

display(df.head())
display(df.tail())
```

## 08 — Data Validation

Validate dates, completeness, positivity, the source's final values and the derived series. In addition to the earlier endpoint check, verify the original real-value series and the derived price-only series for every year using independent calculation paths. These checks verify computational consistency, not the historical source data themselves.

```python
series = [
    'SP500_Real_Total_Value',
    'SP500_Real_Price_Value',
    'Real_Estate_Real_Value',
]

assert df['Year'].tolist() == list(range(1928, 2026))
assert np.isfinite(df.select_dtypes(include='number')).all().all()
assert (df[series] > 0).all().all()

# Version-specific endpoint checks, in dollars rounded to cents.
assert np.isclose(df[series[0]].iloc[-1], 61733.44, atol=0.005, rtol=0)
assert np.isclose(df[series[2]].iloc[-1], 300.18, atol=0.005, rtol=0)

# Verify Damodaran's annual real returns and cumulative values.
for nominal, real, value, nominal_value in [
    ('SP500_Nominal_Total_Return', 'SP500_Real_Total_Return',
     series[0], 'SP500_Nominal_Total_Value'),
    ('Real_Estate_Nominal_Return', 'Real_Estate_Real_Return',
     series[2], 'Real_Estate_Nominal_Value'),
]:
    recomputed_real = (1 + df[nominal]) / (1 + df['Inflation']) - 1
    np.testing.assert_allclose(df[real], recomputed_real, rtol=1e-10, atol=1e-10)
    np.testing.assert_allclose(df[value], INITIAL_VALUE * (1 + df[real]).cumprod(),
                               rtol=1e-10, atol=1e-8)
    np.testing.assert_allclose(df[value], df[nominal_value] / (1 + df['Inflation']).cumprod(),
                               rtol=1e-10, atol=1e-8)

# Alternative calculation for every year of the price-only series.
base_index = df_prices.loc[df_prices['Year'] == 1927, 'SP500_Index'].iloc[0]
price_growth = df['SP500_Index'] / base_index
inflation_factor = (1 + df['Inflation']).cumprod()
control_series = INITIAL_VALUE * price_growth / inflation_factor
np.testing.assert_allclose(df[series[1]], control_series, rtol=1e-10, atol=1e-8)
control_value = control_series.iloc[-1]

print('All validation checks passed.')
print(f'Verified price-only final value: ${control_value:,.2f}')
```

Expected: `Verified price-only final value: $2,068.23`.

## 09 — CAGR Calculation

The compound annual growth rate (CAGR) is equivalent to the geometric average return over the same period for consistently compounded returns. It measures the annualized growth of the initial value, unlike the arithmetic mean of annual returns.

`CAGR = (Final Value / Initial Value) ** (1 / Number of Years) - 1`

```python
N_YEARS = len(df)
assert N_YEARS == 98

labels = [
    'S&P 500 – Total Return',
    'S&P 500 – Price Return',
    'US Residential Real Estate – Price Appreciation',
]

summary = pd.DataFrame({
    'Asset': labels,
    'Initial Value': INITIAL_VALUE,
    'Final Real Value': df[series].iloc[-1].to_numpy(),
})
summary['Real CAGR (%)'] = (
    (summary['Final Real Value'] / INITIAL_VALUE) ** (1 / N_YEARS) - 1
) * 100
summary['Purchasing Power Multiple'] = summary['Final Real Value'] / INITIAL_VALUE

display(summary.round(2))
```

Expected results for the supplied workbook:

| Asset series | Final real value | Real CAGR | Purchasing power multiple |
|---|---:|---:|---:|
| S&P 500 total return | $61,733.44 | 6.78% | 617.33× |
| S&P 500 price return | $2,068.23 | 3.14% | 20.68× |
| US residential real estate price appreciation | $300.18 | 1.13% | 3.00× |

## 09.1 — CAGR Validation Against Damodaran's Original Results

The original geometric real returns are in V126 and AA126 of `Returns by year`. Compare the Python results to those exact cells, not the nominal CAGRs in B126 and G126. The derived real price-only series has no directly reported CAGR benchmark; its alternative calculation was validated in Step 08.

```python
print('Original Excel formulas:')
for cell in ['V126', 'AA126']:
    print(cell, formula_sheet[cell].value)

validation = pd.DataFrame({
    'Asset': [labels[0], labels[2]],
    'Excel Cell': ['V126', 'AA126'],
    'Damodaran CAGR (%)': [
        returns_sheet['V126'].value * 100,
        returns_sheet['AA126'].value * 100,
    ],
    'Python CAGR (%)': summary.loc[[0, 2], 'Real CAGR (%)'].to_numpy(),
})
validation['Difference (pp)'] = (
    validation['Python CAGR (%)'] - validation['Damodaran CAGR (%)']
)
validation['Match'] = np.isclose(
    validation['Python CAGR (%)'], validation['Damodaran CAGR (%)'],
    atol=1e-8, rtol=0,
)
display(validation.round(6))
assert validation['Match'].all(), 'CAGR validation failed!'

# Additional check for the original nominal geometric returns.
for col, cell in [('SP500_Nominal_Total_Value', 'B126'),
                  ('Real_Estate_Nominal_Value', 'G126')]:
    nominal_cagr = (df[col].iloc[-1] / INITIAL_VALUE) ** (1 / N_YEARS) - 1
    assert np.isclose(nominal_cagr, returns_sheet[cell].value, rtol=0, atol=1e-10)

print('CAGR validation successfully completed.')
```

Expected: both real CAGR comparisons match (6.776258% and 1.127966%), with zero difference to six decimal places. The extra nominal comparisons also pass. Agreement with the source is a consistency check, not an independent audit.

## 10 — Interactive Data Visualization (Plotly)

Add a baseline of USD 100 at year-end 1927 (equivalent to the beginning of 1928) for display only. Do not include this baseline in the count of 98 annual returns. The chart allows switching between log and linear scales.

```python
initial_row = pd.DataFrame({'Year': [1927], **{col: [INITIAL_VALUE] for col in series}})
plot_df = pd.concat([initial_row, df[['Year'] + series]], ignore_index=True)
colors = ['#2563eb', '#0d9488', '#d97706']

fig = go.Figure()
for col, label, color in zip(series, labels, colors):
    fig.add_trace(go.Scatter(
        x=plot_df['Year'], y=plot_df[col], mode='lines', name=label,
        line=dict(color=color, width=2.5),
        hovertemplate='Year-end: %{x}<br>Value: $%{y:,.2f}',
    ))

fig.update_layout(
    title='Real Growth of $100 Invested in 1928',
    xaxis_title='Year-end (1927 = initial value)',
    yaxis_title='Investment Value in 1928 USD',
    template='plotly_white', height=700, hovermode='x unified',
    yaxis_type='log',
    legend=dict(orientation='h', y=-0.16),
    margin=dict(t=115, b=170),
    updatemenus=[dict(buttons=[
        dict(label='Logarithmic', method='relayout',
             args=[{'yaxis.type': 'log', 'yaxis.autorange': True}]),
        dict(label='Linear', method='relayout',
             args=[{'yaxis.type': 'linear', 'yaxis.autorange': True}]),
    ], x=0, y=1.15)],
    annotations=[dict(
        x=0, y=-0.32, xref='paper', yref='paper', showarrow=False,
        xanchor='left', align='left', font=dict(size=11),
        text='Source: Aswath Damodaran, Historical Returns (1928–2025).<br>'
             'Price-only stock series derived from source index and inflation data.<br>'
             'Total stock returns include dividends; home prices exclude rental income.',
    )],
)
fig.show()
```

## 11 — Static Data Visualization (LinkedIn)

Generate the publication-ready PNG directly from the numerical data, without generative AI image rendering. Use a logarithmic vertical scale to make all three series readable. The source and limitations appear on the image itself.

```python
fig_static, ax = plt.subplots(figsize=(13, 9))

for col, label, color in zip(series, labels, colors):
    final_value = df[col].iloc[-1]
    cagr = ((final_value / INITIAL_VALUE) ** (1 / N_YEARS) - 1) * 100
    ax.plot(plot_df['Year'], plot_df[col], linewidth=2.5, color=color,
            label=f'{label} | ${final_value:,.2f} | CAGR: {cagr:.2f}%')

ax.set_yscale('log')
ax.yaxis.set_major_formatter(mticker.StrMethodFormatter('${x:,.0f}'))
ax.set_xlabel('Year-end (1927 = initial value)', fontsize=12)
ax.set_ylabel('Investment value in 1928 USD (log scale)', fontsize=12)
ax.grid(True, which='major', alpha=0.20)
ax.spines['top'].set_visible(False)
ax.spines['right'].set_visible(False)
ax.legend(loc='upper left', fontsize=10, frameon=False)

fig_static.suptitle('Stocks vs. Real Estate', fontsize=25, fontweight='bold', y=0.97)
ax.set_title('98 Years of Inflation-Adjusted Growth | $100 invested at the start of 1928',
             fontsize=13, pad=15)

fig_static.text(0.09, 0.088,
    'Source: Aswath Damodaran, Historical Returns dataset, updated January 1, 2026.', fontsize=10)
fig_static.text(0.09, 0.065,
    'S&P 500 price-only series calculated from original index levels and inflation data.', fontsize=10)
fig_static.text(0.09, 0.042,
    'Total stock returns include reinvested dividends. Real estate excludes rental income.', fontsize=10)
fig_static.text(0.09, 0.019,
    'No investor-specific taxes, fees, financing or property costs are included.', fontsize=10)

fig_static.tight_layout(rect=[0.03, 0.12, 0.97, 0.92])
PNG_FILE = OUTPUT_PATH / 'stocks_vs_real_estate_real_returns.png'
fig_static.savefig(PNG_FILE, dpi=300, bbox_inches='tight', facecolor='white')
plt.show()
print('Chart saved to:', PNG_FILE)
```

## 12 — Data & Visualization Export

Export all numerical data, the summary, the CAGR validation table, and the standalone interactive HTML file. The CSV contains the 98 return years, while the HTML includes the display baseline.

```python
df.to_csv(OUTPUT_PATH / 'historical_real_returns.csv', index=False)
summary.to_csv(OUTPUT_PATH / 'returns_summary.csv', index=False)
validation.to_csv(OUTPUT_PATH / 'cagr_validation.csv', index=False)
fig.write_html(str(OUTPUT_PATH / 'interactive_real_returns.html'), include_plotlyjs=True)

for path in sorted(OUTPUT_PATH.iterdir()):
    if path.is_file():
        print(path.name, path.stat().st_size, 'bytes')
print('All files successfully exported.')
```

## 12.1 — Download Project Outputs

Because the final workflow does not mount Google Drive, package the five generated files in a ZIP and download them before the Colab runtime expires. The notebook remains in Google Drive. This ZIP does not contain the original source workbook or the notebook itself.

```python
import zipfile
from google.colab import files

output_names = [
    'stocks_vs_real_estate_real_returns.png',
    'interactive_real_returns.html',
    'historical_real_returns.csv',
    'returns_summary.csv',
    'cagr_validation.csv',
]
ZIP_FILE = PROJECT_PATH / 'damodaran_asset_returns_output.zip'
with zipfile.ZipFile(ZIP_FILE, 'w', compression=zipfile.ZIP_DEFLATED) as archive:
    for name in output_names:
        path = OUTPUT_PATH / name
        assert path.is_file(), f'Missing output: {path}'
        archive.write(path, arcname=name)

files.download(str(ZIP_FILE))
```

If ZIP download is inconvenient, download files individually from the Colab file browser or run `files.download(str(OUTPUT_PATH / 'stocks_vs_real_estate_real_returns.png'))` for the PNG. Extract the ZIP into the Google Drive project `output` folder if desired.

## 13 — Methodology and Data Sources

### 13.1 Objective of the Analysis

The objective is to compare the long-term, inflation-adjusted performance of US large-cap stocks and US residential real estate over 1928–2025. The analysis distinguishes total stock returns from stock price appreciation and residential real estate price appreciation to provide a more consistent basis for comparing historical asset price growth.

### 13.2 Primary Data Source

Aswath Damodaran — Historical Returns on Stocks, Bonds and Bills (1928–2025), updated January 1, 2026. Original data source: https://pages.stern.nyu.edu/~adamodar/New_Home_Page/datafile/histretSP.html

All underlying financial and inflation data originate from the supplied workbook, `histretSP_02.xlsx`. No additional external datasets, estimated rental yields or discretionary financial assumptions are introduced. A USD 100 starting value and reinvestment convention follow Damodaran's original comparison.

### 13.3 Original and Derived Data Series

| Data series | Worksheet and range | Data origin |
|---|---|---|
| S&P 500 real total return (cumulative value) | Returns by year, AC21:AC118 | Original |
| S&P 500 real price return (cumulative value) | S&P 500 & Raw Data, B3:B101; Returns by year, U21:U118 | Derived |
| US residential real estate real price appreciation (cumulative value) | Returns by year, AH21:AH118 | Original |

The two original cumulative series are extracted unchanged. The additional stock price-only series is calculated from consecutive year-end index levels, corrected using the source's annual inflation rates, and compounded from USD 100. This adds a comparable price-only stock series without changing the original workbook or estimating rental yields.

### 13.4 Investment Horizon and Inflation Adjustment

The hypothetical starting value is USD 100 at the beginning of 1928, equivalent to year-end 1927. The analysis covers 98 annual returns through year-end 2025. Cumulative real values are expressed in constant beginning-of-1928 purchasing power (1928 USD), not nominal 2026 dollars.

Damodaran's inflation adjustment: Real Return = (1 + Nominal Return) / (1 + Inflation Rate) − 1. The source describes its inflation input as US CPI for all urban consumers. Real returns are not necessarily net returns after costs or taxes.

### 13.5 Annualized Return Measurement

CAGR = (Final Value / Initial Value)^(1 / Number of Years) − 1. CAGR is mathematically equivalent to the geometric average return when calculated from the same consistently compounded annual returns over the same horizon. Unlike the arithmetic mean, it represents the realized compounded growth of the hypothetical initial value.

### 13.6 Data Validation and Methodological Risk Mitigation

The notebook incorporates chronological and completeness checks; detection of missing, non-finite and invalid values; checks of source-specific final values; full-series reconciliation of original nominal and real values; an alternative calculation of the derived stock price series using cumulative index growth divided by cumulative inflation; and comparison of Python CAGRs against Damodaran's published geometric averages in V126 and AA126 (real) and B126 and G126 (nominal). The derived real price-only series has no directly reported geometric average to compare against, so mathematical consistency checks are used instead.

These procedures demonstrate computational consistency with the supplied workbook when they pass. They do not constitute an independent audit of Damodaran's underlying historical data, nor do equivalent algebraic checks provide independent empirical evidence.

### 13.7 Data Visualization and Reproducibility

Calculations and visualizations use Python in Google Colab: Pandas, NumPy and OpenPyXL for extraction, transformation, calculation and validation; Plotly and Matplotlib for graphics. Both figures are generated directly from numerical values, rather than generative AI image-generation techniques. Logarithmic and linear scales affect visualization only. The notebook documents the workflow and exports the analysis data and validation results. The final workflow uses direct upload, avoiding Google Drive mounting; outputs must be downloaded before the runtime is discarded. Retain the source workbook and review the fixed cell references before applying the notebook to an updated dataset.

### 13.8 Methodological Limitations

- Residential real estate returns reflect price appreciation only and exclude rental income (and the imputed rental benefit of owner occupation).
- S&P 500 total returns include reinvested dividends; the derived price-only series excludes dividends.
- Investor-specific taxes, transaction costs, investment management fees, financing, leverage and property maintenance costs are not modeled.
- The S&P 500 was introduced in 1957; earlier observations are based on historical US large-cap stock indices compiled by Damodaran.
- The residential real estate series represents aggregate US housing price developments, not individual property or local market performance.
- Inflation-adjusted returns are not equivalent to net after-tax returns.
- Historical performance is not a guarantee of future returns.

### 13.9 Interpretation of Results

The real price-only stock series and real residential housing price appreciation series provide a more consistent comparison of inflation-adjusted asset price growth because both exclude income distributions. This remains a price comparison, not a comprehensive comparison of total investment returns. The stock total return series separately illustrates the additional long-term contribution of reinvested dividends and compounding. The results are historical, US-specific and descriptive; they are not an investment recommendation.

### Suggested chart attribution

Source: Aswath Damodaran, Historical Returns dataset (1928–2025). S&P 500 real price-only series calculated from original index levels and inflation rates using Damodaran's inflation-adjustment methodology. Other series are taken directly from the original dataset. Stock total returns include reinvested dividends; residential real estate excludes rental income.
