---
name: microsoft-text-ads-lab
description: Use this skill when the user wants new or better Microsoft Ads (Bing) text ad copy in Metadata. It reads how current Microsoft ads perform, writes responsive search ad headlines and descriptions counted to Microsoft's hard limits, checks every line for length, duplicates and banned characters, and builds or updates the ad only after approval. Trigger phrases include "write Bing ads", "Microsoft text ads", "new RSA for Bing", "refresh our Microsoft ad copy", "Bing headlines", "convert our Google ad for Microsoft", "Microsoft Ads ad copy".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Microsoft Ads channel connected for performance data.
---

# Microsoft text ads lab

Writes Microsoft Ads text ads (responsive search ads) that pass the platform's validation the first time, and builds them in Metadata. Most failed Bing ad builds are a description at 91 characters, a repeated headline or a "!" in a headline. This skill counts every line, tests the copy against current performance, and builds the ad behind an approval. The output is a validated copy sheet, the created ad ID, and a plan for where to attach it.

## Inputs

- **Required:** the product and the offer the ad sends people to (for example "book a demo").
- **Recommended:**
  - the keyword themes the ad will serve
  - 3 proof points (numbers, customers, certifications)
  - the ICP (role and company type)
- **Optional:**
  - an existing ad name or ID to improve
  - a Google ad to adapt
  - tone notes and words to avoid

## Step 0: Preflight

1. `get_current_date`: date the window.
2. `get_account_details`: name the account.
3. `get_integrations_status`: check MICROSOFT_ADS. Copy can be written without a connection; performance reads need it.
4. `get_credit_balance`: 5 credits per ad created or updated.

## Step 1: Read what runs today

5. `search_ads_by_names` with the campaign or ad name. Keep rows whose `channelType` is MICROSOFT_ADS and whose `adType` is TEXT.
6. `get_ad_details` with those IDs: current headlines, descriptions, landing URL.
7. `performance_metrics` with `endpoint: "ads"`, `channels: ["MICROSOFT_ADS"]`, the last 30 complete days, `sort: "spent,desc"`: impressions, clicks, CTR, conversions, CPL per ad.
8. `experiments_keywords_stats` for the same window (ISO `startDate` and `endDate`, both required), with the experiment name in `keywordOrExperimentName`: the top keywords by spend. Headlines should echo them.
9. To adapt a Google ad, `get_ad_details` on the Google ad ID. The text is a source only; the Microsoft ad is a separate object.

## Step 2: Write the copy

10. Write 15 headlines in four groups:
    - 4 keyword echoes, one per top theme
    - 4 value or outcome lines with a number where true
    - 4 proof lines (customers, ratings, certifications)
    - 3 call-to-action lines matched to the offer
11. Write 4 descriptions: one outcome, one proof, one objection handler, one CTA. Aim for 70 to 85 characters each.
12. Optional dynamic keyword insertion: `{KeyWord:Fallback Text}`. The 30-character limit applies to the fallback.
13. Validate every line before any call, in a table:
    - headline length 30 or fewer; description length 90 or fewer; ad name 50 or fewer
    - no "!" in any headline
    - no two headlines identical; no two descriptions identical; no near-copies
    - 3 to 15 headlines, 2 to 4 descriptions
    - no competitor trademarks, no claims the user hasn't confirmed

## Decision rules

For existing Microsoft ads in the 30-day window:

| Condition | Verdict | Action |
|---|---|---|
| Under 1,000 impressions or under 50 clicks | **WAIT** | Too little data; no copy verdict |
| CTR 20%+ below the campaign's median, 1,000+ impressions | **REFRESH** | New ad version beside it |
| Spend ≥ 2× target CPL with 0 conversions | **REPLACE** | New ad; flag the landing page too |
| CPL at or under target, 5+ conversions | **KEEP** | Mine its best lines for the new ad |
| Fewer than 8 headlines or only 2 descriptions | **EXPAND** | Update to 15 and 4 |

Judgement notes:
- Compare ads only inside the same campaign and keyword theme.
- Prefer a **new ad** over editing a winning one; an edit resets what the platform learned about that ad.
- The tool has no pinning field. If the user needs a pinned headline, say it is set in the Microsoft Advertising UI.

## Confirmation gate

Show one preview:
- the ad name and the target (new ad, or update of ad ID with the current lines shown beside the new ones)
- every headline and description with its character count, and the validation table all passing
- credits: 5

Ask for approval: approve, edit specific lines, or cancel. Then call `create_update_microsoft_ads_ad` with `name`, `headlines` and `descriptions`, plus `id` only for an update. If the server rejects a line, fix that line and show it again; never resubmit unchanged.

Attaching is a separate decision with its own approval:
- Draft Channel First campaign: `add_and_edit_native_campaign_elements` with a `microsoft.containers` entry holding the `ad_offers` pair (the ad ID and a Landing Page or MICROSOFT_ADS-locked offer ID).
- Launched campaign or Precision structure: no tool attaches the ad; give the steps for the Metadata UI.

## Verify and receipt

- `get_ad_details` with the returned ID: confirm every line matches the preview and nothing was truncated.
- Receipt: ad ID, name, headline count, description count, created or updated, attached or pending manual attach.
- Undo: an update can be reverted by calling `create_update_microsoft_ads_ad` with the same `id` and the old lines saved in the receipt. A new unused ad can be archived with `archive_ad`.

## Output

```
Account: <name> | Microsoft Ads | Window: <start> to <end> | Currency: <cur>
Summary: N current ads reviewed (K KEEP, R REFRESH, X REPLACE, W WAIT); new ad "<name>" ready.

Current ads
| Ad ID | Name | Impr | CTR | Conv | CPL | Verdict |
Copy sheet
| # | Type | Text | Chars | Group |
Validation: lengths OK / unique OK / no "!" OK
```

## Rules

- Use `create_update_microsoft_ads_ad` only for Microsoft; Google text ads are separate.
- Never submit copy that fails the validation table.
- Never claim results, ratings or customers the user did not confirm.
- Never edit a KEEP ad without saying the trade-off.
- Approval covers only the previewed ad.
