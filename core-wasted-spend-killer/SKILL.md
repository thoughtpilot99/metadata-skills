---
name: core-wasted-spend-killer
description: Use this skill when the user wants to find and stop paid ads money that produces nothing, across LinkedIn, Meta, Google, Microsoft and Reddit in Metadata. It ranks active experiments by spend with zero or near-zero conversions, separates real waste from low-data noise, and pauses the losers only after the user approves each batch. Trigger phrases include "find wasted spend", "what is burning money", "kill the losers", "spend with no leads", "pause the bad campaigns", "where are we wasting budget", "zero conversion experiments".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Pausing needs the destructive scope (launch:campaigns) on the API key.
---

# Wasted spend killer

Finds the experiments in a Metadata account that spend money without producing leads or pipeline. It separates real waste from noise and pauses the waste behind an explicit approval. The output is a ranked kill list with the money it saves per day, and a receipt for every pause.

In Metadata, each audience × ad × offer combination runs as its own **experiment** inside a campaign. Waste usually hides in a few experiments inside campaigns that look fine overall, so this skill works at experiment level and never pauses a whole campaign to fix one bad cell.

## Inputs

- **Required:** none. With no input, it reviews all channels over the last 14 complete days.
- **Recommended:** a target CPL (or cost per MQL). Without one, the waste line is 2× the account's own median CPL over the window, or $150 if the account has no leads.
- **Optional:**
  - channels to include
  - a campaign name filter
  - a longer window (30 days for low-volume accounts)
  - "report only", which skips the pause step entirely

Ask once, in a single message, only if the user named a campaign that matches several.

## Step 0: Preflight

1. `get_current_date`: compute the window from the real date. End yesterday, so a partial day doesn't distort the numbers.
2. `get_account_details`: name the account you are acting on in your first line.
3. `get_integrations_status`: note any channel that needs reconnecting. A disconnected channel can show $0 spend that isn't real.

## Step 1: Pull experiment-level performance

4. `experiment_performance_stats` for the window:
   - `launchedExperimentStatuses: ["Active"]`, sorted by spend descending, `size` high enough to get every row (page if needed).
   - Fields to keep: experiment id and name, campaign, channel, audience, ad, offer, spend, impressions, clicks, leads, MQLs, CPL.
5. `performance_metrics` with `endpoint` set to ads, the same `startDate`/`endDate`, plus `oppsStartDate`/`oppsEndDate`. Read `totalOpps`, `totalTriggered` and `cpOppInfluenced` per experiment (`experimentIds`), to protect experiments that create pipeline even when their CPL looks high. If the CRM isn't connected, say that opportunity data is unavailable.
6. For LinkedIn message and conversation ads, judge by opens, sends and action clicks, not CTR. Use `performance_metrics` with `endpoint` for ads and `sort` set to `actionClicks,desc`.

## Step 2: Classify every experiment

Compute the waste line W: the target CPL × 2, or the fallback above.

## Decision rules

| Condition (in the window) | Verdict | Action |
|---|---|---|
| Spend ≥ W and 0 leads and 0 opps | **KILL** | Pause, after approval |
| Spend ≥ W, leads > 0 but CPL > 3× target and 0 MQLs or opps | **KILL** | Pause, after approval |
| CPL 1.5× to 3× target, or under 50 clicks | **FIX** | Keep running; suggest a creative or audience change |
| Spend < W and 0 leads | **WAIT** | Too little data; recheck in 7 days |
| Any experiment with an influenced or triggered opportunity | **PROTECT** | Never pause in this skill |
| CPL ≤ target | **KEEP** | No change |

Notes for the judgement:
- Under 5 conversions, a CPL is noise. Treat such rows as WAIT unless spend is clearly past W.
- Brand-awareness (CTR goal) experiments aren't judged on leads. Report them separately and never mark them KILL here.
- If one campaign's experiments are almost all KILL, flag the offer or landing page as the likely cause rather than listing each cell.

## Confirmation gate

Before pausing anything, show one preview table of the KILL rows, with these columns: experiment ID, name, channel, campaign, spend, leads, CPL, daily spend now, and verdict reason. Add a total line: "Pausing these N experiments stops about $X per day."

Ask the user to approve all, some (by ID), or none. Then:
1. Re-check each approved experiment's status with `search_experiments` (`search_name`). Pause only those still Active.
2. `manage_experiment` with `action: "pause"` for each approved ID. Pausing doesn't trigger the budget confirmation flow, but if any response says `requires_confirmation`, stop and show it.
3. Approval covers only the listed IDs, in this run. Never pause FIX, WAIT or PROTECT rows, and never pause a whole campaign with `manage_campaign` unless the user asks for that campaign by name.

## Verify and receipt

- The change is asynchronous. Re-read with `search_experiments` and report each one as Paused, or as "still Active, pending sync".
- Receipt per experiment: ID, name, status before → after, daily spend stopped.
- How to undo: `manage_experiment` with `action: "restart"`. A restart may return `requires_confirmation` with budget-group impact. Show that impact, and only then call again with `confirm_budget_impact: true`.

## Output

```
Account: <name> | Window: <start> to <end> (14 complete days) | Waste line: $<W> (<how set>)
Summary: N experiments reviewed, $X spent; K KILL ($Y), F FIX, W WAIT, P PROTECT.

KILL candidates
| ID | Experiment | Channel | Campaign | Spend | Leads | MQLs | CPL | Why |

FIX (keep running, change something)
| ID | Experiment | Problem | Suggested change |

PROTECT (pipeline even if CPL is high)
| ID | Experiment | Opps influenced/triggered | Spend |
```

Then the confirmation gate, and after approval the receipt.

## Rules

- Never invent or extrapolate numbers. If a metric is missing, write "not reported".
- State the window and currency on every figure.
- Never pause anything without approval in this conversation for those exact IDs.
- Never judge CTR-goal (brand awareness) experiments on leads, or message/conversation ads on CTR.
- Never act on low-confidence rows (under 50 clicks or 5 conversions), except clear spend ≥ W with zero results.
- If the user said "report only", skip the confirmation gate and make no changes.
