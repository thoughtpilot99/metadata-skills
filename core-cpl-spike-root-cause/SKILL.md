---
name: core-cpl-spike-root-cause
description: Use this skill when cost per lead jumped and the user wants to know exactly why. It compares the current window with the previous one, splits the CPL change across channels, campaigns, experiments and then audiences, ads and offers, separates mix effects (spend moved to pricier places) from rate effects (the same places got pricier), and checks for tracking, connection and delivery problems before blaming performance. Read-only. Trigger phrases include "why did CPL go up", "CPL spike", "cost per lead doubled", "leads got expensive", "what changed this week", "root cause the CPL increase", "why are leads down".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Read-only.
---

# CPL spike root cause

Explains a CPL increase with evidence. It finds which slice of the account moved the number, whether the cause is where money went or how well it worked, and rules out broken tracking first. The output is one named root cause, its share of the change, and the proof.

The trap: chasing the experiment with the worst CPL. The worst CPL often barely moved the total. What matters is each slice's **contribution**: its spend divided by total leads, now versus before.

## Inputs

- **Required:** none. Default: last 7 complete days vs the 7 days before.
- **Recommended:** the windows the user saw the spike in (for example "since Monday").
- **Optional:** a channel or campaign to focus on; a 14-day window for low-volume accounts (under 20 leads a week).

## Step 0: Preflight

1. `get_current_date`: windows end yesterday. Both windows must be the same length and, if possible, the same weekdays.
2. `get_account_details`: name the account.
3. `get_integrations_status`: note any channel with `connected: false`, `reconnectRequired`, `connectionPending` or `errors`, and whether the CRM is connected.

## Step 1: Confirm the spike is real

4. `account_level_stats` with `startDate`/`endDate` for the current window, then the previous (no `timeframe`). Read spent, leads, cpl and the channel breakdown.
5. `get_converted_leads_summary` for each window (`startDate`, `endDate`). Compare its lead total and per-channel totals with step 4.

Stop and report **NOISE** if either window has under 20 leads, or the lead change is within 2 × the square root of the previous leads. Say the move is within normal variation and suggest a longer window.

## Step 2: Rule out tracking and delivery first

6. If step 4 leads dropped on a channel but spend did not, and step 5 shows the same drop, check the source:
   - `list_linkedin_conversions` (LinkedIn only): any enabled conversion whose `last_received_at` is before the current window started has stopped firing.
   - `experiment_performance_stats` with `launchedExperimentStatuses: ["Failed", "Disconnected"]` for the current window.
7. For a CPL-goal experiment on a landing page offer that went from leads to zero, `get_offer` with `offer_id` to check the form and thank-you page. Never blame the form from stats alone.

## Step 3: Decompose the change

8. `experiment_performance_stats` for each window, no status filter, `sort: "spent,desc"`, `size` large enough for every row (check `totalElements`, page if needed). Keep experiment, campaign, channel, audience, ad, offer, goal, spent, leads.
   - Drop CTR-goal rows: they capture no leads by design. Report their spend separately, and decompose the lead-goal CPL (lead-goal spend ÷ leads). If that differs from the account CPL in step 4, show both and say why.
9. For each slice i at each level (channel, then campaign, then experiment):
   - contribution = spend_i ÷ total leads of that window
   - Δ contribution = current − previous. These add up exactly to the total CPL change.
   - share of change = Δ contribution ÷ total Δ CPL.
10. Label each top slice:
    - **MIX**: its share of spend rose 5+ points while its own CPL moved less than 15%.
    - **RATE**: its own CPL rose 25%+ while its spend share moved under 5 points.
    - **BOTH**, or **DEAD SPEND** (spend in the current window with 0 leads).
11. Drill only into the slices that explain 60% or more of the change together. For each, `performance_metrics` with `endpoint` set to `customAudience`, then `ads`, then `offer`, filtered by `experimentIds`, same two windows. Note: its `channels` filter accepts only FACEBOOK, LINKEDIN, REDDIT, MICROSOFT_ADS; filter Google Ads by `campaignName` instead. For CONVO or MESSAGE ads, compare opens, sends and actionClicks, not CTR.
12. Rate-effect evidence to look for: CTR down 20%+ (creative fatigue), conversion rate down with CTR flat (offer or landing page), CPM up 25%+ with CTR flat (auction cost or audience saturation), audience size small.

## Decision rules

Pick the first root cause that fits, in this order.

| Evidence | Root cause | Next step |
|---|---|---|
| Under 20 leads a window or change within noise | **NOISE** | Re-run on 14 days |
| Leads stopped on a channel while spend continued, conversion not firing, or reconnect required | **TRACKING / CONNECTION** | Fix the connection or conversion before any budget change |
| Failed or Disconnected experiments that carried leads last window | **DELIVERY** | Repair or relaunch those experiments |
| MIX slices explain 50%+ of the change | **MIX SHIFT** | Show where spend moved and who moved it (new campaign, budget group change) |
| RATE slices explain 50%+, with CTR down 20%+ | **CREATIVE FATIGUE** | Refresh the named ads |
| RATE, CTR flat, conversion rate down | **OFFER / LANDING PAGE** | Check the named offer |
| RATE, CPM up, CTR flat | **AUCTION / AUDIENCE COST** | Widen or rotate the named audience |
| DEAD SPEND explains 30%+ | **NEW WASTE** | Review those experiments for pausing |

Mark any slice with under 50 clicks or under 5 leads in either window as LOW CONFIDENCE, and never name it as the sole root cause.

## Output

```
Account: <name> | Current: <start> to <end> | Previous: <start> to <end> | Currency: <USD>
Root cause: <VERDICT>. CPL $<prev> → $<cur> (+<x>%); <slice> explains <y>% of the change.

Account totals
| Window | Spend | Leads | CPL | MQLs |

Checks ruled out: tracking <ok/issue>, connections <ok/issue>, failed experiments <n>

Contribution to the CPL change (top slices, sum = total change)
| Level | Slice | Spend prev → cur | Leads prev → cur | Own CPL prev → cur | Δ contribution | Share | Label |

Evidence for <slice>
| Ingredient | Metric | Prev | Cur | Change |

Recommended next step: <one action> (optional skill: <folder name>)
```

## Rules

- Read-only: this skill never pauses, edits or moves budget.
- Rule out tracking and connection issues before naming a performance cause.
- Never compare windows of different lengths.
- Never add CTR-goal spend into lead CPL.
- Never name a LOW CONFIDENCE slice as the root cause on its own.
- Contributions must sum to the total CPL change; if they don't, say which rows are missing and why.
- State the window and currency on every figure. Write "not reported" for missing metrics.
