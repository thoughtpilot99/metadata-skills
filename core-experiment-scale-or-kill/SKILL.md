---
name: core-experiment-scale-or-kill
description: Use this skill when the user wants a verdict on running Metadata experiments: which to scale, which to keep testing and which to stop. It reads each experiment's results, compares arms inside a campaign with a significance test and confidence bands, applies minimum-data rules, and labels each one SCALE, CONTINUE, KILL or PROTECT. After approval it raises budgets on winners, pauses losers, and on request moves the end date of running Google or Microsoft search experiments. Trigger phrases include "scale or kill", "which experiments are winning", "experiment readout", "is this test significant", "pause the losing experiment", "scale the winner", "extend the search experiment".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, and the destructive scope for budget, pause and end date changes.
---

# Experiment scale or kill

A readout for Metadata experiments, where each audience × ad × offer runs as its own experiment. It compares arms that differ by one ingredient, says how sure the result is, and turns that into a verdict with an action. Actions run only after approval.

The trap: calling a winner from 3 leads against 1. Below the minimum data, every difference is noise, so the honest verdict is CONTINUE.

## Inputs

- **Required:** a campaign name, or "all active experiments".
- **Recommended:** a target CPL or cost per MQL. Without one, compare arms with each other only.
- **Optional:**
  - window (default: since each experiment started, capped at 60 days)
  - a new end date for a running Google Ads or Microsoft Ads experiment
  - "readout only", which skips actions

## Step 0: Preflight

1. `get_current_date`: window end yesterday; end dates must be today or later.
2. `get_account_details`: name the account.
3. `get_integrations_status`: a disconnected channel makes its arms unreadable.
4. `get_credit_balance`: each change costs about 5 credits.

## Step 1: Resolve and read

5. `search_campaigns_by_names` with the name. Use the entry only if `exact_match` is true; otherwise list the matches and ask.
6. `search_experiments` with `search_name` set to the campaign name (pages of 50): `experimentId`, `statusLabel`, `dailyBudget`, `startDate`, `endDate`.
7. `experiment_performance_stats` with `campaignName` and no other filters, `size` large enough for every row. Read spent, impressions, clicks, leads, mqls, cpl, ctr, goal, channel, audienceName, adName, offerName, adTypes.
8. `performance_metrics` with `endpoint: "ads"`, `experimentIds`, the window, `oppsStartDate`/`oppsEndDate`: `totalOpps`, `totalTriggered`.

## Step 2: Group arms and test

Group experiments that share channel and goal and differ by exactly one ingredient (audience, ad or offer). Compare each arm with the group's best arm.

- Lead goal: conversion rate p = leads ÷ clicks. Pooled p̄ = total leads ÷ total clicks. z = (p1 − p2) ÷ √(p̄(1 − p̄)(1/n1 + 1/n2)), with n = clicks.
- CTR goal: same test on clicks ÷ impressions.
- CONVO or MESSAGE ads: use actionClicks ÷ sends.
- Then compare CPL too: a higher conversion rate at a far higher CPC can still lose.

| |z| | Confidence band |
|---|---|
| 1.96 or more | **HIGH** (95%) |
| 1.645 to 1.96 | **MEDIUM** (90%) |
| under 1.645 | **NOT SIGNIFICANT** |

Minimum data per arm (rules of thumb, not Metadata limits): 5+ leads for lead tests, 1,000+ impressions for CTR tests. Below that the band is **INSUFFICIENT DATA**, whatever z says.

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| Any triggered or influenced opportunity | **PROTECT** | Never paused here |
| Wins at MEDIUM or HIGH, CPL ≤ target (or best in group), delivery ratio ≥ 0.8 | **SCALE** | +20% daily budget; +50% only if 30+ leads and stable for 3+ weeks |
| Wins but delivery ratio < 0.8 | **SCALE BLOCKED** | No raise; audience is the limit |
| Loses at MEDIUM or HIGH and CPL > 1.5 × best arm or target | **KILL** | Pause |
| Spend ≥ 2 × target CPL (or $150) and 0 leads over 14+ days | **KILL** | Pause, even without a significance test |
| NOT SIGNIFICANT or INSUFFICIENT DATA | **CONTINUE** | No change; say roughly how much more data it needs |

Delivery ratio = 14-day average daily spend (an `experiment_performance_stats` call over the last 14 complete days) ÷ `dailyBudget`. Raise budgets in 20% steps at most every 3 to 5 days. Never judge a CTR-goal arm on leads.

## Confirmation gate

Show one preview, split by action type. Each action type gets its own yes.

- **Budget raises:** experiment ID, name, daily budget now → new, change %, added spend per day.
- **Pauses:** experiment ID, name, spend, leads, CPL, daily spend stopped.
- **End date changes (only if asked):** experiment ID, channel, end date now → new.

Ask for approval of all, some (by ID), or none, per section. Then:
1. Re-check status with `search_experiments`. Raise or pause only rows still Active.
2. Raises: `update_experiments_daily_budgets` with `budgets` mapping ID to new value. If it returns `requires_confirmation`, nothing changed; show the impact. The schema has no `confirm_budget_impact` field, so ask the user to make that change in the Metadata app instead.
3. Pauses: `manage_experiment` with `action: "pause"`, one per ID.
4. End dates: `update_experiment_end_date` with `experiment_id` and `end_date` (YYYY-MM-DD, within a year). It works only on Active Google Ads or Microsoft Ads experiments. It refuses LinkedIn, Meta and Reddit (their end dates move campaign-wide only), Performance Max, and experiments with excluded or no saved locations. For a Completed experiment the path is `manage_experiment` with `action: "reactivate"` and `end_date`, which spends again, so only on the user's explicit request; it may return `requires_confirmation`, and only after the user accepts that impact call again with `confirm_budget_impact: true`.

## Verify and receipt

- Re-read with `search_experiments`: budget before → after, status before → after ("still Active, pending sync" if not yet Paused).
- End date: `status: "submitted"` means requested, not changed. Report it as requested until `search_experiments` shows the new date. `unchanged` means nothing was sent.
- Undo: raise back with `update_experiments_daily_budgets`; restart with `manage_experiment` `action: "restart"` (may return `requires_confirmation`; show the impact, then call again with `confirm_budget_impact: true` only after approval).

## Output

```
Campaign: <name> (<id>) | Window: <start> to <end> | Target CPL: $<x or "none, arms compared">
Summary: N experiments; S SCALE, C CONTINUE, K KILL, P PROTECT.

Test group: <channel>, varying <audience | ad | offer>
| ID | Arm | Spend | Clicks | Leads | Conv rate | CPL | Opps | z vs best | Band | Verdict |
```

## Rules

- Never call a winner below 90% confidence or below the minimum data.
- Never pause a PROTECT experiment.
- Never use `update_experiment_end_date` on LinkedIn, Meta or Reddit experiments.
- Never reactivate a Completed experiment unless the user asked for it.
- Never act without approval of those exact IDs in this conversation.
- If the user said "readout only", make no changes.
