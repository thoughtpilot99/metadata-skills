---
name: microsoft-search-campaign-builder
description: Use this skill when the user wants to build a new Microsoft Ads (Bing) search campaign in Metadata from scratch. It plans keyword themes, writes text ads to Microsoft limits, sets up a Landing Page offer, Microsoft negative keyword lists, locations and extensions, then creates the whole campaign as a Draft behind one approval and never launches it. Trigger phrases include "build a Bing campaign", "set up Microsoft Ads search", "launch on Bing", "create a Microsoft search campaign", "new Bing ads campaign", "Microsoft Ads campaign from scratch", "add Bing for our demo page".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. The Draft can be built without a live Microsoft Ads connection; the connection is needed before launch.
---

# Microsoft search campaign builder

Builds a complete Microsoft Ads search campaign in Metadata as a **Draft**: keyword groups, text ads, a Landing Page offer, negative keyword lists, locations and extensions. It is for B2B marketers adding Bing next to Google. The output is a build plan, one approval gate, the created Draft with its IDs, and a readiness report. It never launches.

## Inputs

- **Required:** the landing page URL (or a domain to search) and the product or service being advertised.
- **Recommended:**
  - target countries (default: United States, which is also the platform default)
  - daily budget for Microsoft (default $50/day; minimum $10)
  - brand terms and competitor names to exclude
- **Optional:** campaign name, start and end dates (default: start tomorrow, end in 90 days), keyword ideas, an existing offer name, Channel First or Precision structure.

Ask once, in a single message, only for the landing page if it is missing.

## Step 0: Preflight

1. `get_current_date`: set dates from the real date.
2. `get_account_details`: name the account in your first line.
3. `get_integrations_status`: read the MICROSOFT_ADS entry. If it is not connected, keep building: a Draft does not need the connection. Say it must be connected in the Metadata platform before launch. `connect_channel` does not accept Microsoft, so never offer it for this.
4. `get_credit_balance`: the build costs about 60 to 90 credits (see the gate).

## Step 1: Offer

5. `get_offer` with no name to list offers; reuse a Landing Page offer that already points at this URL.
6. If none fits and the user gave only a domain, `find_offer_url` (offer_type such as `demo`) to locate the page, and `find_privacy_url` for the privacy link.
7. Plan a new offer with `create_update_offer`, offer_type "Landing Page": `offerName` under 50 characters with plain punctuation, `landingPageUrl`, `thankYouUrl`, and `fields` that include an **EMAIL** entry (BUSINESS_EMAIL alone is rejected).
8. Campaign type follows the offer. A Landing Page offer needs campaignType "Brand Awareness", because "Lead Gen" campaigns accept Lead Gen offers only. If the user insists on a Lead Gen campaign, the offer must be a Lead Gen offer created with `data.channel` MICROSOFT_ADS; another channel's Lead Gen offer fails silently.

## Step 2: Keywords and negatives

9. `list_keywords` with the theme words to reuse existing library IDs.
10. Group keywords into 3 to 5 tight themes of 5 to 20 keywords each, one container per theme. Default match type PHRASE; EXACT for high-cost head terms. Keep brand terms in their own container.
11. `list_negative_keywords_list` with `channel: "MICROSOFT_ADS"`. Microsoft lists are separate from Google lists.
12. If a good Google list exists and Microsoft has none, plan `duplicate_negative_keywords_list` with `dryRun: true` first. Microsoft has no BROAD negatives, so BROAD entries become PHRASE; report that count. Otherwise plan `create_negative_keywords_list` with `channel: "MICROSOFT_ADS"` and match type PHRASE or EXACT. Respect the 20-list cap.

## Step 3: Text ads

13. One ad per theme with `create_update_microsoft_ads_ad`:
    - 8 to 15 headlines, each 30 characters or fewer, no "!", all distinct.
    - 2 to 4 descriptions, each 90 characters or fewer (aim for 70 to 85), all distinct.
    - Name 50 characters or fewer.
    - Count every line. Never estimate. A Google RSA cannot be reused here.

