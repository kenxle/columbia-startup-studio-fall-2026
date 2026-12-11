# Gable: analytics snapshot

Google Analytics 4, Nov 12 to Dec 10, 2026, on gable.fit.

## Our analytics are live

![GA4 Acquisition Overview](screenshots/ga4-acquisition-overview-2026-12-10.jpg)

![GA4 events](screenshots/ga4-events-2026-12-10.jpg)

We use Google Analytics 4. Gable does not have Amplitude installed, so there is no Amplitude screenshot.

218 active users. New users by channel: Direct 124, Paid Social (our Reddit ad) 80, Organic Social 7, Organic Search 6.

## Funnel

| Step | GA4 event | Users | Conversion from the step above |
|---|---|---|---|
| 1. Visited gable.fit | `session_start` | 218 | |
| 2. Sent a search in the chat box | `chat_request` | 52 | 24% |
| 3. Created an account (asked before results show) | `account_created` | 47 | 90% |

These are users per event over the same dates, not one group followed step by step. We don't yet track messaging a lister or joining a group chat.

Our database counts more than GA4: 59 confirmed accounts and 52 accounts that ran a search (gable.fit/api/metrics, Dec 10).

Reddit ad on its own (Nov 22 to 28): 8,676 impressions, 68 clicks, 0 signups, $81.27 spent.

## Analysis

### Where is our biggest drop-off?

Between visiting and sending a first search: 166 of 218 users (76%) never searched. After that first search, most people go on to make an account (47 of 52).

### What do we think is causing it?

Visitors have to type what they want before they see any listing, so someone who doesn't know us yet gets no reason to trust us first. Our Reddit visitors show this most: the ad brought 68 clicks and no accounts. In-person outreach did far better (54 signups by Dec 4), where people already had a reason to trust us. We have not tested this explanation.

### What will we do about it?

1. Lead the homepage with trust: "Sublets from your trusted network", posted by Columbia students.
2. Show real listings on the homepage, before anyone types. This needs more listings, so we keep setting them up by hand for students who already posted elsewhere.
3. Keep reaching people in person and through Columbia housing groups, not cold ads.
4. Track messages and group-chat joins, so the next funnel reaches the step that matters.

We will check the share of visitors who send a search again in two weeks. It is 24% now.
