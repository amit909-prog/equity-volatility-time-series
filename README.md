# Equity Volatility Time-Series Analysis

## Project Overview
This repository presents a rigorous time-series analysis of equity log returns with the objective of understanding their statistical structure, diagnosing model limitations, and constructing an appropriate volatility modeling framework. The analysis emphasizes *stationarity engineering*, *mean–variance dependence separation*, and *model robustness under regime-dependent market behavior*.

Rather than focusing on price prediction, the project investigates the statistical properties that govern financial return series and demonstrates why volatility modeling provides a more stable and economically meaningful representation of market dynamics.

---

## Analytical Framework

The project is structured as a sequence of diagnostic and modeling steps, each motivated by empirical findings from the previous stage.

---

## Step 1: Data Transformation and Stationarity Engineering

### Objective
Establish whether equity prices and returns satisfy the stationarity assumptions required for time-series modeling.

### Approach
- Log-transformation of equity prices
- Computation of log returns
- Augmented Dickey–Fuller (ADF) testing
- Rolling mean and rolling variance analysis

### Findings
- Equity prices are non-stationary
- Log returns are stationary in the mean
- Variance is time-varying and non-stationary

### Interpretation
While log returns satisfy weak stationarity in the mean, their second moment violates stationarity assumptions, necessitating models that explicitly account for time-varying variance.

---

## Step 2: Autocorrelation Structure of Returns (Mean Dynamics)

### Objective
Assess whether past returns contain predictive information for future returns.

### Approach
- Autocorrelation Function (ACF)
- Partial Autocorrelation Function (PACF)
- Ljung–Box tests on raw returns

### Findings
- No statistically significant autocorrelation in returns
- Mean process closely resembles white noise

### Interpretation
The absence of linear dependence confirms market efficiency at the first moment and explains the limited usefulness of ARIMA-type mean models for equity returns.

---

## Step 3: Autocorrelation Structure of Volatility (Variance Dynamics)

### Objective
Investigate whether volatility exhibits temporal dependence despite the absence of mean predictability.

### Approach
- ACF and PACF of squared returns
- Ljung–Box tests on squared returns

### Findings
- Significant and persistent autocorrelation in squared returns
- Volatility clustering and persistence detected
- Dependence emerges more strongly at medium horizons

### Interpretation
Although returns are uncorrelated, their magnitude is not. This confirms conditional heteroskedasticity and motivates volatility-based modeling.

---

## Step 4: Model Failure Analysis and Regime Awareness

### Objective
Explain the empirical failure of linear time-series models under changing market conditions.

### ARIMA Model Diagnostics
- Residual heteroskedasticity
- Autocorrelation in squared residuals
- No improvement in out-of-sample performance
- Forecast instability during volatile periods

### Regime-Dependent Behavior
- Rolling variance analysis reveals alternating high- and low-volatility regimes
- Volatility persistence varies across market conditions
- Parameter instability across regimes identified

### Interpretation
ARIMA models fail due to their assumptions of constant variance and time-invariant parameters, both of which are violated in financial return series exhibiting regime-dependent volatility.

---

## Step 5: Volatility Modeling

### EWMA (Baseline Model)
- Exponentially weighted variance estimation
- Rapid reaction to new shocks
- No explicit long-run variance or mean reversion

**Role:** Baseline risk monitoring tool

---

### GARCH(1,1) (Structural Model)
- Explicit modeling of conditional variance
- Separation of shock effects and volatility persistence
- Ability to capture regime-dependent volatility dynamics

### Model Validation
- Standardized residuals exhibit no remaining autocorrelation
- Ljung–Box tests on squared standardized residuals pass
- Conditional heteroskedasticity successfully removed

### Interpretation
GARCH provides a parsimonious yet structurally sound framework for modeling equity return volatility under changing market conditions.

---

## Key Conclusions
- Equity returns are weakly predictable in the mean
- Volatility exhibits clustering, persistence, and regime dependence
- Linear constant-variance models are inadequate
- Volatility-focused models offer superior explanatory power
- Risk modeling is more stable than return prediction in financial time series

---

## Repository Structure
