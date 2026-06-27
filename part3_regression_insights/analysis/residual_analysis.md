# Residual Analysis — Final Multiple Regression Model

Residuals are computed in the `predictions_residuals` sheet of `analysis/regression_workbook.xlsx` as:

```
residual = actual monthly_sales − predicted monthly_sales
```

A **positive** residual means the store sold **more** than the model expected from its inputs (under-predicted); a **negative** residual means it sold **less** than expected (over-predicted). Residual standard deviation ≈ **₹39,243**, so the cases below (₹85k–137k) are roughly 2–3.5 SD from the fit — genuinely unusual stores.

## Top 5 Positive Residuals (model UNDER-predicts — stores outperforming their fundamentals)

| store_id | region | store_type | actual | predicted | residual |
|----------|--------|-----------|-------:|----------:|---------:|
| STR-1058 | East | High Street | 870,937 | 759,920 | **+111,017** |
| STR-1028 | East | Mall | 713,611 | 610,532 | +103,079 |
| STR-1073 | East | Residential | 813,317 | 721,416 | +91,901 |
| STR-1051 | East | Airport | 787,716 | 701,381 | +86,334 |
| STR-1026 | East | Mall | 625,514 | 540,235 | +85,279 |

## Top 5 Negative Residuals (model OVER-predicts — stores underperforming their fundamentals)

| store_id | region | store_type | actual | predicted | residual |
|----------|--------|-----------|-------:|----------:|---------:|
| STR-1023 | South | Mall | 627,172 | 764,039 | **−136,867** |
| STR-1017 | West | High Street | 685,379 | 805,280 | −119,901 |
| STR-1012 | West | Residential | 595,468 | 709,914 | −114,446 |
| STR-1007 | West | Mall | 800,452 | 912,345 | −111,893 |
| STR-1060 | West | Mall | 721,079 | 808,022 | −86,942 |

## What These Residuals Mean in Business Terms

- **Under-predicted stores (positive residuals)** are converting their footfall, staff and marketing into *more* sales than peers with the same inputs. They are candidates for a **"what are they doing right?"** study — local management practices, merchandising, or catchment strengths the model can't see. Their playbook may be transferable.
- **Over-predicted stores (negative residuals)** have the inputs (traffic, staffing, spend) to sell much more but are **leaving money on the table** — roughly ₹90k–137k/month below expectation. These are the **highest-priority operational reviews**: the raw materials for strong sales are present, so the gap points to execution problems, not lack of opportunity.

## Is the Model Biased Toward Certain Store Types or Regions?

There is a striking **regional pattern in the extremes**:

- **All five largest positive residuals are East stores**, spread across every store type.
- **All five largest negative residuals are West or South stores** (four of five are West).

By construction the *average* residual within each region and store type is zero (the dummies absorb group means), so this is **not** a flaw in the average fit. But the **tails** tell a story the dummies don't: at the high end, East stores beat their fundamentals more often, while West stores under-deliver against theirs. This suggests **unmodeled regional execution differences** — the East network may have stronger local operations, or the West network may have a systemic issue (staffing quality, stock mix, local competition not captured by `competitor_distance_km`).

**Implication:** the model is well-calibrated on average, but leadership should treat **West stores with large negative residuals as an operational red flag** and study the **East over-performers** for transferable practices, rather than assuming every store is simply hitting its expected number.
