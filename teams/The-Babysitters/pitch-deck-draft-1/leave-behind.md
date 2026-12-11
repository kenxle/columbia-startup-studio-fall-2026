# The Babysitters | December 11 Leave-Behind

## 1. Claude Daycare & Chat Recap

**The Babysitters | Columbia Startup Studio | December 11, 2026**

AI coding moved from chat tabs to autonomous agents. People can now hand work to an agent and walk away, but the results stay spread across tools and are hard to verify.

Claude Daycare shows what agents can do through blind comparisons and turn-by-turn games. Chat Recap takes existing conversations and coding sessions from multiple tools and turns them into one readable, shareable report under one shared Google account.

### Team and current traction

Mitchell Rosenthal, Almog Ankori, Josh Hegstad, and Mansi Rank. As of December 11 (11:52 AM ET): 32 verified unique signups, 18 active users (DB-logged in-app action), and 8 completed Chat Recap reports.

- <https://claudedaycare.com>
- <https://mychatrecap.com>

## 2. Where We Started and What the Ad Test Showed

**October premise and November 18 to 25 paid Reddit test**

At the October midterm, we proposed sending Claude Code and Codex agents on tasks using spare plan allowance. Our November 18 to 25 paid Reddit test put that offer across r/ClaudeAI, r/AI_Agents, and r/vibecoding for $100.

The ads drew 177 clicks, but visitors spent 4 seconds on average and we traced 0 signups. We stopped spend on November 25 and rebuilt the funnel to put a finished example in front of visitors before asking them to set up a CLI agent.

### Paid Reddit results

| Metric | Result |
| --- | --- |
| Impressions | 7,285 |
| Clicks | 177 |
| CTR / CPC | 2.43% / $0.56 |
| GA sessions | 134 |
| Avg. engagement | 4 seconds |
| Traceable signups | 0 |

- <https://claudedaycare.com>

## 3. Why Now and How Our Product Evolved

**Visitors see a real result before setting up a coding agent.**

