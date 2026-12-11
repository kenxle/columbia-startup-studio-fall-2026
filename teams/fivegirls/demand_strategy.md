# Restroom Ready demand strategy

**Team:** Five Girls · **Updated:** November 30, 2026  
**Website:** https://nyc.imfinethanku.me/find/  
**App Store:** https://apps.apple.com/us/app/restroom-ready/id6826010051  
**TestFlight:** https://testflight.apple.com/join/PxWSpdJ8

This is the living plan required at the team-folder root. It replaces the October HW6 waitlist plan. The product audience is people who live in or travel to NYC and need to find a restroom away from familiar places. Our message is to check reported hours, entry rules and amenities before walking over.

## What we did and learned

We launched the publicly listed iPhone app and ran Reddit App Promotion from November 22 at 8:00 PM to November 28 at 8:30 PM PST. The campaign used a $100 lifetime budget, an App Store destination, U.S. location targeting, NYC-related communities and bathroom-related keywords.

| Evidence | Result |
| --- | --- |
| [Reddit Dashboard, November 22–28](hw8-ad-experiment/screenshots/reddit_campaign_delivery_nov22-28_received_2026-11-30.png) | $100 spent, 7,607 impressions, 40 clicks, 0.526% CTR, $2.50 CPC and $13.15 eCPM. |
| [GA signup report, November 22–28](hw8-ad-experiment/analytics/ga_signup_source_nov22-28_captured_2026-11-30.jpg) | Eight `sign_up` events from eight total users, verified November 30. First-user source is `(direct) / (none)` for all eight, so Reddit attribution is not established. |
| [GA cohort, November 22–28](hw8-ad-experiment/analytics/ga_cohort_nov22-28_received_2026-11-30.png) | Nine users in the device-based Week 0 cohort across sources. Not nine established Reddit conversions or account signups. |
| [GA report, November 2–29](hw8-ad-experiment/analytics/ga_reports_snapshot_nov02-29_received_2026-11-30.png) | 109 active users and 99 new GA users across the broader period. New GA users are not registered-account counts. |
| [Earlier Reddit campaigns](hw8-ad-experiment/previous_campaigns_2026-11-15_to_19.md), November 15–17 and 17–19 | Audience reports were poorly matched to NYC. The first included India at 26.8% and the Philippines at 11.1%. This evidence belongs to the earlier campaigns. |
| Neighborhood groups | The team reported additional sharing. Exact group links, post dates and tagged results still need to be logged. |

The team reports that Reddit Ads was our only active online outreach during November 22–28, after discontinuing the other methods. We therefore estimate that the eight GA signup users came from Reddit. That gives an estimated 20% click-to-signup rate and $12.50 cost per signup. GA itself reports Direct / None, so this remains our inference rather than verified campaign attribution. We will verify attribution before spending again. We will also use a full seven-day schedule and target supported iOS versions. The current schedule was six days and 30 minutes, and its iOS 14+ setting was broader than the app's iOS 18 requirement.

The recovered [group-chat draft](hw8-ad-experiment/source_drafts/group_chat_draft_received_2026-11-30.md) contains a 10% signup hypothesis, a prediction of 10 signups and decision bars of PASS at 10 or more, FAIL at 5 or fewer and UNCLEAR at 6–9. The original message timestamp and pre-launch Git commit were not supplied. Using the team estimate of eight Reddit signup users, the result is UNCLEAR because eight falls within the original 6–9 interval. The estimated signup-per-click rate is above the 10% benchmark, but it does not conclusively verify the visitor-to-install-to-signup hypothesis. The signup count does not meet the 10-signup PASS threshold.

Our earlier forecast was 10,000 sessions × 1% conversion = 100 waitlist signups. It depended on distribution we had not secured. We now measure product accounts and core use and will rebuild forecasts from source-level results. We do not treat a new measurement as fulfillment of the old email goal.

## What changes next and why

We are shifting from buying broad reach to measuring relevant local acquisition. The next paid test needs a documented question, one audience, one angle and a numerical bar committed before launch. We will first check one real ad-to-account-to-card-open path and save the actual tracking evidence. We will not add more paid budget as part of this plan.

