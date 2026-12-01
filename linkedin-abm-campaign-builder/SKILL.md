---
name: linkedin-abm-campaign-builder
description: Use this skill when the user wants to build a LinkedIn account-based (ABM) campaign in Metadata from a list of target companies. It uploads the account list as an audience, checks the match rate and reach, builds a LinkedIn lead gen form offer and ads, picks a budget group, and saves everything as a Draft campaign for review. It never launches. Trigger phrases include "build an ABM campaign on LinkedIn", "target these accounts on LinkedIn", "upload my account list and run ads", "LinkedIn campaign for our target account list", "ABM lead gen campaign", "turn this CSV of companies into a campaign".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected for write steps.
---

# LinkedIn ABM campaign builder

Turns a list of target companies into a LinkedIn Draft campaign: account-list audience, lead gen form offer, two or three ads, budget and dates. The output is a Draft campaign ID with a readiness report, built for a demand gen or ABM manager who wants a reviewed build, not a live one.

The trap in ABM on LinkedIn is the match rate. A 2,000-row list can match 600 accounts, and below about 300 matched accounts delivery suffers. This skill checks the real match count before it spends any effort on ads.

## Inputs

- **Required:**
  - the account list: a public CSV URL with header `companyname,companywebsite`, or pasted name and website pairs. Only the website is required.
  - what the offer is (guide, report, demo) and the thank-you page URL.
- **Recommended:** buyer personas (seniority, job function), countries, daily budget (default $50/day), dates (default: start tomorrow, run 30 days), existing budget group.
- **Optional:** LinkedIn-native matching instead of Metadata matching, existing ad IDs to reuse, contacts-per-company cap.

Ask once, in one message, for anything required that is missing.

## Step 0: Preflight

1. `get_current_date` for the dates.
2. `get_account_details`: name the effective account in your first line.
3. `get_integrations_status` with `platformName` LinkedIn. If LinkedIn is not connected or shows `connectionPending`, say so and relay any `action_required` message. The Draft can still be built (the server builds drafts without a connection on purpose), except the LinkedIn-native CSV audience, which needs LinkedIn connected. `check_campaign_launch_readiness` will list the connection as a blocker; offer to connect it then.
4. `get_credit_balance`: this build costs about 60 credits (audience 5, offer 5, up to 3 ads 15, image uploads 5, `create_campaign` 10, reads). If generating images, add 25 each. An unreadable balance is unknown, not zero.

## Step 1: Avoid duplicates

5. `get_abm_account_lists` with `filename` and `list_audiences` with `name` to see if this list already exists. Reuse a READY one instead of uploading again.

## Step 2: Build the account audience (Gate A)

6. Pick the tool:
   - Default: `upload_account_list_csv_audience`. Metadata matches the accounts, and you can layer `seniority_include_ids`, `job_function_include_ids`, `location_country_ids` and `contacts_per_company_limit`.
   - `create_csv_upload_linkedin_native_audience` when the user wants LinkedIn's own matching, or LinkedIn `job_titles`, `skills`, `employees` filters.
   - Pass exactly one of `companies` or `companies_source_csv_url`, never both.
7. After Gate A approval, create it. Never report `companies_count` as the final size.
8. `get_deep_audience_details` and read `companies_summary`. If status is matching, say so and recheck later. Quote the stored company count (list_companies) only when status is final.
9. `get_matched_audiences` with `type` set to the audience type and `channel` LINKEDIN. Confirm the row is `inactive: false` before using it.

## Step 3: Offer

10. `find_privacy_url` for the company domain.
11. `get_offer` (no name) to avoid a duplicate offer name.
12. Draft a Lead Gen offer for `create_update_offer` with `offer_type` "Lead Gen" and `data.channel` LINKEDIN. Required: offerName (under 50 characters, allowed punctuation only), offerHeader (60 max), thankYouMessage (60 max), thankYouUrl (live https page), privacyUrl, privacyText, fields. Add offerDetails (160 max) and set linkedinCTA explicitly (DOWNLOAD_NOW for content, LEARN_MORE otherwise). Default fields: WORK_EMAIL, FIRST_NAME, LAST_NAME, COMPANY_NAME, JOB_TITLE.
13. Write down offer_id and channel. The offer is locked to LinkedIn.

