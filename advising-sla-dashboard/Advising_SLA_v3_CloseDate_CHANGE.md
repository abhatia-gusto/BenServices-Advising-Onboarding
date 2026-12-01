# Advising SLA Dashboard — v3 "First-Hit" Close-Date Change

_Applied 2026-12-01. Scope: **Advising SLA dashboard only** (slug `advising-sla-dashboard`). The Advising **Performance** dashboard is a separate workstream and was intentionally **not** changed. Effective all-time (restates history on each refresh)._

---

## What changed

The SLA dashboard now attributes each opportunity to the month it **first reached a close**, instead of a month derived from the opp's **current status** (which was a moving target that re-dated opps as their status changed).

**New close definition (v3 — "first-hit", frozen):**
```
close_date_computed = COALESCE(
  first Closed Lost,            -- if the opp was ever Closed Lost → that date (wins the tiebreak)
  first Pending Fulfillment,    -- else if it ever hit Pending Fulfillment → the advising handoff date
  first Closed Won              -- else first Closed Won (opps from before Pending Fulfillment existed)
)
-- Order Lost is ignored (it occurs after the opp already closed).
-- All dates are first-entry (frozen), so each opp is counted once and never moves between months.
```

This replaces the prior logic, which chose the date by a CASE on `current_status` (Closed Won → first CW, Closed Lost → first CL, Pending Fulfillment → first PF, Order Lost → first CW else first OL).

## Why

- **Removes cross-quarter double counting.** Because the old method keyed off *current status* and treated Pending Fulfillment as "closed," an opp that was PF when the Q1 perf file ran was counted in Q1, then counted **again** in Q2 once it flipped to Closed Won/Lost. That is ~**2,119 opps** this cycle (2,118 of them touch ER Confirm). Pending Fulfillment was the root of the duplication. The frozen first-hit date counts each opp exactly once.
- **Keeps the real-close semantics:** lost opps land on Closed Lost (same as before); only **won opps** move to the **PF handoff** (when advising's work actually finished).

## Files touched (all in this folder — persist on your machine)

| File | Change |
|---|---|
| `queries/advising_opp_sla_v6_0_slaV3.sql` | **New** — fork of `advising_opp_sla_v6_0.sql` with the v3 COALESCE close (and matching `close_stage_source`). |
| `advising_sla_refresh.py` | `ADVISING_SQL_PATH` repointed to the fork (so the **recurring refresh/task** uses v3). |
| `advising_sla_dashboard_v4.html` | How-to-Read note added (section 3) describing the first-hit close. |
| `advising_sla_dashboard_v5.html` | **Rebuilt output** (published). |

> Why a fork and not an in-place edit: `advising_opp_sla_v6_0.sql` is shared — it also feeds the **Performance** dashboard (`pull_v11_core_data.py`). Editing it in place would have changed Performance too. Forking isolates the SLA change. **Known, accepted interim consequence:** the SLA and Performance dashboards will disagree on ER Confirm / RFD until the Performance change is done separately.

## Published

- Slug **`advising-sla-dashboard`**, new **version 171** (2026-12-01).
- URL: https://share-some-html.staging.zp-int.com/advising-sla-dashboard/
- Manage: .../advising-sla-dashboard/manage?owner_key=p8lc4hrcsds16a3z

## Delta vs the previous dashboard

- **History barely moves:** pre-Jun 2026 only ~0.8% of opps change month (PF wasn't the mainstream handoff yet); Jun 2026+ ~50% move (won opps shift from Closed Won to the PF handoff).
- **Q2 FY27 overall attainment:** ER Confirm ~flat (70.2% → 70.9%), RFD −0.8 (59.1 → 58.3), Alternates +3.9 (64.8 → 68.7).
- **Q2 IC ratings:** 4 of 89 advisors change vs the prior method (detail: `Q2_Rating_Impact_v3_vs_dash.html`).
- ER Confirm is the most affected metric because PF→Closed-Lost opps stall in ER Confirm and rarely reach RFD/Alternates.

## Notes

- **Lost opps still count** in ER Confirm / RFD / Alternates (the SLA measures stage work regardless of won/lost); v3 only changes which month a lost opp lands in.
- **Tiebreak:** opps that hit both Closed Lost and Pending Fulfillment (233 total, 120 in Q2) are credited to **Closed Lost** (first clause). To flip to PF-wins, reorder the COALESCE.
- **Order Lost / Closed Admin** no longer drive the date.

## How to revert

Point `advising_sla_refresh.py`'s `ADVISING_SQL_PATH` back to `advising_opp_sla_v6_0.sql` and re-run `python3 advising_sla_refresh.py`. The backup of the original query is at `queries/advising_opp_sla_v5_2.sql.bak_v3close_*` (and v6_0 itself is unchanged).

## Open follow-up

- Apply the same v3 close to the **Performance** dashboard (`advising_opp_sla_v6_0.sql` consumed by `pull_v11_core_data.py`) as a separate, deliberate change, then both dashboards reconcile. Validate against any already-published Q2 ratings before a perf cycle.
