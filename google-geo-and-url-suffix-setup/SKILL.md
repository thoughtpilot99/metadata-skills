---
name: google-geo-and-url-suffix-setup
description: Use this skill when the user wants to check or set where their Google Ads search campaigns serve and how their clicks are tagged in Metadata. It reads each campaign's targeted countries and states, catches the silent United States default, sets countries, states and country exclusions, checks UTM mappings for consistency and placeholders, and sets the final URL suffix with valid characters, each change after approval. Trigger phrases include "set Google locations", "target Canada and the UK", "exclude a country", "where do our Google campaigns run", "set the final URL suffix", "fix our Google UTMs", "check UTM consistency".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Changes apply to the campaign's GOOGLE_ADS channel; a live campaign needs the channel connected.
---

# Google geo and URL suffix setup

Two settings that are easy to get wrong and expensive to discover late. New search campaigns default to **United States** when no location is set, so a global or EMEA campaign can quietly serve only in the US. And a final URL suffix that disagrees with the account's UTM mapping splits reporting or duplicates parameters. This skill reads both, fixes them behind approval, and leaves a receipt.

## Inputs

- **Required:** none for a check. For a change: the campaigns and the countries or suffix wanted.
- **Recommended:** the countries the business sells in, the UTM convention the team uses in its analytics.
- **Optional:** US states, countries to exclude, "report only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Google Ads status. If disconnected and a campaign is live, offer `connect_channel` with `channel` google and `acknowledge_data_access` true (only once the user asks to connect) before changing it.
4. `get_credit_balance` if changes are likely.

## Step 1: Read targeting

5. Find campaigns: `list_wizard_campaigns` with `status` "Launched,Draft" and `size` 100, or `search_campaigns_by_names` (check `exact_match`).
6. `get_campaign_targeting_locations` with `campaign_ids` (or `max_campaigns` 100 to scan). For each Google channel read `targeting.countries`, `states` and `resolved`.
7. Read the result honestly:
   - `exclusions.readable` is always false. Never say a campaign excludes, or does not exclude, a country.
   - `summary.partial` true means the answer is incomplete. Say so.
   - If `limitations` mentions truncation, re-run with more campaigns before saying "none".
   - Never answer a targeting question from delivery data such as `demographic_country_stats`.
8. Presence versus "presence or interest" targeting is not exposed by any tool. Mark it MISSING and tell the user to check it in Google Ads (presence only is the safer B2B choice).

## Step 2: Read tracking

9. `get_account_utm_defaults` once: the baseline every channel inherits.
10. `get_campaign_utms` per campaign. For the GOOGLE_ADS channel, read each value and its origin. An empty stored mapping means inherited, never "no UTMs".
11. `get_campaign_by_wizard_id` and look for the Google channel's final URL suffix. If the payload does not show it, say the current suffix is not readable through the MCP and that setting one replaces whatever is there.

## Step 3: Consistency check

12. Compare Google campaigns with each other: same utm_source and utm_medium values, a campaign identifier in utm_campaign, no UPDATE ME placeholder.
13. Check the suffix against the UTM mapping. If both set the same utm key, the URL can carry it twice and analytics may read the wrong one. Pick one owner per key.
14. A good suffix uses Google ValueTrack tokens so each click is traceable: `utm_source=google&utm_medium=cpc&utm_campaign={campaignid}&utm_term={keyword}&utm_content={creative}`. Allowed characters: letters, digits, `. _ ~ = & { } -` and percent-encoded sequences. Spaces and `[ ] ( ) # ?` must be percent-encoded. Maximum 2,048 characters.

## Decision rules

| Finding | Verdict | Action |
|---|---|---|
| US-only target on a campaign meant for other markets | **FIX GEO** | Set the intended countries |
| Countries match the selling markets | **OK** | No change |
| Countries empty (all locations) on a B2B campaign | **NARROW** | Set countries explicitly |
| `resolved` false or `partial` true | **UNREADABLE** | Report; do not guess |
| UTM value is the UPDATE ME placeholder | **FIX UTM** | Set a real value (Metadata UI or `set_campaign_utms`) |
| Different source or medium across Google campaigns | **INCONSISTENT** | Align to one convention |
| Suffix and UTM mapping set the same key | **CONFLICT** | Keep one owner per key |
| Suffix missing on a campaign the team tracks by URL | **SET SUFFIX** | Set the agreed suffix |

## Confirmation gate

Preview each change before any call:
- **Locations:** campaign name and ID, current countries and states, new countries, states and excluded countries. Each list **replaces** that side of the targeting; an omitted list is left alone; `countries` [] means all locations. Exclusions are country-level only; to narrow inside the US, target states instead. Call `set_search_channel_locations` with `campaign_id`, `channel` GOOGLE_ADS and only the lists that change.
- **Suffix:** campaign name and ID, current suffix (or "not readable"), the new suffix with every key explained. Call `set_search_channel_final_url_suffix` with `campaign_id`, `channel` GOOGLE_ADS and `final_url_suffix` ("" clears it).
- **UTM mapping:** `set_campaign_utms` edits one campaign channel's mapping; preview each key, current and new value.

Geo changes on a live campaign change where money is spent; give them their own approval, apart from tracking changes. One approval covers only the previewed campaigns.

## Verify and receipt

- Locations: the response `applied` echoes resolved names; then `get_campaign_targeting_locations` for the same IDs. An unrecognised name is rejected, not skipped: report it.
- Suffix: the response `applied.final_url_suffix`; compare character for character.
- UTMs: `get_campaign_utms` again; show before and after with origin.
- Undo: call the same tool with the old values from the receipt, after its own approval.

## Output

```
Account: <name> | Google campaigns checked: <n>
Summary: <g> FIX GEO, <s> SET SUFFIX, <u> FIX UTM or INCONSISTENT, <c> CONFLICT, <x> UNREADABLE.

| Campaign | ID | Status | Countries | States | Verdict |
| Campaign | utm_source | utm_medium | utm_campaign | Origin | Suffix | Verdict |
```

## Rules

- Never assume the United States default is intended.
- Never claim what a campaign excludes; exclusions cannot be read.
- Never send a suffix with characters outside the allowed set.
- Never report "no UTMs"; report the inherited value and its origin.
- Never use a Microsoft channel value for Google or the reverse.
