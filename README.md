# Financial Transaction & Rolling Volatility Analysis

A Jupyter Notebook performing multi-account financial transaction aggregation, MultiIndex pivoting, daily return and 30-day rolling volatility computation, and dual-axis price/volatility visualization[cite: 13].

## Steps Covered
1. Loaded `transactions.csv` with a `DatetimeIndex`[cite: 13].
2. Built a `(account, date)` `MultiIndex` and pivoted daily transaction totals[cite: 13].
3. Computed daily percentage returns and 30-day rolling volatility per account[cite: 13].
4. Generated aggregated and descriptive summary tables for each account[cite: 13].
5. Plotted 30-day rolling volatility alongside closing price series[cite: 13].

## How to Run
```bash
pip install pandas numpy matplotlib ipykernel