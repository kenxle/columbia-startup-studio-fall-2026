# How we would reconcile paid signups

**Evidence status on December 19.** The [original tracking test](../../hw8-ad-experiment/analytics/README.md) is documented. We do not have final Meta totals or the GA4 report by campaign. The [experiment result](../../hw8-ad-experiment/experiment_card.md#9-result) remains unscored.

| Record | What we would count |
| --- | --- |
| Meta Ads Manager | Actual delivery dates, days with delivery, impressions, link clicks and amount spent for the campaign. |
| GA4 Traffic acquisition | On the same dates in New York time, filter **Session campaign** to `pola_astrapath_ad_dec2026`. Record sessions and waitlist `sign_up` events on the Netlify site. Exclude automatic web app identity events. |
| Netlify Forms | Count unique valid waitlist submissions with that campaign tag. Exclude internal tests and repeat submissions. Use this count to settle any discrepancy under section 5 of the card. |

The [two December 19 checks](../../hw8-ad-experiment/analytics/utm-retest-dec19.md) used `pola_astrapath_qa_20261219` and `pola_astrapath_qa_20261219_en`. A filter on `meta / paid` alone could pick up both tests in a longer reporting window. Match the full campaign name and dates.

The December 4 internal signup falls outside the planned December 5–12 interval. Subtract it only if it appears in the export. An unknown web referrer or an App Store download cannot fill a missing paid conversion.

## Reconciliation with available reports

| Source | Observed quantity | Treatment |
| --- | --- | --- |
| [December 4 internal check](../../hw8-ad-experiment/analytics/README.md) | One team registration | Exclude from the paid outcome. |
| [GoatCounter, December 5–18](../../hw10-cold-start-and-analytics/screenshots/goatcounter-dec05-18.jpg) | Seven visits with unknown referrers | No channel can receive credit. The report also extends past the planned campaign. |
| [App Store Connect, December 17 label](../../hw10-cold-start-and-analytics/screenshots/app-store-connect-dec17.png) | 112 first-time downloads and four redownloads | Report separately as iOS acquisition. |
| [December 19 signup event, English repeat](../../hw8-ad-experiment/analytics/dec19-03-waitlist.jpg) | One per run, two internal events in total | Exclude both test campaigns. |

The original forecast was five waitlist registrations. One automatic browser event counted in error at that level would change the decision from unclear to pass. We therefore require a valid waitlist submission before giving the campaign credit.
