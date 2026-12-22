# Figures and tables: compressive strength (CS)

Use the files in `pdf/` for the article (vector) and those in `png/` (300 dpi) for Word or slides. Tables are in `tables/`.

All scores are computed on measured (non-synthetic) samples only, over 4 random train/test splits ("seeds") grouped by formulation: no formulation appears in both training and test sets. Values are mean ± standard deviation over the 4 seeds. Unless stated otherwise, models are trained on measured and synthetic data; hyperparameters are selected by 5-fold cross-validation grouped by formulation and scored on measured samples only.

## Main figures

| File | Suggested caption |
|---|---|
| `fig1_predicted_vs_measured` | Predicted versus measured compressive strength on the test sets of the four seeds. Solid line: 1:1; shaded area: ±20% of the measured value. |
| `fig2_residuals` | Residuals (predicted − measured) versus predicted strength, and their distribution for each model. |
| `fig3_taylor_diagram` | Taylor diagram of the four models, normalized by the standard deviation of the measured values. Large markers: mean over seeds; small markers: individual seeds; dashed arcs: centered RMSE. |
| `fig4_rec_curve` | Regression error characteristic (REC) curves: fraction of test predictions within a given absolute error. AOC: area over the curve, equal to the mean absolute error of the pooled predictions. The x-axis is cut at 12 MPa; some linear regression and ANN errors are larger. |
| `fig5_error_by_age` | Mean absolute error by curing age (mean ± SD over seeds). |
| `fig6_train_test_gap` | Training and test R² (mean ± SD over seeds) and the gap between them. |
| `fig7_pairwise_differences` | Pairwise differences in mean absolute error, averaged by formulation, with 95% bootstrap confidence intervals. P-values: Wilcoxon signed-rank test with Holm correction. |
| `fig8_augmentation_effect` | Test performance of Random Forest and XGBoost trained without and with synthetic data, on identical test samples. Thin lines: individual seeds; thick lines: mean ± SD. The y-axes do not start at zero. |

## Supplementary figures

| File | Suggested caption |
|---|---|
| `figS1_model_comparison` | Test R², MAE and RMSE of the four models (mean ± SD over seeds). |
| `figS2_r2_per_seed` | Test R² of each model for each seed. |

## Tables

| File | Content |
|---|---|
| `table1_metrics.csv` | Test metrics of the four models |
| `table2_pairwise_tests.csv` | Pairwise statistical tests (data of Figure 7) |
| `table3_augmentation.csv` | Random Forest and XGBoost with and without synthetic data |

## Reading note

The large ANN standard deviation comes mainly from seed 9578. In that split, formulation 60 (`chanvre 15` = 4.0) lies far outside the training range (maximum 0.8). The ANN extrapolates to negative strengths there, and this formulation alone accounts for 66% of the squared error of that seed.

## Regenerating

Figures 1–7, S1, S2 and tables 1–2: section "Figures pour l'article" of `../compare_models.ipynb` (no retraining needed). Figure 8 and table 3: `../compare_no_augmentation.ipynb`.
