---
name: morning-ops-briefing
description: Produce a concise start-of-day TallySol operations briefing covering yesterday's sales, expected cash, low or negative stock, expiring lots, overdue receivables, and pending AI proposals. Ideal for daily scheduled tasks or morning check-ins.
---

# Morning Operations Briefing

Run this workflow to prepare an executive start-of-day briefing for a TallySol retail or wholesale workspace.

## Steps

1. **Ground the workspace.** Call `get_workspace_info` (and `locations_list` when the user asks about multiple branches) to confirm workspace name, currency, timezone, and whether `mcp:propose` is active.
2. **Gather live operational signals.** Call:
   - `morning_briefing`
   - `needs_attention`
   - `cash_expected`
   - `low_stock`
   - `negative_stock`
   - `expiring_soon`
   - `list_pending_proposals` (with `status: "pending"`, if available on the active grant)
3. **Check branch focus if requested.** If the user specifies a branch, filter results or call `sales_by_location` and `stock_by_location` for that branch.
4. **Synthesize clearly.** Present:
   - **Urgent alerts first:** negative stock, imminent expirations, till/cash variances, or overdue high-risk items.
   - **Sales & cash snapshot:** exact totals formatted in the workspace currency from `get_workspace_info`.
   - **Pending proposals queue:** count of awaiting approvals grouped by `batch_title`, plus the clickable `inbox_url` from `get_workspace_info`.
5. **Offer next actions without executing unsolicited writes.** Suggest concrete follow-ups (for example, drafting restock POs or creating store tasks), and wait for the user's instruction before calling any `propose_*` tool unless this briefing is part of an explicit user-configured scheduled playbook that requested proposals.
