# SettleWise — Demand Strategy (Fall 2026)

**Planning period:** October 22–December 13, 2026 (remaining semester)  
**First execution deadline:** Sunday, October 25, 2026  
**Product:** SettleWise — an apartment-search web app helping renters find and compare apartments more confidently.  
**Primary goal:** Bring relevant apartment hunters to SettleWise's homepage and landing pages, learn from their problems, and convert interested visitors into email signups and, as features become available, active users.

> **Planning assumptions:** This plan covers the remaining Fall 2026 semester, with weekly Sunday checkpoints. The exact course end date and the blog article taxonomy on **class 6, slide 45** should be confirmed against the course materials. Article formats below are practical working categories, **not a verified transcription of slide 45**. All reach and conversion targets are estimates, not actuals. Replace `[TBD]` entries with live links after publishing; do not represent scheduled work as completed.

## 0. Dec 4 to Dec 14: what happened, and what's next (updated for HW 10)

**Where we are (Dec 14):** 18 signups and 7 active users (`/api/metrics`, team accounts excluded). The class target is 100 by Demo Day (Dec 18). Our GA4 funnel for Nov 16 to Dec 13 is 306 visitors → 6 started sign up (2%) → 3 signed up → 3 compared apartments. The biggest drop is still the homepage's first screen (`hw10-cold-start-and-analytics/analytics-snapshot.md`).

| Channel | What we planned (Dec 4) | What happened (Dec 4 to 14) | Decision |
|---|---|---|---|
| **A. Campus DMs** (personal) | One follow-up on each DM | **4 DMs sent, one per teammate, all confirmed sent. 0 replies, 0 sessions, 0 signups.** Finals week. | **Keep:** one follow-up each, offering to do it together on a 5-minute call. At Demo Day, invite classmates who are apartment hunting. |
| **B. Reddit** (one-to-many) | 3 comparison replies, no posts | **Not sent.** We also planned a Columbia group message, which wasn't sent either. 0 sessions from Reddit. | **Move to this week:** Izum writes 3 replies with the comparison in the comment. |
| **C. Meta ad** (paid) | Stopped until the homepage is fixed | Stopped | **Stay stopped** until the demo build's first screen is tested |

**Build:** we're revising the product for the final demo on Dec 18 (Demo Day) instead of running new channels this week.

**Next week:** DM follow-ups, 3 Reddit replies, Demo Day invites, then re-measure visit → `signup_started` by UTM source.

## 0b. Nov 20 to Dec 4: what happened (HW 9 update)

**Where we are (Dec 4):** 18 signups and 6 active users (`/api/metrics`, team accounts excluded), almost all people we know. Our $100 Meta ad (Nov 19 to 26) brought 370 clicks and 1 signup, a FAIL against our bar (section 9 of `hw8-ad-experiment/experiment_card.md`). The biggest drop was on our homepage. Our cold start type is "good product, no distribution" (`hw9-ad-result-and-cold-start/cold-start-strategy.md`).

### What happened with each channel, and what we'll do

Bars were set before we started (channel cards below, and the cold start plan). Sessions and signups are from Google Analytics by source, Nov 20 to Dec 4.

| Channel | What we planned | What happened | Decision |
|---|---|---|---|
| **A. Campus DMs** (personal) | 25 DMs (Nov 20–26), then 1 DM per teammate (Dec 1–3) | Nothing in Thanksgiving week. Dec 1–3: **4 DMs sent, 0 replies, 0 sessions, 0 signups.** | **Keep, change the message:** one short follow-up, offering to help in person or on a 5-minute call |
| **B. Reddit** (one-to-many) | 10 comparison replies | **3 posts** instead of replies; **moderators removed 1.** **0 sessions** from Reddit, 0 signups | **Change the message:** reply to people already asking for help, with the comparison written in the comment. Read each community's rules first. No more standalone posts. |
| **C. Meta ad** (paid) | $100, 7 days, bar of 8+ signups | 79,036 impressions, 370 clicks (0.47%), 284 sessions, **1 signup**, $99.80. **FAIL.** | **Stop** until the homepage's first screen is rewritten and tested with 5 strangers (backlog #1) |
| **Blog** | 1 post a week | **5 posts live** (Nov 3 to Nov 24). Two came out in this period (Nov 19, Nov 24). | **Keep.** Share each new post with a UTM link. |
| **Social media** (Instagram, TikTok, Facebook, X) | 2–3 posts a week (Oct plan) | **No posts** in this period | **Paused** while we focus on the product and direct outreach |

