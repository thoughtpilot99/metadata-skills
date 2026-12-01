---
name: linkedin-conversion-tracking-check
description: Use this skill when the user wants to know whether LinkedIn conversion tracking is set up and working in Metadata. It lists every LinkedIn conversion action, checks which ones fire, matches them against the campaigns and offers that should use them, and flags missing, stale, disabled and unused conversions with a fix list. It is read-only. Trigger phrases include "check LinkedIn conversion tracking", "is the Insight Tag working", "which LinkedIn conversions do we track", "LinkedIn conversions not firing", "audit our LinkedIn conversions", "is the pricing page conversion set up".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected. Read-only.
---

# LinkedIn conversion tracking check

A read-only check of LinkedIn conversion tracking: which conversion actions exist, whether they fire, and whether the campaigns that need them use them. The output is a conversion inventory, a campaign coverage table and a prioritised fix list. Built for paid social and marketing ops.

Lead Gen form campaigns count leads natively inside LinkedIn and don't need a website conversion. Landing page campaigns do: with no conversion action selected, the campaign falls back to the account's default Insight Tag URL match, and if no conversion fires, LinkedIn optimizes blind and reports zero. The common mistake is checking that a conversion exists, not that it has fired recently.

## Inputs

- **Required:** none. Default: all LinkedIn campaigns that are Launched or Draft, and spend over the last 30 complete days.
- **Recommended:** the pages that matter (demo thank-you, pricing, signup).
- **Optional:** campaign name filter.

## Step 0: Preflight

1. `get_current_date`: "stale" is measured from the real date.
2. `get_account_details`: name the account.
3. `get_integrations_status` with `platformName` LinkedIn: must be connected; `reconnectRequired` can stop conversions from syncing. Note CRM status.

## Step 1: Inventory

4. `list_linkedin_conversions`. For each: id, name, type, enabled, `last_received_at`.
5. Classify each conversion:
   - **FIRING:** enabled and last hit within 7 days.
   - **STALE:** enabled, last hit 8 to 30 days ago.
   - **DEAD:** enabled, last hit over 30 days ago.
   - **NEVER FIRED:** `last_received_at` is null.
   - **DISABLED:** enabled false.

## Step 2: Campaign coverage

6. `list_wizard_campaigns` with `status` "Launched,Draft", page through `totalPages`. Keep campaigns with LinkedIn enabled.
7. `get_campaign_by_wizard_id` for each. From the LinkedIn channel, read the conversion actions selected, the objective, and the offers (lead gen forms vs landing pages).
8. `get_offer` with `offer_id` where the offer type is unclear.
9. If the campaign payload does not expose conversion actions, mark the campaign MISSING DATA. Don't assume.

## Step 3: Cross-check with results

10. `experiment_performance_stats` with `channels` ["LINKEDIN"], `goals` "CPL", `offerTypes` ["LP"], `startDate`/`endDate` set to the last 30 complete days (ISO 8601), `size` 50; page while `totalElements` exceeds the rows returned. Note spend and leads per experiment. Before naming a cause for zero leads, read the offer with `get_offer` (its form and thank-you page): stats alone cannot tell a broken tag from a page that never had a form.
11. `website_engagement_stats` with `dateRange` LAST_30_DAYS for site conversions, as a sanity check that site traffic exists.

## Decision rules

| Condition | Verdict | Fix |
|---|---|---|
| No enabled conversion on the account | **FAIL: NO TRACKING** | Create conversions in LinkedIn Campaign Manager and install the Insight Tag |
| Campaign uses a DISABLED conversion | **FAIL: LAUNCH BLOCKER** | Replace it; launch validation rejects disabled ids |
| Landing page campaign with no conversion selected | **WARN: DEFAULT ONLY** | It falls back to the account's default Insight Tag URL match; select a specific firing conversion (Draft only) |
| Landing page experiment, spend 2× target CPL (or $150), 0 leads, conversion NEVER FIRED or DEAD | **FAIL: BROKEN** | Check the Insight Tag on the thank-you page |
| Conversion used by a campaign is STALE | **WARN** | Check the page still exists and the tag loads |
| Conversion FIRING but used by no campaign | **WARN: UNUSED** | Attach to landing page Drafts, or archive in Campaign Manager |
| Lead Gen form campaign with no website conversion | **PASS** | None needed |
| Brand Awareness campaign with no conversion | **PASS** | None needed |

- 7 and 30 day staleness lines are rules of thumb; a low-traffic page can go a week without a hit.
- A CTR-goal (brand awareness) experiment with zero leads is not a tracking failure.

## Output

```
Account: <name> | Checked: <date> | Spend window: <start> to <end> | Currency: <cur>
Summary: <n> conversions (<f> firing, <s> stale, <d> dead, <x> never fired, <z> disabled); <c> LinkedIn campaigns, <k> FAIL, <w> WARN.

Conversion inventory
| ID | Name | Type | Enabled | Last received | Status | Used by campaigns |

Campaign coverage
| Campaign | Status | Offer type | Objective | Conversions selected | Spend 30d | Leads | Verdict |

Fix list (ordered: launch blockers, broken live tracking, default only, stale, unused)
| # | What | Where | How | Who (Metadata or Campaign Manager) |
```

## Fix list guidance

- Conversions are created and enabled in LinkedIn Campaign Manager, not in Metadata. Say so for every create or enable fix.
- Selecting conversions on a campaign is possible only while it is Draft. For that, suggest the optional next step linkedin-channel-settings-tuner.
- For a live landing page campaign with no conversion, the setting can't be changed after launch. The fix is a duplicate Draft with the right conversion.
- For NEVER FIRED website conversions, ask the user to load the thank-you page with the Insight Tag Helper and confirm the tag fires.

## Rules

- Read-only. Make no changes.
- Never invent a conversion id or report a conversion as working without a recent `last_received_at`.
- Never call a CTR-goal campaign broken because it has no leads.
- Write MISSING DATA when a field is not in the response.
- State the date window and currency on every figure.
