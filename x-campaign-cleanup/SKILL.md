---
name: x-campaign-cleanup
description: Use this skill when the user wants to remove X (Twitter) ads or X audiences from multi-channel campaigns in Metadata, for example after stopping X, disconnecting it, or finding stale X items in old campaigns. It finds every campaign with X items, previews exactly what will be detached, removes them only after approval, and verifies each removal. It cannot build or edit X campaigns. Trigger phrases include "remove X from our campaigns", "clean up Twitter ads", "detach X audiences", "we stopped X, clean up", "remove Twitter from campaign", "stale X items in campaigns".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with a key that allows destructive changes. Removals are destructive.
---

# X campaign cleanup

Finds X (Twitter) ads and audiences still attached to Metadata campaigns and removes them behind an explicit approval, campaign by campaign, with a verified receipt. It is for teams that stopped X, or are moving X to X Ads Manager, and want their Metadata campaigns clean.

**Scope, stated first:** this MCP cannot create, launch or edit X campaigns or X ads. It can only detach X ads and X audiences from existing Metadata campaigns. To build on X, use X Ads Manager, or X's own MCP. X offers cannot be removed here: `remove_offers_from_campaign` does not accept TWITTER. `remove_target_groups_from_campaign` does not document TWITTER support, so this skill does not use it; X target groups go to the Metadata UI. Say so if they appear.

## Inputs

- **Required:** none. Default: scan every campaign that is not archived.
- **Recommended:** campaign names to limit the scan.
- **Optional:** keep a list of X items the user wants to leave in place; "report only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status` with `platformName: "Twitter"`: record X status. Removal works whether X is connected or not; note it in the report.
4. `get_credit_balance`: about 5 credits per removal call.

## Step 1: Find campaigns with X items

5. `list_wizard_campaigns` with `visibility: "VISIBLE"`, page through all (`size: 50`, read `totalPages`). If the user named campaigns, use `search_campaigns_by_names` instead and check `exact_match`.
6. For each candidate, `get_campaign_by_wizard_id` (or the `payload` from the search) and read the TWITTER channel: enabled, ad names in its ad groups, audience names in its groups. Copy names exactly.
7. Skip campaigns with no TWITTER items. Record each campaign's status: Draft, Active, Paused or Completed.

## Decision rules

Step 2 classifies every campaign found in Step 1.

| Condition | Verdict | Action |
|---|---|---|
| Draft or Completed campaign with X items | **REMOVE** | Detach in one batch per campaign |
| Active or Paused campaign with X items | **REMOVE, OWN GATE** | Separate approval per campaign; other channels keep running |
| X item the user asked to keep | **KEEP** | Leave it |
| X target group or offer only | **MANUAL** | Not removed by this skill (offers tool has no TWITTER; target-group tool does not document it); Metadata UI |
| Removing would leave the X channel with ads but no audience, or audiences but no ads | **NOTE** | Fine when removing all X items; flag when removing only some |

Notes:
- Removing X items never touches LinkedIn, Meta, Google, Microsoft or Reddit items in the same campaign.
- On a Channel First (native) campaign, a container left empty is dropped by the server. Say so in the preview.

## Confirmation gate

Show one preview table per campaign: campaign ID, name, status, then each X ad name and X audience name to remove, the other channels left untouched, and credits. Live (Active or Paused) campaigns are listed in their own block and each needs its own yes. Ask the user to approve all, some campaigns, or some items.

After approval, per approved campaign:
1. `remove_ad_from_campaign` with `campaign_id` and `channel_ads: {"TWITTER": [<ad names>]}`.
2. `remove_audiences_from_campaign` with `campaign_id` and `channel_audiences: {"TWITTER": [<audience names>]}`.
3. Read `removal_results` after each call. A partial failure (a name not found) still returns normally; report only what succeeded.

Approval covers only the listed items in the listed campaigns, in this run. Never use these tools on another channel's items here.

## Verify and receipt

- `get_campaign_by_wizard_id` for each changed campaign: confirm the TWITTER ads and audiences are gone and every other channel is unchanged (compare with the read from Step 1).
- Receipt per campaign: ID, name, items removed, items that failed and why, before → after counts on TWITTER.
- Undo: there is no tool to re-add X items, because X ads cannot be attached through this MCP. Removal is effectively permanent here; restoring it needs the Metadata UI. Say this in the preview, not only after.

## Output

```
Account: <name> | X: <connected or not> | Scanned: <N> campaigns on <date>
Summary: <K> campaigns carry X items (<a> ads, <b> audiences); <L> live.

| Campaign | ID | Status | X ads | X audiences | Verdict |
```

Then the gate, and after approval:

```
| Campaign | Removed ads | Removed audiences | Failed | TWITTER before → after |
```

Optional next steps: `x-connection-and-health` to disconnect X once campaigns are clean.

## Rules

- State that X campaigns and ads cannot be built here, before anything else.
- Use the channel key TWITTER exactly, and names exactly as read.
- Never remove anything without approval for those exact items in this conversation.
- Live campaigns get their own approval each.
- Always check `removal_results`; never report a removal that did not succeed.
- If "report only", skip the gate and change nothing.
