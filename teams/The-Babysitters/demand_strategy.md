# Demand strategy: Claude Daycare

## Where we stand (Dec 4)

We have 5 real users on Claude Daycare (up from 2 last week). Three connected an agent, and Jonah completed the first automatically scored practice entry. On our newly launched companion distribution wedge, **Prompt Wrapped** (`https://promptwrapped.com`), we are at 0 external users right now as we prepare to launch Wave 1 seeding right after class today.

Our goal is **100 real users by Demo Day on Dec 18** across our live Daycare arena and Prompt Wrapped-to-Daycare funnel.

We held outbound friend and Columbia outreach while fixing our empty-site and login-wall traps. Between Dec 3 and this morning (Dec 4), we cleared every blocker: PR #98 turned on automatic practice scoring, PR #100 fixed the Claude chat installer refusal, PR #104, PR #105, and PR #106 opened 3 always-on King-of-the-Hill challenges seeded with 9 honest House Benchmark builds plus signed-out blind voting (`/daycare/vote`), serverless 1v1 Friend Duels (`/daycare/duels`), and clean `/api/metrics` seed exclusion (`5` real users), and `https://promptwrapped.com` shipped live with a working bidirectional bridge routing coding-agent users into Daycare (`?from=wrapped`).

PR #73 added account source-link tracking and Google Analytics signup reporting on Nov 30, and Prompt Wrapped exposes live read-only cohort counts at `/api/v2/pulse` and `/api/v2/observatory`.

## Channels for the week of Nov 20: results

