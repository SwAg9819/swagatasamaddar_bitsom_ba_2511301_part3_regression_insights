# Final Recommendation — Drivers of Monthly Store Sales

*Prepared for retail leadership. Evidence: multiple regression on 320 store-months (80 stores × 4 months), R² = 0.857. Full detail in `analysis/` and `outputs/`.*

## 1. Which factors are most strongly associated with monthly sales?

In order of strength and reliability (multiple-model coefficients, all p < 0.05 unless noted):

1. **Footfall** — the dominant driver. ~₹27 of sales per extra visitor in the full model; explains ~74% of sales variance on its own.
2. **Store format (store_type)** — large, significant effects: Airport (+₹44,695), Mall (+₹32,833), High Street (+₹20,219) all sell more than Residential stores, all else equal.
3. **Region** — South (+₹21,090) and West (+₹25,291) sell more than East; North is not significantly different from East.
4. **Staff count** — +₹3,508 per staff member, but largely a proxy for store size.
5. **Marketing spend** — +₹1.21 of sales per ₹1 spent (after controlling for the footfall it drives).
6. **Inventory availability** — +₹3,062 per availability point; keeping shelves stocked matters.
7. **Customer rating** (+₹12,509/star) and **holiday months** (+₹15,157) — significant supporting factors.

## 2. Which variables should leadership focus on?

The **controllable** levers with reliable, positive associations:

- **Marketing spend** — directly adjustable; positive and significant. Test incremental spend where footfall is responsive.
- **Inventory availability** — operationally fixable and significant; protect and raise stock availability.
- **Staffing** — supports sales, but allocate to genuinely high-traffic stores rather than uniformly (it partly reflects size).
- **Store-format & regional strategy** — Airport/Mall/High-Street formats and South/West regions outperform; weight new-store and investment decisions accordingly.

Footfall is the biggest correlate but is mostly an *outcome* of location and brand, not a dial leadership can turn directly — influence it indirectly (marketing, catchment selection) rather than treating it as a lever.

## 3. Which variables should NOT be over-interpreted?

- **avg_discount_pct** — *not significant* (p = 0.22). The data show **no reliable link between deeper discounting and higher sales**; do not assume discounts drive revenue here.
- **competitor_distance_km** — significant but **counter-intuitive** (farther competitor → lower sales). Almost certainly a confound (remote stores sit in weaker catchments), not a real effect. Do not act on it.
- **customer_rating** — significant only once other variables are added (a suppression effect); treat as a supporting signal, not a primary lever.
- **Intercept** — no standalone business meaning.

## 4. Recommended business action

1. **Prioritise inventory availability and targeted marketing** as the cleanest controllable levers — both significant and operationally actionable.
2. **Do not lean on discounting** to grow sales; reallocate any discount-driven budget toward stock availability and marketing in responsive stores.
3. **Allocate staff and investment to high-footfall, high-value formats** (Airport, Mall, High Street) and the stronger regions (South, West).
4. **Run an operational review of the over-predicted West/South stores** (large negative residuals — see `residual_analysis.md`): they have the footfall and staffing to sell far more than they do.
5. **Study the East over-performers** for transferable local practices.

## 5. Risks & limitations leadership should keep in mind

- **Only 4 months** of data and 80 stores — limited seasonality and external-shock coverage.
- **Footfall–staff multicollinearity** (VIF ≈ 6.4) makes their individual coefficients somewhat unstable.
- **Two counter-intuitive coefficients** signal confounding the model cannot resolve.
- **Linearity assumption**: diminishing returns (e.g. on marketing beyond a point) are not captured, so don't extrapolate the marketing coefficient to very large spend increases.
- The model explains **association at current operating ranges**, not guaranteed outcomes of large strategic changes.

## 6. Why regression shows association, not causation

Regression measures how variables **move together** in historical, observational data — it does **not** run the controlled experiment needed to prove that changing one input *causes* sales to change. Three reasons this matters here:

- **Confounding:** an unmeasured factor (e.g. store location quality) can drive both a predictor and sales, creating a coefficient that isn't causal — the competitor-distance sign is a likely example.
- **Reverse causality / simultaneity:** busy stores get more staff and marketing *because* they sell more, so the arrow can point both ways.
- **Correlated levers:** footfall and staff move together, so the model can't cleanly separate their individual causal effects.

**Bottom line:** use the regression to *prioritise* where to look and which levers are most promising — then **confirm the high-value ones (especially marketing spend and inventory availability) with small controlled A/B tests** before committing large budgets. Association sets the agenda; experiments prove the payoff.
