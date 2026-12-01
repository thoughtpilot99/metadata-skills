---
name: reddit-account-audit
description: Use this skill when the user wants a health check of their Reddit advertising in Metadata. It runs a read-only PASS / WARN / FAIL audit across connection, target groups and community fit, creative, landing page offers, CPL, lead quality and conversion tracking, then ranks the fixes. It changes nothing. Trigger phrases include "audit our Reddit ads", "is Reddit working for us", "Reddit account review", "why is Reddit CPL so high", "check our subreddit targeting", "Reddit health check", "review Reddit campaigns".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with Reddit connected for live delivery data. Read-only.
---

# Reddit account audit

A read-only audit of every Reddit campaign in a Metadata account. It checks the layers a senior operator checks, in a fixed order (connection, targeting, creative, offer, results, quality), gives each a PASS, WARN or FAIL with the evidence, and ends with a ranked fix list. It is for a marketer deciding whether Reddit deserves more budget, less, or a rebuild.

The trap: judging Reddit on CPL alone. Reddit leads are often cheap and weak, or expensive and excellent. This audit puts MQL rate and opportunities next to CPL, and it never calls a test dead before it has enough data.

## Inputs

- **Required:** none. Default window: last 30 complete days, all Reddit campaigns.
- **Recommended:** target CPL. Without one, the audit compares Reddit with the account's own LinkedIn and Meta CPL in the same window.
- **Optional:** campaign name filter, a 60 or 90 day window for low-volume accounts.

## Step 0: Preflight

1. `get_current_date`: window ends yesterday.
2. `get_account_details`: name the account and currency.
3. `get_integrations_status`: read the REDDIT row (`connected`, `enabled`, `errors`, `businessAccountName`). A disconnected Reddit makes $0 spend look real; mark it first.

## Step 1: Inventory

4. `list_wizard_campaigns` (page through all) and `search_campaigns_by_names` on the Reddit ones to read each payload: Reddit target groups, audiences, ads, offers, daily budget, status. Note Drafts separately.
5. `list_target_groups` and keep rows with channel REDDIT; `retrieve_target_group_by_id` for each one in use.

## Step 2: Results

6. `experiment_performance_stats` with `channels: ["REDDIT"]`, the window as ISO dates, `size: 50`, sort `cpl2Score,desc`; page until `totalElements` is covered. Keep spend, impressions, clicks, CTR, leads, MQLs, CPL, offerType, goal, audienceName, adName.
7. `performance_metrics` with `channels: ["REDDIT"]` three times: `endpoint: "customAudience/group"` (by target group), `endpoint: "ads"` (by ad, with `adFormat`), `endpoint: "offer"`. Add `oppsStartDate`/`oppsEndDate` for `totalOpps` and `totalTriggered`.
8. `get_converted_leads_summary` with `channels: ["REDDIT"]` and the window: total, mqlRate, uniqueDomain, influencedOpps, triggeredOpps. Run it again without the channel filter for the account baseline.
9. For each offer in use: `get_offer` with `offer_id` to read type, URL, form fields and thank-you page.

## Decision rules

Rules of thumb, not Metadata guarantees. LOW CONFIDENCE means under 50 clicks or under 5 conversions.

| Check | PASS | WARN | FAIL |
|---|---|---|---|
| Connection | connected, no errors | connected with errors | disconnected while campaigns are Launched |
| Target group reach | 100K to 3M | under 100K or over 3M | `isMatchCountTooSmall` or a group with no communities and no interests |
| Community fit | each community has a clear buyer reason | 1 or 2 generic communities (career, news, memes) | most reach from generic communities |
| Creative | 3+ ads per target group, CTR within 30% of the account Reddit median | 2 ads, or one ad over 60% of spend | 1 ad, or CTR under half the median with 1,000+ impressions |
| Offer | Landing Page, EMAIL field, working thank-you URL | generic page (home or resources hub) | Lead Gen offer in a Reddit slot (never serves) |
| CPL | at or under target | up to 1.5× target | over 2× target, or spend ≥ 2× target with 0 leads over 14 days |
| Lead quality | mqlRate at or above account baseline | below baseline | 0 MQLs and 0 opps on 20+ leads |
| Tracking | leads recorded on CPL-goal rows with clicks | leads far below clicks × 2% on 500+ clicks | clicks with 0 leads on every CPL row (form or thank-you page likely broken) |

Notes:
- CTR-goal (Brand Awareness) rows are judged on CTR and CPC, never on leads.
- A CPL-goal Reddit row with zero leads is a funnel question: read the offer before blaming the audience.
- Compare CTR with this account's own Reddit median, not external benchmarks.

## Output

```
Account: <name> | Window: <start> to <end> | Currency: <cur> | Reddit: <connection status>
Summary: <P> PASS, <W> WARN, <F> FAIL. Spend <x>, leads <n>, CPL <y>, MQL rate <z> vs account <b>.

Scorecard
| Layer | Verdict | Evidence | Confidence |

By target group
| Target group | Reach | Spend | Clicks | CTR | Leads | CPL | MQLs | Opps | Verdict |

By ad
| Ad | Format | Impressions | CTR | Leads | CPL | Verdict |

Ranked fixes
| # | Fix | Why | Expected effect | Next skill |
```

Rank fixes by money at risk: broken offers and tracking first, then targeting, then creative, then budget. For each fix name an optional next step by folder: `reddit-community-targeting-finder`, `reddit-native-voice-ad-copy`, `reddit-carousel-ads`, `reddit-channel-settings-tuner` or `reddit-retargeting-layers`.

## Rules

- Read-only. Make no changes, and do not offer to make them inside this skill.
- Every figure carries its window and currency. Never add numbers across different windows.
- Mark LOW CONFIDENCE rows and give no KILL-style verdict on them unless spend is clearly wasted.
- Write "not reported" for missing metrics; never estimate them.
- If the CRM is not connected, say opportunity data is unavailable rather than showing 0.
- Name the account and window in the first line.
