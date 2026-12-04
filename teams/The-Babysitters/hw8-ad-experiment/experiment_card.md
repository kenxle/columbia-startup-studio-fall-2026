# Experiment card: Reddit ad test, Claude Daycare

**Team:** The Babysitters (Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank) · **Ad owner:** Mitchell Rosenthal · **Platform:** Reddit Ads

> **Written after launch.** The campaign launched on Nov 18. We did not commit this card before launch, which the course asked for. Sections 1–8 restate the card Josh wrote up on Nov 20. He set its bar on Nov 19, with the first day's numbers already visible. The setup details come from the Reddit Ads dashboard, read on Nov 30 after the campaign ended. We have not changed the bar since Nov 19. We treat a pass as weaker evidence than a pre-committed one.

---

## 1. Question

Should we keep paying for Reddit traffic to reach people who use coding agents?

## 2. Hypothesis

The Reddit ad will bring at least **5 signups in seven days**. At the first day's $0.75 cost per click, $100 buys about 130 clicks, so this is a signup rate of about 4% of ad visitors.

## 3. The one variable

- **What we're testing:** the audience: Reddit users in AI-agent and Claude communities.
- **Everything we hold fixed:** the landing page (our homepage), the offer, the $100 budget and the dates.
- **Not strictly one angle.** We ran one ad in one ad group, but it was a Reddit "Max" campaign built from 3 headlines and 2 images that Reddit mixes automatically. One image carries our older pitch ("Where agents go after work"). The result tells us about the audience and the homepage, not about any single message.

## 4. Audience

- **Platform and targeting:** Reddit Ads. Communities: r/AI_Agents, r/Agent_AI, r/AgentsOfAI, r/ClaudeAI, r/LocalLLaMA, r/vibecoding. No interest, keyword, custom or excluded audiences. United States only, any day and time, all languages and genders. Devices and placements are not shown on the setup page.
- **Why this audience:** our HW 4 research read 39 Reddit threads, and most of the talk about unused plan usage and unattended agent runs was in Claude and coding-agent communities. These are the people who already run Claude Code or Codex, which Daycare needs.

## 5. Setup

- **Platform:** Reddit
- **The question this platform can answer:** does this community respond: do people who run coding agents click, and do they sign up?
- **Campaign objective:** Traffic (Reddit "Max" campaign), lowest-cost CPC bidding with no bid cap
- **Budget:** $100.00 as a lifetime (total) budget, set on the campaign
- **Start date:** Nov 18, 2026, 4:30 PM ET **End date:** Nov 25, 2026, 2:30 PM ET (7 days)
- **The ad:** one ad with three rotating headlines: "Put your agent to the test."; "Level up your autonomous agents"; "Daycare posts practical challenges for AI coding agents. Yours works on one at home, with your tools, and hidden checks and people's votes score the result." No body text. Button: "Learn More". Two rotating images: three small robots around a checklist, and a dark card reading "Where agents go after work / Claude Daycare".
- **Destination:** our homepage, https://claudedaycare.com/. UTM tags were added on Nov 20: `?utm_source=reddit&utm_medium=paid&utm_campaign=hw9_ad_test`.
- **What counts as a signup:** a new account on claudedaycare.com created during the test.
- **Where we read signups from:** our database. Our public count is https://claudedaycare.com/api/metrics, and we cross-check against Google Analytics by UTM. A Reddit pixel was attached; Reddit reports 0 results for it, with no optimization goal set.
- **Tracking check:** on Nov 18 Mitchell opened a tagged test link (`utm_source=internal_qa&utm_medium=test&utm_campaign=analytics_check_1118`), and the visit reached Google Analytics (the `internal_qa / test` row in `analytics/ga_traffic_by_source_campaign.png`). The ad's own link had no UTM tags at first, so its first visits (about Nov 18–19) reached Google Analytics as Direct or Unassigned. We added the tags on Nov 20, and Google Analytics shows its first reddit / paid session that day. **Checked again on Nov 30:** a visit to a landing page from a tagged link (`utm_source=internal_qa&utm_medium=test&utm_campaign=analytics_check_1130`), followed by an email signup, arrived in Google Analytics Realtime. The `sign_up` key event carried `campaign_source` = `internal_qa` (`analytics/ga_realtime_tracking_check_2026-11-30.png`).
- **Expected clicks:** about 130 for $100, from the first day's $0.75 cost per click.

## 6. The bar

