# HW10 — Cold start and analytics

**Five Girls · Restroom Ready · Prepared December 8, 2026**

Checked against the HW10 assignment brief. The app is complete and published. This submission documents the cold-start work, live analytics and decisions from the data.

| Requirement | Completed submission |
| --- | --- |
| Cold-start type | [Content / Supply](cold-start-strategy.md#1-what-is-our-cold-start-type) |
| Specific hard-side people | [Community contributors, grounded in five actual venue requests; Zheli supports moderation](cold-start-strategy.md#2-who-is-the-hard-side) |
| Primary and secondary strategies from class | [Content seeding and Single-player mode](cold-start-strategy.md#3-what-are-our-primary-and-secondary-strategies) |
| One completed action for each strategy this week | [December 8 content audit and anonymous guest lookup check](cold-start-strategy.md#4-what-did-we-do-this-week) |
| GA4 Acquisition Overview screenshot | [Original screenshot and scope](screenshots/README.md#ga4-acquisition-overview) |
| Amplitude Event Segmentation screenshot | [Original website QA screenshot and scope](screenshots/README.md#amplitude-event-segmentation) |
| Critical path with 3–5 steps and conversion rates | [Ordered three-step iOS funnel: 40 → 28 → 15](analytics-snapshot.md) |
| One-page analysis: biggest drop-off, possible cause and action | [Analytics snapshot](analytics-snapshot.md): prioritize reported hours/access corrections through existing moderation and monitor the same funnel |
| Weekly update | [December 11 update, reporting status as of December 8](../weekly_update_2026-12-11.md) |

The primary funnel covers iOS December 1–7. Its step conversions are 70.0% and 53.6%, with 37.5% overall completion. The raw GA request verifies a closed, ordered funnel. The Acquisition Overview screenshot has a separate 28-day, all-platform scope.

The Amplitude screenshot records one real, authorized website card-opening QA event (`is_qa = true`) on December 8, with the original analytics choice restored afterward. It proves live collection and is excluded from growth claims. No historical iOS cohort was recreated in Amplitude.

The cold-start actions are documented desk checks, with actual dates and evidence. Original records, aggregate responses and QA captures are preserved in [evidence](evidence/).
