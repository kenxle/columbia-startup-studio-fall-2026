# AstraPath | $100 Meta campaign forecast

**Team Pola · HW8 planning supplement · December 19, 2026**  
[Original experiment card](experiment_card.md) · [HW9 scenario analysis](../hw9-ad-result-and-cold-start/scenario-analysis.md) · [Two-page report](meta-forecast-and-scenarios.pdf)

## Investment decision

**Keep the seven-day cap at $100 and test the mobile waitlist before committing funds.** Our original forecast of five registrations from 100 link clicks implies $20 per registration. That would leave the test one registration short of a pass. Two other teams bought more clicks for roughly the same budget, yet together they recorded just one eligible signup.

We prepared this forecast after the December 5–12 planning window. The [delivery record](screenshots/README.md) remains unverified. The forecasts below leave the original card and its thresholds intact.

## What the visitor sees

A Columbia student walks across Broadway to Barnard for a study session. The street map gets them to Milstein. They still need the right elevator and the first turn upstairs. Our [Instagram placement](creative/README.md) shows the entrance-to-Level-2 route on a phone. It makes the benefit visible before asking for an email.

The plan keeps one audience, one message and one homepage. Instagram and Facebook would reach adults aged 18–30 around Morningside Heights and the Columbia and Barnard campuses. The offer is indoor directions in a browser without an app download. The primary outcome is a distinct, eligible waitlist registration from the tagged link. Opening the planner is a secondary measure.

## What comparable campaigns delivered

The table uses the final seven-day figures reported by two teams that bought Meta traffic in US dollars and supplied link-click and campaign-session counts.

| Team and record | Spend | Impressions | Link clicks | Link CTR | Cost per click | GA4 sessions | Signups |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| [Jims · #95](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/95/files) | $99.80 | 79,036 | 370 | 0.47% | $0.27 | 284 | 1 |
| [ZeroOne · #105](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/105/files) | $99.78 | 4,181 | 204 | 4.88% | $0.49 | 201 | 0 |

[Jims’ final summary](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/93/files) confirms the one signup. The final card supersedes the earlier running totals. ZeroOne excluded a team test. Their products, registration flows and audience restrictions differ from ours. [5 PPL](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/123/files) reported HK$704.40 for 12 outbound clicks. We kept that case outside the calculation because both the currency and click definition differ.

## A budget forecast for Milstein

| Measure | Estimate for a full $100 run | Basis |
| --- | ---: | --- |
| Link clicks | 100 | Original plan, equivalent to $1.00 per link click |
| Impressions at the two observed click rates | 2,050 or 21,361 | Hold 100 clicks fixed. Divide by each team's unrounded click-through rate. |
| Tagged GA4 sessions | About 84 | 100 × 485 sessions / 574 link clicks |
| Eligible registrations at the pooled peer rate | 0.17 expected | 100 × 1 signup / 574 link clicks |
| Eligible registrations in our original forecast | 5 | 5% per link click at 100 clicks |
| Cost per signup at five registrations | $20.00 | $100 / 5 |
| Minimum passing count | 6 | At exactly six, cost per signup would be $16.67. |

**Interpretation.** The two impression estimates illustrate the effect of changing click rates. Actual delivery could fall outside this range. A session count measures visits, and one person may visit more than once. The fractional signup estimate is an average across hypothetical runs at the observed peer rate. It signals a material risk of zero registrations.

Five registrations per 100 clicks is 5% per click. With roughly 84 tagged sessions, those same five registrations would be about 6% per session. The card’s decision rule uses registration counts. The major uncertainty is whether someone who needs directions immediately will wait for an invitation. Before spending, show the route preview and the existing homepage to students on their phones. Ask what they expect after tapping **Sign up**. If they expect directions immediately, resolve that mismatch before a new run.

## Measurement rules

Use `utm_source=meta`, `utm_medium=paid`, `utm_campaign=pola_astrapath_ad_dec2026` and `utm_content=ad1` to identify the original plan. Keep any future run under a separate campaign tag and retain the dated plan. Compare GA4 waitlist registrations with deduplicated Netlify submissions under [section 5](experiment_card.md#5-setup). Exclude team activity, automatic browser IDs and Apple downloads. Leave the ad unchanged during a run except under the original stop rules.
