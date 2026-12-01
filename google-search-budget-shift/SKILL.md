---
name: google-search-budget-shift
description: Use this skill when the user wants to move Google Ads search budget toward the experiments that create pipeline in Metadata. It ranks active Google experiments by cost per opportunity, cost per MQL or cost per lead, checks which winners are actually budget-limited, and moves daily budget from losers to winners in steps of 20% or less while keeping total spend flat, only after approval. Trigger phrases include "shift Google budget to winners", "rebalance search budget", "move money to the best Google campaigns", "reallocate search spend by pipeline", "fund the search experiments that work", "Google budget reallocation".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the GOOGLE_ADS channel connected. Budget changes need the destructive scope on the API key.
---

# Google search budget shift

Moves daily budget between Google search experiments based on the outcome that matters: opportunities first, then MQLs, then leads. It keeps total daily spend the same unless the user asks otherwise, and it moves money in small steps so search bidding does not reset. The output is a ranked table, a budget-neutral shift plan and a receipt.

## Inputs

- **Required:** none. Default: all Active Google experiments, last 30 complete days.
- **Recommended:** target cost per opportunity or per MQL. Without one, rank against the account's own Google median.
- **Optional:** a budget group or campaign filter, permission to change total spend (default: budget-neutral), a 60-day window for low volume.

## Step 0: Preflight

1. `get_current_date`: windows end yesterday; count the days.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Google Ads must be connected, and note the CRM. Without a CRM there are no opportunity figures; fall back to MQLs and say so. If Google is disconnected, offer `connect_channel` with `channel` google and `acknowledge_data_access` true (only once the user asks to connect).
4. `get_credit_balance`: one update call costs 5.

## Step 1: Experiments and budgets

5. `search_experiments` with `launched_experiment_statuses` ["Active"], the campaign or budget group filter, `size` 50, every page. Keep experimentId, name, campaign, `dailyBudget`, spent.
6. `experiment_performance_stats` with `channels` ["GOOGLE_ADS"], the window, `sort` `spent,desc`, `size` 200, every page: spend, clicks, leads, MQLs, cpMql, oppsAmount, triggeredAmount.
7. `performance_metrics` with `endpoint` ads, `experimentIds` set to the Google experiment IDs, the same dates and `oppsStartDate`/`oppsEndDate`: totalOpps, totalTriggered, cpOppInfluenced. Do not use its `channels` filter: it does not accept GOOGLE_ADS.
8. For the budget group, `get_budget_group` (by name from the campaign) and `budget_group_performance` to see the cap and what is already spent. Read the group before planning anything.

## Step 2: Rank and test headroom

9. Pick the ranking metric: cost per opportunity if 3+ experiments have opportunities; else cost per MQL; else CPL. State which one and why. Read each row's `goal`: a CTR-goal (Brand Awareness) experiment records no leads by design, so never mark it DONOR for zero leads; rank it on opportunities, or on CTR and CPC, and say so.
10. Average daily spend = window spend ÷ days. Utilization = average daily spend ÷ `dailyBudget`. A winner under 80% utilization is not budget-limited: more budget will not buy more results. Do not give it money.
11. Conversion volume: under 30 conversions a month the bidding signal is weak; mark LOW CONFIDENCE.

## Decision rules

| Condition (window) | Verdict | Action |
|---|---|---|
| Metric at or better than target, utilization 90%+, 5+ conversions | **SCALE** | Raise daily budget up to 20% |
| Good metric, utilization under 80% | **HOLD** | No budget change; it cannot spend more |
| Metric 1.5× to 3× target | **TRIM** | Lower up to 20% |
| Spend ≥ 2× target CPA with 0 conversions and 0 opps | **DONOR** | Lower up to 20% now; suggest a pause review (`core-wasted-spend-killer`) |
| Any experiment with an influenced or triggered opp but high CPL | **PROTECT** | No cut |
| Under 50 clicks or 5 conversions | **LOW CONFIDENCE** | No change |
| Budget changed in the last 3 days | **COOLDOWN** | No change this run |

Plan rules:
- Budget-neutral by default: the sum of cuts equals the sum of raises, within $1.
- Steps of 20% or less per experiment, no more often than every 3 to 5 days. A mature winner with steady conversions can take up to 50% if the user asks.
- Keep every experiment at $10 per day or more.
- The new total must fit the budget group's remaining cap; a cap below money already spent is rejected.

## Confirmation gate

Preview one table: experiment ID, name, campaign, verdict, ranking metric value, utilization, daily budget now, daily budget new, change in dollars and percent. Totals: daily before and after, monthly impact (daily change × 30), credits.

Ask for all, some (by experiment ID) or none. Then:
1. `search_experiments` again: act only on experiments still Active.
2. `update_experiments_daily_budgets` with `budgets` mapping each approved experiment ID to its new daily amount, in one call.
3. If the server answers `requires_confirmation`, nothing changed. Show the budget-group impact it reports and ask again. This tool's schema has no `confirm_budget_impact` field, so never invent one; if the server will not accept the change without it, say so and point the user to the Metadata UI.

Budget moves are their own gate even inside a larger review. One approval covers only these IDs in this run.

## Verify and receipt

- `search_experiments` for each ID: read the new `dailyBudget`. Report applied, or "pending sync".
- Receipt per experiment: daily budget before and after, verdict, reason.
- Set a recheck for 3 to 5 days: re-run Step 1 and compare the ranking metric.
- Undo: `update_experiments_daily_budgets` with the old amounts from the receipt, after its own approval.

## Output

```
Account: <name> | Window: <start> to <end> (<d> complete days) | Ranked by: <cost per opp, MQL or lead> | USD
Summary: <n> Google experiments; <s> SCALE, <t> TRIM or DONOR, <h> HOLD, <p> PROTECT. Daily total $<a> before, $<b> after.

| ID | Experiment | Campaign | Spend | Conv | MQLs | Opps | Metric | Util | Budget now | New | Change | Verdict |
```

## Rules

- Never move more than 20% per experiment per step unless the user asks for a mature-winner exception.
- Never raise a budget on an experiment that is not budget-limited.
- Never cut an experiment with pipeline because of CPL alone.
- Never change total spend unless the user said so.
- Never invent a monthly cap or a confirmation flag.
- State the window and currency on every figure.
