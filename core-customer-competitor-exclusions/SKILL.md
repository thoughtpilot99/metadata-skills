---
name: core-customer-competitor-exclusions
description: Use this skill when the user wants to stop paying to show prospecting ads to existing customers and competitors in Metadata. It builds customer exclusion audiences from the CRM, a domain CSV or Spotlight journey data, builds a competitor exclusion from a domain list, then attaches both as exclusions to every live campaign, only after the user approves the list. Trigger phrases include "exclude our customers", "stop showing ads to competitors", "add exclusions to all campaigns", "suppress customers", "competitor exclusion list", "we are paying to reach our own customers".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Attaching exclusions needs the destructive scope on the API key. CRM-based customer audiences need Salesforce, HubSpot or Marketo connected.
---

# Customer and competitor exclusions

Builds two suppression audiences, customers and competitors, and attaches them to every live campaign as exclusions. The output is a coverage table that shows, campaign by campaign and channel by channel, what is now excluded, plus a receipt. It is for the demand gen lead who just found a customer clicking a "book a demo" ad.

What a senior operator checks first: which campaigns should *not* get the customer exclusion. Expansion, upsell and customer-marketing campaigns target customers on purpose. Ask before treating "every campaign" literally.

## Inputs

- **Required:** none to audit. To build: either a customer source (CRM segment, CSV of domains) or a competitor domain list.
- **Recommended:**
  - the names of campaigns that target customers on purpose (never excluded)
  - whether drafts should get the exclusions too (default: yes)
- **Optional:** channels to skip, "audit only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: note the connected channels and CRM.
4. `get_credit_balance`: about 5 credits per audience and 5 per campaign edit.

## Step 1: Find or build the exclusion audiences

5. Reuse first: `list_audiences` with the names "customer", "competitor" and "exclude".
6. Customers. Pick the best available source:
   - Salesforce: `list_salesforce_mixed_criteria`, pick the customers criteria, then `create_salesforce_contacts_audience` with `name`, `criteria_id` and `variant`. Recommend DYNAMIC so new customers drop out automatically, but ask: the tool says never to default the variant silently. It returns a flow ID, not a ready audience.
   - Spotlight journey (LinkedIn only, account level): `list_segments` for a closed-won segment, then `create_audience_from_segment` with `segment_id`, `name`, `lookback_window` (365 to keep older wins) and `audience_type: "accounts"`.
   - CSV of customer domains: `upload_account_list_csv_audience` with `companies` (name → website) or `companies_source_csv_url` (header `companyname,companywebsite`).
7. Competitors: `upload_account_list_csv_audience` with the competitor domains. Include parent and regional domains.
   Steps 6 and 7 create audiences: preview each (source, name, row count, credits) and get approval before calling, separately from the campaign-edit gate below.
8. Matching is asynchronous. `get_matched_audiences` per channel (LINKEDIN, FACEBOOK, INSTAGRAM, GOOGLE_ADS, REDDIT) and read `inactive` and `matchCount`. An inactive audience cannot be attached yet.

## Step 2: Map live campaigns

9. `list_wizard_campaigns` with `status: "Launched"`, `experiment_statuses: "Active,WithoutSpend"` and `visibility: "VISIBLE"`, paged. If drafts are in scope, make a second call with only `status: "Draft"` (the experiment filter does not apply to drafts).
10. For each campaign, `get_campaign_by_wizard_id`. Record the enabled channels, the structure (Precision or Native), and the existing `groupsExclude` names, so nothing already excluded is added twice.

## Decision rules

| Campaign and channel condition | Verdict | Action |
|---|---|---|
| Prospecting campaign, Precision structure, channel LinkedIn, Facebook, Instagram or Reddit, audience active on that channel | **ADD** | Attach both exclusions |
| Google Ads channel, audience active on GOOGLE_ADS | **ADD** | Attach. Third-party and account-list audiences often are not; then SKIP |
| Exclusion already in `groupsExclude` | **DONE** | No change |
| Campaign named by the user as customer-targeted | **KEEP OPEN** | Competitor exclusion only |
| Audience inactive on that channel | **WAIT** | Recheck after matching |
| Microsoft Ads channel | **MANUAL** | This tool has no Microsoft block; do it in the Metadata UI |
| Native (Channel First) campaign | **MANUAL** | Needs per-container edits; list it for the UI |

Notes:
- A customer list under 300 matched accounts still works as an exclusion. Exclusions have no minimum worth worrying about.
- Expect reach and spend to drop slightly on campaigns that were hitting customers. That spend was wasted.

## Confirmation gate

Preview one row per campaign and channel:

| Campaign ID | Name | Status | Channel | Exclusions to add | Already excluded | Verdict |

Add the total number of edits and the credits. Approve all, some (by campaign ID) or none. Then, per approved campaign:
1. `add_and_edit_campaign_elements` with a partial `campaign_data` payload only: `campaignId`, plus each approved channel block (`linkedin`, `facebook`, `instagram`, `google`, `reddit`) holding only `exclude_audiences` (a list of audience names). Never send name, dates, offers or other fields; `offers` would replace the channel's offers. Only include blocks for channels already enabled on the campaign: the tool enables any channel included in the payload.
2. Read `added_summary` and `errors`. A partial failure does not roll back the rest.

This tool only edits Precision campaigns. A Native campaign returns an error naming the native tool; report it as MANUAL.

## Verify and receipt

- `get_campaign_by_wizard_id` again: confirm each exclusion now appears in `groupsExclude`, and that dates, offers and enabled channels are unchanged.
- State plainly: saved in Metadata is not the same as applied on the ad platform. For launched campaigns, check delivery in the platform after the next sync.
- Receipt per campaign and channel: exclusions before → after.
- How to undo: `remove_audiences_from_campaign` with `campaign_id` and `channel_audiences`. The tool does not say whether it removes exclusion groups, so verify with a re-read. If it did not, remove them in the Metadata UI.

## Output

```
Account: <name> | Date: <today>
Exclusion audiences: Customers <name, ID, source, matched> | Competitors <name, ID, matched>
Summary: C campaigns checked; A channel edits to add; D already done; M manual; W waiting.

| Campaign ID | Name | Status | Channel | Customers excluded | Competitors excluded | Verdict |
```

Then the gate, and after approval the receipt.

## Rules

- Never exclude customers from a campaign the user named as customer-targeted.
- Never send anything but `campaignId` and `exclude_audiences` in the edit payload.
- Never attach an inactive audience, or pass a target group where an audience name is expected.
- Never claim Microsoft Ads or Native campaigns are covered.
- If the user said "audit only", skip the gate and make no changes.
