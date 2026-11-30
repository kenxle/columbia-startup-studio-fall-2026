# HW8 — Reddit ad experiment

**Team:** Five Girls · **Product:** Restroom Ready · **Prepared for submission:** November 30, 2026

This submission documents our November 22 Reddit campaign, the available tracking evidence and our updated [demand strategy](../demand_strategy.md). The revised CourseWorks header says Monday at 1:10 PM. The older November 13 date remains in the assignment body.

## Campaign and numbers

**App Promotion Campaign 2026-11-22 19:10:01 PST** sent people to our [App Store page](https://apps.apple.com/us/app/restroom-ready/id6826010051). Its campaign ID is `2641341364389663105`. The schedule was November 22 at 8:00 PM to November 28 at 8:30 PM PST, with a $100 lifetime budget.

| Reddit result, November 22–28 | Value |
| --- | ---: |
| Impressions | 7,607 |
| Clicks | 40 |
| Spend | $100.00 |
| CTR | 0.526% |
| Cost per click | $2.50 |
| eCPM | $13.15 |
| Reddit signup users, team estimate | 8 |
| Estimated click-to-signup rate | 20.0% |
| Estimated cost per signup | $12.50 |

The team reports Reddit Ads was the only active online outreach during November 22–28, after discontinuing other methods. On that basis, it estimates all eight GA signup users came from Reddit. The 20% rate and $12.50 cost use this assumption. GA itself labels all eight `(direct) / (none)`. See the [attribution record](analytics/team_attribution_estimate_received_2026-11-30.json).

The [Dashboard](screenshots/reddit_campaign_delivery_nov22-28_received_2026-11-30.png) and [dated trend](screenshots/reddit_campaign_delivery_trend_nov22-28_received_2026-11-30.png) show delivery and spend. Zheli confirmed that the selected row is this campaign. Its current status is Not delivering. The other row's 660 impressions are excluded.

## Submission contents

- [Experiment card](experiment_card.md): all nine template sections, with the setup and observed result. Sections 1–8 are edited from the recovered group-chat draft, with its original numerical hypothesis and decision bars preserved. The original message date and pre-launch Git commit remain unverified.
- [Reddit screenshots](screenshots/README.md): original settings, targeting, delivery and audience evidence, with checksums and report scope.
- [Analytics evidence](analytics/README.md): historical app/web activity, the nine-user cohort, and a directly verified `sign_up` report for November 22–28: eight events from eight users, all with first-user source `(direct) / (none)`. These reports do not establish Reddit-attributed conversions.
- [Original launch configuration](campaign_setup_2026-11-22.json): preserved as received, supplemented by the later screenshot manifests.
- [Living demand strategy](../demand_strategy.md) and [weekly update](../weekly_update_2026-11-27.md): what changed and the next actions.
- [Earlier November campaigns](previous_campaigns_2026-11-15_to_19.md): kept separate from this campaign.

## Departures from the brief

The team has supplied its group-chat draft, including the 10% hypothesis, 10-signup prediction and PASS/FAIL/UNCLEAR bars. The [original text and provenance](source_drafts/group_chat_draft_received_2026-11-30.json) are preserved. Its original message timestamp and pre-launch Git commit were not included, and no contemporaneous ad-link test visit plus signup screenshot with its campaign source has been supplied. A historical `sign_up` report is now verified: eight signup users for November 22–28, without Reddit attribution. The historical GA reports are included as supporting evidence, not replacements for that test. The schedule lasted six days and 30 minutes, rather than seven full days. The ad optimized for App Store installs, and the available screenshots do not verify its signup attribution. We separately report the team estimate of eight Reddit signup users, based on Reddit being the only active outreach channel. On that estimate, the result is UNCLEAR because eight falls within the original 6–9 interval. The 20% signup rate and $12.50 cost per signup remain estimates.

The campaign used U.S. targeting and iOS 14+, while the app requires iOS 18. These settings should be narrowed before a future test. This submission did not change the campaign.

Requirements: [instructor's experiment-card template](../../../resources/template_experiment-card.md) and [Class 9 homework slides](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/classes/20261106_c9w9_fri_get-users-and-analytics/class-9-slides.html).
