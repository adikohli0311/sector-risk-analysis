# Sector Risk Analysis

**Question:** How do the 11 sectors of the S&P 500 compare on return, risk and sensitivity to the market, and how did each one behave in the 2020 COVID crash and in 2022, when interest rates rose sharply?

The full analysis, with code and charts, is in [analysis.ipynb](analysis.ipynb).

## Main findings

**1. No single sector beat the S&P 500 on both return and risk.** Technology (XLK) was the only sector with a higher return than SPY, a fund that tracks the whole index, and it was also more volatile. Eight of the 11 sectors had more risk than SPY and a lower return. This shows the benefit of diversification.

![Scatter plot of annualized return against annualized volatility for 11 sector funds and SPY](risk_vs_return.png)

**2. Energy was the most volatile sector, but mostly not because of the market.** The market explained only about 31% of energy's daily movement, the lowest share of any sector. For technology it was about 85%. Volatility and beta measure different kinds of risk.

**3. The two crises hit different sectors.** Every sector fell in the 2020 crash, and energy fell the most (56%). In 2022, energy rose 64% while communication services and consumer discretionary each fell more than 35%. Consumer staples and health care had the smallest falls in 2020 and barely moved in 2022.

![Bar chart of each sector's price change in the 2020 crash and over 2022](crisis_comparison.png)

*The 2020 bars cover about one month (February 19 to March 23) and the 2022 bars cover the full year, so compare sectors within each crisis rather than the two crises with each other.*

## Results

| Fund | Sector | Return per year | Volatility per year | Maximum drawdown | Beta |
|---|---|---|---|---|---|
| XLK | Technology | 20.7% | 27.2% | -33.6% | 1.30 |
| **SPY** | **Whole S&P 500** | **14.0%** | **19.2%** | **-33.7%** | **1.00** |
| XLI | Industrials | 12.1% | 21.3% | -42.3% | 0.97 |
| XLV | Health care | 11.4% | 17.5% | -28.4% | 0.68 |
| XLF | Financials | 11.1% | 23.1% | -42.9% | 0.99 |
| XLE | Energy | 10.8% | 31.5% | -66.8% | 0.92 |
| XLC | Communication services | 10.8% | 22.2% | -46.7% | 0.98 |
| XLY | Consumer discretionary | 10.5% | 23.9% | -39.7% | 1.11 |
| XLU | Utilities | 10.1% | 20.2% | -36.1% | 0.59 |
| XLP | Consumer staples | 10.0% | 15.7% | -24.5% | 0.51 |
| XLB | Materials | 9.2% | 21.9% | -37.1% | 0.93 |
| XLRE | Real estate | 7.5% | 21.6% | -38.8% | 0.79 |

- **Volatility:** how much daily returns jump around (their standard deviation, scaled to a year).
- **Maximum drawdown:** the biggest fall from a peak.
- **Beta:** how much a sector tends to move when the market moves 1%, from a linear regression of its daily returns on SPY's.

## Data

Daily prices from Yahoo Finance, adjusted for dividends and splits and downloaded with `yfinance`, for 11 sector ETFs (funds that each hold the companies in one sector) and SPY.

The analysis runs from June 19, 2018 to November 30, 2026, about 8.4 years. I downloaded prices from 2016, but the communication services fund (XLC) only launched in June 2018. I start every sector on the same date so the comparison is fair. The cost is losing about 2.5 years of history for the other funds.

## Limitations

- The results cover one period of about 8.4 years. A different period could rank the sectors differently, and past returns do not predict future ones.
- The data shows what happened, not why. The explanations in the notebook are likely reasons, not something I tested.
- Technology's higher return is not proof that it beat the market after accounting for risk. In its regression, the return left over after market risk was not statistically significant (p = 0.405).
- Each beta is a single average over the whole period, but a sector's sensitivity to the market can change over time.

## Running it

The prices are saved in `sector_prices.csv`, so the notebook runs without downloading anything.

```
pip install yfinance pandas matplotlib seaborn statsmodels ipykernel
```

Then open `analysis.ipynb` and run all cells.
