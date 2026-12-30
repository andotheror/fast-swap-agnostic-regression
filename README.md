# Fast Swap-Agnostic Regression

[Paper](main.pdf) | [Paper page](https://mltheory.dev/p/fast-swap-agnostic-regression.html) | [DOI](https://doi.org/10.5281/zenodo.25798213)

Swap-agnostic learning compares a forecaster with a different hypothesis on each level set of its predictions. A recent finite-class second-order approachability algorithm attains the sharp Õ(T^(1/3)) time exponent. Extending it to infinite classes and optimizing its offset with an oracle were left open. We give a black-box reduction to online square-loss regression. The algorithm keeps one regressor per forecast value, selects a forecast with logarithmically many predictions, and updates only the regressor of the realized forecast. For base regret R and N forecast values, the swap regret is of order N R(T/N) + T/N² up to loss and confidence factors. Regression with logarithmic regret therefore retains the T^(1/3) exponent for infinite classes. For half-Brier loss and bounded d-parameter linear predictors, constrained Online Newton Step gives Õ(T^(1/3) d^(2/3)) contextual swap regret, and we prove a matching lower bound. For predictors with parameters in the Euclidean unit ball, the minimax regret is of order min{T^(1/3) d^(2/3), T^(3/5)} up to logarithms, so the dimension stops mattering at d ≍ T^(2/5). Kernel ridge regression further gives a spectrum-adaptive log-determinant bound for bounded RKHS predictors. For every sequential-entropy exponent p > 0, fixed convex classes prove that both nonparametric rates are minimax optimal up to logarithmic factors. We also obtain an oracle-efficient offline conversion with excess Õ((d/m)^(2/3)). For K outcomes and finite classes we obtain the sharp time exponent (K−1)/(K+1) for both Brier and log loss.

Keywords: swap regret, swap-agnostic learning, online regression, calibration, multicalibration, proper losses, minimax regret, kernel ridge regression

## First release

The [original release](main_old_2026-08-04.pdf) of August 4, 2026 and its [timestamp proof](main_old_2026-08-04.pdf.ots) remain available.
