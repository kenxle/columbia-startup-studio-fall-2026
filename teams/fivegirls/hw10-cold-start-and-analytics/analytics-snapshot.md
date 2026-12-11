# HW10 — Restroom Ready analytics snapshot

**Five Girls · Prepared December 8, 2026**<br>
**Primary cohort:** iOS, December 1–7, the last seven complete GA reporting days. Property `559243633` uses `Etc/GMT+4` (fixed UTC−04), rather than New York's winter time. Results use GA's BLENDED reporting identity and may include team/test activity.

## Our critical path

We queried one **closed, ordered funnel**, allowing intervening events: `sign_up` → `restroom_open` → `directions_open`. Each later count is people from the preceding steps, rather than a ratio of unrelated event totals.

| Step | Users | Conversion from previous step | Users not reaching next step |
| --- | ---: | ---: | ---: |
| Created an account | 40 | — | 12 (30.0%) |
| Opened a restroom card | 28 | 70.0% | **13 (46.4%)** |
| Opened directions | 15 | 53.6% | — |

Overall, **15 of 40 users (37.5%)** reached directions. Opening a card is our activation action. Directions is a further intent signal: the iPhone event records an accepted Apple Maps handoff, not arrival, permission to enter or successful restroom use. Returning accounts whose signup falls outside this window are excluded by this funnel.

## Where is the biggest drop-off?

The largest measured loss is **card → directions: 13 of 28 users**, compared with 12 between signup and card opening. The difference is only one person. The broader October 10–December 8 iOS cohort also declines at that step (111 → 87 → 22), but includes partial December 8 and a different exposure window. Neither readout establishes causation.

## What might be causing it?

Our earlier usability work identified missing information and difficulty understanding contribution outcomes. The December 8 content audit still found incomplete hours and entry/route fields in five community listings. These gaps may make people hesitate after opening a card. Our anonymous desk check could open Hudson Park Library and see dated hours, but entry notes remained unreported. Another explanation is that people already know the route or read the address without using directions. We have not interviewed these 13 people, so we cannot label them failed visits.

## What will we do with these findings?

The app is complete and published. We completed the content audit, guest lookup check and analytics verification. Our decision is to use the existing moderator workflow to prioritize incoming corrections to hours and entry details, and compare the same funnel over the next complete reporting week while continuing outreach. Card opening remains our core activation action. We will report directions separately as an additional intent signal, since people can read an address without opening Maps.

Web assets do not currently emit `directions_open`, so a web zero is a **measurement gap**, not abandonment. The [GA request/response evidence](evidence/ga-aggregate-request-response-20261208.json) preserves exact filters, dates and counts. The [screenshot index](screenshots/README.md) separates the GA Acquisition Overview, prospective Amplitude evidence and controlled QA. The Amplitude Event Segmentation screenshot shows one real, consented existing-account website QA card opener on December 8 (`is_qa = true`), with the original opt-in choice restored afterward. It proves prospective collection and cannot backfill this historical cohort.
