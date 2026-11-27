# From Shot to Goal: Building and Evaluating an Interpretable NHL Expected Goals Model

**COMP 9170 — Data Science**  
British Columbia Institute of Technology  
School of Computing and Academic Studies

**Authors:** Sahil Janjua and Rajbir Bains

---

## Overview

Expected goals (xG) models estimate the probability that a shot results in a goal based on its characteristics and surrounding game context.

This project investigates whether incorporating contextual hockey information improves NHL scoring probability estimation beyond conventional shot characteristics such as distance, angle, and shot type.

Using over two million historical NHL shot observations, this study develops, evaluates, and interprets two regularized logistic regression models within a chronological experimental framework.

The research emphasizes predictive performance, probability calibration, statistical uncertainty, temporal generalization, and model interpretability.

## Research Question

Does incorporating contextual hockey information improve interpretable expected goals estimation beyond conventional shot characteristics?

### Research Objectives

- Develop a basic expected goals model using shot distance, angle, and type.
- Develop an expanded model incorporating additional game-context features.
- Evaluate predictive performance on independent chronological test seasons.
- Assess probability quality, discrimination, and calibration.
- Quantify statistical uncertainty using paired game-level bootstrap resampling.
- Investigate robustness through methodological sensitivity analyses.
- Compare predictions against MoneyPuck's published expected goals probabilities.
- Interpret fitted model relationships and individual predictions.
- Investigate predictive performance across hockey-specific situations.

---

## Key Findings

The expanded model achieves a **2.2079% reduction in independent test log loss** relative to the basic model.

A paired game-level bootstrap produces a 95% confidence interval entirely above zero, providing statistical evidence supporting the overall predictive contribution of contextual information.

However, improvements are heterogeneous:

- Empty-net opportunities exhibit a 57.12% reduction in log loss.
- Occupied-net opportunities exhibit a 1.11% deterioration.
- Rebound opportunities exhibit a 10.88% deterioration.
- Shot distance remains the dominant contributor to predicted log-odds variation.
- Several contextual characteristics exhibit substantial temporal instability.
- Improved discrimination does not necessarily imply improved probability calibration.

The overall predictive improvement is primarily concentrated in empty-net situations rather than representing universal improvement across hockey situations.

---

## Dataset

Historical NHL shot-level data were obtained from MoneyPuck, covering the 2007–08 through 2025–26 seasons.

