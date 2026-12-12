# Plandit Backlog, Ranked (RICE)

**Framework:** RICE, using the Class 10 scales. Score = Reach x Impact x Confidence / Effort.
The arithmetic lives in [`backlog_rice.xlsx`](backlog_rice.xlsx). Change any input there and the score
and rank update.

**Inputs:** where our usability testers got stuck (`hw7-usability-testing/usability_synthesis.md`),
the changes we committed to in that synthesis, our HW8 ad result, and our own backlog from weekly
updates.

## Top 7, ranked

| Rank | Item | R | I | C | E | Score | AI could help |
|---:|---|---:|---:|---:|---:|---:|---|
| ⭐ 1 | **Homepage: signup / App Store button above the fold, first screen repeats the ad's promise** | 8 | 2 | 80% | 1 | 12.8 | 🤖 Draft and compare headline variants |
| 2 | Ask "How did you hear about Plandit?" in app signup | 13 | 1 | 80% | 1 | 10.4 | 🤖 Group free-text answers into channels |
| 3 | Attribution links: App Store campaign links on posters and flyers, UTMs on every web link | 8 | 1 | 100% | 1 | 8.0 | |
| 4 | One reliable Add Place: paste a TikTok/Reel link or search, with progress and recovery | 13 | 3 | 100% | 5 | 7.8 | 🤖 Pull the place from the video's caption and transcript |
| 5 | Open the finished plan after Create, label every leg, separate "Open in Maps" button | 13 | 2 | 80% | 3 | 6.9 | |
| 6 | One-tap Share plan: a browser link with website, Maps, and ticket links | 8 | 2 | 80% | 5 | 2.6 | 🤖 Write a short summary of the day |
| 7 | First-run tutorial for new users | 13 | 1 | 50% | 3 | 2.2 | 🤖 Generate a sample plan from demo saves |

### Why these, in this order

- **⭐ #1, the homepage fix.** It costs about a day and goes after our clearest number: 130 TikTok
  visitors, 0 signups, about 2 seconds on the page. The signup sits in the page's closing section,
  so almost nobody reaches it. Every channel we run (ads, posters, Instagram, TikTok) lands here
  first.
- **#2 and #3 are cheap measurement fixes.** Our posters' QR codes skip the website, and our ad link
  had no UTMs, so right now we can't say which channel produced an app signup. Without them, next
  week's demand strategy numbers are guesses.
- **#4 is the biggest product fix.** Adding a place failed in 2 of 3 usability sessions (17 clicks
  for P2), and nothing else in the app works without places. It scores below #1 to #3 only because
  it takes more work, not because it matters less. It is the first product item we build.
- **#5 and #6** come straight from the synthesis: users lost the finished plan, and sharing was the
  strongest value signal but too complex.

## What we're not building, and why

| Item | Score | Why not now |
|---|---:|---|
| Home tab with curated lists instead of an empty map | 1.3 | From a design review, not a repeated usability problem. Add Place and the plan view come first. |
| Recommendation feed of new places | 0.5 | Users struggled to import places they already wanted, not to find new ones. A feed would push us toward discovery, which isn't our position. |
| Contributions, inviting friends, collaborative editing | 0.4 | One tester asked, and it's a large feature (effort 13). First prove that a simple shared link gets opened and used. |
| Per-stop budget editing | n/a | Already shipped by November 13 (weekly update), so it's off the list. We'll watch whether the next testers understand it. |

## Notes on the scores

- Reach 13 means every user of the app or the site. Reach 8 means every website visitor, or
  everyone who shares a plan.
- Confidence is 100% only where we have direct evidence from two or more sessions or from analytics.
- Effort is our relative estimate (1 = under a day). Adjust it in the spreadsheet as the team
  learns more.
