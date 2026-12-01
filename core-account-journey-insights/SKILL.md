---
name: core-account-journey-insights
description: Use this skill when the user wants to know where each target account stands in its buying journey in Metadata, and what to do next with each one. It reads the ABM account lists, their funnel performance and the account-level journey data, places every target account at its furthest stage (Reached, Engaged, Converted, Qualified, Influenced, Won), flags where accounts are stuck, and recommends the next action per stage. Read-only. Trigger phrases include "where are our target accounts", "account journey report", "ABM funnel", "which accounts are engaged", "how is our ABM list doing", "stage our accounts", "stuck accounts".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Account-level journey data needs the Insights (Spotlight) subscription; opportunity stages need a CRM connected.
---

# Account journey insights

Places every account on a target list at its furthest journey stage and turns that into a to-do list for marketing and sales. The output is a stage funnel per list, a per-account table with the next action, and the list of stuck accounts. It is for the ABM owner preparing a pipeline review or a sales sync. It changes nothing.

The trap: reading list-level counts and calling the program healthy. "40% engaged" can hide that the ten Best-tier accounts are all stuck at Reached. Always go down to account level for the accounts that matter.

## Inputs

- **Required:** none. Default: all READY account lists over the last 90 complete days.
- **Recommended:** the list or lists to review, and which accounts are top tier.
- **Optional:**
  - window (30, 90 or 180 days)
  - channels (LINKEDIN, FACEBOOK, INSTAGRAM, GOOGLE_ADS)
  - number of accounts to detail (default 25)

## Step 0: Preflight

1. `get_current_date`: compute the window, ending yesterday, in ISO 8601 (YYYY-MM-DDT00:00:00.000Z).
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: without a CRM, the Qualified, Influenced and Won stages may be empty. Say so up front instead of reporting zeros as results.

## Step 1: Lists and list-level funnel

4. `get_abm_account_lists` with `status: "READY"`. Keep id, name, type and account count.
5. `account_list_performance` with the window, `size` large enough for every list, and the channels if given. Per list, read: accounts, reachedAccounts, engagedAccounts, convertedAccounts, qualifiedAccounts, influencedOppsAccounts, wonAccounts, spend-side metrics (impressions, clicks, leads), influencedAmount and triggeredAmount.

## Step 2: Account-level stages

6. `search_insights_criteria_fields` with `search_keywords: ["account list"]` to get the exact ACCOUNT_LIST field and its options.
7. `get_insights_report` with the window and criteria `{"operator":"AND","match":[{"field":"ACCOUNT_LIST","operator":"IN","type":"MULTIPICKLIST","value":["<list name>"]}]}`, sorted `timeInJourney,desc`. Page through. Keep company, domain, total touches, last touch date, engagement score, time in journey and in-CRM status.
8. `account_funnel_reports` once per `reportTab` (REACHED, ENGAGED, CONVERTED, MQL, OPPS, WON) with the same window and `size: 10000`. Build one domain set per stage. These reports cover social ad touches only (type SOCIAL).
9. Give each listed account its furthest stage:
   - Won = WON
   - Influenced = OPPS
   - Qualified = MQL
   - Converted = CONVERTED
   - Engaged = ENGAGED
   - Reached = REACHED
   - Not reached = in none of them
10. `get_account_summary_insights` with the domains of the top accounts (Best tier first, then Qualified and Influenced). Read totalTouches, channels, websiteVisits, openOppsAmount, closedWonOppsAmount and engagementScore.

## Decision rules

Per account (rules of thumb, not Metadata guarantees):

| Stage | Stuck if | Next action |
|---|---|---|
| Not reached | 30+ days in the program | Check the list matched on the channel; check the audience is attached to a live campaign |
| Reached | No engagement after 30 days | New creative or angle; check frequency is not past fatigue |
| Engaged | No conversion after 30 days | Retarget with a mid-funnel offer (case study, calculator) |
| Converted | Not qualified after 14 days | Sales or SDR follow-up on the lead; check lead routing |
| Qualified | No opportunity after 30 days | Buying-committee ads to other personas; SDR sequence |
| Influenced | Opp open with no new touches in 21 days | Opportunity acceleration: proof and objection content to the account |
| Won | n/a | Move to the customer exclusion; consider expansion |

Per list:

| Ratio over the window | Verdict | Meaning |
|---|---|---|
| Reached ÷ accounts < 50% | **REACH GAP** | Matching, budget or bid problem |
| Engaged ÷ reached < 20% | **MESSAGE GAP** | Creative or audience-persona problem |
| Converted ÷ engaged < 5% | **OFFER GAP** | Offer or landing page problem |
| Qualified ÷ converted < 30% | **QUALITY GAP** | Lead quality or wrong personas |
| Otherwise | **HEALTHY** | Keep going; scale the best tier |

Mark any list with under 50 accounts or under 5 converted accounts as LOW CONFIDENCE.

## Verify

- Cross-check: the count of accounts placed per stage should match `account_list_performance` within reason. If it is off by more than 10%, say the two sources disagree and quote both.
- Write "not reported" for any missing field. Never extrapolate.
- If the Insights catalog comes back empty, the Spotlight subscription is missing. Report list-level results only and say why.

## Output

```
Account: <name> | Window: <start> to <end> (<n> complete days) | Lists: <names>
Summary: N target accounts; R reached, E engaged, C converted, Q qualified, I influenced, W won; S stuck.

List funnel
| List | Accounts | Reached | Engaged | Converted | Qualified | Influenced | Won | Influenced $ (USD) | Verdict |

Accounts (sorted by stage, then by time in journey)
| Company | Domain | Stage | Days in journey | Last touch | Touches | Score | Open opp $ | Stuck? | Next action |

Stuck accounts, top 10 for the sales sync
| Company | Stage | Stuck for | Evidence | Owner action |
```

## Rules

- Read-only. Never create, edit or archive anything in this skill.
- Every figure carries its window; money is in the account currency.
- Never add stage counts from different windows together.
- Never call an account Won or Influenced without CRM data behind it.
- Never name individual people; this is account-level data.
- For a sales handoff of rising accounts, suggest `core-high-intent-sales-alerts` as an optional next step.
