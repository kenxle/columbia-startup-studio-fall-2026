# UnlockDrill · Analytics snapshot

5 PPL · December 14, 2026

**After removing bot accounts, our team verified that all 38 users are real people (100%).** The [December 14 snapshot](metrics-2026-12-14.json) from our [leaderboard endpoint](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/103) shows 38 cumulative signups and zero active users at 11:21 a.m. ET.

GA4 captured two users completing the web signup funnel during December 3–13. Neither signup was attributed to the ads. The registration endpoint is still separate from GA4. Once our teammates connect it, we’ll compare confirmed registrations with GA4 events for the same reporting period.

## Where we lose people

[GA4 closed funnel](screenshots/ga4-funnel.jpg) · December 3–13 · All channels, in order, with intervening actions allowed. This window excludes our November 30 signup test.

| Web step | Users | From previous step | Lost |
| --- | ---: | ---: | ---: |
| Viewed a page (`page_view`) | 56 | 100% baseline | — |
| Started a form (`form_start`) | 7 | 12.5% | 49 |
| Reached `sign_up` | 2 | 28.6% | 5 |

**GA4 recorded no form start for 49 of 56 visitors (87.5%).** The measured funnel conversion rate was 3.6%. Four mobile visitors started a form and none reached a recorded signup. Both recorded completions were on desktop.

Form starts can include logins, and guests can practice without registering. We also found a tracking gap. [Sign In](https://github.com/Tommylilinfeng/unlockdrill/blob/4b8388c0e871630003fc18dc83a48179feaebd65/src/pages/SignIn.tsx) emits `sign_up` even when confirmation is pending. [Join](https://github.com/Tommylilinfeng/unlockdrill/blob/4b8388c0e871630003fc18dc83a48179feaebd65/src/pages/Join.tsx) calls the same account service without emitting it.

## What the Instagram ads bought

[Meta](screenshots/meta-campaign.jpg) spent HK$704.40 for 10,211 impressions and 12 outbound clicks (0.12% CTR, HK$58.70 per click). Landing-page views were unreported. The [Reel](screenshots/meta-ads.jpg) took 99.3% of spend, leaving too little delivery to compare creatives.

For the same dates, [GA4’s matching campaign ID](screenshots/ga4-campaigns.jpg) had 14 sessions, zero engaged sessions and zero signups. Clicks and sessions count different actions. Of 30 [Organic Social sessions](screenshots/ga4-channels.jpg), 11 were engaged and one produced a recorded signup. Direct accounted for the other signup. Tracked conversions fell short of the [eight-signup target](https://github.com/Tommylilinfeng/columbia-startup-studio-fall-2026/blob/90b169b6d56dcbf7c57dedb4ad70ea3bddad474d/teams/5-ppl/hw8-ad-experiment/experiment_card.md). With 12 clicks against 166 planned, we learned little about the page alone.

## What we’ll change

In [usability testing](../hw7-usability-testing/usability_synthesis.md), P2 asked, “Can I see what it does before I give you my email?” P1 thought the sign-in screen was the wrong page. We suspect setup and sign-in compete with the first question.

Before buying more traffic, make **Try a question** the primary mobile landing-page action. Offer an account after the explanation. Watch five adult testers. If fewer than three reach feedback unaided, fix the first step where they stall. Track both registration paths separately from guest practice and distinguish pending confirmations.

## Evidence

[GA4 Acquisition overview](screenshots/ga4-acquisition-overview.jpg) and [Events](screenshots/ga4-events.jpg) cover November 16–December 13, including tests. [Amplitude Event Segmentation](screenshots/amplitude-event-segmentation.jpg) shows eight events from one local web verification session on December 14. We excluded that session from the funnel.
