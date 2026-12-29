# Short-Term Equity Mean Reversion

## Research Overview

An exploratory quantitative research project investigating short-term mean-reversion behaviour in US equities through statistical hypothesis testing, systematic backtesting and risk-adjusted performance evaluation.

## Research Hypothesis

Equities experiencing daily price declines exceeding 2% may exhibit positive subsequent returns due to short-term mean reversion.

## Methodology

- Historical market data from 2015–2025.
- Six US equities: AAPL, MSFT, GOOGL, AMZN, NVDA and JPM.
- Statistical hypothesis testing using Welch's t-test.
- Next-day open-to-close trading strategy.
- Assumed round-trip transaction costs of 10 basis points.
- Chronological subperiod analysis.
- Cross-stock robustness and extreme-trade sensitivity testing.

## Key Findings

| Metric | AAPL Results |
|---|---:|
| Average return following significant declines | 0.264% |
| Unconditional average daily return | 0.104% |
| Statistical p-value | 0.156 |
| Gross cumulative strategy return | 103.08% |
| Gross annualised Sharpe ratio | 0.6402 |
| Gross maximum drawdown | -9.14% |
| Number of trades | 262 |
| Net win rate | 54.20% |
| Average net trade return | 0.1952% |

## Conclusion

Although the strategy generated positive historical returns, statistical testing provided insufficient evidence to establish a reliable mean-reversion effect. Performance varied across equities and was sensitive to extreme profitable trades.

The findings highlight the importance of statistical validation, transaction cost modelling and robustness testing in systematic investment research.

## Technologies Used

- Python
- Pandas
- NumPy
- SciPy
- Matplotlib
- Yahoo Finance API via yfinance
- Google Colab

## Reproducing the Research

Open `equity_mean_reversion.ipynb` in Google Colab and execute the notebook sequentially.

## Limitations

The analysis is subject to potential survivorship bias, simplified execution assumptions, a limited equity universe and retrospective validation.

## Author

Risshi Arivananthan

Applied Physics | Second Major in Data Analytics

Nanyang Technological University, Singapore

## Disclosure

This educational research project was developed with AI-assisted coding and research guidance. Historical simulated performance does not establish future profitability.
