# Gable: Demand Strategy

How we get our first signups. Every link we post has a lowercase UTM so we can see what works in Google Analytics. This is a living document: we update it before class every Friday.

## This week (update before class every Friday)

### Week of Dec 3 (update)

- **What we did:** moved outreach to two Columbia housing groups on Facebook (98.6K and 41.5K members). Sam posted in both on Dec 3 offering to set up listings for students who are subletting (see "Outreach" below and `hw9-ad-result-and-cold-start/cold-start-strategy.md`).
- **What worked (numbers):** Facebook posts: too early; we read them on Dec 10. Overall, Gable had **54 signed-up users** as of Dec 4, and they came from in-person outreach, not from the ad (0 signups). Asking people face to face is what works so far, so we keep doing it alongside the posts.
- **What we're changing:** no more paid ads until the sign-up path is fixed. Outreach now means posting where students already offer sublets and doing the listing work for them.

### Week of Nov 20 (update)

- **What we did:** published our first paid ad on Reddit and ran it for 7 days. Added campaign tracking so every new account saves which link brought it. Turned off email confirmation so signups are not capped at 2 an hour. Michelle built chat (group and individual), clearer picture buttons and a more intuitive UI.
- **What worked (numbers):** the ad delivered clicks as planned: 8,676 impressions, 68 clicks (about 60 expected), $81.27 spent. **0 signups**: the only two tagged accounts were our own tests. Ad = FAIL against our bar (2 or fewer).
- **What didn't:** the ad. People clicked and none made an account. Our usability testers had the same trouble: all 3 tried to sign in before they had an account.
- **What we're changing:** stop paid ads (campaign off). Fix the sign-up path and first page before spending again (backlog #1). Go back to outreach for supply, as in `hw9-ad-result-and-cold-start/cold-start-strategy.md`. We read results from Supabase by campaign tag (`aditya_adtest_nov2026`) because it is more reliable than Google Analytics, which counted 1 key event from the ad where Supabase counted 0 real signups.

### Week of Nov 13 to Nov 19

- **What we did:** Michelle engaged on Reddit (liked some posts). We finished the automatic welcome email, so everyone who joins the waitlist now gets an email right away. We wrote the experiment card for our first paid ad (below).
- **What worked (numbers):** nothing measurable yet. We have 0 signups from our posts.
- **What didn't:** we have no signups yet, including from the three Reddit posts from Oct 23. Also, the old landing pages (`/verified`, `/summer`, `/together`) now redirect to the homepage, so the links in the posts below land on the homepage, not the page each post was written for.
- **What we're changing:** we're switching from data scraping to outreach, asking students directly to post their sublet on Gable and to join the waitlist. We're sending paid traffic to the homepage, which has one clear email signup.

## Paid ad: Reddit test (Nov 2026)

- **Owner:** Michelle Mai, who owns the ad account and the card.
- **Card:** [hw8-ad-experiment/experiment_card.md](hw8-ad-experiment/experiment_card.md)
- **Why Reddit:** Meta treats rental search ads as Housing ads and blocks age and interest targeting, so we moved the test to the student subreddits we already post in.
- **Message:** a Columbia-community voice: "Find a sublet through the Columbia community", places posted by other students, tell us what you need and we show what fits, and you can list your own place.
- **Audience:** students and recent grads, about 18 to 30, through r/columbia, r/nyc_sublets and r/nycollegestudents (not r/NYCapartments: mostly non-students).
- **Budget and length:** $100 lifetime, 7 days, start Nov 20, end Nov 27.
- **Link:** `https://www.gable.fit/?utm_source=reddit&utm_medium=paid&utm_campaign=aditya_adtest_nov2026`
- **Result:** FAIL. 68 clicks, 0 signups, $81.27 spent (Nov 22 to Nov 28 on the dashboard). See section 9 of the card. Ad is off.

## Outreach: Columbia Facebook groups (new)

- **Channel:** posts in Columbia Facebook housing groups. We start with one: Columbia University Off-Campus Housing (98.6K members, about 600 posts a month).
- **Who owns it:** Sam Hearst.
- **What we say and where:** we are Columbia students building Gable, a free sublet site for the Columbia community, and we will set up your listing for you. First post, Dec 3:

  > Columbia/Barnard students: if you're subletting your room for spring or summer, I'm building Gable with a few other Columbia students, a free sublet site just for our community. I'll set up your listing for you, takes 5 min. Comment or message me!

