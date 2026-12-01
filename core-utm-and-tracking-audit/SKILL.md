---
name: core-utm-and-tracking-audit
description: Use this skill when the user wants to check that every Metadata campaign tags its traffic correctly. It compares each campaign channel's resolved UTMs with the account defaults, finds UPDATE ME placeholders, wrong sources and inconsistent values, traces a UTM value seen in analytics or the CRM back to the campaigns that send it, and fixes campaign UTMs only after the user approves each batch. Trigger phrases include "audit our UTMs", "check tracking parameters", "which campaigns still say UPDATE ME", "fix the UTMs", "where does this utm_campaign come from", "UTM consistency check", "our attribution looks wrong".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Fixes need the destructive scope on the API key because set_campaign_utms is a write.
---

# UTM and tracking audit

Audits the UTM mapping of every campaign channel in a Metadata account, ranks the defects by how much live traffic they corrupt, and fixes them behind an approval. The output is a defect table, a trace answer when the user asked "where does this value come from", and a receipt for every change.

The trap an average operator falls into: reading an empty stored mapping as "no UTMs". In Metadata, UTMs are inherited, never blank. A channel with nothing stored tracks with the account defaults, or with the Metadata platform default when the account set nothing. Always report the resolved value and its origin.

## Inputs

- **Required:** none. Default: every visible Launched and Draft campaign.
- **Recommended:** the house standard, for example `utm_source` per channel and `utm_medium` = paid-social or cpc. Without one, the account defaults are the standard.
- **Optional:**
  - a UTM value to trace (at least 3 characters)
  - include Finished campaigns (report only, never fixed)
  - "report only", which skips the fix step

## Step 0: Preflight

1. `get_current_date`: date every finding.
2. `get_account_details`: name the effective account in your first line.
3. `get_integrations_status`: a disconnected channel sends no traffic, so rank its defects last.
4. `get_credit_balance`: only if fixes are likely. Each fix call costs about 5 credits.

## Step 1: Baseline

5. `get_account_utm_defaults` (no parameters). Record, per channel, the origin (account_default or platform_default) and the values. Flag any default that still holds a placeholder. Note that the account defaults are read-only here: they are edited in the Metadata UI, never through this MCP.

## Step 2: Fast sweeps

6. `search_campaigns_by_utm_value` with `utm_value: "UPDATE ME"`, `visibility: "VISIBLE"`, `size: 200`. Page until the rows cover `totalElements`. The match runs on effective (post-inheritance) values, so a campaign that inherits a bad default is returned too, which is correct.
7. Repeat for any known-bad value the user names (for example "test" or "facebook" on LinkedIn).
8. Trace mode: run the user's value through the same tool, then call `get_campaign_utms` on each hit, because the rows do not say which key matched. Never answer a UTM question from campaign names: names do not contain UTM values and a name search gives a confident wrong "nothing found". If the tool errors, say you cannot check.

## Step 3: Full inventory

9. `list_wizard_campaigns` with `status: "Launched,Draft"` and `visibility: "VISIBLE"`, `size: 200`, sorted by `spent` descending. Page through.
10. `get_campaign_utms` for each campaign ID (the wizard `id`, not an experiment ID). Launched campaigns first. Keep per channel and key: value, origin, `same_as_default`, `placeholder`.
11. Read dynamic tokens correctly: AD_CHANNEL, CAMPAIGN_NAME, AD_NAME and similar are resolved by the platform, not literal text. AD_NAME is the ad group name where one exists.
12. For Google Ads and Microsoft Ads, also read the campaign payload with `get_campaign_by_wizard_id` and look for a Final URL Suffix that repeats or contradicts the channel UTMs. If the payload does not show the suffix, write "not reported".

## Decision rules

| Finding (per campaign channel) | Verdict | Action |
|---|---|---|
| Any key with `placeholder: true` | **PLACEHOLDER** | Fix first; Launched before Draft |
| `utm_source` or `utm_medium` names the wrong channel (Facebook text on a LinkedIn channel) | **MISMATCH** | Fix to the standard |
| Same channel, same key, 2+ different literal values across campaigns | **INCONSISTENT** | Ask which value is the standard, then fix the outliers |
| `utm_campaign` or `utm_content` is literal text shared by 3+ campaigns | **UNSPLITTABLE** | Suggest CAMPAIGN_NAME or AD_NAME tokens |
| Search channel suffix sets a UTM key that the channel mapping also sets | **DOUBLE-TAG** | Keep one source; clear the other |
| Origin account_default or platform_default, values match the standard | **OK (inherited)** | None |
| Origin campaign_override, values match the standard | **OK (override)** | None |

Notes:
- A campaign that stores a mapping identical to the default is reported as inherited. The platform cannot tell those apart, so say so instead of claiming there is no override.
- Rank fixes by spend over the last 30 days: a defect on a campaign that spends nothing is cosmetic.
- Finished campaigns are report only. Changing them can queue a refresh of old lead UTMs.

## Confirmation gate

Show one preview table before any write:

| Campaign ID | Name | Status | Channel | Key | Current (origin) | New | Verdict |

Add: number of calls, estimated credits (about 5 each), and the timing note below. Ask the user to approve all rows, some (by campaign ID and channel), or none.

Then, for each approved campaign channel:
1. Re-read with `get_campaign_utms` and stop if the current value changed since the preview.
2. `set_campaign_utms` with `campaign_id`, `channel` and only the keys that change in `utms`. Omitted keys keep their value; an empty string clears a key. `metadata_cid` is reserved and refused. Call once per channel.
3. For a DOUBLE-TAG on search, `set_search_channel_final_url_suffix` with `campaign_id`, `channel` (GOOGLE_ADS or MICROSOFT_ADS) and `final_url_suffix` set to the approved suffix string (allowed characters only, `""` clears it). This is a separate approval line.

Timing to state in the preview: new server-resolved leads use the saved mapping at once. Ad click URLs change on the next campaign publish for launched campaigns, except Microsoft Ads, where saving a launched campaign pushes the UTMs live. Saving a launched campaign can queue a refresh of existing lead UTMs. One approval covers only the rows shown.

## Verify and receipt

- Re-read each changed campaign with `get_campaign_utms` and show key, before, after and origin.
- Report the saved mapping and the live ad URLs as separate states. Never say "fixed in the CRM": lead values and ingestion timing must be checked there.
- How to undo: call `set_campaign_utms` again with the before values from this receipt. Clearing a key only returns it to inheritance when the whole channel mapping becomes empty.
- List partial failures plainly with the server's message.

## Output

```
Account: <name> | Audited: <date> | Campaigns: N (L launched, D draft) | Standard: <house standard or account defaults>
Summary: P PLACEHOLDER, M MISMATCH, I INCONSISTENT, U UNSPLITTABLE, T DOUBLE-TAG, K OK.

Account defaults
| Channel | Origin | utm_source | utm_medium | utm_campaign | utm_content | utm_term |

Defects (sorted by 30-day spend, USD)
| Campaign ID | Name | Status | Channel | Key | Value | Origin | Verdict | Spend 30d |

Trace: "<value>" found in N campaigns
| Campaign ID | Name | Channel | Key | Value |
```

Then the confirmation gate, and after approval the receipt.

## Rules

- Never report "no UTMs configured" from an empty stored field. Report the resolved value and its origin.
- Never search campaign names to answer a UTM question.
- Never edit account defaults; say they live in the Metadata UI.
- Never write to a Finished campaign, or to any campaign channel the user did not approve in this conversation.
- Never call a change live on the ad platform until the campaign has been published again (Microsoft Ads excepted).
- If the user said "report only", skip the gate and make no changes.
