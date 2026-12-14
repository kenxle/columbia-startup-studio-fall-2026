# SettleWise: Backlog (HW 9, Part 3)

**Ranked:** Tuesday, December 1, 2026 (first ranked Nov 20; re-ranked after the ad result and this week's builds)
**Inputs:**

- where our 5 usability testers got stuck (`hw7-usability-testing/usability_synthesis.md`), and what we said we'd change in that write-up (section 5)
- **our ad result** (section 9 of `hw8-ad-experiment/experiment_card.md`): 284 visits → 11 signup clicks → 1 signup
- the GA4 gaps in `growth-strategy.md`
- our earlier leftovers list (`docs/MVP_Handoff_Leftover.md` in the product repo)
- what shipped through Dec 1

**Spreadsheet:** the RICE arithmetic is in [`backlog_rice.csv`](backlog_rice.csv). Open it in Excel or Google Sheets and the Score column calculates itself.

**What "impact" means for us right now:** a new renter **reaches the comparison with 2+ of their own apartments, without help**. Only 2 of 5 testers reached that point, only 6 of our 18 signups are active, and the class only counts a user who has done the core action. Our ad showed that most visitors drop off even earlier, on the homepage. Anything that doesn't move that number, or help us see it, scores low on impact.

## Top 7, ranked by RICE

**Score = Reach × Impact × Confidence ÷ Effort.**

| Factor | Scale |
|---|---|
| Reach | 1, 2, 3, 5, 8, 13 (13 = every new user) |
| Impact | 3 massive, 2 high, 1 low |
| Confidence | 100% data, 80% reasoning, 50% guess |
| Effort | 1, 2, 3, 5, 8, 13, 21 |

🤖 = AI could help build or run it.

| Rank | Item | Type | Evidence | R | I | C | E | **Score** |
|---|---|---|---|---:|---:|---:|---:|---:|
| **1 ★** | **Rewrite the homepage's first screen.** Within 3 seconds, a visitor should see what they get: their own apartments side by side and ranked. Use one clear button and fewer words. | Activation | Ad result: 284 visits from the ad, but only 11 clicked a signup button and 1 signed up. Visits lasted about 3 seconds. P2 said the page had "so much going on." | 13 | 3 | 80% | 3 | **10.4** |
| 2 | **Show the Saving shortcut working on a real listing.** Add a 10–15 second looping video in the empty-group guide and the Saving shortcut modal: drag to the bookmarks bar, click on a listing, and the apartment appears. Add one line for "Can't see your bookmarks bar?" (⌘⇧B / Ctrl+Shift+B). Now that we save from RentHop, Zillow and Facebook too, show one of those as well. | Activation | 5/5 testers struggled to add a listing. The tutorial didn't fix it (P3). P3 asked for a video several times. P1 and P4 didn't know where the bookmarks bar was. The one signup from the ad never compared an apartment. | 13 | 2 | 80% | 2 | **10.4** |
| 3 | 🤖 **Check the new AI recommendations and apartment recommendations in production, then watch 5 people use them.** Both shipped this week and are still being polished. | Feature | P4 saw "no difference apart from price" in a plain table. Nobody outside the team has tried these yet, hence 50%. | 8 | 2 | 50% | 1 | **8.0** |
| 4 | **Test and fix saving from Zillow and Facebook sublet groups.** These sites are built differently, so the Saving shortcut needed site-specific changes. Try 5 real listings on each and fix what breaks. | Bug (suspected) | Built this week and still being debugged. Facebook sublet groups are also where our cold start plan posts, so this needs to work. Untested, hence 50%. | 8 | 2 | 50% | 2 | **4.0** |
| 5 | **Diagnose the Safari and iPhone drop-off.** Run the full flow on iPhone Safari and on a Mac in Safari. Fix it or write down why it can't work. | Bug (suspected) | Safari users were engaged for 9s versus 5m 30s on Chrome, and about a third of users are on Safari. P1 usually searches on her phone. It could be team traffic skewing Chrome, hence 50%. | 8 | 3 | 50% | 3 | **4.0** |
| 6 | **Send signed-in visitors to their dashboard.** On the marketing pages, change "Get started" to "Go to my apartments" for anyone already signed in. | Onboarding | After signing up, P5 went back to the homepage and had to hit "Get started" again with no home base. | 3 | 1 | 80% | 1 | **2.4** |
| 7 | **Retest with strangers, unaided.** Use a realistic scenario, with no host help, and time how long the first listing takes to add. | Learning | Hosts helped mid-session in P1 and P5, so 2 of 5 is likely generous. Without a retest we can't tell whether #1 and #2 worked. | 5 | 2 | 80% | 3 | **2.7** |

**Why #1 is starred over #2 (same score):** a visitor meets the homepage before the Saving shortcut. The ad showed that we lose almost everyone there, so no fix further down helps until people get past it. Item 4 ranks above item 5 (same score) because our cold start posts this week go to Facebook sublet groups. Item 7 scores slightly above item 6, but it's ranked after it on purpose: a retest only means something once #1 and #2 have shipped.

## Next up (scored, not this sprint)

| Item | Type | Evidence | R | I | C | E | Score |
|---|---|---|---:|---:|---:|---:|---:|
| 🤖 Browser extension instead of the bookmarklet | Big bet | P4 suggested it. The bookmark step blocked all 5 testers. It doesn't help Safari or iPhone users. | 13 | 3 | 50% | 13 | 1.5 |
| Phone layout of the comparison (only 2 columns are visible) | UX | Leftovers list. P1 searches on her phone. Worth doing once #5 tells us how much phone traffic is real. | 5 | 1 | 50% | 3 | 0.8 |
| 🤖 Richer listing data: past-tenant reviews, building complaints from public records (HPD, 311) | Big bet | P4 asked for "a Google review but for each of the properties." *A new data source, so it needs team approval.* | 8 | 2 | 50% | 13 | 0.6 |

## Already done since the usability tests

| Change | Shipped |
|---|---|
| URL paste removed; the Saving shortcut is the single add path | By Nov 6 |
| "Add apartment" on the comparison screen; default comparison on rent | Nov 6 |
| Google sign-in replaces email and password | Nov 9 |
| Homepage headline says "compare"; onboarding tutorial turned off (testers skipped it) | Nov 12 |
| Comparison setup split into 3 steps; ranking upgrade; first AI trade-off summary | Nov 13 |
| Personal callouts on the comparison page, such as highlighting apartments that are over the renter's budget (this is what gave P1 her aha moment) | Nov 13 |
| Signup and activation events in GA4 and the Meta Pixel; `sign_up` now counted as a key event | Nov 16–18, key event by Dec 1 |
| **Saving from RentHop, Zillow and Facebook sublet groups** (being debugged, see #4) | Week of Dec 1 |
| **Simpler AI recommendation view** and **apartment recommendations** (being polished, see #3) | Week of Dec 1 |

## What we're not building, and why

- **More paid ads (for now).** Our $100 test failed at the homepage, so more traffic to the same page would waste money. We'll run another test only after #1 is done and checked with 5 strangers.
- **A browser extension (for now).** It would be a big build (13), it does nothing for Safari or iPhone users, and we haven't tried the cheap fix (#2) yet.
- **Listing data of our own (scraping, reviews, building records).** It's a new data source that needs approval, it's slow, and we'd risk implying a listing is "verified."
- **Shared groups or roommate invites.** Nobody in testing asked for this. It would create a Group/Invite cold start on top of the one we have.
- **Bringing back URL paste.** It silently failed for P5, and a broken path is worse than none.
- **More priority or requirement types** (lease length, broker fee, guarantor rules). Real users haven't asked, and they add steps to the setup we just shortened.
- **Animation and visual polish on the marketing pages.** The next homepage change (#1) should be less, not more.
