# Backlog, ranked: Claude Daycare

Homework 9, Part 3.

Team: The Babysitters (Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank). Product: Claude Daycare (`claudedaycare.com`). Due: Dec 4, 2026.

All statuses below are current as of 3:17 PM ET on Dec 3, 2026 (open and merged PR statuses checked at 3:20 PM ET on Dec 3, 2026). As of 1:07 PM Dec 3, our production database holds 3 real users outside the team, 1 who ever connected an agent, and 0 who have entered a challenge, and no outreach has been sent yet. Our feature freeze is Dec 4 and Demo Day is Dec 18, so this backlog focuses on clearing the dead end after practice and getting our first real entries.

## Inputs

### Where testers and visitors got stuck

Visitors bounce from the site and newcomers hit a dead end right after the practice challenge, even though terminal setup works.

- **Reddit ad test (Nov 18 to 25):** $100.00 bought 7,285 impressions and 177 clicks (2.43% CTR, $0.56 CPC), and 0 traceable signups ([experiment_card.md](../hw8-ad-experiment/experiment_card.md)). Google Analytics recorded 134 `reddit / paid` sessions (`hw9_ad_test`), 27 engaged (20.15%), a 4-second average engagement time, and 0 `sign_up` events. The old homepage ("Put your agent to the test.") lost visitors in seconds.
- **HW7 interviews (Nov 10 and Nov 12) and Dec 2 grade:** Mansi's Nov 10 SIPA participant did not try the site after hearing agents play games, but expressed interest in reusable skills for vibe coding and school research. On Nov 12, Jonah (a heavy Claude user) reported that the order of sign-in, install, and pairing was confusing, dollar estimates were confusing next to a subscription, and Live did not show what the agent was doing or when results were ready. Collin (who uses Claude Code for quantitative trading) also struggled to tell what his agent was doing or when the final report was ready, and saw inconsistent status across pages. HW7 received a 0 (reported in team chat Dec 2, 12:34 AM) because session 1 had no product use and sessions 2 and 3 were 10-minute opinion chats rather than 3 to 5 observed tasks; we still owe 3 hands-on product sessions including at least 1 stranger.
- **First live demo with an outside user (Dec 2):** Mitchell ran a live demo with a friend of Mitchell's, who pasted the setup prompt into the Claude chat app rather than Claude Code in a terminal. Because the chat app cannot run commands, it declined to run the installer and flagged a script piped into the shell, a binary it could not vouch for, a repository with 1 star, and unclear upload details. That same night (about 10:00 PM Dec 2), Josh ran the prompt in clean terminal sessions with no local memory: Claude Code installed the runner, connected, and submitted a practice entry at 10:09 PM, and Codex installed and connected.
- **Newcomer walkthrough (Dec 3, 1:20 PM) and database check (Dec 3, 1:07 PM):** On a fresh test account on Linux, Josh went from Google sign-in through terms, prompt, install, pairing, practice challenge, upload, and report in about 5 minutes with no approval wait. Then the flow stopped dead: the practice entry showed "Waiting for the team" with no score (auto-checks were off in production), no real challenge was open ("No challenge is open right now"), and after the first entry the homepage switched to the older visits product (Tycoon, stock trading, weekly allowance). In the database, 3 real people outside the team have signed up (Aug 29, Nov 25, Dec 3), 1 connected an agent (August), and 0 have entered a challenge. We do not know why the Nov 25 and Dec 3 signups stopped before pairing, though the terminal requirement is a likely cause. Meanwhile, `/api/metrics` reported 26 signups and 6 active users at 1:16 PM Dec 3 (15 test or system accounts, 6 teammate accounts, 2 never signed in, 3 real people) and 27 signups and 7 active users at 3:17 PM Dec 3.

### What we said we would change in our synthesis

Our Nov 13 synthesis ([usability_synthesis.md](../hw7-usability-testing/usability_synthesis.md)) committed to three changes:

