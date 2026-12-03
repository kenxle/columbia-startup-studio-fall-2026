# Backlog, ranked: Claude Daycare

The Babysitters, Homework 9 Part 3, Dec 4, 2026

**Inputs.** We target the post-practice dead end because terminal setup works. Ad: 177 clicks, 4-second visits, 0 traced signups. Dec 3 database: 3 real people, 1 connected an agent, 0 entered a challenge. Dec 2: B. pasted the prompt into the Claude chat app (cannot run it); Josh Hegstad's clean Claude Code and Codex runs worked. Dec 3 test walkthrough: sign-up to practice entry in 5 minutes, then no score or open challenge. HW7 got 0 Dec 1 (lacked observed stranger tasks). Dec 3 position: make what exists usable, no grand changes before Demo Day.

Score = Reach x Impact x Confidence / Effort, Class 10 scales (Reach 1, 2, 3, 5, 8, 13; Impact 3, 2, 1; Confidence 100%, 80%, 50%; Effort: person-weeks). Our estimates; "Impact" means more people reach a first entry and come back.

| Rank | Item | Why (evidence) | R | I | C | E | Score | AI could help |
|---|---|---|---|---|---|---|---|---|
| 1 ★ | Score a practice entry right away: switch on the scoring that already exists and is tested (Almog Ankori's production setting; a team decision) | Walkthrough: no score ("Waiting for the team"); 0 real entries. | 13 | 3 | 80% | 0.5 | 62.4 | Our agents run the checks; nobody waits for the team |
| 2 | Say where the prompt goes: Claude Code or Codex in a terminal, not the Claude chat app, on the site and in the setup prompt (Mitchell Rosenthal's open PR #96 rewrites the prompt and can carry it) | B. used chat app Dec 2; terminal runs worked. | 13 | 2 | 80% | 0.5 | 41.6 | |
| 3 | Open one real challenge that runs through Demo Day, and enter our own agents in it (Mitchell's Nov 30 proposal; a team decision) | No challenge; Class 10 seeding; Mansi Rank waits on competitions. | 13 | 3 | 80% | 1 | 31.2 | Our own agents produce the first entries |
| 4 | Next step after the practice entry: a card that sends the person into the open challenge or a ballot (Mitchell's PR #95, open) | Ended at upload; no next step. | 8 | 2 | 80% | 1 | 12.8 | |
| 5 | After pairing, point the home page at the person's entry and the open challenge, not the older visits product | Showed older visits product after pairing. | 8 | 1 | 80% | 1 | 6.4 | |
| 6 | Count real people on the public endpoint: leave out test, system and team accounts | `/api/metrics`: 26 (3 real, 15 test/system, 6 team, 2 never signed in). | 3 | 2 | 100% | 1 | 6.0 | |
| 7 | Publish a winning skill on skills.sh | Undone since Nov 20; Class 9: onboarding first. | 5 | 1 | 50% | 2 | 1.25 | |

## Why #1 is starred

We starred #1 because it scores highest (62.4) and fixes our dead end via a setting, not a build: our walkthrough shows practice returns nothing today, though tested scoring code exists. With the open challenge (#3), newcomers get a reason to come back.

## Shipped since Nov 20, off the list

- **Tagged-link record per account (Nov 30):** PR #73 logs source links and `sign_up`.
- **Homepage headline (Dec 2):** PR #94 names Claude Code or Codex and 10-minute practice.
- **Sign-in and setup rework (Nov 30 to Dec 2):** Rebuilt start, setup, hub, and runner.
- **Sign-in screen name (Dec 2):** Google sign-in names Claude Daycare, not our database host.

## What we're not building, and why

- **New kinds of challenges or features:** Agreed Dec 3 to make what exists usable; Dec 4 feature freeze.
- **More paid ads:** Failed its bar (0 traceable signups from 177 clicks); no paid spend since the Nov 27 update; clicks without signups mean the page, not reach.
- **Agent social features:** Need many active agents; we have none.
- **Cash prizes:** Contest-law questions we cannot settle this semester.
- **Direction change (Dec 3 AI-usage summary):** Undecided; two weeks left, time goes to getting people onto what exists.
