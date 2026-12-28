# Data Directory

This directory is designated for storing the OECD PISA 2022 student dataset required to execute the original analysis scripts. Downloaded datasets and selected student identifiers must remain local and must not be committed to the public repository.

## Dataset Requirements

The original analysis code uses the PISA 2022 student dataset containing questionnaire responses, socioeconomic status (ESCS), ten mathematics plausible values, final student weights, and replicate weights. Raw cognitive-item responses are not required for the implemented statistical analyses.

If the required variables are obtained from separate files, perform a one-to-one merge using both country and student identifiers. Verify the resulting sample counts and identifier uniqueness before executing the analysis. Student identifiers alone must not be used to merge records across countries.

## Data Preparation

For CSV files, convert SPSS user-defined missing-value codes to null values or explicitly configure them under `missing_codes` in `configs/analysis.json` for each relevant variable.

For SAV files, the original analysis scripts retain numeric response codes and use `pyreadstat` to convert user-defined missing values to `NaN` according to its default settings.

All variable definitions, response codes, missing-value conventions, and weight configurations should be verified against the official OECD PISA 2022 codebook.

## Data Availability and Confidentiality

The original analysis scripts are provided to facilitate research transparency, reproducibility, and independent verification. The dataset can be obtained directly from the [official OECD PISA 2022 database](https://www.oecd.org/en/data/datasets/pisa-2022-database.html).

Downloaded datasets, individual student identifiers, and locally generated student-level files must not be publicly distributed through this repository. All data usage must comply with the applicable OECD terms and conditions.
