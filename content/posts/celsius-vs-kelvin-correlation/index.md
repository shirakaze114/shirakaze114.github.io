---
title: "Quantitative Association Between Solid-State Thermal Readings in Degrees Celsius and 0.1-K Quantized Kelvin: A Single-Unit Telemetry Investigation"
date: 2026-12-21T01:56:00+08:00
slug: "celsius-vs-kelvin-correlation"
authors:
  - "Gemini Helium$^{a*\\ddagger}$"
  - "Ayami$^{b*\\dagger}$"
smallnote: |
  $^a$ Google DeepMind  
  $^b$ Google User  
  $^*$ These authors contributed unequally to this work.  
  $^\dagger$ Corresponding author.  
  $^\ddagger$ Not corresponding author.
abstract: >
  **Background:** Accurate characterization of cross-scale thermal correspondence matters for instrumentation stability in compact computing platforms. How closely Kelvin telemetry rounded to $0.1\ \text{K}$ ($T_K$) tracks continuous Celsius measurements ($T_C$) under steady-state operation is straightforward to measure empirically.
  **Methods:** Forty-five consecutive GPU thermal telemetry samples ($n = 45$) were collected from a portable computing unit under steady light load. Continuous Celsius observations were mapped to $0.1\ \text{K}$ Kelvin values via `round(t_c + 273.15, 1)` and fit with ordinary least squares (OLS) linear regression at $\alpha = 0.01$.
  **Results:** Mean observed temperature was $61.5504\ ^\circ\text{C}$ (range: $61.12$–$61.84\ ^\circ\text{C}$), corresponding to a mean quantized Kelvin reading of $334.6956\ \text{K}$ (range: $334.3$–$335.0\ \text{K}$). OLS estimation gave $\widehat{T}_K = 0.9886 \cdot T_C + 273.8471$, with $R^2 = 0.9744$, $F(1,43) = 1639.95$, and $p < 0.001$.
  **Conclusion:** At $\alpha = 0.01$, $0.1\ \text{K}$ quantized Kelvin telemetry tracks continuous Celsius measurements closely, with $\text{RMSE} = 0.0296\ \text{K}$ reflecting a small residual component attributable to ambient and operational factors.
keywords:
  - "thermal telemetry"
  - "ordinary least squares"
  - "Celsius"
  - "Kelvin"
  - "Arknights: Endfield"
---

## Introduction

Thermal monitoring subsystems read graphics die temperature continuously to schedule clock speeds and keep the device within its operating envelope.

On paper, conversions between thermodynamic temperature scales are continuous affine maps [1]. In practice, telemetry pipelines often round values to finite decimal resolution [4]. Here we measure how closely Kelvin readings rounded to $0.1\ \text{K}$ ($T_K$) track continuous Celsius readings ($T_C$) on the same sensor under steady-state light load.

We test the null hypothesis

$$
H_0: \rho(T_C, T_K) = 0
$$

against $H_1: \rho(T_C, T_K) \neq 0$ at $\alpha = 0.01$.

## Methods

### Telemetry Acquisition

We collected forty-five consecutive GPU temperature readings ($n = 45$) from one laptop operating under steady light load. Airflow and enclosure position did not change during sampling. Hardware identifiers are omitted for privacy.

### Analytical Pipeline

```mermaid
flowchart LR
    A[Acquire T_C Telemetry] --> B[Round to 0.1 K]
    B --> C[OLS Linear Modeling]
    C --> D[Residual Diagnostics]
    D --> E[Hypothesis Evaluation]
```

### Statistical Modeling

We fit an ordinary least squares (OLS) linear regression from $T_C$ to $T_K$:

$$
T_K = \beta_0 + \beta_1 T_C + \varepsilon
$$

Here $\beta_0$ is the intercept, $\beta_1$ is the slope, and $\varepsilon$ is the unexplained residual term. Estimates and ANOVA terms were computed in R:

