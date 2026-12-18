# Metrics snapshot: Gable, Demo Day (Dec 18, 2026)

Taken Fri Dec 18, 2026 at 12:18 PM ET from our public endpoint, https://gable.fit/api/metrics:

```json
{"signups":116,"active_users":103,"waitlist":5,"page_views":0}
```

| Number | Value | What it counts |
|---|---|---|
| Active users | **103** | Distinct accounts that ran at least one search on Gable. This is our "real user" number. |
| Signups | 116 | Accounts created with a confirmed email. Sign-in has "Confirm email" off, so every new account counts as confirmed. |
| Waitlist | 5 | Distinct emails in the old pre-launch waitlist. All five are team test entries. |
| Page views | 0 | Not wired to Google Analytics, so the endpoint always returns 0. |

## How we counted

- The endpoint reads our Supabase database live (`public_metrics()`), with no caching and nothing typed in by hand. Source: `src/app/api/metrics/route.ts` and `supabase/search_events.sql` in sam-hearst/gable.
- A real user is an account that signed up and ran at least one search (the core action: describe a sublet and get matches).
- **Caveat:** the totals still include some team test accounts. We have not separated them out.
- The pitch decks were written when the count was 102 active users and 115 signups. The live endpoint moved to 103 and 116 by this snapshot.

## Context from Google Analytics (not part of the user count)

Property "Gable website", last 28 days (Nov 20 to Dec 17, 2026):

- 225 active users (visitors), 222 new users.
- Sessions by channel: Direct 171, Paid Social 95, Organic Search 11, Organic Social 7.
- Largest day: Mon Nov 30, with 41 active users. 37 accounts were created that day, all of which searched.
- Google Analytics counts anyone who loaded the site, so it is larger than our user count. It also misses visitors with ad blockers.

## Earlier checkpoints

- Dec 18, earlier the same day: 64 signups and 54 active users.
- Dec 18, later the same day: 115 signups and 102 active users.
