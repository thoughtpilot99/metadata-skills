---
name: microsoft-linkedin-profile-targeting-plan
description: Use this skill when the user wants to use Microsoft Ads (Bing) LinkedIn profile targeting (company, industry, job function) to focus B2B search spend in Metadata. It turns the ICP into a targeting and bid adjustment plan, says plainly that the Metadata MCP cannot set LinkedIn profile targeting, gives exact manual steps for Microsoft Advertising, and does the part the MCP can do: build a firmographic audience and attach it to a Draft Microsoft search campaign after approval. Trigger phrases include "LinkedIn targeting on Bing", "Microsoft Ads company targeting", "target job functions on Bing", "B2B targeting Microsoft search", "LinkedIn profile targeting", "bid up for our ICP on Bing", "industry targeting Microsoft Ads".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Microsoft Ads channel connected for audience matching and performance data. LinkedIn profile targeting itself is set in Microsoft Advertising, outside the MCP.
---

# Microsoft LinkedIn profile targeting plan

Microsoft Ads can target or bid on searchers by their LinkedIn profile: **company, industry and job function**. No other search engine offers this, and it is the best B2B lever on Bing. This skill builds the plan: which values, which mode, what bid adjustment, and how to measure it.

**What the MCP cannot do:** no Metadata MCP tool reads or sets Microsoft LinkedIn profile targeting. `create_target_group`, `search_target_group_criteria` and `estimate_target_group` work for LinkedIn (and Reddit) campaigns only, and the Microsoft blocks of the campaign tools accept keywords, audiences, target groups and offers, with no profile-targeting field. So the profile targeting itself is applied by hand in Microsoft Advertising. The skill gives exact steps and uses the MCP for the parts it supports: a firmographic audience on the Microsoft channel and the measurement.

## Inputs

- **Required:** the ICP: industries, job functions, and company size or a named-account list.
- **Recommended:**
  - the Microsoft campaign(s) to apply it to
  - target CPL
- **Optional:**
  - up to 50 priority company names
  - functions to exclude (for example students, HR for a non-HR product)

## Step 0: Preflight

1. `get_current_date`: set a 30-day baseline window ending yesterday.
2. `get_account_details`: name the account.
3. `get_integrations_status`: check MICROSOFT_ADS. If it is not connected, say it is connected in the Metadata platform UI; audiences only reach connected channels.
4. `get_credit_balance` if an audience will be created.

## Step 1: Baseline

5. `search_campaigns_by_names`, then `get_campaign_by_wizard_id`: Microsoft channel structure (native or Precision), status (Draft or launched), current audiences.
6. `experiment_performance_stats` with `channels: ["MICROSOFT_ADS"]` and `campaignName`, for the window: spend, clicks, conversions, CPL. This is the before number.
7. `list_target_groups`: note that groups listed are LINKEDIN or REDDIT. Never attach a LinkedIn target group to the Microsoft channel.

## Step 2: Build the plan

8. Map the ICP to Microsoft's three profile dimensions:
   - **Company:** named accounts (match by company name in the UI picker)
   - **Industry:** 3 to 8 industries
   - **Job function:** 2 to 5 functions
9. Choose the mode per dimension:
   - **Bid only** (default): ads still show to everyone, with higher bids for ICP profiles. Keeps search volume.
   - **Target and bid**: ads show only to matching profiles. Only for broad, expensive keywords where off-ICP clicks are clearly wasting money.
10. Set starting bid adjustments (rules of thumb, not Metadata guarantees): company list +30% to +50%, core job functions +20% to +30%, core industries +10% to +20%. Microsoft applies stacked adjustments together, so keep the total modest. Move each by 20% or less per change, at most every 3 to 5 days.

## Step 3: What the MCP can do

11. Size a firmographic proxy with `create_firmographic_audience` and `estimate_only: true`: `industries`, `employees`, `job_function_include_ids`, `seniority_include_ids`, `location_country_ids`. The name must be 50 characters or fewer. This is a Metadata audience, **not** Microsoft's LinkedIn profile targeting.
12. After approval, create it with `create_firmographic_audience`. Then check it is live on Microsoft with `get_matched_audiences`, `channel: "MICROSOFT_ADS"`, `type: ["FIRMOGRAPHIC_INCLUDE"]`. A row with `inactive: true` is not attachable yet.
13. Attach to a **Draft native** campaign with `add_and_edit_native_campaign_elements`, as a new `microsoft.containers` entry with `audience`, `keywords` and `ad_offers`. Search containers may layer an audience on keywords. Launched or Precision campaigns: there is no tool for this; attach in the Metadata UI.

## Decision rules

| Condition (after 14+ days) | Verdict | Action |
|---|---|---|
| ICP segment CPL at or under target, 5+ conversions | **RAISE** | +10% to +20% adjustment |
| ICP segment CPL within 1.5× target | **HOLD** | No change |
| ICP segment CPL over 2× target, 5+ conversions | **LOWER** | Cut the adjustment by half |
| Under 50 clicks or 5 conversions | **WAIT** | LOW CONFIDENCE; no change |
| Target and bid cut impressions over 70% with no CPL gain | **REVERT** | Switch back to Bid only |

## Confirmation gate

Show one preview of MCP writes only:
- the audience name, criteria, and estimated companies and contacts
- the campaign and container it will attach to, with its keywords, ad ID and offer ID
- credits: 5 to create the audience, 5 to attach

Ask for approval of each write separately. Attaching an audience changes who the campaign serves, so it needs its own yes. The manual Microsoft steps are the user's to run; never report them as done.

## Manual steps in Microsoft Advertising

1. Sign in, open **Campaigns**, then select the campaign or ad group.
2. Open the demographics or targeting settings and find the **Company**, **Industry** and **Job function** options. Labels differ slightly by interface version.
3. Add each value from the plan, choose **Bid only** or **Target and bid**, and enter the bid adjustment.
4. Save, then note the date. LinkedIn profile targeting is offered only in some markets; if the options are missing, the campaign's market does not support it.
5. Edits made directly in Microsoft Advertising sit outside Metadata. Recheck them after any Metadata publish or Google import.

## Verify and receipt

- `get_matched_audiences` and `get_campaign_by_wizard_id`: confirm the audience exists and is attached to the Microsoft channel.
- Receipt: audience ID and name, campaign ID, container, status. Manual steps listed as "pending user".
- After 14 days: `performance_metrics` with `endpoint: "customAudience"`, `channels: ["MICROSOFT_ADS"]` and `customAudienceName` to judge the audience. Profile-level results are read in Microsoft Advertising's demographics report.
- Undo: `remove_audiences_from_campaign` with `channel_audiences` keyed `MICROSOFT_ADS` for the attachment; set the Microsoft adjustments back to 0% by hand.

## Output

```
Account: <name> | Microsoft Ads | Baseline: <start> to <end>, CPL $<x> (USD)
Summary: Plan for N campaigns; MCP actions: <audience built/attached or none>; manual steps: M.

| Dimension | Values | Mode | Bid adjustment | Why |
MCP-supported actions: | Action | Tool | Status |
Manual steps: <numbered list>
```

## Rules

- Never claim the MCP set LinkedIn profile targeting; it cannot.
- Never attach a LinkedIn target group to the Microsoft channel.
- Default to Bid only; Target and bid needs a stated reason.
- Never change adjustments by more than 20% at a time.
- Approval covers only the previewed write.
