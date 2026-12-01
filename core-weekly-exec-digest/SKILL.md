---
name: core-weekly-exec-digest
description: Use this skill when the user wants a short weekly summary of paid media for executives or the team. It compares the last full week with the week before across every channel in Metadata, covering spend, leads, CPL, MQLs and opportunities, names the biggest movers up and down, and closes with three recommended actions. Read-only. Trigger phrases include "weekly digest", "exec summary for last week", "how did we do last week", "week over week report", "Monday update", "paid media weekly recap", "summary for my CMO".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Read-only; a connected CRM adds opportunity figures.
---

# Weekly exec digest

A one-screen weekly summary a CMO can read in a minute: what we spent, what it produced, what moved, and what to do next. It compares the last full Monday to Sunday week with the week before. It changes nothing.

The trap: reporting a 40% CPL jump on 6 leads, or praising a channel whose leads came from one company. The digest marks low-volume changes and checks lead concentration before calling anything a trend.

## Inputs

- **Required:** none. Default: last complete Monday to Sunday week vs the one before.
- **Recommended:** a target CPL or cost per MQL, to judge levels and not just changes.
- **Optional:** a different week start (for example Sunday); channels to exclude; an audience ("board", "team") that only changes tone, never numbers.

## Step 0: Preflight

1. `get_current_date`: find the last complete week. If today is Monday, last week ended yesterday.
2. `get_account_details`: name the account.
3. `get_integrations_status`: list any disconnected or reconnect-required channel, and whether a CRM is connected. Without a CRM, opportunity rows read "CRM not connected".

## Step 1: Account and channel totals

4. `account_level_stats` with `startDate`/`endDate` for last week (no `timeframe`), then for the week before. Read spent, impressions, clicks, leads, mqls, cpl, triggeredOpps, influencedOpps, triggeredOppsAmount, influencedOppsAmount, and the channel breakdown. Empty totals mean zero delivery.
5. Its channel breakdown can omit Reddit and Microsoft Ads. Fill them from step 6, grouped by channel.

## Step 2: Movers

6. `experiment_performance_stats` for each week, no status filter, `sort: "spent,desc"`, `size` large enough for every row (page by `totalElements`). Keep experiment, campaign, channel, goal, spent, leads, mqls, cpl.
7. Roll up by campaign. A mover is a campaign whose change ranks in the top three by absolute value on:
   - spend change ($)
   - leads change
   - CPL change, only where both weeks have 5+ leads
8. `get_converted_leads_summary` for each week (`startDate`, `endDate`): MQLs, `uniqueDomain` vs `total` for concentration, triggered and influenced opportunities.

## Decision rules

Headline status for the week:

| Condition (last week vs week before) | Status |
|---|---|
| Leads or MQLs up 10%+ and CPL flat or down | **IMPROVING** |
| Within ±10% on spend, leads and CPL | **STEADY** |
| CPL up 20%+ with 20+ leads each week, or MQLs down 20%+ | **SLIPPING** |
| A channel stopped delivering, or a reconnect is required | **NEEDS ATTENTION** |
| Under 20 leads in either week | **LOW VOLUME** (show numbers, skip percentages) |

Flags on any figure:
- **LOW CONFIDENCE**: under 5 leads or 50 clicks in either week.
- **CONCENTRATED**: `uniqueDomain` under half of `total` leads (a few companies made most of the leads).

Pick the three actions from what the data shows, in this priority:
1. Fix a broken connection or tracking (optional next step: `core-account-health-check`).
2. Explain a SLIPPING CPL (optional next step: `core-cpl-spike-root-cause`).
3. Stop zero-lead spend (optional next step: `core-wasted-spend-killer`).
4. Move budget to the campaign with the best cost per MQL or opportunity (optional next step: `core-budget-reallocation-by-pipeline`).
5. Check month pacing if spend moved 20%+ (optional next step: `core-budget-pacing-monitor`).

Each action names the object, the number behind it, and the expected effect. No generic advice.

## Output

```
<Account> | Paid media week of <Mon date> to <Sun date> vs <prev Mon> to <prev Sun> | USD
Status: <IMPROVING | STEADY | SLIPPING | NEEDS ATTENTION | LOW VOLUME>. <one sentence: the main reason>

Headline
| Metric | Last week | Week before | Change |
| Spend | | | |
| Leads | | | |
| CPL | | | |
| MQLs | | | |
| Opps triggered / influenced | | | |
| Pipeline triggered / influenced ($) | | | |

By channel
| Channel | Spend | Leads | CPL | MQLs | Spend chg | CPL chg |

Top movers
| Campaign | Channel | What moved | Last week | Week before | Note |

Recommended actions
1. <action> | why: <number> | expected effect: <effect>
2. ...
3. ...

Notes: <disconnected channels, LOW CONFIDENCE rows, concentration, "figures as of <run date>">
```

Keep it to one screen. Round money to whole dollars and percentages to whole numbers.

## Rules

- Read-only: never pause, edit, move budget or connect anything in this skill.
- Always compare complete weeks of equal length.
- Never sum triggered and influenced opportunities; show them side by side.
- Never show a percentage change on under 5 leads; show the raw numbers.
- Never add CTR-goal (brand awareness) spend into CPL; report it on its own line.
- Every figure carries its week and currency. Write "not reported" when a metric is missing.
- Exactly three recommended actions, each tied to a number in the digest.
