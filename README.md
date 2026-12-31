# Stochastic-Systemic-Market-Illiquidity-Dynamics
This repository consists all the codes used in the research paper "Stochastic Damage Mechanics Framework for Systemic Market Illiquidity Dynamics" by Soutrik Saha. There are total 6 notebooks for 3 temporal regimes and 2 rolling windows in each regime. 
## Abstract
Systematic market illiquidity is a dynamic property of the financial market as a whole that is characterized by
nonlinear evolution and persistent fluctuations that amplifies financial market liquidity deterioration. Usual linear
models are insufficient to capture true nonlinearity and random fluctuations of market illiquidity and its self-amplifying
characteristic. Here, a stochastic mathematical framework inspired by stochastic damage mechanics framework in
brittle rocks is proposed to model systematic market illiquidity which is capable of capturing true structure of market
illiquidity dynamics. Daily price and volume data from five US-exchange trade funds (SPY, QQQ, IWM, EEM and
HYG) from 2019 to 2022 to calculate SMI. The empirical analysis spans from 2019 to 2022. Following robust scale
normalization, rolling conditional expectation, rolling conditional variance are calculated over 30 days and 60 days
rolling windows to estimate drift and diffusion components in the framework. Linear, quadratic and hubber regression
expressions are estimated and compared based on R2 and RMSE metrics. The results show that quadratic expression
usually provides better fit than other expression in drift estimation thought the coefficients in the expression changes
with temporal regimes and rolling windows. The diffusion component shows comparatively weaker improvement
from quadratic function than linear function. Furthermore, Ljung–Box and ARCH-LM diagnostics reveal significant
residual autocorrelation and conditional heteroskedasticity across all examined regimes and window specifications
((p<0.001)). These results highlight the nonlinear and temporal characteristics of SMI and motivate a stochastic
differential equation framework incorporating nonlinear drift and potentially state-dependent diffusion. The proposed
model provides a foundation for further investigation of stochastic illiquidity accumulation and probabilistic financial
deterioration.

## Repository Structure
* `SMI(2019_2020)_30.ipynb` — Bin 1 (2019–2020), 30-day rolling window
* `SMI(2019_2020)_60.ipynb` — Bin 1 (2019–2020), 60-day rolling window
* `SMI(2020_2021)_30.ipynb` — Bin 2 (2020–2021), 30-day rolling window
* `SMI(2020_2021)_60.ipynb` — Bin 2 (2020–2021), 60-day rolling window
* `SMI(2021_2022)_30.ipynb` — Bin 3 (2021–2022), 30-day rolling window
* `SMI(2021_2022)_60.ipynb` — Bin 3 (2021–2022), 60-day rolling window
* `SMI_Data.ipynb` — Total SMI Dataset
