# SettleWise: Cold Start Strategy (Homework 9, Part 2)

**Covers:** Friday, November 20 to Friday, December 4, 2026 (no class on Nov 27)
**Owners:** every teammate sent one DM (section 2). Reddit posts: the team.
**Where we started:** 17 signups and 6 active users as of Nov 20 (`/api/metrics`, team accounts excluded), almost all people we know. Our $100 Meta ad then brought 370 clicks but only 1 signup, so we turned to people and places where renters already are.

## 1. Cold start type: none. SettleWise is a utility, so our challenge is distribution.

We ran the class diagnostic (Class 10, slide 73):

| Question | Our answer |
|---|---|
| Two distinct user groups? | **No.** Renters are our only users. The apartments come from StreetEasy and other listing sites, and renters save them into SettleWise themselves with the Saving shortcut. We don't need landlords or brokers to join. |
| Empty without content? | **No.** A new renter fills their own workspace in minutes with listings they've already found. A comparison of 3 apartments is useful to one person, even with nobody else on the product. |
| Needs a whole group at once? | **No.** A search group is one renter's folder. Roommates can't share one yet. |
| Needs our users' data to work? | **No.** Ranking is rule-based, and the AI summary only uses the renter's own comparison. |

Class 10 listed us as a Marketplace (slide 75). We agree that **renters mid-search** are the hard side, but not on the type. Our "supply" already exists, borrowed from StreetEasy, and the product works for user #1 alone. That makes SettleWise a single-player utility, so our cold start problem isn't an empty product. It's that:

- **Nobody knows about us.** We have no repeatable channel. Our signups so far came from people we know.
- **Our users only need us for a few weeks.** A renter is mid-search for roughly 2 to 4 weeks, then signs a lease and leaves. We have to reach them inside that window. Right now that window is January moves and spring sublets.

That puts us on the decision table row **"Good product, no distribution"** (slide 103).

## 2. Hard side: renters mid-search for January, named

Our hard side is people actively choosing between 2+ NYC apartments **right now**. These are people we can name and message this week:

| Who | Why them | Who reaches out |
|---|---|---|
| **4 people we know who are moving in January, one per teammate.** Each of us picks one friend or classmate who is choosing an apartment right now. We keep their names in our team doc, not in this public repo. | They're mid-search now, and they'll tell us honestly where the product gets confusing. | Izum, Jorim, Maria and Sami, one person each |

We are **not** targeting "students" or "NYC renters" in general.

## 3. Two strategies (from the decision table)

| | Strategy | Why it fits us |
|---|---|---|
| **Primary** | **Piggyback on existing networks** (Strategy 6) | Renters mid-search are already in Columbia housing and sublet groups and on r/columbia. We go where they already are, read each group's rules first, and give help before linking. |
| **Secondary** | **Constrained launch** (Strategy 2) | Instead of spreading thin, we start with the people closest to us: one person each teammate knows who is apartment hunting. If it works there, we expand to their friends and our group chats. |

The decision table pairs Piggyback with an **event-driven launch**. We planned a "Shortlist Night" event, but the earliest realistic date is after winter break begins, so we couldn't report results this week. We swapped in a constrained launch, which we can do immediately. We may still run the event in January, when spring moves peak.

Anti-patterns we're avoiding (slides 97 to 101):

- **No big-bang launch.** Four people we know and a few posts, not "post everywhere."
- **No discounts.** The product is free.
- **No hard-side neglect.** The renter is our only side, so every backlog item serves them (see `backlog.md`).

## 4. What we did, and what happened

### Primary, piggyback: posts on Reddit

- **Action:** We posted in Reddit communities where NYC renters ask for apartment help, offering to help people compare the apartments they're deciding between.
- **Bar (set before we started):** 3 posts → 10 sessions → 1 signup
- **What happened:** **3 posts** over two weeks. **Moderators removed 1** of them. Google Analytics shows **0 sessions from Reddit** (Nov 20 to Dec 4), so **0 signups** from this channel.
- **What we learned:** A post that offers our tool reads as self-promotion, even when it's meant to help, and it can be taken down. People also had no reason to click.
- **Next:** **Change the message.** Instead of starting our own posts, reply to people who are already asking "which apartment should I pick?", and write the comparison in the comment itself so it helps without a click. Read each community's rules first and only link where it's allowed.

### Secondary, constrained launch: one person per teammate

- **Action:** Each of our 4 teammates sent a personal DM to one person they know who is apartment hunting for January, asking them to try SettleWise on the 2 to 3 places they're deciding between and tell us where it gets confusing. We planned a message in a Columbia group chat too, but didn't send it.
- **Bar (set before we started):** 5 touches → 3 replies → 2 signups → 1 activated
- **What happened:** **4 DMs sent, 0 replies so far, 0 signups.**
- **What we learned:** A cold "please try my project" message, even to someone we know, is easy to ignore in the last week of the semester.
- **Next:** **Keep, with one change.** Send one short follow-up, and offer to do it with them (a 5-minute call or in person), since our usability tests showed people get stuck adding their first listing alone.

## 5. Results

| Measure | Bar | Actual | Source |
|---|---|---|---|
| Touches (posts and messages sent) | 8 | **7** (4 DMs, 3 Reddit posts, 1 removed) | Our tally |
| Replies to DMs | 3 | **0** | Our tally |
| Sessions from Reddit or DMs | 10 | **0** | Google Analytics, by source (Nov 20 to Dec 4) |
| New accounts | 3 | **0** | Google Analytics `sign_up`; `/api/metrics` still 18 |
| **Activated:** compared 2+ apartments | **1** | **0** | Google Analytics `comparison_viewed` |

**What this tells us:** we missed every bar. Our cold start problem is distribution, and asking people to come to us (an ad, a post, a DM) hasn't worked yet. The one thing that has gotten people to use the product is sitting with them: we ran **2 more user tests after Nov 28**. So next we bring the product to people: replies with the comparison written in them, and helping people in person, including a Shortlist Night in January when spring moves peak.

These were our own targets to learn from, not benchmarks. We report actuals, including zeros.
