---
name: margin-and-price-audit
description: Audit TallySol gross margin, margin leakage, discount leakage, category profitability, and slowest-selling SKUs using Tier-1 sales tools and Tier-2 report discovery, then recommend price or cost adjustments.
---

# Margin and Pricing Health Audit

Use this workflow to spot shrinking margins, excessive discounting, stale costs, and slow-moving inventory in a TallySol workspace.

## Steps

1. **Ground the workspace.** Call `get_workspace_info` to confirm currency, timezone, and period context.
2. **Pull core sales and margin signals.** Call:
   - `sales_margin`
   - `sales_by_category`
   - `top_selling`
   - `slowest_selling`
   - `period_comparison`
3. **Discover specialized margin and leakage audits.** Call `search_tallysol_reports` with queries such as `"margin leakage"`, `"discount"`, and `"dead stock"` or `"shrinkage"`, then run the top relevant reports with `run_tallysol_report`.
4. **Analyze root causes.** Group findings by:
   - **Negative or compressed-margin SKUs** (cost increased faster than sale price, or missing cost).
   - **Discount / promotional leakage** (unusual manual discounts or high-volume low-margin movers).
   - **Slow-moving capital tie-up** (SKUs with high inventory value and low velocity).
5. **Recommend next steps.** Present exact figures from tool results in a concise table. Only draft `propose_update_product_price` or `propose_update_product_cost` proposals if the user explicitly asks to stage specific price/cost changes, grouped under a clear `batch_title` with `expires_in_hours: 48`.
