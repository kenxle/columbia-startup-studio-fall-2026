# Game Night ad result evidence

Campaign: `paid_redesign_nov2026`. Source / medium: `instagram / paid_social`.

The GA4 reports use New York time and the November 14-21, 2026 date range. Campaign and daily signup reports were exported on November 30. The signup-step reports were exported on December 3.

## English screenshots

| File | What it shows |
| --- | --- |
| [Meta campaign totals](01-meta-campaign-totals.png) | Completed campaign, $100 lifetime budget, $99.78 spent, 4,181 impressions, and 204 link clicks |
| [Meta activity history](02-meta-review-history.png) | Approval and delivery starting November 14 at 12:03 p.m. EST |
| [GA4 campaign totals](03-ga4-campaign-totals.png) | Campaign and source / medium, 201 sessions, 28 engaged sessions, and 1 raw signup event |
| [GA4 daily signup events](04-ga4-campaign-daily.png) | The raw signup event by report date |
| [GA4 signup-page openings](05-ga4-open-signup-daily.png) | `open_signup` selected in the event-count column |
| [GA4 email/password continuations](06-ga4-begin-signup-daily.png) | `begin_sign_up` selected in the event-count column |

## Original GA4 exports

- [Campaign totals CSV](ga4-campaign-raw-nov14-21.csv)
- [Daily signup CSV](ga4-campaign-by-date-nov14-21.csv)
- [Campaign report PDF](ga4-campaign-raw-nov14-21.pdf)
- [Daily signup-page openings CSV](ga4-open-signup-by-date-nov14-21.csv)
- [Daily email/password continuations CSV](ga4-begin-signup-by-date-nov14-21.csv)

The native CSV header labels the selected metric `Event count`. Read each CSV with its matching screenshot to identify the selected event. All exports retain their original bytes.

The GA4 event counts include team activity. The one raw signup was the tracking test; Section 5 of the locked experiment card excludes it from the experiment result. The original raw count remains in the screenshots and exports.
