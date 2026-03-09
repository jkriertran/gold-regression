# Quantifying the Shine: A Multi-Horizon Regression Analysis of Gold Returns

**Author:** Jonathan Krier-Tran  
**Published:** [Medium — November 21, 2025](https://medium.com/@jonathankriertran/quantifying-the-shine-a-multi-horizon-regression-analysis-of-gold-returns-9d83f29e73f1)

---

## Overview

This notebook builds predictive OLS regression models for Gold's forward returns over four investment
horizons (6 months, 1 year, 1.5 years, and 2 years) using publicly available macroeconomic and
market data from 2003 to present.

The central question: **do the drivers of Gold returns change as the investment horizon extends?**
The answer is yes — and the shift is substantial.

---

## Methodology

### Data Sources

| Source | Series | Description |
|---|---|---|
| Yahoo Finance | `GC=F` | Gold Futures daily closing prices |
| Yahoo Finance | `DX-Y.NYB` | US Dollar Index (DXY) daily closing prices |
| FRED | `T5YIE` | US 5-Year Breakeven Inflation Rate |

### Feature Engineering

Raw prices are insufficient to capture market state. Four features are engineered:

| Feature | Description |
|---|---|
| `Breakeven` | 5-Year Breakeven Inflation Rate — proxy for inflation expectations |
| `DXY_Momentum` | 6-month (126-day) return of DXY — captures directional trend |
| `DXY_Dist_200MA` | (DXY minus 200-day MA) / 200-day MA — captures overextension |
| `Gold_Vol_21D` | Annualized 21-day rolling standard deviation of Gold returns — regime filter |

### Model

Ordinary Least Squares (OLS) regression via `statsmodels`, with an 80/20 chronological train/test
split for out-of-sample validation. One model is fit per horizon.

---

## Key Findings

1. **Inflation expectations (Breakeven rate) are the most reliable long-horizon predictor.** The
   coefficient grows substantially from the 6-month to the 2-year model.

2. **Volatility is a persistent drag across all horizons.** The optimal entry is not peak panic but
   a combination of rising inflation expectations and calm market conditions.

3. **The Dollar's influence changes character with horizon.** Short-term models respond to DXY
   mean-reversion; long-term models respond to the absolute level of DXY.

---

## Repository Structure

```
gold-regression/
  gold_regression_analysis.ipynb   # Full analysis notebook (executable)
  README.md
  LICENSE
```

---

## Running the Notebook

```bash
pip install yfinance pandas-datareader statsmodels scikit-learn matplotlib numpy nbformat
jupyter notebook gold_regression_analysis.ipynb
```

Data is fetched live from Yahoo Finance and FRED on each run. Results will reflect the most recent
available data and may differ from the original Medium post, which was run in November 2025.

---

## License

MIT License. See `LICENSE` for details.
