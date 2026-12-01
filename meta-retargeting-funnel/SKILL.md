---
name: meta-retargeting-funnel
description: Use this skill when the user wants a layered Facebook and Instagram retargeting setup: hot, warm and cool audiences by recency and intent, each with the right offer and with exclusions so layers do not overlap and customers are not targeted. It imports the Meta audiences into Metadata and wires them into campaigns behind approval. Trigger phrases include "set up Meta retargeting", "retarget website visitors on Facebook", "Instagram retargeting funnel", "retarget video viewers", "retarget people who opened the lead form", "exclude converters on Facebook".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected and the Meta audiences already defined in Meta (pixel or engagement rules).
---

# Meta retargeting funnel

Builds a three-layer retargeting structure on Facebook and Instagram from audiences that already exist in Meta, so each layer sees a message that fits how close the person is to buying. The output is the layer map, imported audiences, exclusions, and campaign changes with a receipt.

**What the MCP can and cannot do:** it imports existing Meta audiences (`get_retargeting_audiences` then `create_retargeting_audience`). It cannot create pixel rules, set recency windows, or define video-view or lead form engagement rules; those are built in Meta Ads Manager first. This skill lists the missing ones so the user can create them, then imports them.

## Inputs

- **Required:** none. With no input it maps what already exists.
- **Recommended:** the hot offer (demo, trial), the warm offer (guide, webinar), daily budget for retargeting.
- **Optional:** a campaign to add the layers to, a customers or converted-leads list for exclusion.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: stop if Facebook is not connected; Meta audiences cannot be read without it.
4. `get_credit_balance`: about 5 per import and 5 per campaign edit.

## Step 1: Inventory

5. `get_retargeting_audiences` with `channel: "FACEBOOK"` (this tool has no INSTAGRAM value; Meta audiences serve both). Keep name, subtype, `matchCount`, `externalAccountId`.
6. `list_audiences` with `type` FACEBOOK_RETARGETING, FACEBOOK_VIDEO_ENGAGEMENT, FACEBOOK_LEAD_GEN_FORM_ENGAGEMENT, WEBSITE_RETARGETING and CONTACT_LIST: what is already in Metadata.
7. `get_matched_audiences` with `channel: "FACEBOOK"` and `type: ["WEBSITE_RETARGETING", "CONTACT_LIST"]`: `matchCount` and `inactive` for attachable rows.

## Step 2: Map the layers

| Layer | Who (defined in Meta) | Recency | Offer |
|---|---|---|---|
| **HOT** | Lead form openers who did not submit; pricing or demo page visitors | 30 days | Demo, trial, native lead form |
| **WARM** | All site visitors; video viewers at 50%+ | 30 to 90 days | Guide, webinar, case study |
| **COOL** | Video viewers 3s+; page and post engagers | 90 to 180 days | Proof video, customer story |

Exclusions:
- Exclude converted leads and customers from every layer (a CONTACT_LIST audience; if none exists, suggest meta-contact-list-lookalike-prep).
- Exclude HOT from WARM, and HOT and WARM from COOL, so budget is not spent twice on the same people.

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| Audience exists in Meta, not yet in Metadata | **IMPORT** | `create_retargeting_audience` |
| Layer audience missing in Meta | **CREATE IN META** | Give the exact rule to build in Ads Manager |
| Layer matchCount under 1,000 | **MERGE** | Fold into the next cooler layer |
| matchCount 1,000 or more | **OK** | Use as its own layer |
| `inactive=true` | **WAIT** | Do not attach yet |

The 50K floor is for prospecting; retargeting pools are small by nature. Under about 1,000 people Meta delivery is unstable (rule of thumb).

## Step 3: Import

8. `create_retargeting_audience` per IMPORT row, passing the full object from step 5: id, name, type, subtype, channel, matchCount, externalAccountId (plus optional fields as returned). Never build the object by hand.

## Step 4: Wire into campaigns

9. Resolve the campaign: `search_campaigns_by_names` (check `exact_match`) and `get_campaign_by_wizard_id`.
10. `add_and_edit_campaign_elements` per layer campaign:
   - `facebook.audiences` and `instagram.audiences`: the layer's audience names (appended).
   - `facebook.exclude_audiences` and `instagram.exclude_audiences`: converters plus hotter layers.
   - Offers only if changing them; the array replaces the channel's whole list and Lead Gen forms are channel-locked (FACEBOOK forms on Facebook; INSTAGRAM or FACEBOOK forms on Instagram).
   Ideally one campaign per layer, so budget and offer match intent. In 1x1x1, each audience added creates experiments for every ad × offer.

## Confirmation gate

Two approvals:
1. **Imports:** audience names, subtypes, matchCounts, credits.
2. **Campaign changes:** per campaign: ID and name, channel, audiences added, exclusions added, offers before → after if touched, new experiment count, budget note.

The user may approve some layers only. Approval covers only those rows.

## Verify and receipt

- `list_audiences` by name: each import exists.
- `get_campaign_by_wizard_id`: audiences and exclusions per channel, before → after.
- Undo: `remove_audiences_from_campaign` with `channel_audiences` keyed FACEBOOK and INSTAGRAM by audience name. An imported audience can be archived with `archive_audience`, after its own approval.
- Report partial failures from `errors[]`.

## Output

```
Account: <name> | Date: <today> | Meta audiences found: <n>
Summary: HOT <n people>, WARM <n>, COOL <n>; <i> imported, <m> to create in Meta, exclusions <on or off>.

| Layer | Audience | Subtype | Match | Recency | Verdict |
| Campaign | Channel | Added | Excluded | Offer |
```

Then the list of Meta Ads Manager rules the user still needs to create.

## Rules

- Never claim the MCP can create pixel, video or form-engagement rules; it imports them.
- Always exclude converters, and hotter layers from cooler ones.
- Always add the layer to both Facebook and Instagram channels unless the user says otherwise.
- Never attach an `inactive=true` audience.
- Never send a partial offer list in a campaign edit.