**Data source:** [MoneyPuck Data Downloads](https://moneypuck.com/data.htm)

### Dataset Summary

| Measurement | Value |
| :--- | ---: |
| Original shot observations | 2,079,359 |
| Processed shot observations | 2,077,817 |
| Observed goals | 140,065 |
| Distinct games | 24,536 |
| NHL seasons | 19 |
| Duplicate observations removed | 1,541 |
| Invalid shootout observation removed | 1 |

The preprocessing workflow addresses duplicate observations, missing information, invalid values, feature engineering, and chronological partitioning.

### Chronological Data Partitioning

| Partition | Seasons | Shots | Goals |
| :--- | :--- | ---: | ---: |
| Training | 2007–08 to 2021–22 | 1,594,178 | 105,715 |
| Validation | 2022–23 to 2023–24 | 244,498 | 17,357 |
| Testing | 2024–25 to 2025–26 | 239,141 | 16,993 |
| Total | 2007–08 to 2025–26 | 2,077,817 | 140,065 |

The chronological design prevents future test observations from being used for model training or hyperparameter selection.

All preprocessing parameters are fitted using training observations only.

---

## Modeling Approach

### Reference Baseline

The constant-probability baseline assigns every shot the observed training scoring probability of approximately 6.6313%.

### M1 — Basic Expected Goals Model

The basic model uses three conventional shot characteristics:

| Predictor | Description |
| :--- | :--- |
| arenaAdjustedShotDistance | Arena-adjusted distance from the net |
| shotAngleAdjusted | Adjusted shot angle |
| shotType | Recorded shot type |

### M2 — Expanded Expected Goals Model

The expanded model retains all three basic predictors and incorporates ten additional contextual predictors:

| Predictor | Description |
| :--- | :--- |
| timeSinceLastEvent | Time elapsed since the preceding event |
| distanceFromLastEvent | Distance from the preceding event |
| shootingSkaters | Number of shooting-team skaters |
| defendingSkaters | Number of defending-team skaters |
| scoreDifferential | Shooting-team score differential |
| shotRebound | Rebound indicator |
| shotRush | Rush indicator |
| shotOnEmptyNet | Empty-net indicator |
| lastEventCategory | Preceding event category |
| offWingStatus | Off-wing shooting classification |

### Final Model Configuration

Both primary models use L2-regularized logistic regression with training-fitted preprocessing.

| Configuration | Basic Model | Expanded Model |
| :--- | ---: | ---: |
| Original predictors | 3 | 13 |
| Encoded features | 18 | 40 |
| Geometry representation | B-splines | B-splines |
| Regularization parameter (C) | 0.01 | 0.01 |
| Optimization solver | L-BFGS | L-BFGS |

The preprocessing framework incorporates:

- Median imputation for numerical predictors.
- Numerical feature standardization.
- Quadratic B-spline representations for shot distance and angle.
- One-hot encoding for categorical predictors.
- Training-derived grouping of infrequent preceding-event categories.
- Binary contextual indicators.

Model configurations are selected using validation log loss.

All fitted models and experimental settings are frozen before independent test performance is examined.

---

## Evaluation Methodology

The following probability evaluation metrics are used:

| Metric | Interpretation |
| :--- | :--- |
| Log loss | Primary criterion measuring probabilistic prediction quality |
| Brier score | Mean squared probability prediction error |
| ROC AUC | Discrimination between goals and non-goals |
| Average precision | Precision-recall performance under class imbalance |
| Expected calibration error | Descriptive agreement between predicted and observed probabilities |

Additional evaluation procedures include:

- Reliability diagrams and probability distributions.
- ROC and precision-recall curves.
- Season-specific performance evaluation.
- Paired game-level bootstrap confidence intervals.
- Independent sensitivity analyses.
- Hockey-specific subgroup evaluation.
- Population-weighted performance decomposition.

No models are refitted, recalibrated, or selected using independent test performance.

---

## Independent Test Results

The final evaluation uses 239,141 shots from 2,792 NHL games.

| Model | Log Loss ↓ | Brier Score ↓ | ROC AUC ↑ | Average Precision ↑ |
| :--- | ---: | ---: | ---: | ---: |
| Constant baseline | 0.256546 | 0.066032 | 0.500000 | 0.071058 |
| M1 — Basic | 0.238081 | 0.063773 | 0.715353 | 0.145957 |
| M2 — Expanded | 0.232824 | 0.063006 | 0.740746 | 0.190348 |
| MoneyPuck | 0.220197 | 0.059485 | 0.777429 | 0.272150 |

The expanded model outperforms the basic model across all four evaluation metrics.

MoneyPuck achieves the strongest overall performance. However, its training-data independence has not been established, so the comparison is descriptive rather than a controlled comparison of independently trained models.

![Independent Test Performance](outputs/figures/evaluation_01_overall_test_performance.png)

### Statistical Validation

Statistical uncertainty is estimated using a paired, season-stratified game-level bootstrap.

| Measurement | Result |
| :--- | ---: |
| Bootstrap replicates | 2,000 |
| Independent test games | 2,792 |
| Absolute log-loss reduction | 0.00525647 |
| Relative log-loss reduction | 2.2079% |
| Bootstrap standard error | 0.00036814 |
| 95% confidence interval | [0.00455568, 0.00600383] |

The confidence interval is entirely above zero, supporting superior overall test log loss for the expanded model under the specified bootstrap assumptions.

![Bootstrap Confidence Interval](outputs/figures/evaluation_05_bootstrap_confidence_interval.png)

### Temporal Generalization

| Population | Basic Log Loss | Expanded Log Loss | Relative Improvement |
| :--- | ---: | ---: | ---: |
| Validation | 0.236337 | 0.228771 | 3.2017% |
| Test: 2024–25 | 0.235160 | 0.228800 | 2.7046% |
| Test: 2025–26 | 0.241016 | 0.236869 | 1.7208% |
| Pooled independent test | 0.238081 | 0.232824 | 2.2079% |

The expanded model demonstrates consistent directional improvement across both independent test seasons, although the magnitude of improvement decreases over time.

![Temporal Generalization](outputs/figures/evaluation_04_temporal_generalization.png)

### Sensitivity Analysis

Five additional fitted models investigate three methodological concerns.

| Experimental Configuration | Validation Improvement | Test Improvement |
| :--- | ---: | ---: |
| Primary specification | 3.2017% | 2.2079% |
| Raw shot distance | 3.2204% | 2.2740% |
| Without score differential | 3.2063% | 2.2283% |
| Unknown shot type suppressed | 3.1764% | 2.1586% |

The expanded model maintains superior overall log loss across all four comparisons.

![Independent Sensitivity Analysis](outputs/figures/evaluation_06_independent_robustness.png)

### Probability Calibration

Despite improved predictive discrimination, the expanded model exhibits greater aggregate overprediction than the basic model.

| Model | Expected Calibration Error | Expected Goals |
| :--- | ---: | ---: |
| Constant baseline | 0.004745 | 15,858.20 |
| Basic | 0.007837 | 17,444.75 |
| Expanded | 0.011407 | 18,340.49 |
| MoneyPuck | 0.014000 | 17,315.74 |

The independent test population contains 16,993 observed goals.

Expected calibration error is interpreted alongside other metrics because it depends on probability binning and does not independently measure discrimination.

![Probability Calibration](outputs/figures/evaluation_02_probability_calibration.png)

---

## Hockey-Specific Findings

Contextual information does not uniformly improve predictive performance across hockey situations.

| Hockey Situation | Test Shots | Relative Log-Loss Improvement |
| :--- | ---: | ---: |
| Empty net | 1,992 | +57.12% |
| Occupied net | 237,149 | -1.11% |
| Non-rebound | 220,620 | +3.86% |
| Rebound | 18,521 | -10.88% |
| Even manpower | 193,447 | -0.90% |
| Skater advantage | 38,491 | -1.55% |
| Skater disadvantage | 7,199 | +41.14% |

Empty-net observations represent less than one percent of the independent test population but contribute more than the net overall log-loss improvement.

Joint contextual analysis further demonstrates that the apparent improvement among skater-disadvantage observations is concentrated in empty-net situations.

Among occupied-net shots, the expanded model does not improve log loss within any of the three known manpower categories.

These results demonstrate the importance of subgroup analysis when interpreting aggregate model performance.

![Hockey-Specific Subgroup Performance](outputs/figures/evaluation_07_hockey_subgroup_improvements.png)

---

## Model Interpretability

The fitted logistic regression models permit exact additive decomposition on the log-odds scale.

Interpretability analyses include:

- Fitted coefficient extraction.
- Conditional odds-ratio analysis.
- Categorical reference contrasts.
- Nonlinear spline geometry relationships.
- Grouped original predictor contributions.
- Individual shot explanations.
- Joint hockey situation analysis.
- Temporal contextual stability analysis.

All 58 fitted feature coefficients are examined, and both primary models' predictions are reconstructed using their original predictor contributions.

### Conditional Contextual Associations

| Predictor Change | Fitted Odds Ratio |
| :--- | ---: |
| Empty net: 0 to 1 | 59.001 |
| Rebound: 0 to 1 | 2.530 |
| Rush: 0 to 1 | 1.450 |
| Additional shooting skater | 1.148 |
| Additional defending skater | 0.683 |
| Additional five seconds since preceding event | 0.974 |
| Additional ten feet from preceding event | 1.012 |
| Additional goal in score differential | 1.026 |

These estimates describe fitted conditional associations, holding other model inputs constant. They do not establish causal relationships or represent direct probability multipliers.

![Conditional Odds Ratios](outputs/figures/interpretability_01_odds_ratios.png)

### Nonlinear Geometry Relationships

Shot distance remains the dominant contributor to predicted log-odds variation in both models.

The fitted spline representations capture nonlinear distance and angle relationships without requiring a less transparent model family.

![Nonlinear Geometry Relationships](outputs/figures/interpretability_02_nonlinear_geometry.png)

### Grouped Feature Contributions

Individual transformed coefficients are grouped according to their original predictors.

This permits exact reconstruction of the fitted predictions and descriptive comparison of predictor contributions across the independent test population.

![Grouped Feature Contributions](outputs/figures/interpretability_03_feature_contributions.png)

### Individual Prediction Explanations

Four actual test shots are selected using their respective subgroup median shot distances.

The selection procedure does not depend on observed outcomes or model prediction magnitudes.

| Hockey Situation | Basic xG | Expanded xG | MoneyPuck xG | Outcome |
| :--- | ---: | ---: | ---: | :--- |
| Conventional wrist shot | 3.88% | 3.21% | 1.75% | Non-goal |
| Occupied-net rebound | 9.57% | 19.77% | 14.50% | Non-goal |
| Empty-net opportunity | 3.37% | 44.63% | 68.90% | Goal |
| Skater advantage | 7.47% | 8.02% | 2.58% | Non-goal |

The individual explanations illustrate the internal prediction mechanisms of the fitted models rather than independently establishing predictive accuracy.

![Individual Shot Explanations](outputs/figures/interpretability_04_individual_shot_explanations.png)

### Temporal Contextual Stability

Several contextual characteristics exhibit substantial changes in prevalence and observed scoring frequency.

For example, rebound scoring frequency decreases from 21.49% during training to 11.07% during the 2025–26 test season.

Such differences may contribute to temporal calibration limitations.

However, the underlying mechanisms cannot be established from the available observational data.

![Temporal Contextual Stability](outputs/figures/interpretability_05_temporal_context_stability.png)

---

## Repository Structure

```text
nhl-xg-project/
│
├── config/
│   ├── features.json
│   └── experiment_freeze.json
│
├── data/
│   ├── raw/
│   └── processed/
│
├── models/
│
├── notebooks/
│   ├── 01_data_audit.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_exploratory_data_analysis.ipynb
│   ├── 04_predictive_modeling.ipynb
│   ├── 05_model_evaluation.ipynb
│   └── 06_model_interpretability.ipynb
│
├── outputs/
│   ├── figures/
│   └── tables/
│
├── .gitignore
├── requirements.txt
└── README.md
```

Raw datasets, processed datasets, virtual environments, and serialized model artifacts are excluded from Git.

These files are generated or obtained separately during reproduction of the research workflow.

The repository contains the complete analytical notebooks, experimental configurations, exported research tables, and visualizations.

---

## Research Workflow

| Notebook | Description |
| :--- | :--- |
| [01 — Data Audit](notebooks/01_data_audit.ipynb) | Dataset inspection, data quality assessment, duplicate detection, and predictor provenance |
| [02 — Preprocessing](notebooks/02_preprocessing.ipynb) | Data cleaning, feature engineering, chronological partitioning, and integrity verification |
| [03 — Exploratory Data Analysis](notebooks/03_exploratory_data_analysis.ipynb) | Training-only analysis of shot geometry, contextual information, and scoring relationships |
| [04 — Predictive Modeling](notebooks/04_predictive_modeling.ipynb) | Training, hyperparameter optimization, spline selection, sensitivity experiments, and experimental freeze |
| [05 — Model Evaluation](notebooks/05_model_evaluation.ipynb) | Independent test evaluation, calibration, statistical validation, and subgroup analysis |
| [06 — Model Interpretability](notebooks/06_model_interpretability.ipynb) | Coefficients, odds ratios, geometry relationships, prediction decomposition, and hockey-specific insights |

---

## Technology Stack

| Technology | Purpose |
| :--- | :--- |
| Python 3.12 | Programming language |
| pandas | Data manipulation and analysis |
| NumPy | Numerical computation |
| scikit-learn | Machine learning and preprocessing |
| SciPy | Scientific computation |
| PyArrow | Parquet dataset storage |
| Matplotlib | Research visualization |
| Seaborn | Statistical visualization |
| Joblib | Model serialization |
| Jupyter Notebook | Reproducible analytical workflow |
| Git and GitHub | Version control |

---

## Installation and Reproducibility

### 1. Clone the Repository

```bash
git clone https://github.com/SahilJ10319/nhl-expected-goals.git
cd nhl-expected-goals
```

### 2. Create a Virtual Environment

macOS or Linux:

```bash
python3.12 -m venv .venv
source .venv/bin/activate
```

Windows PowerShell:

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install Dependencies

```bash
python -m pip install -r requirements.txt
```

The requirements file records the software dependencies used during development.

### 4. Prepare Project Directories

Create the following directories if they are not already present:

```bash
mkdir -p data/raw data/processed models outputs/figures outputs/tables
```

On Windows, the directories may also be created manually.

### 5. Download the Dataset

Visit:

https://moneypuck.com/data.htm

Obtain the historical shot dataset covering the 2007–08 through 2025–26 NHL seasons and the corresponding data dictionary.

The notebooks expect the following local files:

```text
data/raw/shots_2007-2025.zip
data/raw/MoneyPuck_Shot_Data_Dictionary.csv
```

The ZIP archive should contain the corresponding historical shot CSV.

Dataset versions may change if the provider updates its published files. Exact reproduction therefore requires the same source data snapshot used during the original study.

### 6. Execute the Notebooks

Open the notebooks using Jupyter Notebook, JupyterLab, or Visual Studio Code.

Select the Python interpreter associated with `.venv`.

Execute the six notebooks in numerical order using a fresh kernel for each notebook.

```text
01 → 02 → 03 → 04 → 05 → 06
```

The execution sequence generates the processed dataset, fitted model artifacts, experimental configurations, evaluation results, and interpretability outputs.

### 7. Experimental Integrity

Notebook 04 generates the frozen fitted model artifacts and experimental configuration.

Notebook 05 verifies the frozen artifacts before evaluating independent test observations.

Notebook 06 verifies that the original fitted models reproduce the predictions generated during independent evaluation.

The experimental configuration records dataset and model checksums, model settings, software versions, and evaluation parameters.

When reproducing the study from scratch, preserve the committed experimental configuration as a reference to the original experiment.

Notebook 04 may regenerate the local configuration and serialized artifacts. Byte-identical checksums across separate reproductions are not guaranteed, particularly when software environments or serialization details differ.

The regenerated artifacts and their associated configuration must remain internally consistent.

Do not retrain or modify the models between Notebooks 05 and 06.

---

## Research Outputs

The completed research workflow includes:

| Deliverable | Quantity |
| :--- | ---: |
| Analytical notebooks | 6 |
| Research figures | 28 |
| Frozen primary models | 2 |
| Frozen sensitivity models | 5 |
| Independent test probability estimates | 2,152,269 |
| Bootstrap replicates | 2,000 |
| Fitted coefficients interpreted | 58 |
| Individual shots explained | 4 |

All exported research figures are available in [`outputs/figures/`](outputs/figures/).

All exported analytical tables are available in [`outputs/tables/`](outputs/tables/).

---

## Research Limitations

- The observational research design does not establish causal relationships.
- Temporal distribution shifts may affect predictive performance and calibration.
- Overall predictive improvements are not uniform across hockey situations.
- Provider-derived features may exhibit changing recording practices or uncertain prediction-time availability.
- Unknown shot-type information demonstrates temporal instability.
- Additive logistic regression does not explicitly represent complex predictor interactions.
- MoneyPuck's training-data independence has not been established.
- Bootstrap confidence intervals remain conditional on the fitted models and evaluated test seasons.
- Subgroup analyses are descriptive and do not establish subgroup-specific statistical significance.
- Detailed player positioning, goaltender positioning, passing sequences, and puck movement are not explicitly modeled.

## Future Research

Potential extensions include:

- Interpretable interaction terms between shot characteristics.
- Separate modeling of occupied-net and empty-net situations.
- Temporally adaptive training and validation.
- Improved probability calibration.
- More stable treatment of missing information.
- Alternative interpretable model families.
- Integration of player-tracking and goaltender information.
- Further investigation of contextual feature provenance.

---

## Conclusion

The results provide statistical evidence that incorporating contextual hockey information improves overall NHL expected goals estimation beyond conventional shot characteristics within the investigated model family and dataset.

However, the predictive improvement is heterogeneous and primarily concentrated in particular hockey situations, especially empty-net opportunities.

The study demonstrates the importance of evaluating predictive performance, calibration, statistical uncertainty, temporal stability, and model interpretability together.

---

## Project Status

**Completed — Data Science Implementation**

All six analytical notebooks have successfully completed their analytical verification checks.

The experimental models remain frozen, and independent evaluation and interpretability analyses are complete.

## Authors

- Sahil Janjua
- Rajbir Bains

British Columbia Institute of Technology  
COMP 9170 — Data Science

## Data Attribution

Historical NHL shot-event data and external expected goals probabilities are provided by [MoneyPuck](https://moneypuck.com/).

This project was developed for academic research and educational purposes.