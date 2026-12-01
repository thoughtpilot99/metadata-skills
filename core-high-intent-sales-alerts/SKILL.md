---
name: core-high-intent-sales-alerts
description: Use this skill when the user wants a ranked list of accounts that are heating up, for sales to act on now. It reads Metadata's account journey data for rising engagement scores, high-intent page visits and ad engagement, removes customers and accounts already in an open deal, and gives each remaining account a tier, the evidence and a suggested outreach angle. Read-only. Trigger phrases include "which accounts are heating up", "hot accounts for sales", "high intent accounts this week", "who visited pricing", "sales handoff list", "rising engagement", "accounts to call".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Insights (Spotlight) web tracking live. CRM connected for deal and customer filtering.
---

# High-intent sales alerts

Builds a short, ranked handoff list of accounts whose engagement is rising, with the evidence a rep needs to open the conversation. The output is a HOT / WARM / WATCH table with an angle per account, ready to paste into Slack or a CRM task. It is for the marketer who runs the weekly sales sync. It changes nothing.

The trap: sending sales the accounts with the most touches. High totals usually mean customers, partners or competitors browsing. Rank on change (score delta, new high-intent pages) and filter out customers and open deals first.

## Inputs

- **Required:** none. Default: the last 14 days, top 20 accounts.
- **Recommended:** the high-intent pages that matter (pricing, demo, comparison, integrations), and the target account list if sales only works named accounts.
- **Optional:**
  - window (7, 14 or 30 days)
  - list size
  - include accounts not yet in the CRM (default yes, flagged)
  - country or industry filter

## Step 0: Preflight

1. `get_current_date`: compute the window in ISO 8601.
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: without a CRM, customer and deal filtering cannot run. Say so and mark every account "CRM status unknown".

## Step 1: Field catalog

4. `search_insights_criteria_fields` with `search_keywords: ["score", "trend", "intent", "page", "status"]`. Confirm the exact names and options for SCORE, TREND, HIGH_INTENT_PAGES, PAGE_URL, ACCOUNT_STATUS and IN_CRM. If the catalog is empty, the Spotlight subscription is missing: stop and say so.

## Step 2: Pull candidates

5. `get_insights_report` with the window, sorted `engagementScoreClassificationDelta,desc`, with criteria for TREND rising (use the option label the catalog returns). Take 3 pages.
6. `get_insights_report` with the window, sorted `highIntentDetails,desc`, with criteria `{"field":"HIGH_INTENT_PAGES","operator":null,"type":"BOOLEAN","value":true}`. Take 3 pages.
7. If the user named pages: one more call with PAGE_URL LIKE "/pricing" (and similar), as an OR group.
8. Merge on domain. Keep company, domain, score, score delta, high-intent details, page views, sessions, last touch date, in-CRM status and the ACCOUNT_LIST membership.

## Step 3: Enrich and filter

9. `get_account_summary_insights` with the merged domains, in batches of 25. Read totalTouches, channels, websiteVisits, openOppsAmount, closedWonOppsAmount and engagementScore. Read each answer from the entry carrying its own domain.
10. `get_account_opportunities_insights` with the same domains and `status: ["OPEN", "CLOSED_WON"]`. CLOSED_WON means customer. OPEN means an active deal: route it to the owner, do not treat it as a new lead.
11. `website_engagement_stats` with `dateRange: "LAST_14_DAYS"` and again with `"LAST_30_DAYS"`. This is site-wide, not per account. Use it only to tell whether a spike is the account or the whole site (for example, a launch week).

## Decision rules

Score each account (rules of thumb):
- +3 for a high-intent page in the window (pricing, demo, comparison)
- +2 for an engagement score that moved up a class
- +2 for 3+ sessions in the window
- +1 for engagement from 2+ channels (ads and web)
- +1 for being on a target account list
- Minus 2 when the only signal is ad impressions

| Condition | Tier | Action |
|---|---|---|
| Score ≥ 6 and no open deal, not a customer | **HOT** | Sales outreach within 48 hours |
| Score 4 to 5 | **WARM** | SDR sequence plus a retargeting ad |
| Score 2 to 3 | **WATCH** | Recheck next week |
| Open opportunity | **ROUTE TO OWNER** | Tell the account owner; never a cold touch |
| Closed won | **CUSTOMER** | Drop; flag for customer success if it is pricing activity |
| Competitor domain or own domain | **DROP** | Exclude |

Outreach angle by evidence:
- pricing or plans pages: a budget and ROI conversation; offer a pricing walkthrough
- comparison or competitor pages: a differentiation note and a switching story
- integration or docs pages: a technical evaluation; offer a solutions engineer
- case studies: a peer proof story from the same industry
- ad engagement only: share the content asset they engaged with; no meeting ask yet

Mark an account LOW CONFIDENCE when it has fewer than 2 sessions and a single signal.

## Verify

- Each HOT account must have at least two independent signals. Re-read any HOT account with only one, or demote it.
- If the site-wide sessions rose more than 50% against the 30-day rate, warn that the spikes may be campaign-driven traffic rather than buying intent.
- Write "not reported" for missing fields. Never invent page names.

## Output

```
Account: <name> | Window: <start> to <end> | Candidates: N | After filters: M
Summary: H HOT, W WARM, T WATCH; R routed to owners; C customers removed.

| Tier | Company | Domain | Score | Evidence (pages, sessions, channels, score change) | In CRM | Open opp | Suggested angle | First step |

Routed to owners (open deals)
| Company | Opp amount | Signal | Note for the owner |
```

Then a 3-line Slack-ready summary of the HOT accounts.

## Rules

- Read-only. Never create, edit or send anything; there is no tool here to post alerts, so the user pastes them.
- Never name or guess individual visitors; the data is account-level.
- Never send a customer or an open-deal account to sales as a new lead.
- Every figure carries its window.
- For the full stage view of a target list, suggest `core-account-journey-insights` as an optional next step.
