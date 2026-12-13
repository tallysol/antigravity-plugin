---
name: weekly-restock-planner
description: Analyze TallySol out-of-stock items, low stock, reorder suggestions, and in-transit purchase orders, then group restock recommendations by supplier and optionally draft batched human-confirmed purchase order proposals.
---

# Weekly Restock Planner

Use this workflow for weekly purchasing reviews or recurring restock schedules in Antigravity, Cowork, or Dot.

## Steps

1. **Ground workspace and branches.** Call `get_workspace_info` and `locations_list`. Check `can_propose` to verify whether `propose_create_purchase_order` is enabled on this connection.
2. **Collect inventory and in-transit data.** Call:
   - `out_of_stock`
   - `low_stock`
   - `reorder_suggestions`
   - `pending_pos` (critical to avoid double-ordering SKUs already on open purchase orders)
3. **Reconcile net order quantities.** Subtract quantities already on open purchase orders (`pending_pos`) from suggested reorder quantities. Flag any SKU with negative stock so the store verifies physical count first.
4. **Group by supplier and verify IDs.** Use `supplier_lookup`, `product_lookup`, or `resolve_entity_id` to confirm exact supplier IDs, product/variant IDs, and latest unit costs.
5. **Present or draft batched proposals.**
   - Summarize a clean table per supplier: SKU, current stock, in-transit qty, recommended order qty, and estimated subtotal.
   - When the user asks to draft purchase orders (or in a scheduled restock task) and `propose_create_purchase_order` is available, draft one proposal per supplier using a shared `batch_title` (for example `"Weekly Restock — YYYY-MM-DD"`) and `expires_in_hours: 48` (or `72` for Friday runs).
   - Always report each `proposal_id` and the workspace `inbox_url`, and remind the user that no purchase order is placed until confirmed inside TallySol.
