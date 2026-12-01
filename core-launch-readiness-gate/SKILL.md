---
name: core-launch-readiness-gate
description: Use this skill when the user wants to launch a draft Metadata campaign safely. It finds the exact draft, runs the platform launch readiness check per channel, turns blockers into a fix list, shows the budget and channels that will go live, and launches only after the user types YES, LAUNCH REAL CAMPAIGN. It handles campaigns queued while audiences sync and re-checks spend about 30 minutes after a real launch. Trigger phrases include "launch my campaign", "is my campaign ready", "go live", "pre-launch check", "what is blocking launch", "launch readiness", "push the draft live".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, every campaign channel connected, and the destructive scope (launch:campaigns) on the API key.
---

# Launch readiness gate

The last step before real money moves. It confirms the right draft, proves it is ready per channel, makes the spend explicit, and launches only on an exact typed phrase. After launch it tells the truth about the state: live and spending, queued while audiences sync, or failed.

The trap: launching a campaign found by a partial name match, or calling a queued campaign "live". `search_campaigns_by_names` returns neighbours like "<name> v2", and a launch that returns `waitingAudiencesToLaunch: true` is still a Draft.

## Inputs

- **Required:** the campaign name or ID. If the user gives neither, list drafts and ask.
- **Recommended:** none.
- **Optional:** "check only", which stops before the launch gate.

## Step 0: Preflight

1. `get_current_date`: for start and end date sanity, and the 30-minute re-check.
2. `get_account_details`: name the account. A launch in the wrong client account is the worst outcome here.
3. `get_integrations_status`: every channel in the campaign must be connected. LinkedIn with `connectionPending: true` is **not** launch-ready. `reconnectRequired: true` can launch, but relay `action_required`.
4. `get_credit_balance`: `launch_campaign` costs about 25 credits. If `is_exhausted` is true, stop.

## Step 1: Find the exact draft

5. By name: `search_campaigns_by_names` with `campaign_names: [<name>]`.
   - Use the entry only if `exact_match` is true. Otherwise show the best match and `other_matches` (ID, name, status, visibility) and ask which one.
   - `statusLabel` must be Draft and `visibility` VISIBLE. Active, Paused or Completed means there is nothing to launch; say so.
   - With no name: `list_wizard_campaigns` with `status: "Draft"`, `sort_by: "createdDate"`, and let the user pick.
6. `get_campaign_by_wizard_id` if you only have an ID (the search `payload` already holds the same document). Read channels enabled, daily budget per channel, total daily budget, start and end dates, budget group, goal.

## Step 2: Readiness check

7. `check_campaign_launch_readiness` with `campaign_id`.
   - `verified: false`: say "the readiness check could not run". Never say ready. Do not launch on an unverified check.
   - Per channel: `launchable`, `blockers[]`, ads, audiences, offers, budget.

## Step 3: Fix list

Map each blocker to the fix, in this order:

| Blocker type | Fix |
|---|---|
| Channel not connected or pending | `connect_channel` link, behind its own approval (see gate) |
| No ads, or a Meta video without a saved video id | Rebuild or update the ad after the upload is ready, then re-check |
| No audience, or audience too small | Add or widen the audience (LinkedIn under 10K, Meta under 50K) |
| No offer, or Lead Gen offer on the wrong channel | Lead Gen offers are channel-locked; Google Ads and Reddit take Landing Page offers only |
| Budget missing or under $10/day per channel | Set the channel budget |
| Search channel with no keywords | Add keywords |
| Start date in the past or end date before start | Fix the dates |

After any fix, run `check_campaign_launch_readiness` again. Launch only when `verified` is true and `is_launchable` is true.

## Decision rules

| Readiness result | Verdict | Action |
|---|---|---|
| `verified: false` | **CHECK FAILED** | Do not launch; retry later |
| Any channel not launchable | **BLOCKED** | Show the fix list |
| All channels launchable, credits fine, connections fine | **READY** | Open the launch gate |
| READY but a channel has `reconnectRequired` | **READY WITH WARNING** | Open the gate; show the warning in it |
| Campaign not Draft | **NOT A DRAFT** | Nothing to launch |

## Confirmation gate

**Connection links** (only for a blocker the user asks to fix): preview the channel, then `connect_channel` with `channel` and `acknowledge_data_access: true`. Show the URL, wait for the user to finish OAuth, then re-run `get_integrations_status`. This approval does not cover the launch.

**Launch.** Show:

```
REAL CAMPAIGN LAUNCH
Account: <name> (<id>)
Campaign: <name> | ID <id> | exact match: yes
Channels going live: <list>
Daily budget: $<total>/day (<per channel>) | Flight: <start> to <end> | Total up to: $<daily × days or budget group cap>
Budget group: <name or none> | Goal: <CPL | CTR>
Readiness: verified, all channels launchable
Credits: about 25
This spends real money as soon as ads are approved. It is not a test.
Type exactly: YES, LAUNCH REAL CAMPAIGN
```

Launch only if the reply is exactly **YES, LAUNCH REAL CAMPAIGN**. "yes", "go" or "launch it" are not enough: ask again. Then call `launch_campaign` with `campaign_id`.

## Verify and receipt

Read the response before saying anything:
- `waitingAudiencesToLaunch: true` (status Draft): say the campaign is **queued, not live, and spending nothing**. It launches on its own when audiences finish matching, which can take up to 72 hours. It stays editable until then. Do not give the monitoring checklist.
- `success: false`: report the error; the campaign stays Draft.
- `requires_confirmation`: nothing launched. Show the budget-group impact it returns and stop. Call again only after the user approves that impact and retypes the phrase, and pass `confirm_budget_impact: true` only if the tool's schema offers it.
- Launched: report the returned status, `live_channels` and `campaign_url`.

Re-check after about 30 minutes (ask the user to come back, or run it when they return; there is no wait tool):
1. `search_campaigns_by_names` for `statusLabel`.
2. `search_experiments` with `search_name` set to the campaign name: per experiment `statusLabel`, `spent`, `impressions`.
3. Verdicts: **DELIVERING** (impressions > 0), **PENDING REVIEW** (Active, no impressions yet; channels often review ads first), **PROBLEM** (Failed or Disconnected experiments; name them).

Undo: `manage_campaign` with `action: "pause"` (only when status is Active), behind its own approval.

## Output

```
Account: <name> | Campaign: <name> (<id>) | Checked: <date time> UTC
Verdict: <READY | READY WITH WARNING | BLOCKED | CHECK FAILED | NOT A DRAFT>

| Channel | Launchable | Ads | Audiences | Offers | Daily budget | Blockers |

Fix list
1. <blocker> | fix: <what> | channel: <x>
```

After launch: the state (live, queued, failed), then the 30-minute table: experiment, status, spend, impressions, verdict.

## Rules

- Never launch without the exact phrase YES, LAUNCH REAL CAMPAIGN in this conversation, for this campaign ID.
- Never launch a campaign that was not an `exact_match` or confirmed by ID.
- Never launch on `verified: false` or `is_launchable: false`.
- Never call a queued campaign live, launched or spending.
- Never treat a pending LinkedIn connection as ready.
- Never pass `acknowledge_data_access: true` unless the user asked for that connection.
- If the user said "check only", stop before the launch gate.
