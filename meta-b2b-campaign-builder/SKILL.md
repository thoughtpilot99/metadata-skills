---
name: meta-b2b-campaign-builder
description: Use this skill when the user wants a complete B2B lead gen campaign on Facebook and Instagram built in Metadata as a Draft. It sizes a firmographic or contact audience, creates one native lead form per Meta channel, generates and approves image ads, sets the budget and builds the campaign with create_campaign, then runs the readiness check. It never launches. Trigger phrases include "build a Meta campaign", "launch a Facebook lead gen campaign", "set up Instagram ads for B2B", "Meta lead form campaign", "create a Facebook campaign for our ICP", "draft a Meta campaign".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Facebook/Instagram must be connected before the draft can launch, but the draft can be built without it.
---

# Meta B2B campaign builder

Builds a ready-to-review Facebook and Instagram lead gen campaign in Metadata: audience, native lead forms, image ads, budget and the Draft campaign. The output is a campaign ID and URL, a readiness verdict per channel, and a list of every asset created. It never launches; that is a separate decision for the user.

Meta works for B2B when the audience is firmographic or contact-based and the creative carries the targeting. This skill keeps that discipline and avoids the silent failures in the Meta build path: channel-locked lead forms, the wrong performance goal, and Instagram copy limits.

## Inputs

- **Required:** the company domain and what the offer is (demo, guide, audit).
- **Recommended:** ICP (industries, employee bands, seniority, countries), daily budget per channel, target CPL.
- **Optional:**
  - an existing audience, offer or budget group name to reuse
  - a contact list (CSV) instead of a firmographic audience
  - Facebook only or Instagram only (default: both)
  - start and end dates (default: start tomorrow, run 30 days)

Defaults: $50/day per channel, 3 ad variants, one audience, Lead Gen goal. Ask once, in one message, only for the domain or offer if missing.

## Step 0: Preflight

1. `get_current_date` for dates and names.
2. `get_account_details`: name the account in your first line.
3. `get_integrations_status`: check FACEBOOK and INSTAGRAM. If not connected, say the draft can still be built but cannot launch until Meta is connected. Offer `connect_channel` with channel `meta`, only if the user asks.
4. `get_credit_balance`: estimate about 3 × 25 (images) + 3 × 5 (uploads) + 3 × 5 (ads) + 2 × 5 (offers) + 5 (audience) + 10 (campaign), roughly 130 credits. Stop if the balance is short.
5. `get_brand_kit` for the domain.

## Step 1: Audience

6. Reuse first: `list_audiences` by name, then `get_matched_audiences` with channel FACEBOOK to read `matchCount` and `inactive`.
7. New firmographic audience: `create_firmographic_audience` with `estimate_only: true` first. Name under 50 characters. Use the employee and revenue enums exactly (e.g. FROM_200_TO_500).
8. Contact list instead: `upload_contact_list_csv_audience` (300 to 300K contacts, email required).

## Step 2: Offers (one lead form per channel)

9. `get_offer` to see if a fitting offer exists, and read its `channel` field. A LinkedIn form can never be reused on Meta.
10. `find_privacy_url` for the domain.
11. `create_update_offer` with `offer_type: "Lead Gen"`, called once with `channel: "FACEBOOK"` and once with `channel: "INSTAGRAM"`. Required Meta fields: offerName (under 50 characters, no `!` or smart quotes), offerHeader (60), offerDetails (160, mandatory with a header), thankYouHeadline, thankYouMessage, thankYouDescription, thankYouPageButtonText, websiteUrl (must be a live page), privacyUrl, privacyText (70). Fields: WORK_EMAIL, FIRST_NAME, LAST_NAME, COMPANY_NAME, JOB_TITLE. Meta has no company size or industry field. Record (offer_id, channel) for each.

## Step 3: Creative

12. `generate_brand_creative` three times: platform `facebook` (1:1) and `instagram` (4:5), headline under 25 characters, each a different angle (pain, outcome, proof). Show every image URL and get approval.
13. `upload_image_creative` for approved images, with a `names` entry each.
14. `create_update_image_ad` with `channels: ["Facebook", "Instagram"]`, `metaCTA` from APPLY_NOW, DOWNLOAD, GET_QUOTE, LEARN_MORE, SIGN_UP, SUBSCRIBE, facebookHeadline (250), one body text (`instagramText`, 125, which the server copies to `facebookText`, or set both), instagramText (125), instagramHeadline (40), instagramDescription (30), plus both display URLs.

Carousel ads for Meta cannot be built through this MCP (`create_update_carousel_ad` is Reddit only). Say so if asked.

## Step 4: Budget and structure

15. `list_budget_groups`: pick a CPL group. Never attach a CTR group to Lead Gen. If none exists, ask the user which group to use.
16. Count experiments: audiences × ads × offers per channel. Over 12 per channel, ask whether they want Precision (1x1x1) or Channel First.

## Step 5: Build the Draft

17. `create_campaign` with `campaignType: "Lead Gen"`, unique name, dates, `budgetGroup`, and:
   - `facebook`: audiences, `ads.list`, offers = [FACEBOOK offer], `dailyBudget`, `biddingOptimizationGoal: "META_LEADS_INSTANT_FORMS_LEADS"`.
   - `instagram`: the same, offers = [INSTAGRAM offer].
   The default goal META_LEADS_WEBSITE_CONVERSIONS is for landing pages; a native form needs the instant forms goal. If `refusal` is `name_taken`, retry with a suffix.

## Decision rules

| Check | Verdict | Action |
|---|---|---|
| Meta audience estimate under 50K | **WIDEN** | Drop job titles first, then seniority, then add employee bands or countries |
| Estimate 50K or more | **OK** | Proceed |
| Offer channel does not match slot | **BLOCK** | Create the right channel's form |
| Experiments over 12 per channel | **ASK** | Confirm structure before building |
| Credits below estimate | **STOP** | Report the gap |
| dailyBudget under $10 | **FIX** | Raise to at least $10 |

These are rules of thumb, not Metadata guarantees.

## Confirmation gate

Two previews, each needing its own yes:
1. **Assets:** audience name and estimate, two offers (name, channel), three images, ads to create, credits (about 120).
2. **Campaign:** name, dates, budget group, per channel audiences, ad IDs, offer IDs with their locked channel, daily budget, performance goal, experiment count, 10 credits.

The user may approve parts. Approval covers only the previewed items. Launching is out of scope: never call it here.

## Verify and receipt

- `get_campaign_by_wizard_id`: confirm both channels are enabled with the right audiences, ads, offers and budgets.
- `check_campaign_launch_readiness`: report blockers per channel. If `verified=false`, say "the readiness check could not run", never "ready".
- On `success=false` with `errors[]`, the shell still exists. Report what landed and offer to fix or remove pieces.
- Undo: the campaign is a Draft and spends nothing. Ads can be archived with `archive_ad` (restorable).

## Output

```
Account: <name> | Draft campaign: <name> (ID <id>) | <url>
Summary: FB + IG Lead Gen draft, $<x>/day per channel (USD), <n> experiments, readiness: <verdict>.

| Asset | Name | ID | Channel | Notes |
| Readiness | Channel | Launchable | Blockers |
```

## Rules

- Never launch, and never imply the campaign is live.
- Never put a LinkedIn or Microsoft Lead Gen form in a Meta slot. Create one Lead Gen form per Meta channel.
- Never use META_LEADS_WEBSITE_CONVERSIONS with native forms, or a video goal with image ads.
- Never invent a budget group or a monthly cap.
- Never claim an image is attached until `create_update_image_ad` returns an ad ID.
- State currency (USD) and dates on every figure.
