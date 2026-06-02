# Tech Stocks Analysis

## Project Overview

This project analyzes historical price performance and correlation for ten major technology stocks alongside three commodities (Coffee, Cocoa, Sugar). The analysis is implemented in `tech stock analysis.ipynb` and uses the `yfinance` library to fetch live historical market data from Yahoo Finance.

## Goals

- Compare the highest closing prices and month-end price trends of ten tech stocks.
- Measure percentage growth for each stock over the selected period.
- Compare tech stock performance with commodity price behavior.
- Calculate return correlations between tech stocks and commodities to support a diversification recommendation.

## Files

- `tech stock analysis.ipynb` - Main Jupyter notebook with data import, analysis, visualizations, correlation heatmap, and summary findings.
- `README.md` - Project overview, usage instructions, and summary.

## Data Sources

- Stock and commodity prices are fetched automatically using `yfinance` from Yahoo Finance.
- The notebook evaluates tech tickers such as `AAPL`, `AMZN`, `BABA`, `CRM`, `META`, `GOOG`, `INTC`, `MSFT`, `NVDA`, `TSLA`.
- Commodity tickers include `CC=F` (Cocoa), `KC=F` (Coffee), and `SB=F` (Sugar).

## Dependencies

Recommended Python packages:

- `pandas`
- `matplotlib`
- `seaborn`
- `yfinance`

## Setup and Run

1. Create or activate a Python virtual environment.
2. Install dependencies:

```powershell
pip install pandas matplotlib seaborn yfinance
```

3. Open the notebook with Jupyter:

```powershell
jupyter notebook "tech stock analysis.ipynb"
```

4. Run the notebook cells to download data, generate charts, and view the analysis report.

## Key Insights

- The notebook identifies the highest historical close for each tech stock and commodity.
- It visualizes month-end closing price trends for all assets.
- It computes percentage price growth from the start to the latest available date.
- It calculates correlations between tech stock returns and commodity returns to assess diversification potential.

## Conclusion

This analysis provides a foundation for evaluating how technology equities can complement an existing commodity-focused portfolio. The correlation analysis is especially useful for recommending allocations that balance growth potential with risk control.
