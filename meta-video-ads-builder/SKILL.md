---
name: meta-video-ads-builder
description: Use this skill when the user wants Facebook or Instagram video ads built in Metadata from video files they have. It uploads the videos, waits for Meta's own upload to report READY, builds the video ads with the right copy limits and absolute URLs, attaches them to a Draft campaign and checks that each ad carries a usable Meta video id. Trigger phrases include "make a Facebook video ad", "upload a video for Instagram", "Reels ad", "video ad on Meta", "turn this mp4 into an ad", "Instagram video campaign", "add video ads to my Meta campaign".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected, because Meta must ingest the video before the ad can be built.
---

# Meta video ads builder

Takes video files and turns them into working Facebook and Instagram video ads in Metadata. The output is uploaded library videos, video ads, optionally a Draft campaign with them attached, and a readiness result that proves each ad holds a Meta video id.

The trap specific to Meta video: a library upload succeeding does not mean Meta has the video. Meta ingests it asynchronously. An ad built before Meta reports READY is refused, and an ad saved without a Meta video id cannot launch even after the upload finishes. This skill waits for READY, and rebuilds rather than hopes.

## Inputs

- **Required:** public video URL(s) (MP4 recommended, `video/*` content type) and an absolute landing URL (`https://...`).
- **Recommended:** primary text, headline and CTA; which channels (default Facebook and Instagram).
- **Optional:** an existing video library ID (skips upload), an existing Draft campaign to attach to, Reddit as an extra channel.

Rules of thumb for B2B video on Meta: vertical 9:16 for Stories and Reels, 4:5 or 1:1 for feed; the first 3 seconds carry the hook; burned-in captions, since most feed video plays muted; 15 seconds or less for Stories.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: stop if Facebook (and Instagram, if requested) is not connected. Meta cannot ingest the video without it. Offer `connect_channel` with channel `meta` only if the user asks.
4. `get_credit_balance`: about 5 per upload and 5 per ad, 5 for a campaign edit or 10 for a new campaign.

## Step 1: Get the video into the library

5. Reuse first: `search_library_creatives_by_name` with `contentTypes: "VIDEO"` and the file name.
6. Otherwise `upload_video_creative` with `videos: [url, ...]`. Each result has `success` and an `id` returned as a string; convert it to an integer for the ad. A GIF or image is rejected; those go through `upload_image_creative`. Do not set `usage_type` (CTV is LinkedIn only).

## Step 2: Wait for Meta readiness

7. `fetch_creative_details` with `creative_id` for each video: read per-channel status, dimensions and size.

## Decision rules

| Status or finding | Verdict | Action |
|---|---|---|
| Facebook and Instagram both READY | **BUILD** | Go to Step 3 |
| Any requested Meta channel UPLOADING | **WAIT** | Tell the user, check again later; do not loop calls |
| Upload failed or channel errored | **REUPLOAD** | New `upload_video_creative`, then recheck |
| Width less than height but only feed placements planned | **FIT** | Suggest Stories/Reels placements or a 4:5 cut |
| Readiness check says a Meta video creative lacks a video id | **REBUILD** | Update the ad, refresh it in the campaign, recheck |
| `biddingOptimizationGoal` is a VIDEO_THRUPLAY or VIDEO_2SEC goal and any image ad shares the channel | **BLOCK** | Remove image ads or use a lead goal |

`create_update_video_ad` refuses the whole batch unless every requested Meta channel is READY, so never send a mixed batch.

## Step 3: Build the ads

8. `create_update_video_ad` with `ads_data` items:
   - `adName` (50 characters, letters, digits and `_ . ? , : ' / + - = & ; % $ # [ ] | ( )` only), `creativeID` (integer video library ID), `channels: ["Facebook", "Instagram"]`.
   - `facebookDisplayURL` and `instagramDisplayURL`: must start with `https://` for video (a bare domain is rejected).
   - `metaCTA`: APPLY_NOW, DOWNLOAD, GET_QUOTE, LEARN_MORE, SIGN_UP or SUBSCRIBE.
   - `facebookText`, `facebookHeadline` (250); `instagramText` (125), `instagramHeadline` (40), `instagramDescription` (30). Set one body text to have the server copy it across.
   - Reddit only: `redditHeadline`, `redditCTA`, and `redditThumbnailLibraryId` from a separate `upload_image_creative` still.

## Step 4: Attach and check

9. Existing Draft: resolve with `search_campaigns_by_names` (check `exact_match`), then `add_and_edit_campaign_elements` with `facebook.ads.list` / `instagram.ads.list` only (offers there are a full replacement; leave them out).
10. New Draft: `create_campaign` per the Meta rules (one Lead Gen form per channel, CPL budget group). Use `META_LEADS_INSTANT_FORMS_LEADS` for native forms; use a VIDEO goal only if every ad in the channel is video.
11. `check_campaign_launch_readiness`: read Meta video blockers per channel.

## Confirmation gate

Separate approvals:
1. **Upload:** file URLs, count, credits.
2. **Ads:** ad names, channels, CTA, URLs, copy per channel, credits.
3. **Campaign write:** campaign ID or new name, channels, ad IDs, resulting experiment count, daily budget if new, credits.

Approval covers only what was shown. Launching is a separate decision and is not done here.

## Verify and receipt

- `get_ad_details` for each new ad ID: channels and creative.
- `get_campaign_by_wizard_id`: ads per channel, before → after.
- `check_campaign_launch_readiness`: if `verified=false`, say the check could not run, never "ready".
- Undo: `archive_ad` (restorable with `unarchive_ad`); remove from a campaign with `remove_ad_from_campaign` using FACEBOOK / INSTAGRAM keys.
- Report states separately: library accepted, Meta READY, ad created, attached.

## Output

```
Account: <name> | Videos: <n> | Credits: ~<n>
Summary: <n> videos READY, <n> ads built, attached to <campaign> (ID), readiness: <verdict>.

| Video | Library ID | Size | FB status | IG status | Verdict |
| Ad | Ad ID | Channels | CTA | URL | Attached |
```

## Rules

- Never build a Meta video ad before every requested Meta channel reports READY.
- Never busy-poll; tell the user to come back.
- Never use a relative or bare-domain URL on a video ad.
- Never call a video live or launch-ready without a verified readiness check.
- Never pair a video-only performance goal with image ads in the same channel.
