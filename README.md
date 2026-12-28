# From Chalkboards to Chatbots: PISA 2022 Original Analysis Code

## Overview

This repository contains the original analysis code developed for the study using the OECD Programme for International Student Assessment (PISA) 2022 database.

The repository provides Python scripts, statistical analysis procedures, configuration files, validation tests, and documentation to facilitate methodological transparency, reproducibility, and independent verification of the reported findings.

The analytical framework incorporates survey-weighted estimation, mathematics plausible values, balanced repeated replication (BRR) with Fay's adjustment, socioeconomic subgroup analysis, and statistical visualization.

## Installation and Demonstration

Use Python 3.11 or 3.12. From this directory:

```bash
python -m venv .venv
# Linux/macOS:
source .venv/bin/activate
# Windows PowerShell:
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m unittest discover -s tests -v
python src/make_demo.py
python src/run_analysis.py --data data/synthetic_demo.csv --config configs/demo.json --output outputs/demo
```

The synthetic demonstration dataset and artificial survey weights are provided exclusively for testing software functionality. They do not represent the actual PISA sampling design or empirical findings.

## Running the Original Analysis Code with OECD Data

1. Obtain the [OECD PISA 2022 student data and codebook](https://www.oecd.org/en/data/datasets/pisa-2022-database.html). Place the downloaded student file in `data/`. CSV, Parquet, SAV, and ZSAV formats are supported. The student file must contain the relevant questionnaire variables, ESCS, ten mathematics plausible values, and all required student weights. Raw cognitive-item responses are not required.

2. Inspect the official codebook and configure `yes_code` and `no_code` for `ST297Q03JA` in `configs/analysis.json`. Set `response_codes_verified` to `true` after verification. Confirm the configured student identifiers, variable names, and weight definitions against the downloaded data release.

3. For CSV exports, ensure that missing-value codes are converted to null values or explicitly specified for each variable in `missing_codes`, for example, `{"COLUMN_NAME": [97, 98, 99]}`, according to the official codebook. Missing-value definitions must be configured separately for the relevant variables. SAV files are processed using numeric response codes and pyreadstat's default handling of user-defined missing values.

4. Execute the analysis:

```bash
python src/run_analysis.py --data data/YOUR_STUDENT_FILE.sav --config configs/analysis.json --output outputs/real_analysis
```

The original analysis code supports configurable sample sizes and sampling settings. Set `sample_n: null` to conduct analysis using the complete eligible sample or `sample_n: 150000` to select a 150,000-student subsample using the implemented sampling procedure.

The random seed, proportional allocation, and sample selection settings are documented to facilitate reproducibility. Point weights are adjusted for second-phase inclusion probabilities under the implemented subsampling option.

Standard errors, confidence intervals, and p-values are suppressed under this additional subsampling configuration because the supplied PISA replicate weights do not independently account for additional sampling variance. Exact inferential reproduction of the manuscript's subsample analysis requires the corresponding original sampling configuration and an appropriate variance estimation procedure.

## Statistical Analyses and Implementation

| Component | Implementation |
|---|---|
| Eligibility | Valid tutoring response, ESCS, all ten mathematics plausible values, configured covariates, valid identifiers, and student weights |
| Group comparison | Weighted means, descriptive standard deviations, mean differences, and standardized mean differences |
| Uncertainty estimation | 80 Fay BRR replicate weights per plausible value, independent country variance contributions, and Rubin's pooling rules |
| Hypothesis testing | Asymptotic two-group survey-weighted Wald test |
| Socioeconomic analysis | Q1, Q2–Q3, and Q4 based on unweighted global rank quartiles, with fixed boundaries during replication |
| Regression functionality | `math ~ 1 + tutoring + ESCS + tutoring*ESCS`, with optional configured numerical covariates |
| Distribution analysis | Plausible-value-specific weighted quantiles and aggregate statistical visualizations |
| Reproducibility | Sample allocation, locally retained student identifiers, input SHA-256 checksum, configuration settings, and software versions |

## Generated Output Files

| Output | Description |
|---|---|
| `overall_estimates.csv` | Pooled estimates, standard errors, approximate confidence intervals, and p-values |
| `per_pv_estimates.csv` | Statistical estimates calculated separately for each plausible value |
| `within_covariance.csv` | Within-imputation sampling covariance |
| `between_covariance.csv` | Between-imputation covariance |
| `total_covariance.csv` | Combined sampling and imputation covariance |
| `group_wald_test.csv` | Survey-weighted Wald test with one degree of freedom |
| `escs_estimates.csv` | Socioeconomic subgroup estimates and sample counts |
| `weighted_quantiles_per_pv.csv` | Weighted quantiles calculated separately for each plausible value |
| `group_means.png` | Weighted group mean visualization |
| `weighted_distributions.png` | Weighted mathematics performance distributions |
| `sampling_audit.csv` | Country allocation and second-phase inclusion probabilities |
| `selected_ids_LOCAL_ONLY.csv` | Locally retained student identifiers for reproducibility; not for public distribution |
| `run_manifest.json` | Analysis configurations, dataset checksum, sample counts, software versions, and methodological considerations |

Covariance estimates and inferential statistics are available under the supported full-sample inference configuration.

The general estimation output includes p-values for multiple statistical quantities. Interpretation should focus on the primary research hypotheses and prespecified statistical contrasts. Tests associated with descriptive standard deviations and regression intercepts should not be interpreted as substantive findings. No multiplicity adjustment is applied.

## Methodological Documentation

Additional information regarding statistical procedures and reproducibility is available in:

- [Statistical Definitions and Analytical Framework](docs/METHODOLOGY.md)
- [Reproducibility and Manuscript Verification](docs/REPRODUCIBILITY_NOTES.md)

The tutoring indicator `ST297Q03JA` measures reported participation in internet- or computer-based supplementary mathematics tutoring. It does not specifically identify generative AI use, chatbot-based instruction, or teacher replacement.

Given the cross-sectional nature of PISA 2022, the statistical findings represent associations rather than causal effects. The Pedagogical Equilibrium Model and cognitive-load mechanisms are conceptual perspectives that cannot be directly validated using the selected variables.

## Code Availability and Reproducibility

The original analysis scripts are provided to facilitate transparency, reproducibility, and independent verification of the statistical procedures described in the manuscript.

The repository includes source code, configuration files, methodological documentation, and software validation tests. Mathematical unit testing and end-to-end execution using synthetic data have been conducted to assess software functionality.

Exact numerical reproduction requires the original analytical dataset, corresponding sampling settings, variable configurations, and software environment.

Generated outputs are stored locally and excluded from Git version control. Review the analytical results and `run_manifest.json` before selectively publishing aggregate outputs. Student-level identifiers and restricted data files must not be publicly distributed.

## GitHub Repository

Suggested repository name:

`chalkboards-to-chatbots-pisa2022`

The repository should include the original source code, configuration files, documentation, tests, `.github/`, and `.gitignore`.

The `data/` and `outputs/` directories should contain only their respective README files in the public repository. The `.gitignore` file excludes local data and generated outputs when using Git but does not prevent manual browser uploads.

For command-line publication, replace the example repository URL with the corresponding GitHub repository address:

```bash
git init
git add .
git commit -m "Release original PISA 2022 analysis code and documentation"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
git push -u origin main
```

## License and Citation

The original analysis code is made available for research transparency and independent methodological verification.

The authors should specify the applicable software license and include the final manuscript citation and DOI before the archival release. Public availability alone does not grant unrestricted software reuse rights.

The OECD PISA 2022 dataset remains subject to its respective data usage terms and conditions.
