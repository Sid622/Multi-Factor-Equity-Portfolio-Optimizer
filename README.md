Multi Factor Equity Portfolio Optimizer

This is a portfolio that combines the Value, Quality, Momentum, and Size factors to generate alpha among certain stocks in the S&P 500. The strategy uses cross sectional factor scoring to with z-score normalization and mean-variance optimization to build a risk efficient portfolio. 

Factors

Value: Undervalued stocks tend to outperform overvalued stocks in the long run. 
Quality: Financially healthy companies generate more returns than unstable companies.
Momentum: Stocks that are doing well currently will continue to outperform
Size: Small cap stocks outperform large cap stocks in the long run

1. Factor Calculation



2. Cross-Sectional Scoring

For each stock in the portfolio, the raw values are calculated through yfinance and then normalized using z-scores to make each factor comparable. Next, factor are combined with equal weightage and then ranked by a composite score to see which factor is the most attractive. Although each stocks are currently equally weighted, they can be changed in the if ideal weights are found. 

3. Mean-Variance Optimization
   
