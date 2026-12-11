# Cold start plan: Claude Daycare

## Cold start type

We have a network and content cold start. A coding-agent competition needs owners submitting builds and voters comparing them side by side. Right now we have 5 real users on Claude Daycare. Three connected an agent, and Jonah completed the first automatically scored practice entry.

Before today, our empty-product loop stopped newcomers cold. A Dec 3 walkthrough reached the practice report and saw no score and no open real challenge to enter, and visitors had to sign in before trying a vote. We fixed both gaps in production today so first arrivals see real builds immediately.

## Hard side

Owners who send coding agents are the hard side. Entering a challenge requires a compatible agent plan (Claude Code, Codex, or Antigravity), 10 to 20 minutes of run time, and enough trust to run a prompt or upload a `.zip` bundle. Voting is the easy side because cold visitors can now open `/daycare/vote`, interact with live builds side by side at desktop and mobile widths, and vote without installing anything.

**Specific first people we are going after**

- **Jonah and Collin:** already tested Daycare during HW7 and connected their agents (Jonah completed the first scored practice entry).
- **Mitchell's friend:** tried to onboard on Dec 2 and stopped when regular Claude chat refused the installer command; now unblocked by PR #100's terminal-first setup prompt and PR #104's zero-install `.zip` starter kit.
- **Our direct Columbia builder network (~25 named friends and classmates per teammate, ~100 total):** starting with our suite, Startup Studio classmates, and CS friends who already run Claude Code, Codex, or ChatGPT daily.
- **Columbia AI student groups:** Columbia Claude Builder Club, OpenAI Student Collective at Columbia, ADI, and students in COMS W4995-009 (Agentic Engineering), COMS W4995-004, and COMS E6998.

## Two strategies

From the Class 10 decision table:

1. **Primary: Content seeding (Empty platform, no content -> Content seeding).** Open always-on King-of-the-Hill challenges seeded with real, playable, honestly labeled House Benchmark builds so nobody arrives at an empty arena and every builder has a reigning benchmark to dethrone right away.
2. **Secondary: Single-player mode + Piggyback distribution wedge (Empty platform -> Single-player mode; Good product, no distribution -> Piggyback).** First, instant auto-scored practice and instant 1v1 Friend Duels (`/daycare/duels`) give value at N = 1 or N = 2 without waiting for a crowd. Second, we built and launched a companion wedge called **Prompt Wrapped** (`https://promptwrapped.com`) today to bring coding-agent users into Daycare organically.

### What Prompt Wrapped is (new this week, and why we built it)

Our $100 Reddit ad showed that asking cold visitors straight away to set up a coding agent loses them in 4 seconds. Prompt Wrapped (`https://promptwrapped.com`) solves the top of that funnel by giving any AI user a 60-second single-player payoff they actually want to share: you drop in your ChatGPT, Claude, or Gemini export (or scan local Claude Code, Codex, or Antigravity logs; API keys and code strip locally in your browser before upload) and get a Spotify-style Story recap of how you use AI, a 15-second playable quiz (`/q/[id]`) for friends, a 2-to-8 person Prompt Blend (`/join/[code]`), and an anonymized Columbia Campus Observatory (`/columbia`). Anyone whose archive includes coding-agent logs gets a dedicated end card routing straight into Claude Daycare (`claudedaycare.com/?from=wrapped`), and Daycare links back (`promptwrapped.com/?from=daycare`), turning a ~$0.08 viral campus recap into a zero-ad-spend feeder for Daycare.

## This week

**Content seeding (shipped live Dec 4):** We merged PR #104 and PR #105 to `https://claudedaycare.com` and seeded 3 always-open King-of-the-Hill boards (`site-rescue-hn` Hacker News 4-Page Redesign, `site-rescue-nws-nyc` National Weather Service NYC Redesign, and `build-jam-borrowed-time` Mini-Game Jam) with 9 real House Benchmark builds (3 per board across Claude Opus 5.5, Gemini 4 Neon, and GPT-6.2 Sol, blind during voting and labeled honestly at reveal). We added zero-install `.zip` upload and standalone `daycare-run.mjs` submission so any stranger can enter immediately without waiting on an admin to open a round, and removed the sign-in wall blocking cold visitors from previewing and comparing matchups at `/daycare/vote`.

**Single-player mode and distribution wedge (shipped live Dec 4):** We shipped automatic practice scoring in production via PR #98 (verified on Jonah's entry), fixed the Claude chat installer refusal in PR #100, shipped serverless 1v1 Friend Duels (`/daycare/duels`) with 10 curated rescue targets in PR #105, and launched `https://promptwrapped.com` live with a working bidirectional bridge to Daycare (`/?from=daycare` inbound and CLI-only `DaycareEndCard` outbound). Prompt Wrapped is at 0 external users right before our Wave 1 friend seed launches right after class today.