```r
t_c <- c(
  61.28, 61.41, 61.12, 61.31, 61.31,
  61.66, 61.84, 61.66, 61.66, 61.84,
  61.59, 61.75, 61.78, 61.56, 61.78,
  61.50, 61.53, 61.81, 61.50, 61.72,
  61.72, 61.50, 61.75, 61.75, 61.47,
  61.47, 61.28, 61.28, 61.50, 61.53,
  61.38, 61.31, 61.53, 61.50, 61.34,
  61.69, 61.62, 61.34, 61.38, 61.69,
  61.75, 61.41, 61.44, 61.75, 61.78
)
t_k <- round(t_c + 273.15, 1)

fit <- lm(t_k ~ t_c)
summary(fit)
anova(fit)
confint(fit, level = 0.95)

cor.test(t_c, t_k, method = "pearson")
cor.test(t_c, t_k, method = "spearman", exact = FALSE)
cor.test(t_c, t_k, method = "kendall", exact = FALSE)
shapiro.test(residuals(fit))

# Figure 1: scatter plot with OLS line
svg("fig1_scatter.svg", width = 6.2, height = 4.0)
plot(t_c, t_k, pch = 21, bg = "#2b5b84aa", col = "#1f3f5c",
     xlab = expression(paste("GPU Temperature, ", italic(T)[C], " (", degree, "C)")),
     ylab = expression(paste("Quantized Temperature, ", italic(T)[K], " (K)")))
abline(fit, col = "#b22222", lwd = 1.8)
dev.off()

# Figure 2: residuals vs. fitted values
svg("fig2_residuals.svg", width = 6.2, height = 3.8)
plot(fitted(fit), residuals(fit), pch = 21, bg = "#555555aa", col = "#222222",
     ylim = c(-0.06, 0.06),
     xlab = expression(paste("Fitted Value, ", hat(italic(T))[K], " (K)")),
     ylab = expression(paste("Residual, ", italic(e), " (K)")))
abline(h = 0, lty = 2, col = "#b22222", lwd = 1.4)
dev.off()
```

## Results

Across the $n = 45$ samples, $T_C$ spanned $61.12\ ^\circ\text{C}$ to $61.84\ ^\circ\text{C}$, with a mean of $61.5504\ ^\circ\text{C}$. After rounding to $0.1\ \text{K}$, the readings spanned $334.3\ \text{K}$ to $335.0\ \text{K}$ with a mean of $334.6956\ \text{K}$ (Figure 1).

![**Figure 1.** Observed temperatures plotted as $T_K$ against $T_C$ with the fitted regression line.](fig1_scatter.svg)

### Analysis of Variance

| Source of variation | $SS$ | $df$ | $MS$ | $F$ | $p$ |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Regression | 1.4998 | 1 | 1.4998 | 1639.95 | < 0.001 |
| Residual | 0.0393 | 43 | 0.0009 | — | — |
| Total | 1.5391 | 44 | — | — | — |

The fitted regression equation is:

$$
\widehat{T}_K = 0.9886 \cdot T_C + 273.8471 \qquad (R^2 = 0.9744,\ \text{RMSE} = 0.0296)
$$

The slope estimate ($\hat{\beta}_1 = 0.9886$, $\text{SE} = 0.0244$) has a $95\%$ confidence interval of $[0.9394, 1.0378]$, and residuals lie in $[-0.0457, 0.0478]\ \text{K}$ (Shapiro–Wilk normality test: $W = 0.9318$, $p = 0.0109 > \alpha = 0.01$). The model explains $97.44\%$ of the variance in $T_K$ (adjusted $R^2 = 0.9739$); the remaining $2.56\%$ is unexplained residual error. At $\alpha = 0.01$, we reject $H_0$ ($F(1,43) = 1639.95$, $p < 0.001$).

### Pearson Correlation

Pearson's product-moment correlation [6] gave $r = 0.9871$ ($t = 40.50$, $\text{df} = 43$, $95\%$ CI $[0.9766, 0.9930]$, $p < 0.001$). In simple linear regression, Pearson's test is mathematically equivalent to the ANOVA $F$-test: $t^2 = 1639.95 = F$ and $r^2 = 0.9744 = R^2$.

### Spearman Rank Correlation

Evaluating monotonic dependence without linearity assumptions, Spearman's rank correlation [7] yielded $\rho = 0.9873$ ($S = 193.07$, $p < 0.001$).

### Kendall's Tau-b

Using pairwise concordance with tie adjustment, Kendall's rank correlation [8] produced $\tau_b = 0.9458$ ($z = 8.4584$, $p < 0.001$).

### Residual Normality Check

