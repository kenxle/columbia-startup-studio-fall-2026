# SettleWise: Analytics Snapshot (Homework 10, Part 2)

**Period:** Nov 16 to Dec 13, 2026 (GA4, last 28 days, all users)
**Site:** settlewise.group

## Proof analytics are live (`screenshots/`)

| File | What it shows |
|---|---|
| `screenshots/01_ga4_acquisition_overview.png` | GA4 Acquisition Overview: 306 active users, 325 new users, sessions by channel |
| `screenshots/02_ga4_events_by_name.png` | GA4 Events report: our custom funnel events (`signup_started`, `sign_up`, `comparison_viewed`, `analysis_requested`) firing over time |

**Note on Amplitude:** we track events in **GA4 only**. Amplitude isn't installed on settlewise.group, so we can't take an Amplitude Event Segmentation screenshot. The GA4 Events report is our substitute: it shows the same thing (each custom event, its count and its users over time).

## Where our traffic came from

| Channel (GA4 session channel group) | Sessions |
|---|---:|
| Paid Social (our $100 Meta ad, Nov 19 to 26) | 295 |
| Direct | 23 |
| Referral (13 from streeteasy.com, i.e. people using our Saving shortcut) | 15 |
| Organic Search | 11 |
| Unassigned | 2 |
| Reddit, DMs | **0** |
| **Total** | **346** |

## Our funnel (critical path)

| Step | GA4 event | Users | Conversion from previous step | From visitors |
|---|---|---:|---:|---:|
| 1. Visited the site | `first_visit` / active users | 306 | | 100% |
| 2. Engaged (actually spent time on the page) | `user_engagement` | 67 | 22% | 22% |
| 3. Started sign up | `signup_started` | 6 | 9% | 2.0% |
| 4. Created an account | `sign_up` | 3 | 50% | 1.0% |
| 5. **Activated:** compared 2+ apartments | `comparison_viewed` | 3 | 100% | 1.0% |

*Caveats: these are users per event over the period, not a strict ordered funnel. The numbers are small. Some `sign_up` events may be our own tracking tests (we logged 2 test signups on Nov 18). Our internal `/api/metrics` count, which excludes team accounts, is 18 signups total, with 6 active.*

## Analysis

**Where is our biggest drop-off?** Between landing and starting sign up. Of 306 visitors, 239 (78%) left without engaging. Only 6 (2%) clicked to start sign up. Almost all of this traffic came from the Meta ad: 295 sessions produced **1 signup**. After that point the funnel holds up. Half of the people who start sign up finish, and the people who sign up do go on to compare apartments.

**What do we think is causing it?** Our homepage's first screen. Visitors from the ad left within about 3 seconds. In usability tests, people couldn't tell from the first screen what SettleWise does for *their* apartments, and they got stuck adding a first listing alone. Paid ad traffic is also mostly people who aren't choosing an apartment this week, so the page has to sell the value instantly. Our free channels (DMs, Reddit) brought **0 sessions**, so we have no warm traffic to compare against yet.

**What will we do about it?**
1. **Rewrite the homepage's first screen** (backlog #1). Show a sample side-by-side, ranked comparison of 3 apartments, with one button: "Compare your apartments." We'll test it with 5 strangers, without helping them.
2. **Measure the same funnel after the change.** Success = visit → `signup_started` rises from 2% to 5%+, tracked by UTM source.
3. **Don't buy more traffic until step 1 is fixed.** The Meta ad stays paused. More visitors won't help while 98% leave before starting sign up. For distribution, we focus on our cold start actions instead: Reddit replies with the comparison in the comment, and DM follow-ups where we help in person (`cold-start-strategy.md`).

**Numbers + insight + action:** 306 visitors → 6 started sign up (2%). The homepage doesn't show value fast enough. We're rewriting its first screen this week and will re-measure the same step.
