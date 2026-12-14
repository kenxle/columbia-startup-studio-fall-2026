---
read-when: A team is setting up or reading out its $100 ad test.
---

# Experiment Card Template

Fill this in **before** you spend a dollar. Commit it to your team folder, then launch. Don't edit sections 1 to 8 after launch. Section 9 is for the result.

The point of the card is that you decide what counts as a win before you see the data.

---

## 1. Question

One sentence, tied to a decision you'll make.

"Should we continue using Reddit ads to attract NYC residents and visitors to Restroom Ready? ?"

## 2. Hypothesis

A claim with a number.

"At least 10% of visitors from [reddit] who see [our thumbnail ads] will [download and sign up]."

## 3. The one variable

- **What we're testing:** (the ads and promises is attractive to users)
- **Everything we hold fixed:** (page, offer, audience, budget, dates, placements)

## 4. Audience

One audience.

- **Platform and targeting:** reddit and nyc subreddits
- **Why this audience: after done some research we believe platform like applovin and tiktok is not our best options, reddits is the largest online community that has been 精细划分到纽约市的每一个部分 and we believe the paid best option will be reddit **

## 5. Setup

- **Platform:**Reddit
- **The question this platform can answer:** (Meta: do visitors sign up? Google: do people search for this, and in what words? Reddit: does this community respond?)
- **Campaign objective:**
- **Budget:** $100 as a lifetime (total) budget
- **Start date:** nov22 **End date:** now 28 (7 days)
- **What counts as a signup: signup in google or apple**
- **Where we read signups from:** (firebase and google analytics)
- **Tracking check:** No
- **Expected clicks** (the platform's estimate): 12

## 6. The bar

Set these before launch.

- We read the result once, after the end date.
- **PASS** if signups are 10 or more.
- **FAIL** if signups are 5 or fewer.
- **UNCLEAR** if in between.
- **Our prediction:** 10 signups.

**Picking your numbers.** Find the row with your expected clicks. "Floor" is a signup rate that would mean the page isn't working; "good" is one that would mean it is. Each bar keeps the chance of a wrong call to about 1 in 20.

| Floor vs. good | Clicks | PASS at | FAIL at | UNCLEAR |
|---|---|---|---|---|
| 2% vs. 8% | 100 | 6 or more | 3 or fewer | 4 to 5 |
| 2% vs. 8% | 140 | 7 or more | 5 or fewer | 6 |
| 2% vs. 8% | 166 | 8 or more | 7 or fewer | none |
| 3% vs. 10% | 100 | 7 or more | 4 or fewer | 5 to 6 |
| 3% vs. 10% | 140 | 9 or more | 7 or fewer | 8 |
| 3% vs. 10% | 166 | 10 or more | 9 or fewer | none |

Pick a floor and a good rate that are far apart. With about 166 clicks, $100 can't settle whether your page converts 5% or 10%.

## 7. What we'll do

- **If PASS:** means our promises and thumbnails actually attract the user on their first impression, we will expand these results to other platform
- **If FAIL:** our promises is not attractive to them, we will research strategy and change a way to advertise our product
- **If UNCLEAR:** checkout audiences to see what went wrong, and decide the next step

## 8. Stop rules

The only reasons to touch the ads mid-test: tracking is broken, the ad is disapproved, or spend is running over budget. Nothing else.

## 9. Result

Fill in after the end date.

- **Impressions:** ___ **Clicks:** ___ **Click rate:** ___%
- **Signups:** ___ **Signup rate:** ___%
- **Spend:** $___ **Cost per signup:** $___
- **Call:** PASS / FAIL / UNCLEAR
- **Did we do what section 7 said?**
