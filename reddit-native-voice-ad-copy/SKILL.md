---
name: reddit-native-voice-ad-copy
description: Use this skill when the user wants Reddit ad copy that sounds like a real community member instead of a brand, and wants those ads built in Metadata. It researches the target subreddits' language, complaints and objections on the open web with cited threads, writes several native-sounding headline variants, scores them against a corporate-tone checklist, and creates Reddit image ads only after approval. Trigger phrases include "write Reddit ads", "Reddit ad copy", "make our ads sound native on Reddit", "subreddit language for ads", "Reddit headlines", "our Reddit ads sound too corporate", "rewrite ads for r/sysadmin".
compatibility: Requires the Metadata MCP server (metadataone) connected in Claude, plus web search for thread research. Creating ads is a write; Reddit does not need to be connected until launch.
---

# Reddit native voice ad copy

Writes Reddit ads in the voice of the community they run in, grounded in what people in those subreddits actually say, and builds them as Reddit image ads in Metadata. The output is a research brief with cited threads, scored copy variants, and ad IDs ready for a campaign.

Redditors spot marketing fast and say so in the comments. Ads that read like a LinkedIn post (buzzwords, "unlock", "empower", exclamation marks) get downvoted and mocked. Ads that name a specific pain in the community's own words, admit a trade-off and make a plain offer do better. The trap: writing first and researching later.

## Inputs

- **Required:** the target communities (subreddit names, or a Reddit target group name) and the product or offer.
- **Recommended:**
  - the landing page URL (max 100 characters for Reddit)
  - image URLs or existing library images (default: ask; generating is optional)
- **Optional:** number of variants (default 5), banned words, tone notes, "copy only" (no ads built).

## Step 0: Preflight

1. `get_current_date`: date the research.
2. `get_account_details`: name the account.
3. `get_integrations_status`: note REDDIT status; ads build without a connection, but launch needs one.
4. `get_credit_balance`: each ad costs about 5 credits, each upload about 5.
5. If the user gave a target group: `list_target_groups`, then `retrieve_target_group_by_id` to read the COMMUNITIES list. Otherwise `search_reddit_criteria` with `criteria_type: "communities"` to confirm the subreddit names are real.

## Step 1: Research the communities

Use web search on reddit.com for each community (for example `site:reddit.com/r/devops alerting fatigue`). Read 8 to 15 threads across the communities. Collect:
- **Pain phrases:** exact words people use for the problem ("pager hell", "yet another dashboard").
- **Objections:** what they say about vendors in this space ("it's just a wrapper", "pricing page says contact sales").
- **Status words:** jargon and tools that signal insider knowledge.
- **Taboos:** what gets called out (fake urgency, gated PDFs, stock photos).

Cite each finding with the thread title and URL. Quote short phrases only. If a community has few threads on the topic, say "thin evidence" rather than generalize.

## Step 2: Write the variants

Reddit image ads in Metadata have one text field: `redditHeadline`, up to 300 characters. It is the post title, so it carries the whole message. Write each variant to one angle:
1. **Pain in their words:** open with a quoted-style pain phrase.
2. **Honest trade-off:** say what the product does not do.
3. **Question post:** ask the community something real.
4. **Proof:** one specific number or result, no superlatives.
5. **Direct offer:** what they get on the landing page, with no gate if there is none.

Pick a `redditCTA` per variant from: Apply Now, Contact Us, Download, Get a Quote, Learn More, Play Now, Sign Up, View More, Watch Now, Book Now, Listen Now, Read More, Subscribe.

## Decision rules

Step 3 is scoring each variant. Score 1 point for each: uses a phrase found in research; names a specific role, tool or task; no banned corporate words (unlock, empower, revolutionize, seamless, game-changer, leverage, synergy); no exclamation marks or all caps; plain first or second person; the offer is clear in under 15 words; under 200 characters (room to read in feed).

| Score (of 7) | Verdict | Action |
|---|---|---|
| 6 to 7 | **SHIP** | Build as an ad |
| 4 to 5 | **REWRITE** | Fix the missing points once, rescore |
| 0 to 3 | **CUT** | Drop it |
| Any claim not supported by the user's material | **CUT** | Never invent proof |

Comments are public and visible under the ad. If a variant invites argument (pricing, competitor jabs), flag that someone must watch comments, or suggest turning comments off with `update_reddit_channel_settings` on the Draft campaign later.

## Confirmation gate

Show the SHIP variants with: ad name (under 50 characters, allowed punctuation only), headline, CTA, landing URL, image (library ID or URL to upload), and credits. Ask the user to approve all, some, or none, and allow edits. Then:
1. If images are URLs: `upload_image_creative` with `names` set to readable names. Keep each returned `id`.
2. `create_update_image_ad` with `ads_data` items: `adName`, `channels: ["Reddit"]`, `creativeID`, `redditHeadline`, `redditCTA`, `redditDisplayURL`. Leave `completionStatus` at DRAFT unless the user says the ad is final.
3. Approval covers only the previewed ads. A later edit (an `id` update) needs a new preview.

## Verify and receipt

- `search_ads_by_names` with the new names: confirm `channelType` REDDIT and `adType` IMAGE.
- `get_ad_details` with the IDs: read back the headline and CTA.
- Receipt: ad ID, name, headline, CTA, status. Undo: edit by calling `create_update_image_ad` with the `id`, or remove from a campaign with `remove_ad_from_campaign`.

## Output

```
Account: <name> | Communities: <list> | Research date: <date>
Summary: <N> threads read, <K> variants scored, <S> SHIP.

Research brief
| Finding | Type (pain, objection, jargon, taboo) | Source thread |

Variants
| # | Angle | Headline | CTA | Score | Verdict |
```

Then the gate and the receipt. Suggest `reddit-campaign-builder` to put the ads into a Draft.

## Rules

- Research before writing, and cite every finding with a thread link.
- Never copy a Redditor's post as ad text or use a username. Short phrases only.
- Never invent statistics, customer names or reviews.
- Reddit image ads use `channels: ["Reddit"]` and the Reddit CTA list exactly as written.
- Headline max 300 characters; display URL max 100.
- If "copy only", skip the gate and create nothing.
