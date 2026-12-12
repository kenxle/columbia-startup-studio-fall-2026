# HW8: First Ad Campaign, Run as an Experiment (Black Panthers / Plandit)

## Timing note

We launched our TikTok campaign on November 18, before HW8 and the experiment card were posted, so
it was not set up in the HW8 format. We raised this with Professor St. Clair and Head TA Shrey on
December 2. On December 4, Professor St. Clair said we did not need to re-run the campaign and could
build the card from the work we had already done. This folder does that, and it says plainly where
the campaign did not meet the HW8 setup.

## Campaign at a glance

| | |
|---|---|
| Platform | TikTok |
| Dates | November 18 to 23, 2026 (ended) |
| Budget | $100 total, set as $20/day |
| Ad | One promoted TikTok post from the Plandit App account |
| Landing page | `https://www.plandit.app/` (no UTMs) |
| Targeting | Automatic |

## Numbers

| Metric | Value | Source |
|---|---|---|
| Impressions | 12,575 | TikTok Ads Manager |
| Clicks | 136 | TikTok Ads Manager |
| Click rate | 1.08% | TikTok Ads Manager |
| Cost per click | $0.74 | TikTok Ads Manager |
| Spend | $100.00 | TikTok Ads Manager |
| Sessions from TikTok | 130 | GA4, `tiktok.com / referral`, Nov 18 to 24 |
| Signups | 0 | GA4, `waitlist_signup`, Nov 18 to 24 |

**Call: FAIL.** The ad got clicks; the page did not turn them into signups. See section 9 of
`experiment_card.md`.

## What did not match the HW8 setup, and what we changed

| HW8 asks for | What we did | Status now |
|---|---|---|
| Card committed before launch | Written after the campaign ended, with approval | Marked as after the fact in the card |
| UTMs on the ad link | None; GA4 used the TikTok referrer | Paid links will use `utm_source=tiktok&utm_medium=paid` |
| Signup event marked as a key event | Firing but not marked | Marked as a key event December 2 |
| Test click-through and signup before launch | Not done | Done December 2 (below) |
| $100 lifetime budget over 7 days | $20/day over 6 days | We will use a lifetime budget next time |
| Screenshot of the campaign active | Campaign had already ended | Screenshot shows dates, budget, and "Ended" |

## Files

**`analytics/`** (Part 1: tracking)

- `01_ga_test_visit_meta_paid_signup_2026-12-02.jpg`: GA4 Traffic acquisition for December 2. Our
  test visit came through a UTM link and shows up as `meta / paid` with 1 `waitlist_signup` key
  event. The test link used the assignment's example UTM (`utm_source=meta`). Our real paid links
  will use `utm_source=tiktok`.
- `02_ga_realtime_test_signup_2026-12-02.jpg`: GA4 Realtime during the same test, showing
  `waitlist_signup` under Key events.
- `03_ga_tiktok_sessions_vs_signups_2026-11-18_to_11-24.jpg`: GA4 sessions by source during the
  campaign, filtered to `waitlist_signup`. TikTok has 130 sessions and 0 signups; the one signup
  that week came from Linktree.

**`screenshots/`** (Part 2: the campaign)

- `01_tiktok_adgroup_budget_and_dates.jpg`: the TikTok ad group with its $20/day budget, its
  November 18 to 23 schedule, and status "Ended".
- `02_tiktok_campaign_delivery.jpg`: the TikTok campaign with spend, impressions, and clicks.

**`experiment_card.md`**: sections 1 to 9, written after the campaign with the professor's approval.
