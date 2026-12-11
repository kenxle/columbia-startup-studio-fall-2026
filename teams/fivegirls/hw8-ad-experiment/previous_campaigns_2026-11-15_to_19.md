# Restroom Ready: Reddit Ads experiment record

**Team:** Five Girls  
**Updated:** November 19, 2026  
**Platform:** Reddit Ads

This record follows the instructor's nine-section template. It was prepared after both campaigns started. The original pre-launch card and commit have not yet been supplied, so Sections 1–8 below record what is known and what still needs to be recovered. They do not establish a pre-launch prediction or success threshold. If an original card exists, preserve its wording and history.

## 1. Question

The original pre-launch question has not been supplied.

For this readout, we need to decide whether Reddit Ads are worth using again to bring NYC residents and visitors to Restroom Ready. Audience reach alone cannot answer that question.

## 2. Hypothesis

The original numerical hypothesis has not been supplied. We will compare the results with the original prediction if it can be recovered, rather than choosing a target after seeing delivery.

## 3. The one variable

- **What was tested:** Original ad angle, creative and tested variable not yet supplied.
- **What was held fixed:** Destination page, offer, audience settings, placements and budgets not yet supplied.
- **Two campaign records:** The team confirmed actual campaign dates of November 15–17 and November 17–19. The supplied information does not establish a controlled comparison between them.

## 4. Audience

- **Platform:** Reddit Ads.
- **Product audience:** People who live in or travel to NYC and need to find a usable restroom.
- **Actual targeting settings:** Not supplied. The interest tables describe the audience served, rather than the targeting chosen before launch.
- **Available audience evidence:** Travel & Geography accounted for 20.7% of the first reported audience and 43.8% of the second. Entertainment was the largest listed interest in both. These shares do not establish signup intent or conversion.

The complete team-supplied tables are in [Reddit Ads audience interests](analytics/reddit_audience_interests_2026-11-19.md).

## 5. Setup

| Field | Campaign 1 | Campaign 2 |
| --- | --- | --- |
| Platform | Reddit Ads | Reddit Ads |
| Start/end dates, confirmed by team | November 15–17, 2026 | November 17–19, 2026 |
| Dashboard schedule screenshot | Not supplied | Not supplied |
| Campaign objective | Not supplied | Not supplied |
| Lifetime budget | Not supplied | Not supplied |
| Destination URL and lowercase UTMs | Not supplied | Not supplied |
| Expected clicks before launch | Not supplied | Not supplied |
| Pre-launch tracking check and screenshot | Not supplied | Not supplied |

**Signup definition for the current product:** A first-time account created through Apple or Google sign-in. A returning login and a TestFlight installation are not new account signups. Opening a restroom card is the separate core action.

**Measurement:** Read campaign delivery from Reddit Ads and attributed signup users from GA using the actual campaign UTMs and matching dates. The public API reports an overall closed `sign_up` → `restroom_open` funnel. It does not provide paid-campaign attribution.

The assignment calls for one $100 lifetime campaign over seven days, live by November 13. Both actual campaigns started after that deadline and each ran for fewer than seven days. Together they span November 15–19 and do not cover the required seven-day test. The budgets and whether both belonged to one experiment are still unknown. We will report these deviations rather than describe the setup as meeting the original requirements.

## 6. The bar

| Original measure | Recorded value |
| --- | --- |
| PASS threshold | Not supplied |
| FAIL threshold | Not supplied |
| UNCLEAR interval | Not supplied |
| Predicted signup count | Not supplied |
| Pre-launch commit | Not supplied |

No pass/fail judgment is recorded until the original bar and relevant results are available. A missing threshold is different from a result falling inside an agreed unclear interval.

## 7. What we'll do

The original actions for PASS, FAIL and UNCLEAR have not been supplied.

Our next step is to recover the settings and delivery totals, reconcile attributed signups in GA, then decide whether to repeat Reddit Ads or change the next experiment. We will not describe that decision as one committed before launch.

## 8. Stop rules

The assignment permits mid-test intervention for broken tracking, ad disapproval or spend exceeding the budget. The original campaign stop rules and any interventions have not been supplied. Any next experiment will record these before launch and keep the ad, page and audience fixed during its run.

## 9. Result

### Delivery and conversion

| Metric | Campaign 1: Nov 15–17 | Campaign 2: Nov 17–19 |
| --- | ---: | ---: |
| Impressions | Not supplied | Not supplied |
| Clicks | Not supplied | Not supplied |
| Click-through rate | Not calculable | Not calculable |
| Attributed signup users | Not supplied | Not supplied |
| Signup rate | Not calculable | Not calculable |
| Spend | Not supplied | Not supplied |
| Cost per signup | Not calculable | Not calculable |
| Call against original bar | Not assessable yet | Not assessable yet |

Calculate click-through rate as clicks / impressions, signup rate as attributed signup users / clicks, and cost per signup as spend / attributed signup users. Preserve the actual attribution basis and report dates. Do not replace an unknown value with zero.

### Available finding

Travel & Geography appears in both delivered audiences, with a larger reported share in the second. This is a reason to inspect the targeting and conversion breakdown, not evidence that Campaign 2 performed better. People can belong to multiple interests, so the reach rows cannot be summed into total reach or impressions.

Campaign 1's largest listed country segment was India at 893 reach, or 26.8%. Its listed communities include several technology communities. That raises a targeting-fit question for our NYC audience. We need the actual geographic settings and conversion data before judging whether the delivery brought relevant users. The country excerpt is incomplete and does not establish zero U.S. delivery.

### Decision and evidence still needed

The reports supplied so far cannot establish whether either campaign met its original goal. Before a final decision, add:

- The original card and commit, if they exist, without changing its pre-launch thresholds.
- Schedule screenshots, lifetime budgets, targeting, ad creative and destination links.
- Delivery totals and spend for each campaign.
- GA signup results by the actual campaign UTMs, with a screenshot and matching date range.
- The required tracking and Reddit Ads dashboard screenshots in `analytics/` and `screenshots/`.

No claim that the original Section 7 action was followed can be made from the interest reports alone.

Reference: [instructor's experiment-card template](../../../resources/template_experiment-card.md).
