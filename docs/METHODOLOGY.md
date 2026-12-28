
# Statistical Definitions and Analytical Framework

This document describes the statistical definitions, estimation procedures, and methodological framework implemented in the original analysis code developed for the study using the OECD PISA 2022 database.

## Population and Exposure

Estimates concern the complete-case student population represented by retained weights across included countries and economies. This represents a student-population-weighted pooled estimate rather than an equal-country OECD average. Questionnaire coverage, country exclusions, and nonresponse must be considered when interpreting the findings. Complete-case filtering does not eliminate potential selection bias.

The binary exposure represents reported participation in internet- or computer-based supplementary mathematics tutoring. It does not identify chatbot use, teacher-led versus technology-led schooling, causal effects, or cognitive load.

## Point Estimates

The following statistics are calculated separately for each plausible value (m) and group (g):

- Weighted mean: `mu_gm = sum(w_i*y_im) / sum(w_i)`.
- Weighted descriptive variance: `v_gm = sum(w_i*(y_im-mu_gm)^2) / sum(w_i)`.
- Mean difference: `D_m = mu_non_m - mu_yes_m`.
- Count-pooled variance: `s_pm^2 = ((n_non-1)*v_non_m + (n_yes-1)*v_yes_m)/(n_non+n_yes-2)`.
- Standardized mean difference: `d_m = D_m/sqrt(s_pm^2)`.

The standard deviation represents descriptive variability rather than the standard error. The original analysis code explicitly implements the count-pooled variance convention for estimating the approximate standardized mean difference.

Each statistic is calculated separately for each plausible value and subsequently averaged. Individual students' plausible values are not averaged into a single observed mathematics score.

## Fay's Balanced Repeated Replication (BRR) Covariance

For the estimator vector theta, with R = 80 replicate weights and Fay's adjustment factor f = 0.5:

`U_m = sum_r ((theta_mr-theta_m)(theta_mr-theta_m)') / (R*(1-f)^2)`.

For independent countries and economies, national variance contributions are summed. Each replicate replaces only one country's contribution to the global sufficient statistics, while the remaining countries retain their full student weights.

This procedure avoids assuming correlated national replicate indices. For nonlinear global estimators, the independent-country construction represents a replication-based linearization approximation.

## Plausible Value Pooling

The original analysis code incorporates ten mathematics plausible values (M = 10) and combines sampling and imputation variance using Rubin's rules:

`theta_bar = mean_m(theta_m)`

`U_bar = mean_m(U_m)`

`B = sum_m ((theta_m-theta_bar)(theta_m-theta_bar)')/(M-1)`

`T = U_bar + (1+1/M)*B`.

Standard errors are calculated as the square roots of the diagonal elements of T.

Confidence intervals are calculated as:

`theta_bar +/- 1.95996398454*SE`.

P-values are calculated using the asymptotic normal distribution. These procedures represent large-sample approximations rather than finite-design-degrees-of-freedom t intervals.

Equality of group means is assessed using the survey-weighted Wald statistic:

`W = D_bar^2/T_DD`.

The statistic asymptotically follows a chi-square distribution with one degree of freedom. This procedure differs from a classical ANOVA F-test with n-2 denominator degrees of freedom. Classical sums of squares are not combined with Rubin's coefficient pooling.

## Regression, Socioeconomic Quartiles, and Figures

The regression functionality implements weighted least squares using an intercept, tutoring participation, ESCS, a tutoring-by-ESCS interaction term, and additional configured numerical covariates.

Replicate-weight model refitting provides coefficient covariance estimates rather than conventional model-based WLS covariance estimates.

Additional categorical covariates require explicitly defined indicators, reference categories, and documented validity rules. Country fixed effects are not included by default; therefore, pooled regression coefficients may reflect differences in country composition.

The implemented ESCS grouping procedure uses unweighted global rank quartiles of the selected eligible sample, with country and student identifiers used to resolve ties. The second and third quartiles are combined. Quartile cutpoints remain fixed during variance estimation. These categories do not represent weighted population quartiles or within-country quartiles.

The interaction coefficient estimates effect modification within the specified linear regression model. Similar descriptive subgroup differences alone do not establish socioeconomic independence.

Weighted quantiles are calculated using midpoint cumulative-weight interpolation separately for each plausible value. The visualization averages the resulting quantiles. Quantile uncertainty is not estimated.

The visualization provides a weighted quantile summary of mathematics performance distributions.

## Official Documentation

The statistical framework is supported by the following OECD documentation:

- [OECD PISA 2022 Database](https://www.oecd.org/en/data/datasets/pisa-2022-database.html)
- [OECD Guidance on Preparing and Analysing the PISA Database](https://www.oecd.org/en/about/programmes/pisa/how-to-prepare-and-analyse-the-pisa-database.html)
- [PISA 2022 Technical Report, Chapter 10, Formula 10.9](https://www.oecd.org/content/dam/oecd/en/publications/reports/2024/03/pisa-2022-technical-report_599753f0/01820d6d-en.pdf)

These resources provide the methodological foundation for survey-weighted estimation, replicate-weight variance estimation, and plausible-value analysis implemented in the original analysis scripts.

The original analysis code is made available to facilitate methodological transparency, reproducibility, and independent verification. Exact numerical reproduction requires the corresponding analytical dataset, sampling configurations, variable definitions, and software environment.
