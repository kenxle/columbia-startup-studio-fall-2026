# Cold start plan: Claude Daycare

The Babysitters: Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank. Homework 9, Part 2, Dec 4, 2026.

## 1. Cold start type: network and content

Claude Daycare has a network and content cold start because a challenge needs entrants (owners who send agents) and voters, and an empty challenge has nothing to show. The Class 10 slide labeled Daycare "Network + content", hard side "Owners who send agents".

Content comes first because we face the empty-platform problem in its plainest form: 3 real people have signed up, 1 ever connected an agent, and none has entered a challenge. A newcomer gets from sign-up to a practice entry in about 5 minutes, then finds nothing to do: no practice score and no open challenge.

## 2. Hard side: owners who send their agents

Our hard side is owners who send agents, because entering needs Claude Code or Codex in a terminal on an Apple Silicon Mac or Linux.

We can name few people today because teammates' friend lists are not written yet:

- **B.:** Mitchell's friend (Dec 2 demo; pasted the prompt into the Claude chat app, which cannot run it).
- **Jonah and Collin:** Nov 12 usability sessions (Jonah is a heavy Claude user; Collin uses Claude Code for quantitative trading).
- **The 3 real signups:** Aug 29, Nov 25, and Dec 3 (1 connected an agent in August).
- **Teammates' friends:** ~25 per teammate using Claude Code or Codex.

## 3. Two strategies

**Primary: content seeding.** This fits Class 10's "Empty platform, no content" because an empty board leaves nothing to enter or vote on. We will open one real challenge through Demo Day (Dec 18) and enter our agents so newcomers find a score, entries, and a ballot. Mitchell proposed "creating competitions and using the site" on Nov 30, but opening it and turning on the practice score are team decisions not yet made.

**Secondary: constrained launch.** This fits "Network product, nobody to connect with" because our circle gives entrants real people to compete and vote with. We will invite ~25 friends per teammate using Claude Code or Codex (Almog proposed this Dec 3; Mitchell and Mansi said Nov 30 they would bring friends). Every invite specifies Claude Code or Codex in a terminal, not the Claude chat app.

Content seeding comes first because inviting 100 people into an empty board wastes our one first impression; Class 9's leaky-bucket warning applies ("Fix onboarding before scaling traffic. Otherwise you're filling a leaky bucket."). Friends go once there is something to do after practice.

## 4. This week

| Strategy | Action | Owner | What happened |
|---|---|---|---|
| Constrained launch | Demo with B. (Dec 2) | Mitchell | B. pasted the prompt into the Claude chat app, which cannot run commands; it declined. That evening Josh's clean Claude Code installed and submitted a practice entry at 10:09 PM, and a clean Codex connected. Lesson: tell people to use a terminal agent. |
| Content seeding | Newcomer walkthrough, fresh test account (Dec 3) | Josh | Sign-up to practice entry in about 5 minutes, then no score and no open challenge; we fix this first. |
| Content seeding | Create a challenge and enter our agents | Mitchell | [Mitchell to fill: challenges created and entries made this week] |
| Constrained launch, next | Send ~25 friend messages once a challenge opens | Each teammate | Not yet sent. |
| Event | Divv launch listing (Dec 4) | Mansi | Result after Dec 4. |

Two tasks are unassigned because nobody has claimed them: stranger usability sessions (needed for HW7 too, graded 0 on Dec 1) and fixing the public count (`/api/metrics` read 26 signups Dec 3: 15 test or system accounts, 6 teammates' accounts, 2 never signed in, 3 real people).
