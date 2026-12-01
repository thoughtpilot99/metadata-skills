---
name: google-ads-account-audit
description: Use this skill when the user wants a health check of the Google Ads search setup in Metadata. It reviews tracking, the brand and non-brand split, match types, search terms, negative lists, responsive search ads, extension coverage, locations and the final URL suffix, and gives each check PASS, WARN or FAIL with the evidence and the fix. It is read-only and changes nothing. Trigger phrases include "audit our Google Ads", "Google Ads health check", "what is wrong with our search campaigns", "review our Google setup", "search account audit", "is our Google tracking right".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the GOOGLE_ADS channel connected for live data. Read-only.
---

# Google Ads account audit

A read-only audit of every Google Ads search campaign in the account, in the order a senior search operator checks: tracking first, then structure, then traffic quality, then assets and settings. Each check gets **PASS**, **WARN** or **FAIL**, the evidence behind it, and the fix with the skill that can make it. Nothing is changed.

## Inputs

- **Required:** none. Default scope is every Google campaign with spend in the last 30 complete days.
- **Recommended:** brand terms (default: the account name and its domain stem), target cost per lead or CPA (default: 2× the account's Google median CPL as the waste line, or $150 with no leads).
- **Optional:** campaign name filter, a longer window (90 days for low volume), countries the business actually sells in.

## Step 0: Preflight

1. `get_current_date`: window ends yesterday.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Google Ads and CRM state. If Google is disconnected, FAIL the tracking check and say live figures may read $0.

## Step 1: Scope and tracking

4. `account_level_stats` with `startDate` and `endDate`: Google spend, clicks, leads, MQLs, opportunities in the window.
5. `list_wizard_campaigns` with `status` "Launched" and `size` 100; keep campaigns with Google spend. `experiment_performance_stats` with `channels` ["GOOGLE_ADS"], sorted `spent,desc`, `size` 200, every page.
6. Tracking verdict: read each row's `goal` first. A CTR-goal (Brand Awareness) experiment captures no leads by design, so judge leads only on CPL-goal rows. CPL-goal Google spend over 2× the waste line with zero leads is FAIL (likely broken conversion tracking or a form not mapped; read the offer with `get_offer` before naming a cause). The MCP cannot read Google conversion actions or primary goals; mark them MISSING and ask the user to confirm them in Google Ads.

## Step 2: Brand and non-brand

7. `experiments_keywords_stats` with the window, `size` 10000, `sort` `spend,desc`. Tag a keyword brand when it contains a brand term.
8. PASS when brand keywords live in their own campaign or experiment. WARN when brand is mixed into non-brand experiments: blended CPL then flatters non-brand.

## Step 3: Match types and keyword health

9. From the same rows, spend share by `matchType` and keyword status. Sort a second call by `qualityScoreHist` to list low Quality Score keywords.
10. `list_experiment_keywords` with each campaign name to read `primaryStatus`; NOT_ELIGIBLE keywords with reasons are a WARN.
11. BROAD carrying over 40% of spend with fewer than 30 conversions a month is FAIL.

## Step 4: Search terms

12. `list_search_terms` with `channel` GOOGLE_ADS, ISO `startDate` and `endDate`, `sort` `spent,desc`, `size` 100, every page.
13. Compute the share of spend on terms with 0 conversions, and list terms with spend over 2× the target CPA and 0 conversions. More than 25% of spend on zero-conversion terms is FAIL.

## Step 5: Negatives

14. `list_negative_keywords_list` (count against the 20-list cap) and `get_negative_keywords_list_details` per list.
15. For each campaign, `search_campaigns_by_names` and read the Google channel's attached negative lists from `payload` (check `exact_match`). A live non-brand campaign with no list is FAIL.
16. Conflict check: any negative that equals or contains a positive keyword's text blocks your own traffic. That is FAIL.

## Step 6: Ads, extensions, locations, suffix

17. Ad IDs from the campaign payload, then `get_ad_details` (comma-separated IDs). Count headlines and descriptions per RSA.
18. `list_extensions` with `channel` GOOGLE_ADS, grouped by `type`. The campaign payload shows which are attached where the platform returns them; if not, write "attachment not readable".
19. `get_campaign_targeting_locations` with the campaign IDs. A United States-only target on a campaign the user describes as global is the classic default trap. Exclusions are never readable (`exclusions.readable` is false); never claim a campaign excludes or does not exclude a place. Presence versus interest targeting is not exposed: mark MISSING.
20. `get_account_utm_defaults` once, then `get_campaign_utms` per campaign. Report each value with its origin. A value still holding the UPDATE ME placeholder is FAIL. Never report "no UTMs": empty means inherited.

## Decision rules

| Check | PASS | WARN | FAIL |
|---|---|---|---|
| Tracking | Leads recorded, CRM connected | No CRM, so no MQL or opp data | Spend over 2× waste line, 0 leads |
| Brand split | Brand isolated | Brand mixed into some experiments | Brand mixed into most non-brand spend |
| Match types | EXACT and PHRASE lead | BROAD 20% to 40% of spend | BROAD over 40%, under 30 conv/month |
| Search terms | Under 10% spend on 0-conv terms | 10% to 25% | Over 25% |
| Negatives | Every live campaign has a list, no conflicts | Lists stale or near the 20 cap | A campaign with none, or a conflict |
| RSAs | 10+ headlines, 4 descriptions | 5 to 9 headlines | 3 to 4 headlines or 2 descriptions |
| Extensions | 4+ sitelinks, 4+ callouts, 1+ snippet | One type missing | No sitelinks |
| Locations | Matches selling countries | Unclear intent | US default on a non-US business |
| URL suffix and UTMs | Resolved, consistent | Mixed sources across campaigns | Placeholder value |

Any check on under 50 clicks or 5 conversions is LOW CONFIDENCE. Write "insufficient data" instead of a verdict when there is nothing to judge.

## Confirmation gate

None. This skill only reads. If the user asks to fix something, name the skill that does it and run that skill, which has its own gate.

## Verify and receipt

There is nothing to verify because nothing changed. Re-running the audit after fixes is the receipt: show the before and after verdict per check.

## Output

```
Account: <name> | Window: <start> to <end> (30 complete days) | Google spend: $<x> USD
Summary: <p> PASS, <w> WARN, <f> FAIL. Biggest risk: <one line>.

| # | Check | Verdict | Evidence (window, USD) | Fix | Skill |
```

Then the top 3 fixes ranked by money at stake, and the MISSING items the user must check in Google Ads (conversion actions, presence versus interest, auction insights).

Fix skills: `google-search-term-ngram-miner`, `google-negative-keyword-library`, `google-rsa-copy-lab`, `google-extensions-maximizer`, `google-geo-and-url-suffix-setup`, `google-brand-defense`.

## Rules

- Never call a write or destructive tool in this skill.
- Never filter `performance_metrics` by GOOGLE_ADS; it does not accept it. Use the tools above.
- Never estimate a value the MCP cannot read. Write MISSING.
- Never answer a targeting question from delivery data.
- State the window and currency on every figure.
