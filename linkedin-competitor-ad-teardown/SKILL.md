---
name: linkedin-competitor-ad-teardown
description: Use this skill when the user wants to study competitors' LinkedIn ads and answer them. It takes LinkedIn Ad Library links or pasted ad copy, separates the user's own Metadata ads from competitor ads, tears each competitor ad down by angle, offer, format, hook and proof, compares them with the user's best LinkedIn ads, and writes a counter-creative brief. It can generate on-brand counter creatives on request and builds ads only after approval. Trigger phrases include "tear down competitor LinkedIn ads", "what are our competitors running on LinkedIn", "analyze these Ad Library links", "competitor ad teardown", "counter our competitor's ads", "LinkedIn ad library research".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Creative generation needs a brand kit; ad creation needs the LinkedIn channel connected.
---

# LinkedIn competitor ad teardown

Breaks competitor LinkedIn ads into their parts (angle, offer, format, hook, proof, CTA) and turns the gaps into a counter-creative brief. Optionally generates on-brand images and Draft ads. Built for product marketers and paid social leads.

**What the MCP can and can't do:** `resolve_linkedin_ad_library_links` maps Ad Library links only to ads launched through this Metadata account. A competitor's ad will never resolve; no tool can import or read it. So the competitor's content must come from the user: pasted copy, screenshots, or the public Ad Library page read in the browser. This skill still runs the resolver, because it catches the user's own ads mixed into the list and returns their real stats for comparison.

## Inputs

- **Required:** competitor ads as Ad Library links, pasted copy, or screenshots. Links alone are not enough: ask for the copy or image of each.
- **Recommended:** competitor names, your product's differentiators, the persona.
- **Optional:** "generate creatives" to produce counter images; the domain for the brand kit.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: LinkedIn status (needed only for building ads).
4. `get_credit_balance` if generating: 25 credits per image, 5 per upload or ad.

## Step 1: Sort the links

5. `resolve_linkedin_ad_library_links` with `links` (1 to 20 per call).
   - `found: true`: the user's own ad. Keep its `library_ad`, `stats` and campaign as a benchmark.
   - `found: false` with `reached_end: true`: not launched through Metadata, so a competitor or native ad.
   - `found: false` with `reached_end: false`: unclear; ask whether it is the user's own older ad before raising `max_pages`.

## Step 2: Your own benchmark

6. `performance_metrics` with `endpoint` ads, `channels` ["LINKEDIN"], `startDate`/`endDate` for the last 90 complete days, `sort` "cpl,asc", `minLeads` 5: take the top 5 by CPL. Repeat with `sort` "ctr,desc" and `minSpend` instead of `minLeads` for the top 5 by CTR.
7. `get_ad_details` on those IDs for headline, text and CTA.

## Step 3: Tear down each competitor ad

| Field | What to record |
|---|---|
| Angle | pain, gain, fear, proof, contrarian, category creation |
| Hook | first line or image headline, verbatim |
| Offer | demo, trial, report, webinar, tool, none; gated or not |
| Format | single image, video, document, carousel, conversation, thought leader post |
| Proof | numbers, logos, named customers, analyst badges, none |
| CTA | the button and the ask |
| Persona | who it speaks to, from the copy |
| Funnel stage | ToFu, MoFu, BoFu |

Then group the ads: which angles repeat (their positioning) and which offers dominate.

## Decision rules

| Pattern | Verdict | Counter move |
|---|---|---|
| Competitor owns an angle across 3+ ads | **AVOID** | Don't fight on it; pick a different angle |
| Competitor makes a claim your proof beats | **CONTRAST** | Lead with your number, no names |
| Their offers are all BoFu demos | **GAP: ToFu** | Gated research or tool for the same persona |
| Their ads show no proof | **GAP: PROOF** | Customer number or quote up front |
| Their format is single image only | **GAP: FORMAT** | Document or video version of your best angle |
| Your best ad already matches their angle with lower CPL | **DOUBLE DOWN** | New variants of your winner |
| Under 3 competitor ads supplied | **THIN SAMPLE** | Say the read is directional |

These are judgement rules, not Metadata guarantees. Ad Library shows what runs, not what works: treat competitor longevity as a weak signal only.

## Step 4: Counter-creative brief

8. Three concepts, each with: angle, hook line (under 25 characters for image text), headline (200 max), intro text (first 150 characters carry it), offer, format, CTA from the LinkedIn enum, and the proof point.

## Step 5: Optional creative generation

9. `get_brand_kit` with the domain. If none exists, tell the user that `generate_brand_creative` creates a brand kit from the domain first, and include that in the generation preview.
10. `generate_brand_creative` with `domain`, `headline` (25 characters or fewer), `instructions`, `platform` linkedin. Show every image URL. Generated images are not attached to anything.

## Confirmation gate

Generation and building are separate approvals.

1. **Generation:** preview the concepts and `headline` text per image, number of images, 25 credits each. Generate only after approval.
2. **Build:** after the user picks images, preview `upload_image_creative` (URLs and `names`) and each `create_update_image_ad` (one `ads_data` item per ad: `adName`, `creativeID` from the upload's returned `id`, `channels` ["LinkedIn"], `linkedinHeadline`, `linkedinText`, `linkedinCTA`, `linkedinDisplayURL`, `completionStatus` DRAFT), 5 credits each. Build only the approved ads.
3. Approval covers only the previewed items.

## Verify and receipt

- `get_ad_details` with each new ad ID: show name, headline, image, status DRAFT.
- Undo: `archive_ad` behind its own confirmation.

## Output

```
Account: <name> | Date: <date> | Benchmark window: <start> to <end> | Currency: <cur>
Summary: <n> links, <o> own ads resolved, <c> competitor ads torn down; main gap: <gap>.

Competitor teardown
| Competitor | Angle | Hook | Offer | Format | Proof | CTA | Stage |
Your benchmark
| Ad | CTR | CPL | Leads | Angle |
Counter brief
| Concept | Verdict it answers | Hook | Headline | Offer | Format | CTA |
```

## Rules

- Never say a competitor ad was imported or read through Metadata; it can't be.
- Never copy competitor copy, names, logos or trademarks into ads. Name competitors only if the user's legal team allows it.
- Never report competitor performance; Ad Library has none.
- Never generate or build without approval. Ads are created as DRAFT.
