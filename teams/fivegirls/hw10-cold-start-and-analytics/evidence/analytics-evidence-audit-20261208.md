# HW10 analytics evidence audit

This canonical evidence was freshly retrieved on December 8, 2026, directly into `/private/tmp` after the earlier Desktop copies became dataless. The earlier Desktop files and metadata were left unchanged. The raw file preserves the **new actual capture timestamps**, not the earlier 19:29 UTC timestamps. No production tracking events, user records, configuration, application code or remote files changed during retrieval.

## Primary completed-week critical path

Property `559243633` (`nye-restroom`). December 1-7 inclusive, with an explicit case-sensitive `platform = iOS` filter. Closed ordered steps: `sign_up`, then `restroom_open`, then `directions_open`. Intervening events are allowed. No additional step time limit is imposed. Signup and subsequent steps must occur within the selected report window. This is not an all-returning-user funnel.

| Step | GA funnel users | Conversion from prior step | Users lost before next step | Loss rate before next step |
| --- | ---: | ---: | ---: | ---: |
| Confirmed new account (`sign_up`) | 40 | - | 12 | 30.0% |
| Opened a restroom card (`restroom_open`) | 28 | 70.0% | 13 | 46.4% |
| Opened directions (`directions_open`) | 15 | 53.6% | - | - |

Overall completion is **37.5% (15/40)**. The largest measured next-step loss is card opening to directions, at 13 users. The two losses differ by only one user. Card readers can have other goals, and missing events can also reflect consent, collection or processing limits, so these figures motivate follow-up rather than prove a specific UX defect.

The fresh weekly response was captured at **2026-12-08T19:36:26.699Z** (2:36:26.699 PM EST). Reporting identity was **BLENDED** both before and after the reports. The property timezone is **`Etc/GMT+4`, fixed UTC-04:00**, which is one hour ahead of New York's EST in December. The December 1-7 window contains seven completed property-local days.

The exact request and full response are in `ga-aggregate-request-response-20261208.json`, report label `funnel_ios_dec1_dec7_completed_week`. The request, explicit filter, date range, dimension/metric headers, empty funnel metadata, quota objects, HTTP status and capture time are preserved. Authoritative total rows match the visualization totals. `ga-derived-aggregate-summary-20261208.json` contains derived rates and event distributions and links to the raw file by SHA-256.

Raw evidence SHA-256: `de01383ddf80267d4467571b7b3ce4c1dc91423a43e92b7ed8b42c7b28481a05`.

## Supplementary cumulative scope

October 10-December 8 includes partial December 8 and is a different cohort from the completed week.

| Scope | Signup | Card open | Directions | Signup to card | Card to directions | Overall |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Explicit iOS filter | 111 | 87 | 22 | 78.4% | 25.3% | 19.8% |
| All platforms, coverage-qualified | 119 | 94 | 22 | 79.0% | 23.4% | 18.5% |

All-platform breakdown: iOS 111 -> 87 -> 22, web 8 -> 7 -> 0. **Do not interpret web zero as abandonment.** Earlier inspected deployed web finder assets lack `directions_open` instrumentation. Use explicit iOS-only figures for the primary three-step funnel.

The independent full-period event report shows `directions_open` **37 events from 25 GA users**, all iOS. These independent event-user totals differ from the 22 users completing all three ordered steps. Do not replace sequential counts with ratios of independent event totals.

Directions event dates/counts in property time: November 6 (1), 11 (3), 12 (4), 13 (1), 18 (2), 20 (1), 28 (1), 29 (3), December 1 (1), 2 (17), 4 (1), 7 (2). Exact daily event and daily-user counts are in the raw response and derived summary. Daily distinct users must not be added as period-unique users.

## Directions definition and release boundary

Native source constructs an Apple Maps destination and calls `openInMaps` with walking directions. It logs `NativeAnalytics.track(.directionsOpen)` only when that call returns true. The typed event maps to `directions_open`. This means an accepted Maps handoff, not arrival or physical restroom use.

Sources inspected earlier on December 8:

- `nyc-restroom/ios/Restroom Ready/Views/PlaceDetailSheet.swift`, lines 1014-1023.
- `nyc-restroom/ios/Restroom Ready/Models/NativeAnalyticsEvent.swift`, line 144.
- Historical published implementation: https://github.com/imnotmomo/nyc-restroom/blob/767a008c3263c17275f0cc6b43c7459b9a78292c/ios/Restroom%20Ready/Views/PlaceDetailSheet.swift .
- `nyc-restroom/docs/features/native-major-analytics.md` documents the same event and physical-visit boundary.
- `nyc-restroom/docs/features/native-build29-distribution.json` records historical public TestFlight build 29 and byte-identical product source to build 28. It is not a current App Store binary audit, and public version 1.0 alone does not identify an installed build number.

Actual GA reports establish iOS event ingestion. No physical-device binary was inspected and no test action was created during this audit.

## Earlier deployed-web coverage observation

This section preserves an **earlier** observation at **2026-12-08T19:31:09.439818Z**, before the separately authorized Amplitude setup. It is not a new post-integration deployment check.

Service `restroom-ready` ran from `/srv/restroom-ready/current`, resolving to `/srv/restroom-ready/releases/20261119-guest-2e246dc7983b`. `scripts/serve.mjs` reads `dist/server/index.js`, a compiled worker containing encoded assets, with no separate uncompiled source tree. `GUEST_WEB_RELEASE.json` records source head `3584a68ac8308551934e66cfbcc5576f06a06311`, dirty source and individual source hashes. GitHub `webapp` source lags this deployed instrumentation.

A server-side read of `https://nyc.imfinethanku.me/find/` and its 14 unique referenced same-origin JavaScript assets found `directions_open` zero times, `restroom_open` twice and `amplitude` zero times. These reads do not execute tags or create pageview/events. This establishes an instrumentation gap for the web third step at that time, not a web conversion rate.

- HTML SHA-256: `f672e58555f38b54fb6fea0f62fdd149464d08e1ae457447586c12efde0fb887`.
- Finder: `https://nyc.imfinethanku.me/_next/static/chunks/app/find/page-9142dd606d0e489b.js`, SHA-256 `c6d40e53116e7d8961a9724a20305abe699d536a76a64a89fa2d8bdc79c839bf`.
- Analytics module: `https://nyc.imfinethanku.me/_next/static/chunks/604-fcd7e4f123844db0.js`, SHA-256 `3d23b7679267904e6eaecc053890c2508ee68c2a05ea90ba5ffa138daad32cd9`.
- Layout Analytics: `https://nyc.imfinethanku.me/_next/static/chunks/app/layout-c206030891be284e.js`, SHA-256 `d3d16feaac8dcbdbf985c460f834fbccf5a9e9a00c164753cd076cd33bca03e4`.

The inspected `restroomOpen` code emits `restroom_open` for a sanitized `/find/` route. None of those 14 assets includes the `directions_open` name. The `webapp` AGENTS file was read through the GitHub connector (`imnotmomo/nyc-restroom`, ref `webapp`, blob SHA `b0305405c9f94a1845285df1cadc0c4a0202aef5`). It requires private searches/coordinates to stay out of Analytics and automatic outbound-direction collection to remain disabled. No settings changed in this audit.

## Screenshots and limitations

The bounded prior evidence includes the historical GA Events/sign_up source-medium screenshot for November 22-28, captured November 30. It is not an Acquisition Overview screenshot. The raw acquisition-channel API report is supplementary data, not a native dashboard screenshot, and does not establish paid Reddit attribution. The earlier audit found no existing Amplitude Event Segmentation screenshot; new Amplitude setup is separate. Do not backfill historical GA events as if Amplitude collected them, or present a generated chart as native GA/Amplitude UI.

These are processed GA metrics with BLENDED identity. Team/test exclusions are not established. They are not verified people, exact Firebase account inventory, installs, retention, paying customers or physical visits. No sampling or thresholding indicator appears in the returned metadata, but that does not establish perfect collection or exact real-world counts. No individual identifiers, authorization headers or credentials are retained.

Official schema: https://developers.google.com/analytics/devguides/reporting/data/v1/rest/v1alpha/properties/runFunnelReport .
