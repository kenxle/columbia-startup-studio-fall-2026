# Restroom Ready — Reddit Ad Experiment

**Team:** Five Girls  
**Owner:** Zheli Chen  
**Campaign:** App Promotion Campaign 2026-11-22 19:10:01 PST  
**Campaign ID:** `2641341364389663105`  
**Edited and results added:** November 30, 2026

Sections 1–8 are edited from the team's [recovered group-chat draft](source_drafts/group_chat_draft_received_2026-11-30.md), supplied November 30. Its numerical hypothesis, prediction and decision thresholds are preserved. The original message timestamp and a pre-launch Git commit were not included. Screenshot-supported setup details and the result are documented below.

## 1. Question

Should we continue using Reddit ads to attract NYC residents and visitors to Restroom Ready?

## 2. Hypothesis

At least **10% of visitors arriving from our Reddit thumbnail ads** will download Restroom Ready and create an account.

## 3. The one variable

- **What we're testing:** Whether our ad message and thumbnail concept attract people who need a restroom in NYC.
- **What we hold fixed:** The App Store destination, free app offer, audience settings, $100 lifetime budget, campaign dates and Reddit placements.
- **Creative setup:** One asset group with three headlines, one media asset and three thumbnails. This is one campaign testing the overall message and creative approach, rather than a controlled comparison between individual thumbnails.

## 4. Audience

- **Platform and targeting:** Reddit, using NYC-related communities such as r/manhattan, r/Brooklyn, r/RunNYC and r/movingtoNYC, together with r/toilet and bathroom-related keywords.
- **Product audience:** People who live in or travel to NYC and need a restroom while out in the city.
- **Why this audience:** We considered AppLovin and TikTok, but chose Reddit because it has communities organized around NYC neighborhoods and specific interests. We believed those communities offered a better starting point for reaching people with a relevant need.
- **Actual location and device controls:** United States, iOS 14+, with existing users excluded. These settings were broader than NYC and included versions below the app's iOS 18 requirement.

## 5. Setup

- **Platform:** Reddit Ads.
- **Question this platform can answer:** Do people associated with these communities respond to our restroom-finding message?
- **Campaign objective:** App Promotion, optimized for app installs.
- **Destination:** [Restroom Ready on the App Store](https://apps.apple.com/us/app/restroom-ready/id6826010051).
- **Budget:** $100 lifetime budget.
- **Start:** November 22, 2026, at 8:00 PM PST.
- **End:** November 28, 2026, at 8:30 PM PST.
- **Scheduled duration:** Six days and 30 minutes, covering seven calendar dates. This was shorter than the required seven full days.
- **What counts as a signup:** Creating a new Restroom Ready account through Google or Apple. Returning logins and app downloads alone do not count.
- **Where we read signups:** Firebase Authentication for account records and GA `sign_up` for collected signup activity. The readout separately identifies measured counts and the team's attribution estimate.
- **Tracking check before launch:** No, as recorded in the team draft.
- **Expected clicks:** 12, recorded in the draft as the platform estimate. The original estimate screenshot was not supplied.

[Settings screenshot](screenshots/reddit_campaign_settings_received_2026-11-30.png) · [Targeting screenshot](screenshots/reddit_campaign_targeting_received_2026-11-30.png).

## 6. The bar

We read the result once, after the end date.

- **PASS:** 10 or more campaign-attributed signups.
- **FAIL:** 5 or fewer campaign-attributed signups.
- **UNCLEAR:** 6–9 campaign-attributed signups.
- **Our prediction:** 10 signups.

**Planning check, added at readout:** Predicting 10 signups from 12 expected clicks implies about 83.3% signups per click, far above the 10% hypothesis floor. We preserve the draft's original numbers. The template's statistical examples do not cover a 12-click forecast, so we do not claim their confidence level.

## 7. What we'll do

- **If PASS:** Continue with the message and thumbnail approach, then test it on another platform with its own hypothesis and budget. Success on Reddit would not establish performance elsewhere.
- **If FAIL:** Review audience fit, the message, thumbnails and the installation/signup flow. Revise the advertising approach based on where people stop.
- **If UNCLEAR:** Review audience delivery, measurement gaps and user feedback before deciding the next step. Do not increase spending until we understand the result.

## 8. Stop rules

The only reasons to change the ads during the test are broken tracking, ad disapproval or spend exceeding the budget.

## 9. Result

**Report period:** November 22–28, 2026.

| Metric | Result |
| --- | ---: |
| Impressions | 7,607 |
| Clicks | 40 |
| Click-through rate | 0.526% |
| Spend | $100.00 |
| Cost per click | $2.50 |
| eCPM | $13.15 |
| Campaign-attributed installs | Unavailable in the supplied reports |
| Signup users attributed to Reddit, team estimate | 8 |
| Estimated click-to-signup rate | 20.0% |
| Estimated cost per signup | $12.50 |

[Reddit Dashboard](screenshots/reddit_campaign_delivery_nov22-28_received_2026-11-30.png) · [Delivery trend](screenshots/reddit_campaign_delivery_trend_nov22-28_received_2026-11-30.png). Zheli confirmed the selected campaign. The separate row's 660 impressions are excluded. The report timezone and attribution window are not visible.

**Attribution method:** During this period, Reddit Ads was our only active online outreach channel. We had discontinued the other outreach methods. Based on that context, we estimate that all eight signup users recorded during November 22–28 came from Reddit.

**What GA directly shows:** Eight `sign_up` events from eight users, all with first-user source **`(direct) / (none)`**. The attribution above is our team estimate rather than verified GA campaign attribution. The separate nine-user Week 0 cohort is not a signup count. See the [signup-source screenshot](analytics/ga_signup_source_nov22-28_captured_2026-11-30.jpg) and [recorded attribution assumption](analytics/team_attribution_estimate_received_2026-11-30.json).

**Calculations under this assumption:** Eight signups ÷ 40 clicks = **20.0% estimated click-to-signup rate**. $100 ÷ eight signups = **$12.50 estimated cost per signup**.

**Call: UNCLEAR.** Using our estimate of eight Reddit signup users, the result falls within the original **6–9 signup** interval. The estimated 20% signup-per-click rate is above the hypothesis's 10% benchmark, but the exact visitor-to-install-to-signup cohort is unverified. Eight estimated signups fall below the 10-signup PASS threshold and our prediction of 10.

**What we learned:** The campaign generated 40 clicks and an estimated eight signup users for $100. This suggests the ad message can attract some users, but the result does not meet our threshold for expanding the campaign. We need clearer campaign attribution and audience feedback before increasing spending or moving the approach to another platform.

**Did we do what Section 7 said?** We reviewed the available audience and GA reports, following the UNCLEAR path. Our next step is to verify the ad-to-install-to-signup measurement and review audience fit before deciding how to revise the next campaign.

Reference: [instructor's experiment-card template](../../../resources/template_experiment-card.md). The [November 15–19 campaigns](previous_campaigns_2026-11-15_to_19.md) remain separate from this experiment.
