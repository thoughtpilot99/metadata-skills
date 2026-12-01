---
name: google-rsa-copy-lab
description: Use this skill when the user wants Google responsive search ad copy written, fixed or expanded in Metadata. It reviews the existing ads, writes 15 headlines of 30 characters or fewer and 4 descriptions of 90 or fewer with every character counted, covers keyword, benefit, proof and call to action angles, handles pinning and keyword insertion honestly, and creates or updates the ad only after approval. Trigger phrases include "write Google ad copy", "new RSA headlines", "fix our search ads", "15 headlines for this keyword", "refresh Google ads", "responsive search ad for our demo page".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Creating library ads works without a channel connection; changing live campaigns needs the GOOGLE_ADS channel connected.
---

# Google RSA copy lab

Writes responsive search ads (RSAs) that pass Google's limits on the first call and give Google enough distinct assets to test. The output is a copy sheet with a character count on every line, the angle each line covers, and after approval the ad ID in Metadata.

## Inputs

- **Required:** the keyword theme or ad group the ad serves, and the landing page it sends to.
- **Recommended:** the existing campaign or ad to improve, proof points (customer count, rating, award), the main offer (demo, trial, guide).
- **Optional:** brand voice notes, words to avoid, a line that must always show (legal), whether to update in place or add a new ad (default: new ad).

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: note Google Ads status. Library ads can be created without it.
4. `get_credit_balance`: 5 credits per ad created or updated.
5. `get_brand_kit` for voice and claims the brand allows.

## Step 1: Diagnose the current ads

6. `search_campaigns_by_names` for the campaign (check `exact_match`). Read the Google ad IDs from `payload`.
7. `get_ad_details` with the IDs (comma-separated). Count headlines and descriptions; note repeated phrasing.
8. `experiment_performance_stats` with `channels` ["GOOGLE_ADS"], `campaignName`, last 30 complete days, to see clicks, CTR, CPL per experiment and ad. Mark under 1,000 impressions LOW CONFIDENCE.
9. `experiments_keywords_stats` with the same window as ISO `startDate` and `endDate` (both required) and the campaign name in `keywordOrExperimentName` to learn which keywords actually drive spend. Those words go into headlines.

## Step 2: Write the copy

Write 15 headlines, each **30 characters or fewer**, across these angles:
- Keyword (4): the top keyword or a close variant, so the ad reads as relevant.
- Benefit (3): the outcome, not the feature.
- Proof (2): a number, rating or customer type the brand can stand behind.
- Offer and call to action (3): "Book a 20-Min Demo", "Get the 2026 Benchmark".
- Differentiator (2): what makes it different, without naming competitors.
- Brand (1): the brand name alone or with a short claim.

Write 4 descriptions, each **90 characters or fewer**, aiming for 70 to 85: one benefit plus proof, one feature plus call to action, one objection handler, one offer detail.

Count every character, including spaces and punctuation, and show the count in a column. LLMs undercount by 5 to 15 characters, so count, do not judge by eye. Use straight quotes and no ellipsis characters. Rewrite any line over its limit before going further. No two headlines may say the same thing in different words: Google needs distinct assets to mix.

**Pinning.** `create_update_google_ads_ad` has no pinning field, so the MCP cannot pin. Pinning also lowers the number of combinations Google can test. If a line must always show, say it must be pinned in the Google Ads UI, and pin 2 or 3 alternatives to that position rather than one.

**Keyword insertion.** Google's `{KeyWord:Default text}` syntax is not mentioned in the tool's description. The default text must fit 30 characters on its own. Test with one headline and read the result back with `get_ad_details`; if the braces were stripped or changed, use static keyword headlines instead and say so.

## Decision rules

| Finding | Verdict | Action |
|---|---|---|
| Ad has 3 to 7 headlines or 2 descriptions | **EXPAND** | Write to 15 and 4 |
| 8 to 14 headlines, CTR under the campaign average | **REWRITE** | Replace the weakest angles |
| No headline contains a top-spend keyword | **RELEVANCE FIX** | Add 3 to 4 keyword headlines |
| Line over its character limit | **REJECT** | Shorten before calling |
| Under 1,000 impressions on the current ad | **WAIT** | Add a second ad instead of replacing |
| CTR at or above campaign average, CPL at or under target | **KEEP** | Leave it; add a challenger only |

## Confirmation gate

Preview the copy sheet: ad name (50 characters or fewer), each headline with its angle and count, each description with its count, and the action:
- **New ad:** `create_update_google_ads_ad` without `id`. It lands in the library and serves nowhere yet. Credits: 5.
- **Update in place:** `create_update_google_ads_ad` with `id`. If that ad is live, Google treats the edit as new copy and its learning restarts. Show the current text next to the new text.
- **Add to a campaign:** a separate approval. Precision campaigns: `add_and_edit_campaign_elements` with `google.ads.list` (appends; on a live campaign this adds new experiments and spend). Native campaigns: on a Draft, `add_and_edit_native_campaign_elements` with a new container (`ad_offers` pair plus its `keywords`), then re-attach extensions, because container edits clear them; once experiments launch, container edits are refused, so add the ad in the Metadata UI and say so.

Wait for approval. One approval covers only the previewed action.

## Verify and receipt

- `get_ad_details` with the new or updated ID: compare every headline and description to the approved sheet, character for character. Report any truncation or rewrite the server made.
- If added to a campaign, `get_campaign_by_wizard_id` to confirm the ad is attached.
- Undo: update the ad back to the old text from the receipt with `create_update_google_ads_ad` and its `id`, or `archive_ad` for a new library ad that is attached nowhere (its own approval).

## Output

```
Account: <name> | Campaign: <name> | Theme: <keyword theme> | Window: <start> to <end>
Summary: <verdict for the current ad>; new ad <name>: 15 headlines, 4 descriptions, all within limits.

| # | Headline | Angle | Chars |
| # | Description | Angle | Chars |
```

Then the gate, and after approval the receipt with the ad ID.

## Rules

- Never call the ad tool with a line you have not counted.
- Never write copy that names a competitor or uses a competitor's trademark.
- Never claim a number the user or brand kit has not given you.
- Never say a line is pinned; the MCP cannot pin.
- Never replace a live ad that has under 1,000 impressions; add a challenger.
