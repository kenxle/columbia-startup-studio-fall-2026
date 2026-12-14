# Analytics evidence

Two original GA screenshots were received November 30 and copied unchanged. Two additional screenshots were captured directly from the signed-in Events report on November 30. Receipt dates and live capture times are recorded separately.

| Evidence | Visible result | Scope |
| --- | --- | --- |
| [Reports snapshot](ga_reports_snapshot_nov02-29_received_2026-11-30.png) | 109 active users, 99 new GA users, 1m 36s average engagement, 3.6K events. `PlaceDetailSheet`: 337 views and 66 active users. | Property nye-restroom, All Users, November 2–29. New GA users are first visits/opens, not registered accounts. Event count is rounded. |
| [User activity by cohort](ga_cohort_nov22-28_received_2026-11-30.png) | November 22–28, Week 0: **9 users**, 100% baseline. | Device-based cohort across sources. The surrounding report covers November 2–29. No Reddit campaign filter or `sign_up` count is visible. |

The cohort screenshot can support the statement **“GA recorded a nine-user cohort for November 22–28.”** It cannot support **“Reddit generated nine signups.”** Week 0's 100% does not show later-week retention. The same screenshot's 98 Direct and 1 Organic Social new users describe the broader November 2–29 report, not the nine-user cohort.

[Snapshot metadata](ga_reports_snapshot_received_2026-11-30.json) and [cohort metadata](ga_cohort_received_2026-11-30.json) record the report scopes, image dimensions, original filenames and checksums.

## Verified signup collection, November 30

Opened **Reports → View user engagement & retention → Events**, set **November 22–28**, and searched for `sign_up`. GA shows **8 events from 8 total users**. Adding **First user source / medium** shows all eight under **`(direct) / (none)`**. This verifies historical signup collection during the report period. It does not identify eight Reddit-acquired signups or reproduce the required controlled pre-launch test.

- [Signup count screenshot](ga_sign_up_nov22-28_captured_2026-11-30.jpg).
- [Signup count with source](ga_signup_source_nov22-28_captured_2026-11-30.jpg), captured November 30 at 11:22 AM Pacific.
- [Capture metadata and checksums](ga_sign_up_verified_2026-11-30.json).

The eight signup users and the nine-user cohort are different measurements. Neither establishes an ad-attributed signup rate.

## Team attribution estimate

Zheli reported on November 30 that Reddit Ads was the only active online outreach channel during November 22–28 and that the other methods had been discontinued. The team therefore estimates that all eight signup users came from Reddit. Under that assumption, eight ÷ 40 clicks = **20.0% estimated click-to-signup rate**, and $100 ÷ eight = **$12.50 estimated cost per signup**.

These are team estimates, not the attribution displayed by GA. The observed GA source remains `(direct) / (none)`. The [separate estimate record](team_attribution_estimate_received_2026-11-30.json) preserves the user's statement, calculations and limitations without changing the original screenshots or raw measurements.

## Signup measurement and required test

The product's account event is `sign_up` for a genuine first-time Apple or Google account. Returning sign-in is `login`. Opening a restroom card is `restroom_open`, and activation is the ordered `sign_up` → `restroom_open` funnel. The [public aggregate API](https://nyc.imfinethanku.me/api/user-count) reports that overall processed funnel, not Reddit conversions.

The named `sign_up` report is now verified and saved. A contemporaneous ad-link test visit plus signup with its campaign source remains unproven, as does the key-event setting. The historical reports do not establish that controlled test. A test performed now must keep its actual date. The current ad points to Apple's App Store page, where our web GA tag cannot run, and its install-to-account attribution is unverified.

## Audience context

- [Current Reddit audience excerpts](reddit_audience_received_2026-11-30.md): community report covers November 16–22 only.
- [Earlier campaign audience report](reddit_audience_interests_2026-11-19.md): separate November 15–19 campaigns.

Definitions: [Google user metrics](https://support.google.com/analytics/answer/12253918), [cohort analysis](https://support.google.com/analytics/answer/9670133), [acquisition overview](https://support.google.com/analytics/answer/13410671) and [Realtime](https://support.google.com/analytics/answer/9271392).
