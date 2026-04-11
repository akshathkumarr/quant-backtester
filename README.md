# Quant Backtester — Moving Average Crossover

A momentum-based trading strategy backtested on AAPL (2019–2024).

## Strategy
Buy when the 50-day moving average crosses above the 200-day moving average 
(golden cross). Exit when it crosses below (death cross). No shorting.

## Results
| Metric | Value |
|---|---|
| Market Return (Buy & Hold) | 238.3% |
| Strategy Return | 188.2% |
| Sharpe Ratio | 0.99 |
| Max Drawdown | -31.4% |

## Chart
![Results](results.png)

## Reflection
I created a backtester which used 5 years worth of data regarding AAPL 
stock to test whether my strategy outperformed simply buying and holding 
for 5 years. The strategy compares the 50-day short term moving average 
to the 200-day longer term average — when the 50-day MA is greater than 
the 200-day MA, it signals a buy. To measure performance I calculated 
daily returns using percentage change of the closing price multiplied by 
my position, which normalizes everything across different price levels 
rather than using raw price. Comparing cumulative returns and calculating 
a Sharpe ratio of 0.99 showed I did worse than the market (188% vs 238%), 
but with smoother, less risky performance — meaning per unit of risk taken 
I made back 0.99 units of return. The strategy held well against the market 
until June/July 2022, where a drop caused my 50-day average to fall below 
the 200-day, keeping me out of the market and causing me to miss gains 
during that period. It wasn't until February/March 2023 that my strategy 
began matching the market average again.

## Tech
Python, pandas, numpy, matplotlib, yfinance
