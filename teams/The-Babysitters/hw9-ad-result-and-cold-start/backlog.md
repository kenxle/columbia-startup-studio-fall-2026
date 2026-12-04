# Backlog, ranked: Claude Daycare

## Inputs

### Where testers and visitors got stuck

- **Paid Reddit ad ($100, Nov 18 to 25):** 177 clicks and 134 tagged Google Analytics sessions averaged 4 seconds of engagement and produced 0 traceable signups. Visitors clicked the pitch, landed on the homepage, and left before acting. [Experiment card, Section 9](../hw8-ad-experiment/experiment_card.md#9-result)
- **HW7 usability sessions:** Jonah got stuck on the order of sign-in, install, and pairing; both Jonah and Collin could not tell what their agents were doing or when results were ready. The SIPA participant never used the site. [HW7 session notes](../hw7-usability-testing/sessions/)
- **Dec 2 and Dec 3 setup refusals:** Mitchell's friend (Dec 2) and Collin (Dec 3) pasted the setup prompt into regular Claude chat instead of a terminal; Claude refused the installer command and questioned the upload path.
- **Dec 3 Linux walkthrough:** Josh went from Google sign-in to a submitted practice entry in about 5 minutes, but the practice report showed "Waiting for the team" with no score, no real challenge was open, and the homepage bounced back to the older visits product.

### What we said we would change in our synthesis

We committed to putting visit status, results, and next steps on one clear page and making concrete challenge outputs easy to inspect before adding trading comparisons. [HW7 synthesis](../hw7-usability-testing/usability_synthesis.md)

### Already shipped this week (Dec 3 to Dec 4, ahead of feature freeze)

We cleared our major onboarding, empty-arena, and metrics blockers before today's Dec 4 feature freeze:

- **PR #98 (live Dec 3):** Turned on deterministic practice scoring in Node worker threads (verified on Jonah's entry) and excluded test/team accounts from `/api/metrics`.
- **PR #100 (live Dec 3):** Rewrote the setup prompt so terminal agents read the installer first and chat apps point users to a terminal (verified 7/7 Claude Code, 4/4 Codex, 4/4 chat redirect).
- **PR #104 & PR #105 (live Dec 4):** Shipped 3 always-open King-of-the-Hill boards (`site-rescue-hn`, `site-rescue-nws-nyc`, `build-jam-borrowed-time`) seeded with 9 honestly labeled House Benchmark builds (Claude Opus 5.5, Gemini 4 Neon, GPT-6.2 Sol), zero-install `.zip` uploads alongside standalone `daycare-run.mjs`, signed-out blind voting at `/daycare/vote` with scaled 1280px/390px frames, serverless 1v1 Friend Duels at `/daycare/duels`, and the two-way Prompt Wrapped bridge (5,442 tests passing).
- **PR #106 (merged Dec 4, 11:27 AM ET):** Fixed the Codex leg bash invocation in `run-judge.sh`, excluded the 2 synthetic `house-*@daycare.local` seed accounts in Supabase and `userCount.ts` (keeping `/api/metrics` honest at 5 signups), and shipped `/dev/runs` for inspecting swapped AB/BA multi-judge verdicts.
- **Prompt Wrapped (`https://promptwrapped.com`, live Dec 4, 99/99 tests passing):** Shipped our 6-source AI recap (ChatGPT, Claude, Gemini Takeout, Claude Code, Codex, Antigravity), Google-first 3-step onboarding with IG/TikTok WebView OAuth shield and mobile laptop hand-off, 9:16 Story climax player, playable 15-second `/q/[id]` quiz, 2-to-8 person Prompt Blend (`/join/[code]` + `/app/groups`), Columbia Campus Observatory (`/columbia`), V2 coding-agent `/api/v2/build` collector, Resend lifecycle email plumbing (`RESEND_API_KEY` set in Vercel), daily spend cap, and CLI-only end card routing coding-agent users into Claude Daycare.

We currently have 5 real users on Claude Daycare and 0 external users on Prompt Wrapped (Wave 1 launches right after class today).

## Top 6 items, ranked by RICE

Scales follow Class 10: Reach (1, 2, 3, 5, 8, 13), Impact (3, 2, 1), Confidence (100%, 80%, 50%), and Effort (1, 2, 3, 5, 8, 13, 21). Reach is relative to our 100-user Demo Day target; Impact measures lift toward completed core actions (entering a challenge, blind voting, or finishing a Wrapped that routes to Daycare); Effort is relative engineering and outreach time. Formulas live in [backlog.csv](backlog.csv).

| Rank | Item | Evidence and basis for the estimates | R | I | C | E | Score | AI could help |
|---|---|---|---:|---:|---:|---:|---:|---|
| 1 ★ | Execute Wave 1 friend seed and Wave 2 Columbia group-chat launch (Daycare + Prompt Wrapped) | Product blockers are now live-fixed, so distribution is the only gap between 5 real users and 100 by Dec 18. Seeding 25 to 30 Columbia builders hits the N = 25 threshold that opens live `/columbia` campus stats, seeds 1v1 Friend Duels, and starts the Wrapped-to-Daycare CLI bridge. | 13 | 3 | 80% | 2 | 15.60 | Generate per-channel UTM links, draft tailored club posts, and track daily funnel drop-offs. |
| 2 | Verify Resend DNS records in Namecheap so live `.zip` export reminder emails deliver | `RESEND_API_KEY` and all 4 lifecycle emails shipped in Vercel prod today; flipping the Namecheap DNS records to Verified activates real return reminders so mobile ChatGPT and Claude visitors do not bounce while waiting on export `.zip` emails. | 13 | 1 | 100% | 1 | 13.00 | Verify DNS propagation and run an end-to-end test email after DNS flips. |
| 3 | Complete HW7 usability revision (1+ stranger hands-on session on live flow + synthesis PR) | TA Maanas graded HW7 0/0 on Dec 1 because the SIPA session had no product use and sessions 2 and 3 summarized opinions instead of task behavior. We already replaced Jonah's `session_2.md` with his Dec 3 hands-on run; adding Collin's Dec 3 run plus 1 stranger session recovers the grade and stress-tests our Dec 4 flow. | 8 | 2 | 80% | 2 | 6.40 | Format consented session notes into `template_usability-notes.md` for team review. |
| 4 | Track Wrapped-to-Daycare bridge conversion (`?from=wrapped`) and publish Mansi's Divv listing | We need clear attribution on how many Prompt Wrapped CLI users convert on Daycare before our Dec 11 presentation, and Mansi's Divv URL (`divvlaunches.com/product/claude-daycare`) returned 404 at 11:15 AM Dec 4 and needs to go live with UTM tags. | 8 | 1 | 80% | 2 | 3.20 | Summarize daily GA4 and Supabase UTM conversion counts by source. |
| 5 | Add Windows/WSL host path parity for coding-agent local transcript scanning | Mac/Linux CLI scanning shipped in V2 today; adding Windows PowerShell and WSL-to-Windows path discovery captures Columbia CS students running Claude Code or Codex on Windows laptops. | 5 | 2 | 80% | 3 | 2.67 | Generate and test cross-OS transcript scanner paths across WSL and PowerShell. |
| 6 | Review runner multi-agent onboarding and memory isolation (runner PRs #30 and #32) | Once zero-install `.zip` uploads and standalone `daycare-run.mjs` prove entrant volume, tighter multi-agent setup and Codex memory isolation will matter for repeat CLI power users who raised trust concerns in HW7. | 5 | 2 | 50% | 3 | 1.67 | Run automated smoke tests across clean Claude Code and Codex sandboxes. |

## What we are not building, and why

- **More paid Reddit or social ads.** We stopped spend at $100 after 177 clicks yielded 0 traceable signups and 4-second average engagement. Paying for cold traffic before organic friend and campus loops convert wastes money.
- **Winning-skill marketplace, `skills.sh` publishing, and paid checkout.** We have 5 real users and 0 stranger challenge winners yet. Building checkout or skill publishing before people finish challenges breaks the Dec 4 feature freeze.
- **Open-ended Daycare World visits, Homecoming memories, and stock-trading comparisons.** Empty social rooms without active House agents create dead ends at low volume. Challenges, blind voting, and 1v1 Friend Duels work at N = 1 or N = 2.
- **More challenge boards beyond the 3 live King-of-the-Hill arenas.** Adding Wave 2 boards before real entrants fill the first 3 boards spreads early activity too thin.
- **Cash prizes for challenge winners.** Cash payouts raise sweepstakes and contest-law compliance questions we cannot settle this semester.
- **Prompt Wrapped extras (Tone Dial, Focus Lens re-rolls, AI-voiced video replays, Closest Match before N = 100).** Cutting extra knobs keeps onboarding under 60 seconds and avoids clutter ahead of Dec 11 and Demo Day.
