---
name: core-intent-surge-to-campaign
description: Use this skill when the user wants to reach companies that are actively researching their category right now, using Bombora topic surge or G2 buyer intent in Metadata. It checks which intent sources the account has, helps pick tight topics or buying stages, builds the intent audience, sizes it, and drafts a campaign around it after approval. It explains how Bombora and G2 differ. Trigger phrases include "target in-market accounts", "Bombora intent audience", "G2 intent campaign", "who is researching our category", "intent surge", "build an intent audience", "Bombora vs G2".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with LinkedIn connected for the draft campaign. G2 audiences need the G2 integration connected.
---

# Intent surge to campaign

Builds an audience of companies showing buying intent, checks that it is big enough to deliver and small enough to mean something, and drafts a campaign to reach it. The output is a topic or stage choice with reasons, a sizing table and a Draft campaign. It is for the demand gen marketer who wants budget behind accounts already in market.

The trap: picking broad topics ("Marketing", "Cloud") because they return big numbers. Broad intent is noise. Three to eight topics tied to the product category, competitor names and the problem it solves beat twenty generic ones.

## Inputs

- **Required:** none to explore. To build: a product category or problem in plain words.
- **Recommended:**
  - competitor names
  - persona (seniority and job function IDs)
  - countries (default United States, 229)
  - employee ranges
  - ad IDs and offer IDs for the draft
- **Optional:**
  - source (Bombora, G2 or both; default: whatever is available)
  - G2 lookback (default 30 days)
  - "audience only", which skips the campaign

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: check LinkedIn under channels and G2 under apps.
4. `get_credit_balance`: about 5 credits per audience and 10 for a campaign.

## Step 1: Check intent sources

5. `get_intent_topics`. An empty list means Bombora is not available. Do not suggest it; offer a firmographic audience instead.
6. If G2 is not connected, skip G2 and say so.

## Step 2: Choose topics or stages

Explain the difference to the user first:

| | Bombora | G2 |
|---|---|---|
| Signal | Companies reading more than usual about a topic across a publisher co-op | Companies researching your G2 category, profile or competitors on G2 |
| Choice you make | Topics from `get_intent_topics` | Buying stages: AWARENESS, CONSIDERATION, DECISION, plus a lookback in days |
| Strength | Wide, early, category-level research | Closer to purchase, software-specific |
| Needs | Topics available on the account | G2 integration connected |
| Variants | One type | Dynamic (refreshes daily), Static (snapshot), LinkedIn Native Dynamic |

Both are third-party data, so neither can target Google Ads.

7. Bombora: shortlist 3 to 8 topics from the returned list, in three groups: category terms, competitor or alternative names, problem terms. Show the shortlist with a reason for each and let the user edit it. Use only topic values that the tool returned.
8. G2: ask which buying stages to target. Never default; the platform requires at least one. Suggest DECISION plus CONSIDERATION for a lead gen goal, and AWARENESS for brand. Choose the variant: Dynamic for always-on, Static for a one-off push, LinkedIn Native Dynamic when LinkedIn is the only channel and both integrations are connected.

## Step 3: Build the audience (gate 1)

9. After gate 1:
   - Bombora: `create_bombora_audience` with `name`, `topics`, optional `industries`, `employees` (for example FROM_200_TO_500), `location_country_ids`, `seniority_include_ids`, `job_function_include_ids`, `contacts_per_company_limit`.
   - G2 Dynamic: `create_g2_intent_dynamic_audience` with `name` (under 50 characters), `intent_days`, `buying_stages` and contact filters.
   - G2 Static: `create_g2_intent_static_audience`, same fields.
   - G2 LinkedIn Native: `create_g2_intent_linkedin_native_dynamic_audience` with `name`, `intent_days`, `buying_stages`, and optional `employees` (for example "201-500"), `revenues`, `job_titles`, `location_country_ids`.

## Step 4: Size it

10. `get_matched_audiences` with `channel: "LINKEDIN"` and the audience type (BUYER_INTENT, DYNAMIC_G2_CONTACT, G2_ABM_CONTACT or DYNAMIC_G2). Read `matchCount` and `inactive`.
11. `estimate_target_group` on LinkedIn, with the location first (isModifiable false, from `search_target_group_criteria`) and the audience as an include. For Meta, use the matched count from `get_matched_audiences` with `channel: "FACEBOOK"`.

## Decision rules

The reach bands below are rules of thumb, not Metadata limits.

| Result | Verdict | Action |
|---|---|---|
| LinkedIn reach < 10K, or Meta < 50K | **WIDEN** | Add 1 to 2 close topics, add a stage, or loosen seniority |
| Within the healthy band | **GO** | Draft the campaign |
| LinkedIn reach > 1M | **NARROW** | Cut generic topics or add persona filters; the signal is diluted |
| Inactive or still matching | **WAIT** | Recheck; never attach an inactive audience |
| Under 50 companies in the audience | **TOO THIN** | Use G2 and Bombora together, or extend the G2 lookback |

Notes:
- Intent decays fast. Prefer Dynamic G2 or a refreshed Bombora audience for always-on campaigns.
- Judge intent campaigns on meetings and pipeline, not CPL alone. Plan a 30-day read with `performance_metrics` (opportunity fields).

## Step 5: Draft the campaign (gate 2)

12. `get_offer` with each `offer_id`: Lead Gen offers must be locked to the channel used. `list_budget_groups`: the group must exist.
13. After gate 2, `create_campaign` with `campaign_data`: `campaignType`, `name`, `startDate`, `endDate`, `budgetGroup`, and a `linkedin` block with `audiences` (the intent audience name), `ads` `{"list": [...]}`, `offers` and `dailyBudget` (minimum $10). It is created as Draft (Precision Optimization: one experiment per audience × ad × offer).

## Confirmation gate

- **Gate 1:** audience name, source, topics or stages, lookback, filters, credits.
- **Gate 2:** campaign name, audience, ads, offers, experiment count, daily budget, dates, budget group, credits, and the line "Draft only, nothing spends until launched."

Each approval covers only its own preview.

## Verify and receipt

- `get_deep_audience_details` for the audience (criteria, counts); `get_campaign_by_wizard_id` for the draft (status Draft, audiences, budget).
- Receipt: IDs created, settings, credits used.
- How to undo: `archive_audience` or `archive_campaigns`, each behind its own approval.

## Output

```
Account: <name> | Date: <today> | Sources available: Bombora <yes/no>, G2 <yes/no>
Chosen: <topics or stages + lookback> | Why: <one line each>

| Audience | Source | Type | Companies | LI reach | Meta match | Verdict |
Draft: <campaign name> | ID | daily budget $<x> (USD) | experiments n | URL
```

## Rules

- Never suggest Bombora when `get_intent_topics` returns nothing.
- Never default G2 buying stages.
- Never invent topic names; use only the returned values.
- Never target Google Ads with an intent audience.
- Never launch; drafts only.
