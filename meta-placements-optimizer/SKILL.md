---
name: meta-placements-optimizer
description: Use this skill when the user wants to decide where their Facebook and Instagram ads should serve: feed, Stories, Reels, Explore, search or Threads. It reviews placement results and creative fit, picks automatic or a manual placement set per channel, and applies it with update_meta_placements after approval. It is honest that placement-level results are not in the MCP and that edits work on Draft campaigns only. Trigger phrases include "optimize Meta placements", "turn off Audience Network", "only run on Instagram feed", "Reels and Stories only", "where do my Facebook ads show", "placement settings", "automatic placements".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected. Placement edits need the destructive scope and a Draft campaign.
---

# Meta placements optimizer

Chooses the right placement setup for each Facebook and Instagram channel in a Metadata campaign and applies it. The output is a per-placement verdict table, the chosen setup per channel, and a receipt with the previous setting so it can be reversed.

Two limits shape this skill, and it states them up front:
- **No placement-level results through the MCP.** Metadata's reports break down by ad, audience, offer and creative, not by placement. For real placement numbers, the user exports Meta Ads Manager's placement breakdown (spend, impressions, clicks, leads per placement) and pastes it. Without it, the skill decides from creative fit and ad format results only, and says so.
- **`update_meta_placements` edits Draft campaigns only.** A launched campaign rejects the change. For a live campaign the path is a duplicate Draft, which then needs its own launch decision.

## Inputs

- **Required:** a campaign name or ID.
- **Recommended:** Meta Ads Manager placement breakdown for the last 30 days; target CPL.
- **Optional:** surfaces the user wants on or off, "recommend only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Facebook/Instagram connected.
4. `get_credit_balance` if a duplicate will be made.

## Step 1: Read the campaign

5. `search_campaigns_by_names` (check `exact_match`), then `get_campaign_by_wizard_id`: status, enabled Meta channels, ad groups, offer types, goal.
6. Status gate: Draft → editable. Launched or Launching → only via a duplicate (Step 4).

## Step 2: Gather evidence

7. Creative fit: `get_ad_details` on the channel's ads, and `fetch_creative_details` on their creatives for width and height. Count vertical (9:16), portrait (4:5) and square or landscape assets.
8. Format results: `performance_metrics` with `endpoint: "creative"`, `channels: ["FACEBOOK"]`, last 30 days, to compare vertical vs square creatives as a rough proxy for Stories/Reels vs feed.
9. If the user pasted a placement breakdown, compute CPL and CTR per placement from it, and label it "from Meta Ads Manager export".

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| Placement spend at least 2× target CPL (or $150) with 0 leads | **EXCLUDE** | Leave it out of the manual list |
| Placement CPL over 1.5× channel CPL with 5+ leads | **EXCLUDE** | Leave it out |
| Placement CPL at or under channel CPL | **KEEP** | Include |
| Under 50 clicks or under 5 leads | **LOW DATA** | Keep as is |
| No 9:16 creative in the channel | **NO FIT** | Exclude Stories and Reels, or make vertical creative first |
| Under about $50/day per channel and no clear losers | **AUTO** | Let Meta place; small budgets need signal |

Rules of thumb, not Metadata guarantees. Review Audience Network and Reels separately: they often drive cheap clicks with weak B2B leads.

Audience Network has no code in this tool. MANUAL mode serves only on the listed surfaces, so any manual list turns Audience Network off. AUTO lets Meta use everything.

## Step 3: Build the setting

Codes: Facebook FB_FEED, FB_STORIES, FB_REELS, FB_SEARCH_RESULTS. Instagram IG_FEED, IG_PROFILE_FEED, IG_EXPLORE, IG_EXPLORE_HOME, IG_STORIES, IG_REELS, IG_SEARCH_RESULTS. Threads TH_THREADS_STREAM.

Validate before sending:
- FB_STORIES and FB_SEARCH_RESULTS need FB_FEED.
- IG_PROFILE_FEED, IG_SEARCH_RESULTS and IG_EXPLORE need IG_FEED; IG_EXPLORE_HOME needs IG_EXPLORE; TH_THREADS_STREAM needs IG_FEED.
- An INSTAGRAM channel takes IG_* only. IG_* or TH_* on a FACEBOOK channel works only on accounts with unified placements; expect a rejection otherwise.
- IG_PROFILE_FEED is not allowed on Lead Gen (CPL) campaigns.
- AUTO is rejected while the channel has ad groups.
- Per-ad-group placements cannot be edited here; send the user to the campaign page for that.

## Step 4: Apply

10. Draft: `update_meta_placements` with `campaign_id`, `channel` (FACEBOOK or INSTAGRAM) and `mode` AUTO, or MANUAL with `placements`. One call per channel.
11. Live campaign, only if the user wants it: `duplicate_campaign` with a clear new name (a new Draft, spending nothing), then step 10 on the new ID. Launching the copy and pausing the original are separate decisions outside this skill.

## Confirmation gate

Show per channel: campaign ID and name, status, current mode and placements, new mode and placements, which surfaces turn off (including Audience Network under MANUAL), and the evidence source. One approval per channel change. A duplicate gets its own approval (new name, 5 credits). Approval never carries to the next change.

## Verify and receipt

- The response returns `previous` and `applied`; show them as before → after.
- `get_campaign_by_wizard_id` to re-read the channel.
- Undo: call `update_meta_placements` again with the `previous` mode and placements (while still Draft).
- Report any companion-rule error exactly as returned, with the fix.

## Output

```
Account: <name> | Campaign: <name> (ID, status) | Evidence: <export or creative-fit only>, <window>
Summary: FB <AUTO or n surfaces>, IG <AUTO or n surfaces>; Audience Network <on or off>.

| Placement | Spend | Leads | CPL | CTR | Creative fit | Verdict |
| Channel | Before | After |
```

## Rules

- Say plainly that placement results come from a Meta export, not the MCP.
- Never edit a launched campaign; offer a duplicate Draft instead.
- Never send a placement list that breaks a companion rule.
- Never add IG_PROFILE_FEED to a Lead Gen campaign.
- Never exclude a placement on LOW DATA.
- State the window and currency on every figure.
