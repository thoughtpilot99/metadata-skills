---
name: google-search-term-ngram-miner
description: Use this skill when the user wants to find the words in Google Ads search queries that waste money. It pulls the full search terms report, breaks every query into 1, 2 and 3 word n-grams, totals spend, clicks and conversions per n-gram, flags the ones that cost more than twice the target CPA with zero conversions, protects brand and core product terms, and adds the approved negatives to shared negative lists. Trigger phrases include "mine our search terms", "n-gram analysis", "find negative keywords", "which search words waste money", "clean up Google search terms", "search query report review".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the GOOGLE_ADS channel connected. Adding negatives writes to Google Ads.
---

# Google search term n-gram miner

Single queries rarely look expensive on their own. Waste hides in a word that repeats across hundreds of queries ("free", "jobs", "template", "definition"). This skill totals spend by n-gram across the whole search terms report, separates real waste from words you need, and adds the approved negatives to shared lists. The output is a ranked negative candidate table with the queries behind each one, and a receipt.

## Inputs

- **Required:** none. Default window: last 30 complete days, Google Ads.
- **Recommended:** target CPA or cost per lead. Without one, the waste line is 2× the account's Google median CPL over the window, or $150 if there are no conversions.
- **Optional:** campaign or experiment filter, brand and core product terms to protect (default: account name, domain stem and every positive keyword's head term), target negative list name, "report only".

## Step 0: Preflight

1. `get_current_date`: window ends yesterday, in ISO format (for example `2026-11-01T00:00:00.000Z` to `2026-11-30T23:59:59.999Z`).
2. `get_account_details`: name the account.
3. `get_integrations_status`: stop if Google Ads is not connected and offer to connect it with `connect_channel` (`channel` google, `acknowledge_data_access` true once the user asks; its own approval).
4. `get_credit_balance` (reads cost 1 each, the write costs 5).

## Step 1: Pull every search term

5. `list_search_terms` with `channel` GOOGLE_ADS, the window, `sort` `spent,desc`, `size` 100. Read `totalPages` and fetch every page. Keep searchTerm, matchType, keyword, experiment, addedExcluded, impressions, clicks, spent, conversions.
6. Drop rows already marked Excluded in `addedExcluded`.
7. If the report has fewer than 200 rows, say the data is thin and extend the window to 90 days.

## Step 2: Build the n-gram table

8. Lowercase each query, strip punctuation, split on spaces. For every query emit its 1-grams, 2-grams and 3-grams (count each n-gram once per query).
9. Sum per n-gram: queries, impressions, clicks, spend, conversions. Compute CPA where conversions exist.
10. Ignore stop words alone as 1-grams ("for", "the", "to", "in").

## Step 3: Protect before you cut

11. `list_keywords` with `name` set to the head terms of the active keywords, and `experiments_keywords_stats` for the window (`size` 10000) to get every positive keyword in play.
12. Build a protect list: brand terms, competitor names you deliberately bid on, and every word that appears in a positive keyword.
13. Any candidate that matches a protect word is **PROTECT**, whatever its spend. Show it separately so the user sees why it was kept.

## Step 4: Check existing negatives

14. `list_negative_keywords_list`, then `get_negative_keywords_list_details` per list with `text` set to each candidate. Drop candidates already covered.

## Decision rules

W = waste line (2× target CPA, or the fallback).

| Condition (window) | Verdict | Action |
|---|---|---|
| Spend ≥ W, 0 conversions, no protect word | **NEGATE** | Add as PHRASE negative, after approval |
| Spend ≥ W, 0 conversions, single word that is never relevant (jobs, free, salary) | **NEGATE BROAD** | BROAD negative, after approval |
| One query only and spend ≥ W | **NEGATE EXACT** | EXACT negative for that query |
| Spend between 1× and 2× target CPA, 0 conversions | **WATCH** | Recheck in 14 days |
| CPA over 3× target with conversions | **REVIEW** | Ask the user; may convert to pipeline |
| Contains a protect word | **PROTECT** | Never negate here |
| Under 50 clicks in total | **LOW CONFIDENCE** | No action unless spend ≥ W |

Notes:
- Prefer the shortest n-gram that captures the waste without touching any converting query. If a 1-gram also appears in a converting query, use the 2-gram or 3-gram instead.
- Show the matched queries for every candidate (top 5 by spend). The user must see what will be blocked.

## Confirmation gate

Preview one table: n-gram, verdict, match type, spend, clicks, conversions, query count, top queries, the list it goes to (name and ID). Add a total: "These N negatives would have blocked $X over the window." Credits: 5 per write call.

Ask for all, some (by row) or none. Then:
1. If no fitting list exists, a new list is its own approval: `create_negative_keywords_list` with `name`, `keywords`, `match_type`. Check the 20-list cap first; never delete a list to make room.
2. `add_keywords_to_negative_lists` with `negativeListIds` and `keywords` as objects `{text, match_type}` so one call carries mixed match types. Default match type is PHRASE.
3. If the list is not yet attached to the live campaigns that produced the waste, attaching it is a separate approval: `add_negative_keyword_lists_to_live_campaigns` with `campaignIds`, `listIds`, `mode` "add" (never "replace" unless the user asks).

## Verify and receipt

- `get_negative_keywords_list_details` with `text` per added negative: confirm text and match type.
- Attachment is asynchronous: `action: "submitted"` means accepted, not applied. Say it lands on Google shortly; re-check with `search_campaigns_by_names` later.
- Receipt per negative: text, match type, list, spend it would have blocked.
- Undo: `remove_keywords_from_negative_list` with `listId` and the exact text (case-sensitive), after its own approval.

## Output

```
Account: <name> | Window: <start> to <end> | Waste line: $<W> USD (<how set>)
Summary: <q> queries, $<s> spend; <n> NEGATE ($<x>), <w> WATCH, <p> PROTECT.

| N-gram | n | Verdict | Match | Spend | Clicks | Conv | Queries | Top queries |
```

## Rules

- Never add a negative that matches a brand, core product or positive keyword word.
- Never negate a term with conversions without the user's explicit say.
- Never add negatives without showing the matched queries first.
- Never use `mode` "replace" on live campaigns unless the user asked for it.
- Google and Microsoft lists are separate; never substitute one for the other.
- State the window and currency on every figure.
