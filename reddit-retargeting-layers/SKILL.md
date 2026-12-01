---
name: reddit-retargeting-layers
description: Use this skill when the user wants to retarget warm people on Reddit in layers by recency, such as visitors from the last 7, 30 and 90 days, through Metadata. It inventories the Reddit retargeting and website audiences that already exist, builds missing recency layers from Insights segments, checks which audiences are live on Reddit, wraps each layer in a Reddit target group with overlap excluded, and writes only after approval. Trigger phrases include "Reddit retargeting", "retarget site visitors on Reddit", "Reddit recency layers", "warm audiences on Reddit", "7 30 90 day retargeting Reddit", "REDDIT_RETARGETING audiences".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with Reddit connected (audiences only reach Reddit on a connected account) and an Insights (Spotlight) subscription for new layers.
---

# Reddit retargeting layers

Builds recency-layered retargeting for Reddit: a hot layer (recent visitors), a warm layer and a cool layer, each as its own Reddit target group so each gets its own message and its own results. It is for operators who already drive traffic and want Reddit to follow up with the right message for how recently someone engaged.

Layers must not overlap. A 30-day audience contains every 7-day visitor, so without exclusions the warm layer spends on hot people with the wrong message, and the results blur.

**What this MCP can and cannot do on Reddit retargeting:**
- `get_retargeting_audiences` and `create_retargeting_audience` accept only GOOGLE_ADS, LINKEDIN and FACEBOOK. They cannot import a native Reddit pixel audience. Say so plainly.
- Existing REDDIT_RETARGETING audiences (synced from Reddit) can be found with `list_audiences` and measured, not created.
- New recency layers come from `create_audience_from_segment` (contacts variant, type WEBSITE_RETARGETING), which the server documents as usable on Reddit.
- Pixel-based Reddit audiences are built in Reddit Ads Manager.

## Inputs

- **Required:** none. Default layers: 0 to 7 days, 8 to 30 days, 31 to 90 days.
- **Recommended:** the Insights segment that defines "engaged" (for example pricing page visitors), and the country list for the target groups (default United States).
- **Optional:** different windows, "inventory only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: stop if REDDIT is not connected. On a disconnected Reddit, audiences resolve to nothing. Offer to connect it first.
4. `get_credit_balance`: about 5 credits per audience and per target group.

## Step 1: Inventory what exists

5. `list_audiences` with `type: ["REDDIT_RETARGETING", "WEBSITE_RETARGETING"]` (page through). Note name, type, status and contacts.
6. `get_matched_audiences` with `channel: "REDDIT"` and `type: ["WEBSITE_RETARGETING", "CONTACT_LIST", "MA_CONTACTS_DYNAMIC"]`. These rows say what is attachable on Reddit: keep `mdAudienceId`, `type`, `matchCount`, `matchCountType`, `inactive`.
7. `get_deep_audience_details` for the website audiences to read each lookback window. Map every existing audience to a layer, or "no layer".
8. For comparison only: `get_retargeting_audiences` with `channel: "LINKEDIN"` or `"FACEBOOK"` if the user asks why their Meta or LinkedIn pixel audiences cannot be pulled into Reddit.

## Step 2: Build missing layers

9. `list_segments`, pick a READY segment (reuse before creating).
10. `get_segment_criteria` with `segment_id` and each `lookback_window` (7, 30, 90). Record `accounts` per window. 0 means that layer would be empty.
11. Plan one `create_audience_from_segment` per missing window: `audience_type: "contacts"`, a name such as `RD Retarget pricing 0-7d`.

## Step 3: Wrap layers in target groups

12. `search_reddit_criteria` with `criteria_type: "locations"` for the numeric country ids.
13. Per layer, targeting: LOCATION block first (`isModifiable: false`), then a block whose `audiences` holds that layer's row from `get_matched_audiences`, and an `exclude.audiences` holding the shorter windows' rows using the EXCLUDE variant of their type. Copy every field from the matched row; `mdAudienceId` is the Custom Audience ID, never the row `id`.
14. `estimate_target_group` with `channel: "REDDIT"` for each layer. An estimate may under-report server-resolved audiences; report it as an estimate.

## Decision rules

Sizes are rules of thumb. Reddit generally will not serve custom audiences much below about 1,000 matched users.

| Condition | Verdict | Action |
|---|---|---|
| Segment `accounts` is 0 in the window | **SKIP LAYER** | Merge into the next window |
| Matched row `inactive: true` | **WAIT** | Matching not done; recheck later, do not attach |
| Layer under ~1,000 matched | **MERGE** | Combine with the next layer (for example 0 to 30 days) |
| Layer 1,000+ and active | **BUILD** | Create the target group |
| Two layers with no exclusion between them | **FIX** | Add the shorter window to the longer layer's exclude |

Message per layer: hot gets a direct offer (demo, trial), warm gets proof (case study), cool gets a reminder of the problem.

## Confirmation gate

Show one preview: each new audience (segment, window, name), each target group (name, include audience, excluded audiences, countries, estimate), and credits. Ask the user to approve all or by layer. Then call `create_audience_from_segment` per approved window, wait until its matched row on Reddit is active, then `create_reddit_target_group` per approved layer. Approval covers only the previewed items; adding layers to a campaign is a separate change.

## Verify and receipt

- `list_audiences` with each new name: status. Matching is asynchronous; -1 or 0 right after creation means "not matched yet".
- `list_target_groups` and `retrieve_target_group_by_id`: read back include and exclude per layer.
- Receipt: audience IDs, target group IDs, windows, sizes or "matching".
- Undo: `update_target_group` (full object, estimate first) to change a layer; retire an audience with `archive_audience` (by ID or name) after its own approval.

## Output

```
Account: <name> | Reddit: connected | Date: <date>
Summary: <N> existing retargeting audiences, <K> layers planned, <B> to build.
| Layer | Window | Audience | Matched | Excludes | Target group | Verdict |
```

## Rules

- Never claim `create_retargeting_audience` can create a Reddit audience.
- Attach audiences only from `get_matched_audiences` rows for channel REDDIT, and only active ones.
- Never put a target group ID where an audience ID belongs.
- Layers never overlap; every longer window excludes the shorter ones.
- If "inventory only", skip the gate and write nothing.
