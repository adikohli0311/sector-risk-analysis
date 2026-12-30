# Sector Risk Analysis

**Question:** How do the 11 sectors of the S&P 500 compare on return and risk, and did taking more risk actually pay off?

This project is in progress. The full analysis, with code and charts, is in [analysis.ipynb](analysis.ipynb).

## Data

Daily prices from Yahoo Finance, adjusted for dividends and splits and downloaded with `yfinance`. The data covers 11 sector ETFs (funds that each hold the companies in one sector) and SPY, a fund that tracks the whole S&P 500.

The analysis runs from June 19, 2018 to November 30, 2026, about 8.4 years. I downloaded prices from 2016, but the communication services fund (XLC) only launched in June 2018. I start every sector on the same date so the comparison is fair. The cost is losing about 2.5 years of history for the other funds.

## Findings so far

| Fund | Sector | Growth of \$1 | Return per year | Volatility per year |
|---|---|---|---|---|
| XLK | Technology | \$4.89 | 20.7% | 27.2% |
| **SPY** | **Whole S&P 500** | **\$3.01** | **14.0%** | **19.2%** |
| XLI | Industrials | \$2.61 | 12.1% | 21.3% |
| XLV | Health care | \$2.49 | 11.4% | 17.5% |
| XLF | Financials | \$2.43 | 11.1% | 23.1% |
| XLE | Energy | \$2.37 | 10.8% | 31.5% |
| XLC | Communication services | \$2.37 | 10.8% | 22.2% |
| XLY | Consumer discretionary | \$2.33 | 10.5% | 23.9% |
| XLU | Utilities | \$2.24 | 10.1% | 20.2% |
| XLP | Consumer staples | \$2.23 | 10.0% | 15.7% |
| XLB | Materials | \$2.09 | 9.2% | 21.9% |
| XLRE | Real estate | \$1.83 | 7.5% | 21.6% |

*Volatility measures how much daily returns jump around (their standard deviation, scaled to a year). Higher means riskier.*

- **No single sector had both a higher return and lower risk than SPY.** Technology was the only sector to beat SPY on return, and it was also riskier.
- **More risk did not always mean more reward.** Energy was the most volatile sector, but it returned about the same as communication services, which was much less volatile.
- **Sectors can react very differently to the same year.** In 2022, energy rose 64% while communication services fell 38%.

## Limitations

- The results cover one period of about 8.4 years. A different period could rank the sectors differently, and past returns do not predict future ones.
- The data shows what happened, not why. Any explanations in the notebook are likely reasons, not something I tested.
- Volatility is only one way to measure risk. It treats big gains and big losses the same.

## Next steps

- Maximum drawdown: the biggest fall from a peak
- Correlation: how closely the sectors move together
- Beta: how strongly each sector moves with the market
- A closer comparison of the 2020 COVID crash and the 2022 interest-rate hikes
