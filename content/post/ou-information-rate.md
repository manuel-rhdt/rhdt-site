---
title: "The information rate of a linear readout fed by two Ornstein–Uhlenbeck processes"
date: 2026-12-11
draft: false
tags: ["information theory", "stochastic processes", "linear noise approximation"]
---

A downstream readout rarely sees a signal directly. It sees a filtered, delayed and noisy copy, and the question that matters for any signalling system is how many nats per unit time survive that copy. For Gaussian statistics the answer is a single integral over frequency, and in a few cases the integral collapses to something one can read off a table.

Take the input to be a sum of two independent Ornstein–Uhlenbeck (OU) processes,
$$
\frac{dU_1}{dt} = -\gamma_1 U_1(t) + \sigma_1 \eta_1(t), \qquad
\frac{dU_2}{dt} = -\gamma_2 U_2(t) + \sigma_2 \eta_2(t),
$$
with $\langle\eta_i(t)\eta_j(t')\rangle = \delta_{ij}\delta(t-t')$, so that the signal is $S(t) = U_1(t)+U_2(t)$. The output is driven by $S$ through a linear filter,
$$
\frac{dX}{dt} = \rho S(t) - \gamma_x X(t) + \eta_x(t),
$$
where the dimensionless coupling $\rho$ sets the signal-to-noise ratio of the readout. Fixing $\langle\eta_x^2\rangle = 1$ costs no generality: a noise variance $\langle\eta_x^2\rangle \neq 1$ together with the rescaling $\rho \to \rho\sqrt{\langle\eta_x^2\rangle}$ leaves the mutual information unchanged and merely redefines the units of $X$.

## The rate of a Gaussian channel

Because $S$ and $X$ are jointly Gaussian and stationary, the information rate follows from the spectral formula
$$
R(S,X) = -\frac{1}{2}\int_{\mathbb{R}}\frac{d\omega}{2\pi}\,
\ln\!\left(1 - \frac{|S_{sx}(\omega)|^2}{S_{ss}(\omega)S_{xx}(\omega)}\right),
$$
which gives the number of nats per unit time at which $X$ resolves the past of $S$. Everything therefore hinges on the three (cross-)power spectral densities. The input spectrum is the sum of the two OU spectra,
$$
S_{ss}(\omega) = \frac{\sigma_1^2}{\gamma_1^2+\omega^2} + \frac{\sigma_2^2}{\gamma_2^2+\omega^2},
$$
and the cross-spectrum is $S_{sx}(\omega) = H(\omega)S_{ss}(\omega)$ with the gain $H(\omega) = \rho/(\gamma_x - i\omega)$, since source and readout noise are independent. The output spectrum collects both contributions,
$$
S_{xx}(\omega) = |H(\omega)|^2 S_{ss}(\omega) + \frac{|H(\omega)|^2}{\rho^2},
$$
where the second term is the readout noise coloured by the same filter.

Substituting these, we find that the coherence takes the compact form $|S_{sx}|^2/(S_{ss}S_{xx}) = S_{ss}/(S_{ss}+\rho^{-2})$ and the rate becomes
$$
R(S,X) = \frac{1}{2}\int_{\mathbb{R}}\frac{d\omega}{2\pi}\,\ln\!\left(1+\rho^2 S_{ss}(\omega)\right).
$$
Two features of this expression deserve a remark. First, the readout's own relaxation rate $\gamma_x$ has cancelled entirely: a slow filter and a fast filter carry the same information about $S$, because the filter is fixed and invertible and cannot add or remove information. Second, the integrand depends on the input only through $\rho^2 S_{ss}$, which is dimensionless; the only trace of the readout that survives is the noise ratio.

## Doing the integral

The integrand is a logarithm of a ratio of quartic polynomials, and it factors. We multiply out $1+\rho^2S_{ss}$ over the common denominator $(\gamma_1^2+\omega^2)(\gamma_2^2+\omega^2)$ and obtain the numerator
$$
\omega^4 + (\tilde\gamma_1^2+\tilde\gamma_2^2)\,\omega^2 + \tilde\gamma_1^2\tilde\gamma_2^2 - \rho^4\sigma_1^2\sigma_2^2,
$$
with the shorthand $\tilde\gamma_i^2 = \gamma_i^2 + \rho^2\sigma_i^2$ for the noise-broadened rates. The numerator is quadratic in $\omega^2$ and factorizes as $(\alpha_1^2+\omega^2)(\alpha_2^2+\omega^2)$, where
$$
\alpha_{1,2}^2 = \frac{\tilde\gamma_1^2+\tilde\gamma_2^2}{2}
\pm \frac{1}{2}\sqrt{(\tilde\gamma_1^2-\tilde\gamma_2^2)^2 + (2\rho^2\sigma_1\sigma_2)^2}.
$$
This is an eigenvalue problem in disguise. The roots $\alpha_{1,2}^2$ are the eigenvalues of the $2\times2$ matrix whose diagonal holds the broadened rates $\tilde\gamma_i^2$ and whose off-diagonal entry is $\rho^2\sigma_1\sigma_2$, so the mixing of the two modes is set by the geometric mean of the two noise injections. A mode with $\sigma_i = 0$ does not enter the mixing at all and keeps its bare rate.

