---
name: meta-carousel-story-ads
description: Use this skill when the user wants narrative multi-card ads for Facebook and Instagram, such as a problem to proof story told across cards or a story sequence. It writes the card narrative, generates on-brand card images, and builds what the MCP supports, and says plainly that native Meta carousels cannot be created through it. Trigger phrases include "carousel ad for Facebook", "Instagram carousel", "story ads sequence", "multi-card ad", "tell a story across cards", "swipeable ad", "narrative ads for Meta".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected before ads can launch. Reddit carousels need the Reddit channel.
---

# Meta carousel and story ads

Builds a narrative told across cards for Facebook and Instagram: the story, the card images, the copy, and the ads. It is for B2B teams who want one argument unfolded step by step instead of a single image.

**What the MCP cannot do:** `create_update_carousel_ad` builds carousels for **Reddit only**. There is no tool that creates a native Facebook or Instagram carousel. This skill says that first and offers three honest paths:
1. **Story sequence on Meta (default):** each card becomes its own single image ad in 9:16 for Stories and Reels, or 4:5 for feed. Meta does not guarantee viewing order, so every card must stand alone and still point to the same offer.
2. **Carousel-ready kit:** square card images saved to the library plus card copy, for the user to assemble a native carousel in Meta Ads Manager.
3. **Real carousel on Reddit:** if the user also runs Reddit, the same cards as a true carousel.

Existing Meta carousels can still be measured: `performance_metrics` reports `adFormat` CAROUSEL.

## Inputs

- **Required:** company domain and the offer.
- **Recommended:** the one belief the story should change, proof points (numbers, customer names), path 1, 2 or 3 (default 1).
- **Optional:** number of cards (default 4, range 2 to 6), an existing Draft campaign to attach to.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: note Facebook, Instagram (and Reddit for path 3).
4. `get_credit_balance`: per card about 25 (image) + 5 (upload) + 5 (ad on path 1).
5. `get_brand_kit` for the domain.
6. Optional evidence: `performance_metrics` with `endpoint: "ads"`, `channels: ["FACEBOOK"]`, `adFormats: ["CAROUSEL", "IMAGE"]`, last 90 days, to compare past carousel CTR and CPL with single images.

## Step 1: Write the narrative

Default arc for 4 cards: **Problem** (the cost, a number) → **Why now** (what changed) → **Proof** (customer result) → **Offer** (what they get, the CTA). For 5 or 6 cards add **Agitate** after Problem and **How it works** before Proof.

For each card write: headline on the image (under 25 characters), body line, and one CTA for the whole set. On path 1, each card's ad copy must name the offer, because a viewer may see only one card.

## Decision rules

| Check | Verdict | Action |
|---|---|---|
| A card makes no sense without the one before it (path 1) | **REWRITE** | Add context to that card |
| Card headline over 25 characters | **SHORTEN** | Trim before generating |
| Past CAROUSEL CPL over 1.5× single image CPL, 5+ conversions each | **PREFER SINGLES** | Recommend path 1 over a native carousel |
| Under 5 conversions on past formats | **NO EVIDENCE** | Proceed on judgement, say so |
| Fewer than 2 or more than 6 cards | **FIX** | Reddit carousel takes 2 to 6 cards |

## Step 2: Make the cards

7. `generate_brand_creative` per card. Path 1: platform `instagram_story` (9:16) or `instagram` (4:5). Paths 2 and 3: platform `facebook` (1:1). Use the same `instructions` style line on every card so the set looks like one family, and set `include_cta: false` on all but the last card.
8. Show the cards in order and ask for approval or redo per card.
9. For a second size of an approved card, `resize_image` with `fit: "pad"`; never crop text.
10. `upload_image_creative` with `names` like "Story_Demo_1of4".

## Step 3: Build

Path 1:
11. `create_update_image_ad`, one per card: `adName` "Story Demo 1 of 4", `channels: ["Instagram"]` or `["Facebook", "Instagram"]`, `metaCTA` (APPLY_NOW, DOWNLOAD, GET_QUOTE, LEARN_MORE, SIGN_UP, SUBSCRIBE), instagramText 125, instagramHeadline 40, plus `facebookHeadline` (250) when Facebook is included, and the display URL for each channel.
12. Optional attach: `add_and_edit_campaign_elements` with `instagram.ads.list` / `facebook.ads.list` only. In 1x1x1 each card becomes its own experiment.

Path 2: stop after step 10 and hand over the library IDs and card copy table.

Path 3:
13. `create_update_carousel_ad` with `adName`, shared `headline` (300), `cards` (2 to 6, distinct `imageLibraryId`, optional Reddit `cta` such as "Learn More"), optional `text` (2000).

## Confirmation gate

Separate approvals:
1. **Generation:** card count, sizes, credits.
2. **Ads:** ad names, channels, CTA, landing URL, credits (5 each).
3. **Campaign attach:** campaign ID and name, channel, ad IDs, number of new experiments.

Approval covers only the listed items. Nothing launches here.

## Verify and receipt

- `search_ads_by_names` with the set prefix: confirm every card's ad ID and channel.
- After attaching, `get_campaign_by_wizard_id` to show ads per channel.
- Undo: ads can be archived with `archive_ad` and restored with `unarchive_ad`.

## Output

```
Account: <name> | Path: <1, 2 or 3> | Cards: <n> | Credits: ~<n>
Summary: <one line on what was built and what was not possible via MCP>.

| Card | Role | Image headline | Ad copy | Preview | Library ID | Ad ID |
```

## Rules

- Say up front that native Meta carousels cannot be built through this MCP.
- Never pass Meta channels to `create_update_carousel_ad`; it is Reddit only.
- On path 1, every card must work alone and name the offer.
- Keep one visual family across cards.
- Images are not ads until an ad tool returns IDs.
