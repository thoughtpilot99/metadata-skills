---
name: google-competitor-conquest
description: Use this skill when the user wants to bid on competitor names in Google Ads through Metadata. It researches competitor query demand from the search terms report, builds competitor keywords in their own themes, writes compliant ad copy that never uses a competitor's trademark in the ad text, creates a comparison landing page offer, a dedicated negative list and a separate budget, and saves the campaign as a Draft. Trigger phrases include "bid on competitor names", "competitor campaign", "conquest campaign", "show up when people search for", "alternative to campaign", "steal competitor search traffic".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. The Draft builds without a channel connection; the GOOGLE_ADS channel must be connected before launch.
---

# Google competitor conquest

Builds a competitor campaign that is legal, measurable and walled off from the rest of the account. Competitor terms are expensive and convert worse than brand or category terms, so they get their own campaign, their own budget and their own negatives, and they are judged on pipeline, not clicks. The output is a Draft campaign, a compliance check on every ad line, and a budget plan.

## Inputs

- **Required:** competitor names (2 to 5).
- **Recommended:** a comparison or "alternative to" landing page per competitor, a monthly budget for this campaign (never invented), target cost per opportunity.
- **Optional:** countries (default: ask; the platform default is United States), proof points against each competitor.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: report Google Ads status. A Draft builds without it.
4. `get_credit_balance`: keywords 5, each ad 5, offer 5, list 5, budget group 5, campaign 10.

## Step 1: Size the demand

5. `list_search_terms` with `channel` GOOGLE_ADS, `searchTerm` set to each competitor name, last 90 complete days, `sort` `spent,desc`, every page. This shows what you already pay for competitor queries and how they convert.
6. `list_keywords` with `name` set to the competitor names: volume, competition and page bids.
7. `experiments_keywords_stats` with the same 90-day window as ISO `startDate` and `endDate` (both required) and each name in `keywordOrExperimentName`: any competitor keywords already live and their CPL.

## Step 2: Themes and keywords

8. One theme per competitor. Keywords: "<competitor>", "<competitor> alternative", "<competitor> pricing", "<competitor> vs", "<competitor> reviews". Use PHRASE and EXACT. Never BROAD: it drifts into support and login queries.
9. Add a negatives plan per theme: login, support, careers, download, status, "customer service". These users are the competitor's existing customers looking for help.
10. `create_keywords` (lowercase), then `list_keywords` by name for IDs.

## Step 3: Compliant copy

11. Per theme, write up to 15 headlines (30 characters or fewer) and 4 descriptions (90 or fewer, aim for 70 to 85), counted.
12. **Trademark rule:** bidding on a competitor's name as a keyword is generally allowed; using their trademark in the ad text is not safe and can get the ad restricted. Never put a competitor's name in a headline or description. Speak to the searcher's need: "The Faster Alternative", "Switch in 2 Weeks", "See Why Teams Switch".
13. No claims you cannot prove, no comparative claims about the competitor's product, no dynamic keyword insertion (it would insert their trademark).
14. `create_update_google_ads_ad` per theme, after approval.

## Step 4: Offer, negatives, budget

15. Landing page: the user's comparison URL verbatim, or `find_offer_url` with `offer_type` "demo" and the competitor as `topic`. On failure, ask. `create_update_offer` with `offer_type` "Landing Page" and EMAIL in `fields`. Google takes Landing Page offers only.
16. `list_negative_keywords_list` (cap 20), then `create_negative_keywords_list` named "Competitor Conquest Negatives" with the support and login terms as PHRASE.
17. Separate budget: `list_budget_groups`, then either an existing Brand Awareness group the user picks or a new one with `create_budget_group` (goal CTR, MONTHLY_RESET, the user's own cap). Campaign type must be "Brand Awareness" because Lead Gen rejects Landing Page offers, and the group goal must match.

## Step 5: Draft

18. `create_native_structure_campaign` with one keyword-only container per competitor (its keywords, `match_type`, `ad_offers`), `negative_keyword_lists`, `dailyBudget` and explicit `locations`. Ask first if the user prefers Precision (`create_campaign`): it isolates each ad and offer for tighter budget control, but extensions cannot be attached through the MCP.
19. Make sure the account's non-conquest campaigns do not bid on these names: check positive keywords from Step 1 and suggest adding competitor names to a non-brand negative list if they leak (`google-negative-keyword-library`).

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| Ad line contains a competitor name or trademark | **NON-COMPLIANT** | Rewrite before creating |
| Competitor queries under 100 impressions in 90 days | **SKIP** | Not enough demand for that competitor |
| Existing competitor spend with 0 opps over 2× target cost per opp | **REWORK** | New landing page before more budget |
| Support or login queries in competitor terms | **NEGATE** | Add to the conquest negatives |
| Conquest share of Google budget over 20% at start | **TOO BIG** | Start at 10% to 15% and scale by 20% steps |
| Demand present, compliant copy, own page | **BUILD** | Create Draft |

## Confirmation gate

Three previews, three approvals:
1. **Library assets:** keywords per theme, each RSA with character counts and a compliance column, the offer, the negative list. Credits estimated.
2. **Budget group:** name, goal, type, the user's cap. Never invent a cap.
3. **Draft campaign:** name, structure, campaign type, budget group, daily budget, countries, containers. Saved as Draft; nothing serves.

One approval covers only what was shown.

## Verify and receipt

- `get_campaign_by_wizard_id`: status Draft, keyword groups, ads, offer, negative list, locations.
- `get_ad_details`: re-check every line for competitor names after the server saves it.
- `check_campaign_launch_readiness`: blockers; if `verified=false`, say it could not run.
- Undo: `archive_campaigns` for the Draft, `archive_ad` for unused ads, each with its own approval.

## Output

```
Account: <name> | Draft: <name> (ID <id>) | Budget: $<x>/day USD in <group>
Summary: <c> competitors, <k> keywords, <a> ads (all compliant), negatives <list>. Status: Draft.

| Competitor | Queries (90d) | Spend (90d) | Conv | Verdict | Keywords | Ad ID |
```

## Rules

- Never use a competitor's name or trademark in ad text.
- Never use keyword insertion in competitor ads.
- Never share a budget group with brand or core non-brand campaigns unless the user says so.
- Never invent a monthly cap.
- Never launch in this skill.
- Judge conquest on opportunities, not CTR; expect higher CPL than category terms.
