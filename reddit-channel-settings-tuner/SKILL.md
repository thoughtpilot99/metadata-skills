---
name: reddit-channel-settings-tuner
description: Use this skill when the user wants to review or change the Reddit settings of a Draft campaign in Metadata: objective, allow comments, feed and conversation placements, conversion pixel, or manual bid. It reads the current settings, checks them against the campaign goal and ad formats, proposes the right values, and applies them only after approval. Trigger phrases include "change Reddit objective", "turn off Reddit comments", "Reddit placements", "add the Reddit pixel", "set a Reddit bid", "Reddit campaign settings", "feed only on Reddit".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Works on Draft campaigns with the Reddit channel enabled; the platform rejects these edits once a campaign is launching or launched.
---

# Reddit channel settings tuner

Reads the Reddit channel settings of a Draft campaign, flags the ones that conflict with the campaign goal or its ads, proposes the correct values with a reason for each, and applies them behind approval. It is the last check before a Reddit draft goes to launch.

Defaults are set when the campaign is created: Lead Gen campaigns get the CLICKS (Traffic) objective with AUTO_BID; Brand Awareness gets IMPRESSIONS with MANUAL_BID. The traps are a Lead Gen draft moved off CLICKS (the platform needs CLICKS for landing pages), a Video Views objective with image ads in the channel, and comments left on for an ad that invites argument with nobody watching.

## Inputs

- **Required:** the campaign name or ID.
- **Recommended:** the change wanted, if any. With none, the skill audits and proposes.
- **Optional:**
  - the Reddit conversion pixel ID (from Reddit Ads Manager)
  - a manual bid amount
  - "review only"

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: note REDDIT status. Settings can be edited on a draft without a connection; launch will need one.
4. `get_credit_balance`: an update costs about 5 credits.

## Step 1: Find the campaign and read its state

5. `search_campaigns_by_names` with the name. Check `exact_match`; if false, show the matches and ask. Read `statusLabel`.
6. If the status is not Draft, stop: the platform rejects Reddit settings edits once launching or launched. Explain that changes need a new draft (for example via `duplicate_campaign`) or the Reddit Ads Manager.
7. `get_campaign_by_wizard_id`: read the Reddit channel block (enabled, bid strategy, daily budget, ads, offers) and the campaign goal. If the Reddit channel is not enabled, stop; this tool needs a campaign whose Reddit channel already exists.
8. `search_ads_by_names` (or `get_ad_details`) for the Reddit ads to learn their formats: IMAGE, VIDEO or CAROUSEL.
9. Settings the read does not show (some fields such as comments or pixel may not be in the payload) are written "not reported", never guessed.

## Decision rules

Step 2 compares each setting with these rules and writes a proposal.

| Condition | Verdict | Proposed value |
|---|---|---|
| Goal is Lead Gen (CPL) and objective is not CLICKS | **FIX** | `objective: "CLICKS"` (only objective allowed on Lead Gen) |
| Objective is VIDEO_VIEWABLE_IMPRESSIONS_6S and any non-video ad | **FIX** | CLICKS or IMPRESSIONS, or remove the non-video ads |
| Brand Awareness, objective IMPRESSIONS, no bid set | **SET** | a `bid_amount` from the user; never invent one |
| `bid_amount` given with CLICKS | **SKIP** | Ignored by the platform under AUTO_BID; say so |
| Ads with pricing, competitor or bold claims and nobody assigned to watch comments | **REVIEW** | `allow_comments: false`, or name an owner |
| Video ads in the channel and conversations placement on | **INFO** | Platform forces conversations off; nothing to do |
| Both placements off | **FIX** | Feed on (at least one must stay on) |
| Lead Gen draft with no conversion pixel | **WARN** | Add `conversion_pixel_id` if the user has one |
| Everything matches | **OK** | No change |

Notes:
- Comments are a judgement call. On Reddit, honest replies in comments can build trust; unanswered criticism under a paid post hurts. Leave them on only if someone will reply within a day.
- Feed is where most Reddit ad volume runs. Conversation placement shows ads inside threads; keep it on for reach unless a test shows poor CTR there.
- Pixels are created in Reddit Ads Manager; this MCP only attaches or clears one. An empty string clears it.

## Confirmation gate

Show one preview table: campaign ID and name, status Draft, and for each setting the current → proposed value with the reason. Include the bid strategy switch that comes with an objective change (CLICKS → AUTO_BID; IMPRESSIONS or Video Views → MANUAL_BID) and about 5 credits. Ask the user to approve all or some settings.

After approval, call `update_reddit_channel_settings` once with `campaign_id` and only the approved fields (`objective`, `allow_comments`, `placements`, `conversion_pixel_id`, `bid_amount`). Unspecified settings keep their values. If the response carries `errors`, report them and do not retry with different values without a new approval. The approval covers this campaign and these values only.

## Verify and receipt

- Read the response's `applied` block: it echoes exactly what was pushed. Show before → after from it.
- `get_campaign_by_wizard_id` again to confirm status is still Draft and the bid strategy changed as expected.
- `check_campaign_launch_readiness` to show whether the draft is launchable. If `verified=false`, say the readiness check could not run.
- Undo: call `update_reddit_channel_settings` again with the previous values from the receipt, while the campaign is still Draft.

## Output

```
Account: <name> | Campaign: <name> (<id>) | Status: Draft | Goal: <CPL or CTR>
Summary: <N> settings reviewed, <F> FIX, <W> WARN, <O> OK.
| Setting | Current | Proposed | Verdict | Reason |
```

Then the gate, the receipt and the readiness line.

## Rules

- Draft campaigns only. Never attempt these edits on a launched campaign.
- Lead Gen campaigns stay on CLICKS.
- Never invent a bid amount or a pixel ID.
- Send only approved fields; never resend unchanged settings "to be safe".
- Never call the draft ready when the readiness check returns `verified=false`.
- If "review only", skip the gate and change nothing.
