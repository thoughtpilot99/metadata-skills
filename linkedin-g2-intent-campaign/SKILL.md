---
name: linkedin-g2-intent-campaign
description: Use this skill when the user wants to target companies researching their category on G2 with LinkedIn ads in Metadata. It builds a G2 Intent LinkedIn Native dynamic audience by buying stage, sizes it, matches an offer to the stage, and saves a Draft LinkedIn campaign for review. It never launches. Trigger phrases include "G2 intent campaign on LinkedIn", "target companies researching us on G2", "LinkedIn ads to G2 buyers", "G2 buyer intent audience", "in-market accounts from G2", "decision stage G2 campaign".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with both the G2 and LinkedIn integrations connected.
---

# LinkedIn G2 intent campaign

Builds a LinkedIn campaign aimed at companies showing buying intent on G2. The audience refreshes daily as G2 signals change. The output is a sized audience, a stage-matched offer and ads, and a Draft campaign with a readiness report. For demand gen teams with a G2 subscription.

Operators often lump all G2 stages together and send everyone a demo ask. Decision-stage companies want a demo; awareness-stage companies want proof. This skill keeps stages apart unless the audience is too small.

## Inputs

- **Required:** buying stages (AWARENESS, CONSIDERATION, DECISION). The platform requires at least one and this skill never picks for the user.
- **Recommended:** intent window (default 30 days), company size, revenue, countries, job titles, offer and landing details, daily budget (default $50), dates (default: start tomorrow, 30 days).
- **Optional:** existing offer or ad IDs; specific companies to restrict to (`company_names`).

Ask in one message for anything required that is missing.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: both G2 (under apps) and LinkedIn must be connected. If G2 is missing, stop and offer a firmographic build with `create_firmographic_audience` instead. If LinkedIn shows `connectionPending`, it is not ready.
4. `get_credit_balance`: about 40 to 60 credits for the full build.

## Step 1: Check what exists

5. `list_audiences` with `type` ["DYNAMIC_G2"] and `name`. Reuse a matching audience rather than duplicating it.

## Step 2: Build the audience (Gate A)

6. Plan one audience per stage group:
   - DECISION alone (hot), or DECISION plus CONSIDERATION if the user wants one audience.
   - AWARENESS on its own audience with a softer offer.
7. After Gate A, `create_g2_intent_linkedin_native_dynamic_audience` with `name` (50 max), `intent_days`, `buying_stages`, and optional `employees`, `revenues`, `location_country_ids`, `job_titles`, `skills`, `company_names`.
8. Read `expectedNumberOfCompanies` and `expectedNumberOfContacts`, then `get_deep_audience_details` for the stored criteria.
9. `get_matched_audiences` with `type` ["DYNAMIC_G2"] and `channel` LINKEDIN: confirm the row is `inactive: false` and read `matchCount`.

## Step 3: Offer and ads

10. Match the offer to the stage: DECISION gets a demo, trial or comparison guide; CONSIDERATION a case study or ROI calculator; AWARENESS a report or benchmark.
11. Reuse with `get_offer`, or `find_privacy_url` then `create_update_offer` with `offer_type` "Lead Gen", `data.channel` LINKEDIN, offerName under 50 characters, offerHeader, offerDetails, explicit `linkedinCTA`, thankYouMessage, thankYouUrl, privacyUrl, privacyText, fields (WORK_EMAIL, FIRST_NAME, LAST_NAME, COMPANY_NAME, JOB_TITLE; add COMPANY_SIZE for DECISION).
12. Ads: reuse via `search_ads_by_names`, or `create_update_image_ad` with `channels` ["LinkedIn"] and a creative from `search_library_creatives_by_name`. Copy that names the category the buyer is researching works best for intent audiences.

## Step 4: Draft campaign (Gate B)

13. `list_budget_groups` and choose a CPL group.
14. `get_offer` with `offer_id` to confirm channel LINKEDIN.
15. `create_campaign` with `campaign_data`: `campaignType` "Lead Gen", a unique `name`, `startDate`, `endDate` (YYYY-MM-DD), `budgetGroup` (the group name), `linkedin.audiences` (audience names), `linkedin.ads.list`, `linkedin.offers`, `linkedin.dailyBudget`. A Lead Gen campaign takes only Lead Gen form offers. If the name is taken (`refusal` "name_taken"), pick a new name.

## Decision rules

| Audience size | Verdict | Action |
|---|---|---|
| Under 100 companies or under 3,000 contacts | **TOO SMALL** | Lengthen `intent_days` to 90, add the next stage, or drop a firmographic filter, then re-size |
| 100 to 299 companies or 3,000 to 10,000 contacts | **WIDEN** | Same moves; build only if the user accepts slow delivery |
| 300+ companies and 10,000+ contacts | **BUILD** | Proceed |
| Over 300,000 contacts | **NARROW** | Add job titles or seniority so spend reaches buyers |

- 10,000 LinkedIn reach and about 300 accounts are rules of thumb, not Metadata guarantees.
- Intent decays fast. Keep DECISION at 30 days or less unless volume forces longer.
- Exclude existing customers when an exclusion audience exists.

## Confirmation gate

- **Gate A (audience):** preview name, stages, intent days, every filter, 5 credits. Stages must be the user's own words.
- **Gate B (offer, ads, campaign):** preview offer fields and URLs, ad copy, budget group, daily budget, dates, channel LINKEDIN, experiment count, about 30 credits. The user may approve part of it.
- The campaign is created as Draft and spends nothing. This skill never launches; launching needs its own explicit confirmation flow.

## Verify and receipt

- `get_campaign_by_wizard_id` with the new `campaign_id`: show audience, ads, offer, budget, status Draft.
- `check_campaign_launch_readiness`; if `verified` is false, say the check could not run.
- Undo: `archive_campaigns`, `archive_audience`, each behind its own confirmation.

## Output

```
Account: <name> | Built: <date> | Intent window: <n> days | Currency: <cur>
Summary: G2 <stages> audience, <companies> companies / <contacts> contacts (expected), verdict <v>. Draft campaign <id>.

| Object | Name | ID | Detail |
Readiness: <launchable / blockers / verified>
```

## Rules

- Never default buying stages. Ask.
- Never build this audience if G2 or LinkedIn is not connected.
- Never report expected counts as delivered reach; G2 audiences refresh daily.
- Never put the LinkedIn Lead Gen offer in another channel.
- Never launch, and never call the campaign live.
