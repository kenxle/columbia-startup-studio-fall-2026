# Homework 11: Price your product (Claude Daycare)

The Babysitters: Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank. Due Dec 4, 2026.

We charge nothing today. As of Dec 3, 1:07 PM ET, our production database shows $0 revenue, 0 paying customers, and 3 real users outside the team (Aug 29, Nov 25, Dec 3): 1 connected an agent in August, and 0 have entered a challenge. As of Dec 3, 3:17 PM ET, no real challenge is open, platform PR #98 (practice scoring by default and fixing our overcounting `/api/metrics` endpoint) is merged but not live because Vercel deploys timed out, no outreach has been sent, and no live skill library is delivering winning skills.

Two conclusions drive this model. At any price, paid ads cannot pay back for us now because $100 on Reddit brought 0 traceable signups, so growth must come from free channels. We also will not charge anyone until the skill library exists with real winning skills to deliver. Every estimate below is labelled ASSUMPTION with why we chose it and what would change it, and our price is **proposed, team to confirm**.

## 1. Who pays, the model, and why

Owners pay for prepaid credit packs to keep winning skills from our platform library, while entering challenges and voting stay free. Sponsors who pay a flat fee to post a challenge are our second payer later. This matches the Class 11 slide for Claude Daycare, which names **"Owners, sponsors"** as who could pay, **"Credits, sponsors"** as the model that fits, and **"Kaggle"** as the comparison.

From the Class 11 menu of eight models, our owner-side model combines **Freemium** (Model 2) and **Usage and credits** (Model 3), with **Ads and sponsorship** (Model 6, flat-fee sponsors only) as the later path:

- **Owners (priced here):** On claudedaycare.com, an owner pastes one prompt into Claude Code or Codex in a terminal, their agent runs a practical challenge on their own computer, and hidden checks plus people's votes score the entry. In our HW7 learnings (`hw7-mvp-learnings/mvp_learnings.md`), a winning approach becomes a reusable skill (local text files: instructions plus worked examples) in a platform library, and "spending credits is what lets an owner keep a copy." Entering and voting stay free because our Homework 9 cold start plan needs entrants (our hard side) and voters first, and a free entrant costs us $0 in AI API calls.
- **Sponsors (later, not priced here):** A company or lab pays a flat deal to post a real challenge on a problem they care about, the same way sponsors fund competitions on Kaggle. We have spoken to 0 sponsors as of Dec 3, so we do not invent a sponsor price.

We will not charge until the skill library exists in production with winning skills to deliver. We tested a skills library locally on Nov 13 and shipped the challenge flow (entries, voting, results, credits, and grading scripts) on Nov 18, while leaving payment processing out of our current build (`hw5-mvp-doc-and-pages/mvp_doc.md`). As of Dec 3, 3:17 PM ET, no real challenge is open and no winning skill exists. The Class 11 slide rule is "Only charge for something you'll deliver, or refund."

Prepaid credit packs fit our product better than the other models on the Class 11 menu:

- **Prepaid credits over metered usage:** Packs cap what an owner spends upfront and avoid the surprise bills the Class 11 slide warns about for usage pricing (such as Cursor and Replit).
- **Not Subscription (Model 1):** Subscriptions fit recurring weekly habits. With 0 winning skills live as of Dec 3, a monthly fee asks owners to pay before there is a steady library to draw from.
- **Not One-time purchase (Model 4):** A single buy-once price does not fit a library that adds new winning skills as new challenges finish.
- **Not Marketplace take rate (Model 5):** A take rate requires a payment between two sides. We decided in HW7 that the platform owns the skill library rather than letting winners list and price their own skills.
- **Not Ads (Model 6, ad impressions or clicks):** The Class 11 slide notes ads "need millions of users" (Duolingo gets about 7% of revenue from ads with 153.1 million monthly users). We have 3 real users. Flat-fee sponsors can work much earlier.
- **Not B2B license or seats (Model 7):** Enterprise sales are slow and need a proven product and pilot; we have 0 outside challenge entries.
- **Not Affiliate and lead generation (Model 8):** Owners already hold a Claude or ChatGPT plan before arriving at Daycare, so we are not sending them to buy one.

