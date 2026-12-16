# Plandit Analytics Snapshot

**Team:** Black Panthers
**Period:** App Store launch through December 16, 2026
**Tools:** GA4 on plandit.app (`G-R1ZGRKW23Z`), App Store Connect for App Store page views, our own signup API endpoint for accounts, and our Supabase database for places added and plans created. We did not install Amplitude. The endpoint does the same job for signups, and Professor St Clair can query it directly to track our usage.

## Proof that analytics are live

- GA4 Acquisition Overview (shown in GA4's current layout as Generate leads overview, Nov 18 to Dec 15): [`screenshots/ga4-acquisition-overview.jpg`](screenshots/ga4-acquisition-overview.jpg)
- In-app signups, in place of Amplitude Event Segmentation: [`screenshots/usage-endpoint-signups.jpg`](screenshots/usage-endpoint-signups.jpg), a live response from our signup endpoint, [plandit-api.onrender.com/api/metrics/signups/](https://plandit-api.onrender.com/api/metrics/signups/), returning `{"signups":119}` on December 16
- Places added and plans created come from our Supabase database. Only our backend lead has database access, so those two counts are not screenshotted here.

## Critical path

The aha moment: a student sees a day plan built from places they already wanted to visit, and it fits their budget and travel time.

| Step | Users | Conversion from previous step | Conversion from step 1 |
|---|---:|---:|---:|
| 1. Viewed Plandit on the App Store (App Store Connect) | 315 | n/a | 100% |
| 2. Created an account (signup endpoint) | 119 | 38% | 38% |
| 3. Added a first place (Supabase) | 9 | 8% | 3% |
| 4. Built a first plan, the aha moment (Supabase) | 3 | 33% | 1% |
| 5. Shared a plan (Supabase) | 0 | 0% | 0% |

**Where app users came from:** about 87% of our 119 accounts (roughly 104 people) came from word of mouth, mostly us asking friends to download the app. Reddit, campus flyers, and TikTok and Instagram together account for the remaining 13% (about 15 people).

**Where website visitors came from (GA4, Nov 18 to Dec 15):**

| First user source | Users | Share |
|---|---:|---:|
| TikTok (referral) | 129 | 69% |
| Direct | 38 | 20% |
| Facebook and Instagram (referral) | 8 | 4% |
| Bing and Google (organic search) | 8 | 4% |
| Linktree and other | 5 | 3% |

The website had 188 active users and 219 views of the homepage. Its bounce rate was 81%, and average engagement time was 2 seconds. Only 13 of 188 visitors were in New York. New users spiked during our paid TikTok campaign (Nov 19 to 23) and then dropped to almost zero.

## Analysis

**Where is our biggest drop-off?**
Between creating an account and adding a first place. 119 people created an account, but only 9 added a place (8%). 110 people signed up and never put anything into the app. Everything after that step is small: 3 people built a plan, and nobody has shared one yet.

By the class definition of a real user (signed up and did the core action once), Plandit has 3 real users, not 119.

**What do we think is causing it?**
Two causes, and they reinforce each other.

1. **Adding a place is our hardest step.** In two of our three usability sessions, participants could not get a place into Plandit. One could not find the add action, and one needed 17 clicks because the upload failed. A new user lands on an empty map and an empty Saved tab, so they see nothing of value until they clear that step. The funnel shows the same wall our testers hit.
2. **Most of our signups downloaded as a favor.** 87% came from us asking friends. Many of them installed Plandit to support us, not because they had a day to plan that week, so they had no reason to push through a hard first step. Our 119 accounts measure our friendships more than our demand.

Our one paid channel did not fill that gap. TikTok sent 69% of our website visitors, but they left after 2 seconds, and most were outside New York, where Plandit cannot help them. The ad bought reach, not the students we built for. That confirms our December decision to pause TikTok and Instagram content.

**What will we do about it?**

1. **Fix the first place.** One prominent **Add place** button on Saved that accepts a pasted Reel or TikTok link or a place search, with one progress state and a clear recovery message when it fails.
2. **Remove the empty first screen.** Give new users a starter list of NYC places so they can build a first plan in under a minute, before importing their own saves.
3. **Bring back the 110.** Message the friends who signed up but never added a place, one at a time: "send me 3 places you've saved and I'll show you the plan." This both activates them and shows us where they get stuck.
4. **Stop counting downloads from friends as demand.** New outreach goes to the friend-group planners in our cold start plan and to Reddit, with a tagged App Store campaign link per channel, so next week we can see which channel produces people who build a plan.

**Next week's bar:** 30% of accounts add a place (up from 8%), and at least one plan is shared.
