# Volatility Modeling & Option Pricing

This project explores different approaches to calibrating volatility models using a dataset of European call options.

## Dataset

We consider one-year maturity European call options, all written on the same underlying with spot price **S₀ = 100€** and a risk-free rate of **r = 0.2%**.

| Strike (K) | 95   | 96   | 97   | 98   | 99   | 100  | 101  | 102  | 103  | 104  |
|------------|------|------|------|------|------|------|------|------|------|------|
| Price (C)  | 10.93| 9.55 | 8.28 | 7.40 | 6.86 | 6.58 | 6.52 | 6.49 | 6.47 | 6.46 |

If needed, call prices for other maturities are assumed to have the same implied volatility as the one with the same strike above.

---

## Part I – Local Volatility

1. Compute implied Black–Scholes volatilities for all strikes.  
2. Fit both the **SVI** and **generalized SVI** models to capture the volatility skew.  
3. Using Dupire’s approach, compute the local volatility surface on a grid (90–110, step = 0.01).  
4. Calibrate the **SVI model** only on the three options closest to the money.  
5. Recompute Dupire’s local volatility with this calibration and compare with step 3.  
6. Stress-test the at-the-money call price (strike 100€) upward and downward, ensuring the new dataset remains arbitrage-free. Analyze the impact on SVI and Dupire models.

---

## Part II – Stochastic Volatility

7. Estimate the **Heston model** to explain option prices across strikes.  
8. Calibrate Heston only on the three options closest to the money.  
9. Apply the same ATM stress-test as before and study the effect on Heston parameters.  
10. Estimate the **fractional Heston model** and compare its accuracy to the standard Heston model.

---

## Goals

- Practice calibration of option pricing models.  
- Compare local vs. stochastic volatility approaches.  
- Understand model sensitivity to input data (stress testing).  

---

## Future Work

- Extend to multi-maturity datasets  
- Explore alternative stochastic volatility models (SABR, rough volatility)  
- Backtest hedging strategies under different calibrated models  

