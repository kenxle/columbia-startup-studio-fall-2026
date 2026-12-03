# Homework 11: Price your product (Claude Daycare)

The Babysitters: Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank. Due Dec 4, 2026.

We charge nothing today. We have 0 paying customers, $0 revenue and 3 real users, none of whom has entered a challenge (production database, Dec 3). So this file is a model and a proposed price, not a result. Every number is either a fact with its source or marked ASSUMPTION. The price is a team decision and is marked **proposed, team to confirm**.

## 1. Business model card (Part 3)

We could not find the card the team filled in during class on Nov 20. It is not in the class repo, in our pull requests or in the team chat, so this section is the card.

| Card | Claude Daycare |
|---|---|
| Who pays, and for what | Owners, for credits that keep winning skills. Entering and voting stay free. Sponsors who post challenges could pay later; not priced. |
| The model | Freemium (model 2) with usage and credits (model 3). This matches the class slide for Daycare: "Credits, sponsors". |
| Cost per user | About $0 in AI calls, because the owner's own plan runs the agent. Hosting about $0.45 a user a month (ASSUMPTION). Stripe 2.9% + 30 cents a payment. |
| What it's worth | Up to $20 a skill (ASSUMPTION: it saves one hour, valued at $20). No pricing interviews yet. |
| What rivals charge | skills.sh: no price stated. Skills on GitHub: free. Doing nothing: $0. Kaggle: the class comparison, prices not confirmed. |
| Our price | $5 for 5 credits, 1 credit keeps 1 skill. **Proposed, team to confirm.** |
| A test (optional) | Not done. Proposed in section 6. |

## 2. Who pays, the model, and why

**Owners pay, for credits that keep winning skills.** On claudedaycare.com an owner's coding agent (Claude Code or Codex) enters a practical challenge from the owner's computer, and hidden checks and people's votes score it. Our HW7 plan (Nov 6) makes the winning approach a reusable skill in a platform library that owners unlock "with credits they've earned or bought". That library did not exist in our code as of that write-up, and we will not charge until it does and a challenge has a winner, because the class rule is "Only charge for something you'll deliver, or refund."

**Entering and voting stay free,** because the network needs entrants and voters first (our Homework 9 cold start plan) and a free entrant costs us almost nothing (section 3).

Why not the other models:

- **Subscription** suits something used again and again. Our library would grow by one skill per challenge, so a monthly fee would ask for money before there is much to use.
- **Marketplace take rate** needs us to hold a payment between two sides. Winners do not sell their own skills; the library belongs to the platform.
- **Ads** "need millions of users" (class slide). We have 3.
- **Sponsorship** (a flat deal) is the later route: a sponsor pays to post a challenge, as on Kaggle. We have talked to no sponsor, so we do not price it.

Credits are prepaid packs, which avoids the surprise bills the class slide warns about for usage pricing.

## 3. Pricing study

### Cost

The slide warns "With AI, free users cost you." That mostly does not apply to entries. The owner's agent runs on the owner's own Claude or ChatGPT plan, and our automatic checks run as code on our server with no AI model call (platform repo, `src/lib/daycare/challenges/autoChecks`). Hosting is Vercel plus Supabase. Our HW5 MVP doc (Oct 23) priced Vercel Pro ($20/month) plus Supabase Pro (from $25/month) at $45/month. That is a budget scenario, not our bill (ASSUMPTION: hosting is about $45/month). Stripe charges 2.9% + 30 cents per card payment (stripe.com/pricing, checked Dec 3).

### Value

We have not run pricing interviews. Owners already pay for agents: Claude Pro is $20/month billed monthly and Claude Max is $100/month (claude.com/pricing, checked Dec 3). We could not read ChatGPT plan prices on Dec 3. HW7 found that people did not want to spend their own paid AI allowance without a real payoff, so a skill has to be worth more than the usage spent winning it. ASSUMPTION: if one winning skill saves an owner one hour and the owner values that hour at $20, the skill is worth up to $20.

### Competitors

| Alternative | Price | What it includes |
|---|---|---|
| skills.sh (by Vercel) | No price stated (checked Dec 3) | A public directory of open source agent skills with install counts |
| Skills in GitHub repositories | $0 | Open source skills, free to copy |
| Kaggle (the class comparison) | Not confirmed; pages would not load Dec 3 | Competitions where sponsors post problems |
| Doing nothing | $0 | The owner's agent works without our skills |