## Step 4: Ads

14. Reuse first: `search_ads_by_names` or `search_library_creatives_by_name`.
15. If new images are needed: `get_brand_kit`, then (after the user agrees to 25 credits per image) `generate_brand_creative` with `domain`, `headline` (40 max), `instructions` and `platform` linkedin, show every image URL, and only then `upload_image_creative` with `images` and `names`. Use the returned `id` as `creativeID`.
16. `create_update_image_ad` with one `ads_data` item per ad: `adName` (50 max), `creativeID`, `channels` ["LinkedIn"], linkedinText, linkedinHeadline (200 max), `linkedinCTA` from its enum, `linkedinDisplayURL`. Two or three variants on different angles.

## Step 5: Budget and campaign (Gate B)

17. `list_budget_groups` (page through `totalPages`) and pick a CPL group, or `get_budget_group` for a named one. Never invent a monthly cap.
18. `get_offer` with `offer_id` to confirm channel LINKEDIN before the build.
19. `create_campaign` with `campaign_data`: `campaignType` "Lead Gen", `name`, `startDate`, `endDate` (YYYY-MM-DD), `budgetGroup` (the group name), `linkedin.audiences` (names), `linkedin.ads.list`, `linkedin.offers`, `linkedin.dailyBudget` (minimum $10). One audience × 3 ads × 1 offer makes 3 experiments. If the build exceeds 12 experiments, ask whether the user wants Channel First instead.
20. If the answer is `refusal` "name_taken", retry with a suffix. On partial failure the shell still exists; report it and offer cleanup.

## Decision rules

| Check | Threshold | Verdict | Action |
|---|---|---|---|
| Matched accounts | 1,000 or more | **OK** | Build |
| Matched accounts | 300 to 999 | **THIN** | Build, warn that delivery may be slow |
| Matched accounts | under 300 | **TOO SMALL** | Stop; add accounts or switch to firmographic targeting |
| Match rate (matched ÷ submitted) | under 50% | **CHECK LIST** | Check websites are real domains, not subsidiaries or blanks |
| Reach (contacts) | under 10,000 | **WIDEN** | Add job functions or seniorities, not more filters |
| Experiments | over 12 | **ASK** | Confirm structure before building |

These are rules of thumb from LinkedIn practice, not Metadata guarantees. ABM spend should go to personas inside the list, so widen roles before you loosen the list.

## Confirmation gate

- **Gate A (audience):** preview the audience name, tool, row count, filters, and 5 credits. Wait for approval.
- **Gate B (offer, ads, campaign):** one preview with the offer fields and URLs, each ad's copy and image URL, the budget group, daily budget, dates, channel LINKEDIN, experiment count and about 35 credits. The user may approve parts. Approval covers only what was previewed.
- New campaigns are Draft and spend nothing. This skill never launches. If the user asks to launch, stop and tell them launching needs its own confirmation flow.

## Verify and receipt

- `get_campaign_by_wizard_id` with the new `campaign_id`: show audiences, ads, offer, daily budget and status Draft.
- `check_campaign_launch_readiness`. If `verified` is false, say "the readiness check could not run", never "ready". List every blocker.
- Undo: `archive_campaigns` for the draft, `archive_ad` for new ads, `archive_audience` for the audience. Each is its own confirmation.

## Output

```
Account: <name> | Built: <date> | Status: Draft (not launched)
Summary: <N> accounts submitted, <M> matched (<status>), <X> experiments, $<B>/day LinkedIn.

| Object | Name | ID | Notes |
| Audience | ... | ... | matched accounts, contacts |
| Offer (LinkedIn Lead Gen) | ... | ... | fields, CTA |
| Ads | ... | ... | headline |
| Campaign | ... | ... | budget group, dates, URL |
Readiness: <is_launchable / blockers / verified>
```

## Rules

- Never launch, and never call any campaign live.
- Never put a LinkedIn Lead Gen offer in another channel, or a Landing Page offer in a Lead Gen campaign.
- Never report a match count that is still matching as final.
- Never invent audience names, offer IDs or ad IDs: resolve them with a read first.
- Never attach an audience row with `inactive: true`.
- State currency and date window on every budget figure.
