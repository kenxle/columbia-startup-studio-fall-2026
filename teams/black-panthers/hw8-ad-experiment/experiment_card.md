# Experiment Card: Plandit TikTok Ad Test

> **Written after launch.** Our campaign ran November 18 to 23, before HW8 and this card were
> posted. We flagged this to Professor St. Clair and Head TA Shrey on December 2. On December 4,
> Professor St. Clair told us we did not need to re-run the campaign and could build the card from
> the work we had already done.
>
> Sections 1 to 8 describe the test **as it actually ran**. They are not a prediction we committed to
> before spending. Wherever we did not decide something in advance, we say so. The bar in section 6
> was picked after we saw the data, so we also show that the call is the same under every row of
> the template's table.

---

## 1. Question

Should we keep paying for TikTok ads that send college students to our current plandit.app
homepage?

## 2. Hypothesis

We did not write a hypothesis down before launch. The one we were acting on:

At least 2% of college students who click a TikTok video about finally going to the places they
saved will join the Plandit waitlist.

## 3. The one variable

- **What we're testing:** whether our current homepage turns TikTok ad clicks into waitlist
  signups.
- **Everything we held fixed:** one ad (one organic TikTok post promoted as an ad), one landing
  page (`https://www.plandit.app/`), one ad group with automatic targeting, $20 per day, November 18
  to 23. There was one ad and one page, so nothing was split-tested.

## 4. Audience

- **Platform and targeting:** TikTok, with automatic targeting (TikTok picks who sees the ad). We
  did not set custom age, interest, or location targeting.
- **Why this audience:** Plandit starts from places students save on TikTok and Instagram. Our
  interviews and Reddit research showed that saving places is easy and the hard part is turning
  them into a real day out. TikTok is where that saving happens.

## 5. Setup

- **Platform:** TikTok. It is not one of the three listed platforms, but the assignment leaves the
  choice to each team. We chose it because it is where our users save the places Plandit plans
  around.
- **The question this platform can answer:** like Meta, TikTok buys enough clicks for $100 (136 in
  our case) to tell a page that converts poorly from one that converts well. So our question is
  "do visitors sign up?"
- **Campaign objective:** traffic to our website. TikTok optimized delivery for "engaged sessions".
- **Budget:** $100 total. It was set as a **$20 daily budget**, not a lifetime budget.
- **Start date:** November 18, 2026. **End date:** November 23, 2026. That is 6 calendar days, not
  the 7 the assignment asks for.
- **The ad:** a 1:03 vertical video from the Plandit App TikTok account. Caption: "POV: you finally
  go to all those places you saved on TikTok 😭 Plandit planned the whole day in 2 minutes."
- **What counts as a signup:** a `waitlist_signup` event in GA4. It fires when someone submits
  their email in the homepage waitlist form.
- **Where we read signups from:** GA4. We do not count TikTok's "conversions" column, which
  measures TikTok's engaged sessions, not signups.
- **Tracking check before launch:** No. Our ad link had **no UTMs**, and `waitlist_signup` was not
  marked as a key event. GA4 still credited the traffic to TikTok through the referrer
  (`tiktok.com / referral`). We fixed tracking on December 2; see `analytics/` and the README.
- **Expected clicks:** we did not record TikTok's estimate. The campaign delivered 136 clicks.

## 6. The bar

We did not set a bar before launch. Using the template's table, the row closest to what we got
(136 clicks) is 2% vs. 8% at 140 clicks:

- We read the result once, after the end date.
- **PASS** if signups are 7 or more.
- **FAIL** if signups are 5 or fewer.
- **UNCLEAR** if exactly 6.
- **Our prediction:** none recorded before launch.

Because the bar was picked after the fact, we checked it against every row in the table. Every
row's FAIL line is 3 or more signups, so any result at or below 3 is a FAIL whichever row we would
have picked in advance.

## 7. What we'll do

- **If PASS:** keep the same ad and page, and add UTMs so paid signups can be tracked by campaign.
- **If FAIL:** split the cause using the template's rule. A low click rate means the hook or the
  audience is off. Clicks with no signups means the page is off.
- **If UNCLEAR:** don't spend more; decide from interviews and usability tests.

## 8. Stop rules

The only reasons to touch the ad mid-test: tracking is broken, the ad is disapproved, or spend is
running over budget. TikTok Ads Manager shows one campaign, one ad group, and one ad for this
test.

## 9. Result

Read after the end date. Ad numbers come from TikTok Ads Manager. Sessions and signups come from
GA4, covering November 18 to 24. Screenshots are in `../hw9-ad-result-and-cold-start/ad-result-screenshots/`.

- **Days run:** 6 (November 18 to 23), not the 7 the template asks for.
- **Impressions:** 12,575 **Clicks:** 136 **Click rate:** 1.08%
- **Signups:** 0 **Signup rate:** 0% (0 of 136 clicks)
- **Spend:** $100.00 **Cost per signup:** none; $100 bought zero signups
- **Cost per click:** $0.74 **CPM:** $7.95
- **Signups by source:** the ad link had no UTMs, so GA4 groups this traffic by referrer, not by
  UTM campaign. `tiktok.com / referral` is the ad.
- **GA4 sessions from TikTok:** 130 (`tiktok.com / referral`). 24 were engaged sessions (18.5%),
  and the average engagement time was about 2 seconds.
- **Call: FAIL.**

**What the numbers say:** the click rate (1.08%) and cost per click ($0.74, close to the
assignment's Meta benchmark of about $0.60) show the hook reached students and got them to tap.
That fits the template's "clicks but no signups" case: **the page is off.** People landed and left
within seconds. The homepage waitlist form sits in the closing section of the page, below the
fold, and most TikTok visitors left before they would have reached it. The only waitlist signup
GA4 recorded that week came from our Linktree, not the ad.

TikTok reported 91 "conversions" at $1.10 each. Those are TikTok's engaged sessions, not signups,
and GA4 counted only 24 engaged sessions from TikTok. We are using GA4's number.

**Did we do what section 7 said?** Partly. We stopped paid spend after November 23 and did not
re-run it. Fixing the page is now ranked #1 in our HW9 backlog
(`../hw9-ad-result-and-cold-start/backlog.md`). Next we will fix the page before spending again:

1. Put the email signup at the top of the homepage, so a visitor who stays 2 seconds still sees
   it.
2. Make the first screen repeat the ad's promise: your saved places, planned into a day.
3. Add UTMs to every paid link (`utm_source=tiktok&utm_medium=paid&utm_campaign=...`) and keep
   `waitlist_signup` as a key event (done December 2).
4. Only then spend again, with this card's format committed before launch.

### What we would do differently

- Commit the card before spending, with a prediction and a bar.
- Use a $100 lifetime budget over 7 days instead of $20 per day.
- Click through our own ad link and sign up before launch, so a broken funnel shows up before the
  money is spent.
