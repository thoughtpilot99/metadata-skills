---
name: meta-account-audit
description: Use this skill when the user wants a read-only health check of their Facebook and Instagram advertising in Metadata. It grades connection, campaign structure, audience sizes, placements, creative count and diversity, fatigue, offers and conversions, each as PASS, WARN or FAIL with the evidence and the fix. It changes nothing. Trigger phrases include "audit my Meta ads", "Facebook account audit", "how healthy is our Instagram setup", "review our Meta campaigns", "what is wrong with Facebook", "Meta ads checkup".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the Facebook/Instagram channel connected for live data.
---

# Meta account audit

A read-only audit of Facebook and Instagram advertising in one Metadata account. It runs eight checks in a fixed order, gives each one PASS, WARN or FAIL with the numbers behind it, and ends with the three fixes worth doing first. It is for a marketer or agency taking over an account, or a monthly review.

The order matters: a disconnected channel or a mis-wired lead form explains bad numbers further down, so those are checked first.

## Inputs

- **Required:** none.
- **Recommended:** target CPL (or cost per MQL).
- **Optional:** a campaign name filter, a window (default last 30 complete days), "Facebook only" or "Instagram only".

Without a target CPL, use the account's median Meta CPL over the window and say so.

## Step 0: Preflight

1. `get_current_date`: window ends yesterday.
2. `get_account_details`: name the account.
3. `get_integrations_status` with `platformName` Facebook, then Instagram: read `connected`, `enabled`, `errors`, `currency`. If neither is connected, stop. Report check A as FAIL and offer to start the Meta connection. Also note whether a CRM is connected (needed for check H).

## Step 1: Pull the data

4. `list_wizard_campaigns` (page through all) and keep campaigns with a FACEBOOK or INSTAGRAM channel. For each active one, `get_campaign_by_wizard_id`: channels, daily budgets, audiences, ad groups, lead gen forms, bid strategy.
5. `experiment_performance_stats` with `channels: ["FACEBOOK", "INSTAGRAM"]`, the window, `size` 50 and paging until `totalElements` is covered. Keep spend, impressions, clicks, leads, MQLs, CPL, CTR, `audienceSize`, `adTypes`, `offerType`, `goal`.
6. `performance_metrics` with `endpoint: "ads"`, `channels: ["FACEBOOK"]`, `usedInActiveExperiments: true`. Note: this filter has no INSTAGRAM value, so Instagram ad rows come from step 5.
7. `performance_metrics` with `endpoint: "offer"`, `channels: ["FACEBOOK"]`, with `oppsStartDate`/`oppsEndDate` for `totalOpps` and `cpOppInfluenced`.
8. `get_matched_audiences` with channel FACEBOOK and the audience types in use: `matchCount`, `inactive`.
9. `get_offer` with `offer_id` for each offer on a Meta channel: read `channel`.
10. `get_converted_leads_summary` with `channels: ["FACEBOOK", "INSTAGRAM"]` and the window: `mqlRate`, `uniqueDomain` vs `total`, `influencedOpps`.

## Step 2: Run the checks

| # | Check | PASS | WARN | FAIL |
|---|---|---|---|---|
| A | Connection | Both connected, no errors | One channel has errors | Disconnected while campaigns are active |
| B | Structure | Lead Gen campaigns on CPL groups; each offer's channel matches its slot | Over 12 experiments per channel in a 1x1x1 build | A LinkedIn or Microsoft form in a Meta slot, or a CTR group on Lead Gen |
| C | Audience size | Every active Meta audience 50K+ | 20K to 50K | Under 20K, or `inactive=true` on a live audience |
| D | Placements | Placement choice matches creative shapes | Not readable through MCP | Manual Stories/Reels with no vertical creative |
| E | Creative count and diversity | 4+ active ads per channel and 2+ formats or angles | 2 to 3 ads | 1 ad per channel |
| F | Fatigue | CTR stable, est. frequency under 3 per 7 days | One of the two signals | Est. frequency over 3 in 7 days and CTR down 20%+ from the first week |
| G | Offers | Native form on Meta with formConversionRate reported; form fields match the ICP | Landing page only, or 8+ fields | An offer with spend and 0 leads over 14 days |
| H | Conversions and pipeline | CPL at or under target, MQLs and opps reported | CPL 1 to 1.5× target, or CRM not connected | CPL over 2× target or 0 leads with spend over 2× target CPL |

How to read the harder ones:
- **D:** the MCP reads placement settings only where the campaign read shows them, and reports no per-placement results. Mark WARN "not readable" rather than guessing, and suggest exporting Meta's placement breakdown.
- **F:** the MCP reports no frequency. Estimate it as impressions in the last 7 days divided by `audienceSize`, label it "estimated", and compare CTR in the last 7 days with the experiment's first 7 days (two `experiment_performance_stats` calls with `name`).
- **E:** count distinct ad names, not rows; one ad on two channels is one creative.

## Decision rules

| Result | Verdict |
|---|---|
| Any FAIL in A or B | **FIX FIRST**: everything else is unreliable until fixed |
| FAIL in C, E or F | **FIX**: name the fix and the skill that does it |
| Under 50 clicks or 5 conversions in a row | **LOW CONFIDENCE**: report, do not grade it FAIL |
| Metric missing | **MISSING**: never estimate it silently |

Thresholds are rules of thumb: Meta fatigue at frequency 3 to 4 per 7 days with CTR down 20%+, and Meta reach under 50K is too narrow.

## Confirmation gate

None needed: this skill only reads. If the user asks to act on a finding, stop and hand off to the matching skill as a next step (for example meta-creative-fatigue-rotator or meta-placements-optimizer), which carries its own approval gate.

## Verify and receipt

Nothing changes, so there is nothing to undo. List every call that failed or returned partial data, and mark the affected check MISSING.

## Output

```
Account: <name> | Meta audit | Window: <start> to <end> | Currency: <cur>
Summary: <n> PASS, <n> WARN, <n> FAIL. Top fix: <one line>.

| # | Check | Verdict | Evidence (numbers, window) | Fix |

Top 3 fixes, in order
1. <fix> (expected effect, skill to use)
```

Then a short table of the worst 5 experiments by spend with 0 leads.

## Rules

- Read only. Never call a create, update, remove, archive or launch tool.
- Every figure carries its window and currency.
- Never sum Facebook and Instagram conversions from different attribution windows.
- Never grade on low-confidence data without saying so.
- Never call estimated frequency "frequency": label it estimated.
- Judge Brand Awareness (CTR goal) experiments on CTR and CPC, never on leads.
