---
name: meta-b2b-audience-builder
description: Use this skill when the user wants a B2B prospecting audience for Facebook and Instagram built in Metadata. It sizes options first (Meta native criteria such as industries, job titles and interests, plus Metadata firmographic and technographic audiences), widens anything under 50K, and creates only the approved audiences. Trigger phrases include "build a Facebook audience", "B2B targeting on Meta", "Instagram audience for IT directors", "target companies on Facebook", "Meta audience size", "firmographic audience for Facebook", "technographic audience for Meta".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected so audiences can match on Meta.
---

# Meta B2B audience builder

Builds prospecting audiences for Facebook and Instagram that are B2B enough to matter and large enough for Meta to deliver. It sizes every option before creating anything, and returns the created audiences with their estimates and Meta match counts.

Meta's own B2B targeting is thin, so this skill combines two sources:
- **Meta native criteria** (`create_facebook_native_criteria_audience`): Meta industries, job titles, interests, country and age.
- **Metadata data** (`create_firmographic_audience`, `create_technographic_audience`): company industry, employee and revenue bands, seniority, job function and technology used, matched to people on Meta.

**Honest limit on overlays:** the MCP cannot intersect a Meta native audience with a firmographic one. Target groups, the tool for AND logic, are LinkedIn and Reddit only. On Meta, an "overlay" means building the firmographic or technographic audience with its own contact filters, or running both audiences side by side as separate 1x1x1 experiments. The skill says which one it is doing.

## Inputs

- **Required:** the ICP in plain words (who and what kind of company).
- **Recommended:** countries, employee bands, titles or functions, any must-have technology.
- **Optional:** audience names, age range (default 25 to 65), "estimate only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: note Facebook state; audiences can be built without it but will not match until it is connected.
4. `get_credit_balance`: about 5 per created audience; estimates are reads.
5. `list_audiences` with the intended names: avoid duplicates and reuse what exists.

## Step 1: Translate the ICP

- **Meta native:** `industries` from Meta's list exactly as spelled (for example "IT and Technical Services", "Management", "Large business-to-business enterprise employees (500+ employees)"), `job_titles` and `interests` in ASCII letters, digits and spaces only ("co-founder" becomes "co founder"), `countries` by name, `min_age`/`max_age` 21 to 65.
- **Firmographic:** `industries` as IDs (for example 4 Computer Software, 96 Information Technology and Services), `employees` enums such as FROM_200_TO_500, `revenue` enums, `location_country_ids` (229 United States), `seniority_include_ids` (3 Director, 4 VP, 5 CXO), `job_function_include_ids` (1 Marketing, 21 IT), optional `job_title_includes`.
- **Technographic:** the same plus `technologies` (for example "Salesforce", "HubSpot").

Names must be under 50 characters. Suggested pattern: "FB_<ICP>_<geo>_<yymm>".

## Step 2: Size every option

6. `create_facebook_native_criteria_audience` with `estimate_only: true`: read `expectedNumberOfContacts`.
7. `create_firmographic_audience` with `estimate_only: true`: read `expectedNumberOfCompanies`, `expectedNumberOfContacts`, `cappedContactCount`.
8. `create_technographic_audience` with `estimate_only: true` if a technology matters. If it reports a substituted product in `technology_resolution`, show it; if it fails as too small, try a listed alternative before loosening anything else.

Firmographic and technographic counts are Metadata contacts, not Meta reach. Meta matches only part of them, so treat these counts as an upper bound until the match count is read in Step 4.

## Decision rules

| Estimate | Verdict | Action |
|---|---|---|
| Under 50K | **WIDEN** | Loosen in this order: drop job titles, then seniority, then add employee bands, then add countries; re-estimate |
| 50K to 2M | **OK** | Create |
| Over 2M on a B2B brief | **CHECK** | Confirm the B2B filters applied; add a seniority or industry filter |
| Native estimate fine but no B2B filter at all | **TOO BROAD** | Add an industry or business-size category |
| Technology resolves to a different product | **CONFIRM** | Show the substitute and ask |

Meta reach under 50K is the shared rule of thumb for too narrow. The 2M check is a judgement line for B2B, not a platform limit.

## Step 3: Create

9. Create only the approved options, with `estimate_only` false (or omitted), using the exact parameters that were sized.

## Confirmation gate

Show one preview table: audience name, source (Meta native, firmographic or technographic), every filter, estimate, verdict, credits (about 5 each). The user may approve some rows only. Approval covers only those rows and those exact filters; any change after approval means a new estimate and a new approval.

## Verify and receipt

- `list_audiences` with each name: the audience exists.
- `get_matched_audiences` with `channel: "FACEBOOK"` and the audience's type (for example FIRMOGRAPHIC_INCLUDE or TECHNOLOGY): `matchCount` and `inactive`. `inactive=true` soon after creation means still matching; check back later rather than repeating calls.
- If the Meta match lands under 50K, mark it WIDEN and offer a wider version.
- Undo: `archive_audience` with the audience name or ID, after its own approval. Unused audiences cost nothing.

## Output

```
Account: <name> | ICP: <one line> | Date: <today>
Summary: <n> options sized, <k> created; Meta match <n or pending> each.

| Option | Source | Filters | Estimate | Verdict | Created | Meta match |
```

Then the overlay note: whether audiences run side by side as separate experiments, and the next step (meta-b2b-campaign-builder to use them).

## Rules

- Always estimate before creating, and create exactly what was estimated.
- Never present Metadata contact counts as Meta reach.
- Never claim a Meta native and a firmographic audience can be intersected through the MCP.
- Never use non-ASCII characters in job titles or interests.
- Never create an audience the user has not approved row by row.
- Widen anything under 50K before it goes into a campaign.
