---
name: linkedin-video-and-ctv-ads
description: Use this skill when the user wants to run video on LinkedIn through Metadata, either in-feed video ads or LinkedIn CTV (Connected TV) ads on streaming TV. It reviews current video performance, checks the file against the spec for each placement, uploads it, creates the video or CTV ad as a Draft after approval, and sets the campaign rules CTV needs. Trigger phrases include "LinkedIn video ad", "upload this video to LinkedIn", "connected TV on LinkedIn", "CTV ads", "streaming TV ads for B2B", "turn our video into an ad", "is our video spec right for CTV".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected for write steps.
---

# LinkedIn video and CTV ads

Takes a video file and turns it into a LinkedIn in-feed video ad, a LinkedIn CTV ad, or both, with the right spec and campaign settings. Built for brand and demand teams with video assets.

CTV is LinkedIn only in Metadata, and it carries hard rules: Brand Awareness campaigns only, AUTO_BID only, audiences in the United States and Canada only, and a strict file spec checked at upload. The common mistake is uploading the file once and reusing it for CTV. A video uploaded without the CTV usage type can't back a CTV ad.

## Inputs

- **Required:** a public video URL (video/*, MP4 recommended), the landing page URL (absolute, https://), and placement: in-feed, CTV or both.
- **Recommended:** the video's length and resolution, headline idea, CTA, target countries.
- **Optional:** existing video library id; a draft campaign to attach to.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: LinkedIn connected.
4. `get_credit_balance`: about 10 to 25 credits (uploads 5 each, ads 5 each, reads).

## Step 1: Review current video

5. `performance_metrics` with `endpoint` ads, `channels` ["LINKEDIN"], `adFormats` ["VIDEO"], last 90 complete days. Compare with `adFormats` ["IMAGE"]: ctr, cpm, cpl, leads.
6. Video view and completion rates are not reported by this MCP. Write MISSING and point the user to Campaign Manager for view-through data.

## Step 2: Spec check

| Placement | Spec | Result |
|---|---|---|
| In-feed | video/* file, landing URL absolute | PASS / FAIL |
| CTV | 6 to 60 seconds; 1920x1080 or 1280x720; 500 MB max | PASS / FAIL |
| CTV (recommended) | exactly 15, 30, 45 or 60 seconds | PASS / WARN |
| CTV campaign | Brand Awareness; AUTO_BID; audiences US/Canada only | PASS / FAIL |

Ask the user for length and resolution if unknown; the CTV upload rejects a bad file anyway, with the reason.

## Step 3: Upload

7. `search_library_creatives_by_name` with `contentTypes` VIDEO. Reuse an in-feed upload for in-feed only.
8. In-feed: `upload_video_creative` with `videos`.
9. CTV: `upload_video_creative` with `videos` and `usage_type` CTV. A separate upload, even for the same file.
10. Ids return as strings; pass integers. `fetch_creative_details` with `creative_id` to confirm.

## Step 4: Build the ads

11. In-feed: `create_update_video_ad` with an `ads_data` array, each item holding `channels` ["LinkedIn"], `adName` (50 max), `creativeID`, `linkedinHeadline` (200 max), `linkedinCTA` from the enum, `linkedinDisplayURL` (absolute), optional `linkedinText`. No description field on LinkedIn video.
12. CTV: `create_update_ctv_ad` with an `ads_data` array, each item holding `adName`, `creativeID` from the CTV upload, `linkedinDisplayURL`, `linkedinHeadline`, `linkedinCTA`, optional `linkedinText`.
13. Copy: the first three seconds of the video carry the message; the headline names the outcome. For CTV, assume sound on and no clicks: the goal is reach and recall.

## Step 5: CTV campaign rules (only if attaching)

14. Target audience or target group must be US and/or Canada only, or pre-launch validation fails. Check with `get_audience_details` (by `name`) or `retrieve_target_group_by_id` (by `target_group_id`).
15. A CTV campaign is created as `campaignType` "Brand Awareness" in `create_campaign`. The LinkedIn channel launches as BRAND_AWARENESS optimized for REACH, which can't be changed.
16. `update_linkedin_channel_settings` with `campaign_id` and `bid_strategy` AUTO_BID (Draft campaigns only).

## Decision rules

| Evidence | Verdict | Action |
|---|---|---|
| Video CPL at or below image CPL, 5+ leads | **SCALE VIDEO** | More cuts of the same video |
| Video CTR under half of image CTR, 1,000+ impressions | **RECUT** | New opening, captions, shorter cut |
| Goal is reach to a defined US/Canada audience, budget allows | **ADD CTV** | Build CTV alongside in-feed |
| Audience outside US/Canada | **NO CTV** | In-feed only |
| Spec fails | **FIX FILE** | Re-export to spec, then upload |
| Under 1,000 impressions | **LOW CONFIDENCE** | No verdict |

Rules of thumb, not Metadata guarantees. Judge CTV on reach and later engaged accounts, never on leads.

## Confirmation gate

1. Preview: each upload (URL, usage type), each ad (name, headline, text, CTA, URL, placement), any channel setting change (before → after), `completionStatus` DRAFT, credits.
2. Ask for approval; the user may approve only some items.
3. Run only the approved calls. A channel setting change on a campaign is its own approval.
4. If a call fails partway, report what was created and offer cleanup.

## Verify and receipt

- `get_ad_details` with each new ad ID: show adType (VIDEO or CTV), channel LINKEDIN, status DRAFT.
- For channel settings, `get_campaign_by_wizard_id` before → after, then `check_campaign_launch_readiness`; if `verified` is false, say the check could not run.
- Undo: `archive_ad` (own confirmation), or update with `id`.

## Output

```
Account: <name> | Window: <start> to <end> (90 days) | Currency: <cur>
Summary: Video <verdict> vs image. Built: <ads> (Draft). CTV: <eligible / not eligible: reason>.

| Format | Impr. | CTR | CPM | Leads | CPL |
| Spec check | Result | Detail |
| Object | Name | ID | Placement | Status |
```

## Rules

- CTV is LinkedIn only, Brand Awareness only, AUTO_BID only, US and Canada only.
- Never use an in-feed upload for a CTV ad.
- Never use a relative landing URL on video ads.
- Never claim video view metrics from this MCP.
- Never create or change settings without approval for the previewed items.
