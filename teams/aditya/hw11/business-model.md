# Gable (Team Aditya): Business model

**In one line:** searching Gable stays free. Students who sublet their room pay a flat **$15 per listing** when it goes live. While we are still getting our first listings, listing is free.

Numbers marked **assumption** are our own guesses, not measurements. We have no revenue and no paying listers yet. So the CAC and LTV in section 3 are a model to help us decide what to test, not a forecast.

## 1. Business model card

| | |
| --- | --- |
| **Who pays** | Columbia and Barnard students subletting their room or apartment (the listers). They pay to get their place in front of verified students, so the room doesn't sit empty. |
| **Who uses it for free** | Students looking for a sublet. Searching, saving and messaging stay free. |
| **The model** | **Fee per listing** (Class 11 suggested this for Gable: hosts pay a fee per listing, as on Furnished Finder). One flat payment per listing, no subscription. |
| **What the payer gets** | A listing that stays live until its end date, shown only to signed-in students with a school email, plus chat with interested students. |
| **Price** | **$15 per listing.** Free during launch, until we have 50 live listings (section 2). |
| **Test** | Once we pass 50 live listings, the next listers get a Stripe Payment Link for $15. We count how many pay (section 4). |

### Why a listing fee and not another model

- **Searchers have told us they won't pay to browse.** In our homework 3 interviews, Jasmine said she probably wouldn't pay just to browse listings. Emma turned down a hypothetical $10 fee. Marcus said he would only consider a small amount if it helped him avoid scams. None of them had ever paid for a housing-search platform ([homework 3 analysis](../hw3-interviews/04-analysis.md)). Charging searchers would put a gate on the side we already have: 54 signups as of Dec 4, all from in-person outreach.
- **The lister is the one losing money.** A student who leaves for the summer and can't find a subletter pays rent on an empty room. Saving that money is worth more to them than any search feature is worth to a searcher.
- **We can't take a cut of the rent yet.** Gable doesn't handle payments today. Lister and renter agree on rent and pay each other off the site. A take rate would be easy to skip, which is the risk the Class 11 slides warn about for marketplaces.
- **Ads need far more users than we have.** We have 52 active users (gable.fit/api/metrics, Dec 6). The Class 11 slides note that ads need millions of users.

### What we won't do

- No fees for searchers, and no paid placement that pushes a listing above better matches.
- No charge to the students who answered our Dec 3 Facebook posts. We promised them "a free sublet site," and we keep that promise for anyone who lists during launch.
- No selling contact details or data about who searched for what.

## 2. Pricing study: three lenses

### Cost: what one user costs us

Gable runs on Next.js on Vercel, with Supabase for accounts, listings and photos. Search uses one Claude call per message to turn what someone types into filters: `claude-haiku-5-5`, `max_tokens: 400`, with a keyword fallback if the call fails (`src/lib/search.ts` in the Gable repo).

| Item | Number | Cost |
| --- | --- | --- |
| Claude Haiku 5.5 price | $0.10 per million input tokens, $0.50 per million output tokens | |
| Tokens per search | About 1,000 in (the system prompt and schema are about 3,200 characters, plus the message) and about 200 out (capped at 400). **Assumption.** | |
| Cost per search | 1,000 × $0.10 per million + 200 × $0.50 per million | **$0.0002** |
| Searches per active user per month | 20. **Assumption.** | **$0.004 a month** |
| Worst case: every reply hits the 400-token cap | 1,000 × $0.10 per million + 400 × $0.50 per million = $0.0003 per search | $0.006 a month |
| Hosting and database | $0 if we stay on the free plans (Vercel Hobby, Supabase Free: 50,000 monthly active users and a 500 MB database). If we move to paid plans to charge money: Vercel Pro $20 a month plus Supabase Pro $25 a month = $45 a month. **Assumption:** we are on the free plans today; the team should confirm in the dashboards. | $0, or $45 / 52 ≈ $0.87 per active user a month |
| Payment fee on a $15 listing | Stripe Payment Links: 2.9% + 30¢ = $0.44 + $0.30 | **$0.74 per listing** |

**Result:** serving one user costs us well under 1 cent a month in AI calls. Hosting is $0 today and about $0.87 per active user if we move to paid plans. Cost does not limit our price. Any price above about $1 covers the Stripe fee and AI costs.

### Value: what it's worth to the payer

- **What listers do now:** they post in Facebook groups and group chats for free and hope someone answers. Our cold start research found most posts in Columbia University Off-Campus Housing (98.6K members) are students offering their own room, and a post is gone from the feed within a day.
- **What an empty room costs them:** one month's rent. **Assumption:** about $1,500 a month for a room near Columbia. We'll check this against the rents on the listings we collect. At that rent, a single week empty costs a lister about $1,500 × 12 / 52 ≈ $346.
- **So:** $15 is about 1% of one month's rent and about 4% of a week empty. If Gable fills a room even a few days sooner, the fee pays for itself.
- **What we don't know:** we haven't asked any lister about money yet. All of our interview money questions were for searchers. That's why section 4 tests the price with real payments instead of asking "would you pay $15?"

### Competitors: what the market has trained listers to expect

