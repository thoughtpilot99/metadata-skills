---
name: linkedin-engagement-retargeting-ladder
description: Use this skill when the user wants to retarget people who already engaged with them on LinkedIn, such as video viewers, lead form openers, document ad clickers, company page visitors or website visitors. It finds which sources have real engagement, builds a three-rung nurture ladder of LinkedIn engagement retargeting audiences by intent and recency (hot, warm, cool), and maps an offer to each rung. Audiences are created only after approval. Trigger phrases include "retarget our LinkedIn video viewers", "build a LinkedIn retargeting ladder", "retarget people who opened the lead form", "warm audiences on LinkedIn", "company page visitor retargeting", "LinkedIn engagement audiences".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected.
---

# LinkedIn engagement retargeting ladder

Builds LinkedIn engagement retargeting audiences from first-party engagement and arranges them in three rungs: hot (recent, deep intent), warm and cool. Each rung gets its own offer, so people move from content to demo. Built for demand gen managers who have run LinkedIn ads and want to stop sending demo asks to cold audiences.

The silent failure here is an audience that never fills. A trigger borrowed from another source type, or sources with zero engagement, build an empty audience with no error at any layer. This skill takes every value from the live catalog and checks counts before creating anything.

## Inputs

- **Required:** none. With no input it builds the default ladder from whatever sources have engagement.
- **Recommended:** the offers available per stage (demo, case study, report), and the site's pricing and demo URLs for a website rung.
- **Optional:** source types to include or skip; campaign names to retarget.

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: stop if LinkedIn is not connected; offer `connect_channel`. This flow returns nothing useful without it.
4. `get_credit_balance`: about 5 credits per audience, 15 to 40 for a full ladder.

## Step 1: Read the catalog

5. `get_linkedin_engagement_source_types`. Use only the source types, triggers and lookback windows it returns. A source type with `triggersError` is skipped.
6. `list_audiences` with `type` ["LINKEDIN_ENGAGEMENT_RETARGETING"] to reuse audiences that already exist. A rule can't be edited, so never rebuild one that exists.

## Step 2: Find sources with volume

7. For each candidate rung, `search_linkedin_engagement_sources` with `engagement_source_type`, `engagement_trigger` and `lookback_window_days` together (the same values you will build with), `limit` 25. Read `engagementCount` and `engagementMetricLabel`.
8. Pick sources with real counts. If every candidate shows 0, do not build: offer a longer lookback, a shallower trigger or another source type.
9. Skip this step for WEBSITE; it uses `page_set_name` and `url_match_groups` instead.

## Step 3: Design the ladder

| Rung | Sources and triggers (only if in the catalog) | Lookback | Offer |
|---|---|---|---|
| **HOT** | LEAD_GEN_FORMS VIEW_FORM, DOCUMENT_ADS DOWNLOAD_CLICK, VIDEO_ADS THIRD_QUARTILE, WEBSITE VISIT on pricing or demo URLs | 30 days | Demo, trial, assessment |
| **WARM** | VIDEO_ADS MIDPOINT, CONVERSATION_ADS ANY_CTA_CLICK, ORGANIZATION_PAGES VIEW | 90 days | Case study, webinar, ROI tool |
| **COOL** | VIDEO_ADS FIRST_QUARTILE, SINGLE_IMAGE_ADS ENGAGEMENT, DOCUMENT_ADS ENGAGEMENT | 180 days | Report, guide, benchmark |
| **EXCLUDE** | LEAD_GEN_FORMS LEAD_FORM_SUBMIT | 180 days | Used only as an exclusion |

- One audience per source type and rung. Several URNs of the same type go in one audience (a union).
- Name each audience by its rule, for example "LI HOT Form openers 30d".
- WEBSITE audiences need the LinkedIn Insight Tag on the matched pages; without it they stay empty forever. Say so.

## Decision rules

| Evidence | Verdict | Action |
|---|---|---|
| Summed `engagementCount` for the rung 1,000+ | **BUILD** | Create the audience |
| 300 to 999 | **BUILD THIN** | Create; expect slow delivery, pair with a longer rung |
| Under 300 | **MERGE** | Lengthen the lookback or use a shallower trigger; else fold into the next rung |
| All sources 0 | **NO DATA** | Do not create; run engagement campaigns first |

- Engagement counts are not unique people, and LinkedIn needs a matched audience of about 300 members to serve. Both are rules of thumb.
- Deeper trigger and shorter lookback means smaller and warmer. Never put a demo offer on COOL.

## Confirmation gate

1. Preview one table: rung, audience name, source type, trigger, lookback, number of sources (with names and engagement counts), 5 credits each.
2. Ask the user to approve all, some, or none. Because a rule can't be edited later, confirm trigger and lookback when the request was vague.
3. `create_linkedin_engagement_retargeting_audience` per approved row, with `name`, `source_platform`, `engagement_trigger` from that source type's own list, `lookback_window_days`, and either `engagement_source_urns` (copied verbatim) or, for WEBSITE only, `page_set_name` and `url_match_groups` (one rule per group for a plain OR list, max 180 days).
4. Approval covers only the previewed audiences.

## Verify and receipt

- `list_audiences` with `type` ["LINKEDIN_ENGAGEMENT_RETARGETING"]: show each new audience and ID.
- Tell the user plainly: LinkedIn takes up to 48 hours to build and 24 more before delivery. No match count yet is expected. Never recreate an audience because it shows zero.
- After 72 hours, `get_matched_audiences` with `type` ["LINKEDIN_RETARGETING"] and `channel` LINKEDIN to check `matchCount` and `inactive`. Its `type` enum has no LINKEDIN_ENGAGEMENT_RETARGETING value, so if the new audience is not in those rows, re-run `list_audiences` and report its `status` instead; never claim a match count you did not read. This audience type never reports contact or company counts, only LinkedIn's match count.
- Undo: `archive_audience` with `custom_audience_id`, behind its own confirmation.

## Output

```
Account: <name> | Built: <date> | Engagement window per rung as listed
Summary: <n> audiences proposed (<h> HOT, <w> WARM, <c> COOL, <x> EXCLUDE), <m> merged, <z> NO DATA.

| Rung | Audience | Source type | Trigger | Lookback | Sources | Engagement (label) | Verdict | Offer |
```

Next step (optional): attach rungs to campaigns, with the EXCLUDE audience on prospecting, via linkedin-abm-campaign-builder.

## Rules

- Never pass a source type, trigger, URN or lookback that did not come from the two catalog reads.
- Never pair a trigger with a different source type.
- Never build from sources that all show zero engagement.
- Quote counts with their `engagementMetricLabel`, never as impressions or people.
- Never create without approval for the exact audiences previewed.
