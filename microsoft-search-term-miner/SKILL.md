---
name: microsoft-search-term-miner
description: Use this skill when the user wants to clean up the search queries their Microsoft Ads (Bing) campaigns pay for in Metadata. It pulls the Microsoft search terms report, mines 1-, 2- and 3-word n-grams for spend with no conversions, protects brand and core terms, and adds the approved negatives to Microsoft negative keyword lists only after approval. It also surfaces converting queries worth adding as keywords. Trigger phrases include "Bing search terms", "add negatives on Microsoft", "mine Bing queries", "what junk is Bing matching", "Microsoft negative keywords", "clean up Bing search terms", "n-gram analysis for Bing".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Microsoft Ads channel connected for data and for write steps.
---

# Microsoft search term miner

Finds the words in Bing search queries that cost money and never convert, and turns them into negative keywords on Microsoft Ads lists. Single queries are usually too small to judge, so the skill works on n-grams: a word like "free" or "jobs" spread over 40 queries adds up. The output is a ranked negative list with the queries behind each n-gram, a gated write, and a receipt.

## Inputs

- **Required:** none. Defaults: all Microsoft campaigns, last 30 complete days.
- **Recommended:**
  - target CPA or CPL (without one, the line is 2× the median Microsoft CPA in the window, or $150 if there are no conversions)
  - brand terms and core product terms to protect
- **Optional:** a campaign or experiment name filter, a 60- or 90-day window for low volume, the destination list name.

## Step 0: Preflight

1. `get_current_date`: build the window as ISO timestamps, ending yesterday at 23:59:59.999Z.
2. `get_account_details`: name the account.
3. `get_integrations_status`: MICROSOFT_ADS must be connected. If not, stop; it is connected in the Metadata platform UI.
4. `get_credit_balance`: each write is 5 credits.

## Step 1: Pull the Microsoft search terms

5. `list_search_terms` with `channel: "MICROSOFT_ADS"`, `startDate`, `endDate`, `sort: "spent,desc"`, `size: 100`. Page through every page in `totalPages`. Always pass the channel: the default is GOOGLE_ADS, and the two reports are separate.
6. Optional filter: `experiment` (substring) for one campaign's experiments.
7. Keep: searchTerm, keyword, matchType, experiment, addedExcluded, impressions, clicks, spent, conversions.

## Step 2: Mine n-grams

8. Lowercase each term and split it into 1-, 2- and 3-word n-grams. Sum spend, clicks and conversions per n-gram across all its queries.
9. Drop stop words as 1-grams ("for", "the", "in"). Drop any n-gram that appears inside a protected brand or core term.
10. Read what already exists: `list_negative_keywords_list` with `channel: "MICROSOFT_ADS"`, then `get_negative_keywords_list_details` with `text` set to each candidate. Skip anything already excluded.
11. Find which lists each campaign uses with `get_campaign_by_wizard_id` (after `search_campaigns_by_names`). A list already attached to the campaign is the best destination: adding keywords to it needs no attach step.

## Decision rules

Line L = 2× target CPA (or the fallback above).

| Condition (in window) | Verdict | Action |
|---|---|---|
| N-gram spend ≥ L, 0 conversions, not brand or core | **NEGATE** | Add as PHRASE negative, after approval |
| Single query spend ≥ L, 0 conversions, n-gram also used by converting queries | **NEGATE EXACT** | Add that query as EXACT |
| Spend between 0.5 L and L, 0 conversions | **WATCH** | Recheck in 14 days |
| Under 50 clicks and spend under L | **LOW CONFIDENCE** | No action |
| Contains brand or core product term | **PROTECT** | Never negate |
| Query with 2+ conversions and CPA at or below target, not yet a keyword | **PROMOTE** | Suggest as a keyword (report only) |

Judgement notes:
- Microsoft has **no BROAD negative keywords**. Use PHRASE for n-grams and EXACT for single queries.
- Common B2B junk patterns: jobs, salary, careers, free, template, course, definition, login, reddit. Still check each against the numbers; "free trial" can be a buyer.
- If most waste comes through one BROAD keyword, the fix may be that keyword's match type, not 30 negatives. Say so.

## Confirmation gate

Before writing, show one preview:
- per NEGATE row: n-gram, match type, spend, clicks, conversions, number of queries, and the top 5 matched queries
- destination list name and ID, on channel MICROSOFT_ADS, and which campaigns have it attached
- estimated spend blocked per month (window spend scaled to 30 days)
- credits: 5 per call

Ask for approval of all, some (by row), or none. Then:
1. `add_keywords_to_negative_lists` with `negativeListIds`, `channel: "MICROSOFT_ADS"` and `keywords` as `{text, match_type}` objects (PHRASE or EXACT) in one call.
2. If no Microsoft list fits, `create_negative_keywords_list` with `channel: "MICROSOFT_ADS"` (cap of 20 lists). A new list must then be attached:
   - Draft native campaign: `add_and_edit_native_campaign_elements` with `microsoft.negative_keyword_lists`.
   - Draft Precision campaign: `add_and_edit_campaign_elements` has no `microsoft` block, so attach in the Metadata UI.
   - Live campaign: no MCP tool attaches a list to a live Microsoft campaign (`add_negative_keyword_lists_to_live_campaigns` is Google only). Give the manual steps for the Metadata UI.
3. Mirroring to Google is a separate gated action, with `channel: "GOOGLE_ADS"`.

## Verify and receipt

- `get_negative_keywords_list_details` with `channel: "MICROSOFT_ADS"` and `text` per added keyword; confirm text and match type.
- Receipt: list ID and name, keywords added, match type, campaigns covered, and whether a manual attach step is still pending.
- Undo: `remove_keywords_from_negative_list` with the list ID, the exact text and `channel: "MICROSOFT_ADS"`.

## Output

```
Account: <name> | Microsoft Ads | Window: <start> to <end> | Line L: $<L> (<how set>) | Currency: <cur>
Summary: Q queries, $S spend; N NEGATE ($X), W WATCH, P PROTECT, R PROMOTE.

NEGATE
| N-gram | Match | Spend | Clicks | Conv | Queries | Top matched queries |
PROMOTE (report only)
| Query | Conv | CPA | Current keyword |
```

## Rules

- Always pass `channel: "MICROSOFT_ADS"`; never use Google data for Bing decisions.
- Never add BROAD negatives to Microsoft.
- Never negate brand or core product terms, and always show the matched queries first.
- Never act on LOW CONFIDENCE rows unless spend is past L with 0 conversions.
- Approval covers only the listed rows in this run.