**Research:** we ran **2 more user tests** after Nov 28. Sitting with people is still the only thing that has reliably gotten someone to compare their apartments.

**Next week:** follow up once on the 4 DMs, write 3 comparison replies on Reddit (no posts), and keep the blog going. No paid ads until the homepage fix is tested. We'll plan a Shortlist Night for January, when spring moves peak.

*The channel cards and first messages below are the plan we set on Nov 20, kept so the bars stay visible.*

### Channel cards

| | **A. Campus DMs** (personal) | **B. Comparison replies on Reddit** (one-to-many) | **C. Meta ad** (paid) |
|---|---|---|---|
| **Owner this week** | Izum (each teammate DMs the people they know) | Izum | See the experiment card (Part 1). We don't touch it until the 7 days are up. |
| **Where, and the rules** | Columbia classmates moving for spring, our 5 usability testers and one friend from each of our 5 interviewees. Personal messages only, never a list or group blast. We ask before posting in any group. | r/NYCapartments, r/AskNYC, r/columbia: posts where someone is choosing between 2–3 apartments. **Before the first reply, read each sidebar and write its self-promotion rule here:** r/NYCapartments: _not yet checked_, r/AskNYC: _not yet checked_, r/columbia: _not yet checked_. No link where links aren't allowed. | Meta, Special Ad Category: Housing |
| **Landing page** | `https://settlewise.group/students-on-a-budget?utm_source=dm&utm_medium=personal&utm_campaign=hw9_coldstart&utm_content=campus` | `https://settlewise.group/compare-apartments?utm_source=reddit&utm_medium=community&utm_campaign=hw9_coldstart&utm_content=comparison_reply` | Per the experiment card |
| **Volume** | 5 DMs a day for 5 days = **25 touches**. One follow-up after 3–5 days, then stop. | **10 replies** over the week, at most 2 a day, with no two replies saying the same thing | Fixed budget |
| **Success bar (set before we start)** | 25 touches → 10 replies → 5 signups → **3 activated** | 10 replies → 15 sessions → 2 signups → **1 activated** | Pass bar on the experiment card |

The **Shortlist Night** invite (`hw9-ad-result-and-cold-start/cold-start-strategy.md`) goes out through channel A. RSVPs are tracked in the sign-up sheet, not here.

### First messages

Every message has the four parts from Class 10: something specific about them, who we are, one small ask, and an easy out.

**A. Campus DM (Instagram, WhatsApp or iMessage, to someone we know):**
> Hey [name], you mentioned you're looking for a place for January. I'm building SettleWise with three classmates for our Columbia startup class. It puts the StreetEasy listings you've already found side by side and ranks them by what matters to you. Would you try it on the 2–3 places you're deciding between and tell me where it gets confusing? Takes about 5 minutes. No worries at all if not. [campus link]

**A. Follow-up, once, 3–5 days later:**
> No pressure on this. If you've already picked a place, congrats! And if you're still deciding, the offer stands. [campus link]

**A. Asking an interviewee for a friend:**
> Hi [name], thanks again for talking to us about your apartment search in October. We built a tool from what you and others told us. Do you know one person who's apartment hunting right now and might want help comparing their options? Happy for you to just forward this. [campus link]

