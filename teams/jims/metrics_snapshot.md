# SettleWise metrics snapshot: Demo Day, December 18, 2026

**Team JIMS** · Columbia Startup Studio, Fall 2026
**Snapshot taken:** Friday, December 18, 2026, 8:20 AM ET, from our metrics endpoint.

## Final user count

| Metric | Count |
|---|---:|
| **Users (signups)** | **34** |
| Active users | 7 |
| Activation rate | 21% (7 of 34) |

**Our user total equals our signups: 34.**

## How we counted

- **Source:** our metrics endpoint, [`/api/metrics`](https://settlewise-backend-production.up.railway.app/api/metrics), which our backend on Railway serves. At the time of the snapshot it returned `{"signups":34,"active_users":7,"waitlist":0,"page_views":0}`.
- **Users (signups):** the backend counts every account created with Google sign-in. These accounts, and their email addresses, are stored in our Firebase project. The emails of our team's own accounts and test accounts are on an exclusion list and are not counted. Each email counts once.
- **Active users:** signed-up users who have saved **at least 2 apartments**, which is enough to compare. The backend checks each user's saved apartments in our database (Firestore). This counts anyone who has ever reached 2 saved apartments, not only people active recently.
- **Not counted:** visitors who never created an account, and Google Analytics users. GA counts browsers that visited the site, not people with accounts.
- **Freshness:** the endpoint refreshes its counts at most every 5 minutes.

## Key numbers

### Growth over time

| Date | Signups | Active | Source |
|---|---:|---:|---|
| Nov 6 and Nov 13 | 0 tracked | n/a | Weekly updates (signups not yet tracked) |
| Nov 18 | 16 | n/a | `/api/metrics`, cited in our ad experiment card |
| Dec 4 | 18 | 6 | Class leaderboard (we reported 6; the endpoint showed 7) |
| Dec 17, evening | 28 | 7 | `/api/metrics` |
| **Dec 18, 8:20 AM** | **34** | **7** | `/api/metrics` |

Signups more than doubled since November 18 (16 to 34). Active users have stayed at 6 to 7 since December 4, so recent signups have not yet saved a second apartment.

### Meta ad test (Nov 19 to 26)

| Metric | Result |
|---|---:|
| Spend | $99.80 |
| Views | 79,292 |
| Viewers | 23,280 |
| Link clicks | 370 |
| Cost per link click | $0.27 |
| Signups attributed to the campaign | Not measurable from our data |

Clicks came in much higher than the 166 we planned for, at less than half the expected cost per click. We can't credit signups to the campaign from these data, so we can't call our 8% signup bar a pass or fail.

### Usability testing (November)

4 testers, and 1 of 4 reached the key value moment of comparing apartments. Adding a listing was the step that blocked testers most often.

## What these numbers tell us

People find and sign up for SettleWise. The drop is between signing up and saving a second apartment, and only about 1 in 5 users gets there. That is the step we are working on next.
