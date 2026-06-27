# Model Equations & Coefficient Interpretation

*All figures are produced by live `LINEST` formulas in `analysis/regression_workbook.xlsx` and match a Python/statsmodels cross-check exactly. Currency is the dataset's sales unit (₹).*

## 1. Simple Regression Equations

Each model uses `monthly_sales` as the dependent variable and one predictor.

**Simple Model 1 — Footfall**
```
monthly_sales = 446,411 + 35.68 × footfall
```
R² = 0.736 · p < 0.0001. Each additional monthly visitor is associated with about **₹35.7 more in sales**. Footfall alone explains roughly three-quarters of the variation in store sales — the single strongest signal in the data.

**Simple Model 2 — Marketing Spend**
```
monthly_sales = 560,777 + 2.13 × marketing_spend
```
R² = 0.167 · p < 0.0001. Each ₹1 of marketing spend is associated with about **₹2.13 more sales** — a positive, statistically reliable relationship, but marketing alone explains only ~17% of sales variation.

**Simple Model 3 — Staff Count**
```
monthly_sales = 400,551 + 16,984 × staff_count
```
R² = 0.652 · p < 0.0001. Each additional staff member is associated with about **₹16,984 more sales**, but staff count largely reflects *store size* (bigger, busier stores employ more people), so this is more a symptom of scale than a clean lever.

## 2. Multiple Regression Equation (Final Model)

```
monthly_sales =  41,624
              +     27.34 × footfall
              +  3,508.40 × staff_count
              +      1.21 × marketing_spend
              - 41,243.15 × avg_discount_pct
              +  3,062.21 × inventory_availability_pct
              -  3,438.11 × competitor_distance_km
              + 12,509.46 × customer_rating
              + 15,157.29 × holiday_flag
              + 44,695.09 × st_Airport
              + 20,219.26 × st_High_Street
              + 32,832.85 × st_Mall
              +  9,948.71 × rg_North
              + 21,089.57 × rg_South
              + 25,291.42 × rg_West
```
R² = 0.857 · Adjusted R² = 0.850 · N = 320 · overall F-test p < 1e-100.

## 3. Explanation of Each Coefficient (business language)

- **Intercept (41,624):** the model's baseline sales for a hypothetical store with all predictors at zero and in the reference categories. It is not individually significant (p = 0.36) and has no standalone business meaning — it just anchors the line.
- **footfall (+27.34):** holding everything else equal, one more visitor ≈ ₹27 more sales. Strongest, most reliable driver (p < 0.0001).
- **staff_count (+3,508):** each extra staff member ≈ +₹3,508, controlling for footfall. Smaller than the simple-model figure because footfall now absorbs most of the "store size" effect.
- **marketing_spend (+1.21):** each ₹1 of marketing ≈ +₹1.21 sales once footfall/staff are controlled. Still positive and significant, but the *marginal* ROI looks modest after accounting for the traffic it helps generate.
- **inventory_availability_pct (+3,062):** each 1-point rise in availability ≈ +₹3,062. Significant — keeping shelves stocked matters.
- **customer_rating (+12,509):** each 1-star rise ≈ +₹12,509. Significant in the multiple model (it was not significant alone — a *suppression* effect), so interpret with care.
- **holiday_flag (+15,157):** holiday months add ≈ ₹15,157 vs non-holiday, all else equal.
- **avg_discount_pct (−41,243):** *not significant* (p = 0.22) — discounting shows no reliable link to higher sales here; do not over-interpret the negative sign.
- **competitor_distance_km (−3,438):** significant but **counter-intuitive** (farther competitor → lower sales). Most likely a confound — remote stores far from rivals also tend to sit in lower-traffic catchments. Flagged as difficult to interpret causally.

## 4. Dummy Variables & Reference Categories

Two categorical variables were one-hot encoded, **dropping one level each as the reference** to avoid the dummy-variable trap (perfect collinearity from including every level plus an intercept):

- **store_type** → dummies for `Airport`, `High Street`, `Mall`; **reference = Residential**. So +44,695 for Airport means an Airport store sells ≈ ₹44,695 more than an otherwise-identical Residential store. All three are significant; store format matters a lot.
- **region** → dummies for `North`, `South`, `West`; **reference = East**. South (+21,090) and West (+25,291) sell significantly more than East; North (+9,949) is not significantly different from East (p = 0.13).
- **holiday_flag** was already a 0/1 indicator, so it is used directly.

A dummy column is `1` when the row belongs to that category and `0` otherwise; the reference category is represented by all its dummies being `0`.

## 5. Final Model Selected & Reason

**Selected: the multiple regression model.**

- Highest explanatory power: **R² = 0.857** vs 0.74 / 0.17 / 0.65 for the simple models.
- It isolates the effect of each lever while controlling for store type and region, which is exactly what leadership needs to compare actions.
- It surfaces variables a single-predictor view misses (e.g. inventory availability becomes clearly useful once footfall is controlled).

The simple models are retained for transparency and to show how much each lever explains on its own, but the multiple model is the basis for the recommendation.
