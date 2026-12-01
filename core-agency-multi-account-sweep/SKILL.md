---
name: core-agency-multi-account-sweep
description: Use this skill when an agency or multi-account operator wants one view across every Metadata client account they manage, to see which client needs attention first. It lists the accessible accounts, switches into each one in turn, pulls spend, leads, CPL, MQLs, opportunities and connection health for this week versus last week, always switches back to the home account at the end, and ranks clients by urgency. Read-only inside client accounts. Trigger phrases include "sweep all my clients", "which client needs attention", "check every account", "agency overview", "portfolio health", "multi-account report", "morning check across accounts".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, with a user that has access to more than one Metadata account (agency operator or super user).
---

# Agency multi-account sweep

Gives an agency operator one ranked table across all client accounts: who is on fire, who is drifting, who is fine. It visits each account, reads the same few numbers, then switches back home. It never changes anything inside a client account.

The trap: forgetting to switch back. The switch persists for about six hours, so a later "pause that campaign" would land in the last client visited. This skill always ends with `stop_impersonation`, even after an error.

## Inputs

- **Required:** none. Default: every account `list_user_accounts` returns for a regular user.
- **Recommended:** a name filter for super users (required by the tool for them), and a target CPL per client if the agency has one. Without one, judge each client against its own previous week.
- **Optional:**
  - window (default: last 7 complete days vs the 7 before)
  - a cap on accounts (default 15 per run; ask before going higher)
  - "deep", which adds an experiment-level waste count per client (more credits)

## Step 0: Preflight

1. `get_current_date`: set both windows, ending yesterday.
2. `get_account_details`: record the **home** account (`accountId`, `accountName`). If `switchedIntoAccount` is already true, call `stop_impersonation` first so the sweep starts clean.
3. `list_user_accounts`. Super users must pass `name` (or `account_id`); if the user gave no filter, ask for one in one message. A super user's name search returns matches paged at 20 and the tool has no page parameter, so narrow the name if the list looks cut off; regular users get their full list in one call. Keep `account_id`, `name`, `role`.

## Step 1: Approve the sweep

Show the account list, the count, and the credit estimate (about 6 reads per account at 1 credit each, plus 3 per performance report; "deep" adds about 4). Ask which accounts to include. See the gate below.

## Step 2: Loop, one account at a time

For each approved account, in order:

4. `impersonate_account` with `account_id` as a string. If it returns `success: false`, record "NO ACCESS" and move on. Do not retry.
5. `get_account_details`: confirm `effectiveAccountId` equals the target. If not, stop the loop, call `stop_impersonation`, and report the mismatch. Never read numbers you cannot attribute.
6. `get_integrations_status`: count disconnected, pending or reconnect-required channels, and whether a CRM is connected.
7. `account_level_stats` with `startDate`/`endDate` for this week (no `timeframe`), then again for last week. Keep spent, leads, mqls, cpl, triggeredOpps, influencedOpps. Empty totals mean zero delivery, not missing data.
8. "Deep" only: `experiment_performance_stats` with `launchedExperimentStatuses: ["Active"]`, `goals: "CPL"` (CTR-goal experiments capture no leads by design), `sort: "spent,desc"`, `size: 50`, this week's dates. Count experiments with spend ≥ $150 and 0 leads.
9. `stop_impersonation` before moving to the next account.

If any call fails mid-account, record the error for that client, call `stop_impersonation`, and continue with the next one.

Credit balance: `get_credit_balance` reports the balance of the token's account, so call it once at the end from the home account, not per client.

## Step 3: Finish

10. `stop_impersonation`, unconditionally, even if the loop broke.
11. `get_account_details`: confirm `switchedIntoAccount` is false and the effective account is home. Say so in the output.

## Decision rules

Compute per client: spend change %, CPL change %, leads change %, MQL change.

| Condition (this week vs last) | Points |
|---|---|
| Any planned channel disconnected or LinkedIn pending | +40 |
| Spend > $0 last week and $0 this week (delivery stopped) | +40 |
| CPL up 30% or more, with 10+ leads in each week | +25 |
| Leads down 30% or more while spend is flat or up (within ±10%) | +25 |
| Spend up 40% or more with no lead increase | +20 |
| "Deep": 3+ experiments with ≥ $150 and 0 leads | +15 |
| Reconnect required (still delivering) | +10 |
| No CRM connected | +5 |

| Score | Verdict | Action |
|---|---|---|
| 40+ | **URGENT** | Look today; name the first thing to check |
| 15 to 39 | **WATCH** | Review this week |
| under 15 | **HEALTHY** | No action |
| under 10 leads in both weeks | **LOW DATA** | Percent changes are noise; report raw numbers only |
| switch failed | **NO ACCESS** | Ask the account admin for access |

Sort by score, then by this week's spend, highest first.

## Confirmation gate

`impersonate_account` re-scopes every later call, so the sweep gets one approval up front.

- Preview: the accounts to visit (name and ID), the window, "read-only, no changes in any client account", and the estimated credits.
- Ask: "Sweep these N accounts? Reply yes, or list the ones to skip."
- The approval covers reading only. If the user then asks to change something in a client, that needs a separate switch into that one account and its own preview and approval in whatever skill does the change.

## Verify and receipt

- Report the final context: "Switched back to <home account> (<id>)", from the last `get_account_details`.
- List any accounts that failed and why.
- Undo is not needed: nothing was written.

## Output

```
Sweep: <N> accounts | Window: <start> to <end> vs <start> to <end> (complete days) | Home: <name>, context restored
Summary: <U> URGENT, <W> WATCH, <H> HEALTHY, <L> LOW DATA, <X> NO ACCESS.

| Rank | Client | Verdict | Score | Spend (this wk, chg) | Leads (chg) | CPL (chg) | MQLs | Opps trig/infl | Issues |

URGENT detail
- <Client>: <the one-line reason> | first check: <what to look at>
```

Currency per client from its channel `currency`; never total spend across clients in different currencies.

## Rules

- Always end with `stop_impersonation`, and confirm it with `get_account_details`.
- Never write anything inside a client account in this skill.
- Never attribute numbers to a client until `effectiveAccountId` confirms the switch.
- Never add spend across currencies.
- Never treat an ABM "account" (a target company) as a reason to switch tenants.
- Mark percent changes on fewer than 10 leads as LOW DATA.
- State both windows on every figure.
