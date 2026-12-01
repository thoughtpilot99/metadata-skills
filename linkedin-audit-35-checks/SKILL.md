---
name: linkedin-audit-35-checks
description: Use this skill when the user wants a full health audit of their LinkedIn advertising in Metadata. It runs 35 checks in seven layers (tracking, audiences, budget and bids, creative, offers, frequency, results by segment), gives each one PASS, WARN or FAIL with the evidence behind it, scores the account and ranks the top fixes. It is read-only and changes nothing. Trigger phrases include "audit our LinkedIn ads", "LinkedIn account audit", "what is wrong with our LinkedIn campaigns", "LinkedIn health check", "run the 35 point LinkedIn audit", "score our LinkedIn setup".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected. Read-only.
---

# LinkedIn audit: 35 checks

A read-only audit of a Metadata account's LinkedIn program. Each check gets PASS, WARN or FAIL with the number that decided it, and the account gets a score out of 70. Built for a paid social lead or agency auditor who needs evidence, not opinions.

Senior operators audit in a fixed order: tracking first, because every later number depends on it. An average audit starts at CTR and misses that half the conversions never fire.

## Inputs

- **Required:** none. Default window: the last 90 complete days, with the last 30 for trend checks.
- **Recommended:** target CPL. Without one, use the median LinkedIn CPL over the window.
- **Optional:** a campaign name filter; ABM list names that matter most.

## Step 0: Preflight

1. `get_current_date`: windows end yesterday.
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: LinkedIn must be connected; note `reconnectRequired` or `connectionPending`, and whether a CRM is connected.
4. Tell the user the audit costs about 40 to 60 credits in reads and reports.

## Step 1: Collect (read only)

5. `list_linkedin_conversions`.
6. `list_wizard_campaigns` with `status` "Launched,Draft" (page through `totalPages`), then `get_campaign_by_wizard_id` for each LinkedIn campaign with spend.
7. `experiment_performance_stats` with `channels` ["LINKEDIN"], the window, `size` 200, paged.
8. `performance_metrics` with `channels` ["LINKEDIN"], `startDate`/`endDate`, three times: `endpoint` ads, `endpoint` offer, `endpoint` customAudience. Add `oppsStartDate`/`oppsEndDate`.
9. `list_target_groups` and `retrieve_target_group_by_id` for groups in active experiments; `get_matched_audiences` with `channel` LINKEDIN and `type` (required) set to the audience types in use, for example ["FIRMOGRAPHIC_INCLUDE", "NATIVE_TARGETING_CSV", "NATIVE_LINKEDIN", "CONTACT_LIST", "LINKEDIN_RETARGETING", "WEBSITE_RETARGETING"], `size` 200, paged.
10. `list_budget_groups`, `get_abm_account_lists`, `account_list_performance` (`channels` "LINKEDIN", `startDate`/`endDate`), `demographic_country_stats` (`channels` "LINKEDIN", window as `fromMonth`/`toMonth`, which take full ISO timestamps), `get_converted_leads_summary` (`channels` ["LINKEDIN"]), `get_offer` for each Lead Gen offer in use.

If a source returns nothing, the check is **MISSING**, never a guess.

## Step 2: Run the 35 checks

