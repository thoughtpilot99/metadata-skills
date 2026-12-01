---
name: linkedin-conversation-ads-builder
description: Use this skill when the user wants to build or fix LinkedIn Conversation Ads (branching sponsored messages) or Message Ads in Metadata. It reviews existing conversational ads on opens, sends and action clicks, resolves a valid sender, designs a branching flow with clear exits, and creates the ad as a Draft after approval. Trigger phrases include "build a LinkedIn conversation ad", "sponsored messaging", "InMail campaign", "convo ad flow", "branching message ad", "why are our message ads not working", "LinkedIn message ad".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected for write steps.
---

# LinkedIn conversation ads builder

Designs and builds LinkedIn Conversation Ads: an inbox message with buttons that branch into further messages and end at an offer. Also reviews existing conversation and message ads on the metrics that matter for them. Built for demand gen teams running sponsored messaging.

Two traps. First, these ads are judged by opens, sends and action clicks, never CTR: they often show zero clicks while performing well. Second, the sender. The ad tools say sender IDs come from a get_linkedin_senders tool, and **that tool does not exist on this server**. This skill resolves the sender another way and never invents one.

## Inputs

- **Required:** the goal (demo, event, content) and the offer to end on.
- **Recommended:** the sender (the person the message comes from), the persona, a banner image.
- **Optional:** one-shot Message Ad instead of a branching flow; "report only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: LinkedIn connected.
4. `get_credit_balance`: about 10 to 15 credits.

## Step 1: Review what exists

5. `experiment_performance_stats` with `channels` ["LINKEDIN"], `startDate`/`endDate` for the last 90 complete days, `size` 50 (page through `totalPages`), `sort` "actionClicks,desc". Keep rows whose `adTypes` include CONVO or MESSAGE: sends, opens, actionClicks, costPerOpen, costPerSend, leads, cpl.
6. `performance_metrics` with `endpoint` ads, `channels` ["LINKEDIN"], `adFormats` ["CONVO"], same window, `sort` "actionClicks,desc", for ad-level rows. MESSAGE is not an `adFormats` value: for Message ads, run it without `adFormats` and keep rows whose `adFormat` is MESSAGE.
7. Compute open rate (opens ÷ sends) and click-to-open rate (actionClicks ÷ opens).

## Step 2: Resolve the sender

8. Find an existing conversation or message ad: `search_ads_by_names` with a likely name, or take ad IDs from step 6.
9. `get_ad_details` on it. If the response shows a sender id and name, offer to reuse that pair.
10. If not, ask the user for the sender ID and display name exactly as Metadata's ad builder or LinkedIn Campaign Manager lists them. The sender must be on the ad account's sponsored messaging allow-list.
11. If neither works, stop the build and say so. Never guess `senderId`.
12. `update_linkedin_channel_settings` takes no sender. It only matters later: conversation and message ads always bid on IMPRESSIONS, and Message ads fit only the WEBSITE_VISIT objective.

## Step 3: Design the flow

13. Default three-step branch:
   - Step 1 (entry, stepId 1): a two-line personal opener with one question. Buttons: MAIN_CTA ("Book a demo"), NEXT_STEP to step 2 ("Tell me more"), NEXT_STEP to step 3 ("Not right now").
   - Step 2: one proof point and one outcome. Buttons: MAIN_CTA, WEBSITE_URL (case study).
   - Step 3: a softer offer. Buttons: WEBSITE_URL (report or guide), MAIN_CTA.
14. Rules the tool enforces: stepId 1 exists, ids are unique, 1 to 5 buttons per step, NEXT_STEP needs `nextStepId` pointing to another step, WEBSITE_URL needs `link`, MAIN_CTA takes neither, and every step without NEXT_STEP has a MAIN_CTA or WEBSITE_URL exit.
15. `headlineText` is the subject line. Keep it under 60 characters and personal.
16. For a one-shot Message Ad: `headlineText` 60 max, `messageText` 2,000 max using only %FIRSTNAME%, %LASTNAME%, %COMPANYNAME%, %JOBTITLE%, %INDUSTRY%, `actionText` 20 max.
17. Banner (optional, uploaded only after approval): `upload_image_creative`, then pass its returned `id` as `bannerCreativeLibraryId`. Message ad banners must be an image of 2 MB or less.

## Decision rules

| Evidence (90 days) | Verdict | Action |
|---|---|---|
| Open rate 50%+ and click-to-open 10%+, CPL at or below target | **SCALE** | Clone the flow for a new persona |
| Open rate under 35% | **FIX SENDER/SUBJECT** | New subject line, or a sender the persona knows |
| Open rate 35%+, click-to-open under 5% | **FIX FLOW** | Shorter entry message, clearer first button |
| Action clicks fine, form completion under 10% | **FIX OFFER** | Shorter lead form |
| Spend 2× target CPL with 0 leads | **KILL** | Pause candidate for a separate review |
| Under 300 sends | **LOW CONFIDENCE** | No verdict |

These thresholds are rules of thumb for LinkedIn sponsored messaging, not Metadata guarantees.

## Confirmation gate

1. Preview the full flow as a tree: each step's message and buttons with their type and target, the sender name and ID and where it came from, subject line, banner, `completionStatus` DRAFT, about 5 credits.
2. Ask for explicit approval. Edits to copy restart the preview.
3. On approval: `create_update_convo_ad` with `name` (50 max), `senderId`, `senderName`, `headlineText`, `steps`, optional `bannerCreativeLibraryId`; or `create_update_linkedin_message_ad` for a one-shot message with `name`, `senderId`, `senderName`, `headlineText`, `messageText`, `actionText`, optional `bannerCreativeLibraryId`. Leave `completionStatus` at DRAFT.
4. Approval covers this ad only. Attaching it to a campaign is a separate step.

## Verify and receipt

- `get_ad_details` with the new ID: show sender, subject, step count, status DRAFT.
- Undo: `archive_ad` behind its own confirmation, or update with `id`.

## Output

```
Account: <name> | Window: <start> to <end> (90 days) | Currency: <cur>
Summary: <n> conversational ads reviewed; <verdicts>. Built: <ad name> (ID <id>, Draft).

| Ad | Type | Sends | Opens | Open rate | Action clicks | Click-to-open | Cost/send | Leads | CPL | Verdict |

Flow
Step 1: "<message>" → [MAIN_CTA Book a demo] [NEXT_STEP 2 Tell me more] [NEXT_STEP 3 Not now]
```

## Rules

- Never rank conversation or message ads by CTR or clicks.
- Never invent or guess a sender ID; there is no sender lookup tool.
- Never use personalization macros outside the five allowed.
- Never set `link` or `nextStepId` on a MAIN_CTA.
- Never create without approval. Ads are created as DRAFT.
