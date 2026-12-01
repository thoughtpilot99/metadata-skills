---
name: meta-ai-creative-studio
description: Use this skill when the user wants on-brand, editable AI creatives for Facebook and Instagram, sized for feed and stories, and wants to review previews before anything is saved. It generates layered flexible creatives, iterates on background and copy, resizes existing images to Meta sizes, and saves only approved designs to the creative library. Trigger phrases include "make Meta creatives", "design Instagram story ads", "Facebook ad images", "resize this for stories", "new background for this creative", "editable ad creative", "brand creative for Instagram".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude and a brand kit for the domain. No ad channel connection is needed to make creatives.
---

# Meta AI creative studio

A design loop for Facebook and Instagram creatives. It makes layered, editable drafts in Metadata's brand style, sized for Meta's feed and story canvases, lets the user approve or refine each preview, and saves only the approved ones to the creative library. The output is a set of library image IDs ready for ads.

Two traps matter here. Story creatives get text hidden under Instagram's interface when copy sits too close to the top or bottom. And resizing a square image to 9:16 by cropping cuts off text and logos. This skill regenerates at the native shape instead.

## Inputs

- **Required:** company domain and what the creative is for (offer or message).
- **Recommended:** headline and CTA text, formats needed (default feed 1:1, feed 4:5, story 9:16).
- **Optional:**
  - style words (copied verbatim into `style`)
  - reference image URLs (up to 12)
  - existing images to resize instead of generate
  - number of options per format (default 2)

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: informational only; creatives need no channel connection.
4. `get_credit_balance`. `generate_brand_creative` costs 25 and `edit_brand_creative` 10. Flexible generation and background tools are not in the shared credit table, so read `get_credit_transactions` after the first call and use that real figure in later previews.
5. `get_brand_kit` for the domain. If it is missing, say so; generation will build one, which costs extra.

## Step 1: Generate layered drafts

6. `generate_flexible_brand_creative` per format and option:
   - `platform: "facebook"` or `"instagram"`; `aspect_ratio` `1:1` (1080x1080), `4:5` (1440x1800) or `9:16` (1080x1920).
   - `headline` at most 45 characters and 8 words; `cta` short enough for one button line; add `subheadline` (90) only if it adds a fact.
   - In a batch, vary `background_tone` (light, mid, dark) and `layout` (column, centered) so no two drafts look alike.
7. Show each draft: background URL, layer text, canvas size, and any warning the tool returned.

## Step 2: Review each preview

Give each draft one verdict from the table below, then loop until every draft is APPROVE or REJECT.

## Decision rules

| What the reviewer sees | Verdict | Tool |
|---|---|---|
| Looks right | **APPROVE** | Save in Step 3 |
| Copy wrong, layout fine | **EDIT TEXT** | Change the layer text in the document; no AI call |
| Scene wrong, text fine | **NEW BACKGROUND** | `regenerate_flexible_background` with the same `aspect_ratio` |
| Scene mostly right, one flaw (glare, clutter) | **FIX BACKGROUND** | `fix_flexible_creative` on the background URL |
| Flat image needs a copy or element change | **EDIT FLAT** | `edit_brand_creative` (10 credits) |
| Existing image needed at another size | **RESIZE** | `resize_image` |
| Off brand or illegible | **REJECT** | Regenerate with new instructions |

Story check (rule of thumb): on 1080x1920, keep headline, CTA and logo out of the top 250 px and bottom 340 px, where Instagram's interface sits. A story draft that breaks this gets EDIT TEXT or NEW BACKGROUND with `layout: "centered"`.

Resize rules:
- Use `fit: "pad"` (default) to keep the whole image. Use `crop` only when no text or logo sits near the trimmed edges, and name `crop_focus`.
- If the result reports `upscaled: true`, the image will look soft. Generate a native version at that size instead.
- Meta sizes: feed 1080x1080 or 1440x1800, stories and reels 1080x1920.

## Step 3: Save approved designs

8. `render_flexible_creative` with the approved document as `design` and a clear `name` that ends in a file extension (e.g. "acme-ig-story-demo-v1.png"). The server describes this as the editor's save path, so the user may also save from the editor instead. This flattens it to a PNG identical to the preview and uploads it to the library, returning the library image ID. When re-saving a design, pass the old ID as `archive_library_image_id` so the old PNG is retired.
9. Outputs of `edit_brand_creative`, `fix_flexible_creative` and `resize_image` are temporary URLs outside the library. Save approved ones with `upload_image_creative` (with `names`), which gives a new library ID.

## Confirmation gate

Ask before each paid or saving step:
- **Generation batch:** formats, number of options, estimated credits.
- **Save:** each design's name, canvas size, and whether an old library image will be archived. Rendering is a write to the library; archiving the superseded image happens only after the new upload succeeds.

Approval covers only the designs listed. Never save a draft the user has not approved.

## Verify and receipt

- `search_library_creatives_by_name` with `contentTypes: "IMAGE"` and the saved name: confirm each ID, width and height.
- `fetch_creative_details` on each ID for size and format.
- Undo: an archived superseded image can be restored in the platform; nothing in an existing ad changes, because ads keep their own creative.
- Report any failed render or upload by name.

## Output

```
Account: <name> | Domain: <domain> | Credits used: <n> (from transactions)
Summary: <a> approved, <r> rejected; saved <s> images to the library.

| Design | Format | Size | Verdict | Preview URL | Library ID |
```

Next step suggestion: build ads from these IDs with meta-b2b-campaign-builder.

## Rules

- Never save to the library without explicit approval of that design.
- Never crop a creative with text near the edge; pad or regenerate.
- Respect copy limits; shorten and resend when a limit error names the field.
- Keep the brand kit's colors and logo unless the user asks otherwise.
- Images are not ads. Say so, and point to the ad-building step.
- Copy the user's style words verbatim into `style`; never paraphrase them.
