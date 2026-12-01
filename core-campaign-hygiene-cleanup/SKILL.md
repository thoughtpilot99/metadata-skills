---
name: core-campaign-hygiene-cleanup
description: Use this skill when the user wants to clean up a cluttered Metadata account. It finds stale drafts, duplicate campaigns, finished campaigns still on the list, and audiences and ads that nothing uses, then archives them only after the user approves each batch, with an undo path for every item. It can also make a clean draft copy of a campaign before the original is archived. Trigger phrases include "clean up our campaigns", "archive old drafts", "too many campaigns in the list", "remove unused audiences", "delete old ads", "find duplicate campaigns", "make a clean copy of this campaign".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Archiving needs the destructive scope on the API key.
---

# Campaign hygiene cleanup

Produces an archive list for a Metadata account: campaigns, audiences and ads that add clutter and risk without doing any work. It archives them behind approvals and keeps a receipt that makes every item reversible. Metadata has no hard delete; archive is the delete, and every archive can be undone.

What a senior operator checks first: is anything on the list still referenced by a live or draft campaign? An audience that looks idle may be an exclusion on a live campaign. Archiving that by mistake silently widens targeting.

## Inputs

- **Required:** none. Default scope: all visible campaigns, audiences, and ads referenced by campaigns.
- **Recommended:** a naming pattern for test or throwaway objects (for example "test", "copy", "OLD_").
- **Optional:**
  - stale age (default: drafts created over 30 days ago)
  - object types to skip
  - "report only"
  - a campaign to duplicate into a clean draft

## Step 0: Preflight

1. `get_current_date`: all ages are measured from today.
2. `get_account_details`: name the effective account.
3. `get_integrations_status`: a campaign on a disconnected channel is not idle by choice; mark it REVIEW, not ARCHIVE.
4. `get_credit_balance`: archives are writes, about 5 credits per call.

## Step 1: Campaign inventory

5. `list_wizard_campaigns` with `visibility: "VISIBLE"`, `size: 200`, sorted by `createdDate`. Page until you have `totalElements` rows. Keep id, name, status, createdDate, endDate, spent, leads, activeExperiments, pausedExperiments.
6. Find duplicates: normalise names (lowercase, strip `_copy_<timestamp>`, "v2", "(1)", trailing dates). Two or more campaigns with the same normalised name form a duplicate set.
7. For every Draft and Launched campaign, read the payload with `get_campaign_by_wizard_id`. Collect every `customAudienceId` in channel groups and in `groupsExclude`, every target group name, and every ad ID in `adGroups`. This is the in-use set. For accounts over 100 campaigns, tell the user the read count (1 credit each) and ask before running it.

## Step 2: Audience and ad inventory

8. `list_audiences` with `size: 100`, paged. Keep id, name, type, status, created, companies, contacts.
9. Target groups can hold audiences too: `list_target_groups`, then `retrieve_target_group_by_id` for each group in use, and add its audiences to the in-use set.
10. Ads: no tool lists the whole ad library. Audit ads found in the payloads, plus ads matching the user's naming pattern via `search_ads_by_names` (`status: "active"`, paged). Say plainly that other library ads were not reviewed.

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| Draft, created over 30 days ago, never launched | **ARCHIVE** | Archive after approval |
| Finished, end date over 14 days ago, still visible | **ARCHIVE** | Archive after approval |
| Duplicate set: the copy with no spend and no live experiments | **ARCHIVE** | Keep the one with spend, or the newest draft |
| Duplicate set where 2+ copies are live | **REVIEW** | Ask which to keep; never pick for the user |
| Launched with live experiments (active, in review, waiting for reconnect) | **BLOCKED** | Cannot be archived; pausing is a separate decision |
| Audience not in the in-use set, created over 60 days ago, status built | **ARCHIVE** | Archive after approval |
| Audience still building (New, WaitingDataNodeCallback) | **KEEP** | Recheck later |
| Ad not in any campaign payload and matching the throwaway pattern | **ARCHIVE** | Archive after approval |
| Anything referenced by a Draft or Launched campaign | **KEEP** | No change |

Notes:
- A Finished campaign cannot be duplicated; only Launched, Launching, Editing or Draft can. Duplicate before archiving if the user wants it as a template.
- Never archive on a partial name match. `search_campaigns_by_names` returns neighbours, so check `exact_match`.

## Clean copy (optional)

If the user wants a fresh start from an existing campaign, `duplicate_campaign` with `campaign_id` and a unique `name` (omit it to auto-generate one). The copy is a Draft that spends nothing. Goal, budget group, landing pages and each enabled channel's audiences, ads, keywords, offers and bids are copied. Dates are not; set them on the draft. A channel disabled on the account is skipped. Then read it with `get_campaign_by_wizard_id` and show what came across. This is a write and goes in the gate below as its own line.

## Confirmation gate

Show three separate previews, one per object type, and ask for approval on each:

```
Campaigns to archive: | ID | Name | Status | Created | End | Spend lifetime | Verdict reason |
Audiences to archive: | ID | Name | Type | Created | Size | Why unused |
Ads to archive:       | ID | Name | Channel | Type | Why unused |
```

State the estimated credits. The user may approve all, some (by ID) or none per table. Then:
1. Re-check each campaign with `search_campaigns_by_names` (exact match, still the same status) right before acting.
2. `archive_campaigns` with up to 50 `campaign_ids` per call. Read each `outcome`: archived, already_archived, not_in_account, live_experiments, in_progress, native_imported, not_attempted, unknown, error. Report each one. For unknown, check the campaign before retrying; for not_attempted, retry only those IDs.
3. `archive_audience` with `custom_audience_id` (one per call; never by name alone).
4. `archive_ad` with the approved `ids`.

One approval covers only the listed IDs in this run.

## Verify and receipt

- Campaigns: `list_wizard_campaigns` with `visibility: "ARCHIVED"` and the name filter; confirm each one.
- Audiences: confirm each is gone from `list_audiences`.
- Ads: `search_ads_by_names` with `status: "archived"`.
- Receipt per item: type, ID, name, before → after, outcome.
- How to undo:
  - `unarchive_campaigns` with the IDs. If an outcome is pending_launch, the campaign was waiting to launch and unarchiving resumes spend: ask, and pass only the agreed IDs in `confirm_pending_launch_ids`. If name_taken, another campaign holds the name; offer to rename the holder, never the archived one.
  - `unarchive_audience` with `custom_audience_id`.
  - `unarchive_ad` with the IDs.

## Output

```
Account: <name> | Date: <today> | Scope: <campaigns, audiences, ads>
Summary: X campaigns, Y audiences, Z ads proposed for archive; B BLOCKED; R REVIEW.

Duplicate sets
| Normalised name | IDs | Status each | Spend each (USD, lifetime) | Keep | Archive |
```

Then the three previews, the gate, and the receipt.

## Rules

- Never archive anything referenced by a Draft or Launched campaign, including exclusion audiences.
- Never pause a live campaign to make it archivable in this skill.
- Never archive on a partial name match or without approval for those exact IDs.
- Never unarchive a pending_launch campaign without its own explicit approval.
- If the user said "report only", skip the gate and make no changes.
