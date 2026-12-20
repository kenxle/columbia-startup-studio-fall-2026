# Did the waitlist record a signup?

**AstraPath · Landing page tracking**

Our [November 11 check](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/75/files) showed [six active users in the preceding 30 minutes](ga4-realtime-nov11.png). [The event panel](ga4-sign-up-nov11.png) recorded ten page views and one `sign_up` marked as a key event. The first-user source card had no data. These screenshots establish the earlier setup only.

## December 19 follow-up

Two [live checks](utm-retest-dec19.md) each recorded a tagged visit, a waitlist signup and a click to open Milstein. [Google Tag Assistant](dec19-05-sent-hits.jpg) shows the events from the English repeat. We used a different QA campaign label for each check. The GA4 acquisition report is still needed to verify attribution.

## December 4 tagged test

The [experiment card](../experiment_card.md) used the homepage at `astrapath-indoornav.netlify.app`. All four parameters are lowercase.

| Source | Medium | Campaign | Content |
| --- | --- | --- | --- |
| meta | paid | pola_astrapath_ad_dec2026 | ad1 |

The [December 4 tracking commit](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/126/commits/4b4ea09ca776eae5c77a72dc8a2182c32b4dbb47) records a private-window visit, a waitlist signup and an `open_app` click. Our [weekly update](../../weekly_update_2026-12-04.md) records that Netlify saved the campaign label. We have the written test record but no Realtime capture showing the tagged visit and signup together.

## Which event counts?

The marketing site records `sign_up` with `method=waitlist` on the thank-you page. In the December 5 [web build](../webapp_signup_tracking_spec.md), Yining added a separate `sign_up` event with `method=anonymous_id` when the app first stores a browser ID. In a [December 18 local check](../../hw10-cold-start-and-analytics/verification.md), the app sent one event across two opens with the same browser ID. We count only a completed waitlist registration toward the experiment.

## Evidence for the tracking check

| Step on December 4 | Team test record | What the record establishes |
| --- | --- | --- |
| Open the UTM link | One private-window visit | The test used the intended campaign link. |
| Join the waitlist | One internal signup | The form stored the campaign label. |
| Click Open AstraPath | One recorded click | The team tested the handoff to the planner. |

We excluded the internal test from paid results. No screenshot of this specific sequence is available. The earlier November 11 images below document the original analytics setup.

![GA4 Realtime on November 11](ga4-realtime-nov11.png)

![GA4 signup event on November 11](ga4-sign-up-nov11.png)

The [browser identity check](../../hw10-cold-start-and-analytics/checks/browser-identity.txt) confirms why an automatic web-app signup cannot count toward the waitlist threshold.
