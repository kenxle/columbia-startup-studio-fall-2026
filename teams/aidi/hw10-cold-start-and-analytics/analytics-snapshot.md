# Aplovia Analytics Snapshot

The [GA4 Acquisition overview](screenshots/ga4-acquisition-overview.png) shows about 1,500 active users from September 15 to December 13, 2026. The [GA4 Events screenshot](screenshots/ga4-events.png) shows approximately 3,500 `page_view` events and 5 `sign_up` events. GA4 records activity after users consent to analytics.

## Four funnels from the past seven days

Counts are active users. Each rate uses the preceding step in that funnel as its denominator.

| GA4 funnel | Users at each step | Step-to-step conversion |
| --- | --- | --- |
| [Full homepage path](screenshots/ga4-funnel-homepage.png) | Homepage (82) → Find Colleges (3) → College detail (1) → Registration page (0) → Sign-up (0) | 3.66%, 33.33%, 0%, — |
| [Find Colleges to sign-up](screenshots/ga4-funnel-find-colleges.png) | Find Colleges (94) → Registration page (12) → Sign-up (2) | 12.77%, 16.67% |
| [Find Colleges to college detail](screenshots/ga4-funnel-college-detail.png) | Find Colleges (21) → College detail (9) | 42.86% |
| [Homepage to sign-up](screenshots/ga4-funnel-homepage-registration.png) | Homepage (87) → Registration page (5) → Sign-up (2) | 5.75%, 40.00% |

**Where users drop off.** In the full homepage path, the largest loss was before Find Colleges (79 of 82 users, 96.34%). The search-to-detail funnel gives us a baseline for how often students who reach the directory open a school profile. Both sign-up funnels lost the most users before the registration page. Overall, 2.13% of the Find Colleges group registered. Of the seven mobile users in that funnel who opened registration, zero completed it. The mobile sample is small and gives us a flow to test.

**Likely cause.** Guests can search schools without an account. All three usability participants found the school profiles more credible once they saw the original sources. Visitors may get the information they came for before seeing a reason to register. [Usability testing notes](../hw7-usability-testing/usability_synthesis.md)

**Next changes.** Make the Find Colleges button more prominent on the homepage and measure against the 3.66% baseline. Then test a prompt that explains My College List when a guest tries to save a school. Watch students try registration on mobile and compare Find Colleges to registration-page conversion against the 12.77% baseline.

GA4 Events is included as event evidence. The assignment specifies Amplitude Event Segmentation, and acceptance of the GA4 substitute is unconfirmed.
