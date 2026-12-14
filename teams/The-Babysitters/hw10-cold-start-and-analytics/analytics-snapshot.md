# Analytics snapshot: Claude Daycare

## What our $100 Reddit test told us

Our $100 Reddit ad ran Nov 18 to 25 in r/ClaudeAI, r/AI_Agents and r/vibecoding. It got 7,285 impressions and 177 clicks, which became 134 GA4 sessions averaging 4 seconds of engagement and 0 key events. None of our signups can be traced to the ad. Four seconds is too short to read what Daycare does, so most visitors left before seeing a single build.

## Our traffic, Nov 16 to Dec 13

![GA4 Acquisition Overview](screenshots/ga4-acquisition-overview.png)

GA4 counted 309 active users and 252 new users. New users came first from Paid Social (129), Direct (122) and Unassigned (1).

![GA4 Traffic acquisition](screenshots/ga4-traffic-acquisition.png)

339 sessions, of which 54 were engaged (15.9%), averaging 7 seconds. Direct brought 150 sessions averaging 10 seconds, and Reddit paid brought 134 averaging 4 seconds. All 13 key events came from sessions with no source: 6 "(not set)" and 7 "unassigned imported".

![GA4 Events](screenshots/ga4-events.png)

GA4 logged 13 `sign_up` events from 13 users, 3 `start_clicked` and 1 `signup_submitted`. `sign_up` counts both email-list signups and new accounts, so we report 13 events, not 13 accounts.

We track events in PostHog, not Amplitude, so this PostHog event breakdown stands in for Amplitude Event Segmentation.

![PostHog event breakdown](screenshots/posthog-event-breakdown.png)

PostHog, Daycare marketing site, Nov 16 to Dec 13: 293 page views, 2 `start_clicked` (both in the week of Nov 29), 1 `signup_submitted` and 1 `sign_up`. Page views peaked at 162 in the week of Nov 22, during the Reddit ad, and fell to 35 in the week of Dec 6.

## Our critical path

Leaving out team and test accounts, 32 people had signed up as of Dec 11, from our public leaderboard count. Our database snapshot on Dec 14 can't leave those accounts out at each step, so the funnel below counts every account that isn't an admin or owner, from launch to Dec 14. It may include up to 33 team and test accounts, and those may have paired and entered too.

| Step | Accounts | From the step above |
|---|---:|---:|
| 1. Account created | 66 | |
| 2. Device paired | 23 | 34.8% |
| 3. First entry submitted | 5 | 21.7% |

5 of 66 accounts (7.6%) got from sign-in to a submitted entry, and all 5 entries were confirmed. The count also includes people who only signed in to vote.

## Where is our biggest drop-off?

Before anyone signs in. GA4 saw 252 new users, 13 `sign_up` events and 3 `start_clicked` across the 28 days. PostHog counted 293 page views and 2 `start_clicked`. Reddit visitors left after 4 seconds.

Inside the app, the steepest step is from a paired device to a first entry: 18 of 23 accounts that paired never submitted.

## What do we think is causing it?

Visitors are asked to set up a coding agent before they see what Daycare does. Collin's first question on Dec 3 was "whats the point of this". Pairing doesn't fix that: someone with a connected agent still has to choose a challenge and spend 10 to 20 minutes of run time. We haven't tested either explanation yet.

## What will we do about it?

Test whether a vote on the homepage gets visitors to the reveal before any setup. We'll measure the share of homepage visitors who cast a vote and see which model built each site, then how many of them sign in. We set the bar before reading the result: the test passes if 8% of homepage visitors cast a vote. We'll run the same database snapshot again before Demo Day on Dec 18 and compare.
