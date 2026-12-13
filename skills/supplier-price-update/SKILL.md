---
name: supplier-price-update
description: Compare an incoming supplier price list (CSV, spreadsheet, PDF, or pasted table) against live TallySol catalog costs and sale prices, calculate margin impact, and draft batched human-confirmed cost and price update proposals.
---

# Supplier Price List Update

Use this workflow in Cowork, Antigravity, or Dot when a merchant receives a new supplier price list and wants to update TallySol catalog costs and retail prices safely.

## Steps

1. **Ground workspace and capabilities.** Call `get_workspace_info` to confirm currency and verify `can_propose` is true (required to draft cost/price updates).
2. **Match supplier and SKUs.**
   - Call `supplier_lookup` to identify the supplier.
   - For each item in the supplier file, call `product_lookup` or `resolve_entity_id` to resolve the exact TallySol product/variant ID, current cost, and current sale price.
   - Separate matched SKUs from unmatched or ambiguous SKUs — never guess a product ID.
3. **Compute impact table before drafting.** Present a clear comparison table showing:
   - SKU / Product name
   - Current cost vs. new cost (% delta)
   - Current sale price vs. proposed sale price (preserving target margin if requested)
   - Resulting gross margin %
   - Unmatched items requiring manual mapping
4. **Draft batched human-confirmed proposals.** Once the user confirms the comparison table (or when explicitly instructed in a batch workflow):
   - Call `propose_update_product_cost` and, if requested, `propose_update_product_price` for each verified SKU.
   - Pass a single shared `batch_title` (for example `"Supplier <Name> Price List — YYYY-MM-DD"`) and `expires_in_hours: 48`.
5. **Hand off for approval.** Return the count of drafted proposals, the `batch_title`, any skipped/unmatched SKUs, and the clickable `inbox_url` from TallySol so the owner can review and confirm in one place.