We are now left with a sum of elementary pieces. With the identity
$$
\int_{\mathbb{R}}\frac{d\omega}{2\pi}\ln\frac{\omega^2+\alpha^2}{\omega^2+\beta^2} = \alpha-\beta
\qquad (\alpha,\beta>0)
$$
we obtain the rate as a difference of two pairs of rates:
$$
R(S,X) = \tfrac12\left(\alpha_1+\alpha_2-\gamma_1-\gamma_2\right)
$$

That is the whole result. Thus, the information rate is the excess bandwidth the readout buys over the two bare input rates, and no parameter of the readout other than $\rho$ appears in it.

## Checks and limits

We can check the derivation in a few ways. Setting $\sigma_2 = 0$ removes the second mode, the coupling vanishes, and $\alpha_1 = \sqrt{\gamma_1^2+\rho^2\sigma_1^2}$, $\alpha_2 = \gamma_2$ recover the single-OU result $R = \tfrac12(\sqrt{\gamma_1^2+\rho^2\sigma_1^2}-\gamma_1)$. Positivity is not an accident either: $\alpha_1\alpha_2 = \sqrt{\gamma_1^2\gamma_2^2+\rho^2(\sigma_1^2\gamma_2^2+\sigma_2^2\gamma_1^2)} > \gamma_1\gamma_2$ and $\alpha_1^2+\alpha_2^2 = \gamma_1^2+\gamma_2^2+\rho^2(\sigma_1^2+\sigma_2^2)$, hence $(\alpha_1+\alpha_2)^2 > (\gamma_1+\gamma_2)^2$ for any $\rho>0$. Dimensional analysis closes as well: $R$ is a rate built out of rates, so scaling all $\gamma_i$ and $\sigma_i$ by a common factor $\lambda$ scales $R$ by $\lambda$, and no relaxation time can enter on its own.

Explicit values for a few parameter sets, with all rates in inverse time units:

| Case | $\gamma_1$ | $\gamma_2$ | $\sigma_1$ | $\sigma_2$ | $\rho$ | $\alpha_1$ | $\alpha_2$ | $R$ |
|---|---|---|---|---|---|---|---|---|
| Symmetric | 1 | 1 | 1 | 1 | 1 | 1.7321 | 1.0000 | 0.3660 |
| Separated timescales | 1 | 5 | 1 | 1 | 1 | 5.1031 | 1.3994 | 0.2513 |
| Strong coupling | 1 | 1 | 1 | 1 | 3 | 4.3589 | 1.0000 | 1.6794 |
| Asymmetric noise | 1 | 2 | 3 | 1 | 1 | 3.3771 | 1.8960 | 1.1366 |
| Single mode ($\sigma_2=0$) | 1 | 2 | 1 | 0 | 1 | 2.0000 | 1.4142 | 0.2071 |

Two limits are worth extracting. At weak coupling the logarithm linearises, and since $\int_{\mathbb{R}} S_{ss}\,d\omega/2\pi = \sigma_1^2/(2\gamma_1)+\sigma_2^2/(2\gamma_2)$ we find
$$
R \simeq \frac{\rho^2}{4}\left(\frac{\sigma_1^2}{\gamma_1}+\frac{\sigma_2^2}{\gamma_2}\right)
\qquad (\rho\to 0),
$$
the familiar quadratic law: the rate is signal variance over correlation time, so a slow mode carries more information per unit noise than a fast one. At strong coupling the input dominates the logarithm over a band of width set by $\rho$, and we obtain
$$
R \simeq \frac{1}{2}\left(\rho\sqrt{\sigma_1^2+\sigma_2^2} - \gamma_1-\gamma_2+\beta\right),
\qquad
\beta = \sqrt{\frac{\sigma_1^2\gamma_2^2+\sigma_2^2\gamma_1^2}{\sigma_1^2+\sigma_2^2}}
\qquad (\rho\to\infty).
$$
Growth is now linear in $\rho$ rather than quadratic, and the subleading mode saturates at $\alpha_2 \to \beta$, a noise-weighted mean of the two relaxation rates rather than either of them. Both forms are sharp in their own regime: for the symmetric case $R$ reaches 13.65 at $\rho = 20$ against 13.64 from the strong-coupling form, and $R = 5.0\times10^{-5}$ at $\rho = 10^{-2}$ against $5.0\times10^{-5}$ from the weak-coupling form.

The crossover sits where $\rho\sqrt{\sigma_1^2+\sigma_2^2}$ becomes comparable to the relaxation rates. Beyond that point additional gain extends the band over which the input still stands above the readout noise, which is why the rate keeps rising linearly instead of saturating.

## What the derivation assumes

The result is exact within a narrow but common setting: stationary Gaussian statistics, linear dynamics, independent noise sources, and an observation time long enough for a rate to be meaningful. It does not require the readout to be fast, and it does not require the two input modes to be well separated in timescale. The separated-timescale row above gives $R = 0.2513$, less than the symmetric row, because the fast mode contributes a large bandwidth but little coherence. What it does require is that $S$ and $\eta_x$ stay independent; feedback from $X$ into the input would break the factorization of the numerator, and the integral would have to be redone.
