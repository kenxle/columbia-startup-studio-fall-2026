# UnlockDrill · Metrics snapshot

5 PPL · Demo Day, December 18, 2026

## Final user count

From our [leaderboard endpoint](https://oawqwpkazgkrgobgzeun.supabase.co/functions/v1/metrics), as of December 18, 2026, at 11:45 AM ET:

| Metric | Count |
| --- | ---: |
| Signed up | 108 |
| Active users | 42 |
| Page views | 555 |

## How we counted

- **Signed up (total user count):** the total number of unique users who have signed up, regardless of whether they have been active recently. Each unique email is counted once (case ignored) across our Supabase accounts and signup table, excluding team and test accounts.
- **Active users:** the endpoint reads our Supabase database to calculate this number. Anyone who has used our beta app at least once in the last 30 days counts as an active user.
- **Page views:** from Google Analytics, reported through the same endpoint.

## Key numbers in our deck

| What | Results | Source |
| --- | --- | --- |
| Usability tests, November 8–13 | 6 sessions; 4 of 6 stalled during setup, none stalled on the question. | Usability tests |
| Instagram ads, December 3–13 | 10,211 people reached, 12 clicks, 0 tracked signups; about US$90 (HK$704) spent. | Meta Ads Manager and GA4 |
| Organic social vs. ads (GA4) | 11 of 30 organic social visits engaged, compared with 0 of 14 from ads. | GA4, December 3–13 |
| Personal invites | 4 of 15 personal invites received a reply. | Our invite log |
