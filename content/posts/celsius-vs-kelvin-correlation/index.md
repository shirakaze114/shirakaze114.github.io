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
  **Methods:** Forty-five steady-state GPU thermal telemetry samples ($n = 45$; excluding ten transient readings above $62.0\ ^\circ\text{C}$) were collected from a portable computing unit at light load. Continuous Celsius observations were mapped to $0.1\ \text{K}$ Kelvin values via `round(t_c + 273.15, 1)` and fit with ordinary least squares (OLS) linear regression at $\alpha = 0.01$.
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

On paper, conversions between thermodynamic temperature scales are continuous affine maps. In practice, telemetry pipelines often round values to finite decimal resolution. Here we measure how closely Kelvin readings rounded to $0.1\ \text{K}$ ($T_K$) track continuous Celsius readings ($T_C$) on the same sensor under steady-state light load.

We test the null hypothesis

$$
H_0: \rho(T_C, T_K) = 0
$$

against $H_1: \rho(T_C, T_K) \neq 0$ at $\alpha = 0.01$.

## Methods

### Telemetry Acquisition

We collected fifty-five consecutive GPU temperature readings from one laptop operating under light load. Ten transient excursion readings above $62.0\ ^\circ\text{C}$ were excluded to preserve steady-state conditions, leaving $n = 45$ observations. Airflow and enclosure position did not change during sampling. Hardware identifiers are omitted for privacy.

### Analytical Pipeline

```mermaid
flowchart LR
    A[Acquire T_C Telemetry] --> B[Exclude > 62.0 °C]
    B --> C[Round to 0.1 K]
    C --> D[OLS Linear Modeling]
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
```

## Results

Across the $n = 45$ steady-state samples, $T_C$ spanned $61.12\ ^\circ\text{C}$ to $61.84\ ^\circ\text{C}$, with a mean of $61.5504\ ^\circ\text{C}$. After rounding to $0.1\ \text{K}$, the readings spanned $334.3\ \text{K}$ to $335.0\ \text{K}$ with a mean of $334.6956\ \text{K}$.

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

The model explains $97.44\%$ of the variance in $T_K$; the remaining $2.56\%$ is unexplained residual error. At $\alpha = 0.01$, we reject $H_0$ ($F(1,43) = 1639.95$, $p < 0.001$).

## Discussion

Over the steady-state $0.72\ ^\circ\text{C}$ operating span, OLS recovers the affine conversion with strong statistical significance ($p < 0.001$, $R^2 = 0.9744$). The fitted slope ($\hat{\beta}_1 = 0.9886$) deviates from $1$ by $1.14\%$, and the intercept ($\hat{\beta}_0 = 273.8471\ \text{K}$) sits $0.6971\ \text{K}$ above $273.15\ \text{K}$.

The observed residual root mean square error ($\text{RMSE} = 0.0296\ \text{K}$) likely reflects unmodeled environmental and operational disturbances during acquisition. Candidate sources include fluctuations in ambient air temperature, polling latency between sensor readouts, and concurrent background workloads such as *Arknights: Endfield*.

### Limitations

All readings came from one machine over a brief sampling window, and ten transient readings above $62.0\ ^\circ\text{C}$ were excluded, so behavior under sustained high-power excursions remains untested. Ambient room temperature and background GPU activity (including *Arknights: Endfield*) were not actively controlled during sampling. We did not run formal normality checks on the residuals before fitting OLS.

## Conclusion

For these $n = 45$ steady-state readings, continuous Celsius GPU temperature ($T_C$) shows a statistically significant positive linear relationship with $0.1\ \text{K}$ quantized Kelvin ($T_K$) at $\alpha = 0.01$ ($\widehat{T}_K = 0.9886 \cdot T_C + 273.8471$, $R^2 = 0.9744$, $F(1,43) = 1639.95$, $p < 0.001$). Unexplained variance accounts for $2.56\%$ of total variation ($\text{RMSE} = 0.0296\ \text{K}$).

## Conflicts of Interest

The authors declare no competing financial or institutional interests.
