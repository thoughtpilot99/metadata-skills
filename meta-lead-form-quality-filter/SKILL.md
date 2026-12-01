---
name: meta-lead-form-quality-filter
description: Use this skill when Facebook or Instagram lead forms bring cheap but poor leads and the user wants better ones. It compares lead quality by offer (MQL rate, cost per MQL, business email share, opportunities), designs a stricter form with qualifying fields, creates it once per Meta channel, and runs it beside the old form so quality can be compared. Trigger phrases include "Facebook leads are junk", "improve Meta lead quality", "qualifying questions on lead form", "filter bad leads from Instagram", "lead form too easy", "cost per MQL on Facebook".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected. A connected CRM makes the quality comparison far stronger.
---

# Meta lead form quality filter

Meta lead forms are fast to fill, which is why they produce cheap leads and many poor ones. This skill measures lead quality per offer, builds a stricter version of the weak forms, and runs it beside the original so the user sees which one produces cheaper qualified leads, not just cheaper leads. The output is a quality table by offer, the new forms, and a comparison plan.

The trap: judging a form by CPL. A form that doubles CPL but triples MQL rate is the better form.

## Inputs

- **Required:** none. Default: every Meta Lead Gen offer over the last 30 complete days.
- **Recommended:** the user's definition of a qualified lead (titles, company type), target cost per MQL.
- **Optional:** a campaign or offer name, "diagnose only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Facebook/Instagram connected; note whether a CRM is connected. Without one, MQL and opportunity data may be thin; say so.
4. `get_credit_balance`: 5 per new offer, 5 per campaign edit.

## Step 1: Measure quality by offer

5. `performance_metrics` with `endpoint: "offer"`, `channels: ["FACEBOOK"]`, `offerTypes: ["LG"]`, the window, `oppsStartDate`/`oppsEndDate`: leads, CPL, MQLs, `mqlRate`, `cpMql`, `formConversionRate`, `totalOpps`. Instagram offers come from `experiment_performance_stats` with `channels: ["INSTAGRAM"]` and `offerTypes: ["LG"]`.
6. Per offer, `get_converted_leads_summary` with `offerName` and the window: `total`, `mqls`, `mqlRate`, `uniqueDomain`, `influencedOpps`.
7. Business email share: the same call with `contentTypes: ["BUSINESS_EMAIL"]`, divided by `total`.
8. `get_offer` with `offer_id` per offer: current fields, `channel`, and `content.customFieldSelections`.

## Decision rules

| Condition (per offer, in the window) | Verdict | Action |
|---|---|---|
| MQL rate under half the account's Meta average, 20+ leads | **FILTER** | Build a stricter form |
| Business email share under 40% | **FILTER** | Switch EMAIL to WORK_EMAIL |
| Cost per MQL at or under target, or opps influenced | **KEEP** | No change |
| Fewer than 20 leads | **INSUFFICIENT** | Recheck later |
| 8+ fields and formConversionRate falling | **TRIM** | Remove fields that do not qualify |

Thresholds are rules of thumb. Lead quality beats CPL.

## Step 2: Design the stricter form

Meta's lead form fields are limited. Through this MCP, Facebook and Instagram forms accept only: EMAIL, WORK_EMAIL, FIRST_NAME, LAST_NAME, COMPANY_NAME, COUNTRY, PHONE, WORK_PHONE_NUMBER, STREET_ADDRESS, CITY, STATE, PROVINCE, POST_CODE, ZIP, GENDER, MARITIAL_STATUS (the platform's spelling), RELATIONSHIP_STATUS, MILITARY_STATUS, JOB_TITLE.

What that means:
- **No company size, industry, seniority or budget field exists on Meta.** Do not add them; they are dropped.
- Use WORK_EMAIL (filters personal addresses), JOB_TITLE and COMPANY_NAME as the standard filter set.
- **Custom qualifying questions** (team size, timeline, budget) go in `customFieldSelections`, each `{id, text, language}`. The MCP cannot create a new custom question. Reuse ids from existing offers (step 8). A new question must first be created in the Metadata platform.
- At most 12 questions, fields and custom questions together. Aim for 5 to 7.

## Step 3: Create the new forms

9. `find_privacy_url` for the domain if the old offer lacks one.
10. `create_update_offer` with `offer_type: "Lead Gen"`, **no `id`** (a new offer, so the old one keeps running), once with `channel: "FACEBOOK"` and once with `channel: "INSTAGRAM"`. Name it "<old name> Qualified" (under 50 characters). Copy header, details (160), thankYouHeadline, thankYouMessage, thankYouDescription, thankYouPageButtonText, websiteUrl (a live page), privacyUrl and privacyText (70) from the old offer; set the new `fields` and `customFieldSelections`.

## Step 4: Run both forms side by side

11. Resolve the campaign with `search_campaigns_by_names` and `get_campaign_by_wizard_id`; note the current offer IDs per Meta channel.
12. `add_and_edit_campaign_elements` with `facebook.offers` = [old FACEBOOK offer, new FACEBOOK offer] and `instagram.offers` = [old INSTAGRAM-or-FACEBOOK offer, new INSTAGRAM offer]. **The offers array replaces the whole list.** Include every offer that should stay, and only offers locked to that channel. In 1x1x1 each new offer adds experiments for every audience × ad.

## Confirmation gate

Two approvals:
1. **New offers:** name, channel, field list before → after, custom questions, credits (5 each).
2. **Campaign offers:** campaign ID and name, per channel the full offer list before → after with each offer's locked channel, new experiment count, and the budget note that the channel's daily budget is now shared across more experiments.

The user may approve one channel only. Approval covers only that change.

## Verify and receipt

- `get_offer` with each new `offer_id`: confirm `channel` and fields.
- `get_campaign_by_wizard_id`: offers per channel, before → after.
- Undo: send the old offer list back with `add_and_edit_campaign_elements`, or remove the new one with `remove_offers_from_campaign` (`channel_offers` keyed FACEBOOK / INSTAGRAM, by offer name; check `removal_results`).
- Comparison plan: after 14 to 30 days, rerun Step 1 for both forms. The new form wins if its cost per MQL is at least 20% lower with 5+ MQLs on each form; otherwise CONTINUE.

## Output

```
Account: <name> | Window: <start> to <end> | Currency: <cur>
Summary: <n> Meta lead forms reviewed; F FILTER, K KEEP, I INSUFFICIENT.

| Offer | Channel | Leads | CPL | MQLs | MQL rate | Cost/MQL | Business email % | Opps | Verdict |
| New form | Channel | Offer ID | Fields | Custom questions |
```

## Rules

- Judge forms by cost per MQL or opportunity, never by CPL alone.
- Never overwrite the running form; create a new offer and compare.
- Never put a FACEBOOK form in a LinkedIn slot or a LinkedIn form in a Meta slot.
- Never invent a custom question id or a field type Meta does not have.
- Always send the complete offer list when editing a channel's offers.
