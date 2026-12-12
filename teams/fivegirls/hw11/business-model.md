# HW11 — Restroom Ready business model and pricing

**Five Girls · Prepared December 8, 2026 · USD**<br>
[Website](https://nyc.imfinethanku.me/find/) · [Published iPhone app](https://apps.apple.com/us/app/restroom-ready/id6826010051)

Restroom Ready is complete and published, with basic restroom discovery available for free. Our current business work is to validate sponsorships: paying advertisers, advertising revenue, renewals and willingness to pay have not been established.

## 1. Business model card

| Question | Our answer |
| --- | --- |
| Who uses it? | NYC residents and visitors who need to find a restroom and understand its reported hours, entry conditions and route. |
| Who would pay? | A nearby café, food shop or other local business with a named owner or marketing decision-maker. The advertiser need not host a restroom. |
| What would they buy? | A clearly labeled sponsored map pin carrying a merchant-approved thumbnail or GIF, with a defined location, duration and aggregate reporting. |
| Which business model? | **Ads and sponsorship.** Consumers get free lookup; businesses could buy relevant local attention. |
| Why might it work? | A restroom search places someone near local businesses. That could create a useful advertising opportunity, but proximity and app usage alone do not prove incremental purchases. |
| One proposed price | **$25 per business location for a 30-day pilot.** This is a test price, not an existing contract or measured willingness to pay. |
| What must be validated? | Actual payment, relevant viewable delivery, merchant value, sales effort and renewal at the same price. |

The sponsored-pin product is not yet released. Sponsorship would not buy an accessibility claim, cleanliness rating or permission to enter a restroom. The commercial offer must remain visibly separate from factual listing information.

## 2. Pricing study

### Cost

We do not have a complete invoice record or a verified MAU denominator. These are the base-case **planning assumptions**, not current bills:

| Input | Assumption |
| --- | ---: |
| Shared infrastructure/tools | $100/month |
| Variable infrastructure | $0.02 per active user-month |
| Product and moderation work | 80 hours/month valued at $30/hour |
| Direct sponsor serving/support | $5 per sponsor-month |
| Future U.S. domestic-card processing benchmark | 2.9% + $0.30 per successful charge |

At an **illustrative 1,000 MAU**, infrastructure allocation is `(100 + 0.02 × 1,000) / 1,000 = $0.12` per active user-month. Including product/moderation labor gives `(100 + 20 + 80 × 30) / 1,000 = $2.52`. Acquisition, sales and sponsor-specific costs are additional. Unpaid team work reduces cash spending without eliminating its economic cost. The payment benchmark comes from [Stripe's published pricing](https://stripe.com/pricing); it does not mean we have integrated Stripe.

### Value

A prospective merchant's actual marketing spend, budget and willingness to pay remain **unknown** until documented interviews. Public ad prices below do not establish what our buyers currently spend.

For a performance-oriented buyer, suppose an incremental purchase contributes **$8** after variable costs and the merchant requires **1.5×** contribution on the $25 fee: **$37.50**. With assumed CTR of 1%, purchase conversion of 10% per click and incrementality of 50%, contribution per relevant impression is `0.01 × 0.10 × 0.50 × $8 = $0.004`. Delivering $37.50 would require **9,375 relevant viewable impressions**. An awareness-only buyer at an assumed $15 CPM would require about **1,667 impressions**. These are alternative value tests, not measured outcomes or promised delivery.

Our base inventory scenario gives `4 sessions × 1 slot × 60% viewability × 35% geographic relevance × 60% sellable = 0.504` qualified impressions per MAU-month. One performance-oriented sponsor would then need about **18,602 MAU**. Cumulative signups are not MAU or ad inventory. We should measure local demand and supply before selling this offer.

### Five alternatives

Primary sources were checked December 8, 2026. Publisher coverage figures are not independent accuracy checks, and public budgets are not guaranteed acquisition costs.

| Alternative | Published price/offer | Implication |
| --- | --- | --- |
| [Flush / Flush Pro](https://www.jrustonapps.com/apps/flush-toilet-finder) | Standard app is free; the separate [U.S. Pro app is $1.99](https://apps.apple.com/us/app/flush-toilet-finder-pro/id960457446), with an ad-free offer and Watch support. | Strong low-cost utility competition. Its consumer purchase price does not measure merchant ad demand. |
| [Toilet Finder](https://toiletfinder.net/) | Free consumer app; database licensing, usage mapping and white-label services by contact, without a public B2B quote. | Free discovery and institutional extensions already have competitors. No licensing price is invented here. |
| [Got2GoNYC](https://www.got2gonyc.com/about) | Freely shared map; the publisher reports 2,000+ bathrooms across five boroughs. | We need useful execution and information quality beyond another free map. |
| [Google Business Profile](https://support.google.com/business/answer/7039811) / [Maps advertising](https://support.google.com/google-ads/answer/16388390) | Business Profile is free; paid map formats use CPC or CPM depending on the campaign. No universal monthly pin price. | Merchants already have free visibility and established paid alternatives. |
| [Nextdoor](https://business.nextdoor.com/advertise-with-nextdoor-hg) | Free business-presence options; a small-business ad offer starts at $5/day. | A budget entry point, rather than a promise of results or proof they will buy our placement. |

We propose **$25 for 30 days** as a small initial commitment, with no automatic claim that it is sustainable. The cost and value calculations are reasons to test delivery and renewal before expanding.

## 3. CAC and LTV estimates

The paying customer here is the **advertiser**, not a free account. We have no paying cohorts from which to calculate measured advertiser CAC or LTV.

Assume 0.25 sales hours per contacted prospect, labor valued at $30/hour, a 10% paid close rate, and 0.75 onboarding hours per acquired sponsor. Include unsuccessful prospecting:

`Sales-only CAC = 0.25 × $30 / 10% + 0.75 × $30 = $97.50`

This excludes shared overhead and consumer acquisition. The earlier Reddit estimate of `$100 / 8 = $12.50` concerns uncertain consumer-signup attribution, so it cannot substitute for advertiser CAC. See the [original campaign result](https://github.com/imnotmomo/columbia-startup-studio-fall-2026/blob/f363813976e294504283ce5c1fcb3a21e9a1390e/teams/fivegirls/hw8-ad-experiment/experiment_card.md#9-result).

| Calculation | Result |
| --- | ---: |
| Processing: $25 × 2.9% + $0.30 | $1.025 |
| Monthly gross profit: $25 − $5 − $1.025 | $18.975 |
| Direct gross margin: $18.975 / $25 | 75.9% |
| Assumed monthly sponsor churn | 25% |
| Steady-state LTV: $18.975 / 25% | $75.90 |
| LTV / sales-only CAC: $75.90 / $97.50 | 0.78× |

Simple payback is `$97.50 / $18.975 = 5.14 months` **if retained**, ignoring churn. With the assumed churn, expected lifetime gross profit is **$21.60 below acquisition cost**, before common overhead and consumer acquisition. This scenario does not justify scaling. We would need evidence of lower selling effort, better renewal, greater merchant value or a different commercial offer. Real sponsor churn remains unknown. For free users, we should measure D1/D7/D30 return behavior rather than invent subscription churn.

The [editable 24-month scenario workbook](supporting/Restroom-Ready-Business-Case-2027-2028.xlsx) keeps assumptions separate from evidence, includes cash and fully loaded costs, and is saved on Base. Its [verification record](supporting/model-verification.json) documents recalculation and formula checks. Forecasts are scenarios, not a fundraising ask or earned revenue.

## 4. Optional real price test

First document named local decision-makers, their current alternatives/spending and the outcome they value. Show qualified prospects the same $25 offer and reporting definition. Conditional interest is not a sale. Begin a small paid pilot only when measured local inventory supports its agreed scope; record actual payment, valid delivery, sales/support effort, the merchant's outcome and renewal at the same price.

If merchants do not see value, or selling effort and churn exceed the available contribution, revise or stop the offer before increasing spend. No paid pilot or price-validation result is claimed here.

The supporting [28-slide business-case presentation](https://chatgpt.com/space/page_d17a83f17e788191b5a99cc031b5d163) covers the product, alternatives, sponsorship economics, pilot decisions and research appendices. It is saved as a native presentation; it is not an exported PowerPoint file.

## Submission reference

This follows [Class 11's HW11 instructions](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/classes/20261120_c11w11_fri_monetization-and-business-models/class-11-slides.html): business-model card, cost/value/3–5 alternatives, one price, CAC/LTV estimates and a weekly update. Testing the price is optional. The accompanying [weekly update](../weekly_update_2026-12-11.md) is explicitly dated as of December 8 rather than backdated to the original due date.
