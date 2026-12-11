# HW10 screenshot and evidence index

All images below are original captures. API exports are labeled separately and are not presented as screenshots from a product dashboard.

## GA4 Acquisition Overview

- [Native GA4 Acquisition Overview](ga4-acquisition-overview-2026-12-08.png), captured December 8, 2026 from property `559243633` (`nye-restroom`). The screenshot shows **November 10–December 7**, All Users: **129 active users**, **108 new users**, and Direct as the displayed first-user channel.
- This image proves the property is collecting data. **New users is not the `sign_up` account-creation metric.** Its all-platform, 28-day scope differs from the explicitly iOS-only December 1–7 critical-path cohort in the written analysis.
- The analysis's **40 → 28 → 15** comes from a genuine closed, ordered `runFunnelReport` request. The exact filters and responses are in [the raw GA evidence](../evidence/ga-aggregate-request-response-20261208.json); see [retrieval and coverage notes](../evidence/analytics-evidence-audit-20261208.md). The native web release does not emit `directions_open`, so it is excluded from that three-step comparison.

## Amplitude Event Segmentation

- [Amplitude Event Segmentation (website QA)](amplitude-event-segmentation-qa-2026-12-08.png), captured December 8 from the saved private chart [Restroom Ready - HW10 tracking check (QA)](https://app.amplitude.com/analytics/columbia-561336/chart/j5crthi2). The interface calls this **Segmentation (Legacy)**. It is shown in KPI view, measured as **Overall Uniques**, for **December 8–8, UTC**, event `restroom_open`, filter **`is_qa = True`**. The displayed count is **1**.
- This is one user-authorized, deliberate card opening through the live website using an existing account. Amplitude's live receipt and event properties confirmed ingestion at **20:17:52.576 UTC**, with `is_qa: true` and `page_path: /find/`. No new account, synthetic signup or physical visit was created or claimed. The browser's optional analytics choice was temporarily enabled and then restored to its original **off** state.
- The [identifier-free QA record](../evidence/amplitude-real-browser-qa-2026-12-08.json) preserves provenance, chart settings and the screenshot hash. The native region capture excludes the account header and chat; its content was not edited. The chart remains private, so its link requires account access.
- This screenshot proves **prospective website collection** works. Its one random-browser QA unique is not a new customer or the historical iOS funnel. The integration was published on December 8, and no historical GA cohort was recreated in Amplitude.

## Separate guest-workflow QA

The [anonymous guest search](../evidence/guest-hudson-search-2026-12-08.png) and [Hudson Park Library detail capture](../evidence/guest-hudson-detail-2026-12-08.png) are supporting cold-start desk checks. A fresh browser context searched and opened the card without signing in. Analytics requests were blocked for these checks, and this activity is not counted as a new customer, signup or physical visit. These images are not substitutes for either analytics-platform screenshot.