| ID | Check | PASS | WARN | FAIL |
|---|---|---|---|---|
| **Tracking** |
| T1 | LinkedIn connection | connected, no flags | reconnectRequired | pending or disconnected |
| T2 | Enabled conversions | 1+ | | 0 |
| T3 | Conversions firing (`last_received_at`) | all within 7 days | some stale | none ever fired |
| T4 | Landing page campaigns have conversion actions | all | some | none |
| T5 | CRM connected for pipeline | yes | | no |
| **Audiences** |
| A1 | Inactive audiences in live experiments | 0 | | 1+ |
| A2 | Target group reach | all 10K+ | 1 under 10K | most under 10K |
| A3 | Customer exclusion on prospecting | present | | absent |
| A4 | Competitor or job seeker exclusions | present | partial | absent |
| A5 | ABM lists matched accounts | all 300+ | some under 300 | most under 300 |
| **Budget and bids** |
| B1 | Campaign goal matches budget group goal | all | | any mismatch |
| B2 | Experiments WithoutSpend over 7 days | 0 | 1 to 3 | 4+ |
| B3 | Spend on experiments at 2× target CPL with 0 leads | under 10% | 10 to 25% | over 25% |
| B4 | Budget group pacing (spent vs budget for elapsed time) | 80 to 110% | 60 to 80% | under 60% or capped |
| B5 | Budget concentration in one experiment | under 40% | 40 to 60% | over 60% with CPL above target |
| **Creative** |
| C1 | Active ads per audience | 3+ | 2 | 1 |
| C2 | Formats in use | 3+ | 2 | 1 |
| C3 | Single image CTR | 0.45%+ | 0.3 to 0.45% | under 0.3% |
| C4 | CTR last 30 days vs prior 60 | within 20% | down 20 to 35% | down over 35% |
| C5 | Message and conversation ads judged on opens and action clicks | open rate 50%+ | 35 to 50% | under 35% |
| **Offers** |
| O1 | Lead Gen form length | 5 fields or fewer | 6 to 8 | 9+ |
| O2 | Form conversion rate (`formConversionRate`) | 10%+ | 5 to 10% | under 5% |
| O3 | Offers in LinkedIn slots locked to LINKEDIN | all | | any other channel |
| O4 | Offer mix across funnel stages | 2+ stages | 1 stage, 2+ offers | 1 offer |
| O5 | Offer MQL rate | 30%+ | 15 to 30% | under 15% |
| **Frequency** |
| F1 | ABM penetration (reached ÷ accounts) | 70 to 80% | 50 to 70% or over 90% | under 50% |
| F2 | Audience impressions ÷ audience size, 90 days | 15 to 25 | 8 to 15 or 25 to 35 | under 8 or over 35 |
| F3 | Engaged ÷ reached accounts | 15%+ | 8 to 15% | under 8% |
| F4 | Retargeting audiences exist (LINKEDIN_RETARGETING or engagement) | yes, in use | built, unused | none |
| F5 | Converters excluded from prospecting | yes | | no |
| **Results by segment** |
| R1 | Countries with CPL over 2× median and 5+ leads | 0 | 1 | 2+ |
| R2 | Countries with spend 2× target CPL and 0 leads | 0 | 1 | 2+ |
| R3 | Audiences with CPL over 2× median | 0 | 1 to 2 | 3+ |
| R4 | LinkedIn MQL rate (`mqlRate`) | 25%+ | 10 to 25% | under 10% |
| R5 | Influenced or triggered opps in 90 days | 1+ | | 0 with CRM connected |

Thresholds are rules of thumb from LinkedIn practice, not Metadata guarantees. Say so in the report.

## Decision rules

| Score (PASS 2, WARN 1, FAIL 0) | Verdict | Meaning |
|---|---|---|
| 60 to 70 | **HEALTHY** | Tune, do not rebuild |
| 45 to 59 | **FIX** | Fix FAIL rows in layer order |
| under 45 | **REBUILD** | Fix tracking and audiences before spending more |

- Any FAIL in Tracking caps the verdict at FIX: results data can't be trusted.
- MISSING checks score 0 and are listed separately, so the user sees what could not be measured.
- Rows under 50 clicks or 5 conversions are LOW CONFIDENCE and can only WARN, never FAIL, unless spend is clearly wasted.
- Never judge conversation or message ads on CTR, or brand awareness (CTR goal) experiments on leads.

## Output

```
Account: <name> | Window: <start> to <end> (90 days) | Currency: <cur> | Target CPL: $<x> (<how set>)
Summary: Score <s>/70, <verdict>. <p> PASS, <w> WARN, <f> FAIL, <m> MISSING.

| Layer | ID | Check | Result | Evidence |
...
Top 5 fixes (ordered by layer, then spend at stake)
| # | Check | Fix | Money at stake per month |
```

The frequency proxy in F2 assumes every audience member was reached; say that it is an upper bound.

## Rules

- Read-only. Make no changes. For fixes, suggest these optional next steps: linkedin-conversion-tracking-check, linkedin-demographic-waste-cutter, linkedin-frequency-and-saturation, linkedin-lead-gen-form-optimizer.
- Every check shows its evidence number and window. Write MISSING instead of estimating.
- Never add conversions across different attribution windows.
- Frequency caps, audience expansion and Audience Network settings can't be read or set through Metadata; don't score them.
- State the currency and window on every figure.
