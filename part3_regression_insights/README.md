# Part 3 — Regression-Based Business Insights & Model Interpretation

Using linear regression to identify which factors are most strongly associated with monthly store sales for a retail chain, and to translate that into a business recommendation leadership can act on.

## Business Problem Summary

Leadership wants to know **what drives monthly sales across stores** so they can prioritise actions — increasing marketing spend, improving inventory availability, changing discounting, reallocating staff, or favouring certain store formats and regions. This project builds simple and multiple regression models, interprets the coefficients, checks residuals, and recommends where to focus — while being explicit that regression shows association, not causation.

## Dataset Description

`data/business_regression_data.xlsx` — **320 rows** (80 stores × 4 months, Jan–Apr 2025) × 14 columns. One row = one store-month.

| Variable | Role | Type |
|----------|------|------|
| `store_id`, `month` | identifiers — **not** regression inputs | id / date |
| `region` | predictor (categorical → dummies) | categorical (East, North, South, West) |
| `store_type` | predictor (categorical → dummies) | categorical (Airport, High Street, Mall, Residential) |
| `marketing_spend`, `footfall`, `avg_discount_pct`, `staff_count`, `inventory_availability_pct`, `competitor_distance_km`, `customer_rating` | numerical predictors | numeric |
| `holiday_flag` | predictor (already 0/1) | binary |
| **`monthly_sales`** | **dependent variable** | numeric |
| `monthly_profit` | **excluded** — an outcome co-determined with sales (leakage) | numeric |

**Cleaning/transformation:** `competitor_distance_km` (6 missing) and `customer_rating` (8 missing) filled with column medians; categoricals one-hot encoded with a reference level dropped. **Not useful for regression:** `store_id`, `month` (identifiers) and `monthly_profit` (outcome).

## Dependent and Independent Variables

- **Dependent:** `monthly_sales`.
- **Independent (final model):** `footfall`, `staff_count`, `marketing_spend`, `avg_discount_pct`, `inventory_availability_pct`, `competitor_distance_km`, `customer_rating`, `holiday_flag`, store_type dummies (Airport/High Street/Mall) and region dummies (North/South/West).

## Regression Approach

1. **Prepare** `analysis/regression_workbook.xlsx` with sheets for original data, cleaned data, dummy variables, simple regressions, multiple regression, predictions & residuals, and model comparison. All regression output is produced by **live Excel `LINEST` formulas** (verified against Python/statsmodels — identical to the decimal).
2. **Simple regressions:** `monthly_sales` vs footfall, marketing_spend, and staff_count individually.
3. **Multiple regression:** all numeric predictors + dummies together.
4. **Residual analysis** on the final model.
5. **Interpret** coefficients, R², p-values, and direction; flag weak/counter-intuitive variables.

## Dummy Variable Approach

Categorical variables are one-hot encoded, **dropping one level each as the reference** to avoid the dummy-variable trap:

- **store_type** → dummies Airport, High Street, Mall; **reference = Residential**.
- **region** → dummies North, South, West; **reference = East**.

Each coefficient is read as "vs the reference category, all else equal." Detail in `outputs/model_equations.md`.

## Model Comparison Summary

| Model | Predictor(s) | R² |
|-------|-------------|----|
| Simple 1 | footfall | 0.736 |
| Simple 2 | marketing_spend | 0.167 |
| Simple 3 | staff_count | 0.652 |
| **Multiple** | 14 predictors + dummies | **0.857 (Adj 0.850)** |

Full comparison in `analysis/model_comparison.md` and `outputs/regression_summary.xlsx`.

## Final Model Selected

The **multiple regression** (R² = 0.857) — highest explanatory power and the only model that lets leadership weigh several levers at once while controlling for store type and region. Significant drivers: footfall, staff_count, marketing_spend, inventory_availability_pct, customer_rating, holiday_flag, all store_type dummies, and region South/West. Not useful: avg_discount_pct (p = 0.22), North region (p = 0.13). Counter-intuitive: competitor_distance_km.

## Business Recommendation

Focus on the **controllable, reliable levers — inventory availability and targeted marketing spend** — and allocate staff/investment to high-footfall, high-value formats (Airport, Mall, High Street) and stronger regions (South, West). **Do not rely on discounting** (no significant link to sales). Run **operational reviews of over-predicted West/South stores** (large negative residuals) and learn from **East over-performers**. Confirm the top levers with controlled A/B tests before large budget commitments. Full memo: `outputs/final_recommendation.md`.

## Assumptions and Limitations

- Regression shows **association, not causation** (confounding, reverse causality, correlated levers).
- Mild **footfall–staff multicollinearity** (VIF ≈ 6.4) makes those coefficients somewhat unstable.
- Two coefficients (competitor_distance, customer_rating) are hard to interpret causally.
- Only **4 months / 80 stores**; limited seasonality; linear, additive effects assumed.
- `monthly_profit` deliberately excluded as an outcome, not a driver.

## Screenshots Included

| File | Shows |
|------|-------|
| `screenshots/simple_regression_output.png` | Simple regression (footfall) — fit + output table |
| `screenshots/multiple_regression_output.png` | Multiple regression coefficient table with p-values |
| `screenshots/residuals_preview.png` | Top 5 positive & negative residuals |
| `screenshots/model_comparison_preview.png` | Model comparison table |

## Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```
