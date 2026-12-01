---
name: google-lead-form-extension
description: Use this skill when the user wants a Google Ads lead form extension, so searchers can submit their details from the search results page without visiting the site. It finds the privacy policy URL, designs a short qualifying form with work email, job title and company, writes the headline, call to action and thank-you screen within Google's limits, creates the extension and attaches it to native search campaigns after approval. Trigger phrases include "add a Google lead form", "lead form extension", "capture leads on the search results page", "in-ad demo request form", "Google lead gen form", "form extension for our search ads".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the GOOGLE_ADS channel connected. Attaching works on native-structure (Channel First) campaigns only. Microsoft Ads has no lead form extension.
---

# Google lead form extension

Creates a Google Ads lead form extension: a form that opens from the ad, so a searcher can request a demo or a download without loading the landing page. It lifts conversion rate on mobile, but it also lowers friction for poor-fit leads, so the form is designed to qualify. The output is the form spec with character counts, the extension in the library, and its attachment to the chosen campaigns.

## Inputs

- **Required:** the company domain and the offer (demo, trial, guide, consultation).
- **Recommended:** the campaigns to attach it to, the thank-you page URL, who counts as a qualified lead (titles, company size).
- **Optional:** business name override (default: account name, 25 characters or fewer), a preferred call to action.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Google Ads must be connected. If not, offer `connect_channel` with `channel` google and `acknowledge_data_access` true (only once the user asks to connect). Note whether a CRM is connected: lead form leads need a route to sales.
4. `get_credit_balance`: 5 for the extension, 5 per attachment call.

## Step 1: Privacy URL and existing forms

5. `find_privacy_url` with the domain. Google requires a privacy policy link. If `success` is false, stop and ask the user for the URL. Never guess one.
6. `list_extensions` with `channel` GOOGLE_ADS and `types` ["LEAD_FORM"]. If a form already exists for this offer, offer to reuse it instead of creating a duplicate.

## Step 2: Decide whether a form fits

7. `experiment_performance_stats` with `channels` ["GOOGLE_ADS"], last 30 complete days: CPL and MQL rate per campaign. A form suits campaigns with good click volume but a weak landing page conversion rate.
8. `search_campaigns_by_names` for each target campaign (check `exact_match`). Read the structure from `payload`: only native-structure campaigns can take the attachment through the MCP.

## Step 3: Design the form

The tool is `create_google_lead_form_extension`. Fields it accepts:
- `email_lead_form_user_input_types` (required, at least one): use **WORK_EMAIL**, not EMAIL. It screens out personal addresses.
- `contact_lead_form_user_input_types`: FIRST_NAME, LAST_NAME, PHONE_NUMBER, CITY, POSTAL_CODE, REGION, COUNTRY, STREET_ADDRESS.
- `work_lead_form_user_input_types`: COMPANY_NAME, JOB_TITLE, WORK_PHONE.

The tool has **no custom qualifying questions** (no "team size" or "budget" dropdown). Qualify with what it has: WORK_EMAIL, JOB_TITLE, COMPANY_NAME, and COUNTRY if you sell in limited markets. If the user needs a custom question, say it must be added in the Google Ads UI after creation, or that the landing page form should do the qualifying instead.

Default B2B form: WORK_EMAIL, FIRST_NAME, LAST_NAME, COMPANY_NAME, JOB_TITLE. Every extra field cuts completion; stop at 5 or 6.

Copy, with counts shown:
- `headline` up to 30 characters ("Book a 20-Minute Demo").
- `business_name` up to 25.
- `description` up to 200: who it is for and what happens next.
- `privacy_policy_url`: the URL from Step 1 (required).
- `call_to_action_type`: REQUEST_DEMO, GET_QUOTE, DOWNLOAD, SIGN_UP, and so on; `call_to_action_description` up to 30 (required).
- Thank-you screen: `post_submit_headline` up to 30, `post_submit_description` up to 200 (say when sales will reach out), `post_submit_call_to_action_type` VISIT_SITE, DOWNLOAD, LEARN_MORE or SHOP_NOW (all three required), and optional `url` for the thank-you page.

## Decision rules

| Condition (last 30 days) | Verdict | Action |
|---|---|---|
| Landing page conversion rate under 2% with 500+ clicks | **ADD FORM** | Create and attach |
| MQL rate from Google leads under 20% | **QUALIFY HARDER** | WORK_EMAIL plus JOB_TITLE and COMPANY_NAME |
| Under 100 clicks in the window | **WAIT** | Too little traffic to judge the form |
| No privacy URL found | **BLOCKED** | Ask the user; do not create |
| Precision campaign | **UI ONLY** | Create the form, attach in the Metadata UI |
| Microsoft Ads requested | **NOT SUPPORTED** | Use a landing page there |

## Confirmation gate

Two previews, two approvals:
1. **Create:** every field value with its character count, the field list, the privacy URL and its source, the CTA types. Then `create_google_lead_form_extension`. Credits: 5. The form sits in the library and serves nowhere yet.
2. **Attach:** campaign names and IDs, structure, and the form's internal ID from a fresh `list_extensions` call (the create tool returns no ID). Then `add_extensions_to_native_campaign` with `channel` GOOGLE_ADS and `extension_ids`. This changes what serves on live campaigns.

Wait for explicit approval each time. An approval covers only what was shown.

## Verify and receipt

- `list_extensions` with `types` ["LEAD_FORM"]: confirm the form exists and read its ID.
- `search_campaigns_by_names` again to confirm the attachment.
- Lead flow: after the first submissions, check `get_converted_leads_summary` for Google leads, and say plainly if none arrive within a few days of clicks, which points to a sync problem.
- Undo: `remove_extensions_from_native_campaign` with the form's ID (its own approval). The form stays in the library.

## Output

```
Account: <name> | Offer: <offer> | Privacy URL: <url> (source: <footer or sitemap or user>)
Summary: verdict <ADD FORM or other>; form <headline>; fields <list>; attach to <n> campaigns.

| Field | Value | Chars | Limit |
| Campaign | ID | Structure | Attach |
```

## Rules

- Never create a form without a privacy URL that was found or given.
- Never use plain EMAIL alone on a B2B form; use WORK_EMAIL.
- Never claim a custom qualifying question was added; the tool cannot add one.
- Never attach to a Precision campaign through the MCP.
- A lead form does not replace the campaign's Landing Page offer; Google campaigns still need one.
