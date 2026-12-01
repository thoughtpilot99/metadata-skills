---
name: microsoft-google-parity-check
description: Use this skill when the user runs the same search campaign on Google Ads and Microsoft Ads (Bing) in Metadata and wants to know where the two have drifted apart. It compares keywords, negative keyword lists, ads, extensions, locations, UTMs and URL suffix, and budgets side by side, labels every difference, and fixes the real gaps on the Microsoft side only after approval. Trigger phrases include "compare Google and Bing", "is Microsoft in sync with Google", "parity check", "Bing drifted from Google", "mirror Google to Microsoft", "what is missing on Bing", "sync negatives to Microsoft".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with Google Ads and Microsoft Ads connected for live data and for write steps.
---

# Microsoft and Google parity check

Compares a Google Ads search campaign with its Microsoft Ads twin and lists every drift: keywords, negatives, ads, extensions, locations, tracking and budget. Each difference gets a verdict, and the real gaps are fixed on Microsoft behind one approval. It is for teams that build on Google first and expect Bing to follow, and then find months later that it didn't.

The twin can be one Metadata campaign with both channels enabled, or two separate campaigns. The skill handles both.

## Inputs

- **Required:** the campaign name (or the two names, Google and Microsoft).
- **Recommended:** which side is the source of truth (default: Google).
- **Optional:**
  - a performance window (default: last 30 complete days)
  - "report only", which skips every write

Ask once only if a name matches several campaigns.

## Step 0: Preflight

1. `get_current_date`: compute the window, ending yesterday.
2. `get_account_details`: name the account.
3. `get_integrations_status`: both GOOGLE_ADS and MICROSOFT_ADS must be connected for live comparison. If Microsoft is not connected, stop and say it is connected in the Metadata platform UI (`connect_channel` does not support Microsoft).
4. `get_credit_balance` if fixes are likely.

## Step 1: Resolve both sides

5. `search_campaigns_by_names` with the name(s). Use only rows with `exact_match: true`, or confirm a neighbour with the user.
6. `get_campaign_by_wizard_id` for each campaign ID. From the GOOGLE_ADS and MICROSOFT_ADS channel blocks read: enabled, structure (native or Precision), daily budget, keyword groups, ads, offers, audiences, negative lists and extensions, where shown.

## Step 2: Compare, area by area

7. **Keywords.** Compare keyword groups and match types from the payloads. For live keyword rows, `experiments_keywords_stats` for the window with `keywordOrExperimentName` set to each campaign or experiment name (no channel filter exists, so match on experiment names).
8. **Negatives.** `list_negative_keywords_list` once with `channel: "GOOGLE_ADS"` and once with `channel: "MICROSOFT_ADS"`. Then `get_negative_keywords_list_details` (same channel value, page through `totalPages`) for each attached list. Diff keyword text and match type.
9. **Ads.** `get_ad_details` with the ad IDs of each side. Compare headlines, descriptions and landing URLs. Google RSAs never serve on Microsoft; the Microsoft side needs its own ad.
10. **Extensions.** `list_extensions` with `channel: "GOOGLE_ADS"`, then `"MICROSOFT_ADS"`, grouped by type. If the payload does not show campaign attachments, compare libraries and mark attachment NOT READABLE.
11. **Locations.** `get_campaign_targeting_locations` with both campaign IDs. Compare countries and states per channel. Exclusions are never readable, so mark them NOT READABLE.
12. **Tracking.** `get_campaign_utms` for UTM mappings per channel, with their origin. The Final URL Suffix has no read tool: mark it NOT READABLE and ask the user to check Advanced Settings in each channel.
13. **Performance and budget.** `experiment_performance_stats` with `channels: ["GOOGLE_ADS"]`, then `["MICROSOFT_ADS"]`, and `campaignName` set: spend, clicks, conversions, CPL.

## Decision rules

| Finding | Verdict | Action |
|---|---|---|
| Same on both sides | **MATCH** | None |
| On Google, missing on Microsoft, still relevant | **DRIFT** | Propose the Microsoft fix |
| Different by design (user confirms, e.g. Microsoft-only geo) | **INTENTIONAL** | Record, no change |
| On Microsoft, not on Google | **MICROSOFT ONLY** | Report; never delete in this skill |
| No tool can read it | **NOT READABLE** | Manual check in the UI |
| Microsoft negative would block a Microsoft keyword that converts (5+ conversions in window) | **HOLD** | Do not copy; ask |

Judgement notes:
- Budgets should not match. Microsoft search volume is usually a fraction of Google's. Flag budget only when Microsoft spends under 80% of its daily budget with CPL at or below Google's (room to grow, raise in steps of 20% or less), or when Microsoft CPL is over 2× Google's with 5+ conversions (FIX before adding money).
- Under 50 clicks or 5 conversions on either side, mark performance LOW CONFIDENCE.
- Locations: a Microsoft channel showing only United States while Google targets more usually means the default was never changed.

## Confirmation gate

Preview every DRIFT fix in one table: area, object, Google value, Microsoft value now → proposed, tool, credits (5 per write). Possible fixes:
- Negatives: `duplicate_negative_keywords_list` with `dryRun: true` first, showing how many BROAD entries become PHRASE; or `add_keywords_to_negative_lists` with `channel: "MICROSOFT_ADS"`, match type PHRASE or EXACT only.
- Ads: `create_update_microsoft_ads_ad` with copy counted to 30 and 90 characters, every headline and description distinct, and no "!" in headlines (the platform rejects both).
- Extensions: the matching `create_microsoft_*_extension` tool (for example `create_microsoft_sitelink_extension`), then `list_extensions` for the new ID, then `add_extensions_to_native_campaign`. Native campaigns only.
- Locations: `set_search_channel_locations` with `channel: "MICROSOFT_ADS"`. Each list given replaces that side.
- Tracking: `set_search_channel_final_url_suffix` or `set_campaign_utms`. Saving UTMs on a launched Microsoft campaign triggers a live push.

Ask for approval of all, some (by row) or none. Location and budget changes get their own explicit yes. Some gaps have no tool: attaching a new negative list or a new ad to a **live** Microsoft campaign, and extensions on Precision campaigns. List those as manual steps in the Metadata UI.

## Verify and receipt

- Re-read each changed object: `get_negative_keywords_list_details`, `list_extensions`, `get_campaign_targeting_locations`, `get_campaign_utms`, `get_ad_details`. The suffix tool's `applied` field is the only read-back of the suffix.
- Receipt per fix: object, before → after, status (applied, submitted, or failed).
- Undo: `remove_keywords_from_negative_list`, `remove_extensions_from_native_campaign`, or re-run the location or suffix tool with the old values recorded in the receipt.

## Output

```
Account: <name> | Google: <campaign/ID> | Microsoft: <campaign/ID> | Window: <start> to <end>
Summary: N areas checked; D DRIFT, I INTENTIONAL, R NOT READABLE.

| Area | Item | Google | Microsoft | Verdict | Proposed fix |
Performance (window, USD): | Channel | Spend | Clicks | Conv | CPL |
Manual checks: <list>
```

## Rules

- Never call a tool with the wrong channel value to get "close enough" data; the two channels hold separate lists and libraries.
- Never delete or overwrite Microsoft-only items in this skill.
- Never add BROAD negatives to Microsoft.
- Never claim exclusions or a URL suffix match; both are NOT READABLE here.
- One approval covers only the previewed rows.
