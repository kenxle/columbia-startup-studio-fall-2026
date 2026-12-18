# Aplovia Final Metrics Snapshot

**Team:** AIDI  
**Public Metrics API:** [https://aplovia.app/api/metrics](https://aplovia.app/api/metrics)  
**Snapshot date:** December 18, 2026

## 1. Final metrics

| Metric | Value | Data source | Definition and calculation |
| --- | ---: | --- | --- |
| Registered Users | 108 | Aplovia platform backend | The Django administration user list contains 109 accounts. Excluding one internal administrator account leaves 108 registered users. |
| Active Registered Users | 93 | Aplovia platform backend | Number of registered users who verified their email address and performed at least one tracked product action. |
| GA4 Active Users | 1,538 | Google Analytics 4 (GA4) | Distinct active users reported by GA4 for the selected reporting period. |
| Page Views | 5,051 | Google Analytics 4 (GA4) | Total page views reported in the Pages and screens report, including repeat views. |
| Social Media Impressions | 18,165 | RedNote (Xiaohongshu) Creator Analytics | Sum of the impressions reported for the 19 posts visible across the three creator analytics screenshots. |

### Platform user counting methodology

An active registered user must meet all three conditions by the snapshot date:

1. Complete account registration.
2. Verify their email address.
3. Perform at least one tracked product action, such as viewing a college detail page, searching for colleges, completing a form, or adding a college to their shortlist.

Each qualifying account is counted once. One internal administrator account was excluded from the platform user counts. Of the 108 registered users, 93 met the active registered user criteria.

The Django administration user list shows 109 total accounts before the administrator exclusion (109 − 1 = 108 registered users).

![Django administration user list showing 109 total accounts before the administrator exclusion](metrics-evidence/registered-users.jpg)

The GA4 Active Users metric represents activity across the tracked website, including visitors who have not registered. Platform registration and activation counts use internal account records.

## 2. GA4 evidence

The Pages and screens report shows 5,051 total views and 1,538 active users.

![GA4 Pages and screens report showing 5,051 views and 1,538 active users](metrics-evidence/ga4-views.png)

The GA4 overview displays the active user count rounded to 1.5K.

![GA4 overview showing 1.5K active users](metrics-evidence/ga4-active-users.png)

The screenshots were collected for the December 18 snapshot. The start date of the selected GA4 reporting period is not visible in the screenshots.

## 3. RedNote social media evidence

The total is calculated by summing the per-post impressions visible in the RedNote Creator Analytics screenshots.

| Evidence | Posts | Impressions |
| --- | ---: | ---: |
| [Creator Analytics screenshot 1](metrics-evidence/rednote-impressions-01.png) | 5 | 9,688 |
| [Creator Analytics screenshot 2](metrics-evidence/rednote-impressions-02.jpg) | 8 | 5,478 |
| [Creator Analytics screenshot 3](metrics-evidence/rednote-impressions-03.jpg) | 6 | 2,999 |
| **Total** | **19** | **18,165** |

![RedNote Creator Analytics screenshot 1](metrics-evidence/rednote-impressions-01.png)

![RedNote Creator Analytics screenshot 2](metrics-evidence/rednote-impressions-02.jpg)

![RedNote Creator Analytics screenshot 3](metrics-evidence/rednote-impressions-03.jpg)
