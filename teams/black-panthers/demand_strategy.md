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
| Campus posters and flyers | Printed posters around campus, with gift-card flyers ($100 gift card for the first 100 app sign-ups). The QR code goes to the App Store, plus links to our socials. | The QR goes straight to the App Store, so GA4 can't see these visits. Use an App Store Connect campaign link (with a `ct=` campaign token) so App Analytics counts poster downloads. |
| Instagram ([@plandit_app](https://www.instagram.com/plandit_app/)) | Stories and reels from our own account, plus collaborations with clubs such as the AI Startup Club. | `utm_source=instagram&utm_medium=social&utm_campaign=<campaign>` |
| TikTok (organic) | Short videos from the Plandit App account. | `utm_source=tiktok&utm_medium=social&utm_campaign=<campaign>` |
| TikTok (paid) | First $100 test ran Nov 18 to 23. Paused (see below). | `utm_source=tiktok&utm_medium=paid&utm_campaign=<campaign>` |
| LinkedIn | Company page, shared from team members' personal pages. | `utm_source=linkedin&utm_medium=social&utm_campaign=<campaign>` |
| Reddit | Posts in the three communities above, following each community's rules. | `utm_source=reddit&utm_medium=social&utm_campaign=<campaign>` |

We expect Instagram and TikTok to bring more engagement than Reddit, because they are where our
target users already save places.

**Other plays:** reach out to campus creators to make and share videos about Plandit, and add a
referral link with perks for both the inviter and the friend.

All UTM values are lowercase.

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
- **Posters:** App Store Connect campaign links, since the QR skips the website.

**Primary website metric:** visitor-to-signup conversion rate = signups / landing-page visitors x
100, compared by source and campaign every week.

## Weekly log

### Week of December 7, 2026

**What we did**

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

- Move the signup (or App Store download) to the top of the homepage, and make the first screen
  repeat the ad's promise: your saved places, planned into a day.
- No more paid spend until the page is fixed and a new experiment card is committed.
- Put UTMs on every web link and use App Store campaign links on the next print run of posters and
  gift-card flyers. The current QR codes skip the website, so we can't yet tell how many app
  sign-ups the flyers drove.

### Update, November 30, 2026

- **Posters and flyers:** designed and printed posters around campus. The QR code goes to the App
  Store to download the app, plus links to our social accounts. The gift-card flyers, offering a
  $100 gift card to the first 100 users who sign up in the app, went up at the same time.
- **Social:** created Instagram and TikTok accounts. Posted stories and two reels: one interviewing
  Columbia students, and one using the app around NYC.
- **Communities:** focused on Columbia students and NYC residents.
