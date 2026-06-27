# Model Comparison

Comparison of the simple and multiple regression models built to explain `monthly_sales`. All statistics come from live `LINEST` formulas in `analysis/regression_workbook.xlsx`; a clean tabular version is in `outputs/regression_summary.xlsx`.

## Comparison Table

| Model | Dependent | Independent variable(s) | R² | Significant variables (p < 0.05) | Business usefulness | Limitations |
|-------|-----------|-------------------------|----|----------------------------------|---------------------|-------------|
| **Simple 1** | monthly_sales | footfall | **0.736** | footfall | Footfall alone explains ~74% of sales variance — the dominant signal. | Ignores every other lever; footfall is largely *not* directly controllable by leadership. |
| **Simple 2** | monthly_sales | marketing_spend | 0.167 | marketing_spend | Quantifies marketing's link to sales; marketing *is* controllable. | Explains only ~17% alone; suffers omitted-variable bias (ignores footfall, store type, etc.). |
| **Simple 3** | monthly_sales | staff_count | 0.652 | staff_count | Strong fit. | Largely a **proxy for store size**; confounded with footfall, so not a clean causal lever. |
| **Multiple** | monthly_sales | footfall, staff_count, marketing_spend, avg_discount_pct, inventory_availability_pct, competitor_distance_km, customer_rating, holiday_flag + store_type & region dummies | **0.857** (Adj 0.850) | footfall, staff_count, marketing_spend, inventory_availability_pct, competitor_distance_km, customer_rating, holiday_flag, all store_type dummies, region South & West | **Best for decisions** — weighs multiple levers simultaneously while controlling for store type and region. | Observational (association ≠ causation); mild footfall–staff multicollinearity (VIF ≈ 6.4); two coefficients have counter-intuitive signs. |

## Explanatory Power (R²)

The multiple model improves R² from 0.736 (best simple model) to **0.857** — it explains an additional ~12 percentage points of sales variation, and the adjusted R² (0.850) confirms this is not just from adding variables. The overall F-test is overwhelmingly significant (p < 1e-100).

## Significant Variables

Across the multiple model, the reliably significant drivers are **footfall, staff_count, marketing_spend, inventory_availability_pct, customer_rating, holiday_flag**, plus **store format** (all three store_type dummies) and **region** (South and West vs East). Two variables are *not* useful: **avg_discount_pct** (p = 0.22) and the **North** region dummy (p = 0.13). One variable — **competitor_distance_km** — is statistically significant but its negative sign is hard to interpret causally and is most likely a confound.

## Business Usefulness

- The **simple models** are useful for communication ("footfall alone explains most of sales") and for isolating one lever's raw association, but they overstate individual effects because they ignore everything else.
- The **multiple model** is the decision tool: it tells leadership how much each lever adds *after* accounting for the others, and it controls for store type and region so comparisons across stores are fairer.

## Limitations (what the models do not capture)

1. **Causation:** all models are observational. A positive coefficient is an association, not proof that changing the lever will move sales.
2. **Multicollinearity:** footfall and staff_count move together (VIF ≈ 6.4), so their individual coefficients are somewhat unstable even though the model overall is reliable.
3. **Counter-intuitive signs:** competitor_distance (negative) and customer_rating (only significant once other variables are added) suggest confounding the model cannot resolve on its own.
4. **Scope:** only 4 months of data across 80 stores; no seasonality beyond a single holiday flag, no price/cost dynamics, no online channel.
5. **Linearity:** the model assumes straight-line, additive effects; real diminishing returns (e.g. on marketing) are not captured.

**Conclusion:** the **multiple regression** is selected as the final model — best fit and the only one that supports multi-lever business decisions.
