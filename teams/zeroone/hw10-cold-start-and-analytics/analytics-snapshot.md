# Callit Analytics Snapshot

Of the **51 accounts created since the November 13 redesign, 10 joined a room (19.6%)**. Once in a room, 6 of those 10 made a first pick. Getting a new account into a room is the first step we would improve.

## Four-step product funnel

This snapshot uses the Callit production database. It covers accounts created November 13–December 14, 2026, and was pulled December 14. These counts include team and test accounts.

| Step | Accounts | Conversion from previous step |
| --- | ---: | ---: |
| Signed up | 51 | — |
| Joined a room | 10 | 19.6% |
| Made a first pick | 6 | 60.0% |
| Made picks on at least two different days | 0 | 0.0% |

## Where we lose people and what we will test

**Where.** The largest drop by number of accounts was between signup and joining a room. Of the 51 accounts, 41 had not joined a room by the snapshot date.

**Why we think it happens.** A person who signs up without an invitation may not know which room to join or who to play with. That is a hypothesis to test, not a cause the database can establish.

**What we will do.** In the next friend-group test, we will share a direct invite into an existing room and count how many new accounts join a room and make a first pick. We will test guest Live Rooms separately because guests can pick before signing up. For that path, we will count how many guests join, make a first pick, and come back for the result. We will keep team and test activity out of the follow-up counts.

## GA4 evidence

Callit tracks with GA4, not Amplitude. We include a GA4 Funnel Exploration screenshot in place of an Amplitude Event Segmentation screenshot.

For November 16–December 13, the GA4 Acquisition Overview shows 225 active users and 215 new users. In the separate GA4 funnel, 162 users viewed a tracked landing page, 35 opened signup, 7 passed the email and password step, and 5 created an account. This covers the tracked email signup path on `call-it.app`, not all signups. The GA4 figures are not combined with the database funnel above.

[GA4 Acquisition Overview](screenshots/01-ga4-acquisition-overview.png) · [GA4 Funnel Exploration](screenshots/02-ga4-signup-funnel.png)
