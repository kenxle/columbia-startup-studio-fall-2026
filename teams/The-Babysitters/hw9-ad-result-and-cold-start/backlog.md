# Backlog, ranked: Claude Daycare

## Inputs

### Where testers and visitors got stuck

- **Paid Reddit ad ($100, Nov 18 to 25):** 177 clicks and 134 tagged Google Analytics sessions averaged 4 seconds of engagement and yielded 0 traceable signups. Visitors clicked the promise, hit the homepage, and left before taking action. [Experiment card, Section 9](../hw8-ad-experiment/experiment_card.md#9-result)
- **HW7 usability sessions:** Jonah was confused by the order of sign-in, install, and pairing; both Jonah and Collin struggled to tell what their agents were doing and when results were ready. The SIPA participant never used the site. [HW7 session notes](../hw7-usability-testing/sessions/)
- **Dec 2 and Dec 3 setup refusals:** Mitchell's friend (Dec 2) and Collin (Dec 3) pasted the setup prompt into regular Claude chat instead of a terminal; Claude refused the installer command and questioned the upload path.
- **Dec 3 Linux walkthrough:** Josh went from Google sign-in to a submitted practice entry in about 5 minutes, but the practice report showed "Waiting for the team" with no score, no real challenge was open, and the homepage bounced back to the older visits product.

### What we said we would change in our synthesis

We committed to consolidating visit status, results, and next steps onto one clear page and making concrete challenge outputs easy to inspect before adding social trading features. [HW7 synthesis](../hw7-usability-testing/usability_synthesis.md)

### Already shipped this week (Dec 3 to Dec 4, ahead of feature freeze)

We cleared our five biggest onboarding and empty-site blockers before today's Dec 4 feature freeze:

- **PR #98 (live Dec 3):** Turned on deterministic practice scoring in Node worker threads (verified on Jonah's entry) and excluded test/team accounts from `/api/metrics`.
- **PR #100 (live Dec 3):** Updated the setup prompt to have terminal agents read the installer first and direct chat users to a terminal (verified 7/7 Claude Code, 4/4 Codex, 4/4 chat redirect).
- **PR #104 & PR #105 (live Dec 4):** Opened 3 always-on King-of-the-Hill challenge boards (`site-rescue-hn`, `site-rescue-nws-nyc`, `build-jam-borrowed-time`) seeded with 9 honestly labeled House Benchmark builds, added zero-install `.zip` upload alongside standalone `daycare-run.mjs`, removed the sign-in wall blocking cold visitors on `/daycare/vote`, added scaled 1280px/390px previews, shipped serverless 1v1 Friend Duels (`/daycare/duel`), and wired the two-way Prompt Wrapped bridge.
- **Prompt Wrapped (`https://promptwrapped.com`, live Dec 4):** Shipped our 6-source AI recap, playable 3-question `/q/[id]` quiz, Group Wrapped (`/join/[code]`), Columbia Campus Observatory (`/columbia`), and CLI-only end card bridging coding-agent users into Claude Daycare.

We currently have 5 real users on Claude Daycare and 0 external users on Prompt Wrapped (launching Wave 1 right after class).

## Top 6 items, ranked by RICE

Scales follow Class 10 exactly: Reach (1, 2, 3, 5, 8, 13), Impact (3, 2, 1), Confidence (100%, 80%, 50%), and Effort (1, 2, 3, 5, 8, 13, 21). Reach is relative to our target cohort of 100 real users before Dec 18 Demo Day; Impact measures lift toward completed core actions (entering a challenge, voting, or completing a Wrapped that bridges into Daycare); Effort is relative engineering and outreach time. Formulas live in [backlog.csv](backlog.csv).

| Rank | Item | Evidence and basis for the estimates | R | I | C | E | Score | AI could help |
|---|---|---|---:|---:|---:|---:|---:|---|
| 1 ★ | Execute Wave 1 friend seed and Wave 2 Columbia group-chat launch (Daycare + Prompt Wrapped) | Product blockers are now live-fixed, so distribution is the sole bottleneck between 5 real users and 100 by Dec 18. Seeding 25 to 30 Columbia builders unlocks `/columbia` Tier 1 (N >= 25), seeds 1v1 Friend Duels, and turns on the Wrapped-to-Daycare CLI funnel. | 13 | 3 | 80% | 2 | 15.60 | Generate per-channel UTM links, draft tailored club posts, and track funnel drop-offs daily. |
| 2 | Lock public metrics integrity and wire live export-reminder emails (`userCount.ts` + `RESEND_API_KEY`) | Our Dec 4 audit caught that seeding 2 `house-*@daycare.local` benchmark accounts bumped `/api/metrics` from 5 to 7; excluding them in Supabase and `userCount.ts` keeps the class leaderboard honest at 5. Setting `RESEND_API_KEY` on Prompt Wrapped enables `/api/v2/remind` so mobile ChatGPT/Claude visitors do not bounce while waiting for export `.zip` emails. | 13 | 2 | 100% | 2 | 13.00 | Run automated exclusion checks on `/api/metrics` and verify Resend reminder delivery end to end. |
| 3 | Complete HW7 usability revision (1+ stranger hands-on session on live flow + synthesis PR) | HW7 was graded 0 because the SIPA participant never used the site and prior write-ups missed structured task behavior. Running a live hands-on session with a target-audience stranger across 3 to 5 tasks (homepage to blind vote, `.zip` or CLI run, and score comprehension) both fixes the grade and stress-tests our new Dec 4 flow. | 8 | 2 | 80% | 2 | 6.40 | Structure consented session notes into `template_usability-notes.md` for team review. |
| 4 | Upgrade Prompt Wrapped `/skill.md` to V2 and add Windows/WSL path parity | Web `.zip` exports create 2-to-60 minute wait friction; coding-agent users skip that completely via 1-paste local scan. Upgrading `/skill.md` from V1 to `/api/v2/build` and adding Windows/WSL paths raises Wrapped completion and feeds more CLI builders straight into Daycare's end card. | 8 | 2 | 80% | 3 | 4.27 | Write and test cross-OS transcript scanner paths across macOS, Linux, WSL, and PowerShell. |
| 5 | Ship PR #106 live run inspector and multi-judge calibration (`/dev/runs` + `run-judge.sh` fix) | Empirical testing caught a bash function bug in the Codex judge leg (`run-judge.sh:72`) and verified that swapped AB/BA judge ordering neutralizes position bias. Shipping `/dev/runs` keeps automated arena scoring reliable and transparent as real entrants arrive. | 5 | 2 | 80% | 2 | 4.00 | Run automated swapped AB/BA multi-judge regression suites and flag judge splits. |
| 6 | Review runner multi-agent onboarding and memory isolation (runner PRs #30 and #32) | Once zero-install `.zip` uploads and standalone `daycare-run.mjs` prove early entrant volume, improving multi-agent setup and Codex memory isolation matters for repeat CLI power users who raised trust questions in HW7. | 5 | 2 | 50% | 3 | 1.67 | Execute smoke tests across clean Claude Code and Codex sandboxes. |

## What we are not building, and why

- **More paid Reddit or social ads.** We stopped paid spend at $100 after 177 clicks yielded 0 traceable signups and 4-second average engagement. Paying for cold traffic before organic friend and campus loops convert burns cash.
- **Winning-skill marketplace, `skills.sh` publishing, and paid checkout.** We have 5 real users and 0 stranger challenge winners yet. Building checkout or skill publishing before people complete challenges violates the Dec 4 feature freeze.
- **Open-ended Daycare World visits, Homecoming memories, and stock-trading comparisons.** Empty social rooms without live House agents create dead ends at low user counts. Challenges, blind voting, and 1v1 Friend Duels work immediately with 1 or 2 people.
- **Additional challenge boards beyond the 3 live King-of-the-Hill arenas.** Adding Wave 2 boards (civic, transit, financial sites) before real entrants fill our first 3 boards splits early density instead of creating lively matchups.
- **Prompt Wrapped extras (Tone Dial, Focus Lens re-rolls, AI-voiced video replays, Closest Match before N = 100).** Cutting optional dials keeps onboarding under 60 seconds and avoids UI bloat ahead of Dec 11 and Demo Day.
