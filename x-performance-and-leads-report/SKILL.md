---
name: x-performance-and-leads-report
description: Use this skill when the user wants to know what X (Twitter) ads are producing as seen from Metadata: leads, lead quality, pipeline and X audiences. It pulls X leads with MQL rate and opportunities, compares them with other channels, lists X and X retargeting audiences, and states plainly which X numbers Metadata does not have. Read-only. Trigger phrases include "how many leads from X", "Twitter leads report", "is X driving pipeline", "X lead quality", "X audiences in Metadata", "Twitter retargeting audiences", "X performance report".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with X connected for current data. Read-only.
---

# X performance and leads report

A read-only report of what Metadata knows about X (Twitter): leads captured from X, their quality and pipeline, how X compares with the other channels, and which audiences exist for X. It is for a marketer who runs X ads in X Ads Manager and wants to know whether X leads are worth it.

**The honest scope, stated first:** this MCP cannot create or report X campaigns the way it does LinkedIn or Reddit. There is no X spend, impressions, clicks or CPL in Metadata's performance tools: the `performance_metrics` and `experiment_performance_stats` channel filters have no TWITTER value. Lead counts, quality and pipeline from X are available. For spend and delivery, use X Ads Manager or X's own MCP, and give this skill the spend if you want cost per lead.

## Inputs

- **Required:** none. Default window: last 90 complete days (X lead volume is usually low).
- **Recommended:** X spend for the same window from X Ads Manager, to compute cost per lead and per MQL.
- **Optional:** a campaign name filter, a comparison window (previous period).

## Step 0: Preflight

1. `get_current_date`: window ends yesterday; previous period is the same length before it.
2. `get_account_details`: account name and currency.
3. `get_integrations_status` with `platformName: "Twitter"`: if X is not connected, say the data may be stale or empty and continue; this is read-only.

## Step 1: X leads and quality

4. `get_converted_leads_summary` with `channels: ["TWITTER"]`, `startDate`, `endDate`. Read `total`, `uniqueLeads`, `uniqueDomain`, `mqls`, `mqlRate`, `fullyEnriched`, `syncedToMa`, `influencedOpps`, `triggeredOpps`, `influencedAmount`, `triggeredAmount`.
5. Same call for the previous period.
6. `get_converted_leads_summary` with no channel filter for the account baseline, and once each with `channels: ["LINKEDIN"]` and `["REDDIT"]` (or whichever channels the account runs) for comparison.
7. If the user gave a campaign name, repeat step 4 with `campaignName`.

## Step 2: X audiences

8. `get_matched_audiences` with `channel: "TWITTER"` and `type` set to `["WEBSITE_RETARGETING", "CONTACT_LIST", "FIRMOGRAPHIC_INCLUDE", "MA_CONTACTS_DYNAMIC", "SFDC_CONTACTS_DYNAMIC"]` (the field is required). Page with `size: 200`. Keep name, type, `matchCount`, `inactive`.
9. `list_audiences` with `type: ["TWITTER_RETARGETING"]`: X-native retargeting audiences synced into Metadata, with status and size.
10. `performance_metrics` with `endpoint: "customAudience"` and `audienceTypes: ["TWITTER_RETARGETING"]` for the window. Rows show only what Metadata attributes to those audiences in its own experiments. If every row is empty or zero, say "no Metadata-run delivery on X audiences", which is expected; never present it as X Ads Manager data.

## Decision rules

Rules of thumb. LOW CONFIDENCE means under 5 leads in the window.

| Condition | Verdict | Meaning |
|---|---|---|
| X leads under 5 | **INSUFFICIENT DATA** | No quality judgement; widen the window |
| X mqlRate at or above account baseline, and any opps | **KEEP** | X leads are as good as the rest |
| X mqlRate 50% to 100% of baseline | **WATCH** | Check targeting in X Ads Manager |
| X mqlRate under 50% of baseline on 20+ leads | **FIX** | Lead quality problem: audience or offer on X |
| uniqueDomain under 30% of total | **CONCENTRATED** | A few companies dominate; check for spam or one account |
| Cost per MQL (with user spend) over 2× the account's other channels | **CUT CANDIDATE** | Recommend moving budget, decided in X Ads Manager |
| X audiences with `inactive: true` | **STALE** | Not live on X; rebuild or reconnect |

Never compute cost figures without a spend number the user supplied; label any such figure "spend from X Ads Manager, user-provided".

## Output

```
Account: <name> | Window: <start> to <end> (<n> days) | Currency: <cur> | X: <connected or not>
Summary: <N> X leads (<prev> previous period), MQL rate <x>% vs account <y>%, <k> opps. Verdict: <verdict>.

Leads by channel (same window)
| Channel | Leads | Unique domains | MQLs | MQL rate | Influenced opps | Triggered opps |

X audiences
| Audience | Type | Size | Active | Source |

Not available from Metadata for X: spend, impressions, clicks, CTR, CPL by ad. Source: X Ads Manager.
```

If the user supplied spend, add: `| X spend (user) | Cost per lead | Cost per MQL | Cost per opp |`.

Optional next steps: `x-connection-and-health` if data looks stale, `x-campaign-cleanup` if old campaigns still carry X items.

## Rules

- Read-only. Change nothing.
- State the X reporting limits in the first paragraph of the answer.
- Never pass TWITTER to a channel filter that does not list it.
- Never add leads across different windows; label every figure with its window.
- Never invent X spend, impressions or CTR.
- Treat `mqlRate` as a secondary signal; clients define MQL differently.
