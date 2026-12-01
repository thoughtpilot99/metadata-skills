---
name: linkedin-channel-settings-tuner
description: Use this skill when the user wants to review or change the LinkedIn channel settings of a Draft campaign in Metadata: native objective, bidding optimization goal (including Reach), auto or manual bid, and the LinkedIn conversion actions it optimizes toward. It reads the current settings, checks them against the campaign goal and ad types, proposes the right combination, applies it only after approval, and shows before and after. Trigger phrases include "change the LinkedIn objective", "optimize for reach on LinkedIn", "set a manual bid", "which conversions should this campaign use", "LinkedIn campaign settings", "switch to auto bid".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected. Works on Draft campaigns only.
---

# LinkedIn channel settings tuner

Reads a Draft campaign's LinkedIn channel settings, checks they fit the campaign goal and the ads in it, and fixes them behind approval. The output is a before and after table and a readiness check. Built for campaign managers finishing a build before launch.

These settings lock at launch: the platform rejects changes once a campaign is Launching or Launched. The common mistake is setting an objective that some ad on the channel can't run under, which then fails validation at launch.

## Inputs

- **Required:** the campaign name or ID.
- **Recommended:** the goal in plain words (reach a list, drive site visits, get leads); a manual bid amount if the user wants one.
- **Optional:** specific conversion actions to track.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: LinkedIn connected.
4. `get_credit_balance`: about 5 credits per update.

## Step 1: Read the campaign

5. `search_campaigns_by_names` with `campaign_names`. Act only on an `exact_match`; otherwise ask which one.
6. Stop if `statusLabel` is not Draft. Say the settings can't be changed after launch; the route is a duplicate Draft.
7. `get_campaign_by_wizard_id` with `campaign_id`: read campaign goal (CPL or CTR), the LinkedIn channel's objective, bidding optimization goal, bid strategy and amount, conversion actions, ad types and offers.
8. `get_ad_details` for the channel's ads if ad types are not clear.
9. `list_linkedin_conversions` for available conversion ids, enabled flags and `last_received_at`.

## Step 2: Work out the right settings

| Campaign and ads | Objective | Optimization goal | Bid |
|---|---|---|---|
| Lead Gen (CPL), any ads | Derived from offer at launch (form → LEAD_GENERATION, landing page → WEBSITE_CONVERSION); not settable | n/a | AUTO_BID |
| Brand Awareness, ABM list, reach matters | BRAND_AWARENESS | REACH | AUTO_BID |
| Brand Awareness, broad audience | BRAND_AWARENESS | IMPRESSIONS | AUTO_BID |
| Brand Awareness, goal is site traffic | WEBSITE_VISIT | LANDING_PAGE_CLICKS | AUTO_BID |
| Brand Awareness, all video | VIDEO_VIEW (or ENGAGEMENT) | VIDEO_VIEWS (ENGAGEMENT takes ENGAGEMENT_CLICKS or IMPRESSIONS) | AUTO_BID |
| Has Message ads | WEBSITE_VISIT only | IMPRESSIONS | AUTO_BID |
| Has CTV ads | Locked to BRAND_AWARENESS / REACH | Locked | AUTO_BID required |
| Has Document ads | Locked by the ads | Locked | AUTO_BID |
| Spotlight or Text ads | as above | as above | MANUAL_BID required |

- Changing the objective resets the optimization goal to that objective's default, so send both together.
- Conversation and message ads always bid on IMPRESSIONS.
- Conversions: select enabled ones that fired in the last 30 days and match the offer's thank-you or key page. The UI shows this picker only for landing page offers with an objective other than Brand Awareness.

## Decision rules

| Finding | Verdict | Action |
|---|---|---|
| Settings match the table | **KEEP** | No change |
| Objective does not fit an ad type on the channel | **FIX: BLOCKER** | Change objective (launch would fail) |
| Brand Awareness on ABM list optimizing IMPRESSIONS | **TUNE** | Switch to REACH to spread delivery across accounts |
| Conversion selected is disabled | **FIX: BLOCKER** | Replace it |
| Landing page offer with no conversion selected | **TUNE** | Falls back to the account's default Insight Tag URL match; select a firing conversion for clearer optimization |
| Manual bid without user-given amount | **ASK** | Get the amount, or keep AUTO_BID |

Manual bids are for experienced users with a known CPC ceiling; AUTO_BID is the platform default and the safer choice. This is a rule of thumb.

## Not settable anywhere in Metadata

Frequency caps, LinkedIn Audience Network on or off, audience expansion (always off at launch), Thought Leader Ads, and geo targeting (it lives on the audience or target group). Say so instead of promising them.

## Confirmation gate

1. Preview: campaign ID and name, status Draft, each setting current → proposed (objective, optimization goal, bid strategy, bid amount and currency, conversion action ids and names), the reason per change, 5 credits.
2. Ask for explicit approval. The user may approve some settings only.
3. On approval: `update_linkedin_channel_settings` with `campaign_id` and only the approved fields (`objective`, `bidding_optimization_goal`, `bid_strategy`, `bid_amount`, `conversion_action_ids`). Omitted settings keep their value. `conversion_action_ids` replaces the whole selection; [] clears it.
4. Read `applied` and `errors` in the response. Report partial failures plainly.

## Verify and receipt

- `get_campaign_by_wizard_id` again: show every setting before → after.
- `check_campaign_launch_readiness`: list blockers; if `verified` is false, say the check could not run, never "ready".
- Undo: call `update_linkedin_channel_settings` with the saved before values, behind the same gate.

## Output

```
Account: <name> | Campaign: <name> (ID <id>, Draft, goal <CPL/CTR>) | Currency: <cur>
Summary: <k> settings changed, <b> blockers fixed, readiness <result>.

| Setting | Before | After | Why |
Not settable here: <items the user asked about>
```

## Rules

- Draft campaigns only. Never try to change a launched campaign.
- Never set an objective on a Lead Gen campaign; it comes from the offer.
- Never select a disabled or never-fired conversion without telling the user.
- Never set MANUAL_BID without a bid amount the user gave.
- Never change settings without approval for the exact values previewed.
