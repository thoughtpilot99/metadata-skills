---
name: google-search-campaign-builder
description: Use this skill when the user wants a new Google Ads search campaign built in Metadata from a product, page or list of themes. It groups keywords into tight themes, creates the keywords, writes responsive search ads within Google's character limits, sets up extensions, a landing page offer and starter negatives, then saves everything as a Draft campaign in the structure the user picks. It never launches. Trigger phrases include "build a Google search campaign", "set up Google Ads for this product", "new search campaign", "create keywords and ads for Google", "launch-ready Google draft", "search campaign from our pricing page".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. The Draft can be built before Google Ads is connected; the GOOGLE_ADS channel must be connected before anyone launches it.
---

# Google search campaign builder

Builds a complete Google Ads search campaign as a **Draft** in Metadata: keyword themes, keywords, one responsive search ad (RSA) per theme, extensions, a landing page offer and starter negatives. The output is a Draft campaign ID with a readiness report. Launching is a separate, deliberate step and is not done here.

## Inputs

- **Required:** what to advertise (product, page URL or domain).
- **Recommended:** target cost per lead, daily budget (default $50, minimum $10), countries (default: ask, because the platform silently defaults to United States), the landing page URL.
- **Optional:** seed keywords, brand terms, competitor names to exclude, structure choice (native or precision), start and end dates (default: start tomorrow, end in 90 days).

Ask once, in one message, for whatever blocks the build: landing page, countries, budget group.

## Step 0: Preflight

1. `get_current_date` for start and end dates.
2. `get_account_details`: name the account in your first line.
3. `get_integrations_status`: report whether Google Ads is connected. A Draft builds without it, but the readiness check will block launch until it is.
4. `get_credit_balance`. Estimate: keywords 5, each ad 5, each extension 5, offer 5, negative list 5, campaign 10, reads 1.

## Step 1: Themes

5. `list_keywords` with `name` set to the seed terms (array), `sort` `avgMonthlySearches,desc`, `size` 100. Page through every page. Read volume, competition and page bids.
6. Group keywords into 3 to 6 themes of 5 to 20 close variants. One theme is one ad group. Keep brand terms out of non-brand themes; brand belongs in its own campaign (suggest `google-brand-defense`).

## Step 2: Keywords

7. `create_keywords` with lowercase strings, no special characters. Names that already exist keep their old ID.
8. `list_keywords` with `name` as an array of the new terms to collect every ID (a missing one may sit on another page).

Match type is set per keyword group at campaign creation (`match_type`, default PHRASE). Start with PHRASE and EXACT. BROAD needs conversion signal the account rarely has at launch.

## Step 3: Responsive search ads

9. For each theme write up to 15 headlines (each 30 characters or fewer) and 4 descriptions (each 90 or fewer; aim for 70 to 85). Put the theme keyword in at least 3 headlines. Count every character, including spaces, and show each count. Shorten before calling.
10. `create_update_google_ads_ad` with `name` (50 characters or fewer), `headlines`, `descriptions`. Omit `id` to create.

The tool has no pinning field. If a headline must always show (a legal line), say it must be pinned in the Google Ads UI after launch.

## Step 4: Extensions

11. `list_extensions` with `channel` GOOGLE_ADS and `types` filters. Reuse what exists.
12. Create what is missing: at least 4 sitelinks (`create_google_sitelink_extension`: link text 25, two lines of 35), 4 callouts (`create_google_callout_extension`, 25), 1 structured snippet (`create_google_structured_snippet_extension`, a Google header plus 3 to 10 values). The create tools return no ID, so re-run `list_extensions` to get the IDs.

## Step 5: Landing page offer

13. If the user gave a URL, use it verbatim. Otherwise `find_offer_url` with the domain and an `offer_type` such as demo. If it returns `success=false`, stop and ask for a URL: Google Ads takes **Landing Page offers only**, so a Lead Gen form is not a fallback here.
14. `create_update_offer` with `offer_type` "Landing Page", an `offerName` under 50 characters (ASCII, limited punctuation), `landingPageUrl`, `thankYouUrl` and `fields` that include EMAIL.
15. `get_offer` with `offer_id` to confirm it is a Landing Page offer.

## Step 6: Negatives

16. `list_negative_keywords_list`. Reuse fitting lists (the account cap is 20). If none fits, create one with `create_negative_keywords_list` (for example jobs, careers, free, template, salary, course) with `match_type` PHRASE. Exclude any term that appears in a positive keyword.

## Step 7: Structure, then the Draft

Explain both and ask which one:
- **Native (Channel First, N×N×N)** via `create_native_structure_campaign`: one keyword-only container per theme with its keywords, `match_type` and `ad_offers`. About one experiment per channel; Google optimizes across ad groups. Extensions can be attached through the MCP. Recommended for most search builds.
- **Precision (1×1×1)** via `create_campaign`: each ad × offer becomes its own experiment, with tight budget control per cell. Extensions cannot be attached through the MCP (UI only).

Both tools reject Landing Page offers on a "Lead Gen" campaign type, and Google needs a Landing Page offer, so use `campaignType` "Brand Awareness" with a Brand Awareness budget group. Read it first with `get_budget_group` or `list_budget_groups`. Set `dailyBudget` and `locations` explicitly.

17. Create the Draft with the chosen tool. If it answers `refusal="name_taken"`, pick a new name.
18. Native only: `add_extensions_to_native_campaign` with the internal extension IDs. Run it after any container edits, because they clear attachments.

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| Theme over 20 keywords or two intents | **SPLIT** | Two themes, two RSAs |
| Theme under 3 keywords | **MERGE** | Fold into the closest theme |
| Keyword with job, free or DIY intent | **DROP** | Add to negatives instead |
| Brand term in a non-brand theme | **SEPARATE** | Move to a brand campaign |
| Under 30 conversions a month expected | **NO BROAD** | PHRASE and EXACT only |
| Fewer than 8 headlines in an RSA | **FIX** | Write more before creating |

## Confirmation gate

Two previews, two approvals:
1. **Library assets:** keyword list per theme, each RSA with character counts, extensions, the offer and any new negative list, with estimated credits.
2. **Draft campaign:** name, structure, campaign type, budget group, daily budget, countries, dates, themes and the ad and offer per container. Nothing goes live; it is saved as Draft.

The user may approve parts. An approval covers only what was shown.

## Verify and receipt

- `get_campaign_by_wizard_id`: confirm status Draft, keyword groups, ads, offer, negative lists, locations.
- `check_campaign_launch_readiness`: list blockers per channel. If `verified=false`, say "the readiness check could not run", never "ready".
- On partial failure (`success=false` with `errors[]`), report what exists and offer cleanup.
- Undo: archive the Draft with `archive_campaigns` after its own approval.

## Output

```
Account: <name> | Draft: <campaign name> (ID <id>) | Structure: <native or precision> | Budget: $<x>/day USD
Summary: <n> themes, <k> keywords, <a> RSAs, <e> extensions, offer <name>, negatives <lists>. Status: Draft, not launched.
| Theme | Keywords | Match type | RSA ID | Headlines | Descriptions |
Readiness: <launchable or blockers>
```

## Rules

- Never launch. This skill ends at a Draft.
- Never put a Lead Gen offer on Google Ads.
- Never call an RSA tool without counting characters first.
- Always set countries explicitly; never rely on the United States default.
- Never mix brand and non-brand keywords in one theme.
- Never pick a structure silently when the user has not chosen and the build has several themes.
