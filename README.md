# Predicting High-Grade CIN Prevalence (HPV16 / HPV18) from Country-Level Health Indicators

Regression models that estimate the prevalence of high-grade cervical intraepithelial neoplasia (CIN) caused by HPV16 and HPV18, using socio-economic and health-system indicators for **192 countries**.

Project for the Intelligent Data Analysis (IDA) lab, M.Tech Data Science & AI, IIT Madras Zanzibar.

## Approach
1. **Data cleaning.** Profiled 70 raw columns. Dropped identifiers and cancer-outcome variables (incidence, mortality, NCC/Low-CIN counts) to **prevent target leakage**, then removed columns with very high missingness.
2. **Imputation and scaling.** Median, KNN and iterative (MICE-style) imputation, with power transforms and standard scaling.
3. **Modelling.** Compared Linear Regression, Random Forest, SVR and XGBoost on a train/validation/test split (124 / 34 / 34).
4. **Tuning.** Randomized search with repeated K-fold cross-validation (450 fits per model).
5. **Extensions.**
   - SMOGN resampling for the imbalanced regression target.
   - Response-based knowledge distillation with confidence-weighted soft targets.
   - Kruskal-Wallis-based computationally efficient feature selection (KW-CEFS), also applied to India's NFHS-5 factsheet data.

## Results (held-out test set)
| Target | Best model | Test R² | MAE (prevalence %) | RMSE |
|---|---|---|---|---|
| HPV16 high-CIN | Random Forest | 0.50 | 4.07 | 5.84 |
| HPV18 high-CIN | XGBoost | 0.40 | 1.07 | 1.84 |

After tuning, the best cross-validated RMSE was 5.56 for HPV16 (XGBoost) and 1.67 for HPV18 (Random Forest).

**Most important features (HPV16):** HPV vaccine coverage, physicians per 1,000 people, Human Development Index, life expectancy and GNI per capita. HPV vaccine coverage alone accounts for most of the model's predictive importance.

![Figure 1](images/figure_1.png)

![Figure 2](images/figure_2.png)

## Run it
```bash
pip install -r requirements.txt
jupyter notebook hpv_cin_prevalence_prediction.ipynb
```
The datasets are not included in this repository. Place `ModelDataUsed_Countries.xlsx` (and `NFHS_5_Factsheets_Data.xls` for the NFHS section) in a `data/` folder.

## Tech
Python, pandas, scikit-learn, XGBoost, SMOGN, PyTorch, matplotlib, seaborn
