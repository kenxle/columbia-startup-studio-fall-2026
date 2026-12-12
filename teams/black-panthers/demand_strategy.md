# Plandit Demand Strategy

This is a living document, updated before class every Friday. The newest entry is at the top of the
**Weekly log**. It moved here from `hw5-pages-demand-mvp/` for HW8 and now matches the team's working
Google Doc.

## Owners

- **Traffic, communities, and posting:** Catherine Escobar
- **Paid ads and the ad account:** Jaden Hinton
- The rest of the team shares posts through personal accounts and campus networks.

## Communities

We focus on Columbia students, NYU students, and NYC residents.

1. **r/nyu.** NYU students live in NYC and describe having lots of options but struggling to turn
   them into plans.
   > "I think because there is SO MUCH cool stuff to do everyday, the amount of options feels overwhelming."
2. **r/AskNYC.** People here want to get out and enjoy the city without spending much. Plandit plans
   affordable outings nearby.
   > "I'm broke broke right now lol, but I don't want to just sit at home all day."
3. **r/columbia.** Columbia students have busy schedules, so they need plans that fit their free
   time.
   > "You'll be doing your homework most weekends."

These quotes come from our Reddit research (`hw4-synthesis-brand-position/reddit_research/`).

## Channels

| Channel | What we do | Link and tracking |
|---|---|---|
| Campus posters and flyers | Printed posters around campus, with gift-card flyers ($100 gift card for the first 100 app sign-ups). The QR code goes to the App Store, plus links to our socials. | App Store campaign link with `ct=poster`, plus the signup question. |
| Instagram ([@plandit_app](https://www.instagram.com/plandit_app/)) | Stories and reels from our own account, plus collaborations with clubs such as the AI Startup Club. **Paused Dec 8:** not converting. | App Store link with `ct=instagram` (website links: `utm_source=instagram&utm_medium=social`) |
| TikTok (organic) | Short videos from the Plandit App account. **Paused Dec 8:** not converting. | App Store link with `ct=tiktok` (website links: `utm_source=tiktok&utm_medium=social`) |
| TikTok (paid) | First $100 test ran Nov 18 to 23. Paused (see below). | `utm_source=tiktok&utm_medium=paid&utm_campaign=<campaign>` |
| LinkedIn | Company page, shared from team members' personal pages. | App Store link with `ct=linkedin` |
| Reddit | Posts in the three communities above, following each community's rules. Written as a native New Yorker and curious student sharing an interest project, not a pitch. | App Store link with `ct=reddit` |

We expect Instagram and TikTok to bring more engagement than Reddit, because they are where our
target users already save places.

**Other plays:** reach out to campus creators to make and share videos about Plandit, and add a
referral link with perks for both the inviter and the friend.

All campaign tokens and UTM values are lowercase.

## Paid ads

| Test | Result | Status |
|---|---|---|
| TikTok, Nov 18 to 23, $100 | 12,575 impressions, 136 clicks, **0 signups**. FAIL. | Paused until the landing page is fixed. Details in `hw8-ad-experiment/`. |

Rules for every paid test from now on:

- Commit an experiment card (`resources/template_experiment-card.md`) before spending.
- Put UTMs on every ad link.
- Before launch, click through our own ad link, sign up, and confirm the visit and the signup event
  in GA4 Realtime.
- Use a $100 lifetime budget over 7 days, with one page, one audience, and one ad angle.

## Measurement

- **Website:** GA4 tracks visitors, traffic sources, and the `waitlist_signup` key event (marked as
  a key event on December 2).
- **App:** sign-ups and active users are tracked in the app since it launched.
- **App Store:** all of our links and QR codes now go straight to the App Store, so GA4 can't see
  them. We read installs in App Store Connect (App Analytics > Sources), which splits **web
  referrers** (such as reddit.com) from **app referrers** (such as TikTok or Instagram).
  Per-channel App Store campaign links (`ct=reddit`, `ct=poster`, `ct=tiktok`, `ct=instagram`)
  separate them further.
- **Asking:** a "How did you hear about Plandit?" question at app signup (backlog #2) covers what
  the App Store can't attribute, such as posters scanned on a phone.

**Primary metric:** app signups and activated users (made a first plan) per channel, every week.

## Weekly log

### Week of December 7, 2026

**Channel cards** (set before counting results, per Class 10)

| Channel | Owner | Approach: where, what, link | Volume this week | Success bar (set now) |
|---|---|---|---|---|
| Reddit: r/columbia, r/nyu, r/AskNYC | Catherine Escobar, Jaden Hinton | One post per community, following each one's self-promotion rules. Lead with the problem from our research (too many saved places, no actual plan), then the App Store link. | 3 posts, plus one follow-up reply in each thread | 10 comments or replies, 5 App Store installs from reddit.com, 3 activated users |
| TikTok and Instagram (organic) | Catherine Escobar, Jaden Hinton | Short videos and stories showing saved places becoming a day plan. App Store link in bio. | 3 posts per platform | 1,000 total views, 5 installs from TikTok/Instagram app referrers, 3 activated users |
| Campus posters and gift-card flyers | Catherine Escobar, Jaden Hinton | Posters around Columbia with a QR code to the App Store and a $100 gift card for the first 100 users who sign up. | 150 flyers across dining halls, residence halls, and other campus spots | 15 app signups that say "poster" or "flyer", 5 activated users |

**What happened**

| Channel | Touches | Signups | Keep, change, or stop? |
|---|---|---|---|
| Reddit | 3 posts | Part of the +32 below | **Change the message.** Post as a native New Yorker and curious student sharing an interest project, not selling it. |
| TikTok and Instagram | Posts on both accounts | Part of the +32 below | **Stop for now.** Content isn't converting, matching our paid TikTok result (136 clicks, 0 signups). |
| Posters and flyers | 150 flyers | Part of the +32 below | **Keep.** Our biggest push, and accounts rose 8 to 40 while they were up. |
| **All channels** | | **Accounts created: 8 → 40 (+32, 5x)** | |

**What we did**

- Posted in r/columbia, r/nyu, and r/AskNYC, and on TikTok and Instagram.
- Put up 150 posters and gift-card flyers across dining halls, residence halls, and other campus spots.
- App accounts went from 8 to 40 (+32) while these were up. Every link goes straight to the App
  Store, so we can't yet split the 32 by channel. The flyers were by far our biggest push (150
  touches vs. 3 Reddit posts), but we'll only know their share once the signup question and
  per-channel App Store links are live.

- Wrote up our TikTok ad test as the HW8 experiment card. Professor St. Clair approved using the
  campaign we already ran instead of re-running it.
- Fixed website tracking on December 2. `waitlist_signup` is now a GA4 key event, and a test visit
  through a UTM link showed up with its source and the signup.

**What worked** (GA4, Nov 18 to 24, website sessions by source)

| Source / medium | Sessions | Engaged | Website signups |
|---|---|---|---|
| tiktok.com / referral (paid ad) | 130 | 24 | 0 |
| (direct) / (none) | 34 | 2 | 0 |
| google / organic | 6 | 1 | 0 |
| bing / organic | 5 | 0 | 0 |
| linktr.ee / referral | 3 | 1 | 1 |
| Other | 3 | 2 | 0 |
| **Total** | **181** | **30** | **1** |

- The TikTok ad got attention cheaply: a 1.08% click rate at $0.74 per click, and 72% of the
  week's website sessions.
- Our one website signup came from Linktree, where visitors arrive from our own profile and already
  know what Plandit is.

**What didn't**

- The 130 TikTok visitors produced 0 signups, with about 2 seconds of engagement on average. The
  signup form sits in the closing section of the homepage, below where most visitors stop.
- The ad link had no UTMs, so we could only identify the traffic through the TikTok referrer.

**What we're changing**

- **Flyers: keep.** They were our biggest push and lined up with accounts going from 8 to 40. The
  next print run gets a `ct=poster` App Store link so we can count them directly.
- **Reddit: change the message.** Our first posts read like an ad. The next ones come from a native
  New Yorker and curious student sharing a project they built out of interest, inviting feedback
  instead of selling. Reddit communities reward that and push back on self-promotion.
- **TikTok and Instagram content: stop for now.** It isn't converting, the same thing our $100
  TikTok ad showed. We'll put that time into flyers and Reddit, and come back to short video only
  once the landing experience (backlog #1) is fixed.
- Move the signup (or App Store download) to the top of the homepage, and make the first screen
  repeat the ad's promise: your saved places, planned into a day.
- No more paid spend until the page is fixed and a new experiment card is committed.
- Give each channel its own App Store campaign link (`ct=reddit`, `ct=poster`, `ct=tiktok`,
  `ct=instagram`) and add "How did you hear about Plandit?" to signup. Right now every link goes
  straight to the App Store, so we can't tell which channel brought an app signup.

### Update, November 30, 2026

- **Posters and flyers:** designed and printed posters around campus. The QR code goes to the App
  Store to download the app, plus links to our social accounts. The gift-card flyers, offering a
  $100 gift card to the first 100 users who sign up in the app, went up at the same time.
- **Social:** created Instagram and TikTok accounts. Posted stories and two reels: one interviewing
  Columbia students, and one using the app around NYC.
- **Communities:** focused on Columbia students and NYC residents.
