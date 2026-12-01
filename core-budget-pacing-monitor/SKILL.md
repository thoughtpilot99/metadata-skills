---
name: core-budget-pacing-monitor
description: Use this skill when the user wants to know if paid media spend is on track for the month. It compares month-to-date spend with the plan per budget group and per channel, projects month-end spend from the recent run rate, flags groups that are over or under pace, separates real underspend from delivery limits, and proposes daily budget corrections that are applied only after approval. Trigger phrases include "are we on pace", "budget pacing", "will we overspend this month", "month to date spend vs plan", "underspending", "pacing check", "projected month end spend".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, and the destructive scope for budget corrections.
---

# Budget pacing monitor

Answers "will we land on budget this month?" per budget group and channel, and fixes the drift. It projects month-end spend from the last 7 days, not the month average, so a mid-month change shows up. The output is a pacing table with verdicts, and a correction plan behind approval.

The trap: raising budgets on an underpacing group whose experiments can't spend what they already have. That changes nothing except the risk of a later overspend. The second trap: reading a MONTHLY_RESET group's period end as the group ending.

## Inputs

- **Required:** none. Default: current calendar month, complete days through yesterday.
- **Recommended:** a monthly plan per channel, if the user has one. Budget groups carry their own caps; channels don't, and this skill never invents a channel plan.
- **Optional:** a budget group to focus on; a tolerance band (default ±10%); "report only".

## Step 0: Preflight

1. `get_current_date`: days elapsed (complete), days remaining (including today), days in month.
2. `get_account_details`: name the account.
3. `get_integrations_status`: a disconnected channel shows $0 spend that is not underpacing.
4. `get_credit_balance` if corrections may be applied.

## Step 1: Plans

5. `list_budget_groups` with `status: true`, `sort_by: "spent"`. Page through `totalPages`. Read type, `monthlyCap`, `totalBudget`, `startDate`, `endDate`.
6. `get_budget_group` by exact name for each group: campaigns, current period bounds.
   - **MONTHLY_RESET / CUSTOM_RESET:** plan = `monthlyCap` for the current period (`currentPeriodStart` to `currentPeriodEnd`). Use those bounds, not the calendar month.
   - **FIXED_BUDGET:** plan for this month = `totalBudget` × (days of the flight inside this month ÷ total flight days). Its `endDate` is a real end.
   - No cap and no total: **NO PLAN**. Report spend only.

## Step 2: Actuals

7. `budget_group_performance` per group by `budget_group_name`, period start to yesterday: period-to-date spend. Then again for the last 7 complete days: run rate = spend ÷ 7.
8. `account_level_stats` with `startDate`/`endDate` month to date for the channel breakdown. Its channel list can omit Reddit and Microsoft Ads; fill those from `experiment_performance_stats` grouped by channel over the same dates (full `size`, page by `totalElements`).
9. `search_experiments` with `budget_group_ids` (the group IDs from step 5), `launched_experiment_statuses: ["Active"]` and `size: 50` (the maximum; page until no rows come back): each experiment's `dailyBudget`. Delivery ratio = its 7-day average daily spend ÷ `dailyBudget`.

## Step 3: Project

- Projected = spend to date + run rate × days remaining in the period.
- Pace = projected ÷ plan.
- Needed daily = (plan − spend to date) ÷ days remaining.

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| Spend to date ≥ plan | **CAP HIT** | Platform stops or overruns; review today |
| Pace > 110% | **OVER PACE** | Lower daily budgets toward needed daily |
| Pace 90% to 110% | **ON PACE** | No change |
| Pace < 90%, most experiments delivery ratio ≥ 0.8 | **UNDER PACE** | Raise daily budgets toward needed daily |
| Pace < 90%, most experiments delivery ratio < 0.8 | **DELIVERY LIMITED** | No budget change; widen audiences or add experiments |
| Fewer than 5 complete days in the period | **TOO EARLY** | Report only |
| No cap or total | **NO PLAN** | Report spend only |

Correction maths:
- Spread the gap (needed daily − run rate) across the group's Active experiments in proportion to their current `dailyBudget`.
- Cap each change at 20% in one step. If 20% can't close the gap, say how much of it will be left at month end.
- Never set an experiment below $10/day.
- Never raise an experiment with delivery ratio under 0.8.
- In the last 3 days of a period, prefer cuts over raises: a raise rarely lands before the reset.

## Confirmation gate

Preview per group: experiment ID, name, channel, delivery ratio, daily budget now → new, change %. Footer: "Group <name>: projected $X → $Y against plan $P. Daily total $A → $B. Estimated credits: 5 per call."

Ask the user to approve all, some (by group or ID), or none. Then:
1. Re-read approved experiments with `search_experiments` (`search_name`); drop any no longer Active or whose budget changed.
2. `update_experiments_daily_budgets` with `budgets` mapping each approved ID to its new value.
3. If the response says `requires_confirmation`, nothing changed. Show the impact. The schema has no `confirm_budget_impact` parameter, so don't add one; ask the user to make that change in the Metadata app or approve a smaller one.
4. The approval covers this preview only. Tomorrow's correction needs a new one.

## Verify and receipt

- `search_experiments` for each changed ID: `dailyBudget` before → after.
- Recompute the projection with the new daily totals and show old → new projected month end.
- Undo: `update_experiments_daily_budgets` with the old values, behind a new approval.

## Output

```
Account: <name> | Month: <month> | Through: <yesterday> (<d> of <n> days) | Currency: USD
Summary: G groups; <o> OVER, <u> UNDER, <l> DELIVERY LIMITED, <k> ON PACE.

Budget groups
| Group | Type | Plan | Spent to date | 7-day run rate/day | Projected | Pace | Needed/day | Verdict |

Channels (month to date)
| Channel | Spent | Share | 7-day run rate/day | Plan (if given) | Projected |

Proposed corrections
| ID | Experiment | Group | Delivery | Daily now → new | Change |
```

## Rules

- Never invent a monthly cap or a channel plan.
- Never present a reset group's period end as the group ending, or offer to extend it.
- Project from the 7-day run rate, and say so.
- Never raise budget on a DELIVERY LIMITED group.
- Never change any experiment more than 20% in one step.
- Never apply without approval of those exact IDs and values.
- State the period and currency on every figure.
