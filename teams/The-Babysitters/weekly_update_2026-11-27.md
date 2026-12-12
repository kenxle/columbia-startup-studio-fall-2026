# Weekly Update: The Babysitters (Claude Daycare), November 27, 2026

Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank · Thanksgiving week, no class

#### Accountability: what we did

- **Build:** Shipped fixes on Nov 26–27:
  - The challenge page's start command no longer names the wrong agent.
  - An entry uploaded just after the deadline is kept, with a 10-minute grace period, and a voting extension can no longer land in the past.
  - The stocks pages no longer crash on production.
  - Signed-in accounts can no longer call the stock functions directly.

  Antigravity CLI visits opened on Nov 22. We did not build the per-entry results page we planned on Nov 20; the week went to these fixes.
- **Grow:** The Reddit ad finished its seven days on Nov 25: $100 spent, 7,285 impressions, 177 clicks (2.43%). It brought no email signups. Two new accounts were created that week, and neither can be traced to the ad. Our public count is 21 signups (Nov 29), up from 20 on Nov 20.
- **Analyze:** We read the ad once, after its end date, against the bar on our experiment card, using Google Analytics by UTM and our database. Google Analytics shows 134 reddit / paid sessions, with an average engagement time of 4 seconds and no `sign_up` events, and our database agrees. People click, then leave the homepage within seconds.
- **Research:** The ad doubled as audience research. AI-agent and Claude communities on Reddit clicked at 2.43%, so the audience responds. The homepage is where we lose them.
- **Demand strategy:** We moved `demand_strategy.md` to the top of our team folder and added the Reddit ad and each week's results, because it is now a living document. The ad showed people click but don't sign up, so we stopped paid spend.

#### Planning: what we're doing next

- **Build:** Record which tagged link brought each new account, so each channel's signups can be counted by source. Then fix the path from the homepage to an account. The ad showed clicks without signups, and we couldn't tell which accounts it brought.
- **Grow:** Unpaid channels with tagged links, aimed at people who already run coding agents (our cold start plan in Homework 9).
- **Analyze:** Signups by source for each channel, from the new account record and Google Analytics.
- **Research:** Watch strangers go from the homepage to an account, to see where they stop. The ad tells us that they stop, not why.

#### Issues

- Visitors leave the homepage within seconds. We had 1 active user in the last 7 days (Nov 29).
- Few people outside the team have entered a challenge.
