Signal-Research

A collection of Python projects in time-series analysis, statistical modeling, and quantitative research. Each project is self-contained, documented, and reproducible from public data.

Tools: Python (pandas, NumPy, scikit-learn, statsmodels, Matplotlib) 
Methods: [e.g., time-series forecasting, regression, Bayesian inference, causal impact analysis, backtesting]

Projects
1. [Statistical Arbitrage Higher Moment Crypto Strategies]

Question: [Construction of basic momentum and reversal strategies using mean and standard deviation]
Data: [Binance, 18 coins at 4 hour intervals]
Approach: [Looping over lookback intervals for mean, standard deviation;
Using statsmodels for regressions analyses and back testing; 
using scikitlearn for some z-scaling]
Result: [I suspect that my results are mostly thanks to calendar effects in this version, which I address later in crypto project 2 and equities research (1)]
Location: /project-folder/

2. [Crypto Project 2]

Question: [Addressing concerns raised in Project 1]
Data: [Binance, 18 coins at 4 hour intervals]
Approach: [drifting weights instead of free rebalancing to constant targets;
turnover measured against drifted weights;
execution lag as a robustness parameter;
a cost-aware no-trade band]
Result: [Null against benchmark after accounting for bid-ask bounce in thin names]
Location: /project-folder/

3. [Equities Research (1)]

Question: [Application of momentum and reversal strategies on corporate equities]
Data: [14 stock tickers, yfinance, weekly]
Approach: [statsmodels for regression and benchmark testing, implementation of long-only momentum/reversal, back testing]
Result: [Any apparent edge is a likely a calendar artifact, this is really mostly a beta maximizing portfolio, very simple. Good basis for exploration.]
Location: /project-folder/
