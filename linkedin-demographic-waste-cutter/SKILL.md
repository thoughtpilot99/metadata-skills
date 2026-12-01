---
name: linkedin-demographic-waste-cutter
description: Use this skill when the user wants to find LinkedIn spend going to the wrong people or places, such as countries, seniorities or job functions that cost money and never become qualified leads. It ranks countries by CPL, audiences and target groups by CPL and lead quality, reads lead job titles for junior or off-target roles, and adds exclusions to target groups only after approval. Trigger phrases include "cut LinkedIn waste by country", "which seniorities are wasting money", "exclude junior titles on LinkedIn", "LinkedIn CPL by country", "wrong job functions in our leads", "tighten LinkedIn targeting".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with the LinkedIn channel connected for write steps.
---

# LinkedIn demographic waste cutter

Finds LinkedIn spend that lands on segments that never turn into qualified pipeline, and removes those segments from targeting behind approval. The output is a ranked waste list by country, audience and title band, with proposed exclusions. Built for paid social managers who see leads but not the right leads.

**What the MCP can and can't see:** country performance comes with spend (`demographic_country_stats`). Spend by seniority or job function is not available in any tool. This skill uses two proxies for those: CPL of audiences or target groups that are split by persona, and the job titles on converted leads. For true spend by seniority, the user can export LinkedIn Campaign Manager's demographics report and paste it.

The trap is cutting on CPL alone. A country with high CPL and real opportunities is not waste.

## Inputs

- **Required:** none. Default window: last 60 complete days.
- **Recommended:** target CPL; the ICP seniorities and functions; countries the business can sell to.
- **Optional:** campaign filter; "report only".

## Step 0: Preflight

1. `get_current_date`.
2. `get_account_details`: name the account.
3. `get_integrations_status`: LinkedIn connected; note CRM status (opportunity data).
4. `get_credit_balance` before writes (5 credits per target group update).

## Step 1: Country

5. `demographic_country_stats` with `channels` "LINKEDIN", `fromMonth`/`toMonth` for the window, `size` 500, `sort` "spend,desc". Keep spent, clicks, leads, mqls, cpl, totalOpps.

## Step 2: Audience and target group

6. `performance_metrics` with `endpoint` customAudience, `channels` ["LINKEDIN"], `startDate`/`endDate` for the window, `oppsStartDate`/`oppsEndDate`, `usedInActiveExperiments` true.
7. Repeat with `endpoint` "customAudience/group".
8. Where names reveal the persona (for example "VP Marketing NA"), read CPL by persona from these rows.

## Step 3: Title bands from leads

9. `get_converted_leads_summary` with `channels` ["LINKEDIN"], `startDate`/`endDate` for the window, and `jobTitle` set in turn to: intern, student, assistant, coordinator, specialist, manager, director, VP, head, chief. Record total, mqls and `mqlRate` per band. `jobTitle` is a partial match, so bands overlap (a "Marketing Director Assistant" counts twice); say so, and treat shares as approximate.
10. `get_converted_leads_summary` with `channels` ["LINKEDIN"], the same dates, and `countries` for each high-spend country to compare lead quality.

## Step 4: Find the exclusion targets

11. For each target group in the waste rows: `list_target_groups` with `name`, then `retrieve_target_group_by_id`. Note which criteria have `isModifiable` true. Location is usually locked.
12. `search_target_group_criteria` with `channel` LINKEDIN and `criteria_type` seniority or jobFunctions for exclusion ids.

## Decision rules

Let W = 2 × target CPL (or $150 with no target), M = median LinkedIn CPL.

| Condition (window) | Verdict | Action |
|---|---|---|
| Country spend ≥ W, 0 leads | **CUT** | Exclude country |
| Country or audience CPL > 2 × M with 5+ leads, and MQL rate under half the account's | **CUT** | Exclude or rebuild |
| Title band is 20%+ of leads with MQL rate under 10% | **CUT** | Exclude that seniority |
| CPL 1.5 to 2 × M, or under 5 leads | **WATCH** | Recheck in 14 days |
| Any influenced or triggered opportunity | **PROTECT** | Never cut here |
| CPL at or below M | **KEEP** | No change |

- Under 50 clicks or 5 leads is LOW CONFIDENCE: no cut unless spend is past W with zero leads.
- A country the business can't sell to is CUT regardless of CPL.
- Thresholds are rules of thumb, not Metadata guarantees.

## Confirmation gate

A target group change can affect every campaign that uses it, so each target group gets its own approval.

1. Preview per target group: ID, name, campaigns using it, exclusions now → proposed (seniority, function, or company criteria), reach before → after from `estimate_target_group`, expected daily spend moved, 5 credits.
2. Before previewing, run `estimate_target_group` with the full merged targeting (location first, `isModifiable` false). If `isMatchCountTooSmall` is true or reach falls under 10,000, drop or soften the change.
3. On approval: `update_target_group` with `target_group_id`, the current `name`, and the complete `targeting` object (all include blocks plus the full exclude block with existing exclude audiences kept). It is a full replacement.
4. Countries: the include location block is usually locked (`isModifiable` false). Add the country as a `NATIVE_LOCATION` criterion in the `exclude` block if that block is modifiable; otherwise the cut means a new target group without that country (`create_target_group` after estimate), swapped in by the user later. Seniority and function cuts go in `exclude.criteria` as `SENIORITY` or `JOB_FUNCTION` with ids from `search_target_group_criteria`. Audiences (not target groups) can't be edited here; propose a rebuilt audience instead.
5. If any response says `requires_confirmation`, nothing changed; show it.

## Verify and receipt

- `retrieve_target_group_by_id` after each update: exclusions before → after, new size.
- Undo: `update_target_group` with the saved original targeting, behind the same gate.
- Recheck CPL and MQL rate after 14 days.

## Output

```
Account: <name> | Window: <start> to <end> | Currency: <cur> | W: $<w> | Median CPL: $<m>
Summary: $<x> in CUT segments (<share>% of LinkedIn spend); <c> CUT, <w> WATCH, <p> PROTECT.

Countries
| Country | Spend | Leads | MQLs | CPL | Opps | Verdict |
Audiences / target groups
| Name | Type | Spend | Leads | CPL | MQL rate | Opps | Verdict |
Title bands (from leads; no spend by seniority is available)
| Band | Leads | Share | MQL rate | Verdict |
```

## Rules

- Never present title-band data as spend by seniority.
- Never send a partial `targeting` object to `update_target_group`; always merge onto the retrieved config.
- Never update without an estimate showing `isMatchCountTooSmall` false.
- Never cut a PROTECT segment.
- Never change targeting without approval for that exact target group.
- If the user said "report only", skip the gate.
