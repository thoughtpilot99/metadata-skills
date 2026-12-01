---
name: core-abm-tiered-launch
description: Use this skill when the user has a tiered target account list (Best, Good, Maybe, for example a target-accounts.csv) and wants it turned into ABM audiences and draft campaigns in Metadata. It uploads one account list audience per tier, checks match rates and reach, splits the budget by tier weight, and builds one draft campaign per tier. It never launches. Trigger phrases include "build ABM campaigns from this list", "upload my target accounts by tier", "tiered ABM", "Best Good Maybe accounts", "account list to campaign", "set up ABM on LinkedIn".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected for the draft campaigns.
---

# ABM tiered launch

Turns a tiered account list into three matched audiences and three Draft campaigns, with more money behind the accounts that matter most. The output is a sizing table, a budget split and the draft campaign links, ready for a human to review and launch. It is for the ABM marketer who has the list but not the hours to build it.

The trap: treating the uploaded row count as the audience. Matching runs after the upload (the upload tool says so), and as a rule of thumb LinkedIn delivery suffers below about 300 matched accounts. Size every tier from the final matched count, never from the CSV.

## Inputs

- **Required:**
  - the account list with a tier column (Best, Good, Maybe) and a website column; a company name is optional
  - a total daily budget in USD
- **Recommended:**
  - persona filters (seniority and job function IDs, for example 3 Director, 4 VP, 5 CXO)
  - target countries (default United States, ID 229)
  - existing ad IDs and offer IDs for LinkedIn
- **Optional:**
  - campaign goal (default Lead Gen)
  - budget group name (default: ask, never invent)
  - start and end dates (default: start tomorrow, run 90 days)
  - extra channels (Facebook, Instagram)

Ask once, in one message, for whatever is missing among budget, ads, offers and budget group.

## Step 0: Preflight

1. `get_current_date`: dates and names.
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: stop if LinkedIn is not connected or shows connectionPending.
4. `get_credit_balance`: 3 uploads at about 5 credits each and 3 campaigns at about 10 each.

## Step 1: Prepare the tiers

5. Parse the file. Normalise websites to bare domains; drop duplicates (keep the highest tier) and rows with no website. Count accounts per tier.
6. Check existing lists to avoid a second copy: `get_abm_account_lists` with the filename, and `list_audiences` with the planned name.

## Step 2: Upload one audience per tier (gate 1)

7. After gate 1, `upload_account_list_csv_audience` per tier:
   - `audience_name`: for example "ABM_Best_2026-12" (under 50 characters)
   - `companies`: an inline map of name to website for that tier only. A single attached CSV cannot be split by URL, so for tiers over about 2,000 rows, ask for one CSV per tier with the header exactly `companyname,companywebsite` and pass `companies_source_csv_url`.
   - the persona filters: `seniority_include_ids`, `job_function_include_ids`, `location_country_ids`
8. Report `companies_count` and any `dropped_without_website` rows. These are submitted rows, not the final size.

## Step 3: Size each tier

9. Matching is asynchronous. `get_deep_audience_details` with the three IDs; quote `companies_summary` (list_companies once final, dropped_by_matching). If status is still matching, say so and recheck later.
10. `get_matched_audiences` with `channel: "LINKEDIN"` and `type: ["FIRMOGRAPHIC_INCLUDE"]`. Copy `mdAudienceId`, `matchCount` and `inactive` for each tier. An inactive row cannot be attached yet.
11. `estimate_target_group` with `channel: "LINKEDIN"`: include block 1 is the location (NATIVE_LOCATION, isModifiable false, IDs from `search_target_group_criteria`), and block 2 holds the tier audience. Read `matchCount` and `isMatchCountTooSmall`.

## Decision rules

The 300-account, 10K-reach and 60% match-rate lines are rules of thumb, not Metadata limits.

| Tier result | Verdict | Action |
|---|---|---|
| Matched accounts ≥ 300 and LinkedIn reach ≥ 10K | **GO** | Build the draft |
| Matched accounts < 300 | **MERGE** | Fold into the next tier down, or widen persona filters |
| Reach < 10K with ≥ 300 accounts | **WIDEN** | Drop one seniority filter or add a job function |
| Match rate < 60% (matched ÷ submitted) | **CLEAN LIST** | Check domains (parent vs regional sites), re-upload |
| Still matching or inactive | **WAIT** | Recheck before building |

Budget split, by weight per account (Best 3, Good 1.5, Maybe 0.5):
- tier daily budget = total × (weight × matched accounts) ÷ the sum of (weight × matched accounts) over all tiers
- Example: 100 Best, 300 Good and 600 Maybe accounts with $300/day give weights 300, 450 and 300. That is $85.71, $128.57 and $85.71 per day.
- Each channel needs at least $10/day. If a tier falls below $10, merge it.

## Step 4: Draft one campaign per tier (gate 2)

12. Verify assets. `get_offer` with each `offer_id`: Lead Gen offers must be channel-locked to LINKEDIN, and a Lead Gen campaign takes no Landing Page offers. Then `list_budget_groups`: the budget group must exist.
13. After gate 2, `create_campaign` per GO tier with `campaign_data`:
   - `campaignType`, `name` (for example "ABM_Best_LI_2026-12"), `startDate`, `endDate`, `budgetGroup`
   - `linkedin`: `audiences` set to the tier audience name, `ads` as `{"list": [ids]}`, `offers`, and `dailyBudget` from the split
   This is Precision Optimization (1×1×1): each audience × ad × offer is its own experiment, so 4 ads and 2 offers make 8 experiments per tier. Say so.
14. If `refusal` is name_taken, add a suffix and retry once. If `success=false` with `errors`, the shell may exist: report it and offer cleanup.

## Confirmation gate

- **Gate 1 (uploads):** a table of tier, audience name, rows, persona filters, countries and credits. Approve all, some or none.
- **Gate 2 (drafts):** a table of tier, campaign name, audience, ad IDs, offer IDs, experiments, daily budget, dates, budget group and credits. Add: "Creates Draft campaigns only. Nothing spends until someone launches them."

One approval covers only that gate.

## Verify and receipt

- `get_campaign_by_wizard_id` for each new campaign: show status Draft, audience, daily budget per channel, experiment count and the campaign URL.
- Receipt: audience IDs, campaign IDs, before (none) → after.
- How to undo: archive a draft with `archive_campaigns`, or an audience with `archive_audience`. Each needs its own approval.
- Next step for a human: run `check_campaign_launch_readiness`, then launch. Launching is not part of this skill.

## Output

```
Account: <name> | Date: <today> | Total budget: $<X>/day (USD)
Summary: 3 tiers, A accounts submitted, M matched; drafts built for <tiers>.

| Tier | Submitted | Matched | Match rate | LI reach | Verdict | Daily budget | Audience ID | Campaign ID |
```

## Rules

- Never launch, and never pass `confirm_budget_impact`.
- Never report submitted rows as audience size.
- Never invent a budget group, offer ID or ad ID.
- Never reuse a Lead Gen offer across channels.
- Never put a target group ID where an audience is expected.