**B. Reddit reply (the comparison is written in the comment, so it helps without a click):**
> I put your three side by side:
> - **[Apt 1]:** $[rent], [net effective rent if there's a free month], [what the listing leaves out, e.g. no laundry info]
> - **[Apt 2]:** ...
> - **[Apt 3]:** ...
>
> Based on what you said matters ([their priorities]), [Apt X] comes out ahead, mainly because [reason]. Before signing, I'd ask the broker about [missing detail] and [fee].
>
> *Disclosure: I'm a Columbia student building a free tool that does this comparison (SettleWise). Happy to share it if that's useful, no worries if not.* [link only where the subreddit allows it]

### Results log (fill in every Friday from GA4, by UTM source and campaign)

| Week ending | Channel | Touches | Replies / sessions | Signups | Activated | What we learned |
|---|---|---:|---:|---:|---:|---|
| Nov 19 (Nov 13–19) | All channels | Not logged (outreach starts Nov 20) | 61 sessions | 3* | 1* | Tracking works end to end, but we can't yet see a single stranger sign up. *Likely our own 2 tracking-test signups on Nov 18; these events went live Nov 16.* |
| Dec 4 (Nov 20–Dec 4) | A. Campus DMs | 4 DMs | 0 replies, 0 sessions | 0 | 0 | A cold ask is easy to ignore in the last week of the semester. |
| Dec 4 (Nov 20–Dec 4) | B. Reddit | 3 posts (1 removed) | 0 sessions | 0 | 0 | Posts that offer a tool read as self-promotion. Reply with help instead. |
| Dec 4 (Nov 19–26) | C. Meta ad | 79,036 impressions, 370 clicks | 284 sessions | 1 | 0 | People clicked but left the homepage within ~3 seconds. |
| Dec 14 (Dec 4–14) | A. Campus DMs | 4 DMs (confirmed sent) | 0 replies, 0 sessions | 0 | 0 | Finals week; nobody replied. Next: follow up and offer to do it together. |
| Dec 14 (Dec 4–14) | B. Reddit | 0 (planned replies not sent) | 0 sessions | 0 | 0 | We didn't do it. Moved to this week. |

We write actuals here, zeros included. We never estimate a number we can't see.

---

*The plan below is the original October 22 semester plan. Section 0 above replaces its channel priorities from Nov 20 onward. Social posting is paused for now (see section 0); when it restarts, every post carries a UTM link (`utm_source=instagram`, `tiktok`, `facebook` or `x`).*

## 1. Weekly responsibility for traffic

Sami owns social content and distribution. Izum owns community engagement, the email program, and the first blog post. Both are responsible for bringing qualified visitors to SettleWise, not just creating content. **Sunday is the shared reporting and deliverable deadline each week.**

| Week (Monday–Sunday) | Traffic owner(s) | Sami — social | Izum — communities, email, blog | Sunday checkpoint |
|---|---|---|---|---|
| Oct 19–25 | Sami + Izum | 1 Instagram/TikTok post + 1 Facebook/X post | Join relevant discussions without promotional links; launch automated welcome email; publish first blog about renter complaints | Oct 25 |
| Oct 26–Nov 1 | Sami + Izum | 2 short-form posts + 1 Facebook/X post; test a renter-pain-point hook | Reply helpfully in 3–5 threads; share a resource only where permitted; publish blog #2; send Sunday project update | Nov 1 |
| Nov 2–8 | Sami + Izum | 2 short-form posts + 1 Facebook/X post; test carousel vs. video | Engage in 3–5 discussions; publish blog #3; send Sunday update | Nov 8 |
| Nov 9–15 | Sami + Izum | 2 short-form posts + 1 Facebook/X post; highlight a useful apartment-search checklist | 3–5 discussions; publish blog #4; invite interested renters to give feedback | Nov 15 |
| Nov 16–22 | Sami + Izum | 2 short-form posts + 1 Facebook/X post; share a product demo if ready | 3–5 discussions; publish blog #5; send development update | Nov 22 |
| Nov 23–29 | Sami + Izum | 1–2 short-form posts + 1 Facebook/X post; seasonal moving advice | 2–4 discussions; publish blog #6; Sunday email, adjusted for Thanksgiving week | Nov 29 |
| Nov 30–Dec 6 | Sami + Izum | 2 short-form posts + 1 Facebook/X post; repeat best-performing topic | 3–5 discussions; publish blog #7; request product feedback | Dec 6 |
| Dec 7–13 | Sami + Izum | 2 short-form posts + 1 Facebook/X post; semester recap and next steps | 3–5 discussions; publish blog #8; final newsletter and channel review | Dec 13 |

**Continuity rule:** If one person is unavailable, the other publishes the minimum viable weekly deliverable and logs the change. The remaining teammates can review links, contribute content ideas, and respond to product feedback, but are not listed as accountable traffic owners without agreement.

## 2. Target communities and expected reach

Our priority audience is students, recent graduates, first-time renters, and people currently searching for apartments, especially in NYC. We will first listen and contribute useful answers. We will **not drop unsolicited links** or post the same promotion in multiple communities. Check each community's current self-promotion rules before linking SettleWise.

| Community | URL | Why relevant | Estimated views of an individual relevant contribution* | Initial approach |
|---|---|---|---:|---|
| r/AskNYC | https://www.reddit.com/r/AskNYC/ | NYC neighborhood and renting questions | 100–1,500 | Answer questions with specific, non-promotional guidance |
| r/NYCapartments | https://www.reddit.com/r/NYCapartments/ | Active NYC apartment seekers | 100–1,000 | Join discussions about searching, applications, and scams |
| r/Columbia | https://www.reddit.com/r/columbia/ | Students dealing with housing searches | 50–500 | Help with student-specific apartment-search questions |
| r/Apartmentliving | https://www.reddit.com/r/Apartmentliving/ | Renters discussing frustrations and practical issues | 100–1,000 | Identify recurring complaints; offer useful checklists |
| NYC student housing Facebook groups | [TBD — link to specific approved group] | Students and recent graduates finding roommates/housing | 50–500 | Ask admins about resource-sharing rules; join discussions |
| Columbia student / campus housing channels | [TBD — verify specific forum or group] | Focused student audience | 25–250 | Share tips or request interviews with moderator permission |

*These are **hypothetical per-post impression ranges for planning**, not verified membership counts or guaranteed views. Group access, algorithmic distribution, timing, and moderation may dramatically change results. Record actual impressions wherever the platform reports them. Avoid summing estimates as unique people because audiences overlap.

**Weekly community workflow (Izum):**
1. Monday: find 3–5 active conversations where renters discuss a specific problem.
2. Tuesday–Thursday: add thoughtful replies, questions, or advice. **First week (Oct 19–25): do not include SettleWise links.**
3. Friday: log recurring complaints, exact wording, and useful product insights (without storing personal identifying details).
4. In later weeks: post a blog or landing-page link only when it is directly helpful and explicitly allowed by the community.
5. Sunday: report conversations joined, estimated/actual reach, referrals, signups, and qualitative insights.

## 3. Social media posting strategy

**Channels and owners:** Instagram and TikTok are primary short-form channels; Facebook and X (Twitter) are secondary distribution channels. Sami creates and publishes content, while Izum contributes renter pain points gathered from community discussions.

**Week of October 19–25 — required initial deliverables:**
- **1 Instagram/TikTok concept:** Publish to Instagram, TikTok, or both. Topic: a relatable apartment-hunting frustration (e.g., comparing listings across tabs). Clear CTA: visit the appropriate SettleWise landing page.
- **1 Facebook/X post:** Share a concise renter tip or question and invite responses. Add a link only if the platform or group permits it.

**October 26 onward:** Target 2 short-form concepts and 1 Facebook/X post each week. Repurpose the same concept across channels when appropriate, rather than requiring entirely unique content for each platform. Alternate among renter frustrations, actionable tips, explainers, website/blog updates, and product demonstrations when functional.

| Week ending | Instagram/TikTok concept | Facebook/X concept | Published post URLs |
|---|---|---|---|
| Oct 25 | “What makes apartment hunting frustrating?” | “What is your biggest apartment-search pain point?” | IG: [TBD] · TikTok: [TBD] · FB/X: [TBD] |
| Nov 1 | Apartment search across too many tabs | Checklist: questions before touring | [TBD] |
| Nov 8 | Spotting suspicious listings | Poll: hardest part of NYC apartment search | [TBD] |
| Nov 15 | Hidden costs to check | Share a cost-comparison tip | [TBD] |
| Nov 22 | Demo or workflow preview (only if ready) | Ask for early feedback | [TBD] |
| Nov 29 | Holiday-season housing prep | Moving timeline tip | [TBD] |
| Dec 6 | Compare options with a structured checklist | Most useful renter resource | [TBD] |
| Dec 13 | Semester learnings and next steps | Recap and signup invitation | [TBD] |

**Link requirements:** As soon as a post is published, replace `[TBD]` with its public permalink. When available, add platform-specific UTM links to the website destination, for example:

`https://settlewise.group/[LANDING_PAGE]?utm_source=instagram&utm_medium=social&utm_campaign=fall2026_demand&utm_content=20261025_painpoint`

Use lowercase UTM values consistently. Use `utm_source=tiktok`, `facebook`, `x`, or `reddit` when applicable. Never invent live post URLs.

## 4. Blog strategy and editorial calendar

**Cadence:** **1 post every week**, beginning Sunday, October 25, for **8 planned posts** across the remaining semester. Izum owns the first blog post and the editorial schedule; Sami can turn each blog into short-form social content. Each blog should address a genuine renter problem and link naturally to a relevant SettleWise page.

**Working article formats (verify against class 6, slide 45):** pain-point/problem analysis, how-to guide, checklist/listicle, comparison, FAQ/explainer, case study or user story, product update, and roundup/recap. We will update the format labels if the slide specifies a different taxonomy.

**Published so far (as of Dec 4):**

| Published | Title | URL |
|---|---|---|
| Nov 3 | The FARE Act, Explained: Who Pays the Broker Fee in NYC Now? | https://settlewise.group/blog/fare-act-who-pays-the-broker-fee |
| Nov 10 | Questions to Ask on an NYC Apartment Tour That Listings Rarely Answer | https://settlewise.group/blog/questions-to-ask-on-an-apartment-tour |
| Nov 14 | Searching for an NYC Apartment From Another City or Country | https://settlewise.group/blog/searching-for-an-nyc-apartment-from-afar |
| Nov 19 | Checking a Building's Public Records: What They Can and Can't Tell You | https://settlewise.group/blog/public-building-records-what-they-can-tell-you |
| Nov 24 | How to Compare NYC Apartments Without Drowning in Tabs | https://settlewise.group/blog/compare-nyc-apartments-without-the-tabs |

The October calendar of planned titles was replaced by these. We'll keep one post a week while we can.

**Blog production routine:** Monday collect questions; Tuesday select an angle; Wednesday draft; Thursday fact-check and review; Friday format/SEO and prepare accompanying social clips; Sunday publish and add URL to this file. Use descriptive headings and a single relevant email-signup CTA. Do not manufacture testimonials or imply features already exist if they do not.

## 5. Email strategy: welcome, updates, lifecycle

**Owner:** Izum. **Initial deadline:** automated welcome email active by Sunday, October 25.

**Email types**

| Trigger / timing | Audience | Message | Action |
|---|---|---|---|
| Immediately after signup | New subscribers | Welcome to SettleWise; explain who the product is for and what updates they will receive | Reply with biggest apartment-search frustration or visit blog |
| Every Sunday, starting Oct 25 | Subscribers who opted into updates | Brief progress newsletter: one useful renter tip, latest blog post, and an honest product-development update | Read blog / share feedback |
| When a feature is genuinely released | Subscribers interested in that feature | Explain the released feature, who benefits, and how to use it | Try feature |
| ~7 days after signup, if practical to automate | Subscribers who have not engaged | Send one helpful tip or quick survey, without pressure | Give feedback / visit site |
| After first meaningful product use, if usage data and consent permit | Active users | Short follow-up asking what worked and what was confusing | Share feedback |

**Lifecycle stages:** (1) visitor → (2) email signup → (3) welcomed subscriber → (4) engaged reader or respondent → (5) early product user when features launch. Initially segment only by signup date and email engagement. Add feature-usage segmentation **only after the app reliably records that behavior, users have received appropriate privacy disclosures, and email permissions support it**.

**Minimum email setup:**
- Store subscribers through the approved signup form/provider and document consent.
- Trigger welcome email once per signup; test with a real test address.
- Send Sunday updates with clear sender identity, a valid unsubscribe method, and no misleading feature claims.
- Avoid collecting sensitive housing or financial information through email unless necessary and properly secured.
- Review delivery, opens (directionally), link clicks, unsubscribes, and replies. Prioritize clicks and responses over open rates because open tracking can be unreliable.

**Suggested welcome email content:**

**Subject:** Welcome to SettleWise — let's make apartment hunting easier  
**Body:** Thanks for joining SettleWise! We're building a simpler way to organize and compare apartment options. We'll share practical renter tips and occasional product updates. For now, we'd love to know: what's the most frustrating part of your apartment search? Just reply to this email. You can unsubscribe from updates at any time.

## 6. Measurement and experimentation

**Primary conversion:** completed email signup. **Primary acquisition measures:** landing-page sessions, community/site referrals, and visitors who sign up. **Qualitative metric:** recurring renter pain points identified through replies, interviews, and feedback.

| Metric | How measured | Initial planning target, not actual |
|---|---|---|
| Social content published | Public post URLs | Oct 25: 2 concepts; later: 3 concepts/week |
| Community interactions | Link to discussion + notes | Initial week: 3+ helpful discussions, no promotional links |
| Blog cadence | Published blog URLs | 1/week, 8 total from Oct 25–Dec 13 |
| Email delivery | Email provider logs | Welcome automation tested by Oct 25; weekly Sunday update |
| Website traffic | GA4 by UTM source/medium | Establish baseline in first 2 weeks, then improve best channels |
| Email conversion | GA4 signup key event ÷ sessions | Track weekly; set target once baseline exists |
| Qualified feedback | Reply form / opt-in interviews | At least 2 actionable renter insights per week |

**Weekly experiment:** Test one variable at a time—topic, post format, CTA, channel, or landing-page headline. Compare results at similar time windows; do not draw strong conclusions from very small samples.

**Sunday reporting template:**

| Week ending | Social post links | Community discussion links | Blog link | Newsletter sent? | Sessions by source | New signups | Top insight | Next experiment |
|---|---|---|---|---|---:|---:|---|---|
| Oct 25 | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] | [TBD] |

