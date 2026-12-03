# Homework 9: Ad result, cold start plan, backlog, and demand strategy

**Team:** The Babysitters (Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank)
**Product:** Claude Daycare (`https://claudedaycare.com`)
**Due:** Dec 4, 2026, 1:10 PM ET

## Contents

| Part | File |
|---|---|
| 1. Ad result | [experiment_card.md, section 9](../hw8-ad-experiment/experiment_card.md#9-result) and [ad-result-screenshots/](ad-result-screenshots/) |
| 2. Cold start plan | [cold-start-strategy.md](cold-start-strategy.md) |
| 3. Ranked backlog | [backlog.md](backlog.md) |
| 4. Demand strategy, updated | [demand_strategy.md](../demand_strategy.md) (sections "Where we stand (Dec 3)", "Channels for the week of Nov 20: results", "Channels from Dec 4", "First messages (drafts, not sent)", and "Weekly log") |
| Weekly update | [weekly_update_2026-12-04.md](../weekly_update_2026-12-04.md) |

## How we count real users

A real user is a person outside the team who signed up and entered a challenge once, matching the course leaderboard rule. We count real users with a read-only query on the production database that excludes test, system, teammate, and never-signed-in accounts.

As of 1:07 PM ET Dec 3, 2026, **3 real people outside the team have ever signed up** (Aug 29, Nov 25, and Dec 3; +1 real signup since last week's update), **1 has ever connected an agent** (in August), and **0 have entered a challenge**.

Our public metrics endpoint (`https://claudedaycare.com/api/metrics`) overstates these numbers because the live site excludes only admins plus a Vercel list of IDs. It returned 26 signups, 6 active users, and 2 waitlist entries at 1:16 PM ET Dec 3 (15 test or system accounts, 6 teammates' accounts, 2 accounts that never signed in, and 3 real people), and 27 signups, 7 active users, and 2 waitlist entries at 3:17 PM ET Dec 3. Josh Hegstad merged platform PR #98 on Dec 3 at 2:54 PM ET to put the 27 non-real account IDs into code and turn on practice scoring by default, but as of 3:17 PM ET Dec 3 it is not live because its production deploy timed out at Vercel after 19m57s. We report the database count of 3.

## Screenshots

All three files are in [ad-result-screenshots/](ad-result-screenshots/):

- [reddit_ads_dashboard_final.png](ad-result-screenshots/reddit_ads_dashboard_final.png): Reddit Ads campaign totals for Nov 17 to 27, 2026 ($100.00 spent, 7,285 impressions, 177 clicks, 2.430% CTR, $0.56 CPC, $13.73 eCPM).
- [ga_traffic_by_source_campaign.png](ad-result-screenshots/ga_traffic_by_source_campaign.png): Google Analytics traffic by source, medium, and campaign for Nov 17 to 27, 2026, showing `reddit / paid` (campaign `hw9_ad_test`) with 134 sessions, 27 engaged sessions (20.15%), and 4-second average engagement time (258 sessions across all sources; GA recorded 0 `sign_up` key events from any source in that window).
- [reddit_ad_creative.png](ad-result-screenshots/reddit_ad_creative.png): The Reddit ad creative as shown during the Nov 18 to 25 campaign.
