---
name: microsoft-geo-and-url-suffix-setup
description: Use this skill when the user wants to set or fix where a Microsoft Ads (Bing) search campaign serves and how its clicks are tracked in Metadata. It reads current location targeting, delivery by country and UTM mappings, proposes countries, US states and country exclusions plus a Final URL Suffix that does not clash with Metadata's UTMs, and applies them only after approval. Trigger phrases include "set Bing locations", "Microsoft Ads geo targeting", "exclude countries on Bing", "add UTMs to Microsoft Ads", "final URL suffix Bing", "Bing is serving in the wrong country", "match Bing tracking to Google".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Microsoft Ads channel connected and enabled on the campaign for write steps.
---

# Microsoft geo and URL suffix setup

Sets the two Microsoft Ads search settings that are most often left wrong: **where the campaign serves** and **what is appended to every click URL**. New search campaigns default to the United States, so a global plan often runs US-only. Tracking breaks when the suffix and Metadata's UTM mapping both set the same key, or when a Google-only macro is copied to Bing. The output is a before → after table for each campaign and a receipt.

## Inputs

- **Required:** the campaign name(s).
- **Recommended:**
  - target countries, and US states if the plan is US-regional
  - countries to exclude
  - the UTM convention (default: Metadata's account UTM defaults)
- **Optional:**
  - "match Google", to copy the Google channel's geo and tracking
  - extra suffix parameters

## Step 0: Preflight

1. `get_current_date`: set the delivery window (last 30 complete days).
2. `get_account_details`: name the account.
3. `get_integrations_status`: check MICROSOFT_ADS. If it is not connected, say it is connected in the Metadata platform UI.
4. `get_credit_balance`: 5 credits per write.

## Step 1: Read targeting, delivery and tracking

5. `search_campaigns_by_names` (use `exact_match` rows), then `get_campaign_by_wizard_id`: confirm the MICROSOFT_ADS channel is enabled. Both write tools need an enabled channel.
6. `get_campaign_targeting_locations` with the campaign IDs. Read the Microsoft channel's countries and states and `summary.partial`. `exclusions.readable` is always false: never state what is or isn't excluded.
7. `demographic_country_stats` for the window (`fromMonth`/`toMonth`), with `channels` set to `MICROSOFT_ADS`: where the money was actually spent. This is delivery, not targeting. Use it only to spot spend outside the plan. The tool documents only FACEBOOK, LINKEDIN, GOOGLE_ADS and INSTAGRAM as `channels` values; if the rows are not split out for Microsoft, mark delivery by country not readable instead of using blended rows.
8. `get_account_utm_defaults` and `get_campaign_utms` for each campaign: the resolved UTM mapping per channel and its origin (campaign override, account default, platform default).
9. The current Final URL Suffix has **no read tool**. Ask the user for it from Advanced Settings, or mark it UNKNOWN. The write tool's `applied` field is the only read-back.

## Step 2: Design the settings

10. **Locations:** country names as the platform names them ("United States", "United Kingdom"; shorthand like "UK" resolves). US states only inside the United States. Exclusions are **country-level only**: to narrow within a country, target states instead of excluding them.
11. **Suffix:** `key=value` pairs joined by `&`. Allowed characters are letters, digits and `. _ ~ = & { } -`. Spaces and `[ ] ( ) # ?` must be percent-encoded. No leading `?`. Max 2,048.
12. Avoid double tracking. If the Metadata UTM mapping already sets `utm_source`, `utm_medium` or `utm_campaign`, leave those keys out of the suffix. Use the suffix only for extras, such as `utm_term={keyword}`.
13. Use Microsoft URL parameters such as `{keyword}`, `{MatchType}`, `{CampaignId}`, `{AdGroupId}`. Do not copy Google-only ValueTrack parameters (for example `{gclid}`) from the Google channel.
14. To change the UTM mapping itself, use `set_campaign_utms` with `channel: "MICROSOFT_ADS"` and platform tokens such as `NATIVE_CHANNEL_KEYWORD` or `CAMPAIGN_NAME`.

## Decision rules

| Finding | Verdict | Action |
|---|---|---|
| Microsoft targets only the United States, plan says otherwise | **FIX GEO** | Set countries |
| Over 10% of window spend in countries outside the plan | **FIX GEO** | Narrow countries, or exclude |
| Targeting matches plan, delivery matches | **MATCH** | None |
| `summary.partial` true or targeting unresolved | **UNCERTAIN** | Report; don't write until the user confirms the plan |
| Suffix and UTM mapping set the same key | **CONFLICT** | Drop the key from the suffix |
| UTM value is a placeholder (for example "UPDATE ME") or platform default on a tracked campaign | **FIX UTM** | `set_campaign_utms` |
| Suffix contains a Google-only macro or a disallowed character | **FIX SUFFIX** | Rewrite |
| No suffix and no specific UTM mapping | **SET** | Propose both |

## Confirmation gate

Show one preview per campaign:
- locations now → proposed: countries, states, excluded countries. Each list sent **replaces** that side; omitted lists stay as they are.
- suffix now (or UNKNOWN) → proposed, with each key explained
- UTM mapping now → proposed, if changing
- credits: 5 per call

Geo changes on a live campaign change where money is spent, so they get their own explicit yes. Saving UTMs on a launched Microsoft campaign triggers a live UTM push; say so. The user may approve geo, suffix and UTMs separately. Then:
1. `set_search_channel_locations` with `campaign_id`, `channel: "MICROSOFT_ADS"` and only the lists being changed. An unknown name is rejected, not skipped; fix it and resend.
2. `set_search_channel_final_url_suffix` with `channel: "MICROSOFT_ADS"` and the suffix (`""` clears it).
3. `set_campaign_utms` with `channel: "MICROSOFT_ADS"` and only the keys that change.

## Verify and receipt

- Read `applied` in each response: it echoes the resolved location names and the stored suffix.
- `get_campaign_targeting_locations` again for the Microsoft channel; `get_campaign_utms` again for the mapping.
- Receipt per campaign: setting, before → after, response status. Note that exclusions cannot be re-read.
- Undo: rerun the same tool with the before values from the receipt (`countries: []` clears to all locations; suffix `""` clears).

## Output

```
Account: <name> | Microsoft Ads | Delivery window: <start> to <end> | Currency: <cur>
Summary: N campaigns; G geo fixes, S suffix fixes, U UTM fixes, M MATCH.

| Campaign | Setting | Now | Proposed | Verdict |
Delivery outside plan: | Country | Spend | Share |
```

## Rules

- Always pass `channel: "MICROSOFT_ADS"`; geo and suffix are stored per channel.
- Never answer a targeting question from delivery data.
- Never claim an exclusion exists or doesn't.
- Never exclude a state; target states instead.
- Never set the same UTM key in both the suffix and the UTM mapping.
- Approval covers only the previewed settings.
