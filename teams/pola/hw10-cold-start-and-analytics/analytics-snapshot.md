# AstraPath Milstein | From a route preview to a room

**Team Pola · HW10 · December 19, 2026**  
[One-page snapshot](analytics-snapshot.pdf) · [Web event report](../hw8-ad-experiment/analytics/utm-retest-dec19.pdf) · [Measurement notes](verification.md)

**What counts as success?** A visitor steps out of the Milstein elevator and knows which way to turn. A download gets someone the map. A correct first turn tells us they can use it.

## Acquisition and sources

| App Store metric | Value |
| --- | ---: |
| Impressions | 477 |
| Product page views | 275 |
| First-time downloads | **112** |
| Redownloads | 4 |
| Daily average conversion rate reported by Apple | **38.9%** |

![AstraPath Milstein acquisition overview in App Store Connect, labeled December 17](screenshots/app-store-connect-dec17.png)

*The overview shows December 17 without a visible start date. Apple’s totals may include team downloads. The overview does not identify Meta referrals, first opens or completed routes.*

GoatCounter recorded [one visit from December 5–13](screenshots/goatcounter-dec05-13.jpg) and [seven from December 5–18](screenshots/goatcounter-dec05-18.jpg). Those windows overlap. All seven visits in the longer window had an unknown referrer. We cannot assign any of them to Meta or link them to iOS downloads.

## Evidence of live tracking

The [November 11 GA4 Realtime view](screenshots/ga4-realtime-nov11-tracking-check.png) shows six active users in 30 minutes. The [event panel](../hw8-ad-experiment/analytics/ga4-sign-up-nov11.png) shows one signup. The source card was empty, so we used [two December 19 checks](../hw8-ad-experiment/analytics/utm-retest-dec19.md) to see what the website sends as a visitor moves between pages.

| Browser event | Evidence from the English repeat | Interpretation |
| --- | --- | --- |
| [Page view](../hw8-ad-experiment/analytics/dec19-01-landing.jpg) | The homepage URL includes source, medium, campaign and content. | The browser received the tagged link. |
| [Waitlist signup](../hw8-ad-experiment/analytics/dec19-03-waitlist.jpg) | The confirmation event includes `method=waitlist` and the tagged referrer. | We can distinguish a waitlist submission from the planner’s automatic browser registration. |
| [Open app](../hw8-ad-experiment/analytics/dec19-04-milstein.jpg) | The link points to the Milstein web app. | One click records an attempt to open the planner. A route start remains unobserved. |

![Google Tag Assistant showing the second internal check](../hw8-ad-experiment/analytics/dec19-05-sent-hits.jpg)

**Reporting limits.** We used Apple and GoatCounter for acquisition counts and Google Tag Assistant for browser events. GA4 Acquisition Overview and Amplitude Event Segmentation were unavailable. The two internal checks establish what the site sent. They cannot establish external user counts, session attribution or a production conversion rate. We excluded them from the four steps below.

## Critical path in three observed sessions

The [November 6–12 session notes](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/76/files) follow the same three people through the task. We counted previews after retries and required a full “Yes” in the moderator’s record for completion.

| Task | People | From prior step | From start |
| --- | ---: | ---: | ---: |
| Joined the waitlist | 3 | — | 100% |
| Previewed the intended route | 3 | 100% | 100% |
| Explained the route before walking | 3 | 100% | 100% |
| Completed the assigned step-free task in full | 2 | 66.7% | 66.7% |

## Where did we lose someone?

The only decrease was at the last step. P1 initially missed the checkbox, then selected it and understood the revised route. The ten-minute limit expired before arrival. P2 selected the checkbox immediately and completed the task. P3’s example page already showed the elevator route to Northwest Corner 502 and offered no switch on the card. P3 completed the example without a physical walk. We cannot infer an arrival rate from those two completions.

**What might explain the difficulty?** An elevator on a map does not tell someone whether the whole route avoids stairs. The three sessions exposed separate problems with finding the control, knowing whether a preference took effect and following the route in the building. We cannot tell which one caused P1’s delay.

**What will we test?** The iPhone build shows **Faster** and **More accessible** together. We will explain when both choices use the same elevator and flag unchecked segments. Before testing [Room 708](cold-start-strategy.md), we will verify the signs at both exits. We will then give five new visitors the same device and task. Our targets are four finding the control and naming the elevator on the first try, four choosing the correct hallway first and all five arriving unaided.
