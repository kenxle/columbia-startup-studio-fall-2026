# Part 1: Our ad result

Team Aditya (Gable): Michelle Mai, Lookman Mustapha, Sam Hearst

Reddit ad test from our experiment card: [`hw8-ad-experiment/experiment_card.md`](../hw8-ad-experiment/experiment_card.md), section 9.

Campaign tag: `utm_source=reddit`, `utm_medium=paid`, `utm_campaign=aditya_adtest_nov2026`

## 1. Numbers

| Measure | Result |
|---|---|
| Impressions | 8,676 |
| Clicks | 68 |
| Click rate | 0.78% |
| Spend | $81.27 of $100 |
| Cost per click | $1.20 |
| Signups | **0** |
| Cost per signup | Not defined (0 signups) |

Reddit totals are for Nov 22 to Nov 28, so the ad ran 7 days (planned Nov 20 to Nov 27).

**How we counted signups.** Two accounts carry our campaign tag. Both are our own test accounts, made on Nov 20, so we exclude them, as the card says. No one else with the tag made an account.

**Google Analytics cross-check (Nov 19 to Nov 28).** 86 sessions from Paid Social and 1 key event. This includes our own test visits, so we use the tagged accounts in Supabase as the signup count.

![Reddit dashboard totals](ad-result-screenshots/reddit_dashboard_totals_nov22-28.webp)

![Google Analytics traffic acquisition](ad-result-screenshots/ga4_traffic_acquisition_nov19-28.jpg)

## 2. Pass or fail

**FAIL.**

The bar, written before launch: PASS is 5 or more signups, FAIL is 2 or fewer, UNCLEAR is 3 or 4. We predicted 3. We got 0.

## What the numbers mean

We expected about 60 clicks and got 68, so people were willing to click. None of them made an account. The drop is between landing on gable.fit and signing up.

Our usability sessions point the same way: all 3 testers tried to sign in before they had an account, and 2 of 3 missed the search box.

One ad cannot tell us whether the message was also weak, because people did not get past the first page.

## 3. What's next

- We stopped spending on this ad.
- We are fixing the sign-up path and the search box first (backlog #1).
- Then we run the ad again. If people click and still do not sign up, we test a different promise, such as skipping the back-and-forth of messaging many people.