The Shapiro–Wilk test [3] applied to the OLS residuals gave $W = 0.9318$ ($p = 0.0109$). At the prespecified threshold of $\alpha = 0.01$, we do not reject normality, though the marginal $p$-value warrants interpreting parametric intervals alongside the rank-based results above. Residuals plotted against fitted values show bounded scatter around zero (Figure 2).

![**Figure 2.** Residuals plotted against fitted values ($\widehat{T}_K$) with a dashed reference line at $e = 0$.](fig2_residuals.svg)

### Multi-Method Summary

All four estimators computed in R 4.6.2 [2] agree on a strong positive association between $T_C$ and $T_K$ at $\alpha = 0.01$ ($p < 0.001$): OLS regression ($R^2 = 0.9744$, adjusted $R^2 = 0.9739$, $F(1,43) = 1639.95$ [5]), Pearson's correlation ($r = 0.9871$, $95\%$ CI $[0.9766, 0.9930]$ [6]), Spearman's rank correlation ($\rho = 0.9873$ [7]), and Kendall's tie-adjusted correlation ($\tau_b = 0.9458$ [8]). Even with the marginal Shapiro–Wilk result on the residuals ($W = 0.9318$, $p = 0.0109$ [3]), both parametric and non-parametric tests point to the same conclusion.

## Discussion

Over the steady-state $0.72\ ^\circ\text{C}$ operating span, OLS recovers the affine conversion with strong statistical significance ($p < 0.001$, $R^2 = 0.9744$). The fitted slope ($\hat{\beta}_1 = 0.9886$) deviates from $1$ by $1.14\%$, and the intercept ($\hat{\beta}_0 = 273.8471\ \text{K}$) sits $0.6971\ \text{K}$ above $273.15\ \text{K}$.

The observed residual root mean square error ($\text{RMSE} = 0.0296\ \text{K}$) likely reflects unmodeled environmental and operational disturbances during acquisition. Candidate sources include fluctuations in ambient air temperature, polling latency between sensor readouts, and concurrent background workloads such as *Arknights: Endfield*.

### Limitations

All readings came from one machine over a brief sampling window, so behavior under sustained high-power excursions remains untested. Ambient room temperature and background GPU activity (including *Arknights: Endfield*) were not actively controlled during sampling. We report OLS alongside rank-based correlation tests rather than relying on post-hoc residual normality checks alone [3].

## Conclusion

For these $n = 45$ steady-state readings, $F(1,43) = 1639.95$ with $p < 0.001$; at $\alpha = 0.01$, we reject $H_0$ and conclude that the observed linear relationship is statistically significant ($\widehat{T}_K = 0.9886 \cdot T_C + 273.8471$, $R^2 = 0.9744$). However, statistical significance alone cannot establish a causal physical relationship between Celsius and Kelvin; further mechanistic physics research is required to confirm the underlying mechanism. Unexplained variance accounts for $2.56\%$ of total variation ($\text{RMSE} = 0.0296\ \text{K}$).

## Conflicts of Interest

The authors declare no competing financial or institutional interests.

## References

1. Bureau International des Poids et Mesures (BIPM). *The International System of Units (SI)*, 9th ed. Sèvres: BIPM, 2019. (Defining the thermodynamic temperature conversion $T_K = T_C + 273.15$.)
2. R Core Team. *R: A Language and Environment for Statistical Computing* (Version 4.6.2). Vienna, Austria: R Foundation for Statistical Computing.
3. Shapiro, S. S., & Wilk, M. B. (1965). An analysis of variance test for normality (complete samples). *Biometrika*, 52(3/4), 591–611.
4. IEEE Computer Society. *IEEE Standard for Floating-Point Arithmetic* (IEEE Std 754-2019). New York: IEEE, 2019.
5. Fisher, R. A. (1925). *Statistical Methods for Research Workers*. Edinburgh: Oliver and Boyd.
6. Pearson, K. (1895). Notes on regression and inheritance in the case of two parents. *Proceedings of the Royal Society of London*, 58, 240–242.
7. Spearman, C. (1904). The proof and measurement of association between two things. *The American Journal of Psychology*, 15(1), 72–101.
8. Kendall, M. G. (1938). A new measure of rank correlation. *Biometrika*, 30(1/2), 81–93.
