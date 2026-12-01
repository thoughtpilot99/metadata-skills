---
name: microsoft-extensions-maximizer
description: Use this skill when the user wants more and better ad extensions on their Microsoft Ads (Bing) search campaigns in Metadata. It inventories the Microsoft extension library, finds gaps against a coverage target, writes sitelinks, callouts, structured snippets, price, promotion, image and logo extensions to Microsoft limits, and creates and attaches them only after approval. Trigger phrases include "add sitelinks on Bing", "Microsoft extensions", "Bing ad extensions", "add callouts to Microsoft Ads", "our Bing ads look bare", "copy Google extensions to Bing", "extension audit Microsoft".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Microsoft Ads channel connected for write steps. Attaching works on Channel First (native) campaigns only.
---

# Microsoft extensions maximizer

Fills the extension gaps on Microsoft Ads search campaigns. Extensions make a text ad bigger on the results page and give searchers more paths to click. Bing campaigns imported from Google often arrive with none. The skill audits what exists, writes the missing extensions to Microsoft's character limits, creates them in the Microsoft library and attaches them to the right campaigns. Every step that writes waits for approval.

## Inputs

- **Required:** the campaign name(s), or "all Microsoft campaigns".
- **Recommended:**
  - the site domain (used to find real pages for sitelinks)
  - 4+ selling points (for callouts)
  - public pricing tiers, if any
- **Optional:**
  - a time-bound promotion (dates, discount, code)
  - image library names for image and logo extensions
  - "mirror Google", to copy the Google extension set

## Step 0: Preflight

1. `get_current_date`: needed for promotion dates, which must be today or later.
2. `get_account_details`: name the account.
3. `get_integrations_status`: check MICROSOFT_ADS. If it is not connected, say it is connected in the Metadata platform UI.
4. `get_credit_balance`: 5 credits per create and per attach call.

## Step 1: Inventory

5. `search_campaigns_by_names`, then `get_campaign_by_wizard_id` for each campaign: confirm the Microsoft channel is enabled and read its structure. Extensions attach only to **native (Channel First)** campaigns. A Precision campaign binds extensions per creative, and no tool does that, so its attachment is a manual UI step.
6. `list_extensions` with `channel: "MICROSOFT_ADS"` and no type filter. Page with `page` and `size` until every row is read. Group by type: SITELINK, CALLOUT, STRUCTURED_SNIPPET, PRICE, PROMOTION, AD_IMAGE, BUSINESS_LOGO. Names are auto-derived (a sitelink's name is its text and lines joined), so match on returned fields, not on a guessed name.
7. If the user wants to mirror Google, run `list_extensions` with `channel: "GOOGLE_ADS"`. Google entries cannot be attached to Microsoft; they are a copy source only.

## Step 2: Write the missing extensions

8. Sitelink pages: `find_offer_url` on the domain (offer_type such as `demo`, `case_study`, `webinar`) to find live pages. Pricing and contact pages come from the user. Never invent a URL.
9. Draft each one to its limits. Count every character:
   - `create_microsoft_sitelink_extension`: `link_text` 1-25, `description1` and `description2` 1-35 each, `url`.
   - `create_microsoft_callout_extension`: `callout_text` 1-25.
   - `create_microsoft_structured_snippet_extension`: `header` 1-25 (use a standard header such as "Services", "Types", "Brands"), 3-10 `values` of 1-25.
   - `create_microsoft_price_extension`: `price_qualifier` (UNSPECIFIED, FROM, UP_TO, AVERAGE) and 3-8 `price_offerings`, each with `url`, `header` 1-25, `description` 1-25, `amount` in USD, and `unit` (for example PER_MONTH).
   - `create_microsoft_promotion_extension`: `occasion` (NONE if none), `url`, `item` 1-20, `category_type` with its amount or percent, `details_type` (NONE, ON_ORDERS_OVER, PROMO_CODE with a code up to 15), and `start_date` and `end_date` as `yyyy-MM-ddTHH:mm:ss.SSSZ`.
   - `create_microsoft_image_extension` (BETA): 1-20 `image_library_ids`, `alternative_text` up to 90, `display_text` up to 35.
   - `create_microsoft_business_logo_extension` (BETA): one `image_library_id`, `business_name` up to 25, `domain_name` up to 50.
10. Image IDs come from `search_library_creatives_by_name` with `contentTypes: "IMAGE"`. If an image isn't in the library yet, it must be uploaded first.

## Decision rules

| Type | Target per campaign | Verdict when below |
|---|---|---|
| Sitelinks | 4 or more, each to a different live page | **ADD** |
| Callouts | 4 or more, specific (numbers, terms) | **ADD** |
| Structured snippet | 1 or more, 3+ values | **ADD** |
| Price | only with public, current pricing | **ADD** or **SKIP** |
| Promotion | only for a real, dated offer | **ADD** or **SKIP** |
| Image, logo | optional; BETA | **OPTIONAL** |
| Existing extension to a dead or off-offer page, or an expired promotion | n/a | **REMOVE** (detach) |
| Present and correct | n/a | **KEEP** |

Judgement notes:
- Sitelinks to the same URL as the ad add little. Prefer pricing, demo, case studies, integrations.
- Generic callouts ("Great Service") waste space. Use concrete proof ("SOC 2 Type II", "Setup In 1 Day").
- If mirroring Google, check that each Google line fits Microsoft limits; rewrite rather than truncate.

## Confirmation gate

Show one preview:
- each new extension: type, every text field with its character count, URL, and the campaigns it will attach to
- each REMOVE: extension ID, campaign ID, and why
- campaigns that are Precision (manual attach) listed apart
- credits: 5 per create, 5 per attach or remove call

Ask for approval of all, some (by row), or none. Then:
1. Run the create calls. They return an empty body, so call `list_extensions` with `channel: "MICROSOFT_ADS"` and `types` to find each new internal `id` (not `externalId`).
2. `add_extensions_to_native_campaign` with `campaign_id`, `channel: "MICROSOFT_ADS"`, and the `extension_ids`. It is additive and safe to re-run.
3. Detaching is a separate yes: `remove_extensions_from_native_campaign` with the same channel. The extension stays in the library.
4. Run attach last. `add_and_edit_native_campaign_elements` clears extension attachments, so if anything edits the campaign later, re-attach.

## Verify and receipt

- `list_extensions` again: confirm each new ID exists with the right text.
- `get_campaign_by_wizard_id`: confirm attachments where the payload shows them; otherwise report "attached per tool response; not readable in payload".
- Receipt per extension: ID, type, text, campaigns attached, status.
- Undo: `remove_extensions_from_native_campaign` with the IDs from the receipt.

## Output

```
Account: <name> | Microsoft Ads | Campaigns: N (native M, Precision P)
Summary: L extensions in library; A ADD, R REMOVE, K KEEP; coverage before → after.

| Campaign | Sitelinks | Callouts | Snippets | Price | Promo | Image/Logo | Verdict |
New extensions
| Type | Text (chars) | URL | Attach to | ID after create |
Manual steps (Precision campaigns): <list>
```

## Rules

- Always pass `channel: "MICROSOFT_ADS"`; Google extensions never serve on Microsoft.
- Never submit a line over its limit; count, don't estimate.
- Never invent URLs, prices or promotions.
- Never attach to a Precision campaign through this MCP; give UI steps instead.
- Approval covers only the previewed rows.
