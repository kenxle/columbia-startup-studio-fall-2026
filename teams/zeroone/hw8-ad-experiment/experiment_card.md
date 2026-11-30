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

Fill in after the seven-day run.

- **Impressions** — ___
- **Link clicks and click rate** — ___ clicks, ___%
- **Tagged visits and attributed signups** — ___ visits, ___ signups
- **Signup rate** — ___% (attributed signups divided by link clicks)
- **Spend and cost per signup** — $___ spent, $___ per signup
- **Decision** — PASS / FAIL / UNCLEAR
- **Evidence and follow-up** — Attach a GA4 screenshot filtered to the paid campaign. Record the action taken and whether it followed section 7.
