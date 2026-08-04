# Replication and ML Extension: Decarolis (2015)

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/amin4550/decarolis_table8_replication_ml_extension/blob/main/notebooks/run_in_colab.ipynb)

## Project Overview

This repository contains:

1. A Python replication of Table 8 from Decarolis (2015).
2. A machine-learning extension examining the robustness and heterogeneity of the estimated effect of Low-Income Subsidy weight concentration on Medicare Part D premium growth.
3. Generated tables, diagnostics, figures, reports, and poster materials.

The replication reconstructs the paper’s market-level dataset from the author’s plan-level data and estimates the original OLS and two-stage least-squares specifications.

The ML extension builds on that replication using double/debiased machine learning with an instrumental variable, a pre-specified heterogeneity analysis, stability diagnostics, and an exploratory causal IV forest.

## Paper

Decarolis, Francesco. 2015. “Medicare Part D: Are Insurers Gaming the Low Income Subsidy Design?” *American Economic Review*, 105(4), 1547–1580.

Article and dataset DOI:

```
https://doi.org/10.1257/aer.20130903
```

## Authors

Group 3:

- Hasan Amin
- Abhishek Arya

EC 410K / EC 610I: Machine Learning in Economics  
Wilfrid Laurier University

## Replicated Result

The project replicates Table 8, “Growth of the Basic Premium: OLS and 2SLS Regressions,” from page 1574 of the paper.

The table estimates the relationship between:

- **Outcome:** regional growth in the average basic Medicare Part D premium.
- **Main explanatory variable:** `wLIS4`, the sum of the four largest Low-Income Premium Subsidy Amount weights in a region.
- **Instrument:** the 2006 Medicare Advantage Prescription Drug plan penetration share interacted with an indicator for 2009 and later.
- **Sample:** 170 region-year observations covering 34 regions from 2007 to 2011.
- **Inference:** standard errors clustered by region.

The main published estimates in Column 1 are:

- OLS coefficient: `0.274`
- 2SLS coefficient: `0.543`

The Python replication reproduces all 12 reported `wLIS4` coefficients and their standard errors at the precision displayed in the published table.

The complete comparison is available in:

```
output/original_vs_replicated.csv
```

## Machine-Learning Extension

The ML extension examines whether the paper’s main estimated effect remains robust when the relationships between the controls, treatment, instrument, and outcome are estimated more flexibly.

### Primary Method: DML-IV

The main extension applies a partially linear instrumental-variable double/debiased machine-learning procedure.

The analysis uses:

- region and year fixed effects;
- leave-one-region-out cross-fitting;
- OLS, Lasso, and random-forest nuisance learners;
- the original outcome, treatment, instrument, and market-level controls;
- cluster-robust inference at the region level.

Leaving out an entire region during each cross-fitting step prevents observations from the same region from appearing in both the nuisance-model training and evaluation samples.

### Heterogeneity Analysis

A pre-specified 2SLS interaction analysis tests whether the effect differs according to a region’s initial exposure to insurers that the original paper identifies as responsive to the LIS incentives.

### Stability Analysis

The project evaluates the sensitivity of the main estimates by leaving out one region at a time.

The stability analysis includes:

- full re-estimation of the benchmark 2SLS model after removing each region; and
- a cluster-jackknife stability calculation for the DML-IV orthogonal score.

### Causal IV Forest

An IV causal forest is included as an exploratory appendix analysis. The resulting conditional treatment-effect estimates are unstable in this small sample and are treated as a documented negative result rather than a reliable substantive finding.

## Repository Structure

```
project-root/
├── code/
│   ├── ml_extension.py
│   └── replication.py
├── data/
│   ├── master_data_file.dta
│   └── README.md
├── notebooks/
│   └── run_in_colab.ipynb
├── output/
│   ├── ml_extension/
│   │   ├── appendix_causal_forest_summary.csv
│   │   ├── dml_iv_results.csv
│   │   ├── heterogeneity_2sls.csv
│   │   ├── ml_extension_figure.png
│   │   └── stability_leave_one_region_out.csv
│   ├── original_vs_replicated.csv
│   ├── table4_panel_c_market_summary.csv
│   └── table8_replication.csv
├── poster/
│   └── final_poster.pdf
├── reports/
│   ├── ml_extension_report.pdf
│   └── replication_report.pdf
├── AI_DISCLOSURE.md
├── README.md
└── requirements.txt
```

## Required Data

The required dataset is included in the repository at:

```
data/master_data_file.dta
```

No additional data files need to be downloaded.

Further information about the dataset is provided in:

``` 
data/README.md
```

## Run in Google Colab

The complete replication and machine-learning extension can be run
in Google Colab without installing Python locally.

