\# Portfolio Optimization — S&P 500 (2019–2024)

## Question
What is the optimal allocation across 10 large US stocks to maximise 
risk-adjusted returns?

## Method
I used Markowitz Mean-Variance Optimization to find the efficient frontier. 
The approach simulates 10,000 random portfolios with different weight 
combinations and identifies the one with the highest Sharpe Ratio — the 
best return per unit of risk.

**Libraries:** yfinance, pandas, numpy, matplotlib

## Data
10 S&P 500 stocks selected based on market cap and sector diversity:
AAPL, MSFT, JPM, GS, JNJ, XOM, WMT, AMZN, BRK-B, BAC

Source: Yahoo Finance via yfinance — daily closing prices, January 2019 to January 2024

## Key Result

![Efficient Frontier](efficient_frontier.png)

The optimal portfolio (Max Sharpe Ratio) concentrates in Apple (32.3%) and 
Amazon (24.5%), with a significant allocation to Exxon (15.1%) for 
diversification. Microsoft receives only 2.1% despite high returns due to 
its high correlation with Apple.

| Stock | Weight |
|-------|--------|
| AAPL  | 32.3%  |
| AMZN  | 24.5%  |
| XOM   | 15.1%  |
| WMT   | 8.0%   |
| BRK-B | 6.6%   |
| JPM   | 5.0%   |
| JNJ   | 2.4%   |
| BAC   | 2.1%   |
| MSFT  | 2.1%   |
| GS    | 1.9%   |

## Limitations
- Based on historical data from a strong bull market period
- No transaction costs or short selling assumed
- Past returns do not predict future performance