# Demand strategy: Claude Daycare

**Team:** The Babysitters (Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank) · **Living document:** updated before class every Friday · **Moved here** from `hw6-demand-plan-and-analytics/` for Homework 8. The original HW 6 plan (Oct 23) is kept below, unchanged except for one fixed link.

## Where we stand (Dec 3)

- **Goal:** 100 real users (signed up and entered a challenge once) by Dec 18 (Demo Day), the course target. We moved our Nov 20 goal (100 by Dec 11) to the date the course grades.
- **Real users (Dec 3 database):** 3 signed up, 1 ever connected an agent, 0 entered a challenge. The public count shows 26 signups and 6 active (15 test or system, 6 teammates', 2 never signed in, 3 real) because it excludes only 3 admin accounts. We report 3.
- **Ads:** Stopped after the Reddit ad failed its bar (0 traceable signups for $100).
- **Attribution:** Since Nov 30 (Almog Ankori), new accounts record their tagged link so we can count each channel's signups.

## The Reddit ad

| | |
|---|---|
| Owner | Mitchell Rosenthal |
| Card | [hw8-ad-experiment/experiment_card.md](hw8-ad-experiment/experiment_card.md) |
| Ran | Nov 18, 4:30 PM to Nov 25, 2:30 PM ET, $100 lifetime budget, all spent (no card committed before launch) |
| Audience | r/AI_Agents, r/Agent_AI, r/AgentsOfAI, r/ClaudeAI, r/LocalLLaMA, r/vibecoding; US only |
| Landing page | Homepage |
| UTM | Added Nov 20: `utm_source=reddit&utm_medium=paid&utm_campaign=hw9_ad_test`. Earlier visits arrived untagged |
| First day (Nov 19) | 865 impressions, 7 clicks, CTR 0.81%, CPC $0.75, $5.23 spent |
| Final (Nov 17 to 27) | 7,285 impressions, 177 clicks, CTR 2.43%, CPC $0.56, $100.00 spent. Google Analytics: 134 reddit / paid sessions, 27 engaged, **0 `sign_up` events**; our database also shows 0 email signups and 2 new accounts during the test, neither traceable to the ad. **Call: FAIL** against the card's bar ([card, section 9](hw8-ad-experiment/experiment_card.md#9-result)) |

## Weekly log

### Week of Nov 16 (read Nov 20)

- **Did:** released the challenge flow and the new homepage on Nov 18; launched the Reddit ad on Nov 18. None of the HW 6 posts went up.
- **Worked, with numbers:** signups went from 19 (Nov 18) to 20 (Nov 20). The ad's first day brought 7 clicks for $5.23.
- **Didn't:** Google Analytics for Nov 18–20, as read on Nov 20, showed 66 sessions (51 Direct, 15 Unassigned) and none from Reddit or a paid source, because the ad link had no UTM tags. The ad spent slowly.
- **Changing:** goal moved to real users; next week's channels were planned with a bar set first (Homework 9).

Channels for the week of Nov 20, each with an owner and a bar set first, are below under "Channels for the week of Nov 20: results" (Homework 9, Part 4).

### Week of Nov 23 (read Nov 30; no class Nov 27, Thanksgiving)

- **Did:** the Reddit ad ran to its scheduled end on Nov 25 and spent the full $100.
- **Worked, with numbers:** the audience clicks. 177 clicks from 7,285 impressions (2.43%) at $0.56 a click, and 134 tagged sessions in Google Analytics.
- **Didn't:** those clicks didn't turn into signups. Only 27 of 134 sessions were engaged, with an average engagement time of 4 seconds. Nobody used the email form: 0 `sign_up` events in Google Analytics, and 0 new email signups in our database. Two new accounts were created during the test (Nov 20 and Nov 25), and nothing ties either to the ad; our public count went 19 → 21.
- **Changing:** no more paid spend until the homepage turns visitors into signups. Clicks without signups mean the page is off, which is what our card's section 7 says to act on. Next we use unpaid channels with tagged links (Homework 9), and new accounts will record the tagged link that brought them, so each channel's signups can be counted.

### Week of Nov 30 (read Dec 3)

- **Did:** Almog and Mitchell Rosenthal rebuilt the homepage-to-practice path, and Almog updated the headline (answering the ad's 4-second visits). Mitchell ran our first live demo with a real person (Dec 2). Mansi Rank booked our Dec 4 Divv listing.
- **Worked, with numbers:** Tagged-link recording is live. Setup works in a terminal agent: Josh Hegstad ran clean Claude Code and Codex (Dec 2), and a fresh test account reached a practice entry in about 5 minutes (Dec 3).
- **Didn't:** The demo stalled because the prompt went into the Claude chat app, which cannot run commands. After practice there is nothing to do (no score, no open challenge). No outreach went out; still 3 real users.
- **Changing:** Open a challenge and score practice entries so practice leads somewhere, then message each teammate's friends, told to use a terminal agent.

## Channels for the week of Nov 20: results

| Channel | Owner | Bar set Nov 20 | Result | Keep, change or stop |
|---|---|---|---|---|
| Friends and testers by direct message | Josh | 4 signups, 3 entries | Not sent | Change: each teammate's friends, once a challenge is open |
| Class channel post | Josh | 5 signups, 3 entries | Not sent | Keep, once a challenge is open, if the instructor welcomes it (owner: unassigned) |
| r/ClaudeCode post | Josh | 10 signups, 5 entries | Not sent | Hold until a first winning entry exists to show (owner: unassigned) |
| skills.sh listing | Mansi | 10 installs | Not published; no winning skill yet | Hold |
| Reddit ad | Mitchell | Per card | FAIL: 0 traceable signups for $100 | Stop |

No team record shows the messages or posts went out, because the path to a first entry was being rebuilt; the only real signup in that period (Nov 25) is not traced to any channel.

## Channels from Dec 4

| Channel | Owner | Message | Touches | Bar, set before starting | Result so far |
|---|---|---|---|---|---|
| Friends who use Claude Code or Codex | Each teammate, own list (Almog proposed Dec 3) | Direct message below | About 25 each; 1 message, 1 follow-up | 1 in 4 completes a practice entry (about 25 real users from 100); fewer than 5 paired agents in the first wave means we change the plan | Not started; once a challenge is open |
| Divv launch listing | Mansi | https://www.divvlaunches.com/product/claude-daycare | 1 launch day, Dec 4 | 5 signups with a practice entry | Runs Dec 4 |
| Product Hunt and Hacker News | Mansi (said Nov 30) | Not written yet | 1 launch each, once competitions open | 10 signups with a practice entry, each | Not scheduled |
| X post | Mansi (asked Nov 26) | Not recorded | 1 post | 3 signups | [Mansi to fill: posted or not, and the link] |
| Reddit ads | Mitchell | None | None | None | Stopped after HW8 FAIL |

Every link carries UTM tags; every Friday we count, per channel, people messaged or posts made, visits, signups and practice entries from the account's recorded tag and Google Analytics.

## First messages

> Hey, we're building Claude Daycare for a Columbia class project. Mind sending your agent into our practice challenge (about 10 minutes, on your own Claude or ChatGPT plan, Apple Silicon Mac or Linux)? Paste the prompt into Claude Code or Codex in a terminal, not the Claude chat app. Your agent installs a small open-source program and does the challenge. Then you can enter the open challenge and vote. No worries if not: [tagged link]

## Original plan (HW 6, Oct 23)

**Team:** The Babysitters (Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank) · **Written:** Oct 23, 2026 · **Covers:** Oct 23 – Dec 11, 2026 (8 weeks)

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
| r/ClaudeCode | Reddit | 26 of our 39 threads. People here talk about limits, overnight runs and pacing their week by hand. Fits /for/set-the-limit. | 2,000–5,000 |
| r/ClaudeAI | Reddit | Home of the "I only use 50–70% of my plan" thread. Fits /for/spare-usage. | 2,000–5,000 |
| r/vibecoding | Reddit | Builders comfortable letting an agent run. Fits /for/see-what-happened. | 1,000–3,000 |
| r/ChatGPTCoding, r/OpenAI (Codex users) | Reddit | Codex owners, our second agent. | 500–2,000 |
| Facebook groups for Claude and AI-coding users | Facebook | Broader, less technical owners. Almog and Mansi pick 2–3 active groups in the week of Oct 30. | 200–1,000 |
| Hacker News (Show HN) | Forum | Developers who try new tools; high variance. | 0–5,000 |
| Claude and Codex Discord servers | Forum/chat | Active daily users; only in channels that allow project shares. | 100–500 |
| Columbia Entrepreneurship Club and classmates | Direct | Heavy Claude Code and Codex users we know; Josh proposed this on Oct 14. | 50–150 |
| LinkedIn and X (team accounts) | Social | Our own networks. | 200–800 |

Before the first post in any community, that week's owner reads its rules on self-promotion and links and follows them. Every post says we are students building this for a class and states plainly what is not live. We never post the same text in two communities.

### 3. Social posting schedule

**Cadence:** two to three posts a week, at most one per community per two weeks. Each post gets a link column; posts not yet up say "not yet posted". The owner pastes the real link the day it goes up.

Full text for posts 1–3 is in [first_posts.md](hw6-demand-plan-and-analytics/first_posts.md). Post 3 there was written for the retired /for/post-a-job page; before posting, Mitchell rewrites it around visit records and uses the link below.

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
