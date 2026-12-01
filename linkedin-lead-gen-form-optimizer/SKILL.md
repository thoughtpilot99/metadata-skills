---
name: linkedin-lead-gen-form-optimizer
description: Use this skill when the user wants to improve LinkedIn lead gen forms in Metadata. It ranks every LinkedIn Lead Gen offer by form completion, cost per lead and lead quality, reads each form's fields and custom questions, redesigns the form for its funnel stage, and rebuilds it as a new LinkedIn-locked offer only after approval. Trigger phrases include "optimize our LinkedIn lead gen forms", "why is form completion low", "too many fields on our form", "improve lead quality from LinkedIn forms", "redesign the lead form", "LinkedIn form conversion rate".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected for write steps.
---

# LinkedIn lead gen form optimizer

Reviews every LinkedIn Lead Gen form in the account and fixes the ones that lose leads or let junk through. The output is a ranked form table, a field-by-field redesign per stage, and new offers built behind approval. For demand gen managers who own form quality.

A LinkedIn form prefills name, email, company and title from the profile, so those fields cost little. Phone numbers, free-text and custom questions are what cut completion. The usual mistake is trimming prefilled fields while keeping the costly question that hurts.

## Inputs

- **Required:** none. Default: all LinkedIn Lead Gen offers with spend in the last 60 complete days.
- **Recommended:** target CPL and what sales counts as a qualified lead.
- **Optional:** offer names to focus on; "report only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: LinkedIn connected; note whether a CRM is connected (needed for opportunity data).
4. `get_credit_balance` before writes (5 credits per offer).

## Step 1: Rank the forms

5. `performance_metrics` with `endpoint` offer, `offerTypes` ["LG"], `channels` ["LINKEDIN"], the window, `oppsStartDate`/`oppsEndDate`, `sort` "spent,desc". Keep: offer id and name, spend, clicks, leads, `formConversionRate`, cpl, mqls, `mqlRate`, totalOpps, cpOppInfluenced.
6. `get_converted_leads_summary` with `offerName` per offer for `uniqueDomain` vs `uniqueLeads` (concentration) and enrichment.

## Step 2: Read each form

7. `get_offer` with `offer_id` (never by name: prefixes collide). Record fields, `customFieldSelections`, offerHeader, offerDetails, linkedinCTA, thankYouUrl, privacyUrl, channel.
8. Count questions: fields plus custom questions. LinkedIn allows 12 at most.
9. Classify the stage from the offer: content (guide, report) is ToFu, webinar or case study is MoFu, demo or trial is BoFu.

## Step 3: Redesign by stage

| Stage | Fields | Custom questions | CTA |
|---|---|---|---|
| ToFu | WORK_EMAIL, FIRST_NAME, LAST_NAME, COMPANY_NAME, JOB_TITLE | none | DOWNLOAD_NOW |
| MoFu | ToFu fields + COMPANY_SIZE or SENIORITY | 1 qualifier, existing only | VIEW_NOW or LEARN_MORE |
| BoFu | MoFu fields + COUNTRY, optional PHONE_NUMBER | 1 to 2 qualifiers (timeline, use case) | LEARN_MORE or TRY_NOW |

- Use only LinkedIn field names: PHONE_NUMBER not PHONE, COMPANY_NAME not COMPANY, WORK_EMAIL not BUSINESS_EMAIL. There is no revenue or budget field: use COMPANY_SIZE, or an existing custom question.
- Custom questions must reuse ids this account already has. A new question must be created in the Metadata platform first.
- Write offerHeader (60 max) as the outcome, offerDetails (160 max) as what they get and how long it takes, thankYouMessage (60 max) as the next step.

## Decision rules

| Condition (window) | Verdict | Action |
|---|---|---|
| Form conversion 10%+ and MQL rate at or above account median | **KEEP** | No change |
| Form conversion under 10% and more than 5 questions for its stage | **TRIM** | Remove costly fields to match the stage table |
| Form conversion 10%+ but MQL rate under half the account median, or few unique domains | **QUALIFY** | Add one qualifier or SENIORITY / COMPANY_SIZE |
| Form conversion under 5% with 100+ clicks | **REBUILD** | New header, details and CTA, plus stage fields |
| Under 50 clicks or 5 leads | **LOW CONFIDENCE** | No change |

- 10% form conversion is a LinkedIn rule of thumb, not a Metadata guarantee.
- Judge by cost per MQL or opportunity when CRM data exists; a cheaper lead that never qualifies is not a win.
- Never QUALIFY and TRIM the same form in one pass: you will not know which change worked.

## Confirmation gate

Default build: a **new** offer (version 2) per changed form, so the old one keeps running and the two can be compared. Updating in place changes a form that live experiments use.

1. Preview per form: offer ID and name, verdict, fields before → after, custom questions before → after, header, details, CTA, thank-you URL, privacy URL, 5 credits.
2. Ask the user to approve all, some, or none, and whether to create a new version (default) or update in place.
3. New version: `create_update_offer` with `offer_type` "Lead Gen", `data.channel` LINKEDIN, a new offerName under 50 characters (for example the old name plus " v2"), `linkedinCTA` set explicitly, `status` COMPLETED, and `customFieldSelections` copied from `get_offer`, edited only as approved.
4. Update in place: same call with `data.id`. Omit `customFieldSelections` to keep the current questions; pass [] only if the user asked to remove them all.
5. Attaching the new offer to a campaign replaces that channel's whole offer list. It is a separate gate: preview the campaign, the offers now and after, then `add_and_edit_campaign_elements` with `campaign_data` holding only `campaignId` and `linkedin.offers`, keeping the offer IDs that should stay (the list is a full replacement). Check `errors[]` in the response: partial failures are not rolled back.

## Verify and receipt

- `get_offer` with each new or updated `offer_id`: show fields before → after and confirm channel LINKEDIN.
- If a campaign was changed, `get_campaign_by_wizard_id` and show its offers before → after.
- Undo: update the offer again with the old fields, or reattach the old offer ID.
- Recheck form conversion after 14 days or 50 form opens, whichever is later.

## Output

```
Account: <name> | Window: <start> to <end> | Currency: <cur> | Target CPL: $<x>
Summary: <n> LinkedIn forms. <k> KEEP, <t> TRIM, <q> QUALIFY, <r> REBUILD, <l> LOW CONFIDENCE.

| Offer ID | Offer | Stage | Questions | Spend | Leads | Form conv. | CPL | MQL rate | Opps | Verdict |

Redesign: <offer>
| Field | Now | Proposed | Why |
```

## Rules

- Lead Gen offers are locked to LinkedIn: never put one in another channel's slot.
- Never drop an existing email field into a form whose email comes from a custom question, and never add EMAIL there.
- Never exceed 12 questions; never invent a custom field id.
- Never write without approval for the exact offers previewed.
- If the user said "report only", skip the gate.
- State window and currency on every figure.
