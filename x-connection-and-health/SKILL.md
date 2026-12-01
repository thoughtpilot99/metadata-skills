---
name: x-connection-and-health
description: Use this skill when the user wants to connect, reconnect, check or disconnect their X (Twitter) ads account in Metadata, or asks what Metadata can actually do with X. It reads the X integration status, diagnoses problems, gets the connect link or disconnects only after approval, and explains plainly that this MCP cannot build X campaigns or ads. Trigger phrases include "connect X", "connect Twitter ads", "is X connected", "reconnect Twitter", "disconnect X", "what can Metadata do with X", "X integration health".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Connecting needs the user to finish OAuth in a browser; disconnecting is destructive.
---

# X connection and health

Checks the health of the X (Twitter) ads connection in Metadata, connects or reconnects it, or disconnects it, and tells the user exactly what Metadata can and cannot do with X through this MCP.

**Say this up front, every time:** this MCP cannot create X campaigns, X ads, X offers or X target groups. `create_campaign` has no X channel. To build or edit X campaigns, use X Ads Manager, or X's own MCP server if the user has it. What works here for X:

| Works through this MCP | Tool |
|---|---|
| Connection status | `get_integrations_status` |
| Connect or reconnect | `connect_channel` with `x` or `twitter` |
| Disconnect | `disconnect_channel` with `twitter` |
| Leads captured from X | `get_converted_leads_summary` with `channels: ["TWITTER"]` |
| Audiences on X | `get_matched_audiences` with `channel: "TWITTER"`; TWITTER_RETARGETING type in `list_audiences` |
| Remove X ads or audiences from older campaigns | `remove_ad_from_campaign`, `remove_audiences_from_campaign` with TWITTER |

Not available for X: spend, impressions or CPL reports (the `performance_metrics` and `experiment_performance_stats` channel filters have no TWITTER value), campaign launch, budgets, bids.

## Inputs

- **Required:** what the user wants: check, connect, reconnect or disconnect. Default: check.
- **Optional:** which X ads account they expect to see (name), to catch a wrong-account connection.

## Step 0: Preflight

1. `get_current_date`: to judge how old the connection is.
2. `get_account_details`: name the Metadata account. Connecting X grants that account access to the user's X ads data, so the account must be the right one.

## Step 1: Diagnose

3. `get_integrations_status` with `platformName: "Twitter"`. If nothing comes back, call it without a filter and read the `channels` row with type TWITTER.
4. Read `connected`, `enabled`, `businessAccountName`, `businessAccountId`, `currency`, `connectedAt`, `userFullName`, `errors`.
5. If the user named an expected X ads account, compare it with `businessAccountName`.

## Decision rules

| Condition | Verdict | Action |
|---|---|---|
| `connected` true, `enabled` true, no `errors` | **HEALTHY** | No change |
| `connected` true with `errors` (token, permission) | **RECONNECT** | Offer a fresh connect link |
| `connected` true but `businessAccountName` is not the expected account | **WRONG ACCOUNT** | Disconnect, then connect with the right X login |
| `connected` false | **NOT CONNECTED** | Offer the connect link |
| `connected` true, `enabled` false | **DISABLED** | Report; the user enables it in the Metadata UI |
| `connectedAt` older than 12 months, no errors | **HEALTHY, WATCH** | No change; note tokens can expire |

## Confirmation gate

Both writes need their own approval in this conversation.

**Connect or reconnect.** Preview: Metadata account name, channel X, and that the link starts an OAuth grant giving Metadata access to the user's X ads data. Ask "Do you want me to get the X connect link for <account>?" Only after a yes, call `connect_channel` with `channel: "x"` and `acknowledge_data_access: true`. Never set that flag unless the user asked to connect. Show the returned URL, tell the user to open it, sign in to X and choose the ads account, and to come back and say when it is done. Wait. Do nothing else until they confirm.

**Disconnect.** Preview: account name, the X ads account (`businessAccountName`), and the effect: data from X stops syncing, X leads and audiences stop updating, and any campaign still holding X items may be affected. Ask the user to confirm the disconnect by name. Only after a yes, call `disconnect_channel` with `channel: "twitter"` (the disconnect tool does not accept `x`). For a wrong-account fix, disconnect and connect are two separate approvals.

## Verify and receipt

- After the user says the connect flow is done: `get_integrations_status` again. Report connected and `businessAccountName`, or the error if it is still not connected. Never report "connected" from the link alone.
- After a disconnect: `get_integrations_status` and show `connected` true → false.
- Receipt: action, time from `get_current_date`, X account before → after.
- Undo: a disconnect is undone by connecting again (new OAuth). A connect is undone by disconnecting.

## Output

```
Account: <Metadata account> | Channel: X (TWITTER) | Checked: <date>
Verdict: <HEALTHY, RECONNECT, WRONG ACCOUNT, NOT CONNECTED, DISABLED>
| Field | Value |
| connected / enabled / X ads account / currency / connected since / connected by / errors |

What Metadata can do with X here: leads summary, X audiences, connection management, removing X items from campaigns.
What it cannot: build or launch X campaigns or ads. Use X Ads Manager or X's MCP.
```

Optional next steps: `x-performance-and-leads-report` or `x-campaign-cleanup`.

## Rules

- State the "cannot build X campaigns" limit before doing anything else.
- `connect_channel` uses `x` or `twitter`; `disconnect_channel` uses `twitter` only.
- Pass `acknowledge_data_access: true` only after the user asked to connect.
- Never disconnect without approval naming the account.
- Never call X connected until `get_integrations_status` shows it.
- Never invent X spend or performance figures.
