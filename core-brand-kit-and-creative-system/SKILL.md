---
name: core-brand-kit-and-creative-system
description: Use this skill when the user wants their brand set up properly in Metadata so every AI creative looks like them. It builds or loads the brand kit from the company website, reviews colours, fonts, logo, tone and messaging, fixes gaps after approval, writes a reusable creative brief, and can generate three test creatives for human review. Trigger phrases include "set up our brand kit", "match my brand", "check our brand colours and fonts", "why do the AI ads look off-brand", "write a creative brief", "make three test ads in our style", "add our mascot".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Setting a permanent logo needs elevated Metadata permissions.
---

# Brand kit and creative system

Turns a company domain into a checked brand kit and a one-page creative brief that any designer, agency or AI generator can follow. Optionally it produces three test creatives for approval. It is for the marketer who wants generated ads that look like their own brand, not like a template.

The trap: the kit has fonts listed, yet the creatives use the wrong typeface. Layered (editable) creatives read only `headline_font` and `body_font` (falling back to `primary_font`), per the `update_brand_kit` description. They ignore `secondary_font`, eyebrow, subtitle and CTA fonts and the legacy fonts list. Check those two fields first.

## Inputs

- **Required:** the company domain (for example "acme.com"). Use the one from `get_account_details` if the user doesn't give one.
- **Recommended:** a link to the brand guidelines, or 1 to 5 sample ad image URLs.
- **Optional:**
  - "brief only" (no creatives)
  - target platform for test creatives (default linkedin)
  - three headline ideas
  - a brand character to register, with image URLs

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the effective account and confirm the domain belongs to it.
3. `get_integrations_status`: note which ad channels are connected, so the brief covers the formats that will run.
4. `get_credit_balance`: a new kit costs about 10 credits and each test creative about 25.

## Step 1: Load or build the kit

5. `get_brand_kit` with `domain`. If it exists, review it in Step 2.
6. If it does not exist, or the user asks to refresh it, `generate_brand_kit` with `domain`, optional `brand_name`, optional `sample_ad_urls` (max 5), and `force_regenerate: true` only for a refresh the user asked for. One domain per call; never regenerate domains the user did not name. This is a write: state the cost and get a yes first.

## Step 2: Review the kit

Score each area with the decision rules below. Ask the user for anything the website cannot tell you, such as banned claims, legal lines and words they never use.

## Decision rules

Verdicts: **OK** (usable as is), **FIX** (present but wrong or incomplete: propose an edit), **MISSING** (empty: ask the user or fill from the website). Creatives wait until fonts, background and logo are OK.

| Area | What to check | Typical FIX |
|---|---|---|
| Colours | Primary, secondary, accent with hex, name and usage; text readable on the chosen background | Add usage notes; drop near-duplicates |
| Background | `website_background` set and right | Set the hex of the site background |
| Fonts | `headline_font` and `body_font` set and loadable (hosted or Google Fonts) | Set them; the result names a substitute if a font cannot load |
| Logo | Logos present; light and dark versions | Provide a clean logo URL (elevated permission) |
| Tone | One clear sentence, plus dos and donts | Rewrite from the user's own words |
| Messaging | 3+ value propositions, proof points, standard CTAs | Add from the website or the user |
| Characters | Each has rights confirmed | Remove any without rights |

## Step 3: Creative brief

Write the brief from the reviewed kit (format in Output). Each rule must be concrete: hex codes, font names, the headline formula, and "never" lines.

## Step 4: Test creatives (optional)

Propose three concepts that test different angles: one pain point, one proof point or number, one offer. For each, a headline of 25 characters or fewer (40 is the hard cap) and one line of instructions. Generate them only after the gate below, with `generate_brand_creative`: `domain`, `headline`, `instructions`, `platform`. Keep `include_logo` true unless the user says otherwise.

## Brand character (optional)

`register_brand_character` only after the user confirms in this conversation that the brand owns the character, or holds the rights and consent of the person shown. Pass `rights_confirmed: true` only then. A brand keeps at most 5 characters; 1 to 4 public image URLs; real public figures are refused. If the test render returns passed false, show the missed traits and ask for clearer images. To remove one, `remove_brand_character` with `domain` and `name`, behind its own approval.

## Confirmation gate

Three separate approvals, never bundled:

1. **Kit edits.** Preview each field: current → new. Warn that `logo_urls` replaces existing logos unless `remove_old_logos` is false, and that a permanent logo needs elevated permissions. Then `update_brand_kit` with `company_url` and only the approved fields.
2. **Test creatives.** Preview the three headlines, instructions, platform and about 75 credits. Then generate.
3. **Character.** Preview name, description and image URLs, and confirm rights.

One approval covers only what was previewed.

## Verify and receipt

- `get_brand_kit` again; show each edited field before → after. If a font was swapped for a substitute, say which.
- Show every creative image URL so the user can see it. Mark each "preview: not attached to any ad". AI images are never attached to ads automatically. To use one, upload it with `upload_image_creative`, then build the ad with `create_update_image_ad`. Those are separate, approved steps outside this skill.
- How to undo kit edits: `update_brand_kit` with the before values from this receipt. A logo override can be cleared with `clear_logos: true`.

## Output

```
Brand kit: <domain> | Reviewed: <date> | Status: OK n / FIX n / MISSING n

Creative brief
- Positioning: <one sentence>
- Tone: <one sentence> | Never say: <list>
- Colours: primary <hex name usage>; accent <hex>; background <hex>
- Type: headline <font, weight, case>; body <font>
- Logo: <placement, clear space, light/dark rule>
- Headline formulas: <2 to 3 patterns>
- Proof points: <list>
- CTAs: <standard labels>
- Do: <list> | Don't: <list>
- Per channel: LinkedIn 16:9 B2B; Facebook 1:1; Instagram 4:5

Test creatives (previews, human approval needed)
| # | Angle | Headline | Platform | Image URL | Approved? |
```

## Rules

- Never regenerate a kit the user did not ask to refresh.
- Never register a character without confirmed rights in this conversation.
- Never call a generated image an ad; it is a preview until a human approves it and it is uploaded.
- Never invent proof points or numbers; take them from the website or the user.
- Write "not set" for any kit field that is empty instead of guessing.