## Step 4: Structure and extensions

14. Default to `create_native_structure_campaign` (Channel First). Extensions can only be attached to native campaigns through this MCP. If the user wants Precision (`create_campaign`), say extensions must then be attached in the platform UI, and that `add_and_edit_campaign_elements` has no `microsoft` block, so later keyword, ad or negative-list edits on a Precision Microsoft campaign are UI-only.
15. The `microsoft` block: `dailyBudget`, keyword-only `containers` (name, `keywords` or `keyword_ids`, `match_type`, `ad_offers` pairs), `negative_keyword_lists` by exact name, and `locations` (omitting it leaves United States).
16. Extensions: 4 sitelinks with `create_microsoft_sitelink_extension` (link text 25, two lines of 35), 4 callouts with `create_microsoft_callout_extension` (25 each), and 1 snippet with `create_microsoft_structured_snippet_extension` (header plus 3 to 10 values of 25).
17. Create calls return no ID, so `list_extensions` with `channel: "MICROSOFT_ADS"` and `types` to find the new internal `id`. Then `add_extensions_to_native_campaign`. Attach **after** every native edit: `add_and_edit_native_campaign_elements` clears extension attachments.

## Decision rules

| Check | Verdict | Action |
|---|---|---|
| Theme has 5 to 20 related keywords | **BUILD** | Own container and ad |
| Theme under 5 keywords | **MERGE** | Fold into the nearest theme |
| Keyword is a competitor trademark | **SEPARATE** | Own container, no trademark in ad text, or drop |
| Headline over 30 or description over 90 characters | **REWRITE** | Never submit |
| Daily budget under $10 | **BLOCK** | Raise to $10 or more |
| Fewer than 30 conversions a month expected | **NOTE** | Judge results on CPC and CTR first; bidding needs about 30+ conversions a month |

## Confirmation gate

Show one preview before any write:
- the offer (new or reused ID), campaign type and why
- each container: name, keywords, match type, ad name with every headline and description and its character count
- negative lists (new, duplicated, attached) and any BROAD to PHRASE remaps
- locations, daily budget, dates, structure
- extensions with their text
- credits: offer 5, each ad 5, each list 5, campaign about 10, each extension 5, attach 5, plus reads

Ask the user to approve all, some, or none. Then create in order: offer, negative lists, ads, campaign, extensions, attach. Approval covers this build only. This skill never launches; launching needs its own gate in a separate request.

## Verify and receipt

- `get_campaign_by_wizard_id`: confirm status is Draft, the Microsoft channel is enabled, and containers, ads, offers and budget match the preview.
- `get_campaign_targeting_locations`: confirm the countries. Exclusions are never readable, so do not claim them.
- `check_campaign_launch_readiness`: report blockers per channel. If `verified` is false, say "the readiness check could not run", never "ready".
- If creation partly failed, the campaign shell may still exist. List what was made, with IDs, and offer cleanup.
- Undo: `remove_extensions_from_native_campaign` for attachments; `archive_campaigns` for the Draft.

## Output

```
Account: <name> | Microsoft Ads connected: yes/no | Built: <date>
Summary: Draft <campaign ID> "<name>", N containers, M keywords, K ads, L extensions, $X/day (USD).

| Container | Keywords (match) | Ad ID | Offer ID |
| Extension | Type | ID | Attached |
| Negative list | ID | Keywords | Source |
Readiness: <launchable or blockers> (verified: true/false)
```

## Rules

- Always pass `channel: "MICROSOFT_ADS"` on negative-list and extension calls; the default is Google.
- Never put another channel's Lead Gen offer on Microsoft. Never use a BROAD negative on Microsoft.
- Never attach a Google extension or Google ad to the Microsoft channel; library entries are per channel.
- Never set locations by assumption; state the default if the user gave none.
- Never launch, and never call the Draft live or ready.
