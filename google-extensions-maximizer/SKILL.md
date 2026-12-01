---
name: google-extensions-maximizer
description: Use this skill when the user wants more and better Google Ads extensions (assets) on their search campaigns in Metadata. It audits the extension library by type, finds campaigns missing sitelinks, callouts, structured snippets, image, logo, price or promotion extensions, writes the missing ones within Google's character limits, attaches them to native-structure campaigns and removes stale ones, each behind an approval. Trigger phrases include "add sitelinks", "our ads have no extensions", "extension audit", "add callouts to Google", "set up a promotion extension", "remove the old sitelink", "maximize ad assets".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the GOOGLE_ADS channel connected. Attaching extensions works on native-structure (Channel First) campaigns only.
---

# Google extensions maximizer

Extensions give a search ad more space, more paths to click and more reasons to choose you. Creating one only puts it in the account library; it does not serve until it is attached to a campaign. This skill closes both gaps: it fills the library with what is missing and attaches the right extensions to each campaign. The output is a coverage matrix per campaign and a receipt for each change.

## Inputs

- **Required:** none. Default scope: every launched or Draft Google campaign.
- **Recommended:** the site's key pages (pricing, demo, case studies, integrations, contact), proof points, plan prices if public.
- **Optional:** a campaign filter, a time-bound offer for a promotion, logo and image library IDs.

## Step 0: Preflight

1. `get_current_date` (promotion dates must be today or later).
2. `get_account_details`: name the account.
3. `get_integrations_status`: Google Ads must be connected. If not, offer `connect_channel` with `channel` google and `acknowledge_data_access` true (only once the user asks to connect).
4. `get_credit_balance`: 5 credits per extension created or attachment call.

## Step 1: Library audit

5. `list_extensions` with `channel` GOOGLE_ADS, `size` 50, every page. Group by `type`: SITELINK, CALLOUT, STRUCTURED_SNIPPET, PRICE, PROMOTION, LEAD_FORM, AD_IMAGE, BUSINESS_LOGO. Names are auto-derived from content, so filter by `types`, not by name.
6. Flag promotions whose end date has passed and sitelinks pointing at pages that no longer exist (open the URL text; ask the user if unsure).

## Step 2: Campaign coverage

7. `list_wizard_campaigns` with `status` "Launched,Draft". For each Google campaign, `search_campaigns_by_names` (check `exact_match`) and read the structure and attached extensions from `payload` where present.
8. Mark the structure. **Native (Channel First)**: the MCP can attach and remove. **Precision (1×1×1)**: extensions bind per creative and the MCP has no tool for that; list what to attach and point the user to the Metadata UI.

## Step 3: Write what is missing

Targets per campaign: at least 4 sitelinks, 4 callouts, 1 structured snippet, plus image and logo when assets exist, and price or promotion when they apply.

- Sitelinks, `create_google_sitelink_extension`: `link_text` up to 25 characters, `description1` and `description2` up to 35 each, a deep `url`. Pages: pricing, demo, case studies, integrations, security, contact.
- Callouts, `create_google_callout_extension`: `callout_text` up to 25. Concrete claims ("SOC 2 Type II", "No Setup Fee"), not slogans.
- Structured snippet, `create_google_structured_snippet_extension`: `header` must be one of Google's predefined headers (for example "Services", "Types", "Brands"), with 3 to 10 `values` of up to 25 each.
- Image, `create_google_image_extension` (beta): 1 to 20 `image_library_ids` already in the image library. Upload first with `upload_image_creative` if needed.
- Logo, `create_google_business_logo_extension` (beta): one `image_library_id`, `business_name` up to 25.
- Price, `create_google_price_extension`: `price_qualifier` and 3 to 8 offerings, each with `header` and `description` up to 25, an `amount` in USD and a `unit`.
- Promotion, `create_google_promotion_extension`: `occasion` (NONE if none), `item` up to 20, `category_type` with its amount or percent, `details_type`, and `start_date`/`end_date` in `yyyy-MM-ddTHH:mm:ss.SSSZ`, both today or later.

Count characters on every field and show the count. The create tools return no new ID: re-run `list_extensions` after creating to get the internal `id` (not `externalId`).

## Decision rules

| Finding | Verdict | Action |
|---|---|---|
| Campaign with 0 sitelinks | **FAIL** | Create and attach 4 |
| 1 to 3 sitelinks, or no callouts, or no snippet | **ADD** | Fill to target |
| Promotion past its end date | **REMOVE** | Detach from the campaign |
| Sitelink to a dead or generic page | **REPLACE** | New sitelink, detach the old one |
| Precision campaign missing extensions | **UI ONLY** | List what to attach in the Metadata UI |
| Meets every target | **OK** | No change |

Price and promotion are only worth adding when prices or offers are public and true. Never invent a price or discount.

## Confirmation gate

Two previews, two approvals:
1. **Create:** each new extension with every field, its character counts and its type. Credits: 5 each. These sit in the library and serve nowhere yet.
2. **Attach or remove:** per campaign, its name and ID, the extension IDs and types to attach with `add_extensions_to_native_campaign`, and to detach with `remove_extensions_from_native_campaign`. Attaching changes what serves on live campaigns. Removing is destructive and is listed separately.

The user may approve some rows. One approval covers only what was shown.

Order matters: `add_and_edit_native_campaign_elements` rebuilds containers and clears extension attachments, so attach after any container edit, never before.

## Verify and receipt

- `list_extensions` with `types` to confirm each new extension exists, field by field.
- `search_campaigns_by_names` again to confirm attachments; the attach tool also reports already-attached IDs.
- Receipt per campaign: extensions before, attached, removed, after.
- Undo: `remove_extensions_from_native_campaign` for a wrong attachment; `add_extensions_to_native_campaign` to restore a removed one. Removing only unbinds; the library entry stays.

## Output

```
Account: <name> | Google campaigns: <n> (native <a>, precision <b>)
Summary: <f> FAIL, <d> ADD, <r> REMOVE or REPLACE, <u> UI ONLY.

| Campaign | ID | Structure | Sitelinks | Callouts | Snippets | Image | Logo | Price | Promo | Verdict |
```

## Rules

- Never attach to a Precision campaign through the MCP; it is not supported.
- Never pass `externalId` where an internal `id` is required.
- Never create a promotion with a past date or a discount the user did not confirm.
- Never assume a created extension serves; it serves only once attached.
- Microsoft extensions are separate library entries; never reuse a Google ID there.