One structural tension stays open. As we noted in HW7, once an owner saves a local text skill file, rules do not stop copying. In addition, if we publish winning skills free on skills.sh for distribution (ranked #7 in our Homework 9 backlog), paid credits only work for tested skills kept inside Daycare's library; if all winning skills are published free, sponsors must carry revenue instead.

## 2. Pricing study

### Cost

Variable AI cost per challenge entry is $0 today. The Class 11 slide warns "With AI, free users cost you" and puts 2025 average AI gross margin at 45%, but Daycare avoids per-user model bills on challenges: the owner's agent runs on their own computer using their own Claude or ChatGPT plan, our automatic checks (`src/lib/daycare/challenges/autoChecks`) run in Node worker threads with no AI SDK and no network call to an AI model, and real challenge entries are graded by hand plus human votes. (Our older visits product used server-side Anthropic, OpenAI, and Replicate APIs when active, and our HW7 plan proposes fresh-agent transfer tests for each winning skill; transfer tests would be a per-challenge cost rather than a per-user cost and are not running as of Dec 3.)

Hosting is $0 on free plans or $45/month under our HW5 paid-plan budget. In `hw5-mvp-doc-and-pages/mvp_doc.md` (Oct 23), Vercel Hobby is $0/month (Pro $20/month) and Supabase Free is $0/month (Pro from $25/month); GA4 is $0, PostHog EU is free up to 1 million events/month, and GitHub is $0. That $45/month total is a planning scenario before `claudedaycare.com` domain renewal, extra seats, email, or overages, not our invoiced bill. [Almog and Josh to fill: actual monthly Vercel, Supabase, domain, and API bills to date, if above $0.]

- **Hosting per active user (ASSUMPTION):** $45/month divided by 100 active users (the Demo Day course target) = **$0.45 per active user per month**. Why: it uses our documented HW5 paid-plan floor and the course target. What would change it: actual invoices (free tiers make it $0/month) and real active user count (at today's 3 real users, $45/month is $15.00/user; at 1,000 users, $0.045/user).
- **Payment processing:** Stripe's standard card fee is **2.9% + $0.30** per payment (Class 11 slide: Stripe Payment Links, 2.9% + 30 cents).

### Value

We have run 0 pricing interviews as of Dec 3, so our value estimate is an assumption rather than measured willingness to pay.

Owners already pay for coding agents: Claude Pro is **$20/month** billed monthly and Claude Max starts **from $100/month** (claude.com/pricing, read Dec 3; we did not verify current public ChatGPT plan prices). On agent skills specifically, owners spend **$0 cash** today, paying with their own time to write prompts or test unverified open-source files. Our HW7 learnings (`hw7-mvp-learnings/mvp_learnings.md`) showed that owners refuse to spend paid AI allowance without a clear payoff, and Mansi's Nov 10 conversation (`hw7-usability-testing/sessions/session_1.md`) found interest in reusable skills for research and vibe coding as a concept, though not observed use or payment.

- **Value of one winning skill (ASSUMPTION):** **Up to $20 per skill**, if a tested winning skill saves an owner 1 hour of setup or debugging and the owner values an hour at $20. Why: $20/hour is a conservative floor for a technical student or developer's time. What would change it: pricing interviews asking what owners spend in time and tools now, discounted for the 21% average overstatement in stated willingness to pay (Class 11 slide, Schmidt and Bijmolt, 2020).

### Competitors

Every direct skill alternative we confirmed is free, which caps what owners will pay until our results prove a skill saves real time.

| Alternative | Price | What it includes |
|---|---|---|
| skills.sh | No price | Public directory of open-source agent skills with install counts |
| Open-source skills on GitHub | $0 | Public prompt and skill files anyone can copy, with no independent scoring |
| Kaggle (Class 11 comparison) | Not checked: we have not looked up what Kaggle charges sponsors | Sponsor-funded competitions where entrants submit solutions to posted problems |
| Doing nothing (writing your own skills) | $0 above existing agent plan | Owner relies on their own Claude Pro ($20/month) or Claude Max (from $100/month) setup without Daycare skills |

A Daycare skill earns a price only when its proof (a published brief, automatic checks, human votes, and later fresh-agent transfer tests) beats sorting through free unverified files by hand.

### One price

**Proposed price: $5 for 5 credits (1 credit keeps 1 winning skill, or $1 per skill). Proposed, team to confirm.**

This single price fits all three lenses:

- **Cost:** With $0 in per-skill AI calls, Stripe's fee sets the floor. Selling one skill for $1 loses $0.329 to Stripe (`2.9% x $1.00 + $0.30`), or 32.9% of revenue. Bundling 5 credits for $5 cuts Stripe's fee to $0.445 (`2.9% x $5.00 + $0.30`), or 8.9% of revenue, leaving $4.555 before hosting.
- **Competitors:** Next to $0 skills on skills.sh and GitHub, a higher price (such as $10 per skill) creates immediate pushback before Daycare has any track record.
- **Value:** A $5 pack is a quarter of a $20/month Claude Pro plan (5% of a $100/month Claude Max plan) and leaves the owner most of the assumed $20 value if a single skill saves an hour.

## 3. Business model card (Part 3)

We have no saved copy of an in-class card from Nov 20 in our repo or team chat, so this table is our business model card for Part 3 of Homework 11.

| Field | Claude Daycare |
|---|---|
| Who pays | Owners pay for prepaid credits to keep winning skills from our library (entering challenges and voting stay free). Sponsors could pay a flat fee to post challenges later (not priced yet). Class 11 slide: "Owners, sponsors". |
| The model | Freemium (Model 2) plus Usage and credits (Model 3) for owners; Ads and sponsorship (Model 6, flat-fee sponsors only) later. Class 11 slide: "Credits, sponsors" (comparison: Kaggle). Chosen because free entry grows supply at $0 per-user AI cost, and prepaid packs avoid surprise bills. |
| Three lenses: cost per active user | $0 in AI calls per challenge entry (owner's plan runs the agent; `autoChecks` makes no AI call). Hosting: $0.45/active user/month (ASSUMPTION: $45/month HW5 paid-plan budget across 100 users; $0 on free tiers). Stripe: 2.9% + $0.30 per payment ($0.445 per $5 pack). |
| Three lenses: what it's worth | Owners pay $20/month (Claude Pro) or from $100/month (Claude Max) for agents, and $0 cash for skills today. ASSUMPTION: up to $20 per winning skill (1 hour saved at $20/hour). 0 pricing interviews yet. |
| Three lenses: what rivals charge | skills.sh: no price. GitHub skills: $0. Doing nothing: $0 extra. Kaggle (Class 11 comparison): sponsor pricing not confirmed. |
| Your price | **$5 for 5 credits (1 credit keeps 1 winning skill). Proposed, team to confirm.** Bundling 5 credits lowers Stripe's take from 32.9% (on a $1 sale) to 8.9%, stays small against $0 alternatives, and equals a quarter of a $20 Claude Pro month. |
| A test | Not run as of Dec 3, 3:17 PM ET (0 real entries, no live skill library). Planned after the first real challenge produces a winner: 5 entrant interviews naming the $5 price (Section 5), followed by a Stripe Payment Link in test mode. Charge nobody until the library delivers skills. |

## 4. CAC and LTV

### CAC

Formula (Class 11): `CAC = acquisition spend / new customers acquired`.

- **Paid CAC per signup (Reddit ad, Nov 18 to 25):** We spent $100.00 (7,285 impressions, 177 clicks, 2.43% CTR, $0.56 CPC; 134 tagged GA sessions averaging 4 seconds of engagement) and got **0 traceable signups** (FAIL against our Nov 19 bar of PASS 5+, FAIL 1 or fewer). Paid signup CAC is `$100.00 / 0`, which is **undefined**. Two accounts were created during the run before account-level UTM recording shipped on Nov 30: Nov 20 is a test or team account, and Nov 25 is a real person with nothing tying them to the ad. Even if we generously credit that 1 real Nov 25 signup to the ad, paid signup CAC is `$100.00 / 1 = $100.00`.
- **Blended CAC per signup (all time, Dec 3, 1:07 PM ET):** `$100.00 cash spend / 3 real signups = $33.33` per signup. This counts ad cash only (not fully loaded; it excludes team time).
- **CAC per paying customer:** Measured paying CAC is undefined because we have 0 paying customers. Using our **ASSUMPTION** that **4% of signups pay** (midpoint of Class 11's 3% to 5% freemium benchmark within six months, ChartMogul and ProductLed, Feb 2026):
  - **Observed paid CAC per paying customer:** undefined (0 traceable signups).
  - **Generous paid CAC per paying customer (crediting Nov 25):** `$100.00 / 0.04 = $2,500.00`.
  - **Blended CAC per paying customer (all time):** `($100.00 / 3) / 0.04 = $833.33`.
  - **Hypothetical median-page paid check:** Even if our homepage fixed its 4-second bounce and hit Class 9's 3.8% SaaS median landing-page signup rate (Unbounce, 2024) on our actual $0.56 Reddit CPC, signup CAC would be `$0.56 / 0.038 = $14.74`, and paying CAC at 4% conversion would be `$0.56 / (0.038 x 0.04) = $368.42`.
- **Planned free channels (teammates' friends, Columbia CS communities, Divv launch):** **$0 cash** per signup. This is not fully loaded because it leaves out team time, and personal circles stop scaling once we exhaust them.

### ARPU, gross margin, churn, and LTV

Formulas (Class 11):
- `ARPU = revenue in the period / paying customers in the period`
- `Gross margin = (revenue - COGS) / revenue`
- `Monthly churn = customers lost in the month / customers at the start of the month` (shortcut: `Lifetime = 1 / churn`)
- `LTV = (ARPU x gross margin) / monthly churn`

Our modeled inputs and arithmetic:

- **ARPU (ASSUMPTION):** **$5.00/month** (one paying owner buys one $5 pack per month).
- **COGS and gross margin:** Direct monthly COGS per paying owner is Stripe's fee (`0.029 x $5.00 + $0.30 = $0.445`) plus $0.00 in per-user AI calls plus their hosting share (`$45.00 / 100 active users = $0.45`, ASSUMPTION), totaling **$0.895**. Monthly gross profit per paying owner is `$5.00 - $0.895 = $4.105`, so **gross margin** is `($5.00 - $0.895) / $5.00 = $4.105 / $5.00 = 82.1%`.
- **Freemium base-hosting check:** Because $45/month covers all free and paid users together, covering the $45 paid hosting bill at `$4.555` net per $5 pack (after the $0.445 Stripe fee) takes **10 paying owners** (`$45.00 / $4.555 = 9.88`), or about 250 active users at 4% conversion. Below that count, we must stay on Vercel Hobby ($0) and Supabase Free ($0) or base hosting exceeds revenue.
- **Monthly churn (ASSUMPTION):** We fix the definition as any paying owner who buys no credit pack in a calendar month. Because we have 0 payers and credit packs renew less reliably than auto-billed subscriptions, we assume **15% monthly churn** (average lifetime = `1 / 0.15 = 6.7` months).
- **LTV:** At 15% churn, `LTV = ($5.00 x 0.821) / 0.15 = $4.105 / 0.15 = $27.37`.

Because we do not know our churn and LTV moves sharply with it (Class 11 slide), here is the sensitivity range:

| Monthly churn | Average lifetime (`1 / churn`) | LTV (`$4.105 / churn`) |
|---|---|---|
| 10% | 10.0 months | $41.05 |
| 15% (our ASSUMPTION) | 6.7 months | $27.37 |
| 25% | 4.0 months | $16.42 |

**Non-subscription check (Class 11 formula: `LTV = margin per order x orders per customer`):** Credit packs are not auto-renewing subscriptions. If a buyer purchases only 2 packs total (ASSUMPTION, downside case), LTV is `$4.105 x 2 = $8.21`.

### Payback period and LTV:CAC

Formulas (Class 11): `Payback = CAC / (ARPU x gross margin)` and `LTV:CAC = LTV / CAC`. The Class 11 slide calls 3:1 LTV:CAC "a rule of thumb, not a target" at seed stage and recommends leaning on payback period instead because it does not depend on multi-year churn guesses.

| Scenario | CAC per paying customer | Payback (`CAC / $4.105`) | LTV:CAC (`$27.37 / CAC`) |
|---|---|---|---|
| Paid Reddit ad (observed: 0 traceable signups) | Undefined | Infinite | 0 |
| Paid Reddit ad (generous: credits Nov 25 signup) | $2,500.00 | 609.0 months | 0.01:1 |
| Blended all-time ($100 / 3 real signups, 4% pay) | $833.33 | 203.0 months | 0.03:1 |
| Hypothetical median page ($0.56 CPC, 3.8% signup, 4% pay) | $368.42 | 89.7 months | 0.07:1 |
| Free channels (friends, campus, Divv) | $0 cash (excludes team time) | Immediate on cash | Not defined on $0 cash |

**At any price, paid ads cannot pay back for us now, so growth must come from free channels, and we do not charge until the skill library exists.** To pay back in 12 months at `$4.105/month`, paying CAC would have to stay under `$49.26` (`12 x $4.105`), which at 4% paid conversion means under `$1.97` per signup (`$49.26 x 0.04`). At our observed `$0.56` Reddit CPC, `$1.97` per signup requires `28.4%` of ad clicks to sign up, more than seven times the 3.8% SaaS median, while our observed rate was 0%. Even if we hit 10% churn ($41.05 LTV) or charged a much higher pack price, paid ads still lose money on our current funnel.

Growth therefore has to come from $0-cash channels: each teammate messaging friends who use Claude Code or Codex, Columbia CS communities, Mansi's Dec 4 Divv launch, and later sponsored challenges that bring their own audience. Revenue before Demo Day (Dec 18) will be $0 because we will not charge before the skill library exists. Even if we reach the course target of 100 real users by Demo Day and turned billing on immediately, 3% to 5% conversion (Class 11 benchmark) is only 3 to 5 paying owners ($15 to $25/month gross revenue). Our job before Demo Day is real challenge entries, not billing.

### Assumptions

| Assumption | Value | Why we chose it | What would change it |
|---|---|---|---|
| Hosting budget (ASSUMPTION) | $45/month | HW5 paid-plan planning scenario ($20 Vercel Pro + $25 Supabase Pro) | Actual Vercel and Supabase invoices (free tiers are $0/month) |
| Hosting share per active user (ASSUMPTION) | $0.45/month (100 active users) | Course target is 100 real users by Demo Day | Actual active user count and actual hosting bill |
| Value of one winning skill (ASSUMPTION) | Up to $20 | 1 hour saved at $20/hour; 0 pricing interviews yet | Pricing interviews asking what owners spend in time and tools now |
| Free-to-paid conversion (ASSUMPTION) | 4% of signups pay | Midpoint of Class 11's 3% to 5% freemium benchmark within six months | Real conversion once the skill library and checkout exist |
| ARPU (ASSUMPTION) | $5.00/month | One $5 credit pack per paying owner per month | Observed pack purchase frequency once buyers exist |
| Monthly churn (ASSUMPTION) | 15%/month (6.7-month lifetime) | Conservative guess for credit packs with 0 payers; skipped month counts as lost | Repeat purchase rate of real buyers (downside ASSUMPTION of 2 packs total gives $8.21 LTV) |

## 5. Price test (optional)

We have not run a price test as of Dec 3, 3:17 PM ET, because 0 real users have entered a challenge and we have no winning skill to deliver. Testing a price before anyone has seen a real winning skill would only collect hypothetical guesses.

Once our first real challenge finishes and produces a winning skill, we plan two small steps:

1. **Five entrant interviews:** Show the winning skill and its check results, name the **$5 for 5 credits** price, and ask what they spend in time and money on agent setups now. Following the Class 11 slide, we will not ask "would you pay $5?", and we will discount stated intent by the 21% average willingness-to-pay overstatement (Schmidt and Bijmolt, 2020).
2. **Test-mode Stripe link:** Add a "Buy 5 credits ($5)" button on the winning skill page pointed at a Stripe Payment Link in test mode (no real card charged) and count clicks from real entrants. Turn on live charges only after the skill library delivers real downloadable skill files.

Next, the team must confirm or change the **$5 for 5 credits** price and decide whether entering and voting stay free permanently, finish getting PR #98 live and open one real challenge, and run our first free outreach wave to get real entries.
