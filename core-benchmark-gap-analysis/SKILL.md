---
name: core-benchmark-gap-analysis
description: Use this skill when the user wants to know how their paid ads results compare with similar B2B companies, and where the biggest gaps are. It pulls the account's live channel metrics from Metadata, asks Metadata's cross-account benchmarks for the matching cohort (industry, size, channel, format), ranks the gaps by money at stake, and gives a concrete action per gap. Read-only. Trigger phrases include "how do we compare to benchmarks", "is our CPL good", "benchmark our LinkedIn results", "industry benchmarks", "where are we below average", "gap analysis", "are our CTRs normal".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with at least one ad channel delivering.
---

# Benchmark gap analysis

Compares the account's own CTR, CPC, CPM, conversion rate, CPL and cost per opportunity with a Metadata cohort benchmark for each channel. It ranks the gaps by the dollars they cost and recommends one action per gap. The output is a gap table, the three biggest fixes, and a note on data quality. It is for the marketing lead asking "are we good or not?". It changes nothing.

The trap: comparing a 7-day number from one source with a cohort median from another and calling a 10% difference a problem. Benchmarks are periodic cohort data, not live and not a guarantee. As a rule of thumb, gaps inside ±20% are noise.

## Inputs

- **Required:** none. Default: the last 90 complete days, all delivering channels.
- **Recommended:** the industry and size, if the account's own profile is wrong.
- **Optional:**
  - channels
  - campaign goal (Lead Gen or Brand Awareness; default both, reported apart)
  - ad format focus (image, video, document, conversation)

## Step 0: Preflight

1. `get_current_date`: set the window, ending yesterday, in ISO 8601.
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: list the channels to analyse; leave out disconnected ones.

## Step 1: Account context (periodic)

4. `query_metadata_analytics_account` with a question such as "What industry, employee size and country is this account, and which channels and ad formats did it run in the last 90 days?". Use it for the cohort definition only. It is an overnight roll-up: never take live numbers from it.

## Step 2: Live account numbers

5. `account_level_stats` with `startDate` and `endDate` only (no `timeframe`). Read the totals and `channelBreakDown`: impressions, clicks, spent, leads, mqls, cpc, cpl, cpm, ctr, conversionRate, influencedOpps and triggeredOpps. An empty breakdown means no delivery (zeros), not missing data.
6. Per channel, compute cost per influenced opportunity = spend ÷ influencedOpps when opps exist.
7. For format detail on the worst channel, `performance_metrics` with `endpoint: "ads"`, the same dates, and `channels` (FACEBOOK, LINKEDIN, REDDIT or MICROSOFT_ADS only). Group by `adFormat`. Google Ads cannot be filtered by that field, so use the Google line from step 5. Judge CONVO and MESSAGE ads on opens, sends and actionClicks, never CTR.

## Step 3: Cohort benchmarks

8. `query_metadata_analytics_benchmarks` once per channel. Ask about a cohort, not a company. For example: "Median and quartile CTR, CPC, CPM, conversion rate and CPL for LinkedIn single image Lead Gen campaigns at B2B software companies with 200 to 1,000 employees in North America." Pass the returned `conversation_id` into the next call to keep the context.
9. Record each benchmark with its stated cohort and period. If the answer gives no figure for a metric, write "no benchmark".

## Decision rules

Gap = (account minus benchmark) ÷ benchmark. For cost metrics (CPC, CPM, CPL, cost per opp) higher is worse; for rate metrics (CTR, conversion rate) lower is worse.

| Gap (worse direction) | Verdict |
|---|---|
| More than 50% worse | **CRITICAL GAP** |
| 20% to 50% worse | **GAP** |
| Within ±20% | **AT PAR** |
| More than 20% better | **AHEAD** |

Money at stake per gap = channel spend in the window × the share of the gap (capped at 50%). Rank by money at stake, not by percentage.

Confidence: under 50 clicks or under 5 conversions for a channel means LOW CONFIDENCE. Give no verdict beyond "insufficient data".

Actions by metric:
- **CTR gap:** creative and message. Test new hooks, check frequency fatigue, and check the audience matches the persona.
- **CPM gap:** the audience is narrow or contested. Widen it (LinkedIn reach under 10K, Meta under 50K) or adjust the schedule.
- **CPC gap with normal CTR:** an auction problem. Check bids and the audience overlap between campaigns.
- **Conversion rate gap:** offer or form. Cut form fields, test a Lead Gen form against the landing page, check page speed.
- **CPL gap with normal conversion rate:** a traffic cost problem. Fix CPC or CPM first.
- **Cost per opp gap with good CPL:** lead quality. Tighten the persona and add qualifying form questions.
- **AHEAD:** a candidate for budget, scaled in steps of 20% or less every 3 to 5 days.

## Verify

- Check that the window, currency and goal match between the account numbers and each benchmark. If the benchmark period or cohort differs a lot, say so beside the row.
- Never combine Lead Gen and Brand Awareness results in one line.
- Write "not reported" for missing metrics. Never estimate.

## Output

```
Account: <name> | Window: <start> to <end> (90 complete days) | Cohort: <industry, size, region> | Currency: <code>
Summary: C critical gaps, G gaps, A at par, H ahead. Biggest money at stake: <channel, metric, $>.

| Channel | Metric | Account | Benchmark (cohort, period) | Gap % | Verdict | Spend in window | Money at stake | Confidence |

Top 3 fixes
1. <channel, metric>: <action>; check again after <14 or 30> days with <metric>.
```

## Rules

- Read-only. Never change campaigns, budgets or audiences in this skill.
- Never present a benchmark as a Metadata guarantee or as live data.
- Never take live numbers from `query_metadata_analytics_account`.
- Never ask the benchmarks tool about a named company; ask about cohorts.
- Every figure carries its window and currency.
