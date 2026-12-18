---
read-when: A team is setting up or reading out its $100 ad test.
---

# Rednote Traffic Conversion and Registration Experiment

Fill this in **before** you spend a dollar. Commit it to your team folder, then launch. Don't edit sections 1 to 8 after launch. Section 9 is for the result.

The point of the card is that you decide what counts as a win before you see the data.

---

## 1. Question

One sentence, tied to a decision you'll make.

"Should we keep using paid RedNote posts to drive students in China who are considering U.S. undergraduate study directly to Aplovia’s Find Colleges page to acquire signups?"

## 2. Hypothesis

A claim with a number.

"At least 1% of visitors from our RedNote campaign who are considering U.S. undergraduate study and see our promise of helping students find the fit university using authentic, traceable data will create a free Aplovia account."

## 3. The one variable

- **What we're testing:** Whether Aplovia’s Find Colleges page addresses a real need for students in China who are considering U.S. undergraduate study, and whether visitors from RedNote find it useful enough to explore colleges and create a free account.
- **Everything we hold fixed:** We will use the same version of the Find Colleges page, with the same colleges, data fields, and field values throughout the experiment. We will also keep the promoted post and its message, destination URL, free-account offer, signup flow, audience targeting, RedNote placement settings, $100 total budget, and seven-day schedule fixed.

## 4. Audience

One audience.

- **Platform and targeting:** RedNote. We will use a Chinese-language post about choosing U.S. colleges to reach students in China who are considering applying to U.S. undergraduate programs.
- **Why this audience:** China has a well-established study-abroad market and was the second-largest source of international students in U.S. higher education in 2025–26, with 254,458 students. Within that market, we focus on students in China who are considering U.S. undergraduate study. They are deciding which colleges to explore and where to apply, which is the decision Aplovia’s Find Colleges tool is designed to support. Their use of the tool and subsequent signups will give us an early signal of demand in this market. 

## 5. Setup

- **Platform:** RedNote
- **The question this platform can answer:** Can a paid RedNote post bring students in China who are considering U.S. undergraduate study to Aplovia’s Find Colleges tool, and how many of those visitors go on to register?
- **Campaign objective:** Drive outbound traffic directly to Find Colleges. Track how visitors move from ad impressions and outbound clicks to product visits, school detail views, and signups. Use signup conversion rate and cost per signup to inform future RedNote spending.
- **Budget:** $100 as a lifetime (total) budget
- **Start date:** November 30th **End date:** December 7th (7 days)
- **What counts as a signup:** A successful new Aplovia account registration that triggers the GA4 sign_up key event.
- **Where we read signups from:** The Aplovia Website property in GA4. Read sign_up events attributed to xiaohongshu / paid_social and campaign aidi_hw8_xiaohongshu_product during the campaign window. At the same time, the database record serves as a secondary verification.
- **Tracking check:** we clicked through our own ad link and saw the visit and the signup arrive. **Yes**
- **Expected ad impressions** (the platform's estimate) — 10,000
- **Expected promoted post views** — 1,000
- **Expected clicks** — 100
- **Expected signups** — 5

## 6. The bar

Set these before launch.

- We read the result once, after the end date.
- **PASS** if signups are 6 or more.
- **FAIL** if signups are 3 or fewer.
- **UNCLEAR** if in between.
- **Our prediction:** 5 signups.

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

- **If PASS:** Keep RedNote as a candidate acquisition channel. In the next experiment, test a different destination page while keeping the audience and ad message fixed. Compare signup conversion and cost per signup with this Find Colleges campaign.
- **If FAIL:** Identify where the largest drop-off occurred. If few people click after seeing the ad, review the cover image and ad copy. If people click into the promoted post but few continue to Find Colleges, review whether the post addresses a problem students care about and whether Aplovia offers a useful solution. If visitors reach Find Colleges but rarely register, analyze how they use the tool and look for barriers that could discourage interested students from signing up, such as the visual design, the types of college data available, or how difficult the tool is to use.
- **If UNCLEAR:** Conduct research—such as distributing online surveys, holding interviews, consulting with college counselors at international high schools to further identify pain points, and performing usability tests—to explore new lines of discussion.

## 8. Stop rules

The only reasons to touch the ads mid-test: tracking is broken, the ad is disapproved, or spend is running over budget. Nothing else.

## 9. Result

The ads ran December 1–7, 2026, spanning seven calendar days and starting one day after the date in Section 5.

- RedNote reported **23,012 impressions** and **1,588 post reads**. The outbound link click count is pending.
- We spent **RMB 700 (about US$100)**, using an estimated exchange rate of RMB 7 per US$1.
- GA4 attributed **376 sessions** and **4 completed registrations** (`sign_up` key events) to `aidi_hw8_homepage_signup`. We spent **RMB 175 (about US$25) per signup**. 

![GA4 report showing four sign_up events for aidi_hw8_homepage_signup](../hw9-ad-result-and-cold-start/ad-result-screenshots/Google%20Analytics%20by%20UTM.png)

| Funnel step | Calculation | Rate |
| --- | --- | ---: |
| Ad impressions to post reads | 1,588 post reads ÷ 23,012 impressions | **6.90%** |
| Post reads to website sessions | 376 GA4 sessions ÷ 1,588 post reads | **23.68%** |
| Website sessions to registrations | 4 registrations ÷ 376 GA4 sessions | **1.06%** |

The ads generated 588 more post reads than we forecast. The read rate was **3.10 percentage points below** the 10.00% implied by our pre-launch estimates (1,000 reads ÷ 10,000 impressions). Comparing the RedNote and GA4 totals, we recorded roughly one tagged website session for every four post reads.

**Call — UNCLEAR.** Four registrations fall in the 4–5 range set in Section 6 before launch.

The signup rate needs to improve. We recorded one registration for every **94 website sessions**. Visitors can look up college data, a core feature, as guests. Some may find the information they came for without seeing a reason to create an account. That could explain part of the gap between visits and registrations.

**Next step.** Following Section 7, we’ll run a usability test with students considering U.S. undergraduate study. We’ll ask them to find a college they want to revisit and observe whether they try to save it. We’ll test explaining that an account lets them save schools to My College List at that point, and track college detail views, save attempts, signup starts, and completed registrations.
