---
name: meta-creative-concept-matrix
description: Use this skill when the user wants a structured creative test for Facebook and Instagram, not one-off ads. It builds a matrix of angles, formats and hooks, picks the strongest cells, generates the creatives, turns them into ads and maps them to Metadata's 1x1x1 experiments with a budget and a winner rule. Trigger phrases include "creative testing plan for Meta", "concept matrix", "test angles on Facebook", "what creatives should we test", "Instagram creative test", "build a creative test", "angles by hooks".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected before any test can launch.
---

# Meta creative concept matrix

Turns "we need new Meta creative" into a test that can produce a real answer. It crosses angles, formats and hooks, keeps only the cells worth paying for, generates them on brand, builds the ads, and maps each one to a Metadata experiment so the test reads cleanly. The output is the matrix, approved ads, and a test plan with budget, duration and the rule for calling a winner.

On Meta, creative diversity beats micro-targeting. The trap is testing too many cells on too little budget, so nothing reaches significance. This skill sizes the test to the budget first.

## Inputs

- **Required:** company domain and the offer (what the click gets).
- **Recommended:** ICP in one line, target CPL, daily budget for the test.
- **Optional:** angles to include or ban, an existing Draft campaign to attach to, Facebook only or Instagram only.

Defaults: 3 angles × 2 formats × 1 hook each = 6 cells, $50/day per channel.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: note Facebook and Instagram state (needed only at launch).
4. `get_credit_balance`: each cell costs about 25 (image) + 5 (upload) + 5 (ad) = 35.
5. `get_brand_kit` for the domain.

## Step 1: Learn from what exists

6. `performance_metrics` with `endpoint: "creative"`, `channels: ["FACEBOOK"]`, last 90 days: which visuals and formats already won (CTR, CPL, `adFormat`). Instagram results come from `experiment_performance_stats` with `channels: ["INSTAGRAM"]`.
7. `search_experiment_recipes` with `channel: "facebook"` and the offer as `query`, for proven format and audience combinations.
8. `query_metadata_analytics_benchmarks` for typical Meta B2B CTR and CPL as priors (periodic data, not live).

## Step 2: Build the matrix

Dimensions:
- **Angles:** pain (cost of the problem), outcome (the result), proof (customer number or logo), contrarian (a belief to drop), comparison (old way vs new).
- **Formats:** feed square 1:1 (platform `facebook`), feed portrait 4:5 (platform `instagram`), story 9:16 (platform `instagram_story`). Meta carousel cannot be built through this MCP.
- **Hooks:** question, hard number, customer quote, bold claim.

Score each candidate cell 1 to 3 on ICP fit, proof available, and difference from what already ran. Keep the top cells up to the budget cap below. Never test two cells that differ in more than one dimension unless the user asks.

## Decision rules

| Check | Verdict | Action |
|---|---|---|
| Cells × 5 × target CPL is more than 30 days of budget | **CUT** | Drop the lowest-scoring cells until it fits |
| Fits in 14 days or less | **GO** | Build all kept cells |
| A cell repeats a past loser's angle and format | **DROP** | Replace it |
| Arm under 5 conversions or 1,000 impressions | **CONTINUE** | Do not call it |
| Winner at 90 to 95% confidence, 5+ conversions per arm | **WINNER** | Scale in steps of 20% or less |

Days to a readable result ≈ (cells × 5 × target CPL) ÷ daily budget. With no target CPL, use $150. These are rules of thumb.

## Step 3: Generate and build

9. `generate_brand_creative` per kept cell: `platform` from the format, `headline` under 25 characters carrying the hook, `instructions` naming the angle.
10. Show all previews in a grid labelled by cell (angle / format / hook). Ask which to keep or redo.
11. `upload_image_creative` for approved images with `names` like "CM_pain_1x1_question".
12. `create_update_image_ad` per image with `channels` ("Facebook", "Instagram" or both), `metaCTA` (APPLY_NOW, DOWNLOAD, GET_QUOTE, LEARN_MORE, SIGN_UP, SUBSCRIBE), the same CTA and landing URL on every cell so creative is the only variable, Instagram limits (text 125, headline 40), and `facebookHeadline` (250) whenever Facebook is a channel.

## Step 4: Map to experiments

Metadata's Precision structure (1x1x1) makes each audience × ad × offer its own experiment. For a clean creative test:
- one audience and one offer per channel, so experiments = ads;
- one Lead Gen form per Meta channel (FACEBOOK and INSTAGRAM forms are channel-locked; check with `get_offer`).

13. Attach to an existing Draft with `add_and_edit_campaign_elements` (`facebook.ads.list` / `instagram.ads.list` only; never send offers unless replacing them on purpose), or build a new Draft with `create_campaign` (`campaignType: "Lead Gen"`, a CPL budget group from `list_budget_groups`, `biddingOptimizationGoal: "META_LEADS_INSTANT_FORMS_LEADS"` for native forms).

## Confirmation gate

Two approvals:
1. **Generation:** the kept cells, image count and credits (cells × 35).
2. **Campaign write:** campaign name or ID, channels, ad IDs, audience, offer IDs with their channel, daily budget per channel, experiment count, credits (5 for an edit, 10 for a new campaign).

The user may approve part of the list. Approval covers only what was shown. Launching is not part of this skill.

## Verify and receipt

- `get_campaign_by_wizard_id`: list ads per channel and the experiment count.
- `check_campaign_launch_readiness` on a Draft; if `verified=false`, say the check could not run.
- Undo: ads can be archived with `archive_ad`; a new Draft spends nothing.

## Output

```
Account: <name> | Test: <campaign> (ID) | Budget: $<x>/day per channel (USD) | Read-out in ~<d> days
Summary: <k> of <n> cells kept; <k> ads built; winner rule: 5+ conversions per arm at 90 to 95% confidence.

| Cell | Angle | Format | Hook | Score | Preview | Ad ID | Experiment |
```

Then the test plan: duration, budget per experiment, when to check, what WINNER and CONTINUE mean.

## Rules

- Change one dimension at a time between cells.
- Never call a winner below the confidence and volume floor.
- Keep landing URL, CTA, audience and offer constant across cells.
- Never claim Meta carousels can be built here.
- Generated images are not ads until `create_update_image_ad` returns IDs.
