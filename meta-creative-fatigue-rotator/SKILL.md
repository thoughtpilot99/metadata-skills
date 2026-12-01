---
name: meta-creative-fatigue-rotator
description: Use this skill when the user wants to find tired Facebook or Instagram ads and replace them with fresh variants. It estimates frequency, measures CTR decay against each ad's first week, makes on-brand refresh variants, adds them to the campaign and removes the fatigued ads, each step behind approval. Trigger phrases include "refresh my Meta creative", "Facebook ads are fatigued", "CTR is dropping on Instagram", "rotate creatives", "swap tired ads", "ad fatigue on Facebook", "creative refresh".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected. Swapping ads needs the destructive scope on the API key.
---

# Meta creative fatigue rotator

Finds Facebook and Instagram ads that the audience has seen too often, proves the fatigue with numbers, makes replacement variants that keep what worked, and swaps them into the campaign. The output is a fatigue table, approved new ads, and a receipt of what was added and removed.

The trap here is replacing a winner because its CTR dipped for one week, or removing the old ad before the new one is attached and leaving a channel with nothing to serve. This skill adds first and removes second.

## Inputs

- **Required:** none. Default scope: every active Meta experiment.
- **Recommended:** the company domain (for brand-consistent variants) and target CPL.
- **Optional:** a campaign name, "diagnose only", number of variants per tired ad (default 2).

## Step 0: Preflight

1. `get_current_date`: last 7 complete days is the "now" window.
2. `get_account_details`: name the account.
3. `get_integrations_status`: stop if Facebook and Instagram are both disconnected.
4. `get_credit_balance`: each variant costs about 10 (edit) or 25 (new concept), plus 5 to upload and 5 to create the ad.

## Step 1: Measure fatigue

5. `experiment_performance_stats` with `channels: ["FACEBOOK", "INSTAGRAM"]`, `launchedExperimentStatuses: ["Active"]`, the last 7 days, paging to `totalElements`. Keep impressions, clicks, CTR, leads, CPL, `audienceSize`, `adName`, `startDate`.
6. For each ad, a second call for its first 7 days after `startDate` (filter `adName`), to get baseline CTR.
7. Estimated 7-day frequency = impressions (last 7 days) ÷ `audienceSize`. The MCP does not report true frequency, so label this estimate.
8. CTR decay = (first-week CTR minus last-7-day CTR) ÷ first-week CTR.
9. `performance_metrics` with `endpoint: "ads"`, `channels: ["FACEBOOK"]`, `adName` set, for `previewUrl`, `adFormat`, and `totalOpps` to protect pipeline ads.

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| Est. frequency over 3 in 7 days and CTR down 20%+ | **REFRESH** | Make variants, swap after approval |
| One of the two signals only | **WATCH** | Recheck in 7 days |
| Under 1,000 impressions in either window | **LOW DATA** | No action |
| Ad has influenced or triggered opps | **PROTECT** | Add variants beside it; never remove it here |
| CPL at or under target even with decay | **HOLD** | Add a variant, keep the original |

Rule of thumb from Meta practice: frequency 3 to 4 per 7 days with CTR down 20%+ from the first week means fatigue.

## Step 2: Make refresh variants

10. `get_ad_details` for each REFRESH ad: copy, CTA, display URLs, creative image.
11. For a light refresh (same concept, new look), `edit_brand_creative` on the ad's image URL with one change per variant: new headline hook, new color treatment, or new hero visual. Keep the claim that worked.
12. For a new concept, `generate_brand_creative` with platform `facebook` (1:1) or `instagram` (4:5), headline under 25 characters.
13. Show every variant URL next to the original and ask which to keep.
14. `upload_image_creative` for the approved ones (with `names`).
15. `create_update_image_ad` with `channels` matching the original ("Facebook", "Instagram"), the same `metaCTA` and display URLs, new copy within limits (instagramText 125, instagramHeadline 40, facebookHeadline 250). Name them "<original> v2".

## Step 3: Swap in the campaign

16. Resolve the campaign: `search_campaigns_by_names` (check `exact_match`), then `get_campaign_by_wizard_id` to list current ads per channel.
17. Add: `add_and_edit_campaign_elements` with `facebook.ads.list` and/or `instagram.ads.list` set to the new ad IDs. Send only `ads`: offers there are a full replacement and must not be touched. In a 1x1x1 campaign each new ad creates new experiments, one per audience × offer.
18. Re-read with `get_campaign_by_wizard_id`. Only if the new ads are attached:
19. Remove: `remove_ad_from_campaign` with `channel_ads` keyed FACEBOOK and INSTAGRAM, listing the exact fatigued ad names. Check every entry in `removal_results`.

## Confirmation gate

Three separate approvals:
1. **Variants:** list of tired ads, variant count, credits.
2. **Add:** campaign ID and name, channel, new ad IDs and names, experiments that will be created, budget note (the channel budget is now shared across more experiments).
3. **Remove:** campaign ID, channel, exact ad names leaving, their last-7-day spend and CTR.

The user may approve some rows only. Approval covers only the previewed IDs. Never remove a PROTECT or HOLD ad in this skill.

## Verify and receipt

- `get_campaign_by_wizard_id` after each write: before → after ad list per channel.
- For live campaigns the channel sync is asynchronous; report "added, pending sync" until the ads show.
- Undo: re-add a removed ad with `add_and_edit_campaign_elements` (the ad stays in the library); new ads can be archived with `archive_ad`.
- Report partial failures from `removal_results` or `errors[]` plainly.

## Output

```
Account: <name> | Window: last 7 days <start> to <end> vs each ad's first week | Currency: <cur>
Summary: <n> ads reviewed; R REFRESH, W WATCH, P PROTECT, L LOW DATA.

| Ad | Channel | Est. freq (7d) | CTR first wk | CTR last 7d | Decay | CPL | Verdict |
| Variant | Based on | Change | Preview URL | Approved |
```

Then the receipt: added ads, removed ads, campaign state.

## Rules

- Always add replacements and confirm them before removing anything.
- Never leave a Meta channel with zero ads.
- Never touch the offers array when adding ads.
- Label frequency as estimated; the MCP has no true frequency metric.
- Never act on LOW DATA rows.
- Generated images are not ads until `create_update_image_ad` returns IDs.
