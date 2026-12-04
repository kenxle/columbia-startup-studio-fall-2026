# CallIt Paid Ad Experiment Card

**Team** — ZeroOne  
**Status** — Locked on Nov 14, 2026 at 07:19 ET, before launch.  
**Experiment owner** — Emily.

## 1. Question

Should CallIt run a follow-up paid Instagram Reels test using the game-night prediction message to acquire new accounts?

## 2. Hypothesis

At least 8% of ad link clicks from the NYC audience ages 18–29 who see the game-night prediction message will lead to a completed CallIt signup.

## 3. The one variable

**What this experiment tests** — One message: make your picks before the game and see who called it afterward.

**What stays fixed** — One audience, one placement, one video, the CallIt homepage, the free-play offer, the signup flow, the budget, and the seven-day schedule.

## 4. Audience

**Platform and targeting** — One Instagram Reels ad set in Meta Ads Manager. New York City and ages 18–29 are targeting limits. Meta treats basketball interest as an audience suggestion.

**Why this audience** — People who already watch games with friends have a timely question to ask and a group to share it with.

## 5. Setup

- **Platform** — Instagram Reels via Meta Ads Manager.
- **The question this platform can answer** — Do visitors from this Instagram ad complete a CallIt signup?
- **Objective** — Traffic, optimized for landing-page views.
- **Budget** — $100 lifetime budget for one ad set. Emily manages the ad account and pays for the campaign.
- **Dates** — Scheduled for Nov 14, 2026, at 12:00 p.m. through Nov 21, 2026, at 12:00 p.m. New York time (EST), as shown in CallIt Ads. Actual delivery is pending Meta review.
- **Creative** — One 15-second vertical video (1080 × 1920). Four friends watch fictional basketball in an AI-generated living room. Real footage of the CallIt app shows the Knicks pick and keeps the other pick hidden. After the game, a friend says “I called it.” Another replies “You picked the Pacers.” All four laugh. The real CallIt result card and homepage close the video, with “Make your first call. It’s free.” above `call-it.app`.

**Ad caption** — Everyone "knew it" after the game. Next time, make them pick first. Call the winner with your friends before tip-off and see who actually got it right. Free.

**Ad headline** — Call it before it happens

**Ad button** — Sign Up. Confirmed in the current Instagram Reels preview.

**Destination**  
https://call-it.app/?utm_source=instagram&utm_medium=paid_social&utm_campaign=paid_redesign_nov2026&utm_content=game_night_reel_01

**What counts as a signup** — One completed new CallIt account attributed to the paid campaign. Exclude team test signups and existing accounts.

**Measurement sources** — Meta Ads Manager for impressions, link clicks, and spend. GA4 for tagged visits and attributable `sign_up` events.

