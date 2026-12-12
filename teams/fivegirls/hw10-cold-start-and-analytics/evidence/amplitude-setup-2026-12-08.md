# Prospective Amplitude website measurement

**Prepared December 8, 2026.** The website integration was published at **19:51 UTC (2:51 PM EST)** after review, with a separate optional choice on the current privacy page. The archived agreements and existing GA/backend contracts were preserved. No iPhone build was released for this setup.

## What is collected

The explicit analytics-only HTTP V2 adapter mirrors three existing, successful website events: `page_view`, genuine new-account `sign_up`, and deliberate `restroom_open`. It does not treat returning login as signup or directory preloading as opening a card. On first signup, the consent-gated page view can happen after signup, so we do not assume an ordered `page_view → sign_up` funnel.

Collection requires the existing signed-in, current-agreement context **and** the separate, initially unchecked Amplitude choice. It honors withdrawal and the browser's Global Privacy Control. Anonymous guest browsing remains available without opting in. This implementation therefore does not measure all website visitors.

Amplitude receives a random browser identifier and a small event-property allowlist. It does not receive account IDs, names, email, coordinates, restroom IDs, searches, passcodes or note text. No session replay or automatic click capture is installed. Opt-out and sign-out reset the identifier and pending events. This is a browser-level dataset, not a Firebase account count.

## Evidence boundaries

The [release verification](amplitude-website-release-2026-12-08.json) confirms that the public finder, privacy route and new scripts match the reviewed deployment. The [production regression check](amplitude-production-qa-2026-12-08.json) confirms guest access and the optional control; its analytics requests were blocked. Those engineering checks do not establish actual vendor ingestion.

## Real browser receipt and native chart

At **20:17:52.576 UTC on December 8**, a user-authorized check used the existing Google-linked account, temporarily enabled the separate Amplitude choice, and deliberately opened the **100% Playground** card at `/find/?analytics_qa=1`. No new account was created. Amplitude's native **Live Events Received** view showed `restroom_open`, and its event properties confirmed `is_qa: true`, `page_path: /find/` and integration version `web-amplitude-20261208.1`. The QA flag bypasses neither authentication nor consent.

The saved private **Segmentation (Legacy)** chart uses KPI view, **Overall Uniques**, **December 8–8, UTC**, with event `restroom_open` filtered to `is_qa = True`. It displays **1 unique QA browser**. The [original native chart capture](../screenshots/amplitude-event-segmentation-qa-2026-12-08.png) and [identifier-free QA record](amplitude-real-browser-qa-2026-12-08.json) preserve that evidence. This is setup validation rather than new-user growth, a signup, directions use or a physical visit.

After receipt was confirmed, the optional analytics choice was restored to its original **off** state. The chart remains in the user's private space; no public sharing was enabled. Account names, emails, random device IDs and internal Amplitude IDs are excluded from the homework evidence.

The historical December 1–7 iOS funnel remains sourced from GA. We do not backfill invented Amplitude events or use the new project to claim historical Reddit attribution.

[Amplitude HTTP V2 reference](https://amplitude.com/docs/apis/analytics/http-v2) · [Screenshot index](../screenshots/README.md)
