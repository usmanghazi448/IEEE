# Explainable ML for CVD risk stratification in adults with diabetes (BRFSS 2019–2025, NHANES 2017–2023)

Code accompanying the manuscript:

> M. Azhar, W. Azeem, M. U. Ahmad, K. Khan, and D. A. Dewi, "Temporally Validated Explainable Machine Learning for Cardiovascular Disease Risk Stratification in Adults with Diabetes: A Seven-Cycle BRFSS Analysis (2019–2025)," *IEEE Access*, 2026 (under review).

The repository reproduces the harmonization of seven BRFSS cycles, the development and temporal validation of five model families (logistic regression, random forest, MLP, XGBoost, LightGBM), the TreeSHAP explanations and ablation, and the external validation in NHANES.

## Repository structure

| Path | Contents |
| --- | --- |
| `notebooks/01_brfss_harmonization_and_development.ipynb` | BRFSS 2019–2025 harmonization, Designs A and B, hyperparameter search, temporal test metrics, SHAP, ablation, subgroups, decision curves. Produces `analytic.parquet`. |
| `notebooks/02_nhanes_external_validation.ipynb` | NHANES harmonization, transportable models, external metrics, recalibration, subgroups, SHAP transfer, NHANES decision curves. Requires `analytic.parquet`. |
| `results/` | Every numbered results table of the paper as CSV, BRFSS results reported only in the text, and the full NHANES run output (see below). |
| `figures/` | All ten figures of the paper at 300 dpi. |
| `requirements.txt` | Python packages. |

### Results files

| File | Paper location |
| --- | --- |
| `table02_cohort_characteristics.csv` | Table II |
| `table03_hyperparameters.csv` | Table III |
| `table04_designA_temporal_test_performance.csv` | Table IV |
| `table05_comparison_vs_logistic_regression.csv` | Table V |
| `table06_domain_ablation_xgboost.csv` | Table VI |
| `table07_nhanes_external_validation.csv` | Table VII |
| `table08_nhanes_subgroups.csv` | Table VIII |
| `table09_decision_curve_designA.csv` | Table IX |
| `table10_decision_curve_nhanes.csv` | Table X |
| `brfss_results_reported_in_text.json` | Sections IV-A, IV-E to IV-H: SHAP importances, domain attributions, odds ratios, explanation stability, risk factor model, per-year and subgroup AUROC, sensitivity analyses |
| `nhanes_results_full.json` | Complete NHANES output: metrics with CIs, paired differences, recalibration, calibration deciles, subgroups, outcome components, walking-cutoff sensitivity, cohort description, SHAP importances in both surveys |
| `nhanes_dca_key_thresholds.json` | NHANES net benefit at 10–40% thresholds with paired bootstrap CIs, and the threshold range in which each model beats both default strategies |

### Figures

| File | Paper figure |
| --- | --- |
| `fig01_study_design_pipeline.png` | Fig. 1 |
| `fig02_discrimination_designA.png` | Fig. 2 |
| `fig03_calibration_designA.png` | Fig. 3 |
| `fig04_shap_global_importance.png` | Fig. 4 |
| `fig05_shap_dependence.png` | Fig. 5 |
| `fig06_shap_local_explanations.png` | Fig. 6 |
| `fig07_ablation_and_subgroups.png` | Fig. 7 |
| `fig08_nhanes_external_validation.png` | Fig. 8 |
| `fig09_decision_curve_designA.png` | Fig. 9 |
| `fig10_decision_curve_nhanes.png` | Fig. 10 |

## Data

No survey data are redistributed here. Both sources are public:

- BRFSS annual data, 2019–2025: <https://www.cdc.gov/brfss/annual_data/>
- NHANES 2017–March 2020 pre-pandemic and August 2021–August 2023 files: <https://wwwn.cdc.gov/nchs/nhanes/>

The NHANES notebook downloads its files directly from CDC.

## How to run

1. Run `01_brfss_harmonization_and_development.ipynb` after placing the BRFSS files where the notebook expects them. It writes `analytic.parquet` (387,718 adults with diagnosed diabetes).
2. Run `02_nhanes_external_validation.ipynb` (Google Colab: Runtime → Run all) and upload `analytic.parquet` when prompted. All numbers are printed in the final cell.

Fixed settings: random seed 42; Design A hyperparameters from Table III of the paper; 500 bootstrap resamples.

## Note on difficulty walking in NHANES

Difficulty walking is harmonized from FNQ440 for 2021–2023. For 2017–March 2020 no linkable public item exists: the 2019–2020 functioning items are released only through the NCHS Research Data Center, and the 2017–2018 physical functioning file (PFQ_J) does not merge with the pre-pandemic files' respondent identifiers. The item is therefore missing for that cycle, as stated in the paper.

## Citation

See `CITATION.cff`. Please cite the paper and the Zenodo archive of this repository.

## License

Code is released under the MIT License (see `LICENSE`).
