---
name: meta-contact-list-lookalike-prep
description: Use this skill when the user has a list of contacts (customers, leads, event attendees) to use on Facebook and Instagram, for targeting, exclusion or as a lookalike seed. It cleans the list, checks the 300 to 300K limit, uploads it as a contact list audience, reads back the Meta match, and explains exactly what is and is not possible for lookalikes through the MCP. Trigger phrases include "upload a contact list to Facebook", "customer list audience", "lookalike audience on Meta", "seed list for lookalikes", "exclude customers on Instagram", "CSV audience for Meta", "match my list on Facebook".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected so the list can match on Meta.
---

# Meta contact list and lookalike prep

Gets a contact list into Metadata in a shape Meta can match, then sizes it for its job: targeting, exclusion or a lookalike seed. The output is a hygiene report, the created audience, its Meta match count, and a clear lookalike plan.

**What the MCP cannot do:** there is no tool that creates a Meta lookalike audience. The honest path is: upload the list here, create the lookalike in Meta Ads Manager from the synced audience, then try to import it back (Step 5). The skill says this before any upload.

## Inputs

- **Required:** the list (an attached CSV, a public CSV URL, or rows in chat) and its purpose: TARGET, EXCLUDE or SEED.
- **Recommended:** the countries the contacts are in.
- **Optional:** audience name (default "<source> contacts <yyyy-mm>"), columns to ignore.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Facebook connected. If not, the audience is created in Metadata but cannot match on Meta yet; say so.
4. `get_credit_balance`: about 5 for the upload, 5 for an import.
5. `list_audiences` with `type: ["CONTACT_LIST"]` and the intended name: avoid duplicates.

## Step 1: Clean the list

Read the file first. Map columns to `email`, `firstname`, `lastname`, `jobtitle`, `employeecompany`, `country`, `appleidfa`, `googleaid`. Ask only if no email column can be identified.

Hygiene rules, in order, with a count after each:
1. Trim spaces and lowercase emails.
2. Drop rows with no email or an invalid format.
3. Remove duplicates.
4. Drop role addresses (info@, sales@, support@, noreply@) for TARGET and SEED; they match no person.
5. Fill `country`. Meta matches better with more identifiers, so keep first name, last name and country where present.
6. For SEED, keep only the best customers or qualified leads. A seed of everyone teaches Meta nothing.
7. For EXCLUDE, keep everything with an email, role addresses included.

Work emails usually match on Meta less often than personal emails, because people sign up to Facebook with personal addresses. Expect a low match on a pure work email list, and say so.

## Decision rules

| Clean row count or result | Verdict | Action |
|---|---|---|
| Under 300 | **BLOCK** | Cannot upload; add rows or use another audience type |
| 300 to 999 | **OK, WEAK SEED** | Fine to target or exclude; a thin lookalike seed |
| 1,000 to 50,000 | **GOOD SEED** | Meta's own guidance for a lookalike source |
| 50,001 to 300,000 | **OK** | Upload; for a seed, trim to the best customers |
| Over 300,000 | **SPLIT** | Upload in parts under 300,000 each |
| Meta match under 20% of uploaded | **LOW MATCH** | Add personal emails, names and country, then re-upload |
| TARGET audience matched under 50K | **NARROW** | Use for retargeting or exclusion, not as the only prospecting audience |

Rules of thumb. Metadata enforces the 300 to 300,000 limit after empty emails are dropped.

## Step 2: Upload

6. `upload_contact_list_csv_audience` with `audience_name` and exactly one of:
   - `contacts_source_csv_url` when the user attached a CSV with the exact header `email,firstname,lastname,jobtitle,employeecompany,country,appleidfa,googleaid` (any size up to 50 MB);
   - `contacts`, an inline array of cleaned objects, for short lists.
   Never send raw file text or a local path.

## Step 3: Read back the match

7. `list_audiences` with the name: confirm it exists.
8. `get_matched_audiences` with `type: ["CONTACT_LIST"]` and `channel: "FACEBOOK"`: `matchCount` and `inactive`. Matching takes time; `inactive=true` right after upload means still matching. Tell the user to check back rather than repeat calls.

## Step 4: Use it

- TARGET or EXCLUDE: the audience can be added to a campaign's Meta channel. Exclusion uses `exclude_audiences` in a campaign edit; suggest meta-retargeting-funnel or meta-b2b-campaign-builder as the next step.
- SEED: in Meta Ads Manager, create a lookalike from the synced custom audience (1% for B2B is the usual start), in the same countries as the list.

## Step 5: Bring a lookalike back (if possible)

9. `get_retargeting_audiences` with `channel: "FACEBOOK"` lists the Meta custom and native audiences Metadata can see. If the new lookalike appears, it can be imported with `create_retargeting_audience`, passing the full returned object (id, name, type, subtype, channel, matchCount, externalAccountId).
10. If it does not appear, say so plainly: it cannot be used through the MCP, only in Meta Ads Manager.

## Confirmation gate

Two approvals:
1. **Upload:** audience name, purpose, rows before and after each hygiene rule, final count, credits. The list contains personal data; confirm the user has the right to use it for advertising.
2. **Import (Step 5):** the audience name, matchCount, subtype, credits.

Approval covers only that audience. Never upload a list the user has not approved in its cleaned form.

## Verify and receipt

- Show uploaded vs processed counts (`contacts_provided`, `contacts_count`) and the Meta `matchCount` once available.
- Undo: `archive_audience` with the audience name or ID removes it from Metadata; ask first, as it is destructive.
- Report partial results (for example, created but not yet matched) as exactly that.

## Output

```
Account: <name> | Audience: <name> | Purpose: <TARGET, EXCLUDE or SEED>
Summary: <raw> rows → <clean> clean → <processed> processed; Meta match <n or pending>; verdict <...>.

| Hygiene step | Rows removed | Rows left |
| Audience | Type | Provided | Processed | Meta match | Status |
```

Then the lookalike plan, or why one is not possible via MCP.

## Rules

- Say up front that lookalikes cannot be created through this MCP.
- Never upload under 300 or over 300,000 contacts in one audience.
- Never pass both `contacts` and `contacts_source_csv_url`.
- Never show full email lists back in chat; show counts and a few masked examples.
- Never call a list matched while `inactive=true`.