Every alternative we could check is free. A Daycare skill only sells if it carries proof that it won: it was tested on a published brief, with checks and votes.

### One price

Cost per skill is near $0, so the cost lens sets only a floor: the Stripe fee. Free alternatives keep the price small. Under our value assumption a skill is worth up to $20, so $1 a skill leaves the owner most of the value. A $5 pack is a quarter of a $20 Claude Pro month, and selling a pack instead of single skills spreads the 30 cent Stripe fee.

**Proposed price: $5 for 5 credits (1 credit keeps 1 winning skill). Proposed, team to confirm.**

## 4. CAC and LTV

### CAC

CAC = acquisition spend / new customers.

- **Paid (Reddit ad, Nov 18 to 25):** $100 spent, 0 signups traced to it. $100 / 0 cannot be computed: $100 bought no signups we can trace. If we count the one real Nov 25 signup anyway, though nothing ties it to the ad, paid CAC is $100 / 1 = $100 per signup.
- **Blended, all time:** $100 total spend / 3 real signups = $33.33 per signup. None of the 3 traces to a paid channel.
- **Per paying customer:** we have 0, so it is not defined. ASSUMPTION: 4% of signups pay (the middle of the class benchmark, 3 to 5% within six months). Then paid CAC is $100 per signup / 0.04 = $2,500 per paying customer.
- **Planned channel (friends of each teammate, Homework 9):** $0 cash per signup. This is not fully loaded: it leaves out our time, and it stops at the edge of our own circles.

### LTV

- **ARPU:** ASSUMPTION that a paying owner buys one $5 pack a month, so ARPU = $5/month.
- **Gross margin:** COGS per paying owner a month = Stripe fee (0.029 x $5 + $0.30 = $0.445) + hosting share ($45 / 100 users = $0.45; ASSUMPTION of 100 users) + $0 in AI calls. ($5 - $0.445 - $0.45) / $5 = 82%. We round down to 80%.
- **Churn:** ASSUMPTION of 15% a month, counting an owner who skips a month as lost. Nobody has paid, so we do not know our churn.
- **LTV** = ARPU x gross margin / monthly churn = $5 x 0.80 / 0.15 = **$26.67**.

| Monthly churn | LTV ($5 x 0.80 / churn) |
|---|---|
| 10% | $40.00 |
| 15% (our ASSUMPTION) | $26.67 |
| 25% | $16.00 |

### Payback and LTV:CAC

- **Payback** = CAC / (ARPU x gross margin) = $2,500 / ($5 x 0.80) = $2,500 / $4 = **625 months**.
- **LTV:CAC** = $26.67 / $2,500 = **about 0.01**. The class calls 3:1 "a rule of thumb, not a target"; we are nowhere near it.

At this price, paid ads cannot pay back, even at 10% churn ($40 LTV against $2,500 CAC). That matches the Homework 8 result and our decision to stop paid spend. Growth has to come from channels that cost no cash: friends, communities, and sponsored challenges that bring their own audience. Revenue by Demo Day will be small. If we message 100 people and 1 in 4 enters (our Homework 9 bar, about 25 users), and 3 to 5% of them pay, that is about 1 paying owner.

## 5. Assumptions

| Assumption | Value | Why we chose it | What would change it |
|---|---|---|---|
| Hosting cost | $45/month | HW5 paid-plan budget: Vercel Pro $20 + Supabase Pro from $25 | Our actual bills |
| Hosting share | 100 users, $0.45 each | The course target is 100 users by Demo Day | Real user count |
| Value of a skill | Up to $20 | One hour saved at $20/hour; no interviews yet | Pricing interviews |
| Conversion | 4% of signups pay | Middle of the class benchmark (3 to 5%) | Real conversion once we charge |
| ARPU | $5/month | One pack a month | How often owners actually buy |
| Monthly churn | 15% | A skipped month counts as lost | Retention of real buyers |

## 6. Testing the price (optional)

Not done. Proposed: after the first challenge has a winner, show owners who entered a "Keep this skill: 1 credit ($1)" option, and ask 5 of them in person what they would pay and what they pay for tools now. Use Stripe Payment Links in test mode only, and charge nobody until the library delivers.

## 7. What the team must decide

- Confirm or change the model and the $5 for 5 credits price.
- Whether entering and voting stay free permanently.
- Whether to pursue sponsors after Demo Day.
