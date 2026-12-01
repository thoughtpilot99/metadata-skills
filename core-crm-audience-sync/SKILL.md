---
name: core-crm-audience-sync
description: Use this skill when the user wants their CRM or marketing automation segments turned into ad audiences in Metadata, such as Salesforce contact criteria or HubSpot and Marketo lists. It finds the usable sources, checks list size and readiness, chooses static or dynamic with the user, creates the audiences after approval, and sets a refresh plan. It also checks the default marketing automation destination list. Trigger phrases include "sync my Salesforce list to ads", "turn this HubSpot list into an audience", "Marketo list audience", "CRM audience", "retarget our open opportunities", "default MA list", "how often do audiences refresh".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with Salesforce, HubSpot or Marketo connected in Metadata.
---

# CRM audience sync

Turns segments that already live in the CRM or marketing automation tool into Metadata audiences. Each one gets the right refresh mode and a size check before it is trusted. The output is a source inventory with verdicts, the audiences created, and a refresh calendar. It is for the marketer who wants ads to follow the CRM instead of a CSV someone exported last quarter.

The trap: choosing STATIC because the source is a HubSpot "static list". The audience variant (STATIC snapshot vs DYNAMIC refresh) is a separate choice from the list type. Ask the user every time.

## Inputs

- **Required:** which segments to sync, by name or by purpose (for example "open opportunities", "customers", "webinar attendees").
- **Recommended:** the channel each audience is for, and whether it should follow CRM changes.
- **Optional:**
  - list type filter (SMART_LIST, STATIC_LIST, ACTIVE_LIST)
  - "Salesforce qualified criteria only"
  - "inventory only"

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: read `martech.crm` (SALESFORCE, HUBSPOT) and `martech.marketingAutomation` (HUBSPOT, PARDOT, ELOQUA, MARKETO). If the needed system is not connected, offer `connect_crm` (salesforce or hubspot only, with `acknowledge_data_access: true` only after the user asks to connect). Show the URL and wait for the user to confirm.
4. `get_credit_balance`: about 5 credits per audience.

## Step 1: Inventory sources

5. Salesforce: `list_salesforce_mixed_criteria` (pass `qualified: true` if asked). It returns id, name and description, with no contact count.
6. HubSpot or Marketo: `list_marketing_automation_lists` with `provider` and an optional `name`. Keep `library_list_id`, status, listType and objectsCount. A HubSpot list is usable only at status DONE, a Marketo list only at READY.
7. Pardot and Eloqua expose no library lists through this MCP. The workaround: export the list as CSV with the header `email,firstname,lastname,jobtitle,employeecompany,country,appleidfa,googleaid` and upload it with `upload_contact_list_csv_audience` (300 to 300,000 contacts). That audience is a snapshot, so put it on the re-upload calendar.
8. Check for existing copies: `list_audiences` with the segment name, and types SFDC_CONTACTS_STATIC, SFDC_CONTACTS_DYNAMIC, MA_CONTACTS_STATIC, MA_CONTACTS_DYNAMIC.

## Step 2: Destination list health

9. `get_default_ma_list`. Report the status:
   - AVAILABLE
   - NOT_CONFIGURED
   - PROVIDER_MISMATCH
   - DISCONNECTED
   - NOT_FOUND

   Anything but AVAILABLE means new campaign channels will not send leads to a list by default. To fix it, `search_ma_lists` with the user's list name, confirm the match, then `set_default_ma_list` with `list_id` set to the matched `listId`, behind its own approval. It is a snapshot: only channels created later copy it. Existing channels keep their own value, and duplicated campaigns keep the source's value.

## Decision rules

| Source condition | Verdict | Action |
|---|---|---|
| Membership changes weekly (opps, MQLs, customers, stage lists) | **SYNC DYNAMIC** | Recommend `variant: "DYNAMIC"`; create with the variant the user picks |
| One-off list (event attendees, a past campaign) | **SYNC STATIC** | Recommend `variant: "STATIC"`; create with the variant the user picks |
| objectsCount < 300 | **TOO SMALL** | Combine with a similar list, or use it only as an exclusion |
| objectsCount > 300,000 | **SPLIT** | Split by region or persona in the source tool |
| HubSpot not DONE, or Marketo not READY | **NOT READY** | Recheck later |
| A matching audience already exists | **REUSE** | Do not create a duplicate |

Size thresholds after matching (rules of thumb): LinkedIn reach under 10K or Meta under 50K means the audience suits retargeting or exclusion, not prospecting. Contact match rates on ad platforms are often well under the list size; judge the matched count, not the list count.

## Step 3: Create (gate)

10. After approval:
   - Salesforce: `create_salesforce_contacts_audience` with `name`, `criteria_id` and `variant`. If the result says `connected: false`, nothing was created.
   - HubSpot or Marketo: `create_marketing_automation_contacts_audience` with `custom_audience_name` (no "/"), `library_list_id`, `provider`, `variant` and `list_name`.
11. Both return a flow ID, not a ready audience. Do not attach the audience to a campaign in the same turn.

## Confirmation gate

Preview one row per audience:

| Source | List or criteria (ID) | Count | New audience name | Variant | Verdict | Credits |

A default MA list change is a separate preview: current → new list and provider. Approve all, some or none. One approval covers only the rows shown.

## Verify and receipt

- `list_audiences` with the new names: status (New or WaitingDataNodeCallback means still building) and contacts.
- Once built, `get_matched_audiences` per target channel for `matchCount` and `inactive`. An inactive row cannot be attached yet.
- Receipt: audience name, flow ID, type, variant, before (none) → after, and the build state. Report "creation queued" separately from "audience built" and from "matched on channel".
- How to undo: `archive_audience` with the audience ID once it exists. Revert a default MA list change with `set_default_ma_list` (`list_id` = the old ID), or `clear_default_ma_list`, behind approval.

## Refresh plan

- DYNAMIC audiences refresh as the source data changes. Review the counts monthly.
- STATIC and CSV audiences: re-sync on a set day (monthly for customers, after every event for attendee lists) and archive the old snapshot.
- Re-check `get_default_ma_list` after any CRM or MA reconnection.

## Output

```
Account: <name> | Date: <today> | CRM: <connected> | MA: <connected> | Default MA list: <status>
Summary: S sources reviewed; C to create (D dynamic, T static); R reuse; X too small or not ready.

| Source | Name | ID | Count | Verdict | Proposed audience | Variant |
Refresh calendar
| Audience | Variant | Next refresh or review date | Owner |
```

## Rules

- Never default STATIC or DYNAMIC; ask.
- Never invent a criteria ID, list ID or MA list ID.
- Never treat `search_ma_lists` results as audience sources; they are lead destination lists.
- Never report a flow ID as a ready audience.
- If the user said "inventory only", make no changes.
