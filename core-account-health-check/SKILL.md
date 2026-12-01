---
name: core-account-health-check
description: Use this skill when the user wants to know whether a Metadata account is set up correctly and ready to run paid campaigns. It checks channel connections (including ones that need reconnecting), CRM and marketing automation, AI credit balance, recent credit spend and pending payments, account UTM defaults, brand kit and LinkedIn conversion tracking, then returns a readiness score out of 100 and a ranked fix list. It can hand out connection links for missing channels or CRM after approval. Trigger phrases include "account health check", "is my account set up", "are we ready to launch", "what is disconnected", "check my integrations", "readiness score", "audit my Metadata setup".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Connection links need the account owner to finish OAuth in a browser.
---

# Account health check

Audits the plumbing of a Metadata account before anyone spends money: channels, CRM, credits, tracking defaults and brand assets. It produces a readiness score out of 100, a verdict, and a ranked fix list. It is for the operator who inherits an account, onboards a client, or wants to know why campaigns stopped. The only write it offers is a connection link, behind a gate.

The trap an average operator falls into: reading `connected: true` as healthy. A LinkedIn connection can be connected and still not launch-ready (`connectionPending`), and an empty UTM field is never "no UTMs".

## Inputs

- **Required:** none. With no input, it checks the account you are acting on.
- **Recommended:** the company website domain, for the brand kit check. Default: the domain in `get_account_details`; ask only if none is there.
- **Optional:**
  - channels the user plans to run (scores only those as required; default: every channel that has ever been connected, plus LinkedIn)
  - a payment reference, if the user says a top-up has not landed
  - "report only", which skips the connection offer

## Step 0: Preflight

1. `get_current_date`: anchor "recent" and the credit runway maths.
2. `get_account_details`: name the effective account (`effectiveAccountName`, `effectiveAccountId`) in your first line. If `switchedIntoAccount` is true, say so.

## Step 1: Integrations

3. `get_integrations_status` with no filter. For each channel (FACEBOOK, INSTAGRAM, LINKEDIN, GOOGLE_ADS, MICROSOFT_ADS, TWITTER, REDDIT) record `connected`, `enabled`, `businessAccountName`, `currency`, `connectedAt` and `errors`.
   - LinkedIn `connectionPending: true`: signed in but no ad account chosen. **Not launch-ready**, even though `connected` is true.
   - LinkedIn `reconnectRequired: true`: can still launch, but must be reconnected. Relay `action_required` word for word.
   - Any non-empty `errors` array counts as a reconnect.
   - Different `currency` values across channels: flag it, because cross-channel totals will mix currencies.
4. From `martech`: CRM (SALESFORCE, HUBSPOT), marketing automation (HUBSPOT, PARDOT, ELOQUA, MARKETO), Google Analytics. From `apps`: G2 and Slack.

## Step 2: Credits and billing

5. `get_credit_balance`. If it returns an error, the balance is **unknown**, not zero. If `direct_use_charged` is false, credits cannot block work; score full marks.
6. `get_credit_transactions` with `size: 100` (rows are newest first; request the next `page` until the rows reach back 14 days or `total_pages` runs out). Sum the negative `amountUsd` rows by day over the last 14 days to get the average daily burn. Runway = `balance_usd` ÷ daily burn. Note the top three `source` values.
7. Only if the user gave a payment reference, or a recent `maxio_topup` row exists and the user says the balance looks wrong: `get_payment_status` with that `reference_id`. "pending" means charged but not yet credited; poll no faster than every 20 to 30 seconds.

## Step 3: Tracking and brand

8. `get_account_utm_defaults`. Per channel, read `origin`. `platform_default` means the account never set its own UTMs, so campaigns track with Metadata's generic values. A placeholder value such as "UPDATE ME" counts as not set. Never report "no UTMs".
9. `list_linkedin_conversions`, only if LinkedIn is connected. Count enabled conversions, and any with `last_received_at` null (never fired) or older than 14 days.
10. `get_brand_kit` with the domain. A "not found" result means no brand kit exists yet.

## Decision rules

Score each check, then add them up.

| Check | Points | Full marks when |
|---|---|---|
| Planned ad channels connected | 25 | every planned channel `connected` and not pending |
| No reconnect needed | 10 | no `reconnectRequired`, no `errors` |
| CRM connected | 20 | Salesforce or HubSpot connected (needed for opportunity data) |
| Marketing automation | 5 | one MA platform connected |
| Credits | 15 | not exhausted and runway 14+ days (7 to 13 days: 8 points; under 7: 0) |
| UTM defaults customised | 10 | every planned channel account_default origin, not platform_default |
| Brand kit present | 10 | `get_brand_kit` returns a kit with logo and colors |
| LinkedIn conversions firing | 5 | at least one enabled conversion hit in the last 14 days |

| Score | Verdict | Meaning |
|---|---|---|
| 85 to 100 | **READY** | Safe to build and launch |
| 60 to 84 | **FIX FIRST** | Can run, but reporting or delivery will have gaps |
| under 60 | **NOT READY** | Do not launch until the BLOCKER items are fixed |

Any planned channel disconnected or pending, or exhausted credits, is a **BLOCKER** and caps the verdict at NOT READY whatever the score. A missing CRM is never a blocker for launch, but say plainly that cost per opportunity cannot be measured without it.

## Confirmation gate

Connection links start a credential grant into the account, so they get their own gate.

- Preview: the channel or CRM, the tool (`connect_channel` with `channel` linkedin, meta, google, reddit or x; `connect_crm` with `crm` salesforce or hubspot), and that the user must finish OAuth in a browser.
- Ask: "Do you want the connection link for these? Reply with the ones to generate."
- Only for the items the user named, call the tool with `acknowledge_data_access: true`. Never set it without that request in this conversation.
- Show the URL, say "open this in your browser and tell me when it's done", then **wait**. For LinkedIn, relay `next_step`: they may need to choose the ad account and campaign group after signing in.
- Microsoft Ads and marketing automation platforms have no connect tool here. Point the user to Integrations in the Metadata app.

## Verify and receipt

- After the user confirms, call `get_integrations_status` with `platformName` for that platform and show before → after (`connected`, pending, errors).
- If it still shows disconnected, say so; do not mark the item fixed.
- Recompute the score and show old → new.
- Undo: a channel can be removed later with `disconnect_channel`, behind its own approval.

## Output

```
Account: <effectiveAccountName> (<id>) | Checked: <date> UTC
Readiness: <score>/100, <READY | FIX FIRST | NOT READY>. <one line on the biggest gap>

| Check | Status | Points | Detail |
(one row per check above)

Credits: $<balance> USD | burn $<x>/day (last 14 days) | runway <n> days | top uses: <sources>

Fix list (ranked: BLOCKER first, then by points lost)
1. [BLOCKER] <what> | how: <tool or Metadata UI path> | points recovered: <n>
```

Then offer the connection gate for any fixable item.

## Rules

- Never call a pending LinkedIn connection "connected and ready".
- Never treat an unreadable credit balance as zero.
- Never report "no UTMs configured"; report the origin.
- Never call `connect_channel` or `connect_crm` without the user asking for that platform in this conversation, and always pass `acknowledge_data_access: true` only then.
- Never continue other work while waiting on OAuth; wait for the user's word.
- State the currency on every money figure.
- If the user said "report only", make no tool calls that write.
