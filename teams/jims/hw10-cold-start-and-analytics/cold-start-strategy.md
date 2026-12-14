# SettleWise: Cold Start Strategy (Homework 10, Part 1)

**Team:** Jims (Jorim, Maria, Izum, Sami)
**Covers:** Dec 4 to Dec 14, 2026, plus our plan for the week of Dec 14
**Builds on:** our HW9 cold start plan (`teams/jims/hw9-ad-result-and-cold-start/cold-start-strategy.md`, PR #93). This version finishes it with what happened since, and what we do this week.

## 1. Cold start type: none (a single-player utility). Our problem is distribution.

We ran the class diagnostic:

| Question | Our answer |
|---|---|
| Two distinct user groups? | **No.** Renters are our only users. Listings come from StreetEasy, Zillow, RentHop and Facebook sublet groups, and renters save them into SettleWise themselves. We don't need landlords or brokers. |
| Empty without content? | **No.** A renter fills their own workspace in minutes with listings they've already found. |
| Needs a whole group at once? | **No.** One renter comparing 3 apartments gets full value alone. |
| Needs other users' data to work? | **No.** Ranking is rule-based, and the AI summary only uses that renter's own comparison. |

The product works for user #1 alone, so our problem is not an empty product. It's that **nobody knows about us** and **renters only need us for a 2 to 4 week window** before they sign a lease. That puts us on the decision table row **"Good product, no distribution."**

## 2. Hard side: 4 specific people choosing a January apartment right now

Not "students" and not "NYC renters." Our hard side is **4 people we know personally who are choosing between 2+ NYC apartments for a January move, one per teammate:**

| Who | Reached by |
|---|---|
| Jorim's friend moving in January | Jorim |
| Maria's friend moving in January | Maria |
| Izum's friend moving in January | Izum |
| Sami's friend moving in January | Sami |

We keep their names in our team doc, not in this public repo. After them, the next ring is the people in Columbia housing and sublet groups and on r/NYCapartments who are posting "which of these should I pick?" this month.

## 3. Two strategies (from the decision table)

| | Strategy | Why it fits us |
|---|---|---|
| **Primary** | **Piggyback on existing networks** | Renters mid-search are already asking for help in r/NYCapartments, r/AskNYC, r/columbia and Columbia housing groups. We go where they are and help in the thread itself. |
| **Secondary** | **Constrained launch** | Start with the 4 named people above instead of spreading thin. If it works for them, expand to their friends and our group chats. |

## 4. What happened since HW9 (Dec 4 to Dec 14)

| Strategy | What we did | Result |
|---|---|---|
| Constrained launch | Each of our 4 teammates sent one DM to their person (4 DMs) | **0 replies, 0 signups** |
| Piggyback | Asked the team to post a Columbia group message and Reddit replies | **Not confirmed sent, 0 sessions from Reddit** in GA4 |

**Why we think it stalled:** it's finals week. A "please try my project" message is easy to ignore right now, for us and for them. Google Analytics shows 0 sessions from DMs or Reddit for Nov 16 to Dec 13 (see `analytics-snapshot.md`).

## 5. This week (Dec 14 to Dec 20): one concrete action per strategy

| Strategy | Action | Owner | Done when |
|---|---|---|---|
| **Primary: Piggyback** | Write **3 replies** on r/NYCapartments to people already choosing between 2 to 3 apartments, with the side-by-side comparison written **in the comment** (rent, net effective rent, what the listing leaves out, which one wins on what they said matters). Read each subreddit's self-promotion rule first. Link only where allowed, with `utm_source=reddit`. | Izum | 3 reply links logged in `demand_strategy.md` |
| **Secondary: Constrained launch** | Send **one follow-up** to each of the 4 DMs, offering to do it **with them** on a 5-minute call or in person, instead of asking them to try it alone. Usability tests showed people get stuck adding their first listing alone. | Jorim, Maria, Izum, Sami (one each) | 4 follow-ups sent; replies and signups logged |

**Bar for this week (set before we start):** 7 touches → 2 replies → 1 signup → 1 renter who compares 2+ apartments.
