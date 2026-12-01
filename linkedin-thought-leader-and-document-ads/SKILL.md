---
name: linkedin-thought-leader-and-document-ads
description: Use this skill when the user wants to promote gated content (a PDF report, ebook, guide or playbook) as a LinkedIn Document Ad in Metadata, or asks for Thought Leader Ads. It reviews how existing document ads perform, uploads the PDF, writes the ad in the executive's voice, sets how many pages preview before the gate, pairs it with a LinkedIn lead gen form, and saves the ad as a Draft. It states plainly that Thought Leader Ads have no Metadata tool and offers the closest alternative. Trigger phrases include "LinkedIn document ad", "promote our ebook on LinkedIn", "gated PDF ad", "thought leader ads", "sponsor our CEO's post", "whitepaper ad on LinkedIn".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected for write steps.
---

# LinkedIn thought leader and document ads

Turns a PDF into a gated LinkedIn Document Ad: members read the first pages in the feed, then unlock the rest through a lead form. Copy can be written in an executive's voice so the ad carries a person's point of view. Built for content and demand gen teams.

**What Metadata can't do:** true Thought Leader Ads (sponsoring a person's own LinkedIn post) have no tool here. They can't be set on a channel and can't be imported from a link. Run them in LinkedIn Campaign Manager. Inside Metadata, the closest alternative is a document or image ad whose copy is written by and attributed to the executive.

The common mistake is showing too many preview pages. If the preview answers the question, nobody unlocks.

## Inputs

- **Required:** a public PDF URL (application/pdf, up to 100 MB), or the name of a document already in the library.
- **Recommended:** the executive's name, title and two or three lines in their voice; target persona; thank-you page URL.
- **Optional:** existing Lead Gen offer; number of preview pages; "report only" for the performance review.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: LinkedIn connected (needed for the offer and at launch).
4. `get_credit_balance`: about 15 to 25 credits (upload 5, ad 5, offer 5, reads).

## Step 1: Learn from existing document ads

5. `performance_metrics` with `endpoint` ads, `channels` ["LINKEDIN"], `adFormats` ["DOCUMENT"], last 90 complete days. Keep ctr, leads, `formConversionRate`, cpl, mqls.
6. Compare with single image ads (`adFormats` ["IMAGE"]) in the same window: document ads should earn their place on CPL or MQL rate.

## Step 2: Get the document into the library

7. `search_library_creatives_by_name` with `contentTypes` "DOCUMENT" and `creativeName` set to the title. If found, use its id and skip the upload.
8. Otherwise `upload_document_creative` with `documents` and `names` (the real title). The returned `id` is a string; pass it as an integer.
9. `fetch_creative_details` with `creative_id` to confirm content type DOCUMENT.

## Step 3: Write the ad

10. Preview pages. Ask the page count, then:

| Document length | Preview pages |
|---|---|
| Under 6 pages | 1 |
| 6 to 15 | 2 |
| 16+ | 3 (the hook pages, never the summary) |

11. Copy, written in the executive's voice when one is given:
   - `headline` (200 max): the promise of the document, not its title.
   - `text` (3,000 max, keep the first 150 characters strong): a first-person point of view, one specific number from the document, who it is for.
   - Attribute it ("From our CEO, <name>"). Never imply the post comes from the person's own profile.

## Step 4: The gate offer

12. Reuse a LinkedIn Lead Gen offer via `get_offer`, or plan one for `create_update_offer` with `offer_type` "Lead Gen", `data.channel` LINKEDIN, `linkedinCTA` DOWNLOAD_NOW, fields WORK_EMAIL, FIRST_NAME, LAST_NAME, COMPANY_NAME, JOB_TITLE, plus offerName, offerHeader, offerDetails, thankYouMessage, thankYouUrl, privacyUrl (`find_privacy_url`) and privacyText.
13. The document ad has no link field. The gate is the lead form attached when the ad joins a campaign. Document ads lock the LinkedIn objective, so a campaign holding them can't change objective.

## Decision rules

| Evidence (90 days) | Verdict | Action |
|---|---|---|
| Document CPL at or below image CPL, 5+ leads | **SCALE FORMAT** | Build more document ads |
| Document CPL within 1.5× image CPL, MQL rate higher | **KEEP** | Quality offsets cost |
| Document CPL over 1.5× image CPL and MQL rate not higher | **FIX** | Fewer preview pages, stronger headline |
| No document ads yet | **TEST** | Build one against the best image ad |
| Under 50 clicks or 5 leads | **LOW CONFIDENCE** | No verdict |

Thresholds are rules of thumb, not Metadata guarantees.

## Confirmation gate

1. Preview: PDF URL and library name, ad name (50 max), headline, text, `maxPreviewPages`, CTA UNLOCK_FULL_DOCUMENT, offer fields if new, credits.
2. Ask for approval of the upload, the ad and the offer. The user may approve only some.
3. On approval: `upload_document_creative` (if needed), `create_update_document_ad` with `name`, `libraryId`, `headline`, `text`, `maxPreviewPages`, `completionStatus` DRAFT, then `create_update_offer` (if new).
4. Attaching the ad to a campaign is a separate step and a separate approval.

## Verify and receipt

- `get_ad_details` with the new ad ID: show name, headline, library id, preview pages, status DRAFT.
- `get_offer` with the new `offer_id`: confirm channel LINKEDIN.
- Undo: `archive_ad` for the ad, behind its own confirmation; edit with `create_update_document_ad` and `id`.

## Output

```
Account: <name> | Window: <start> to <end> (90 days) | Currency: <cur>
Summary: Document ads <verdict> vs image ads. Built: <ad name> (ID <id>, Draft), gate offer <offer id>.

| Format | Spend | Leads | CPL | Form conv. | MQL rate |
| Object | Name | ID | Status |
Thought Leader Ads: not available in Metadata; run in LinkedIn Campaign Manager.
```

## Rules

- Never claim Metadata can create, import or sponsor a Thought Leader Ad.
- Never pass an image or video id as `libraryId`, or a URL to a document ad.
- Never write copy as if posted from the executive's personal profile.
- Never create without approval for the previewed items. Ads are created as DRAFT.
- State window and currency on every figure.
