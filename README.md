Multi Factor Equity Portfolio Optimizer

This portfolio combines the Value, Quality, Momentum, and Size factors to generate alpha among certain stocks in the S&P 500. The strategy uses cross sectional factor scoring  with z-score normalization and mean-variance optimization to build a risk efficient portfolio. 

1. Factor Creation

Value: Undervalued stocks tend to outperform overvalued stocks in the long run. The algorithm identifies undervalued stocks using an inverted P/E and P/B ratios.
Quality: Financially healthy companies generate more returns than unstable companies. This targets highly efficient firms by using Return on Equity (ROE) and Debt to Equity.
Momentum: Stocks that are doing well currently will continue to outperform. Stocks with a strong 12-month strength are filtered with the last month being excluded to avoid short term reversals. 
Size: Small cap stocks outperform large cap stocks in the long run. This captures the size premium by having more smaller market cap stocks present.

2. Cross-Sectional Scoring

For each stock in the portfolio, the raw values are calculated through yfinance and then normalized using z-scores to make each factor comparable. Next, factors are combined with equal weightage and then ranked by a composite score to see which factor is the most attractive. Although each stocks are currently equally weighted, they can be changed in the if ideal weights are found that maximize returns while minimizing risk. 

3. Portfolio Construction

The portfolio is first constructed with equal weighted factors (0.25). Next, after the top 6 stocks are selected, the Markowitz Model is used to find the weights that minimize risk. Variance is minimized the following formula:

$$\sigma_p^2 = w^T \Sigma w$$

However, there are some constraints present: 

1.$\sum w = 1$

2.Short selling is not allowed ($w_i \ge 0$)

3.Concentration limit ($w_i \le 20\%$) to ensure diversification

The goal is to minimize portfolio variance while keeping returns steady. Variance minimization was chosen over Sharpe Ratio maximization as Variance minimization needs only a covariance matrix while Sharpe maximization needs returns and therefore is more noisy. Factor scores already rank by expected return so optimization is used for risk reduction among the top 6 ranked stocks. 

4. Performance Metrics (Portfolio vs S&P 500)

Sharpe Ratio: 1.79 vs 0.65

Max Drawdown: -6.63% vs -24.77%

Cumulative Return: 24.02% vs 153.15%

The strategy significantly outperformed the benchmark in terms of the Sharpe Ratio. While the total return was lower than the S&P 500, the max drawdown was significantly smaller, showing that this strategy can be extremely useful for risk-averse investors who prefer risk minimization instead of maximizing returns. 

Future Improvments:

Transaction Costs - Could incorporate slippage to simulate a real trading environment

Maybe change goal to maximizing return in the future. 

How to Run

1. Clone the repository
2. Install the required libraries
3. Execute the algorithm
   