Website guest browsing lets people try a lookup before signing in. Saving and contributing require an account. We will test whether explaining those benefits makes people more willing to register. The currently distributed iPhone version retains its account requirement, so the web and iPhone entry flows need separate analysis.

## Weekly owners and distribution

These working allocations preserve the HW6 rotation. Planned outreach is not a claim of completed publication.

| Week | Lead / second owner | Planned work |
| --- | --- | --- |
| November 27–December 3 | Zheli Chen / Zhenni Yue | Finish the Reddit readout, one X post, one approved local-group update and relevant replies. |
| December 4–10 | Ziying Zhou / Ciarrah Wang | Share an actual product improvement and use the best measured local source. |
| December 11–17 | Siqi Jiang / Ziying Zhou | NYC travel use cases and one relevant placement request before the team presentation. |
| December 18 | Zhenni Yue / Zheli Chen | Demo Day sharing through existing channels using the actual release status. |

Each week the lead prepares the message and requests permission where needed. The second owner checks links, records evidence and answers replies. Zheli checks product facts and tracking.

| Channel | Audience, message and schedule | Measurement |
| --- | --- | --- |
| Local Facebook / neighborhood groups | People planning NYC outings. Ask permission, then aim for one useful post per week: “Out in NYC and unsure where you can use a restroom? Check reported hours, entry rules and amenities before walking over. Try one lookup and tell us what information is missing.” | Record exact group, rules, date, owner, permalink, tagged visits, signups and feedback. |
| X | NYC residents and visitors. Aim for two original posts and five relevant replies in a normal week, reduced to one post during Thanksgiving week. Explain one practical lookup rather than repeat promotion. | Use a separate tagged link per placement. Review replies and account-to-card-open completions after seven days. |
| Medium | Practical NYC guides. One useful guide or update in a normal week, with a distribution request to a relevant publication. Check venue details and promotional rules first. | Keep drafts separate from published posts. Log referral visits and signups from the actual article link. |
| Paid ads | Finish the existing readout before another launch. Use supported devices and confirm whether NYC communities deliver relevant local traffic. | Retain campaign settings, report dates/timezone, impressions, clicks, spend, installs, signups and attribution window. Unknown results stay unknown. |

## Posting record and email plan

Historical posts include the [October 16 X introduction](https://x.com/88boiwe0n/status/2111142704390496429) and [Medium article](https://medium.com/@zc2856/building-restroom-ready-making-a-restroom-pin-useful-f690320d261e). The team also reported sharing in New York&People and additional neighborhood groups. We still need their permanent links and dated results. The Reddit evidence is indexed in [HW8](hw8-ad-experiment/README.md).

Account creation does not subscribe someone to marketing email. Contact only testers who opted into testing messages. The manual plan is one setup response when requested and one feedback request about seven days later, skipping people who replied or opted out. The weekly owners prepare copy and Zheli checks product details. No new newsletter send or email automation is claimed.

## Tracking and weekly review

- Keep the existing GA4 property and web measurement ID `G-YJG2N05KY9`.
- A genuine new Apple/Google account emits `sign_up`. A returning login is `login`. The core action is opening a restroom card, `restroom_open`. Physical restroom use is not measured by that event.
- Use lowercase UTM keys and values on new website links, for example `https://nyc.imfinethanku.me/find/?utm_source=facebook&utm_medium=organic_social&utm_campaign=fivegirls_nyc_dec2026&utm_content=neighborhood_post_1`. Use `paid` for paid website links and separate `x`, `medium`, `referral` or `email` sources as appropriate.
- Before a paid launch, test the actual destination and account flow, check receipt in GA and save the dated evidence. An App Store install needs its own verified attribution path. Overall GA traffic and the [count API](https://nyc.imfinethanku.me/api/user-count) do not provide that attribution.
- Every Friday, review placements, tagged visits, signups, ordered signup-to-card-open completions, replies and spend. Record what changed and why in the weekly update. Keep QA activity separate.

See the [November 27 update, supplemented November 30](weekly_update_2026-11-27.md) for the current demand-plan change.
