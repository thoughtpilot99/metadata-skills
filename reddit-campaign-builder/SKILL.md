---
name: reddit-campaign-builder
description: Use this skill when the user wants to build a Reddit campaign in Metadata from a target group, a landing page offer, image or carousel ads and a daily budget. It checks every ingredient, fixes the Reddit-specific traps (landing page offers only, CLICKS objective for lead gen), creates the campaign as a Draft behind approval and runs the launch readiness check. It never launches. Trigger phrases include "build a Reddit campaign", "set up Reddit ads", "draft a Reddit campaign", "put this offer on Reddit", "Reddit lead gen campaign", "launch-ready Reddit draft", "create campaign for subreddits".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Drafts build without a live Reddit connection; launch needs Reddit connected.
---

# Reddit campaign builder

Assembles a complete Reddit campaign in Metadata as a **Draft**: a Reddit target group, a Landing Page offer, Reddit image or carousel ads, a channel daily budget and the right Reddit settings. It ends with a readiness report, not a launch. It is for operators who want a Reddit test built correctly the first time.

The trap: Reddit has no native lead form. A Lead Gen offer in the Reddit slot is accepted by the server and then never serves. This skill only ever puts Landing Page offers on Reddit.

## Inputs

- **Required:** the landing page URL (or the domain plus offer type, such as demo or guide) and who to target (an existing Reddit target group name, or a buyer description).
- **Recommended:**
  - daily budget (default $50/day, the platform default; minimum $10)
  - dates (default: start tomorrow, run 30 days)
  - budget group (default: ask which existing one; never invent one)
- **Optional:** campaign name (default `RD <offer> <month year>`), existing ad names, campaign type (default Lead Gen).

Ask for missing required items in one message.

## Step 0: Preflight

1. `get_current_date`: compute start and end dates.
2. `get_account_details`: name the account.
3. `get_integrations_status`: record REDDIT status. Do not stop if it is disconnected; the draft builds without it. Say it will block launch.
4. `get_credit_balance`: the build costs about 10 for the campaign plus 5 per offer, ad or target group created. Stop if the balance is below the estimate.
5. `list_budget_groups`: pick the group by exact name.

## Step 1: Targeting

6. `list_target_groups` with the given name. Confirm the row's channel is REDDIT. If none exists, build one: `search_reddit_criteria` (communities, interests, locations), `estimate_target_group` with `channel: "REDDIT"`, then `create_reddit_target_group` behind the gate. Never save a group with `isMatchCountTooSmall: true`.

## Step 2: Landing Page offer

7. `get_offer` (prefer `offer_id`) for any offer the user named. Accept it only if it is a Landing Page offer.
8. If a new offer is needed: use the user's URL verbatim; only when there is no URL call `find_offer_url` with domain and `offer_type`. On `success=false`, stop and ask for a URL; a Lead Gen form is not an option on Reddit.
9. `create_update_offer` with `offer_type: "Landing Page"`, `goal: "CPL"`, `landingPageUrl`, `thankYouUrl`, and `fields` including `EMAIL`. Omit `channel`. Name under 50 characters, ASCII letters, digits and allowed punctuation only.

## Step 3: Ads

10. `search_ads_by_names` for existing ads. Keep only rows with `channelType` REDDIT.
11. New single-image ads: `upload_image_creative` (pass `names`), then `create_update_image_ad` with `channels: ["Reddit"]`, `redditHeadline` (max 300), `redditCTA` from the Reddit list (Learn More, Download, Sign Up, Get a Quote and so on), and `redditDisplayURL` (max 100). The Reddit image ad has no body text field, so the headline carries the message.
12. Carousels are built with `create_update_carousel_ad`. The campaign schema documents Reddit ads from the image and video tools only, so attach a carousel ID and check it appears in the draft; if it does not, report it and keep the image ads.
13. Aim for 2 to 3 ads with different angles. Each audience × ad × offer becomes its own experiment.

## Step 4: Create the draft

14. `create_campaign` (Precision Optimization) with a `campaign_data` object holding `campaignType`, `name`, `startDate`, `endDate`, `budgetGroup`, and a `reddit` block: `target_groups` (names), `ads.list` (IDs), `offers` (Landing Page IDs only), `dailyBudget`. Use `reddit.audiences` only when Reddit is connected; on a disconnected Reddit they resolve to nothing.
15. Server conflict to know: the schema says Lead Gen campaigns forbid Landing Page offers, yet Reddit accepts only Landing Page offers and the same schema runs Reddit Lead Gen campaigns on CLICKS. If the server refuses, show the refusal and offer Brand Awareness with a CPL-goal Landing Page offer instead. Never swap in a Lead Gen offer.
16. A name clash returns `refusal="name_taken"`: retry once with a suffix. On `success=false` with `errors[]`, the shell still exists; report it and offer cleanup.
17. Settings: Lead Gen sets CLICKS and AUTO_BID automatically. To change comments, placements or pixel, use `update_reddit_channel_settings` on the Draft, behind its own preview.

## Step 5: Readiness

18. `check_campaign_launch_readiness`. If `verified=false`, say "the readiness check could not run", never "ready". List blockers per channel, including a missing Reddit connection.

## Decision rules

Reach and experiment-count lines are rules of thumb; the $10 minimum is a platform rule.

| Check | Verdict | Action |
|---|---|---|
| Offer is Lead Gen, or `find_offer_url` failed | **BLOCK** | Stop; need a Landing Page URL |
| Target group `isMatchCountTooSmall` or under 100K reach | **FIX** | Widen before building |
| dailyBudget under $10 | **FIX** | Raise to at least $10 |
| Fewer than 2 ads | **WARN** | Build anyway; note a weak test |
| Experiments = groups × ads × offers over 12 | **ASK** | Confirm the count or cut ingredients |
| Readiness `is_launchable` true and `verified` true | **READY TO LAUNCH** | Hand back; do not launch |

## Confirmation gate

Show one preview before any write: target group (reach), offer (type, URL), each ad (name, headline, CTA, image), campaign name, dates, budget group, Reddit daily budget, experiment count, objective, and total credits. Ask for approval of the whole build, or item by item. Creating the target group, offer, ads and campaign are covered only by this preview; a later change to settings gets its own. This skill never calls a launch tool. To go live, the user runs a launch flow that requires typing YES, LAUNCH REAL CAMPAIGN.

## Verify and receipt

- `get_campaign_by_wizard_id`: show channel REDDIT, target groups, ads, offers, daily budget, status Draft.
- Receipt: every ID created, credits used, campaign URL.
- Undo: `archive_campaigns` for the draft, `remove_ad_from_campaign` or `remove_target_groups_from_campaign` for single items.

## Output

```
Account: <name> | Campaign: <name> (<id>) | Status: Draft | Reddit: <connected or not>
Summary: <N> experiments, $<daily>/day on REDDIT, <dates>.
| Ingredient | Name | ID | Check |
Readiness: <summary> | Blockers: <list or none>
```

## Rules

- Reddit slot gets Landing Page offer IDs only. Never pass `channel: "REDDIT"` to `create_update_offer`.
- Every community and location comes from `search_reddit_criteria`.
- New campaigns stay Draft. Never call `launch_campaign` from this skill.
- Never call a draft ready when `verified=false`.
- Never invent a budget group or a monthly cap.