## 7. Immediate to-do list — Sunday, October 25

### Sami — social
- [ ] Draft one short-form renter-pain-point concept.
- [ ] Publish on Instagram and/or TikTok and save the direct public URL(s).
- [ ] Publish one Facebook or X post and save the direct public URL.
- [ ] Use trackable links where applicable; record any available reach and site visits.

### Izum — communities, email, and blog
- [ ] Identify and enter at least three relevant renter discussions; **do not drop SettleWise links yet**.
- [ ] Log community links, recurring complaints, and moderator/self-promotion rules.
- [ ] Activate and test the automated welcome email for new subscribers.
- [ ] Prepare the first Sunday email update, reporting only real progress.
- [ ] Publish blog #1 on common apartment-hunting complaints and add its live URL.

### Joint Sunday review
- [ ] Put every live social, discussion, and blog URL into this file.
- [ ] Verify signup forms and the signup tracking event function on the linked pages.
- [ ] Record available traffic and signup results; mark metrics unavailable rather than guessing.
- [ ] Choose the strongest pain point and one experiment for the next week.

## Reference

- [Course class 6 slides (see slide 45 for required article types)](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/classes/20261016_c6w6_fri_build-kickoff/class-6-slides.pdf)

_Last revised: December 14, 2026 (section 0 updated with Dec 4 to 14 results for HW 10). Original plan: October 22, 2026._
