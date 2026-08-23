# Fast Swap-Agnostic Regression

## Abstract

Swap-agnostic learning compares a forecaster with a different hypothesis on each level set of its predictions. A recent finite-class second-order approachability algorithm attains the sharp $\widetilde O(T^{1/3})$ time exponent. Extending it to infinite classes and optimizing its offset with an oracle were left open.

We give a black-box reduction to online square-loss regression. The algorithm maintains one regressor per prediction bucket, locates an adjacent sign crossing with logarithmically many oracle queries, and updates only the sampled bucket. A square-loss identity preserves the comparator's negative quadratic activity. This yields, for any base regret $R$,

$$\mathrm{SwapReg}_T = O\\!\left(NR(T/N)+T/N^2\right)$$

up to loss and confidence factors. Logarithmic-regret regression therefore retains the $T^{1/3}$ exponent for infinite classes.

For half-Brier loss and bounded $d$-parameter linear predictors, constrained Online Newton Step gives $\widetilde O(T^{1/3}d^{2/3})$ contextual swap regret. A direct sum of recalibration instances gives a matching $\Omega(T^{1/3}d^{2/3})$ lower bound for a fixed class of pseudodimension $d$. Kernel ridge regression further gives a spectrum-adaptive log-determinant bound for bounded RKHS predictors. For every sequential-entropy exponent $p>0$, fixed convex classes prove that both nonparametric rates are minimax optimal up to logarithmic factors. We also obtain fast canonical-link models and an oracle-efficient offline conversion with excess $\widetilde O((d/m)^{2/3})$.

## Main results

**Theorem (Regression reduction).** Suppose the pathwise square-loss oracle holds in every bucket. Then, with probability at least $1-\delta$,

$$
\mathrm{SwapReg}_T(\ell,\mathcal H) \leq L\sum_{i=0}^N R_{1/4}(n_i) + \frac{16LT}{N^2} + 8L\log\frac{1}{\delta},
$$

where $n_i$ is the number of updates to bucket $i$.

**Corollary (Complexity interpolation).** If the oracle regret is nondecreasing and concave, the first term is at most $L(N+1)R_{1/4}(T/(N+1))$. If $R(n)=Cn^\alpha$ for $0\leq\alpha<1$, optimizing $N$ gives time exponent

$$\frac{1+\alpha}{3-\alpha}.$$

Logarithmic-regret oracles ($\alpha\to 0$) recover the sharp $T^{1/3}$ exponent for infinite classes.

**Corollary (Fast linear contextual swap regret).** For half-Brier loss and bounded $d$-parameter linear predictors, constrained Online Newton Step gives a polynomial-time forecaster with, with probability at least $1-\delta$,

$$\mathrm{SwapReg}_T(\ell_B,\mathcal H) = O\\!\left(T^{1/3}(d\log T)^{2/3}+\log\frac{1}{\delta}\right).$$

**Theorem (Joint minimax lower bound).** For every $d$ there is a fixed domain and a fixed convex class $\mathcal H_d$ of half-Brier predictors with $\mathrm{Pdim}(\mathcal H_d)=d$ such that, for all $T\geq c_0 d$,

$$\inf_{\text{forecasters}}\ \sup_{\text{nonanticipating adversaries}}\ \mathbb E\\,\mathrm{SwapReg}_T(\ell_B,\mathcal H_d) \geq c T^{1/3}d^{2/3}.$$

The upper and lower rates match up to logarithmic factors, closing the joint time-dimension complexity of contextual swap regret for the natural linear class.

**Corollary (Kernel and spectrum-adaptive rate).** For a bounded RKHS with feature covariance $C_T=\sum_t\psi(x_t)\otimes\psi(x_t)$ and $\Gamma_T(\alpha)=\log\det(I+C_T/\alpha)$, an exact kernel forecaster achieves

$$\mathrm{SwapReg}_T(\ell_B,\mathcal H_B) \leq \frac{N+1}{2}\bigl[\lambda B^2+\Gamma_T(\lambda(N+1))\bigr] + \frac{8T}{N^2} + 4\log\frac{1}{\delta}.$$

Optimizing $N$ against any deterministic bound $A\geq 1+\lambda B^2+\Gamma_T(\lambda)$ with $A\leq T$ gives $\widetilde O(T^{1/3}A^{2/3})$, retaining the finer realized spectrum.

**Corollary (Nonparametric sequential-entropy rates).** If uniformly over buckets $\log\mathcal N_2(\beta,\mathcal G_i,n)\leq C\beta^{-p}$, there is a forecaster attaining, with probability at least $1-\delta$,

$$\mathrm{SwapReg}_T(\ell,\mathcal H) = \widetilde O\\!\bigl(T^{q(p)} + \log(1/\delta)\bigr),\qquad q(p)=\begin{cases}(p+1)/(p+3),&0<p\leq 2,\\\\\\\\(2p-1)/(2p+1),&p\geq 2.\end{cases}$$

A matching lower bound holds for every $p>0$ via a fixed convex class with sequential entropy $\Theta(\beta^{-p})$.

## Keywords

online learning, swap regret, calibration, contextual regret, online square-loss regression, Online Newton Step, kernel ridge regression, sequential entropy, minimax lower bound

## Files

- `main_old_2026-08-04.pdf`, the paper as first published, with its OpenTimestamps proof `main_old_2026-08-04.pdf.ots`.
- `main.pdf`, the current version.
- source: `aistats2027.sty`, `main.tex`, `references.bib`.
- also: `main.bbl`.
