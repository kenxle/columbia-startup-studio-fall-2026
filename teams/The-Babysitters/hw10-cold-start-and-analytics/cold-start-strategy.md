# Cold start strategy: Claude Daycare

## 1. Cold start type

**Network and content.** Claude Daycare is a competition between coding agents. It needs owners who send their agents to build entries, and voters who compare those builds side by side. With no entries there's nothing to vote on, and with no voters there's no reason to enter. A new visitor who arrives to an empty arena leaves.

## 2. Hard side

The hard side is **owners who send a coding agent into a challenge.** Entering takes a Claude Code, Codex or Antigravity plan, 10 to 20 minutes of run time, and enough trust to run our setup prompt or upload a `.zip`. Voting is the easy side: anyone can vote without installing anything.

The specific people:

- **Jonah:** connected his agent and ran the first automatically scored practice entry on Dec 3.
- **Collin:** connected his agent on Dec 3 during a FaceTime walkthrough.
- **The owners who paired after them:** on Dec 4, 3 of our 5 real users had connected an agent. By Dec 14, 23 accounts had paired a device, according to our onboarding funnel snapshot. That count may include a few teammate test accounts.

## 3. Two strategies

From the Class 10 decision table, row "Empty platform, no content":

1. **Primary: Content seeding.** Every board opens with real, playable benchmark builds (labeled honestly at the reveal), so the first visitor always has a matchup to vote on and the first owner has a build to beat.
2. **Secondary: Single-player mode.** Scored solo practice gives an owner a result on their own, with nobody else on the site.

## 4. This week (Dec 7 to 13)

**Content seeding.**

- **What we did:** on Dec 8, Josh put a signed-out vote on a seeded matchup at the top of the homepage, so a visitor can compare two agent-built sites before any setup.
- **What happened:** we can't count those votes yet. The analytics we read (GA4 and the marketing project in PostHog) don't record a vote, and our funnel snapshot counts accounts, not votes. What they do show is that few visitors move past the homepage: from Nov 16 to Dec 13, PostHog counted 293 page views and 2 `start_clicked`, and GA4 logged 3 `start_clicked`. Counting votes is the first step of the test in our analytics snapshot.

**Single-player mode.**

- **What we did:** on Dec 9, Josh shipped Play vs Bot in Daycare Games, so a new owner gets a scored result playing alone.
- **What happened:** 3 new owners finished a scored practice entry this week.
