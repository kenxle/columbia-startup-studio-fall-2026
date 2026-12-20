# Milstein build and test notes

**Team Pola · December 18 checks, replicated December 19, 2026**

## What changed in the product

Our [November 13 update](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/76/files) records Jiawen’s work on the TopoNavi routing engine, Yining’s web interface and Oleh’s mapping of two additional Barnard buildings. Jiawen and Yining also built the venue demos together. Yining authored the following app revisions.

| Date | AstraPath revision | What we checked |
| --- | --- | --- |
| November 30 | `0efd7f5` | The student iPhone build includes Faster and More accessible options and warnings about unchecked steps. |
| December 5 | `63d415b` | The deployment script stages the Milstein map, builds the student web app and enables GoatCounter. |
| December 5 | `e4fab7e` | The web build uses the marketing site's GA4 ID. A new browser identity sends `sign_up` with `method=anonymous_id`. |

## Usability sessions

Jiawen moderated [P1](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/teams/pola/hw7-usability-testing/sessions/session_1.md) on November 6 and [P2](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/teams/pola/hw7-usability-testing/sessions/session_2.md) on November 9. Oleh moderated [P3](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/teams/pola/hw7-usability-testing/sessions/session_3.md) on November 12. The [task analysis](analytics-snapshot.md) counts an on-screen preview separately from arrival. For the final task, we count only sessions marked “Yes” in the original notes. P1 received partial credit. P2 and P3 completed the task under different conditions. The December checks below used the map and application code.

## December 18 map check

We used the saved Milstein topology in `tests/fixtures/Milstein.topology.json` at `e4fab7e`. We followed each outgoing edge from the seventh-floor elevator hall, stayed on that floor and prevented a return through the lobby. We counted each numbered classroom once. The two sets had no overlap and covered all 15 rooms.

| First node after the elevator hall | First numbered room on the example path | Reachable rooms |
| --- | --- | --- |
| Outside Stairs B at Floor 7 | 701 on the way to 707 | 701–707 (7 rooms) |
| Outside the elevator lobby | 718 on the way to 708 | 708 and 713–719 (8 rooms) |

The entrance path passes the information desk, Room 118 and Room 113 before reaching the elevator hall. The map links floors 1 and 7 through `Milstein_Elevators`. We still need an on-site check of access, sightlines and posted signs. Until then we would keep the 708 invitation within a supervised walkthrough.

## December 18 event check

We ran `ensureAnonIdentity` from `src/analytics/identity.ts` locally with a recording function in place of the network call. A fresh storage record triggered one event. A repeat open using the same ID triggered zero additional events. Blocked storage also triggered zero. This tests application logic only.

## Measuring the next visit

On the Netlify site, use a closed funnel of distinct visitors in one reporting window. Start with a landing page view outside the thank-you page, then a waitlist `sign_up` on the thank-you page, then `open_app`. Exclude team tests and keep the sites separate. Divide each count by the immediately preceding count. A click confirms only the handoff to the planner.

For the Milstein test, record route preview, first preference choice, first hallway and arrival under one anonymous participant code. If someone picks the right exit but misses the room, revise the last landmark. If they leave the elevator in the wrong direction, revise the first instruction.

## December 19 replication

We repeated the two local checks against the December 5 application revision `e4fab7e0a96eca9fcb18eeac9aa0329fb37a04e8`. The source files matched that revision byte for byte.

- [Floor 7 paths](checks/milstein-floor7.txt) record each path from the elevator hall. The exit groups cover 15 distinct numbered classrooms. Paths to 707 and 708 have different first edges.
- [Browser identity test](checks/browser-identity.txt) records one event across a first and repeat open, and no additional event with storage blocked. The test captured calls locally without sending data to GA4.

These checks establish map connectivity and event behavior. They cannot establish who visited the building, what signs were visible or how many people used the app in production.

## December 19 live website checks

The [two connected runs](../hw8-ad-experiment/analytics/utm-retest-dec19.md) used separate labels and test addresses. Both sent website events to the Google measurement endpoint. The [English screenshot](../hw8-ad-experiment/analytics/dec19-05-sent-hits.jpg) shows the second run only.

| Ordered step | Runs reaching step | Share of prior step |
| --- | ---: | ---: |
| Homepage view with the QA campaign | 2 | — |
| Waitlist signup from home | 2 | 2/2 |
| Click to open Milstein | 2 | 2/2 |

We followed a prescribed path twice. These counts measure repeatability. Neither run enters the visitor funnel. A route preview would require a separate event inside the planner.

## How to measure first-route activation

For a future release, count each consenting installation once at its first eligible session. Exclude team devices. In the same session, count the installations that reach each step in order. Use the preceding count as the denominator. Keep the iOS and web cohorts separate.

| Proposed event | Trigger | Question |
| --- | --- | --- |
| `planner_opened` | The Milstein planner becomes usable. | How many visitors reached the planner? |
| `destination_selected` | The visitor selects an exact room match. | Did visitors locate a valid destination? |
| `route_previewed` | The full route and floor changes appear. | Did a usable preview load? |
| `navigation_started` | The visitor taps Start. | Did visitors choose to follow the route? |

Track preference choice separately. A person who accepts the default can still start a route. Evaluate actual arrival in the supervised walkthrough. A tap on Start cannot establish arrival.
