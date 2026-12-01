<p align="center"><img src="assets/metadata-logo.png" alt="Metadata logo" width="96" height="96"></p>

<h1 align="center">Metadata Skills</h1>

<p align="center"><b>75 Claude skills that run your paid ads through Metadata.</b><br>Type a short command. The skill checks your account, reads the data, decides with clear rules, and changes nothing until you approve it.</p>

<p align="center"><a href="https://github.com/thoughtpilot99/metadata-skills/releases/latest">Download</a> · <a href="#quick-start">Quick start</a> · <a href="#all-75-skills">All 75 skills</a> · <a href="https://metadata.io">metadata.io</a></p>

---

## What is Metadata?

[Metadata](https://metadata.io) is a B2B advertising platform. Its product, **MetadataONE**, builds and runs paid campaigns across LinkedIn, Facebook, Instagram, Google Ads, Microsoft Ads and Reddit from one place, connected to your CRM and marketing automation. It tests audiences, ads and offers as separate experiments, moves budget toward what works, and reports results down to pipeline.

Metadata also offers an **MCP server**: a connection that lets AI assistants such as Claude use the platform directly. Through it, Claude can build audiences, create campaigns, generate on-brand ad images and read reports in your Metadata account.

**These skills are the playbooks on top of that connection.** Each one is a proven paid-media workflow (an audit, a waste check, a campaign build, a budget shift) written so Claude runs it the same careful way every time.

## Why use these skills

- **Plain commands.** "Find wasted spend" or "audit my LinkedIn ads" is enough. Each skill has sensible defaults and only asks for what it truly needs.
- **Real decisions, not just data.** Every skill applies written rules with numbers and gives a clear verdict per item, such as KILL, FIX, PROTECT, SCALE or PASS / WARN / FAIL. Results based on too little data are flagged, not acted on.
- **Safe by design.** Nothing changes without a preview and your approval. New campaigns are always drafts, and launching needs you to type `YES, LAUNCH REAL CAMPAIGN`.
- **Honest about limits.** Where the Metadata MCP can't do something, the skill says so and gives the manual step instead of pretending.
- **Broad coverage.** 75 skills across 6 ad platforms plus cross-channel strategy and ABM, using 175 of the 179 tools in Metadata's official MCP catalog.

## Quick start

### 1. Have a Metadata account

The skills work only with a Metadata account connected. New to Metadata? [Book a demo at metadata.io](https://metadata.io).

### 2. Connect Metadata to Claude

**Claude.ai or Claude Desktop**

1. Open **Settings → Connectors**.
2. Find **MetadataONE** and connect it, then sign in to your Metadata account.

**Claude Code**

```bash
claude mcp add --transport http metadataone https://mcp-server.metadata.io/mcp
```

**Using an API key** (Claude Code, Cursor, other MCP clients)

1. Sign in at [platform.metadata.io](https://platform.metadata.io).
2. Open **Settings → API Keys → Create Key**. Name it after the assistant that will use it. The key is shown once, so copy it then.
3. Give the key only the scopes it needs:

| Scope | What it allows | Spends money? |
|---|---|---|
| `read:all` | Read reports, campaigns, audiences, settings | No |
| `write:audiences` | Create and edit audiences and target groups | No |
| `write:creatives` | Create creatives and ads | No |
| `write:campaigns` | Create and edit draft campaigns (not launch) | No |
| `launch:campaigns` | Launch, pause and restart campaigns | **Yes** |
| `write:integrations` | Connect or disconnect ad channels and CRMs | No, but marked destructive |
| `admin:*` | Switch between accounts, billing, users | No, but marked destructive |

4. Metadata's MCP reference says to send the key as the raw `Authorization` header value, **without** the word `Bearer`.

Tip: start with `read:all` only. Every reporting and audit skill works with it.

### 3. Install the skills

Download from the [latest release](https://github.com/thoughtpilot99/metadata-skills/releases/latest):

- **Claude.ai or Claude Desktop:** download the zip for each skill you want. Open **Settings → Capabilities → Skills**, choose **Upload skill**, and pick the zip. Repeat for each skill.
- **Claude Code:** download `metadata-skills-all.zip`, unzip it, and copy the skill folders into `~/.claude/skills/`:

```bash
unzip metadata-skills-all.zip
for d in metadata-skills/*/; do [ -f "$d/SKILL.md" ] && cp -r "$d" ~/.claude/skills/; done
```

Or clone this repository and copy the folders the same way.

### 4. Check the connection

Start a new chat and type:

```
Check my Metadata account health
```

You should get your account name, connected channels, credits and a short fix list. If Claude says it can't reach Metadata, reconnect the connector (or restart Claude Code after adding the server).

## Try these commands

| You type | What happens |
|---|---|
| "Find wasted spend" | Ranks experiments that spend without results and pauses them only if you approve |
| "Why did our CPL jump this month?" | Breaks the change down by channel, campaign, audience and ad to find the cause |
| "Give me the weekly ads digest" | Last week vs the week before, across all channels, with 3 recommended actions |
| "Audit my LinkedIn ads" | Runs 35 checks and gives PASS / WARN / FAIL with evidence |
| "Mine our Google search terms" | Finds the words that waste money and proposes negative keywords |
| "Build a LinkedIn ABM campaign from this account list" | Builds the audience, lead form and ads as a draft campaign |
| "Find Reddit communities for our product" | Finds relevant subreddits, builds a target group and checks reach |
| "Compare our Google and Microsoft campaigns" | Lists everything that drifted between the two |

## How every skill works

1. **Preflight.** Confirms which account it is working on, today's date, connected channels and credits.
2. **Diagnose.** Reads real data from Metadata, looking up exact IDs before acting on anything.
3. **Decide.** Applies written decision rules and gives a named verdict for each item.
4. **Approve.** Shows exactly what will change (items, budgets, channels, credits) and waits for your yes. One approval covers only that change.
5. **Verify.** Re-reads what changed and gives a receipt: before, after, and how to undo it.

## Safety

- Nothing is changed, paused or deleted without your approval in the chat.
- New campaigns are always created as **drafts**.
- A launch needs you to type exactly `YES, LAUNCH REAL CAMPAIGN`, after a readiness check.
- Numbers are never invented. Missing data is reported as missing.
- Read-only skills (reports and audits) never change anything.

## Good to know: what the Metadata MCP can't do yet

The skills tell you when they hit one of these and give the manual step:

- **X (Twitter):** X can be connected and reported on, but X campaigns and ads can't be created through the MCP.
- **Meta:** carousel ads (the carousel tool is Reddit only) and lookalike audiences are set up in Meta Ads Manager.
- **Microsoft Ads:** connect it inside the Metadata app; LinkedIn profile targeting is set in the Microsoft Advertising UI.
- **Search ads:** headline pinning is done in the Google or Microsoft UI.
- **Frequency:** not reported, so skills that need it show a labelled estimate.
- **Funnel report:** needs a funnel ID from the Metadata app.

## All 75 skills

### Cross-platform: strategy, operations and ABM (20)

| Skill | What it does | Safety |
|---|---|---|
| [`core-abm-tiered-launch`](core-abm-tiered-launch/SKILL.md) | Has a tiered target account list (Best, Good, Maybe, for example a target-accounts.csv) and wants it turned into ABM audiences and draft campaigns in Metadata. | Changes things (gated) |
| [`core-account-health-check`](core-account-health-check/SKILL.md) | Know whether a Metadata account is set up correctly and ready to run paid campaigns. | Changes things (gated) |
| [`core-account-journey-insights`](core-account-journey-insights/SKILL.md) | Know where each target account stands in its buying journey in Metadata, and what to do next with each one. | Read-only |
| [`core-agency-multi-account-sweep`](core-agency-multi-account-sweep/SKILL.md) | An agency or multi-account operator wants one view across every Metadata client account they manage, to see which client needs attention first. | Creates drafts (gated) |
| [`core-benchmark-gap-analysis`](core-benchmark-gap-analysis/SKILL.md) | Know how their paid ads results compare with similar B2B companies, and where the biggest gaps are. | Read-only |
| [`core-board-pipeline-report`](core-board-pipeline-report/SKILL.md) | Needs a quarterly board or leadership view of how paid media turned into pipeline. | Read-only |
| [`core-brand-kit-and-creative-system`](core-brand-kit-and-creative-system/SKILL.md) | Wants their brand set up properly in Metadata so every AI creative looks like them. | Changes things (gated) |
| [`core-budget-pacing-monitor`](core-budget-pacing-monitor/SKILL.md) | Know if paid media spend is on track for the month. | Changes things (gated) |
| [`core-budget-reallocation-by-pipeline`](core-budget-reallocation-by-pipeline/SKILL.md) | Move paid media budget toward what creates pipeline, not just cheap leads. | Changes things (gated) |
| [`core-campaign-hygiene-cleanup`](core-campaign-hygiene-cleanup/SKILL.md) | Clean up a cluttered Metadata account. | Changes things (gated) |
| [`core-cpl-spike-root-cause`](core-cpl-spike-root-cause/SKILL.md) | Cost per lead jumped and the user wants to know exactly why. | Read-only |
| [`core-crm-audience-sync`](core-crm-audience-sync/SKILL.md) | Wants their CRM or marketing automation segments turned into ad audiences in Metadata, such as Salesforce contact criteria or HubSpot and Marketo lists. | Changes things (gated) |
| [`core-customer-competitor-exclusions`](core-customer-competitor-exclusions/SKILL.md) | Stop paying to show prospecting ads to existing customers and competitors in Metadata. | Changes things (gated) |
| [`core-experiment-scale-or-kill`](core-experiment-scale-or-kill/SKILL.md) | Wants a verdict on running Metadata experiments: which to scale, which to keep testing and which to stop. | Changes things (gated) |
| [`core-high-intent-sales-alerts`](core-high-intent-sales-alerts/SKILL.md) | Wants a ranked list of accounts that are heating up, for sales to act on now. | Read-only |
| [`core-intent-surge-to-campaign`](core-intent-surge-to-campaign/SKILL.md) | Reach companies that are actively researching their category right now, using Bombora topic surge or G2 buyer intent in Metadata. | Changes things (gated) |
| [`core-launch-readiness-gate`](core-launch-readiness-gate/SKILL.md) | Launch a draft Metadata campaign safely. | Changes things (gated) |
| [`core-utm-and-tracking-audit`](core-utm-and-tracking-audit/SKILL.md) | Check that every Metadata campaign tags its traffic correctly. | Changes things (gated) |
| [`core-wasted-spend-killer`](core-wasted-spend-killer/SKILL.md) | Find and stop paid ads money that produces nothing, across LinkedIn, Meta, Google, Microsoft and Reddit in Metadata. | Changes things (gated) |
| [`core-weekly-exec-digest`](core-weekly-exec-digest/SKILL.md) | Wants a short weekly summary of paid media for executives or the team. | Read-only |

### LinkedIn (13)

| Skill | What it does | Safety |
|---|---|---|
| [`linkedin-abm-campaign-builder`](linkedin-abm-campaign-builder/SKILL.md) | Build a LinkedIn account-based (ABM) campaign in Metadata from a list of target companies. | Changes things (gated) |
| [`linkedin-audit-35-checks`](linkedin-audit-35-checks/SKILL.md) | Wants a full health audit of their LinkedIn advertising in Metadata. | Read-only |
| [`linkedin-channel-settings-tuner`](linkedin-channel-settings-tuner/SKILL.md) | Review or change the LinkedIn channel settings of a Draft campaign in Metadata: native objective, bidding optimization goal (including Reach), auto or manual bid, and... | Changes things (gated) |
| [`linkedin-competitor-ad-teardown`](linkedin-competitor-ad-teardown/SKILL.md) | Study competitors' LinkedIn ads and answer them. | Changes things (gated) |
| [`linkedin-conversation-ads-builder`](linkedin-conversation-ads-builder/SKILL.md) | Build or fix LinkedIn Conversation Ads (branching sponsored messages) or Message Ads in Metadata. | Changes things (gated) |
| [`linkedin-conversion-tracking-check`](linkedin-conversion-tracking-check/SKILL.md) | Know whether LinkedIn conversion tracking is set up and working in Metadata. | Read-only |
| [`linkedin-demographic-waste-cutter`](linkedin-demographic-waste-cutter/SKILL.md) | Find LinkedIn spend going to the wrong people or places, such as countries, seniorities or job functions that cost money and never become qualified leads. | Changes things (gated) |
| [`linkedin-engagement-retargeting-ladder`](linkedin-engagement-retargeting-ladder/SKILL.md) | Retarget people who already engaged with them on LinkedIn, such as video viewers, lead form openers, document ad clickers, company page visitors or website visitors. | Changes things (gated) |
| [`linkedin-frequency-and-saturation`](linkedin-frequency-and-saturation/SKILL.md) | Know whether LinkedIn audiences are under-reached, healthy, or over-served. | Changes things (gated) |
| [`linkedin-g2-intent-campaign`](linkedin-g2-intent-campaign/SKILL.md) | Target companies researching their category on G2 with LinkedIn ads in Metadata. | Changes things (gated) |
| [`linkedin-lead-gen-form-optimizer`](linkedin-lead-gen-form-optimizer/SKILL.md) | Improve LinkedIn lead gen forms in Metadata. | Changes things (gated) |
| [`linkedin-thought-leader-and-document-ads`](linkedin-thought-leader-and-document-ads/SKILL.md) | Promote gated content (a PDF report, ebook, guide or playbook) as a LinkedIn Document Ad in Metadata, or asks for Thought Leader Ads. | Changes things (gated) |
| [`linkedin-video-and-ctv-ads`](linkedin-video-and-ctv-ads/SKILL.md) | Run video on LinkedIn through Metadata, either in-feed video ads or LinkedIn CTV (Connected TV) ads on streaming TV. | Changes things (gated) |

### Meta (Facebook and Instagram) (12)

| Skill | What it does | Safety |
|---|---|---|
| [`meta-account-audit`](meta-account-audit/SKILL.md) | Wants a read-only health check of their Facebook and Instagram advertising in Metadata. | Read-only |
| [`meta-ai-creative-studio`](meta-ai-creative-studio/SKILL.md) | Wants on-brand, editable AI creatives for Facebook and Instagram, sized for feed and stories, and wants to review previews before anything is saved. | Changes things (gated) |
| [`meta-b2b-audience-builder`](meta-b2b-audience-builder/SKILL.md) | Wants a B2B prospecting audience for Facebook and Instagram built in Metadata. | Changes things (gated) |
| [`meta-b2b-campaign-builder`](meta-b2b-campaign-builder/SKILL.md) | Wants a complete B2B lead gen campaign on Facebook and Instagram built in Metadata as a Draft. | Changes things (gated) |
| [`meta-carousel-story-ads`](meta-carousel-story-ads/SKILL.md) | Wants narrative multi-card ads for Facebook and Instagram, such as a problem to proof story told across cards or a story sequence. | Changes things (gated) |
| [`meta-contact-list-lookalike-prep`](meta-contact-list-lookalike-prep/SKILL.md) | Has a list of contacts (customers, leads, event attendees) to use on Facebook and Instagram, for targeting, exclusion or as a lookalike seed. | Changes things (gated) |
| [`meta-creative-concept-matrix`](meta-creative-concept-matrix/SKILL.md) | Wants a structured creative test for Facebook and Instagram, not one-off ads. | Changes things (gated) |
| [`meta-creative-fatigue-rotator`](meta-creative-fatigue-rotator/SKILL.md) | Find tired Facebook or Instagram ads and replace them with fresh variants. | Changes things (gated) |
| [`meta-lead-form-quality-filter`](meta-lead-form-quality-filter/SKILL.md) | Facebook or Instagram lead forms bring cheap but poor leads and the user wants better ones. | Changes things (gated) |
| [`meta-placements-optimizer`](meta-placements-optimizer/SKILL.md) | Decide where their Facebook and Instagram ads should serve: feed, Stories, Reels, Explore, search or Threads. | Changes things (gated) |
| [`meta-retargeting-funnel`](meta-retargeting-funnel/SKILL.md) | Wants a layered Facebook and Instagram retargeting setup: hot, warm and cool audiences by recency and intent, each with the right offer and with exclusions so layers d... | Changes things (gated) |
| [`meta-video-ads-builder`](meta-video-ads-builder/SKILL.md) | Wants Facebook or Instagram video ads built in Metadata from video files they have. | Changes things (gated) |

### Google Ads (12)

| Skill | What it does | Safety |
|---|---|---|
| [`google-ads-account-audit`](google-ads-account-audit/SKILL.md) | Wants a health check of the Google Ads search setup in Metadata. | Read-only |
| [`google-brand-defense`](google-brand-defense/SKILL.md) | Protect their brand searches on Google Ads in Metadata. | Changes things (gated) |
| [`google-competitor-conquest`](google-competitor-conquest/SKILL.md) | Bid on competitor names in Google Ads through Metadata. | Changes things (gated) |
| [`google-extensions-maximizer`](google-extensions-maximizer/SKILL.md) | Wants more and better Google Ads extensions (assets) on their search campaigns in Metadata. | Changes things (gated) |
| [`google-geo-and-url-suffix-setup`](google-geo-and-url-suffix-setup/SKILL.md) | Check or set where their Google Ads search campaigns serve and how their clicks are tagged in Metadata. | Changes things (gated) |
| [`google-keyword-experiment-optimizer`](google-keyword-experiment-optimizer/SKILL.md) | Tune the individual keywords running inside Google Ads search experiments in Metadata. | Changes things (gated) |
| [`google-lead-form-extension`](google-lead-form-extension/SKILL.md) | Wants a Google Ads lead form extension, so searchers can submit their details from the search results page without visiting the site. | Changes things (gated) |
| [`google-negative-keyword-library`](google-negative-keyword-library/SKILL.md) | Build, tidy or share Google Ads negative keyword lists in Metadata. | Changes things (gated) |
| [`google-rsa-copy-lab`](google-rsa-copy-lab/SKILL.md) | Wants Google responsive search ad copy written, fixed or expanded in Metadata. | Changes things (gated) |
| [`google-search-budget-shift`](google-search-budget-shift/SKILL.md) | Move Google Ads search budget toward the experiments that create pipeline in Metadata. | Changes things (gated) |
| [`google-search-campaign-builder`](google-search-campaign-builder/SKILL.md) | Wants a new Google Ads search campaign built in Metadata from a product, page or list of themes. | Changes things (gated) |
| [`google-search-term-ngram-miner`](google-search-term-ngram-miner/SKILL.md) | Find the words in Google Ads search queries that waste money. | Changes things (gated) |

### Microsoft Ads (8)

| Skill | What it does | Safety |
|---|---|---|
| [`microsoft-ads-account-audit`](microsoft-ads-account-audit/SKILL.md) | Wants a health check of their Microsoft Ads (Bing) search activity in Metadata. | Creates drafts (gated) |
| [`microsoft-extensions-maximizer`](microsoft-extensions-maximizer/SKILL.md) | Wants more and better ad extensions on their Microsoft Ads (Bing) search campaigns in Metadata. | Changes things (gated) |
| [`microsoft-geo-and-url-suffix-setup`](microsoft-geo-and-url-suffix-setup/SKILL.md) | Set or fix where a Microsoft Ads (Bing) search campaign serves and how its clicks are tracked in Metadata. | Changes things (gated) |
| [`microsoft-google-parity-check`](microsoft-google-parity-check/SKILL.md) | Runs the same search campaign on Google Ads and Microsoft Ads (Bing) in Metadata and wants to know where the two have drifted apart. | Changes things (gated) |
| [`microsoft-linkedin-profile-targeting-plan`](microsoft-linkedin-profile-targeting-plan/SKILL.md) | Use Microsoft Ads (Bing) LinkedIn profile targeting (company, industry, job function) to focus B2B search spend in Metadata. | Changes things (gated) |
| [`microsoft-search-campaign-builder`](microsoft-search-campaign-builder/SKILL.md) | Build a new Microsoft Ads (Bing) search campaign in Metadata from scratch. | Changes things (gated) |
| [`microsoft-search-term-miner`](microsoft-search-term-miner/SKILL.md) | Clean up the search queries their Microsoft Ads (Bing) campaigns pay for in Metadata. | Changes things (gated) |
| [`microsoft-text-ads-lab`](microsoft-text-ads-lab/SKILL.md) | Wants new or better Microsoft Ads (Bing) text ad copy in Metadata. | Changes things (gated) |

### Reddit (7)

| Skill | What it does | Safety |
|---|---|---|
| [`reddit-account-audit`](reddit-account-audit/SKILL.md) | Wants a health check of their Reddit advertising in Metadata. | Read-only |
| [`reddit-campaign-builder`](reddit-campaign-builder/SKILL.md) | Build a Reddit campaign in Metadata from a target group, a landing page offer, image or carousel ads and a daily budget. | Changes things (gated) |
| [`reddit-carousel-ads`](reddit-carousel-ads/SKILL.md) | Create or update a Reddit carousel ad in Metadata, a single swipeable ad of 2 to 6 image cards with a shared headline. | Changes things (gated) |
| [`reddit-channel-settings-tuner`](reddit-channel-settings-tuner/SKILL.md) | Review or change the Reddit settings of a Draft campaign in Metadata: objective, allow comments, feed and conversation placements, conversion pixel, or manual bid. | Changes things (gated) |
| [`reddit-community-targeting-finder`](reddit-community-targeting-finder/SKILL.md) | Find the right subreddits and Reddit interests for a B2B offer and save them as a sized Reddit target group in Metadata. | Changes things (gated) |
| [`reddit-native-voice-ad-copy`](reddit-native-voice-ad-copy/SKILL.md) | Wants Reddit ad copy that sounds like a real community member instead of a brand, and wants those ads built in Metadata. | Changes things (gated) |
| [`reddit-retargeting-layers`](reddit-retargeting-layers/SKILL.md) | Retarget warm people on Reddit in layers by recency, such as visitors from the last 7, 30 and 90 days, through Metadata. | Changes things (gated) |

### X (Twitter) (3)

| Skill | What it does | Safety |
|---|---|---|
| [`x-campaign-cleanup`](x-campaign-cleanup/SKILL.md) | Remove X (Twitter) ads or X audiences from multi-channel campaigns in Metadata, for example after stopping X, disconnecting it, or finding stale X items in old campaigns. | Changes things (gated) |
| [`x-connection-and-health`](x-connection-and-health/SKILL.md) | Connect, reconnect, check or disconnect their X (Twitter) ads account in Metadata, or asks what Metadata can actually do with X. | Changes things (gated) |
| [`x-performance-and-leads-report`](x-performance-and-leads-report/SKILL.md) | Know what X (Twitter) ads are producing as seen from Metadata: leads, lead quality, pipeline and X audiences. | Read-only |

## FAQ

**Do I need to code?** No. Each skill is one instruction file (`SKILL.md`). There is nothing to run or install besides the skill itself.

**Will it spend money on its own?** No. Every change needs your approval, and launches need the exact confirmation phrase.

**Does it cost Metadata credits?** Yes, like any Metadata MCP use. Reads cost the least; creating campaigns and generating images cost more. Skills show the estimated credits before any write.

**Which skill runs?** Claude picks the skill that matches what you typed. You can also name it, for example "use core-wasted-spend-killer".

## Repository layout

```
metadata-skills/
  README.md
  assets/metadata-logo.png
  <skill-name>/SKILL.md      one folder per skill
```

---

<p align="center">Built for <a href="https://metadata.io">Metadata</a> by Thought Pilot. Metadata and MetadataONE are trademarks of Metadata.io.</p>
