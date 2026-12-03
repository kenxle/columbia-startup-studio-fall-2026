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

- **Impressions:** 7,285 **Clicks:** 177 **Click rate:** 2.43%
- **Signups:** 0 traceable **Signup rate:** 0%
- **Spend:** $100.00 **Cost per signup:** None, because there were no signups
- **Call:** FAIL
- **Did we do what section 7 said?** Yes.

The ad ran the full 7 days (Nov 18 to 25), but launched 5 days after the course's Nov 13 launch date. We set the bar on Nov 19 with the first day's numbers visible and added UTM tags only on Nov 20.

We call FAIL against our Nov 19 bar (PASS 5+, FAIL 1 or fewer), not a new bar, because $100.00 bought 0 traceable signups (0 `sign_up` events, 0 email-list signups). Two accounts were created during the run before we recorded which link brought them: Nov 20 is a test or team account, and Nov 25 is a real person with nothing tying them to the ad. Counting Nov 25 gives 1, still FAIL.

People in these communities click, but the homepage lost them within seconds. Our 177 clicks beat the 130 expected ($0.56 CPC), yet 134 tagged Reddit sessions in Google Analytics had 27 engaged (20.15%) and a 4-second average engagement time. The old headline ("Put your agent to the test.") never named the product. Today, anyone who signs up finds nothing to do after the practice challenge: the entry gets no score and no challenge is open.

We followed section 7: we stopped paid spend and spent the week on the page and path to a first entry. To answer the 4-second visits, we changed the headline to "Challenges for Claude Code or Codex" with practice time (about 10 minutes) and requirements on the first screen. We also shipped one start button, a three-step setup, a simpler hub until first entry, "Send to my computer" for phones, Google sign-in naming Claude Daycare (not our database host), plus link and `sign_up` tracking.

Screenshots, in `../hw9-ad-result-and-cold-start/ad-result-screenshots/`: [reddit_ads_dashboard_final.png](../hw9-ad-result-and-cold-start/ad-result-screenshots/reddit_ads_dashboard_final.png) and [ga_traffic_by_source_campaign.png](../hw9-ad-result-and-cold-start/ad-result-screenshots/ga_traffic_by_source_campaign.png).
