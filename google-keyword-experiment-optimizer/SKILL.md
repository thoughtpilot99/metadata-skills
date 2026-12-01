---
name: google-keyword-experiment-optimizer
description: Use this skill when the user wants to tune the individual keywords running inside Google Ads search experiments in Metadata. It ranks every keyword by spend, conversions, cost per lead, MQLs, opportunities and Quality Score, pauses keywords that burn money, restarts paused keywords that earned their place, and removes keyword groups from Draft campaigns, each only after approval. Trigger phrases include "optimize our Google keywords", "pause bad keywords", "which keywords are wasting money", "restart the paused keyword", "keyword performance review", "clean up keywords in the draft".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the GOOGLE_ADS channel connected. Pausing and restarting need the destructive scope on the API key.
---

# Google keyword experiment optimizer

Works one level below the experiment: the single keyword. An experiment can look acceptable while two of its twenty keywords take half its money. This skill finds those keywords, pauses them, brings back paused keywords that deserve another run, and cleans keyword groups out of Drafts. The output is a keyword verdict table and a receipt per change.

## Inputs

- **Required:** none. Default: all Google keywords, last 30 complete days.
- **Recommended:** target CPL or cost per MQL. Without one, the waste line W is 2× the account's Google median CPL, or $150 with no leads.
- **Optional:** campaign or experiment filter, a 90-day window for low volume, "report only".

## Step 0: Preflight

1. `get_current_date`: windows end yesterday.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Google Ads must be connected; a disconnected channel shows false zeros. If not, offer `connect_channel` with `channel` google and `acknowledge_data_access` true (only once the user asks to connect).
4. `get_credit_balance` if changes are likely.

## Step 1: Keyword performance

5. `experiments_keywords_stats` with ISO `startDate` and `endDate`, `size` 10000, `sort` `spend,desc`. If `totalElements` exceeds the rows, fetch the next page. Keep keyword, experiment, ad group, match type, status, spend, clicks, CTR, CPC, conversions, leads, MQLs, cpMQL, totalOpps, totalTriggered, Quality Score.
6. Run it again for the prior 60 days (days 31 to 90 back). This is the history for paused keywords and for trend.
7. If the CRM is not connected (from preflight), say that opportunity columns are empty, not zero.

## Step 2: IDs and live status

8. `list_experiment_keywords` with `keywordOrExperimentName` set to each experiment name in scope, `size` 100, every page. Map each keyword to its `keywordExternalId`, `wizExperimentId`, `status` and `primaryStatus` with reasons.
9. A keyword that is ACTIVE but NOT_ELIGIBLE (for example CAMPAIGN_PAUSED) is not a keyword problem. Report it and leave it.
10. For Drafts, `search_campaigns_by_names` (check `exact_match`) and read the Google keyword groups from `payload`.

## Step 3: Classify

Give every keyword one verdict from the table below, using the current window, with the prior window only for RESTART.

## Decision rules

| Condition (current window) | Verdict | Action |
|---|---|---|
| Spend ≥ W, 0 conversions, 0 opps | **PAUSE** | `pause_experiment_keyword`, after approval |
| CPL over 3× target, 0 MQLs, spend ≥ W | **PAUSE** | Same |
| Paused, prior-window CPL at or under target with 5+ conversions | **RESTART** | `restart_experiment_keyword`, after approval |
| Quality Score 4 or lower with spend ≥ 1× target | **FIX** | Better ad relevance or landing page (`google-rsa-copy-lab`) |
| BROAD keyword whose search terms are mostly off-topic | **FIX** | Mine negatives (`google-search-term-ngram-miner`) |
| Any influenced or triggered opportunity | **PROTECT** | Never pause here |
| Spend < W and 0 conversions, or under 50 clicks | **WAIT** | Recheck in 7 days |
| CPL at or under target | **KEEP** | No change |
| Keyword group in a Draft the user wants gone | **REMOVE** | `remove_keywords_from_campaign`, after approval |

Notes:
- If pausing would leave an experiment with no active keyword, do not pause keyword by keyword. Flag the experiment and suggest pausing the whole experiment instead (`core-wasted-spend-killer`).
- Pausing a keyword does not block its queries; a close variant can still match through another keyword. If the waste is a query theme, use negatives.
- `remove_keywords_from_campaign` works only on **Draft** campaigns and removes whole keyword **groups** by name. It cannot delete one keyword from a live campaign; pause is the live path.

## Confirmation gate

One preview per action type:
1. **Pause:** keyword, experiment name, `wizExperimentId`, `keywordExternalId`, match type, spend, conversions, CPL, and daily spend it was taking. Total: "Pausing these N keywords stops about $X per day."
2. **Restart:** keyword, experiment, prior-window CPL and conversions, why now. A restart spends money again.
3. **Remove from Draft:** campaign name and ID, keyword group names, and the keywords inside them. Confirm the campaign status is Draft.

The user may approve some rows by keyword. Approval covers only those rows, in this run.

## Verify and receipt

- Pause and restart are asynchronous. Re-read with `list_experiment_keywords` and report each as PAUSED, ACTIVE, or "pending sync".
- For removals, read `removal_results` in the response: a partial failure still returns normally. Then `get_campaign_by_wizard_id` to confirm the groups are gone.
- Receipt per keyword: status before and after, spend stopped or resumed.
- Undo: `restart_experiment_keyword` reverses a pause; `pause_experiment_keyword` reverses a restart. A removed Draft keyword group is re-added with `add_and_edit_campaign_elements` (Precision) under `google.keywords.groups`, or with `add_and_edit_native_campaign_elements` (Native) as a container with its `keywords` and `ad_offers`, each with its own approval.

## Output

```
Account: <name> | Window: <start> to <end> (30 complete days) | Waste line: $<W> USD (<how set>)
Summary: <k> keywords, $<s> spend; <p> PAUSE ($<x>/day), <r> RESTART, <f> FIX, <w> WAIT, <pr> PROTECT.

| Keyword | Match | Experiment | Spend | Clicks | Conv | CPL | MQLs | Opps | QS | Verdict |
```

Then the gate, and after approval the receipt.

## Rules

- Never pause a keyword with an influenced or triggered opportunity.
- Never pause on under 50 clicks unless spend is past W with zero conversions.
- Never call a removal on a launched campaign; the platform rejects it.
- Never pause the last active keyword of an experiment keyword by keyword.
- `performance_metrics` cannot filter by GOOGLE_ADS; use the keyword tools above.
- State the window and currency on every figure.
