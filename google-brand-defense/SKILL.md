---
name: google-brand-defense
description: Use this skill when the user wants to protect their brand searches on Google Ads in Metadata. It measures brand keyword spend, CPC and conversions, finds brand queries leaking into non-brand campaigns and comparison queries where competitors show up next to the brand, keeps brand isolated with a brand-terms negative list on non-brand campaigns, builds a brand campaign as a Draft when none exists, and guards the brand budget so it neither starves nor overspends. Trigger phrases include "protect our brand on Google", "brand campaign", "competitors bidding on our name", "brand defense", "are we paying for our own brand", "brand search leaking".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the GOOGLE_ADS channel connected for live data and write steps.
---

# Google brand defense

Brand search is the cheapest, highest-intent traffic an account has, and it is easy to get wrong in two directions: no brand campaign lets competitors take your name, while brand mixed into non-brand campaigns hides how weak non-brand really is. This skill finds where brand traffic goes, isolates it, and keeps its budget in proportion. The output is a brand health table, a list of leaks and comparison queries, and receipts for each approved change.

## Inputs

- **Required:** none. Default brand terms: the account name, the domain stem and their common misspellings. Default window: last 30 complete days, compared with the 30 before.
- **Recommended:** the full list of brand and product names, main competitors' names.
- **Optional:** a brand daily budget ceiling, countries.

## Step 0: Preflight

1. `get_current_date`: compute both windows.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Google Ads must be connected. If not, offer `connect_channel` with `channel` google and `acknowledge_data_access` true (only once the user asks to connect).
4. `get_credit_balance` if writes are likely.

## Step 1: Brand keyword health

5. `experiments_keywords_stats` for each window, `size` 10000, `sort` `spend,desc`. Tag brand rows (text contains a brand term). Per window: spend, clicks, CPC, conversions, CPL, and which experiments carry them.
6. A rise in brand CPC of 30% or more with stable volume is the best signal the MCP gives of competitors bidding on your name. The MCP has no auction insights or impression share; say so and point the user to Google Ads Auction Insights for the names.

## Step 2: Leaks and comparison queries

7. `list_search_terms` with `channel` GOOGLE_ADS, `searchTerm` set to each brand term, the window, `sort` `spent,desc`, `size` 100, every page.
8. **Leak:** a brand query served by a non-brand experiment. It makes non-brand look better than it is.
9. **Comparison:** a query with your brand plus a competitor name or words like "vs", "alternative", "pricing", "reviews". These are buyers deciding; you want to own them with your own page.
10. **Intrusion check:** run `list_search_terms` with `searchTerm` set to each competitor name too. A brand campaign catching competitor queries is drift; those belong in a conquest campaign (`google-competitor-conquest`).

## Step 3: Structure and budget

11. `search_campaigns_by_names` for the brand campaign (check `exact_match`). Read its negative lists, keywords and match types from `payload`.
12. `list_negative_keywords_list` and `get_negative_keywords_list_details` to find a brand-terms list and see where it is attached.
13. `search_experiments` with the brand campaign name for daily budgets and spend.

## Decision rules

| Condition (window) | Verdict | Action |
|---|---|---|
| No brand campaign and brand queries exist | **BUILD** | Draft brand campaign: EXACT and PHRASE brand keywords, brand RSA, Landing Page offer |
| Brand queries served by non-brand experiments | **ISOLATE** | Brand-terms list (EXACT and PHRASE) on non-brand live campaigns |
| Brand CPC up 30%+ with stable clicks | **PRESSURE** | Make sure brand is not budget-limited; refresh brand RSA and sitelinks |
| Brand experiment spends its full daily budget most days | **UNDERFUNDED** | Raise daily budget up to 20% |
| Brand over 40% of Google spend | **OVERWEIGHT** | Check whether non-brand is starved; do not cut brand below demand |
| Comparison queries with spend and no own page | **CONTENT GAP** | Suggest a comparison landing page |
| Healthy, isolated, stable CPC | **OK** | No change |

Brand keywords should not run BROAD: broad brand matches drift into competitor and generic queries.

## Confirmation gate

Each change is its own preview and approval:
1. **Brand-terms list:** `create_negative_keywords_list` (or `add_keywords_to_negative_lists` to an existing list) with brand terms as EXACT and PHRASE. Then attach with `add_negative_keyword_lists_to_live_campaigns`, `mode` "add", to the **non-brand** campaigns only. Show which campaigns get it. Never attach it to the brand campaign.
2. **Brand campaign build (Draft):** `create_keywords`, then `create_update_google_ads_ad` (headlines 30 characters or fewer, descriptions 90 or fewer, counted), a Landing Page offer via `create_update_offer`, then `create_native_structure_campaign` with `campaignType` "Brand Awareness" (Lead Gen rejects Landing Page offers), a Brand Awareness budget group, explicit `locations` and `match_type` EXACT or PHRASE. Never launched here.
3. **Budget guard:** `update_experiments_daily_budgets` with the brand experiment IDs, current and new daily budget, a step of 20% or less, and the monthly impact. If the server answers `requires_confirmation`, nothing changed; show what it asks for. This tool has no `confirm_budget_impact` field, so do not invent one; finish the change in the Metadata UI if the server insists.

## Verify and receipt

- Lists: `get_negative_keywords_list_details`. Attachments are asynchronous (`submitted` means accepted); re-check with `search_campaigns_by_names`.
- Draft: `get_campaign_by_wizard_id` and `check_campaign_launch_readiness` (if `verified=false`, say it could not run).
- Budgets: `search_experiments` to read the new `dailyBudget`.
- Undo: `remove_keywords_from_negative_list` for list entries, `update_experiments_daily_budgets` back to the old value, `archive_campaigns` for an unwanted Draft, each with its own approval.

## Output

```
Account: <name> | Windows: <prior> vs <current> (30 complete days each) | USD
Summary: brand spend $<x> (<y>% of Google), CPC $<a> to $<b>; verdicts <list>.

| Metric | Prior | Current | Change |
| Query | Type (leak, comparison, intrusion) | Experiment | Spend | Conv |
```

## Rules

- Never block brand terms on the brand campaign.
- Never cut brand budget below what brand demand needs to serve.
- Never claim to know which competitor bids on your brand; the MCP has no auction data.
- Never use competitor trademarks in brand ad copy.
- Never launch the brand campaign in this skill.
