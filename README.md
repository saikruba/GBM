# Stock Price Simulation: Geometric Brownian Motion (GBM)

This project demonstrates stock price modeling using **Geometric Brownian Motion (GBM)** in Python, with application to financial forecasting and Monte Carlo simulations.

---

## Features

- Simulate multiple stock price paths (e.g., Apple AAPL) using historical data  
- Compute expected price and **95% confidence intervals**  
- Generate **probability density function (PDF)** of final simulated prices  
- Professional, presentation-ready plots using **Seaborn & Matplotlib**  
- Reproducible workflow with Jupyter Notebook and standalone Python script  

---

## Methodology

### Data Acquisition
Price data is fetched from **Yahoo Finance** using the `yfinance` Python package.  

### Parameter Estimation
- Daily log returns are calculated from historical prices  
- Drift (`μ`) and volatility (`σ`) are estimated and annualized  

### GBM Simulation
- Simulate `M` paths over `N` time steps using the discretized SDE:  
S_{t+Δt} = S_t * exp((μ - 0.5*σ²) * Δt + σ * sqrt(Δt) * Z),  Z ~ N(0,1)


### Visualization
- Plot all simulated paths with **expected price** and **95% confidence band**  
- Display histogram of final prices to visualize distribution and risk  

**Example Output:**

![GBM Simulations](./images/GBM_sims.png)
---