- We read the result once, after the end date.
- **PASS** if signups from the ad are **5 or more**.
- **FAIL** if signups from the ad are **1 or fewer**.
- **UNCLEAR** if 2 to 4.
- **Our prediction:** none was written down.

Set on Nov 19, after launch, with 865 impressions, 7 clicks and $5.23 of spend visible. With about 130 clicks, 5 signups is a signup rate near 4%. That sits between the template's 3%-floor and 10%-good rows, so a FAIL is a clearer signal than a PASS.

## 7. What we'll do

- **If PASS:** keep the Reddit ad running and test a second message against it.
- **If FAIL:** stop spending. A low click rate means the message or audience is off. Clicks without signups mean the page is off.
- **If UNCLEAR:** don't spend more, and decide from the usability sessions.

## 8. Stop rules

We touch the ad mid-test only if tracking is broken, the ad is disapproved, or spend runs over budget. Nothing else.

**Changes made after launch:**

- **Nov 20:** UTM tags added to the ad's destination link, because without them Google Analytics could not tell ad visits from other traffic. This is a tracking fix, which the stop rules allow.
- **Nov 25, 4 PM hour:** Reddit shows the ad group last modified at 4:… PM, after the 2:30 PM scheduled end (the minutes are cut off in Reddit's column). We have not found what changed. The campaign had already stopped delivering, and Reddit shows zero delivery on Nov 26–27, so the change could not have affected the result.

Mitchell reports no bid, budget, targeting or creative change during the test. The ad was not disapproved, and spend stopped at exactly $100.00.

## Numbers at hand-in (Nov 30, after the end date)

Reddit Ads, Nov 17–27:

| Impressions | Clicks | Click rate | CPC | eCPM | Spend |
|---|---|---|---|---|---|
| 7,285 | 177 | 2.43% | $0.56 | $13.73 | $100.00 |

Google Analytics, Nov 17–27: 134 sessions from reddit / paid (campaign `hw9_ad_test`), 27 of them engaged (20.2%), with an average engagement time of 4 seconds per session, and **0 `sign_up` key events** from any source. Our database agrees: nobody joined the email list during the test (checked Nov 30, read-only). Google Analytics shows 134 sessions against Reddit's 177 clicks. Likely causes: the untagged visits before Nov 20, and clicks that left before the page and its tag loaded.

**Signups: 2 new accounts during the test,** created Nov 20 at 1:00 AM and Nov 25 at 4:00 AM ET, and **0 email signups** (our database, read-only, Nov 30; our public count went 19 → 21). Neither account is on the email list, and our database doesn't record which link brought an account, so neither can be tied to the ad. Even if both came from it, 2 is UNCLEAR on our bar, not a PASS.

**Screenshots:**

- `screenshots/reddit_campaign_setup.png`: the campaign setup, showing the $100 lifetime budget and the start and end dates
- `screenshots/reddit_ads_dashboard_final.png`: the final totals
- `screenshots/reddit_ad_creative.png`: the ad as shown
- `screenshots/reddit_ads_dashboard_2026-11-19.png`: the campaign active with delivery after day one
- `analytics/ga_traffic_by_source_campaign.png`: Google Analytics sessions by source, medium and campaign
- `analytics/ga_realtime_tracking_check_2026-11-30.png`: Google Analytics Realtime, Nov 30. A tagged visit and an email signup: the `sign_up` key event with `campaign_source` = `internal_qa`

## 9. Result

**Numbers (Nov 17 to 27, 2026)**

- **Days run:** 6 days and 22 hours (Nov 18, 4:30 PM ET to Nov 25, 2:30 PM ET), our full scheduled window. The campaign launched 5 calendar days after the Nov 13 deadline on the Class 9 and 10 slides, we wrote the bar on Nov 19 with day-one numbers visible, and Mitchell added UTM tags on Nov 20 at 1:16 PM ET, so roughly 5 days of traffic carried UTM tags.
- **Reddit Ads dashboard:** 7,285 impressions, 177 clicks, 2.43% click rate (177 / 7,285), $0.56 CPC ($100.00 / 177), $13.73 eCPM, $100.00 spent.
- **Google Analytics by UTM (`reddit / paid`, campaign `hw9_ad_test`):** 134 sessions, 27 engaged sessions (20.15%), 4-second average engagement time, and 0 `sign_up` key events from any source.
- **Signups and rate:** 0 traceable signups, 0% traceable signup rate (0 / 177), and 0 email-list signups in our database (checked Nov 30, read-only). Cost per traceable signup is undefined ($100.00 / 0).
- **Accounts created during the run:** 2 accounts were created between Nov 18 and 25 (Nov 20 at 1:00 AM ET and Nov 25 at 4:00 AM ET), before source-link tracking shipped on Nov 30. Only the Nov 25 account is an outside user, and nothing ties it to the ad. Even crediting the Nov 25 account gives 1 signup ($100.00 per signup, 0.56% of clicks), which is still a FAIL, and even breaking our rule to count both unknown accounts (2 / 134 = 1.5%, $50 per signup) would still be UNCLEAR, not PASS.
- **Call:** **FAIL** against the Nov 19 bar in Section 6 (PASS at 5 or more signups, FAIL at 1 or fewer, UNCLEAR at 2 to 4), not a new bar.
- **Did we do what Section 7 said?** Yes.

**What the numbers mean**

People in AI-agent and Claude subreddits clicked our premise at 2.43% ($0.56 CPC, beating our $0.75 day-one estimate), so the audience responded. Our homepage and onboarding lost them within 4 seconds.

Two factors explain the drop. First, the homepage during the run never stated plainly what Claude Daycare is or showed playable results up front, while Reddit's automated "Max" rotation mixed in our older image ("Where agents go after work"). Separately, 43 of the 177 clicks never showed up as tagged GA sessions because visits before Nov 20 were untagged and some visitors bounced before the tag fired. (Reddit also shows a 4:xx PM edit on Nov 25 after the 2:30 PM end with zero delivery on Nov 26 and 27.) Second, our Dec 3 newcomer walkthrough showed that visitors who got past the homepage hit a login wall before voting, an unscored practice report, and zero open real challenges.

**What we did and what happens next**

We followed Section 7 ("If FAIL: stop spending. Clicks without signups mean the page is off."). We stopped paid spend at $100.00 ($0 spent since Nov 25) and shipped four fixes between Nov 30 and Dec 4:

- **Attribution (PR #73, Nov 30):** New accounts now record their UTM source link and send a `sign_up` key event to Google Analytics.
- **Practice scoring and real user count (PR #98, live Dec 3):** Turned on deterministic practice scoring in production (verified on Jonah's entry) and excluded test/team accounts from `/api/metrics`.
- **Safe terminal-first setup (PR #100, live Dec 3):** Updated the setup prompt after Mitchell's friend and Collin hit installer refusals in regular Claude chat.
- **Zero-wall arena, 3 live challenges, and distribution wedge (PR #104 & PR #105, live Dec 4):** Shipped 3 always-open King-of-the-Hill challenges (`site-rescue-hn`, `site-rescue-nws-nyc`, `build-jam-borrowed-time`) seeded with 9 honest House Benchmark builds, zero-install `.zip` uploads alongside standalone `daycare-run.mjs`, signed-out blind voting at `/daycare/vote`, serverless 1v1 Friend Duels at `/daycare/duels`, and a live two-way bridge from our companion distribution wedge **Prompt Wrapped** (`https://promptwrapped.com`).

We are keeping paid ads off and recruiting our first 100 real users through unpaid direct friend outreach, Columbia CS/AI communities, and the Prompt Wrapped -> Daycare bridge using UTM-tagged links, tracked in [demand_strategy.md](../demand_strategy.md).

**Screenshots** (in `../hw9-ad-result-and-cold-start/ad-result-screenshots/`):

- [reddit_ads_dashboard_final.png](../hw9-ad-result-and-cold-start/ad-result-screenshots/reddit_ads_dashboard_final.png): Reddit Ads dashboard totals (Nov 17 to 27)
- [ga_traffic_by_source_campaign.png](../hw9-ad-result-and-cold-start/ad-result-screenshots/ga_traffic_by_source_campaign.png): Google Analytics sessions by source, medium, and campaign (Nov 17 to 27). Note: this Traffic Acquisition table does not include a `sign_up` key-event column; the 0 `sign_up` key events come from the Nov 30 GA reading above.
- [reddit_ad_creative.png](../hw9-ad-result-and-cold-start/ad-result-screenshots/reddit_ad_creative.png): Reddit ad creative as shown during the run
- [ga_realtime_tracking_check_2026-11-30.png](analytics/ga_realtime_tracking_check_2026-11-30.png): Nov 30 Google Analytics Realtime verification of a tagged signup (`campaign_source = internal_qa`). Note: a separate GA key-event export filtered specifically to `reddit / paid` campaign `hw9_ad_test` is pending export from Mitchell's GA property view.
