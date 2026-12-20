# AstraPath | Decisions after a $100 Meta test

**Team Pola · HW9 decision analysis · December 19, 2026**  
[HW8 forecast and peer sources](../hw8-ad-experiment/paid-acquisition-forecast.md) · [Two-page report](../hw8-ad-experiment/meta-forecast-and-scenarios.pdf) · [Actual evidence status](../hw8-ad-experiment/experiment_card.md#9-result)

**Recommendation.** Prioritize a department invitation while we verify the paid channel. Our original $100 forecast assumed five waitlist registrations. One additional eligible signup would meet the card's pass threshold. We have no verified paid totals for AstraPath, so the examples below do not change the experiment result.

## Scenario decisions at 100 link clicks

Each row assumes the full seven-day budget of $100. We apply the [original 100-click rule](../hw8-ad-experiment/experiment_card.md#6-the-bar) of 0–3 fail, 4–5 unclear and 6 or more pass. The card’s 6% visitor hypothesis and the five-signup forecast serve different purposes. The hypothesis sets a target. The forecast falls one signup short of the pass threshold at 100 clicks. A registration rate here means eligible registrations divided by link clicks.

| Scenario | Registrations | Rate | Cost per signup | Decision | Next action |
| --- | ---: | ---: | ---: | --- | --- |
| No eligible registrations | 0 | 0% | Undefined | Fail | Verify the tagged form and inspect whether the homepage loaded before changing the ad. |
| Lower planning rate | 2 | 2% | $50.00 | Fail | Test whether a visitor looking for a room expects immediate access after tapping Sign up. |
| Original prediction | 5 | 5% | $20.00 | Unclear | Hold spend and watch 5–8 students try the form on a phone. |
| First passing outcome | 6 | 6% | $16.67 | Pass | Invite registrants to try the Milstein route and record who starts it. |
| Higher planning rate | 8 | 8% | $12.50 | Pass | Repeat the same campus placement and check whether route starts persist. |

## How likely is a pass?

We model 100 independent clicks with a constant assumed probability of one eligible signup per click. The table gives the probability of each decision across repeated runs. An assumed 5% rate gives an average of five signups, but individual runs can finish in any band.

| Assumed probability per click | Fail, 0–3 | Unclear, 4–5 | Pass, 6+ |
| ---: | ---: | ---: | ---: |
| 2% | 85.9% | 12.6% | 1.5% |
| 5% | 25.8% | 35.8% | 38.4% |
| 6% | 14.3% | 29.8% | 55.9% |
| 8% | 3.7% | 14.3% | 82.0% |

Under the 5% assumption, **38.4%** of runs would reach six registrations. Even at 6%, the pass probability is **55.9%**. The rates are assumptions for planning. Repeated clicks from one person, missing tags and changes in audience mix limit how closely this model can describe a real campaign.

**Calculation.** For each signup count k from 0 to 100, compute `C(100,k) × p^k × (1−p)^(100−k)`. Sum the probabilities for the counts in each decision band. If a new campaign uses a different expected click count, select its rule before launch. Keep the original rule for the December plan.

## What to inspect before acting

1. **Did the landing page load?** Compare reported link clicks with campaign sessions. The two [peer reports](../hw8-ad-experiment/paid-acquisition-forecast.md) show 284 sessions for 370 clicks and 201 for 204. Check slow page loads, duplicate clicks and missing tags before attributing a difference to user intent.
2. **Did the visitor actually join?** One [browser identity event](../hw10-cold-start-and-analytics/verification.md) added to five valid forms could create a false pass. Reconcile the forms with the campaign in GA4. Exclude `method=anonymous_id`, the team's registration and duplicates.
3. **Did the route help?** A department host can put a [Room 708 link](../hw10-cold-start-and-analytics/cold-start-strategy.md) beside a room change. Give that link a separate tag. Compare starts per tagged session across the two sources and track first hallway choice and unaided arrival in a supervised walkthrough. Record host outreach time separately. This follow-up evaluates route use without changing the paid waitlist test.

The [Apple overview](../hw10-cold-start-and-analytics/analytics-snapshot.md) records 112 first-time downloads. It cannot establish which channel brought those people or whether they started a route. An unverified campaign remains unscored, even if the forecast includes a zero-registration scenario.
