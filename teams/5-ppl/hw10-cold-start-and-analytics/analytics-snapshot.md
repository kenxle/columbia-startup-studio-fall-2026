# UnlockDrill · Analytics snapshot

5 PPL · December 14, 2026

**38 signups on the leaderboard. Two users completed the measured web funnel. Zero signups attributed to the paid campaign.** These counts answer different questions.

The [public endpoint from PR #103](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/103) [returned 38 signups and 0 active users](metrics-2026-12-14.json) at 11:21 a.m. ET on December 14. That’s up seven from [December 4’s 31](https://github.com/Tommylilinfeng/columbia-startup-studio-fall-2026/blob/90b169b6d56dcbf7c57dedb4ad70ea3bddad474d/teams/5-ppl/hw9-ad-result-and-cold-start/cold-start-strategy.md), which included 10 backfilled testers, eight team/demo accounts and 12 test rows. The endpoint gives no current breakdown, dates or sources. We can’t attribute that increase to ads.

## Where we lose people

[GA4 closed funnel](screenshots/ga4-funnel.jpg) · December 3–13 · All channels, in order, with intervening actions allowed. This window excludes our November 30 signup test.

| Web step | Users | From previous step | Lost |
| --- | ---: | ---: | ---: |
| Viewed a page (`page_view`) | 56 | 100% baseline | — |
| Started a form (`form_start`) | 7 | 12.5% | 49 |
| Signed up (`sign_up`) | 2 | 28.6% | 5 |

**49 of 56 visitors (87.5%) never started a form.** Overall conversion was 3.6%. Four mobile visitors started a form and none finished signup. Both completions were on desktop. Form starts can include sign-in, and a visitor can try a question without registering. We found a tracking gap. [Sign In](https://github.com/Tommylilinfeng/unlockdrill/blob/4b8388c0e871630003fc18dc83a48179feaebd65/src/pages/SignIn.tsx) emits `sign_up` on registration, even when confirmation is pending. [Join](https://github.com/Tommylilinfeng/unlockdrill/blob/4b8388c0e871630003fc18dc83a48179feaebd65/src/pages/Join.tsx) calls the same account service without emitting it. The funnel can miss registrations.

## What the Instagram ads bought

[Meta](screenshots/meta-campaign.jpg) spent HK$704.40 for 10,211 impressions and 12 outbound clicks (0.12% CTR, HK$58.70 per click). Landing-page views were unreported. The [Reel](screenshots/meta-ads.jpg) took 99.3% of spend, leaving too little delivery to compare creatives.

For those same dates, [GA4’s matching campaign ID](screenshots/ga4-campaigns.jpg) had 14 sessions, zero engaged sessions and zero signups. Clicks and sessions count different actions. [Organic Social](screenshots/ga4-channels.jpg) had 11 engaged sessions and one signup in 30 sessions. Direct had the other signup. We missed the [eight-signup target](https://github.com/Tommylilinfeng/columbia-startup-studio-fall-2026/blob/90b169b6d56dcbf7c57dedb4ad70ea3bddad474d/teams/5-ppl/hw8-ad-experiment/experiment_card.md). With 12 clicks against 166 planned, the ad gave us little evidence about the page alone.

## What we’ll change

In [usability testing](../hw7-usability-testing/usability_synthesis.md), P2 asked, “Can I see what it does before I give you my email?” P1 thought the sign-in screen was the wrong page. Our hypothesis is that setup and sign-in compete with the reason people came.

First, instrument both registration paths consistently and separate pending confirmations. Before buying more traffic, make **Try a question** the primary action on the mobile landing page. Offer an account after the explanation. Watch the next five adult testers. If fewer than three reach feedback unaided, fix the first step where they stall. Track signup separately so a guest who finishes a question counts as a practice success.

[GA4 Acquisition overview](screenshots/ga4-acquisition-overview.jpg) and [Events](screenshots/ga4-events.jpg) show the wider November 16–December 13 baseline, including test traffic.

**Amplitude Event Segmentation** is pending verification. The historical counts above come from GA4, Meta and our public endpoint.
