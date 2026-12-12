# Weekly Update: Plandit, December 11, 2026

## Accountability: what we did

**Build:** We turned the ad result and usability findings into a ranked RICE backlog.

- The top priority is moving the signup or App Store action above the fold and making the first
  screen repeat the ad's promise.
- The next measurement fixes are asking how each user heard about Plandit and giving each channel
  its own App Store campaign link.
- The first larger product fix is one reliable Add Place flow, because adding a place blocked two
  of three usability participants.
- No product change shipped as part of this update.

**Grow:** We tested paid and organic channels and concentrated our campus launch.

- Put up 150 posters and gift-card flyers around Columbia.
- Posted in r/columbia, r/nyu, and r/AskNYC, plus TikTok and Instagram.
- App accounts increased from 8 to 40 while these channels were active.
- The completed TikTok ad spent $100 for 12,575 impressions and 136 clicks, but produced zero
  website signups. We are not spending again until the landing experience is fixed.

**Analyze:** We completed the ad readout and fixed the website tracking setup.

- The TikTok ad had a 1.08% click rate and $0.74 cost per click.
- GA4 recorded 130 TikTok sessions, 24 engaged sessions, about two seconds of average engagement,
  and zero signups.
- `waitlist_signup` is now a GA4 key event, and a December 2 test confirmed that a tagged visit and
  signup appear with their source.
- The current App Store links still prevent us from attributing the 32 new accounts by channel.

**Research:** We defined Plandit's cold-start approach.

- Plandit is a utility, so it works for the first user without an existing network.
- Our primary strategy is piggybacking on communities where students already talk about NYC.
- Our secondary strategy is a constrained Columbia launch, starting with the Columbia dance team
  as the first group we try to get fully using and sharing Plandit.

## Planning: what we're doing next

**Build:**

- Ship the top-of-page signup or App Store action and align the first screen with the ad promise.
- Add "How did you hear about Plandit?" to signup.
- Start the reliable Add Place improvement after the two measurement fixes.

**Grow:**

- Keep campus flyers and give the next print run a `ct=poster` App Store campaign link.
- Change Reddit posts from a pitch to a native New Yorker and student sharing a project and asking
  for feedback.
- Pause TikTok and Instagram content for now because neither the paid nor organic work is
  converting.
- Run the constrained launch with the Columbia dance team.

**Analyze:**

- Create separate App Store campaign links for Reddit, posters, TikTok, and Instagram.
- Review app signups and activated users, defined as users who make a first plan, by channel each
  week.
- Do not start another paid test until the page and tracking are ready and the experiment card is
  committed before launch.

**Research:**

- Observe whether the Columbia dance team can create and share a real plan without help.
- Use the next usability sessions to verify that students can add a place and reach a finished
  plan.

## Issues

- Every current QR code and social link goes directly to the App Store, so GA4 cannot attribute the
  32 new accounts to a channel.
- The TikTok ad ran before HW8, without UTMs, over six days with a daily budget. Professor St.
  Clair approved documenting that campaign instead of re-running it.
- The ad earned clicks but the current homepage did not convert them.

## Key Metrics

| Metric | Result |
|---|---:|
| App accounts | 8 to 40 (+32) |
| Posters and flyers | 150 |
| Reddit communities posted in | 3 |
| TikTok ad spend | $100 |
| TikTok impressions | 12,575 |
| TikTok clicks | 136 |
| TikTok click rate | 1.08% |
| GA4 TikTok sessions | 130 |
| Website signups from the ad | 0 |

## Decisions Needed / Action Items

- Team: assign an owner and ship the homepage action above the fold (Due: Friday, December 18).
- Jaden and Catherine: create the channel-specific App Store links and update the next flyer and
  social links (Due: Friday, December 18).
- Jaden and Catherine: continue flyers and Reddit, and pause TikTok and Instagram content for now.
- Team: add the signup attribution question before the next channel push.
- Decision: no additional paid spend until the homepage and tracking changes are verified.