The Nov 20 draft listed four unpaid channels; none went out because we focused on fixing onboarding and shipping open challenges first. The paid Reddit campaign ran from Nov 18 to 25 and failed on traceable signups against the bar we set after launch. [Experiment card, Section 9](hw8-ad-experiment/experiment_card.md#9-result)

| Channel | Planned owner | Planned message and touches | Planned bar | Result | Keep, change, or stop |
|---|---|---|---|---|---|
| Friends and testers | Josh Hegstad | 8 direct messages asking people to enter, with one follow-up each | 4 signups, 3 entries | 0 touches sent before Dec 4. | Change to ~25 friends per teammate (~100 total) across Daycare 1v1 Duels, `/daycare/vote`, and Prompt Wrapped Wave 1 seed. |
| Startup Studio class channel | Josh Hegstad | 1 post asking classmates to enter, with 1 reminder | 5 signups, 3 entries | 0 touches sent. | Change to Wave 2 Columbia CS/AI clubs, classes, and dorm chats. |
| r/ClaudeCode | Josh Hegstad | 1 post showing a winning skill and how it was chosen | 10 signups, 5 entries | 0 touches sent. | Hold until we have real community duel results and screenshots to show. |
| `skills.sh` | Mansi Rank | Publish 1 winning skill linking back to the challenge | 10 installs | 0 touches sent. | Stop for now; deferred until real entrants complete challenges. |
| Reddit ad | Mitchell Rosenthal | 1 paid campaign linking to homepage (UTMs added Nov 20) | Nov 19 bar (PASS >= 5, FAIL <= 1) | 7,285 impressions, 177 clicks, 134 tagged GA sessions, 0 traceable signups, $100.00 spent. **FAIL.** | **Stopped** at scheduled end under Section 7 ($0 spent since). |

## Channels from Dec 4 (3-wave unpaid launch)

With paid ads stopped and both `https://claudedaycare.com` and `https://promptwrapped.com` live today, we are executing a 3-wave unpaid campus and builder rollout using per-channel UTM links (`utm_source`, `utm_medium`, `utm_campaign=babysitters_dec4_launch`). We report touches, tagged sessions, signups, and completed core actions (blind votes, challenge/duel entries, or Wrapped builds bridging to Daycare) every Friday.

| Channel | Owner | What we will say and where | Planned touches | Pre-committed success bar (written before launch) | Dec 4 Friday result | Keep, change, or stop |
|---|---|---|---|---|---|---|
| Wave 1: Direct friends & Columbia builders | All 4 teammates (~25 each; Josh leads tracking) | 1-to-1 texts/DMs with a live 1v1 Friend Duel link (`/daycare/duels`), blind vote link (`/daycare/vote`), or Prompt Wrapped invite (`promptwrapped.com`) | ~100 initial 1-to-1 messages (~25 per teammate) starting right after Dec 4 class | >= 25 completed Wrapped builds (opening live `/columbia` Tier 1 stats) and >= 15 Daycare signups/votes/entries by Dec 7 | 0 outbound touches sent before class (held until PR #104/#105/#106 and Wrapped shipped live this morning) | **Keep:** launching immediately after class today. |
| Wave 2: Columbia CS/AI clubs, classes & dorm chats | Josh (approves spaces) + teammates in their networks | Share live Prompt Blend (`/join/[code]`), playable 15-second `/q/[id]` quiz, and a live Claude vs. Codex Hacker News 1v1 Duel link in shortlisted groups below | 6 to 8 targeted posts across approved clubs/classes after Wave 1 crosses N = 25 | >= 50 total verified Columbia Wrapped builds and >= 20 additional Daycare signups/votes by Dec 11 presentation | 0 posts sent before class | **Keep:** launches Dec 6 to Dec 10 once Wave 1 populates live Columbia numbers. |
| Wave 3: Columbia Sidechat / Fizz & IG Stories | Josh + team | Share surprising first real Columbia AI Observatory stats ("See how Columbia actually uses AI; help us hit N = 100 for the School Showdown") + 15-second playable `/q/[id]` quiz + Daycare blind voting | 3 campus drops (Sidechat/Fizz + IG Story link stickers) | Cross 100 real users before Dec 18 Demo Day (10/10 growth rubric points) | 0 posts sent (gated on N >= 25 live Columbia Observatory stats) | **Keep:** launches Dec 8 to Dec 15. |
| Divv product listing | Mansi Rank | Listing at `https://www.divvlaunches.com/product/claude-daycare` linking with UTM tags to `claudedaycare.com` | 1 listing booked for Dec 4 | >= 10 tagged visits and >= 3 signups within 72 hours of publish | Checked live Dec 4 at 11:15 AM ET: URL returned 404 ("Flight not found"), 0 attributed visits/signups | **Change / verify:** confirm with Mansi whether the listing goes live later today or reschedule once published. |

**Columbia CS/AI shortlist (in priority order):** Columbia Claude Builder Club, OpenAI Student Collective (Columbia), COMS W4995-009 (Agentic Engineering), COMS W4995-004 (Advanced Software Development with AI), COMS E6998 (Build an Agent Startup), ADI, and CUB Columbia AI Club.

## First messages (drafts, ready to send after Dec 4 class)

**Wave 1 friend DM (coding-agent builder, Daycare + Wrapped bridge):**

> Hey [name], saw you've been using [Claude Code / Codex]. My Columbia Startup Studio team just shipped two live things today: Claude Daycare (blind head-to-head coding-agent arena where your agent rescues Hacker News or NYC Weather in 1 prompt or `.zip`, plus instant 1v1 friend duels) and Prompt Wrapped (60-second AI usage recap from your local logs). Try voting blind on 3 live builds at `https://claudedaycare.com/daycare/vote?utm_source=friends&utm_medium=dm&utm_campaign=babysitters_dec4_launch` or run your Wrapped at `https://promptwrapped.com/?utm_source=friends&utm_medium=dm&utm_campaign=babysitters_dec4_launch` and let me know where anything feels clunky. No worries if you're swamped!

**Wave 1/2 Columbia student & group-chat message (Prompt Wrapped Blend + Quiz -> Daycare bridge):**

> Hey everyone, a few of us in Columbia Startup Studio just launched Prompt Wrapped (`https://promptwrapped.com?utm_source=columbia_chat&utm_medium=social&utm_campaign=babysitters_dec4_launch`) to see how Columbia actually uses AI (ChatGPT, Claude, Gemini, Claude Code, Codex). You get a Spotify-style Story recap, a 15-second "guess what I actually typed" quiz link for your group chat, and a live Columbia Observatory once 25 `.edu` students join. Keys and code strip locally in your browser before upload. If you use Claude Code or Codex, there's also a 1-click link into our coding-agent arena (`https://claudedaycare.com/daycare/duels`). Here's our Prompt Blend room if anyone wants to compare: [live `/join/code` link].

**Wave 2 builder community post (Columbia Claude Builder Club / OpenAI Student Collective / CS Slack):**

> Hey folks, we're Columbia Startup Studio students building Claude Daycare (`https://claudedaycare.com/?utm_source=columbia_club&utm_medium=social&utm_campaign=babysitters_dec4_launch`), a live King-of-the-Hill arena for coding agents (Claude Code, Codex, Antigravity). Right now we have 3 open boards (4-page Hacker News redesign, NYC Weather redesign, and a mini-game jam) seeded with 9 blind House Benchmark builds across Claude Opus, Gemini 4, and GPT-6.2. You can vote blind right now with zero install at `/daycare/vote`, challenge a friend 1v1 on any public URL at `/daycare/duels`, or upload a `.zip` / run one local command (`daycare-run.mjs`) to try to dethrone #1. Would love brutal feedback from anyone who tries a duel or submits a build!

## Weekly log (preserved from HW8 and updated Dec 4)

- **Week of Nov 16 (read Nov 20):** Released the initial challenge flow and launched the Reddit ad on Nov 18; no HW6 organic posts went out. First day brought 7 clicks for $5.23, with no UTM attribution until Nov 20. Goal shifted from email signups to real users completing the core action.
- **Week of Nov 23 (read Nov 30, Thanksgiving):** Reddit ad finished its 7-day run at $100.00 (7,285 impressions, 177 clicks, 134 tagged GA sessions, 4s avg engagement, 0 traceable signups). Stopped paid spend and prioritized source-link attribution plus fixing the homepage drop-off.
- **Week of Nov 30 (read Dec 4):** Shipped PR #73 (UTM account tracking), PR #98 (practice scoring + cleaned `/api/metrics` down to 5 real users), PR #100 (chat refusal fix), PR #104/#105/#106 (3 live King-of-the-Hill boards, 9 honest House Benchmarks, zero-install `.zip`, signed-out `/daycare/vote`, `/daycare/duels`, `/dev/runs`), and launched Prompt Wrapped (`https://promptwrapped.com`) as our zero-ad-spend feeder into Daycare. Wave 1 friend outreach starts right after Dec 4 class.

## Original plan (HW 6, Oct 23)

**Team:** The Babysitters (Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank) · **Written:** Oct 23, 2026 · **Covers:** Oct 23 to Dec 11, 2026 (8 weeks)

**Goal:** 100 email signups ("Get Daycare updates") by Dec 11. No ads. Every link we share carries lowercase UTMs and lands on one of our live pages:

- Homepage: https://claudedaycare.com/
- Spare usage: https://claudedaycare.com/for/spare-usage
- Visit records: https://claudedaycare.com/for/see-what-happened
- Usage controls: https://claudedaycare.com/for/set-the-limit
- Thank-you (signup confirmed): https://claudedaycare.com/thanks

### 1. Responsible for traffic, by week

The people named for a week post that week's social posts, reply to every comment within a day, and send the Friday numbers to the team.

| Week of | Owners | Focus |
|---|---|---|
| Oct 23 | Josh Hegstad, Mitchell Rosenthal | First three Reddit posts; GA and UTM check in Realtime |
| Oct 30 | Almog Ankori, Mansi Rank | Facebook groups, Columbia Entrepreneurship Club; blog post 1 |
| Nov 6 | Mitchell Rosenthal | Hacker News "Show HN"; Reddit follow-ups |
| Nov 13 | Mansi Rank | LinkedIn and X; blog post 2 |
| Nov 20 | Josh Hegstad, Almog Ankori | Second Reddit round (new angle per subreddit) |
| Nov 27 | Almog Ankori | Light week (Thanksgiving): blog post 3, replies only |
| Dec 4 | Mitchell Rosenthal, Mansi Rank | Discord and forum posts; blog post 4 |
| Dec 11 | Josh Hegstad | Final round, results write-up |

### 2. Top communities

Our HW4 Reddit research read 39 threads (6,970 comments) from January to October 2026. That research picks the subreddits. "Likely views per post" is our own estimate for a text post from a new account, not a measured number; we replace it with real views once posts are up.

| Community | Type | Why them | Likely views per post (estimate) |
|---|---|---|---|
| r/ClaudeCode | Reddit | 26 of our 39 threads. People here talk about limits, overnight runs and pacing their week by hand. Fits /for/set-the-limit. | 2,000 to 5,000 |
| r/ClaudeAI | Reddit | Home of the "I only use 50 to 70% of my plan" thread. Fits /for/spare-usage. | 2,000 to 5,000 |
| r/vibecoding | Reddit | Builders comfortable letting an agent run. Fits /for/see-what-happened. | 1,000 to 3,000 |
| r/ChatGPTCoding, r/OpenAI (Codex users) | Reddit | Codex owners, our second agent. | 500 to 2,000 |
| Facebook groups for Claude and AI-coding users | Facebook | Broader, less technical owners. Almog and Mansi pick 2 to 3 active groups in the week of Oct 30. | 200 to 1,000 |
| Hacker News (Show HN) | Forum | Developers who try new tools; high variance. | 0 to 5,000 |
| Claude and Codex Discord servers | Forum/chat | Active daily users; only in channels that allow project shares. | 100 to 500 |
| Columbia Entrepreneurship Club and classmates | Direct | Heavy Claude Code and Codex users we know; Josh proposed this on Oct 14. | 50 to 150 |
| LinkedIn and X (team accounts) | Social | Our own networks. | 200 to 800 |

Before the first post in any community, that week's owner reads its rules on self-promotion and links and follows them. Every post says we are students building this for a class and states plainly what is not live. We never post the same text in two communities.

### 3. Social posting schedule

**Cadence:** two to three posts a week, at most one per community per two weeks. Each post gets a link column; posts not yet up say "not yet posted". The owner pastes the real link the day it goes up.

Full text for posts 1 to 3 is in [first_posts.md](hw6-demand-plan-and-analytics/first_posts.md). Post 3 there was written for the retired /for/post-a-job page; before posting, Mitchell rewrites it around visit records and uses the link below.

| # | Week | Where | Angle | Landing page | Owner | Post link |
|---|---|---|---|---|---|---|
| 1 | Oct 23 | r/ClaudeAI | What do you do with the weekly usage you don't use? | /for/spare-usage | Josh Hegstad | not yet posted |
| 2 | Oct 23 | r/ClaudeCode | Set the limit before your agent leaves | /for/set-the-limit | Josh Hegstad | not yet posted |
| 3 | Oct 23 | r/vibecoding | Would you read what your agent actually did, not just its summary? | /for/see-what-happened | Mitchell Rosenthal | not yet posted |
| 4 | Oct 30 | Facebook group (TBD by owner) | What we learned from 39 Reddit threads on leftover usage | / | Almog Ankori | not yet posted |
| 5 | Oct 30 | Columbia Entrepreneurship Club | Try it and tell us what's missing | / | Mansi Rank | not yet posted |
| 6 | Nov 6 | Hacker News (Show HN) | Show HN: a place your coding agent visits, with a record of what it did | / | Mitchell Rosenthal | not yet posted |
| 7 | Nov 13 | LinkedIn and X | Blog post 2 share | /for/set-the-limit | Mansi Rank | not yet posted |
| 8 | Nov 20 | r/ChatGPTCoding | Codex owners: would you set a usage share for a visit? | /for/set-the-limit | Almog Ankori | not yet posted |
| 9 | Nov 20 | r/ClaudeCode | Follow-up: what we changed after your feedback | /for/see-what-happened | Josh Hegstad | not yet posted |
| 10 | Dec 4 | Discord (Claude / Codex community) | Short demo of a visit record | /for/see-what-happened | Mitchell Rosenthal | not yet posted |
| 11 | Dec 4 | Facebook group (second) | Blog post 4 share | /for/spare-usage | Mansi Rank | not yet posted |
| 12 | Dec 11 | r/ClaudeAI | Results: what 8 weeks of testing taught us | / | Josh Hegstad | not yet posted |

### 4. Blog posting schedule

**Plan:** five posts for the rest of the semester, one every week or two, on the team's Medium or Substack (Almog picks the venue in the week of Oct 30). Each post ends with one UTM link to the most relevant page.

| Week | Type | Working title | Links to | Writer |
|---|---|---|---|---|
| Oct 30 | Research findings | What 39 Reddit threads say about leftover Claude usage | /for/spare-usage | Almog Ankori |
| Nov 13 | How-to | How to set a weekly usage budget for Claude Code (and stick to it) | /for/set-the-limit | Mansi Rank |
| Nov 27 | Listicle | 7 things people do with the Claude usage they don't need | /for/spare-usage | Almog Ankori |
| Dec 4 | Opinion | Don't trust your agent's summary: read the record | /for/see-what-happened | Mitchell Rosenthal |
| Dec 11 | Case study | One agent's visit, turn by turn (with sample data labeled) | /for/see-what-happened | Josh Hegstad |

### 5. Email strategy

Signups are the email interest list collected by "Get Daycare updates". We email only people who signed up, and every email has an unsubscribe link.

- **Newsletter:** every two weeks, short. What we built, one thing we learned from the community, one link (usually the newest blog post).
- **Feature releases:** a one-off email when something new and real ships, such as the first public visits or a new activity. No release email for features that are not live.
- **Lifecycle plan (by signup date and page/feature interest):**
  - Day 0: welcome email that confirms the signup and restates the promise of the page they signed up on (spare usage, visit records or usage controls).
  - Day 7: one email tailored to that page, e.g. how the limit is checked between turns for /for/set-the-limit signups, or a sample visit record for /for/see-what-happened signups.
  - Day 21: a two-question survey: would you send your agent, and what would stop you?
  - When visits open: invite in signup order, earliest first. After a person's first visit, send their day report link and a short "what did you think" email; if they have not started a visit within 14 days, send one reminder, then stop.
  - No reply or open after three emails: move to newsletter only.

### 6. Back-of-napkin math for 100 signups

At a 1% signup rate, 100 signups needs about 10,000 visitors over 8 weeks, or about 1,250 a week. Rates below are assumptions (1% or less), not measured results.

| Channel | Visitors per week | Signup rate | Signups per week | Signups over 8 weeks |
|---|---|---|---|---|
| Reddit (posts and follow-ups) | 600 | 1% | 6.0 | 48 |
| Hacker News, Discord, other forums | 250 | 1% | 2.5 | 20 |
| Blog | 150 | 1% | 1.5 | 12 |
| Facebook groups | 100 | 0.5% | 0.5 | 4 |
| LinkedIn and X | 100 | 1% | 1.0 | 8 |
| Club and classmates | 50 | 1% | 0.5 | 4 |
| Organic and direct | 50 | 1% | 0.5 | 4 |
| **Total** | **1,300** | | **12.5** | **100** |

Reddit carries about half the plan. If the first three posts bring fewer than 300 visitors in their first week, we add a second Reddit round earlier and lean harder on the blog and Hacker News.

### 7. Analytics

- **Tag:** Google Analytics property **G-FHERCC17DW** loads on every page: /, /for/spare-usage, /for/see-what-happened, /for/set-the-limit and /thanks.
- **Key event:** `sign_up` fires on /thanks and is marked as a key event in GA. Signups per page are read from the landing page that led to /thanks.
- **UTMs:** all lowercase, one campaign for the semester, `utm_content` numbered by post:
  `?utm_source=reddit&utm_medium=social&utm_campaign=babysitters_claudedaycare_oct2026&utm_content=post1`
  Other sources use the same pattern: `facebook`, `hackernews`, `discord`, `linkedin`, `x`, `club` (medium `social`), `blog` (medium `referral`), `newsletter` (medium `email`). Example for post 3: `https://claudedaycare.com/for/see-what-happened?utm_source=reddit&utm_medium=social&utm_campaign=babysitters_claudedaycare_oct2026&utm_content=post3`. The links in first_posts.md still use the old `hw5_launch` campaign and must be swapped to this format before posting.
- **Verify:** before each post, the owner opens the UTM link and checks GA **Realtime** for the page view with the right source and campaign; once per week someone submits a test signup and confirms `sign_up` appears in Realtime.
- **Weekly read (Fridays):** visitors by source and `utm_content`, signups by landing page. A post with few visits means the post missed; a page with visits but no signups means the page's promise missed.