**Tracking check** — Yes (GA4). Emily verified signup attribution on Nov 14, 2026, at 06:12 ET. GA4 Realtime recorded a visit from `instagram / paid_social` for `paid_redesign_nov2026` and one `sign_up` key event in the same session. Exclude this pre-launch test signup from the experiment results. Meta Pixel’s `CompleteRegistration` is pending review in [team PR #110](https://github.com/Yuval-Gerber/CallIt/pull/110) and has not been verified in Meta Events Manager.

**Expected link clicks** — 166 for planning, using the course’s Meta benchmark of about $0.60 per click on a $100 lifetime budget. The final CallIt Ads draft shows an estimated audience of 2.6–3.0 million and does not display an estimated link-click count.

## 6. The bar

Use the course table’s 166-click row, with a 2% floor and an 8% good rate. Read the result once, after the seven-day run.

- **PASS** — 8 or more attributed signups.
- **FAIL** — 7 or fewer attributed signups.
- **UNCLEAR** — No counts fall between these thresholds.
- **Prediction** — 13 attributed signups (166 clicks × the 8% hypothesis, rounded to the nearest whole signup).

## 7. What we'll do

- **PASS** — Propose a follow-up Instagram Reels test. Report how many new users made a first pick to guide the next creative.
- **FAIL** — If few people click, revisit the opening hook or audience. If people click and few sign up, review the landing page and signup flow.
- **UNCLEAR** — Hold additional spend and use funnel data and usability feedback to choose the next change.

## 8. Stop rules

Pause or change the ad during the test only if tracking breaks, the ad is disapproved, or spend is running over budget.

## 9. Result

- **Impressions, link clicks, and click rate** - 4,181 impressions; 204 link clicks; 4.88% link click-through rate.
- **Signups and signup rate** - 0 recorded attributed signups under Section 5; 0.00% of link clicks.
- **Spend and cost** - $99.78 spent; cost per attributed signup: N/A; cost per link click: $0.49.
- **Call** - FAIL. The locked thresholds remain PASS at 8 or more and FAIL at 7 or fewer attributed signups. The original prediction was 13.

**Measurement note:** GA4 recorded 201 sessions, 28 engaged sessions (13.93%), and 1 raw `sign_up` event for `paid_redesign_nov2026` from `instagram / paid_social`. The raw signup was a team test, excluded from the result under Section 5. The original exports are unchanged.

### Campaign period and evidence

The campaign was scheduled from noon EST on November 14 through noon EST on November 21, 2026. Meta records delivery starting at 12:03 p.m. EST on November 14; the campaign is completed. It ran approximately seven days, after the course's original November 13 launch target.

The GA4 report uses New York time and the November 14-21, 2026 date range.

- [Meta final impressions, link clicks, and spend](https://github.com/ZhangchengCharles/columbia-startup-studio-fall-2026/blob/6e40531808ca0f6d34423b5f7e765a771014e6d2/teams/zeroone/hw9-ad-result-and-cold-start/ad-result-screenshots/01-meta-campaign-totals.png)
- [Meta approval and start-of-delivery history](https://github.com/ZhangchengCharles/columbia-startup-studio-fall-2026/blob/6e40531808ca0f6d34423b5f7e765a771014e6d2/teams/zeroone/hw9-ad-result-and-cold-start/ad-result-screenshots/02-meta-review-history.png)
- [GA4 campaign, traffic source, and raw signup count](https://github.com/ZhangchengCharles/columbia-startup-studio-fall-2026/blob/6e40531808ca0f6d34423b5f7e765a771014e6d2/teams/zeroone/hw9-ad-result-and-cold-start/ad-result-screenshots/03-ga4-campaign-totals.png)
- [GA4 signup events by date](https://github.com/ZhangchengCharles/columbia-startup-studio-fall-2026/blob/6e40531808ca0f6d34423b5f7e765a771014e6d2/teams/zeroone/hw9-ad-result-and-cold-start/ad-result-screenshots/04-ga4-campaign-daily.png)
- [GA4 signup-page openings by date](https://github.com/ZhangchengCharles/columbia-startup-studio-fall-2026/blob/6e40531808ca0f6d34423b5f7e765a771014e6d2/teams/zeroone/hw9-ad-result-and-cold-start/ad-result-screenshots/05-ga4-open-signup-daily.png)
- [GA4 continuations past the email/password step by date](https://github.com/ZhangchengCharles/columbia-startup-studio-fall-2026/blob/6e40531808ca0f6d34423b5f7e765a771014e6d2/teams/zeroone/hw9-ad-result-and-cold-start/ad-result-screenshots/06-ga4-begin-signup-daily.png)
- [Original GA4 exports and measurement notes](https://github.com/ZhangchengCharles/columbia-startup-studio-fall-2026/blob/6e40531808ca0f6d34423b5f7e765a771014e6d2/teams/zeroone/hw9-ad-result-and-cold-start/ad-result-screenshots/README.md)

### What the result means

The ad generated 204 link clicks at $0.49 each and stayed within the $100 budget, but did not reach the signup target. This run did not establish paid Instagram Reels as a signup acquisition channel for CallIt. We will follow Section 7 by checking the journey from the homepage to a completed account before spending on another ad.

### Did we do what Section 7 said?

Yes. Section 7 said to review the landing page and signup flow if people clicked but few signed up. After the campaign ended, the team updated those screens on November 26-27: a group-chat prediction example and carousel, adjustments to signup and sign-in entry points on phones, and enabled sign-in buttons visible when account pages first load. Google and Discord sign-in and their GA4 signup tracking went live on November 26.

These were changes made after the campaign. We do not yet have verified post-change conversion results.

Next, we will observe first-time visitors using the revised homepage, creating an account, and making a first pick. We will also check signup attribution from homepage and invitation links and measure the separately tagged organic outreach, including the November 30 Rednote post. Those results will guide the next change and whether another paid test is worthwhile.
