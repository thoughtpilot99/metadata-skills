---
name: core-budget-reallocation-by-pipeline
description: Use this skill when the user wants to move paid media budget toward what creates pipeline, not just cheap leads. It ranks active experiments and budget groups by cost per opportunity (or cost per MQL when opportunity data is thin), proposes shifts that keep total daily spend the same, caps every change at 20%, and applies the approved changes with update_experiments_daily_budgets. Trigger phrases include "reallocate budget to pipeline", "move money to what makes opps", "shift budget by cost per opportunity", "optimize spend for pipeline", "rebalance budgets", "fund the winners", "budget by MQL".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, a connected CRM (Salesforce or HubSpot) for opportunity data, and the destructive scope for budget changes.
---

# Budget reallocation by pipeline

Moves daily budget from experiments that spend without creating pipeline to experiments that create it cheaply, while keeping total daily spend flat. The output is a ranked table by cost per opportunity, a zero-sum shift plan, and a receipt after approval.

The trap: ranking by CPL. A $90 CPL experiment that creates opportunities beats a $40 CPL one that never does. The second trap: giving more budget to an experiment that already can't spend what it has.

## Inputs

- **Required:** none.
- **Recommended:** the pipeline metric to rank by. Default: cost per influenced opportunity, with triggered opportunities shown next to it.
- **Optional:**
  - window (default: last 90 complete days, because B2B opportunities lag leads by 30 to 90 days)
  - a budget group or channel to limit the scope
  - experiments to leave untouched
  - "plan only", which skips the apply step

## Step 0: Preflight

1. `get_current_date`: window ends yesterday. Opportunity window: same start, ending today.
2. `get_account_details`: name the account.
3. `get_integrations_status`: if no CRM is connected, say opportunity data is unavailable and fall back to cost per MQL (and say that is a weaker signal).
4. `get_credit_balance`: the apply step costs about 5 credits per call.

## Step 1: Budget group view

5. `list_budget_groups` with `status: true`, `sort_by: "spent"`. Page through `totalPages`.
6. `budget_group_performance` for each group by `budget_group_name`, with the window dates and `size` large enough for every experiment. Read spent, leads, mqls, totalOpps, totalTriggered, oppsAmount.

## Step 2: Experiment view

7. `experiment_performance_stats` with `launchedExperimentStatuses: ["Active"]`, `goals: "CPL"`, `sort: "triggeredAmount,desc"`, window dates, full `size` (page by `totalElements`).
8. `performance_metrics` with `endpoint: "ads"`, `experimentIds` from step 7, `startDate`/`endDate`, `oppsStartDate`/`oppsEndDate`. Read `totalOpps`, `totalTriggered`, `cpOppInfluenced`, `cpOppTriggered`, `cpMql`.
9. `search_experiments` with `launched_experiment_statuses: ["Active"]` (pages of 50) for each experiment's current `dailyBudget` and `statusLabel`.
10. Delivery ratio = average daily spend over the last 14 complete days (a second `experiment_performance_stats` call with those dates) ÷ `dailyBudget`.

## Step 3: Build the plan

Metric per experiment: cost per opp = spend ÷ totalOpps. Median = median across experiments with 3+ opps.

## Decision rules

| Condition (window) | Verdict | Action |
|---|---|---|
| 3+ opps, cost per opp ≤ 0.75 × median, delivery ratio ≥ 0.8 | **RECIPIENT** | +20% daily budget (at most) |
| 3+ opps, cost per opp ≤ 0.75 × median, delivery ratio < 0.8 | **CAPPED BY DELIVERY** | No increase; it can't spend more. Suggest a wider audience |
| 3+ opps, cost per opp > 1.5 × median | **DONOR** | −20% daily budget (at most) |
| 0 opps and spend ≥ 2 × median cost per opp, 0 triggered | **DONOR** | −20% daily budget |
| Any triggered opp | **PROTECT FROM CUTS** | Never a donor |
| Under 3 opps and under 5 MQLs, spend below 2 × median | **INSUFFICIENT DATA** | No change |
| Everything else | **HOLD** | No change |

Without CRM data, rank by cost per MQL with the same multipliers and require 5+ MQLs.

Plan maths:
- Sum the donor cuts. Spread that amount over recipients in proportion to their opps, each capped at +20% of its current budget. Any money that can't be placed stays with the donors (cut less). Net change must be $0.00.
- Never set an experiment below $10/day.
- Increases of 20% or less, at most every 3 to 5 days. Say when the next step is due.
- If experiments sit in a budget group, its optimizer may also move money between them; read its settings with `get_budget_group` and tell the user.

## Confirmation gate

Preview one table: experiment ID, name, channel, budget group, verdict, cost per opp, daily budget now → new, change %. Footer: "Total daily budget: $X → $X (net $0.00). Estimated credits: 5 per call."

Ask the user to approve all, some (by ID), or none. Then:
1. Re-read the approved rows with `search_experiments` (`search_name`). Drop any that are no longer Active or whose `dailyBudget` changed since the preview, and show why.
2. Keep the plan zero-sum: if the user drops a donor, scale the recipients down to match, and show the revised table before applying.
3. `update_experiments_daily_budgets` with `budgets` mapping each approved experiment ID to its new value, in one call.
4. If the response says `requires_confirmation`, nothing changed. Show the budget-group impact it returns. This tool's schema has no `confirm_budget_impact` parameter, so do not add one; ask the user to apply that change in the Metadata app, or approve a smaller change that avoids the impact.
5. One approval covers this table only.

## Verify and receipt

- `search_experiments` for each changed ID: show `dailyBudget` before → after. Report any that did not change.
- Receipt: total daily budget before and after, net change.
- Undo: `update_experiments_daily_budgets` with the old values from the receipt, behind a new approval.

## Output

```
Account: <name> | Window: <start> to <end> (90 complete days) | Opps window: <start> to <today> | Currency: USD
Summary: N experiments ranked; R recipients, D donors, P protected. Moves $X/day, net $0.00.

Budget groups
| Group | Spend | Opps (infl/trig) | Cost per opp | MQLs | Cost per MQL |

Experiments
| ID | Experiment | Channel | Spend | Opps infl/trig | Cost per opp | Delivery | Verdict | Daily now → new |
```

## Rules

- Rank by pipeline, not CPL, whenever opportunity data exists.
- Never change total daily spend in this skill.
- Never move any experiment more than 20% in one step.
- Never cut an experiment with a triggered opportunity.
- Never give budget to an experiment spending under 80% of what it has.
- Never apply without approval of those exact IDs and values.
- If the user said "plan only", stop after the table.