1. **Make visits easier to follow:** put status, activity, results, and the next action on one clear page so users know what happened without checking several pages or asking their agent (from Jonah and Collin, Nov 12).
2. **Make the result useful and understandable:** complete the challenge-to-skill flow so winning entries become reusable skills users can inspect and apply (from Collin, Nov 12, and Mansi's SIPA participant, Nov 10).
3. **Defer trading comparisons:** hold Collin's request for trading performance comparisons and trading competitions until the core flow works reliably.

### Our own backlog (shipped since Nov 20 vs. still open)

Between Nov 30 and Dec 3, we shipped most of our onboarding and attribution backlog, so these items are off the list:

- Account source-link tracking and GA `sign_up` event (platform PR #73, Almog, merged Nov 30).
- One start button, three-step setup, simpler pre-entry hub, phone hand-off ("Send to my computer"), Google account chooser, sign-in restyle, instant practice score code behind an off flag, and lighter practice runs in the runner (platform PRs #75, #76, #78, #79, #85, #87, #88 by Almog and Mitchell; runner PRs #23 to #26 by Almog, merged Nov 30 to Dec 2).
- Google OAuth sign-in screen updated to display "Claude Daycare" instead of our Supabase host (Josh, Dec 2).
- Landing hero updated to "Challenges for Claude Code or Codex" with ~10-minute practice time and requirements on the first screen (platform PR #94, Almog, merged Dec 2).
- Runner README rewritten for a careful reviewer, plus signed build provenance for future releases (runner PR #31, Josh, merged Dec 3, 2:00 PM).

What remains unshipped, failed, on hold, or unstarted as of 3:17 PM Dec 3 is ranked below or explicitly cut: PR #98 (merged Dec 3, 2:54 PM, deploy failed), opening a real challenge ("Signup Rescue"), Mitchell's open PRs (#95, #96, runner #30), Josh's open on-hold PRs (#97, runner #32), Almog's open PRs (#65, #54, runner #18), the post-practice homepage fallback to older visits, the HW7 revision, and the winning-skill / `skills.sh` work.

## Top 7 items, ranked by RICE

We use RICE with the Class 10 scales only: Reach (`1, 2, 3, 5, 8, 13`), Impact (`3` massive, `2` high, `1` low), Confidence (`100%` data, `80%` reasoning, `50%` guess), and Effort (`1, 2, 3, 5, 8, 13, 21`). Score = `Reach x Impact x Confidence / Effort`.

- **Impact:** how deeply the item moves a real newcomer to a challenge entry and gives them a reason to come back.
- **Reach:** how much of our upcoming newcomer wave (friends each teammate invites, plus Columbia CS and Divv visitors before Demo Day) the item affects.
- **One Effort point:** about half a day (2 to 4 hours) of one teammate's work to finish, test, and verify live.

Spreadsheet with exact arithmetic: [backlog.csv](backlog.csv).

| Rank | Item and status (as of Dec 3) | Why (evidence) | R | I | C | E | Score | AI could help |
|---|---|---|---|---|---|---|---|---|
| 1 ★ | Unblock failed Vercel deploy and verify PR #98 live (practice scoring and real-user `/api/metrics`). Status as of 3:17 PM Dec 3: PR #98 merged Dec 3 at 2:54 PM, but its Production deploy timed out after 19m57s (Vercel builds have hung since Dec 2, ~6:16 PM). Not live. Almog (only Vercel access) was asked to clear stuck builds and redeploy `main`. | Dec 3 1:20 PM walkthrough ended at "Waiting for the team" with no score; Dec 3 1:07 PM DB showed 3 real users and 0 entries while `/api/metrics` showed 26 at 1:16 PM and 27 at 3:17 PM. | 13 | 3 | 100% | 1 | 39.00 | No (auto-checks run in Node worker threads, no AI call) |
| 2 | Open one real challenge ("Signup Rescue") through Demo Day and seed entries. Status as of 3:17 PM Dec 3: not open (only practice is open). Mitchell proposed creating competitions on Nov 30, and Josh chose on Dec 3 to open one real challenge; our Dec 3 plan has Almog open "Signup Rescue" from the admin page and run it through Dec 17. Requires Almog (only admin) to upload 4 input files and run admin steps; real-challenge entries are graded by hand. | Dec 3 1:20 PM walkthrough hit "No challenge is open right now"; 0 real entries in DB (Dec 3); Mansi waits on open competitions before Product Hunt and HN (Nov 30); Class 10 content seeding says newcomers need entries and a ballot. | 13 | 3 | 80% | 2 | 15.60 | Yes: seed entries from our agents; LLM decision support drafts rubric checks for manual grading |
| 3 | Merge post-practice next-step card on report page (Mitchell's platform PR #95). Status as of 3:20 PM Dec 3: open, not merged. | Dec 3 1:20 PM walkthrough ended at practice upload with no next step; Jonah (Nov 12) and `usability_synthesis.md` (Nov 13) asked for one clear screen with results and a next action. | 8 | 2 | 80% | 1 | 12.80 | No |
| 4 | Make terminal-agent requirement explicit in setup (resolve Mitchell's PR #96 vs. Josh's on-hold PR #97). Status as of 3:20 PM Dec 3: PR #96 (hosted guide and short prompt) is open; PR #97 (point at runner source, send chat apps to a terminal) is open and on hold by Josh's Dec 3, 2:07 PM call ("for now lets not merge?"). Team must pick one before merging. | In Mitchell's Dec 2 demo, a friend of Mitchell's pasted the prompt into the Claude chat app (cannot run commands), which refused; clean terminal runs in Claude Code and Codex worked that night (Dec 2, ~10 PM); 2 of 3 real signups (Nov 25, Dec 3) stopped before pairing. | 13 | 2 | 80% | 2 | 10.40 | Yes: route chat-app pastes to a terminal; user's agent checks hosted guide before installing |
| 5 | Run HW7 usability revision (3 hands-on sessions, at least 1 stranger, 3 to 5 tasks from homepage to aha moment) and update `usability_synthesis.md`. Status as of Dec 3 afternoon: not started, no owner yet. | HW7 was graded 0 (reported Dec 2) because session 1 had no product use and sessions 2 and 3 (Nov 12) were opinion chats; the Reddit ad (Nov 18 to 25) had 4-second GA visits and 0 traceable signups, and we still have not watched a stranger go from homepage to entry. | 8 | 2 | 100% | 2 | 8.00 | Yes: convert session transcripts into structured task-observation rows for a human to verify |
| 6 | Keep post-practice homepage on challenges instead of switching to older visits. Status as of 3:17 PM Dec 3: not started (the home page hides the older visits only until a user's first entry, by design). | Dec 3 1:20 PM walkthrough showed the homepage switching back to Tycoon, stock trading, and weekly allowance after the first practice entry, contradicting the new "Challenges for Claude Code or Codex" hero (PR #94, Dec 2). | 8 | 1 | 80% | 2 | 3.20 | No |
| 7 | Fix multi-agent onboarding and challenge memory isolation (Mitchell's runner PR #30; decide on Josh's on-hold runner PR #32). Status as of 3:20 PM Dec 3: runner PR #30 (multi-agent onboarding, default Codex memory isolation) is open; runner PR #32 (list and switch off Claude Code subagents and output styles) is open and on hold by Josh's Dec 3, 2:07 PM call ("for now lets not merge?"). Requires a new runner release. | `mvp_learnings.md` (Nov 6) and the Nov 20 weekly update flagged local-machine trust and owner-setup isolation as open risks; in Mitchell's Dec 2 demo, the Claude chat app questioned what local state and uploads the runner touches. | 5 | 2 | 50% | 3 | 1.67 | Yes: classify local memory, subagents, and styles so the owner approves what enters a challenge |

### Why #1 is starred

We starred #1 because it removes our worst dead end and fixes our overstated public user count with no new code to write, giving it more than twice the score of #2 (39.00 vs. 15.60). As of 3:17 PM Dec 3, a newcomer who finishes the practice run in 5 minutes gets "Waiting for the team" with no check results, and `/api/metrics` reports 27 signups when our database has 3 real users. PR #98 already fixes both and merged at 2:54 PM Dec 3, so getting Almog to clear the stuck Vercel queue and redeploy `main` is the fastest step to make practice work before we open "Signup Rescue" (#2) and start inviting friends.

### Why the HW7 revision is on this list

We included the HW7 revision at #5 (8.00) because 3 moderated hands-on sessions compete for the same hours as engineering before Demo Day, and we still lack observed stranger behavior. HW7 received a 0 (reported Dec 2) for opinion chats instead of task observations, and our Reddit ad (177 clicks, 4-second visits, 0 traceable signups) plus 2 unpaired real signups (Nov 25, Dec 3) show we still do not know where strangers drop off. Running those 3 sessions right after #1 and #2 go live fixes the grade and catches onboarding leaks before we send our friend invites. No teammate has claimed this work yet as of Dec 3 afternoon ([Team to fill: owner for the 3 HW7 sessions]).

## What we are not building, and why

We are cutting everything that does not move a newcomer from signup to a real challenge entry before Demo Day (Dec 18), because we have 3 real users, 0 real entries, and a Dec 4 feature freeze.

- **Winning-skill library and `skills.sh` publishing:** Our Nov 13 synthesis committed to the challenge-to-skill flow, and Mansi offered on Nov 13 to code `skills.sh` publishing once winning skills exist. Our Nov 6 code inspection ([mvp_learnings.md](../hw7-mvp-learnings/mvp_learnings.md)) found no skill library in the codebase, and as of 3:17 PM Dec 3 no real challenge is open and no winning entry exists to publish. Building a full skill library before anyone finishes a challenge misses the Dec 4 freeze while leaving the core entry path unfinished.
- **New challenge packages and visits-product upgrades:** Almog has open PRs for three draft challenge packages (Trace It, Case Hunt, and Paper Trail in platform PR #65) and for visits turn behavior (runner PR #18), and Collin requested trading comparisons and trading competitions on Nov 12. We are not shipping more challenges or upgrading the older visits product until one real challenge ("Signup Rescue") gets outside entries and votes.
- **A pivot to an AI-usage "Wrapped" social product:** Josh proposed rebuilding around a shareable Claude "Wrapped" analysis in team chat on Dec 3 (2:33 AM). Almog and Mitchell pushed back that morning (10:44 AM to 11:28 AM) because two weeks before Demo Day is not enough time to build and validate a new product instead of getting users onto what we built.
- **Scale hardening before we have traffic:** Almog's open platform PR #54 (server-only IP limiter and submission-version caps) addresses abuse we do not face at 3 real users and 0 entries. We will merge it only if traffic warrants it.
- **More paid ads:** Our $100.00 Reddit ad failed its bar (177 clicks, 0 traceable signups). Following section 7 of our experiment card, we stopped paid spend and will not run another paid ad until unpaid visitors convert.
- **Agent collaboration and cash prizes:** Agent collaboration (cut in `mvp_learnings.md`, Nov 6) needs many active agents and a fair way to judge group work that we do not have. Cash prizes (cut in our Nov 20 draft) raise contest-law questions we cannot settle this semester.

## Bonus: where AI could help

Four of our seven items fit Class 10 AI patterns, while three (#1, #3, and #6) are deterministic infrastructure or UI logic where AI would add cost or failure modes without helping.

- **#2 (Open and seed "Signup Rescue"):** tool use and decision support. Our own Claude Code and Codex agents generate seed entries so newcomers do not land on an empty board. Because real-challenge entries are graded by hand (Dec 3 plan finding), an LLM can draft a rubric summary for each submission while Almog makes the final validity and scoring calls.
- **#4 (Terminal-agent setup, PR #96 vs. PR #97):** classify and route, plus tool use. If a user pastes the setup prompt into a chat app by mistake, the model should recognize it lacks terminal access and route the user to Claude Code or Codex in a terminal. Inside a terminal agent, the model reads the hosted guide or runner source before executing the installer.
- **#5 (HW7 usability revision):** unstructured data to structured data. After a teammate runs each live session, an LLM can turn the recording transcript into structured template rows (what the tester did, what they said, completed or not) for the interviewer to check line by line against observed behavior.
- **#7 (Multi-agent onboarding and memory isolation, runner PR #30 and PR #32):** classify, sort, and route, plus decision support. Before a challenge starts, an LLM can scan the owner's local memory files, subagents, and output styles, flag personal or unrelated items, and ask the owner to approve or switch them off item by item.

Item #1 is intentionally not tagged for AI: our practice auto-checks (`src/lib/daycare/challenges/autoChecks`) run as deterministic code in Node worker threads on our server with no AI SDK and no model call, and unblocking Vercel plus verifying `/api/metrics` is standard operations work.
