# Weekly Update: SettleWise, December 4, 2026

*Covers two weeks, Nov 20 to Dec 4. There was no class on Nov 27 (Thanksgiving), so there's no Nov 27 update.*

## Accountability: what we did

**Build:** Three features this week, all aimed at getting a new renter to a useful comparison faster.

- **Save from more sites:** The Saving shortcut now works on **RentHop, Zillow and Facebook sublet groups**, not only StreetEasy. Zillow and Facebook pages are built differently, so the bookmarklet needed site-specific changes for them. We're still debugging these.
- **Simpler AI recommendation:** We cut down how the AI's trade-off summary is presented, so it's quicker to read.
- **Apartment recommendations:** SettleWise now recommends apartments.

These are new and still being polished (debugging and UI fixes are planned for this week), so we haven't tested them with users yet.

**Grow:** Our cold start plan (`hw9-ad-result-and-cold-start/cold-start-strategy.md`). All 4 of us DMed one person we know who is apartment hunting for January: 0 replies so far. We made 3 Reddit posts over two weeks, and moderators removed 1. Google Analytics shows 0 sessions from Reddit or DMs, so 0 signups from either. We didn't update our social media this period.

**Demand strategy:** We updated `demand_strategy.md` (section 0) with what happened in each channel and a decision for each. The Meta ad is **stopped** until the homepage is fixed. DMs **continue** with one follow-up and an offer to help in person. Reddit **changes** from posts to replies with the comparison written in the comment. The blog **continues** (5 posts live). Social media is **paused**. We changed it because the ad failed on the homepage and our posts and DMs brought no visits.

**Analyze:** The $100 Meta test ended Nov 26: 79,036 impressions, 370 link clicks (0.47%), $99.80 spent, 284 sessions, 1 signup. That's a **FAIL** against our pre-set bar. The biggest drop is on the landing page (284 visits → 11 signup clicks). Full write-up in section 9 of `hw8-ad-experiment/experiment_card.md`.

**Research:** We ran 2 more user tests after Nov 28.

## Planning: what we're doing next

**Build:** Backlog #1, rewrite the homepage's first screen so a visitor sees their own apartments side by side and ranked within 3 seconds. Also fix and test saving from Zillow and Facebook (backlog #4).

**Grow:** Follow up once on the 4 DMs. Write 3 helpful comparison replies on Reddit instead of posts. Keep the blog going. No paid ads until the new homepage is tested.

**Analyze:** Track the homepage change with the same funnel: visits → signup clicks → signups → comparisons, by UTM source.

**Research:** Test the new homepage and the new save sites with 5 strangers, without helping them.

## Current User Count

18 signups, 6 active, from `/api/metrics` on Dec 4 (team accounts excluded). That's up 1 since Nov 20: the one signup from the Meta ad.

## Issues and Blockers

- Nobody has replied to our DMs, and one Reddit post was removed. We haven't yet found a channel that brings strangers.
- Our homepage loses most visitors within seconds (the ad result), so more traffic won't help until it's fixed.
- It's the end of the semester, and the team has less time.
