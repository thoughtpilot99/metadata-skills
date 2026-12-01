---
name: core-board-pipeline-report
description: Use this skill when the user needs a quarterly board or leadership view of how paid media turned into pipeline. It reports spend, leads, MQLs, triggered and influenced opportunities, pipeline amounts, cost per opportunity and channel mix for the quarter against the previous quarter, and labels every pipeline figure with an honest attribution confidence. Read-only. Trigger phrases include "board report", "quarterly pipeline report", "paid media to pipeline", "how much pipeline did ads create", "cost per opportunity this quarter", "QBR numbers", "marketing sourced pipeline from paid".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with a CRM (Salesforce or HubSpot) connected for opportunity data. Read-only.
---

# Board pipeline report

A quarter-level report a CFO or board can trust: what paid media cost, what pipeline it is linked to, and how sure we are about that link. It separates **triggered** opportunities (a lead from the ads became the opportunity) from **influenced** ones (the account saw or clicked ads before an opportunity opened) and never blends them.

The trap: presenting influenced pipeline as pipeline the ads created. Influence is real but loose; most opportunities at a targeted account will show some ad touch. A board will discount the whole report once they spot that.

## Inputs

- **Required:** none. Default: the last complete calendar quarter vs the quarter before.
- **Recommended:** the `funnel_id` of the account's funnel, for stage conversion rates. No tool lists funnels; the user finds it in the Metadata app (Spotlight funnels). Without it, the report skips the funnel section and says so.
- **Optional:** quarter to date instead; a fiscal year start month; the company's total pipeline for the quarter (from the user), to show paid media's share.

## Step 0: Preflight

1. `get_current_date`: quarter bounds. If the user asks for this quarter, mark every figure "quarter to date through <yesterday>".
2. `get_account_details`: name the account.
3. `get_integrations_status`: if no CRM is connected, opportunity figures are unavailable. Report spend, leads and MQLs only and say so in the first line.

## Step 1: Quarter totals

4. `account_level_stats` with `startDate`/`endDate` for the quarter (no `timeframe`), then the previous quarter. Read spent, leads, mqls, triggeredOpps, triggeredOppsAmount, influencedOpps, influencedOppsAmount, triggeredClosedWonOpps, triggeredClosedWonOppsAmount, roiTriggeredOpp, roiInfluencedOpp, and the channel breakdown.
5. `get_converted_leads_summary` for each quarter: total leads, MQLs, `uniqueDomain`, triggered and influenced opportunities and amounts. If its counts differ from step 4 by more than 10%, show both and say they use different scopes.

## Step 2: Channel and campaign mix

6. `experiment_performance_stats` with the quarter dates, `sort: "triggeredAmount,desc"`, `size` large enough for every row (page by `totalElements`). Roll up spend, leads, MQLs, triggeredAmount, oppsAmount by channel and by campaign. This also covers Reddit and Microsoft Ads, which the account breakdown can omit.
7. `performance_metrics` with `endpoint: "offer"`, quarter dates, `oppsStartDate` = quarter start and `oppsEndDate` = today (opportunities lag). Read `totalOpps`, `totalTriggered`, `cpOppInfluenced`, `cpOppTriggered` per offer, to show which content types feed pipeline.

## Step 3: Accounts and funnel

8. `account_funnel_reports` with `reportTab: "OPPS"`, then `"WON"`, quarter dates, `size` large enough for every row: count of accounts (all accounts the ads reached, not only a target list) with opportunities and wins. Name the top five by company and domain.
9. Only if the user gave a `funnel_id`: `deep_funnel_stats` with `funnel_id`, quarter dates, `opportunityModel: "TRIGGERED"`, then `"INFLUENCED"`. Report stage conversion rates.

## Decision rules

Attribution confidence, shown next to every pipeline number:

| Condition | Label | How to present |
|---|---|---|
| Triggered opps, 10+ in the quarter, CRM connected | **HIGH** | "Created from paid media leads" |
| Triggered opps, 3 to 9 | **MEDIUM** | Same wording, plus "small sample" |
| Triggered opps, under 3 | **LOW** | Show the count, no cost per opp |
| Influenced opps (any count) | **DIRECTIONAL** | "Accounts that engaged with ads before the opportunity"; never "created" |
| Closed-won triggered | **HIGH** if 3+, else **LOW** | Show amount and count |
| No CRM | **NOT AVAILABLE** | Omit the row; say why |

Cost per opportunity = quarter spend ÷ triggered opps (primary) and ÷ influenced opps (secondary). Compute it only for HIGH or MEDIUM rows.

Quarter verdict:
- **GROWING**: triggered pipeline up 15%+ with spend up less than pipeline.
- **STABLE**: triggered pipeline within ±15%.
- **DECLINING**: triggered pipeline down 15%+.
- **TOO EARLY**: quarter to date with under 45 days, or under 3 triggered opps in both quarters.

Opportunity lag: opps created after the quarter from quarter leads are still counted when `oppsEndDate` is today. Say so in a footnote, and note the previous quarter has had longer to mature.

## Output

```
<Account> | Paid media pipeline report | <Qn YYYY> (<start> to <end>) vs <Qn-1> | USD
Verdict: <GROWING | STABLE | DECLINING | TOO EARLY>. <one sentence>

Summary
| Metric | This quarter | Last quarter | Change | Confidence |
| Spend | | | | n/a |
| Leads / MQLs | | | | n/a |
| Triggered opps / pipeline $ | | | | HIGH/MEDIUM/LOW |
| Influenced opps / pipeline $ | | | | DIRECTIONAL |
| Closed won (triggered) | | | | |
| Cost per triggered opp | | | | |

Channel mix
| Channel | Spend | Share | MQLs | Triggered opps | Triggered $ | Cost per triggered opp | Influenced $ |

Top campaigns by triggered pipeline (top 5)
Top offers by opportunities (top 5)
Accounts with opportunities: <n> | won: <n> | top 5: <company (domain)>
Funnel stages: <rates, or "not included: funnel_id not supplied">

Method notes: attribution definitions, opportunity window, figures as of the run date (opportunity counts can still change as the CRM updates), any scope differences.
```

## Rules

- Read-only: no changes of any kind.
- Never add triggered and influenced opportunities or amounts together.
- Never describe influenced pipeline as created, sourced or generated by ads.
- Never guess a `funnel_id`; ask for it or skip the funnel section.
- Never compute cost per opp on fewer than 3 opportunities.
- Every figure carries its quarter and currency. Write "not reported" for missing metrics.
- If the user gives total company pipeline, show paid media's share for triggered only.