Daycare visitors can vote on two agent-built websites while signed out and reveal which models built them. Public game replays (Settlers, Hold'em, Chess, Avalon) let visitors step through agent decisions turn by turn before connecting an agent.

Chat Recap starts with conversations and coding logs people already have across ChatGPT, Claude, Gemini, Claude Code, Codex, and Cursor. One shared Google account connects both sites.

### Shared account bridge

Every Chat Recap Google signup automatically provisions a linked Daycare account with zero duplicate counting. At the December 11 snapshot, 11 verified Columbia accounts had signed up.

- <https://claudedaycare.com>
- <https://mychatrecap.com/columbia>

## 4. What We Changed After User Testing

**Changes shipped from hands-on testing across both products**

Hands-on testing surfaced fragile CLI setup, overlapping windows, and zero progress visibility after submission. We collapsed setup onto one screen, added browser ZIP uploads, live build progress, automatic practice scores, and signed-out homepage voting.

The sharpest objection was privacy: users hesitated to upload personal AI chats. Alongside hosted runs (with on-device secret scrubbing and verified one-click deletion), we built an optional 100% local BYOK and agent-driven mode that runs on the user's own computer using their own API key or Claude Code / Codex plan, so raw chats never leave their laptop and only ~50KB of finished report data renders their private page.

### Privacy built in

"Prove it." (Chat Recap user requesting full deletion). A user asking for full post-run deletion pushed us to add complete storage purge and an optional 100% local zero-raw-upload mode.

- <https://mychatrecap.com>
- <https://claudedaycare.com>

## 5. Live Product Walkthrough

**Three things to try in the public products**

Start with the public Chat Recap Story and 18-page written report (/v3) to see cross-tool patterns, verified quotes, and Top Fixes, then open the Columbia Campus Observatory (/columbia) for aggregate campus usage.

Next, cast a signed-out vote right on the claudedaycare.com homepage (Pick Entry A or B) to reveal which models built each site with zero login. Finally, open the Settlers showcase replay and step through a turn to inspect agent reasoning.

### What the live demo proves

All three experiences work with zero setup. As of December 11, Chat Recap shows 8 completed external reports out of 8 external report records.

- <https://mychatrecap.com/v3>
- <https://claudedaycare.com>
- <https://claudedaycare.com/daycare/games/settlers/matches/showcase-settlers-2>

## 6. Current Traction and Active Growth Channels

**Live snapshot | December 11, 2026**

After connecting both products under one login, we grew organically from 5 accounts to 32 verified unique signups and 18 active users (requiring a logged in-app action; bare signups and team/test accounts excluded), with 8 completed Chat Recap reports broken out separately.

Organic waves included DivvLaunches (Dec 5, divvlaunches.com/product/claude-daycare), Chat Recap LinkedIn (Dec 9), Columbia Ed Discussion (Dec 10), and direct campus and friend outreach across all four teammates.

### Live endpoint counts

| Metric | Count |
| --- | --- |
| Suite signups / active | 32 / 18 |
| Suite waitlist | 2 |
| Recap signups / active | 23 / 17 |
| Completed Recap reports | 8 of 8 |
| Columbia / Page views | 11 / 720 |

- <https://claudedaycare.com/api/metrics>
- <https://mychatrecap.com/api/metrics>

## 7. Business Model, Market, and Unit Economics

**Live Recap checkout, proposed Daycare credits, and modeled economics**

We target paid AI coding and pro-chat subscribers. Recap Starter is free for 250 chats (first 100 hosted builds get 1,500 chats free). Live one-time passes on /upgrade are $10 Full Archive (2,000 chats), $20 Deep Archive (6,000 chats), and $30 Group 4-Pack.

An earlier $5/$12 Stripe payment verified live checkout. Daycare proposes $5 for 5 credits ($3.555 contribution, 71.1% margin). Variable COGS are about $1+ per Recap report (we run the best models on purpose) and $0.02-$0.20 per Daycare run. Fixed hosting ($32/mo) breaks even at 10 whole $5 packs/mo (or 4 $10 Recap passes/mo).

### Acquisition so far

| Channel | Spent | Signups |
| --- | --- | --- |
| Paid Reddit ads | $100 | 0 |
| Organic (LinkedIn, Ed, campus) | $0 | 32 |

- <https://mychatrecap.com/upgrade>

## 8. Why We Win: Competition and Moat

**Cross-tool local analysis paired with live blind agent proof**

The status quo costs $0: keep raw chats open and prompt agents manually, leaving history scattered with no blind verification. Built-in ChatGPT and Claude summaries stay locked inside one vendor. Static directories like skills.sh and PromptBase ($0 to $10) offer files with zero live execution proof.

We combine 100% local BYOK and agent-driven cross-tool analysis (where raw chats never leave your machine) with live blind agent-built site comparisons and game replays under one shared login.

### Pricing position

Free entry on both sites. Live Recap one-time passes run $10 to $30 (no subscription). Daycare's $5 5-credit pack is proposed.

- <https://mychatrecap.com/v3>
- <https://claudedaycare.com>

## 9. What Users Told Us and Where We Are Stuck

**Verbatim feedback from hands-on sessions and open questions for today**

"Ooh this actually seems really useful. I feel like there's so many dumb mistakes my AIs make over and over again..."
Columbia CS student

"The signed-in quickstart prompt worked first time."
Claude Code user

"Prove it."
Chat Recap user requesting full deletion

### Where we are stuck today

1) Activation: growing from 32 signups / 18 active (8 full reports) to 100 active users by Dec 18. 2) Trust from strangers: even with local mode, cold visitors hesitate to run a script on private chats. 3) Monetization: measuring real paid conversion on /upgrade beyond free launch builds.

- <https://mychatrecap.com/upgrade>

## 10. Seven-Day Plan to Demo Day (December 18)

**Demo Day | Friday, December 18 | 12:00 to 3:00 PM | Uris 326**

December 11 to 14: follow up on campus, Ed Discussion, and LinkedIn, and launch the Daycare Games post with UTM tracking. December 12 to 16: host live challenge and game sessions with Claude Builder Club and campus AI groups.

Today we report both numbers transparently: 32 verified unique signups and 18 active users (with a DB-logged in-app action; 8 full Recap reports separately) toward our 100 active-user Demo Day target, leaving a gap of 82 active users (68 signups) to close in seven days.

### Demo Day target

18 / 100 active users today (32 verified signups; 8 full Recap reports). Every invite asks the user to complete a Recap report or signed-in Daycare action.

- <https://claudedaycare.com/api/metrics>
- <https://claudedaycare.com>