- **How many touches:** 2 posts in 2 groups on Dec 3: Columbia University Off-Campus Housing (98.6K members, run by CampusCribz) and Columbia University Off-Campus Housing (NYC) (41.5K members, run by Amber, open to the public). Both groups are run by housing companies, so either post may be removed. Next: a students-only Columbia or Barnard group, and a repost with a photo if these sink.
- **Bar for success (set before we start):** within 7 days, at least 3 replies and at least 1 listing live on Gable. 0 replies is a fail.
- **How we track it:** `https://www.gable.fit/?utm_source=facebook&utm_medium=post&utm_campaign=fb_groups` (the second group's link adds `&utm_content=group2`), read in Google Analytics and in Supabase by campaign tag, plus comments and messages on each post.
- **What happened:** posted Dec 3; we read the result on Dec 10. **Keep, change the message, or stop:** decide on Dec 10 against the bar above. We are doing the listing work for people because asking them to post on their own was too daunting and the Reddit ad got 0 signups.

## Traffic owners

| Owner | Channel | What they do |
|---|---|---|
| Michelle Mai | Reddit | Posts and replies in the NYC housing subreddits below |
| Sam Hearst | Facebook and Instagram | Posts in NYC and school housing groups |
| Lookman Mustapha | Blog on the Gable site | Writes the blog post and links it from posts |

## Communities

Reddit, where students looking for an NYC sublet already ask for help. Several NYC subs ban self-promotion or moving questions (r/AskNYC rules 3 and 6, r/movingtoNYC), so posts with a link go to student and housing subs that allow them.

- [r/NYCapartments](https://www.reddit.com/r/NYCapartments/)
- [r/nycollegestudents](https://www.reddit.com/r/nycollegestudents/)
- [r/nyu](https://www.reddit.com/r/nyu/)
- Next: r/columbia, r/barnard, r/nyc_sublets (check each sub's rules first)

UTM format: `?utm_source=<channel>&utm_medium=<post-type>&utm_campaign=<campaign>`, all lowercase.
Example: `https://www.gable.fit/together?utm_source=reddit&utm_medium=post&utm_campaign=together`

Each post is useful on its own first, says plainly that we're students building Gable for a class project, and puts the link last. One campaign per post, so signups by `utm_campaign` tell us which promise and which community pull.

## First 3 posts (posted)

All three by Michelle Mai on October 23, 2026.

| # | Where | Promise | Post | Link to edit in |
|---|---|---|---|---|
| 1 | r/NYCapartments | Sublet for two | [post](https://www.reddit.com/r/NYCapartments/comments/1xdk7k7/students_looking_for_a_sublet_with_a_friend_how/) | `https://www.gable.fit/together?utm_source=reddit&utm_medium=post&utm_campaign=together` |
| 2 | r/nycollegestudents | Parents | [post](https://www.reddit.com/r/nycollegestudents/comments/1xdlt94/parents_helping_a_student_find_an_nyc_sublet_what/) | `https://www.gable.fit/summer?utm_source=reddit&utm_medium=post&utm_campaign=parents` |
| 3 | r/nyu | New to NYC | [post](https://www.reddit.com/r/nyu/comments/1xdm28t/students_new_to_nyc_how_did_you_pick_a/) | `https://www.gable.fit/summer?utm_source=reddit&utm_medium=post&utm_campaign=new_to_nyc` |

The posts went up with bare links (`/verified`, `/summer`, `/together`). Edit each post body to the link above so it lands on the matching page and shows up by campaign in Google Analytics. `/summer` is the closest page for parents and new-to-NYC students until those get their own pages.

### Post 1: r/NYCapartments

> **Title:** students looking for a sublet with a friend, how do you find two rooms with the same dates?
>
> When I was looking for a sublet last summer, I noticed almost every listing was for one room. If you're moving with a friend, you either find a 2BR that's gone in a day or end up in two different apartments. What seemed to help people: searching by both your dates first, splitting the budget per person upfront, and asking the lister if the second room is actually free.
>
> I'm a senior at Columbia working on Gable for a class project, and we're starting with students. Has anyone found a sublet for two? [link]

### Post 2: r/nycollegestudents

> **Title:** parents helping a student find an NYC sublet, what made you trust a listing?
>
> When I was looking for a sublet last summer, many posts I read were from parents trying to help, and one question kept coming up: how do you know it's real before you pay? What seemed to help: a live video tour, looking the building up on HPD, getting dates and rent in writing, and never paying by Zelle.
>
> I'm a senior at Columbia working on Gable for a class project, so parents can see what's been checked on a listing. We're opening to students first. Parents, what would you want to know? [link]

### Post 3: r/nyu

> **Title:** students new to NYC, how did you pick a neighborhood before you'd ever been here?
>
> When I was looking for a sublet last summer, I read a lot of posts from students moving here for the first time, and the hardest part for them was that neighborhood names meant nothing yet. What seemed to help: picking by commute to campus or work instead of vibe, checking the address on HPD, and asking on here which areas were easy to live in.
>
> I'm a senior at Columbia working on Gable for a class project, so each listing shows your commute and what's been checked. We're opening to students first. What do you wish you'd known? [link]

## Next posts (drafts)

For `/verified` and `/summer`. Post them in subs that allow links, like r/columbia or r/barnard.

### Draft A: /verified

- Where: r/columbia
- Owner: Michelle Mai
- Link: `https://www.gable.fit/verified?utm_source=reddit&utm_medium=post&utm_campaign=verified`
- Date posted: TODO
- Text:

> **Title:** student here, what helped me spot fake sublets last summer
>
> I was looking for a sublet last summer, and finding listings wasn't the hard part. Figuring out which ones were real was. Stuff that actually helped: reverse image searching the photos, looking the address up on HPD, asking for a live video tour, and never sending money before seeing a lease.
>
> I'm a senior at Columbia, and for a class project I'm working on Gable, a search that shows what's been checked on each listing. We're opening to students first, would love to know what you'd want from it: [link]

### Draft B: /summer

- Where: r/barnard
- Owner: Michelle Mai
- Link: `https://www.gable.fit/summer?utm_source=reddit&utm_medium=post&utm_campaign=summer`
- Date posted: TODO
- Text:

> **Title:** students moving to NYC for the summer, how do you find a place without seeing it first?
>
> Last summer I had to find a place in NYC without being able to see it in person, and it was honestly so stressful. What ended up helping me (mostly from reading Reddit): searching by my exact dates first, picking a neighborhood based on my commute, and getting someone local to look at it before I paid anything.
>
> I'm a college student at Columbia, and for a class project I'm building Gable to make this less of a headache for students. We're opening to students first. Any tips I missed? [link]

## Blog post

- **Title:** How to Find Your Dream Sublet in NYC (was "Dream Apartment"; Gable is sublets only for now)
- **Owner:** Lookman Mustapha
- **Status:** Live once this change is deployed.
- **Path:** `/blog/how-to-find-your-dream-sublet-in-nyc` (copy in `src/content/blog.ts`). The old `/blog/how-to-find-your-dream-apartment-in-nyc` redirects here.
- **Link:** `https://www.gable.fit/blog/how-to-find-your-dream-sublet-in-nyc?utm_source=reddit&utm_medium=post&utm_campaign=dream_sublet`
- **Outline:**
  1. Decide what you want before you open an app (exact dates first)
  2. Know what you should pay, and when: nothing before you sign, about one month's deposit, no broker, the rent-stabilized 10% cap
  3. Search at the right time, with your papers ready
  4. Pick your neighborhood by your commute
  5. Look in a few places, not twenty
  6. Figure out which listings are real (links to `/verified`)
  7. Check the building without visiting: HPD Online, bedbug history, rent stabilization
  8. Tour it like you already live there, including from out of town (links to `/summer`)
  9. Make sure the sublet is allowed
  10. Before you sign the sublease
  11. The short version: an 8-step checklist
- **How it brings signups:** each linked section goes to its landing page with `utm_source=blog&utm_medium=post&utm_campaign=dream_sublet`, and the post ends with the waitlist form (signups saved with `page=blog`).

## Welcome email

Sent once, right after someone joins the waitlist.

**How it is sent:** signups are saved to the `signups` table in Supabase. TODO: connect a new row in that table to an email service so the welcome email sends automatically (for example, a Supabase database webhook that calls Resend).

**Subject:** Thanks for signing up for Gable

> Hi there,
>
> Thank you so much for signing up for Gable.
>
> We're three Columbia students building this from our own experience with subleasing in New York, and from talking to a lot of people about how hard it is to find a place that's actually real.
>
> We'll email you as soon as Gable is ready to use. In the meantime, just reply to this email if there's a feature you'd like us to add or if you have any questions.
>
> Michelle, Lookman, and Sam
> The Gable team