| Alternative | Price to list | What it includes |
| --- | --- | --- |
| Facebook groups (for example, Columbia University Off-Campus Housing) | Free | Big audience, no verification, posts drop out of the feed within a day |
| Craigslist rooms/shares and sublets/temporary | Free (Craigslist's posting-fee page charges $5 only for NYC apartment rentals) | Public, known for scams |
| Leasebreak | Free; a paid "Premium" featured option (price not shown publicly) | NYC sublets and lease breaks, 30-day minimum |
| Furnished Finder | $199 a year per listing; $219 from Jan 2, 2027 | Furnished monthly rentals, aimed at landlords and travel nurses |
| Doing nothing / asking friends | Free | Works when you have a trusted lead. For two of our five interviewees, a friend or relative solved housing without any search. |

Sources: [Craigslist posting fees](https://www.craigslist.org/about/Help/posting_fees), [Leasebreak FAQ](https://leasebreak.com/faq), [Furnished Finder 2027 pricing](https://support.furnishedfinder.com/hc/en-us/articles/43700974504475-Furnished-Finder-2027-Pricing-and-FAQs), all checked Dec 6, 2026.

### Price: $15 per listing

| Lens | What it says |
| --- | --- |
| Cost | Under 1 cent per user in AI calls, plus $0.74 Stripe per listing. Any price above about $1 covers it. |
| Rivals | Students list for free on Facebook and Craigslist. Landlords pay $199 a year on Furnished Finder. |
| Value | One week of an empty room is about $346 (**assumption**). |
| **Price** | **$15 per listing**: low enough to compare with "free plus hoping," and far below a week's rent. What students pay for is verified students and a listing that doesn't vanish from the feed. |

**Free during launch, on purpose.** Our cold start problem is supply: every usability tester said there weren't enough listings. Charging the first listers would slow down the side we're short on, and we promised our Facebook posts a free site. So listing is free until we have 50 live listings. After that, new listings cost $15.

## 3. CAC and LTV

We count a **customer** as a lister who pays for a listing. We have **none yet**, so every number below rests on assumptions. Signups so far are mostly searchers.

### CAC: customer acquisition cost

**CAC = acquisition spend ÷ new customers acquired**

| Channel | Spend | Result | CAC |
| --- | --- | --- | --- |
| Reddit ad, Nov 22 to 28 (homework 8 card, section 9) | $81.27 | 68 clicks, **0 signups** | **No CAC we can compute:** $81.27 / 0. Even our planned 3 signups would have meant $81.27 / 3 = $27.09 per signup, for a signup, not a paying lister. |
| Blended across all signups to Dec 4 | $81.27 cash | 54 signups (all from in-person outreach) | $81.27 / 54 = $1.51 per signup in cash. This leaves out team time, which we didn't track. |
| Concierge listing from Facebook posts (cold start plan) | $0 cash | First results Dec 10 | **Assumption:** 30 minutes of team time per listing we set up by hand. At $20 an hour (**assumption**) that's **$10 per listing**, fully loaded. |

### LTV: lifetime value of one lister

**LTV = net revenue per listing × listings per lister**

- **Net revenue per listing:** $15 - $0.74 (Stripe) ≈ $14.26. Serving one listing costs a fraction of a cent in AI calls, so gross margin is about 95%. If we move to paid hosting, that $45 a month is a fixed cost. It doesn't change with each listing, so it isn't counted here.
- **Listings per lister:** students sublet when they leave for a summer or a semester, then they graduate. **Assumption:** 1 listing per lister (base case) and 2 (optimistic: a summer and a semester abroad). We have no retention data.

| Case | Listings per lister | LTV |
| --- | --- | --- |
| Base | 1 | 1 × $14.26 = $14.26 |
| Optimistic | 2 | 2 × $14.26 = $28.52 |

### What the numbers say

| CAC | LTV:CAC, base | LTV:CAC, optimistic |
| --- | --- | --- |
| Concierge listing, $10 (assumption) | $14.26 / $10 = 1.4 | 2.9 |
| Reddit ad as planned, $27.09 per signup | 0.5 | 1.1 |
| Reddit ad as it happened, 0 signups | 0 | 0 |

- **Paid ads to find listers don't pay back.** Even at the ad's planned rate, a signup costs more than a lister is worth, and a signup isn't a paying lister. We stopped the paid ad after it failed (homework 9), and these numbers back that up.
- **Free channels can work, but only if we stay fast.** Facebook posts and in-person asks cost no cash. The concierge listing roughly pays back if it takes about 30 minutes of our time. If a listing takes more than about 42 minutes at $20 an hour, it loses money in the base case. So "List your room" needs to get quick enough that students list on their own.
- **The bigger lever is listings per lister.** If students who list once come back the next term, LTV doubles. Remembering their details for next time is cheap to build.

## 4. Optional: testing the price

- **Pay to list, with real money:** once we pass 50 live listings, new listers get a $15 Stripe Payment Link before their listing goes live. We only charge for a listing we actually publish, and we refund it if we take it down.
- **What we measure:** the share of listers who pay, out of those who reach the payment step.
- **Bar, set before results:** at least 3 of the next 10 listers pay $15 = keep the price. 0 of 10 = drop the price to $5 and run the test again.
- **Before that:** when we set up listings by hand from the Facebook posts (results Dec 10), we ask each lister what they paid, if anything, to list elsewhere and how long their last room stayed empty. We ask what they've actually spent, not "would you pay $15?"
