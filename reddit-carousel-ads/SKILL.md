---
name: reddit-carousel-ads
description: Use this skill when the user wants to create or update a Reddit carousel ad in Metadata, a single swipeable ad of 2 to 6 image cards with a shared headline. It plans the card story, checks every card image and CTA against Reddit's rules, uploads images, builds the carousel only after approval, and tells the user honestly how carousels attach to campaigns. Trigger phrases include "make a Reddit carousel", "swipeable Reddit ad", "multi-image Reddit ad", "turn these screenshots into a carousel", "update our Reddit carousel", "carousel for subreddit ads".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Creating or updating a carousel is a write; Reddit does not need to be connected until launch.
---

# Reddit carousel ads

Builds a Reddit carousel ad in Metadata: one ad with 2 to 6 swipeable image cards, one shared headline, optional body text, and a CTA per card. It plans a story across the cards, validates everything before the write, and returns the ad ID with a clear note on campaign attachment.

Carousels fit Reddit when there is a sequence to show: a before and after, a three-step workflow, or several product screens. The trap is using a carousel to show five unrelated banners. Each card should earn the next swipe, and the first card must work on its own because most people never swipe.

`create_update_carousel_ad` is Reddit only. It has no channel field, and carousels on other channels are not built here.

## Inputs

- **Required:** 2 to 6 images (public URLs or existing library images) and what the ad is promoting.
- **Recommended:**
  - the landing URL for each card (`displayUrl`)
  - the target communities, so the copy matches their language
- **Optional:** an existing carousel ad name or ID to update; a separate thumbnail image; body text; "plan only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: note REDDIT status; the ad builds without a connection.
4. `get_credit_balance`: about 5 credits per image upload and 5 for the carousel.
5. To update: `search_ads_by_names` with the name, then confirm `adType` CAROUSEL and `channelType` REDDIT, and `get_ad_details` with the ID to read the current cards. Never update a row you have not read.

## Step 1: Plan the card story

Pick one structure:
- **Steps:** card 1 the problem, cards 2 to 4 the steps, last card the offer.
- **Proof:** card 1 the claim, then one card per piece of evidence.
- **Tour:** one screen per card, each with a caption naming the job it does.

Write per card: purpose, `caption` (short), `cta`, `displayUrl`. Write the shared `headline` (max 300) in plain community language, and optional `text` (max 2,000). Use the Reddit CTA values exactly: Apply Now, Contact Us, Download, Get a Quote, Learn More, Play Now, Sign Up, View More, Watch Now, Book Now, Listen Now, Read More, Subscribe.

## Decision rules

Step 2 validates the plan against these checks before anything is written.

| Check | Verdict | Action |
|---|---|---|
| Fewer than 2 or more than 6 cards | **BLOCK** | Add or cut cards |
| Same image used on two cards | **BLOCK** | Server rejects duplicates; replace one |
| `adName` over 50 characters or disallowed characters | **FIX** | Shorten to 50; to be safe use the image-ad character set: letters, digits, spaces and `_ . ? , : ' / + - = & ; % $ # [ ] \| ( )` |
| Headline over 300 or text over 2,000 characters | **FIX** | Cut |
| CTA not in the Reddit list | **FIX** | Map to the closest valid value |
| Card 1 does not make sense alone | **REWRITE** | Move the strongest message to card 1 |
| Cards with mixed messages and no sequence | **SPLIT** | Suggest separate image ads instead |
| All checks pass | **BUILD** | Go to the gate |

## Confirmation gate

Show the preview: ad name, headline, body text, then a table of cards (order, image, caption, CTA, display URL), thumbnail, CREATE or UPDATE (with the ID and current → new values for an update), and credits. Ask for approval.

After approval:
1. `upload_image_creative` for images that are URLs, with `names` set (for example `brand-reddit-card1-1200x628.png`). Check each `success`; stop if any card image failed.
2. `create_update_carousel_ad` with `adName`, `headline`, `cards` (each `imageLibraryId`, plus `caption`, `cta`, `displayUrl`), `text`, `thumbnailLibraryId` if given, and `id` only for an update. Keep `completionStatus` DRAFT unless the user says it is final.
3. The approval covers this one ad. Attaching it to a campaign is a separate change with its own preview.

## Verify and receipt

- `search_ads_by_names` with the name: confirm `adType` CAROUSEL and `channelType` REDDIT.
- `get_ad_details` with the ID: read back the cards in order.
- Receipt: ad ID, name, card count, status, before → after for updates.
- Undo: update again with the previous values (shown in the receipt), or detach with `remove_ad_from_campaign` using the ad name under REDDIT.

**Campaign attachment, honestly:** the campaign tools document Reddit `ads.list` as IDs from the image and video ad tools. Carousel attachment is not documented. If the user asks, add the carousel ID to a Draft with `add_and_edit_campaign_elements` (`reddit.ads.list`) behind its own preview, then read back with `get_campaign_by_wizard_id`. If the carousel does not appear, report that and build it in the Metadata UI or use image ads.

To measure later: `performance_metrics` with `endpoint: "ads"`, `channels: ["REDDIT"]`, `adFormats: ["CAROUSEL"]`.

## Output

```
Account: <name> | Ad: <name> (<id or new>) | Status: <DRAFT or COMPLETED>
Summary: <N>-card Reddit carousel, structure <steps, proof or tour>, verdict <BUILD or blockers>.
| Card | Image | Caption | CTA | Display URL | Check |
```

## Rules

- Reddit only. Never describe a carousel built here as running on another channel.
- Every card image must be a library ID from `upload_image_creative` or an existing library image. Never pass a URL as `imageLibraryId`.
- No duplicate images; 2 to 6 cards.
- Read the current ad before any update.
- Never claim the carousel is in a campaign until a read-back shows it there.
- If "plan only", skip the gate and write nothing.
