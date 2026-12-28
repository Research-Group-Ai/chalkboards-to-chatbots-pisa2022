
# Reproducibility and Manuscript Verification

This package contains the original analysis code developed for the study. Mathematical tests and end-to-end execution using synthetic data have been performed to assess the functionality of the scripts. Verification of the reported numerical results requires the original PISA 2022 analytical dataset and corresponding analysis settings.

## Information Required for Exact Reproduction

| Detail | Required Information | Package Treatment |
|---|---|---|
| Original data release and exclusions | Precise release and country list | Data release documentation and checksum recording |
| Original 150,000 selection | Seed, allocation, and selected IDs | Configurable seeded proportional sampling; full sample used by default |
| Tutoring recoding | Numeric response codes | Mandatory explicit verification |
| Additional subsampling variance | Two-phase variance method | Subsample inference suppressed |
| ESCS cutpoints | Weighted versus unweighted; national versus global | Explicit unweighted global rank quartiles |
| ST254 / ST326 | Exact item columns, response codes, and aggregation | Optional documented numeric covariates |
| Adjusted regression | Complete model formula and encoding | Explicit ESCS/tutoring interaction model |
| Balance checks | Exact gender and school-type variables, coding, and test | Requires a documented analysis plan |
| Rank tests | Test definition and survey treatment | Not included; requires an appropriate survey-weighted implementation |
| Original environment | Reproducible package versions and environment | Actual versions recorded in the manifest |

If separate questionnaire and cognitive files are used, merge them one-to-one using both country and student keys before running the analysis. Duplicate keys are rejected. International files should not be merged using student IDs alone. SPSS numeric missing codes in CSV files must be converted or configured for each variable. Questionnaire participation by country should be checked before interpreting global estimates.

## Manuscript Numerical Verification

- Table 5's between-group SS of 1,200,000 and within-group SS of 85,000,000, with degrees of freedom of 1 and 149,998, imply a classical F-statistic of approximately **2117.62**, rather than 452.1. A survey-weighted Wald test may differ from the classical SS-based F-statistic. The code reports a separately labelled survey-weighted Wald test.
- Table 4's gap-row SD of **12.4** represents the difference between the two group standard deviations (94.5 and 82.1). The uncertainty of the mean difference is estimated directly by accounting for covariance.
- Using Table 4's sample counts and standard deviations with the stated count-pooled formula produces a standardized difference of approximately **0.269**. Unrounded values and the corresponding estimator should be verified.
- The socioeconomic subgroup sample sizes should be consistent with the total analytical sample of 150,000 students.
- Group standard errors and confidence intervals should be consistent with the combined sampling and plausible-value uncertainty.
- ST297Q03JA represents reported participation in internet- or computer-based supplementary mathematics tutoring rather than a specific AI technology or causal pedagogical intervention.

Conceptual Figures 1–4 and Tables 1–3 and 7–8 are not statistical estimands and are not generated as empirical evidence by the analysis scripts. The code does not independently validate the Pedagogical Equilibrium Model, cognitive load, knowledge internalization, or causal mechanisms.

## Code Validation

The original analysis scripts have undergone unit testing, including verification of Rubin's rules, direct mean-difference calculations, balanced repeated replication (BRR), independent national replicate permutation, and inferential output controls.

End-to-end testing using synthetic data covers CSV processing, regression analysis, socioeconomic subgroup analysis, visualization, and manifest generation. Synthetic weights are used exclusively for software functionality testing and do not constitute validation of the PISA sampling design.

## Software Environment and Reproducibility

The software dependencies use bounded version ranges, and execution manifests record the actual package versions. The original analysis code is provided to support methodological transparency, reproducibility, and independent verification of the statistical procedures.

Exact numerical reproduction requires access to the original analytical dataset, documented sampling settings, variable configurations, and corresponding software environment.
