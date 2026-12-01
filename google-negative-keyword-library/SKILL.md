---
name: google-negative-keyword-library
description: Use this skill when the user wants to build, tidy or share Google Ads negative keyword lists in Metadata. It inventories every shared list against the 20-list cap, checks each negative against the account's positive keywords so nothing blocks wanted traffic, creates themed lists, adds or removes keywords, copies lists to Microsoft Ads, attaches lists to live campaigns, and deletes lists only when the user names them. Trigger phrases include "set up negative keyword lists", "add these negatives", "attach the negative list to our campaigns", "copy our negatives to Bing", "clean up negative lists", "delete the old negative list", "which negatives block our keywords".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the GOOGLE_ADS channel connected. Attaching lists writes to live Google campaigns.
---

# Google negative keyword library

Manages shared negative keyword lists as one library: what exists, what is attached where, what conflicts with your own keywords, and what is missing. It writes only behind a preview. The output is a library map, a conflict report and a receipt for each change.

## Inputs

- **Required:** what the user wants (build, add, remove, attach, copy, delete), or nothing for an inventory.
- **Recommended:** the campaigns in scope (default: every launched Google campaign).
- **Optional:** keywords and match types to add, list names, the target channel for a copy (default MICROSOFT_ADS).

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: Google Ads must be connected for live attachments. If not, offer `connect_channel` with `channel` google and `acknowledge_data_access` true (only once the user asks to connect).
4. `get_credit_balance` (writes cost 5 each).

## Step 1: Inventory

5. `list_negative_keywords_list` with `channel` GOOGLE_ADS. Count against the **20-list cap**.
6. `get_negative_keywords_list_details` for each list, `size` 100, every page. Record text and match type.
7. `list_wizard_campaigns` with `status` "Launched,Draft". For each Google campaign, `search_campaigns_by_names` and read the Google channel's attached negative lists from `payload` (check `exact_match` first).

## Step 2: Conflict check

8. `experiments_keywords_stats` for the last 30 days with `size` 10000, plus `list_keywords` for library terms the user plans to use.
9. A negative conflicts when, under its match type, it would block a positive keyword:
   - EXACT negative equal to a positive keyword's text.
   - PHRASE negative whose words appear in that order inside a positive keyword.
   - BROAD negative whose words all appear anywhere in a positive keyword.
10. Also flag duplicates (same text and match type in two lists attached to the same campaign) and orphan lists (attached nowhere).

## Step 3: Plan the change

Standard B2B themes, one list each: Jobs and careers, Free and DIY, Education and definitions, Competitors you do not bid on, Wrong industry or product. Brand terms belong in a list attached only to non-brand campaigns.

Tools by job:
- New list: `create_negative_keywords_list` (`name`, `keywords`, `match_type` for all items).
- Extend a list: `add_keywords_to_negative_lists` with `{text, match_type}` objects for mixed types.
- Remove entries: `remove_keywords_from_negative_list` (exact, case-sensitive text; removes every match type of that text).
- Copy to Microsoft: `duplicate_negative_keywords_list` with `dryRun` true first. Microsoft has no BROAD negatives, so BROAD becomes PHRASE; show `broadRemappedToPhrase`.
- Attach to live campaigns: `add_negative_keyword_lists_to_live_campaigns` with every campaign in one call, `mode` "add". Google only.
- Attach or detach on a Draft: the list goes in the campaign builder's `negative_keyword_lists` field (`add_and_edit_campaign_elements` for precision drafts), and `remove_keywords_from_campaign` with `channel_negative_keyword_lists` detaches from a Draft only.
- Delete a list: `delete_negative_keyword_lists`, only for lists the user named.

## Decision rules

| Finding | Verdict | Action |
|---|---|---|
| Negative blocks a positive keyword | **CONFLICT** | Remove or narrow it (PHRASE to EXACT), after approval |
| Same negative twice on one campaign | **DUPLICATE** | Remove from one list |
| List attached to no campaign | **ORPHAN** | Attach or ask whether to delete |
| Live non-brand campaign with no list | **GAP** | Attach the standard lists |
| 18 or more lists | **NEAR CAP** | Merge themes before creating more |
| Clean, attached, no conflicts | **OK** | No change |

Match type guide: BROAD only for single words that are never relevant (jobs, salary). PHRASE for concepts. EXACT for a specific query or a competitor name.

## Confirmation gate

Preview, then wait for approval. Separate gates for separate risks:
1. **List edits:** list name and ID, each keyword with match type, add or remove, and any conflict it causes or fixes.
2. **Live attachment:** campaign IDs and names, lists attached before and after, mode. This changes what serves on Google.
3. **Copy to Microsoft:** the dry-run counts, then the real call.
4. **Delete (extra gate):** only when the user named the lists. Show each list's name, ID, keyword count and every campaign that loses it. Ask the user to type the list names back to confirm. A full cap is never a reason to pick a list to delete yourself.

One approval covers only what was shown.

## Verify and receipt

- List edits: `get_negative_keywords_list_details` with `text` filters; show before and after. Report `notFound` items from removals.
- Attachments are asynchronous. `action: "submitted"` means accepted, not applied, and the server can drop a campaign locked by another change without an error. Re-check with `search_campaigns_by_names` later and report each campaign as attached or pending.
- Copies: `list_negative_keywords_list` with `channel` MICROSOFT_ADS shows the new list.
- Undo: re-add removed keywords with `add_keywords_to_negative_lists`; detach from a live campaign by re-running the attach tool with `mode` "replace" and the lists to keep (explicit approval). A deleted list cannot be restored; rebuild it from the receipt.

## Output

```
Account: <name> | Lists: <n> of 20 (Google) | Live Google campaigns: <c>
Summary: <k> CONFLICT, <d> DUPLICATE, <o> ORPHAN, <g> GAP.

| List | ID | Keywords | Attached to | Verdict |
| Negative | Match | List | Blocks positive keyword | Fix |
```

## Rules

- Never delete a list the user did not name.
- Never add a negative that blocks a brand, core or positive keyword.
- Never use `mode` "replace" without an explicit request.
- Never attach a brand-terms list to a brand campaign.
- Microsoft live attachment is not supported by the MCP; say so and point to the Metadata UI.
- Google and Microsoft lists are separate resources; never substitute one for the other.
