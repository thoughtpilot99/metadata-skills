---
name: microsoft-ads-account-audit
description: Use this skill when the user wants a health check of their Microsoft Ads (Bing) search activity in Metadata. It runs a fixed list of checks (connection, spend and conversions, search terms, negatives, keywords, ads, extensions, locations, tracking, parity with Google) and grades each PASS, WARN or FAIL with the evidence and the fix. It is read-only and changes nothing. Trigger phrases include "audit our Bing account", "Microsoft Ads health check", "is our Bing setup any good", "review Microsoft Ads", "what is wrong with Bing", "Bing audit", "check our Microsoft campaigns".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Microsoft Ads channel connected. Read-only.
---

# Microsoft Ads account audit

A read-only audit of every Microsoft Ads search campaign in a Metadata account. It grades a fixed set of checks PASS, WARN or FAIL, shows the evidence for each, and ends with a ranked fix list. It is for marketers who imported Google into Bing once and haven't looked since. It also says plainly which checks the MCP cannot see, so they can be done by hand.

## Inputs

- **Required:** none. With no input it audits all Microsoft campaigns over the last 30 complete days.
- **Recommended:** a target CPL or CPA. Without one, the waste line is 2× the Microsoft median CPL in the window, or $150 if there are no conversions.
- **Optional:**
  - a campaign name filter
  - brand terms (so they are never flagged as waste)
  - a 60- or 90-day window for low-volume accounts

## Step 0: Preflight

1. `get_current_date`: set the window, ending yesterday.
2. `get_account_details`: name the account.
3. `get_integrations_status`: MICROSOFT_ADS must be connected, with no `errors`. If it is not, stop: Microsoft is connected in the Metadata platform UI (`connect_channel` does not support it). A broken connection can show $0 spend that isn't real.

## Step 1: Inventory and performance

4. `experiment_performance_stats` with `channels: ["MICROSOFT_ADS"]`, the window, sorted by spend descending, `size` large enough for every row (page if `totalElements` is larger). Keep campaign, experiment, spend, clicks, conversions, leads, MQLs, CPL.
5. `list_wizard_campaigns` (status Launched), then `get_campaign_by_wizard_id` for each campaign with spend: daily budget, structure, keyword groups, ads, offers, negative lists.
6. `performance_metrics` with `endpoint: "keywords"`, `channels: ["MICROSOFT_ADS"]`, the window, `sort: "spent,desc"`.

## Step 2: Run the checks

7. **Search terms:** `list_search_terms` with `channel: "MICROSOFT_ADS"` (the default is Google), `sort: "spent,desc"`, `size: 100`, paging through `totalPages`. Compute the share of spend on terms with 0 conversions, and the spend on terms whose `addedExcluded` is still "Added".
8. **Negatives:** `list_negative_keywords_list` with `channel: "MICROSOFT_ADS"`, then `get_negative_keywords_list_details` for each. Count lists against the 20-list cap (the tool states 20 per account), and check which lists each campaign has attached.
9. **Ads:** `get_ad_details` for the Microsoft ad IDs from Step 1: headline count, description count, duplicated lines.
10. **Extensions:** `list_extensions` with `channel: "MICROSOFT_ADS"` and count each type.
11. **Locations:** `get_campaign_targeting_locations` with the campaign IDs. Compare with `demographic_country_stats` (delivery, `fromMonth`/`toMonth`) to spot spend in countries nobody chose. Its documented `channels` values are FACEBOOK, LINKEDIN, GOOGLE_ADS and INSTAGRAM; try `channels` "MICROSOFT_ADS", and if rows are not split out for Microsoft, mark delivery by country not readable rather than using blended rows.
12. **Tracking:** `get_campaign_utms` per campaign; note values that are placeholders (for example "UPDATE ME") or inherited.
13. **Google parity (import drift):** `list_negative_keywords_list` and `list_extensions` with `"GOOGLE_ADS"`; compare counts and names with Microsoft.

## Decision rules

| Check | PASS | WARN | FAIL |
|---|---|---|---|
| Connection | connected, no errors | reconnect advised | disconnected |
| Search-term waste (0-conversion spend share) | under 15% | 15% to 30% | over 30% |
| Negatives attached per campaign | 1+ list, reviewed in 30 days | lists exist, none recent | no Microsoft list attached |
| Keywords spending ≥ waste line with 0 conversions | none | 1 or 2 | 3 or more |
| Headlines per ad | 8 to 15 | 5 to 7 | 3 or 4, or duplicates |
| Descriptions per ad | 3 or 4 | 2 | duplicates |
| Sitelinks / callouts / snippets in Microsoft library | 4+ / 4+ / 1+ | some missing | none at all |
| Locations | match the plan | only US (the default) on a non-US plan | spend in an untargeted country |
| UTMs | set and specific | inherited platform default | placeholder value |
| Parity with Google | lists and extensions match | small gaps | Microsoft has none of Google's negatives |

Judgement notes:
- Mark any keyword or term with under 50 clicks or 5 conversions LOW CONFIDENCE. It counts toward FAIL only when spend is past the waste line with 0 conversions.
- Never flag brand terms as waste.
- Learning: under about 30 conversions a month, do not judge the bid strategy.

## Not visible through the MCP (manual checks)

Say these plainly. Never mark them PASS:
- **Quality Score** (Microsoft's keyword-level score): read the keyword grid in Microsoft Advertising; flag keywords scored 4 or below.
- **Ad distribution, search partners and the Microsoft Audience Network**: check the campaign's network setting and the publisher report in Microsoft Advertising. B2B search often wastes money on syndicated partners.
- **Scheduled Google imports**: a recurring import can overwrite edits made in Metadata or Bing. Check Import history in Microsoft Advertising.
- **Final URL Suffix**: write-only here; check Advanced Settings.
- **Location exclusions**: never readable.
- **LinkedIn profile targeting and bid adjustments**: not exposed.

## Confirmation gate

This skill is read-only and has no write step, so there is nothing to approve. If the user asks for a fix, name the next skill to run (for example `microsoft-search-term-miner` or `microsoft-extensions-maximizer`) and let that skill run its own approval gate. Never make a change from inside the audit.

## Verify and receipt

No changes are made. The receipt is the audit itself: every row cites the tool it came from and the window. State which reads failed or were partial (for example `summary.partial` from the locations tool), and rerun those before calling a check PASS.

## Output

```
Account: <name> | Channel: Microsoft Ads | Window: <start> to <end> (30 complete days) | Currency: <cur>
Summary: X PASS, Y WARN, Z FAIL, M manual. Microsoft spend $S, conversions C, CPL $P.

| # | Check | Grade | Evidence (window) | Fix | Next skill |

Top 5 fixes, ranked by money at stake:
1. ...

Manual checks in Microsoft Advertising: <list>
```

## Rules

- Never write, pause, or attach anything in this skill.
- Always pass `"MICROSOFT_ADS"` where a tool takes a channel; Google is the default on search tools.
- Never invent a metric; write "not reported" or MANUAL.
- Put the window and currency on every figure.
- Never answer a targeting question from delivery data, or a delivery question from targeting data.
