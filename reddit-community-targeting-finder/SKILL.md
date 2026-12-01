---
name: reddit-community-targeting-finder
description: Use this skill when the user wants to find the right subreddits and Reddit interests for a B2B offer and save them as a sized Reddit target group in Metadata. It searches Reddit communities and interests, shortlists them with a relevance reason for each, sizes the result with a Reddit estimate, gives a WIDEN / OK / NARROW verdict, and saves the target group only after approval. Trigger phrases include "find subreddits for our ICP", "which Reddit communities should we target", "build a Reddit audience", "Reddit target group for DevOps leaders", "size a Reddit audience", "subreddit targeting", "Reddit interests for marketers".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude. Saving a target group is a write; Reddit does not need to be connected until launch.
---

# Reddit community targeting finder

Turns a plain description of a buyer ("platform engineers at mid-market SaaS") into a Reddit target group in Metadata: a shortlist of communities and interests with a reason for each, a reach estimate, a verdict, and a saved target group ready for a campaign. It is for operators who know their ICP but not which subreddits that ICP actually reads.

The trap an average operator falls into: picking the biggest subreddits with the right word in the name. r/marketing has a large audience that is mostly students and job seekers. Small, specific communities (r/devops, r/sysadmin, r/PPC) usually beat big generic ones for B2B. This skill ranks for fit first and size second.

## Inputs

- **Required:** who the buyer is (role, industry or problem). One sentence is enough.
- **Recommended:**
  - countries (default: United States)
  - the offer or topic, which sharpens the relevance reasons
- **Optional:**
  - communities the user already knows they want, or wants excluded
  - a target group name (default: `RD <persona> <geo>`, under 50 characters)
  - "shortlist only", which skips saving

Ask once, in a single message, only if the buyer description is missing.

## Step 0: Preflight

1. `get_current_date`: stamp the shortlist date.
2. `get_account_details`: name the account in your first line.
3. `get_integrations_status`: note whether REDDIT is connected. A target group is built without a live connection on purpose, so do not block on it, but say that the connection will be a launch blocker.
4. `get_credit_balance`: saving costs about 5 credits, and each search or estimate about 1.
5. `list_target_groups` with `name` set to "RD" and the persona: reuse a close existing group instead of building a duplicate.

## Step 1: Search communities and interests

6. Write 6 to 12 search terms from the buyer description: job words (devops, sysadmin, revops), tool words (kubernetes, salesforce, hubspot), and problem words (cloud costs, attribution). Each term needs at least 2 characters.
7. `search_reddit_criteria` with `criteria_type: "communities"` and the terms. Each term is searched on its own and merged. Keep `externalId` and `name` exactly as returned.
8. `search_reddit_criteria` with `criteria_type: "interests"` and 3 to 5 broader terms.
9. `search_reddit_criteria` with `criteria_type: "locations"` and the country names. Keep the numeric `id` of each country, not the object.
10. If the user wants topics blocked (crypto, careers), `search_reddit_criteria` with `criteria_type: "keywords"` for the exclude block.

## Step 2: Shortlist with reasons

Score every community before sizing anything:
- **Fit:** does the community's name and purpose match the buyer's job or problem? Write one line of reason per community. If the name is ambiguous, say "fit unclear" rather than guess.
- **Intent:** practitioner communities where people ask work questions rank above news, meme or career communities.
- **Noise:** drop student, career-advice and job-hunting communities unless the offer is about hiring.

Group the keepers into one theme per target group (for example "infra practitioners" or "paid search operators"). Mixing themes in one group hides which theme works.

## Step 3: Size it

11. Build the targeting: LOCATION first, `isModifiable: false`, with `countries` as numeric ids; then a block with COMMUNITIES (and INTERESTS if used) as `{externalId, name}` arrays; exclude keywords if any. Include blocks are AND-joined, so an extra INTERESTS block narrows reach, it does not add to it.
12. `estimate_target_group` with `channel: "REDDIT"` and that targeting. Read `matchCount` and `isMatchCountTooSmall`.
13. If the verdict is WIDEN or NARROW, adjust once (WIDEN: add related communities to the COMMUNITIES list or add countries; NARROW: remove the weakest communities or add an INTERESTS block) and estimate again. Show both rounds.

## Decision rules

Reach numbers below are rules of thumb for B2B prospecting on Reddit, not Metadata or Reddit guarantees.

| Condition | Verdict | Action |
|---|---|---|
| `isMatchCountTooSmall` is true | **BLOCKED** | Never save. Add communities or countries and re-estimate |
| matchCount under 100K | **WIDEN** | Add related communities or countries; small groups spend slowly and learn slowly |
| 100K to 3M | **OK** | Save |
| Over 3M, or interests only with no communities | **NARROW** | Remove generic communities or interests; broad groups drift to consumers |
| Fewer than 3 communities with stated fit | **WIDEN** | One subreddit is too fragile to test |

## Confirmation gate

Before `create_reddit_target_group`, show one preview:
- target group name (under 50 characters, unique)
- countries, then each community and interest with its reason
- exclusions
- estimated reach, verdict, and about 5 credits

Ask "Save this Reddit target group?" The user may drop items first. Only after a yes, call `create_reddit_target_group` with the exact targeting that was estimated. This skill only creates a Reddit target group because the user asked for Reddit; never call it for a LinkedIn request. If the user changes the shortlist after the estimate, estimate again before saving.

## Verify and receipt

- `list_target_groups` with the new name, then `retrieve_target_group_by_id` to read back channel, size and targeting.
- Receipt: ID, name, channel REDDIT, community count, reach.
- Undo: there is no delete tool here. Rename or retarget it with `update_target_group` (retrieve first, send the full object, estimate first), or delete it in the Metadata UI.

## Output

```
Account: <name> | Shortlist date: <date> | Geo: <countries>
Summary: <N> communities kept of <M> found; reach <matchCount> (<verdict>).

| Community | Theme | Fit reason | Keep? |
| Interest | Fit reason | Keep? |
Estimate rounds: | Round | Change | matchCount | Verdict |
```

Then the gate, and after approval the receipt. Suggest `reddit-campaign-builder` as an optional next step.

## Rules

- Every community, interest, keyword and location must come from `search_reddit_criteria`. Never type an externalId from memory.
- LOCATION is always the first include block, `isModifiable: false`, numeric ids.
- Always estimate with `channel: "REDDIT"` and report reach before saving.
- Never save when `isMatchCountTooSmall` is true.
- Never pass a target group id as an audience id. Audiences in a block come from `get_matched_audiences` (`mdAudienceId`).
- If "shortlist only", skip the gate and save nothing.
