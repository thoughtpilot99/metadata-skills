---
name: linkedin-frequency-and-saturation
description: Use this skill when the user wants to know whether LinkedIn audiences are under-reached, healthy, or over-served. It measures account penetration and an impressions-per-member frequency proxy over 90 days, compares them to the healthy band (warm in-feed about 15 to 25 per 90 days, 70 to 80% penetration), gives each audience a verdict of LOW PENETRATION, ON TARGET, ROOM TO PUSH or OVER-FREQUENCY, and adjusts experiment budgets only after approval. Trigger phrases include "are we over-serving on LinkedIn", "LinkedIn frequency check", "audience saturation", "ad fatigue on LinkedIn", "how much of our ABM list are we reaching", "LinkedIn penetration".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected for budget changes.
---

# LinkedIn frequency and saturation

Shows, per LinkedIn audience and ABM list, how much of it you reach and how often. Each one gets a verdict and an action: more budget, fresh creative, wider targeting or less spend. Budget changes run only after approval. Built for ABM and paid social managers.

LinkedIn does not hand Metadata a frequency number, and frequency caps can't be set from Metadata. This skill builds an honest proxy from what the MCP reports and labels it as one. The common mistake is to read low CTR as bad creative when the audience has simply seen the ad 40 times.

## Inputs

- **Required:** none. Default: all LinkedIn audiences with spend, last 90 complete days, plus the last 30 days for trend.
- **Recommended:** target CPL; which audiences are warm (retargeting, ABM) and which are cold.
- **Optional:** campaign or audience name filter; "report only".

## Step 0: Preflight

1. `get_current_date`: windows end yesterday.
2. `get_account_details`: name the account.
3. `get_integrations_status`: LinkedIn must be connected for any budget change.
4. `get_credit_balance` if changes may follow (5 credits per update).

## Step 1: Penetration

5. `account_list_performance` with `channels` "LINKEDIN", `startDate`/`endDate` for the 90-day window (ISO 8601), `size` 500. Penetration = `reachedAccounts` ÷ `accounts`. Also read `engagedAccounts` and `impressions`.
6. `account_funnel_reports` with `reportTab` REACHED, `type` SOCIAL, `startDate`/`endDate` (both required) for the same window, `sort` "impressions,desc", `size` 500. Impressions per reached account shows whether a few accounts soak up the spend. This report has no channel filter: SOCIAL can include Meta, so say so if Meta is also running.

## Step 2: Frequency proxy

7. `performance_metrics` with `endpoint` customAudience, `channels` ["LINKEDIN"], `startDate`/`endDate` for the 90-day window, `usedInActiveExperiments` true. Read `impressions`, `audienceSize`, `ctr`, `cpl`, `leads`, `spend`.
8. Repeat with `endpoint` "customAudience/group" for target groups.
9. Frequency proxy F = impressions ÷ (audienceSize × penetration). Use the ABM list penetration where the audience is a list. Otherwise penetration is unknown, so use impressions ÷ audienceSize and label it "lower bound".

## Step 3: Fatigue signal

10. `experiment_performance_stats` with `channels` ["LINKEDIN"], `startDate`/`endDate` for the last 30 days, `size` 50 (page while `totalElements` exceeds the rows returned), then again for the 60 days before. Compare CTR per `audienceName`, and keep each row's `experimentName` for the gate. A drop of 20% or more is a fatigue signal.

## Decision rules

| Condition (90 days) | Verdict | Action |
|---|---|---|
| Penetration under 50%, or F under 8 | **LOW PENETRATION** | Raise budget on the best experiment (20% step), check audience is active and bids are AUTO_BID |
| Penetration 50 to 70%, F under 15, CPL at or below target | **ROOM TO PUSH** | Raise daily budget by up to 20% on the experiments serving it |
| Penetration 70 to 80%, F 15 to 25 | **ON TARGET** | Hold; refresh creative every 6 to 8 weeks |
| F over 25, or CTR down 20%+ vs prior period | **OVER-FREQUENCY** | New creative first; then exclude converters, widen with lookalike personas, or cut budget 20% |
| Under 50 clicks or 5 leads | **LOW CONFIDENCE** | Report only |

- The 15 to 25 band and 70 to 80% penetration are rules of thumb for warm in-feed audiences, not Metadata guarantees. Cold prospecting can sit lower.
- Penetration over 90% with F over 25 means the audience is too small: widen it.
- Message and conversation ads follow their own send limits; leave them out of F.
- Increase budgets at most every 3 to 5 days.

## Confirmation gate

Only ROOM TO PUSH, LOW PENETRATION and OVER-FREQUENCY budget changes are actions. Creative refresh and widening are recommendations for other workflows.

1. `search_experiments` with `search_name` set to each experiment name from Step 3 (it matches experiment or campaign names, not audience names), `launched_experiment_statuses` ["Active"], `size` 50, to get the experiment IDs and their current `dailyBudget`. Confirm each row's name matches before acting.
2. Preview one table: experiment ID, name, audience, verdict, daily budget now → new, change %, daily and 30-day budget impact, 5 credits each.
3. Ask the user to approve all, some by ID, or none.
4. `update_experiments_daily_budgets` with `budgets` mapping only approved IDs to new values. Never more than +20% in one step. If the server answers `requires_confirmation`, nothing changed: show the budget impact it reports and follow its instructions only after the user agrees. Never add a parameter the tool schema does not list.
5. Approval covers only those IDs in this run.

## Verify and receipt

- Re-read with `search_experiments` and show daily budget before → after per experiment.
- Report any ID that did not change.
- Undo: `update_experiments_daily_budgets` with the old values, behind the same gate.
- Recheck penetration and frequency in 14 days; one week is too short on LinkedIn.

## Output

```
Account: <name> | Window: <start> to <end> (90 days) | Currency: <cur>
Summary: <n> audiences. <a> ON TARGET, <b> ROOM TO PUSH, <c> LOW PENETRATION, <d> OVER-FREQUENCY, <e> LOW CONFIDENCE.

| Audience / list | Type | Size | Penetration | Impr. 90d | Freq proxy | CTR 30d vs prior | CPL | Verdict | Action |

Proxy note: frequency = impressions ÷ (size × penetration); <lower bound where penetration unknown>.
```

Then the gate, then the receipt.

## Rules

- Always label frequency as a proxy, and say which formula you used.
- Never claim to set a frequency cap: Metadata can't set LinkedIn frequency caps, audience expansion or Audience Network.
- Never raise a budget more than 20% in one step, or on LOW CONFIDENCE rows.
- Never change budgets without approval for those exact experiment IDs.
- If the user said "report only", skip the gate.
- State window and currency on every figure.