Click the **Open in Colab** badge at the top of this README. After the
notebook opens, select:

```
Runtime → Run all
```

## Software Requirements

Python 3.10 or later is recommended.

Install the required packages from the repository root using:

```bash
python -m pip install -r requirements.txt
```

The main packages include:

- NumPy
- pandas
- SciPy
- statsmodels
- scikit-learn
- EconML
- Matplotlib

## Running the Analysis

Run all commands from the repository root.

### 1. Run the Replication

```bash
python code/replication.py
```

This script:

- loads the author’s plan-level dataset;
- reconstructs the 170-observation market-level sample;
- creates the variables used in Table 8;
- estimates the six OLS and six 2SLS specifications;
- produces the original-versus-replicated comparison; and
- generates the replication outputs.

### 2. Run the ML Extension

After the replication runs successfully, execute:

```bash
python code/ml_extension.py
```

The ML script imports data-construction and estimation functions from `replication.py`, so the replication script should be run and verified first.

All paths are relative to the repository root. No paths inside the Python scripts need to be edited.

Randomness in the ML extension is controlled using:

``` 
SEED = 42
```

The replication itself is deterministic.

## Expected Outputs

### Replication Outputs

#### `output/table8_replication.csv`

Contains the reconstructed Table 8 results for all six OLS and six 2SLS specifications.

#### `output/original_vs_replicated.csv`

Compares the published and replicated `wLIS4` coefficients, standard errors, and observation counts.

#### `output/table4_panel_c_market_summary.csv`

Contains market-level summary statistics corresponding to Panel C of Table 4.

### ML-Extension Outputs

#### `output/ml_extension/dml_iv_results.csv`

Contains the DML-IV estimates produced using the different nuisance learners.

#### `output/ml_extension/heterogeneity_2sls.csv`

Contains the pre-specified 2SLS heterogeneity results.

#### `output/ml_extension/stability_leave_one_region_out.csv`

Contains the leave-one-region-out stability estimates for the benchmark 2SLS model and the DML-IV procedure.

#### `output/ml_extension/appendix_causal_forest_summary.csv`

Summarizes the exploratory IV causal-forest results and documents their instability.

#### `output/ml_extension/ml_extension_figure.png`

Presents the main replication, DML-IV, heterogeneity, and stability results visually.

## Interpretation

The original 2SLS estimate identifies a local effect associated with the change in the LIS weighting system beginning in 2009.

The ML extension evaluates whether this effect remains when nuisance relationships are estimated flexibly. Machine learning does not independently solve endogeneity or establish a new source of causal identification. The extension continues to rely on the original instrument and its identifying assumptions.

Results from the DML-IV models should therefore be interpreted as robustness extensions of the original instrumental-variable design rather than as entirely separate causal estimates.

## Limitations

- The estimation sample contains only 170 observations and 34 regional clusters.
- The small sample limits the precision of both flexible ML models and heterogeneity estimates.
- The instrument identifies a LATE-type parameter associated with the 2009 LIS reweighting reform.
- The validity of every causal estimate still depends on the relevance, exclusion, and monotonicity assumptions underlying the original instrument.
- Region and year fixed effects are removed through a full-sample linear projection, while the machine-learned nuisance functions are cross-fitted.
- The DML-IV leave-one-region-out stability calculation uses a cluster jackknife on the orthogonal score rather than completely refitting every nuisance learner after each deletion.
- The causal IV forest produces unstable conditional treatment-effect estimates and is retained only as an exploratory negative result.
- Decarolis explains that the original 2SLS estimate may overstate strategic premium manipulation because part of the 2009 change resulted mechanically from the new weighting rules.
- One command in the author’s distributed Stata support file is self-referential as written. The Python reconstruction implements the evident intended variable transformation, which reproduces the published results.

## Reproducibility

Both scripts:

- use relative file paths;
- identify the required input file;
- generate the submitted outputs programmatically;
- document the main data-construction and estimation steps;
- use a fixed random seed where randomness is involved; and
- can be run from beginning to end after the required dataset and Python packages are available.

## Reports and Poster

The final project uses separate reports for the two stages of the work:

1. A replication report explaining the original paper, data, empirical strategy, replication procedure, and comparison with the published Table 8 results.
2. An ML-extension report explaining the machine-learning research question, methods, evaluation, results, interpretation, and limitations.

The conference-style poster is stored at:

```
poster/final_poster.pdf
```

## Generative AI Disclosure

The use of generative AI and AI-assisted coding tools is documented in:

```
AI_DISCLOSURE.md
```

All AI-assisted output was reviewed, tested, and modified as necessary. The group remains responsible for the submitted code, methodological decisions, results, and interpretation.