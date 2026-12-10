# The Babysitters: Usability Synthesis (HW7 Revision)

*Status: Updated with structured hands-on sessions for Jonah (Dec 3 Claude Daycare, `session_2.md`), Zach (Dec 4 Chat Recap, `session_4.md`), plus Collin's earlier trading-focused Daycare run (`session_3.md`) and Benjy's Dec 2 Claude refusal logged in PR #100. Waiting only on 1 live hands-on stranger session (`session_5.md`) to satisfy TA Maanas's stranger requirement before opening the final revision PR.*

**Sessions run:** 4 documented sessions so far (3 hands-on with the live products: P2 Jonah on Claude Daycare Dec 3, P3 Collin on Claude Daycare Nov 12, P4 Zach on Chat Recap Dec 4; plus P1 Nov 12 SIPA concept chat with no product use; 1 stranger hands-on session pending as `session_5.md`).  
**Participants who reached the aha moment:** 0 of 3 cleanly without trouble (P2 Jonah: partially, 41-second Sheet Rescue submission worked first try but terminal could not read back the score; P3 Collin: partially, ran a trading visit but lost track of status and completion; P4 Zach: partially, reached a finished Chat Recap only after moderator rescue on onboarding and reacted lukewarmly to the early text-heavy Story).

## Patterns across sessions

- **Setup instructions and multi-path onboarding stalled every first-time user** (3 of 3 hands-on sessions: Jonah `session_2.md`, Collin `session_3.md`, Zach `session_4.md`): On Claude Daycare, Jonah found the signed-out landing page claimed "paste one prompt" while showing a longer multi-step prompt that disagreed with the signed-in `quickstart` prompt, and earlier on Dec 2 Benjy's Claude chat refused the shell-pipe installer outright (PR #100). On Chat Recap (early Dec 4 build), Zach landed in the wrong cluttered onboarding flow and received confusing settings instructions from his agent that forced Josh to step in manually.
- **Missing live status and broken post-submit feedback left users guessing** (3 of 3 hands-on sessions: Jonah `session_2.md`, Collin `session_3.md`, Zach `session_4.md`): Collin could not follow what his Daycare agent was doing in Live or tell when the visit finished; Jonah finished a 41-second Sheet Rescue upload with no CLI command (`challenge report`) to see check results in the terminal; Zach uploaded his Chat Recap data and saw zero live build progress on screen until Josh checked backend job state manually.
- **Data-privacy and usage-cost hesitation hit before the aha moment** (2 of 3 hands-on sessions: Jonah `session_2.md`, Zach `session_4.md`): Jonah flagged that the Daycare setup prompt never stated which model would run or what weekly quota it spent (47% to 48%). Zach hesitated immediately about uploading personal AI chats, required verbal explanation to proceed, and four days later asked Josh to prove his raw data was deleted ("Prove it"), which exposed unpurged raw upload keys in production storage.
- **Dense text-heavy outputs weakened the payoff even after completion** (2 of 3 hands-on sessions: Collin `session_3.md`, Zach `session_4.md`): Collin wanted concrete comparisons and strategy data rather than a vague activity log; Zach was only mildly interested in the early Dec 4 dense, fast-moving Story slides with no clear pause control.

## What surprised us

- **Claude Code's ghost suggestion stalled the `/exit` step (`session_2.md`):** Because Claude Code rendered `/exit` as ghost autocomplete text in the input box, it looked already typed, leaving Jonah's terminal sitting idle until `/exit` was manually entered and sent.
- **Safety receipts earned trust on Daycare, while unverified deletion broke trust on Chat Recap (`session_2.md`, `session_4.md`):** Jonah specifically called out the sha256-pinned installer, file hash list before upload, empty `approved/` folder, and local secret scan as working cleanly on the first try. By contrast, Zach's follow-up ("Prove it") revealed that our early Chat Recap server kept raw `uploads/` and `v2/bronze/` keys in `store_items` after build completion even though we told users data was deleted.
- **Real agents hallucinated confusing settings steps when onboarding had multiple paths (`session_4.md`):** When the early Dec 4 Chat Recap site offered competing connect paths and web-export settings links, Zach's agent emitted confusing settings instructions that blocked him until Josh intervened live.

## What we're changing and why

### 1. Replace cluttered multi-path onboarding and shell-pipe cliffs with one-screen flows and zero-install paths

> **What we observed:** In `session_2.md` (Jonah, Dec 3), signed-out and signed-in Daycare prompts disagreed, `skill install` touched unused OpenCode/Gemini folders, and `"Type /exit"` stalled on ghost autocomplete text (following Benjy's Dec 2 Claude refusal of the shell-pipe installer). In `session_4.md` (Zach, Dec 4), competing connect routes and popups sent Zach into the wrong onboarding flow and caused his agent to print confusing settings instructions until Josh stepped in manually.
>
> **What we're changing:** On Claude Daycare, shipped PR #100 (terminal-first prompt that downloads and reads `install.sh` before running), PR #104/#105 (zero-install browser `.zip` upload alongside standalone `daycare-run.mjs`), and PR #108/#109 (one-screen-at-a-time guided onboarding tour). On Chat Recap, shipped commit `7f447d6` (one-screen-at-a-time onboarding flow replacing the cluttered multi-step connect page) and restored the clean single-paste Builder-First setup prompt (`da1c865`).
>
> **Why:** Every observed hard stall happened before the user reached their first real result. Collapsing setup to one screen at a time and removing shell-pipe/binary cliffs directly cuts first-run abandonment.

### 2. Show immediate live status and in-place results without making users hunt across tabs

> **What we observed:** In `session_3.md` (Collin), Live status was inconsistent and it was unclear when a visit finished and its report was ready. In `session_2.md` (Jonah, Dec 3), Jonah listed "No way to read results from the terminal" as problem #1 after his 41-second Sheet Rescue submission and noted the setup prompt never stated model or quota cost (47% to 48%). In `session_4.md` (Zach, Dec 4), there was no visible live build status after upload, forcing Josh to inspect backend job state manually.
>
> **What we're changing:** On Claude Daycare, enabled automatic deterministic practice scoring (PR #98), added inline Run X-Ray summaries and signed-out voting/Match Studio replays (PR #104 to #114), and unified the account link (`/daycare/recap`, PR #111/#115/#116). On Chat Recap, shipped `/api/v2/live-status` and real-time progress UI (`7f447d6`) so users see every build stage live as it runs.
>
> **Why:** Waiting on a black box with no progress indicator or result summary kills momentum right at the aha moment.

### 3. Make privacy guarantees explicit, honest, and verifiable (with verified raw-data deletion)

> **What we observed:** In `session_4.md` (Zach, Dec 4 and Dec 8), Zach hesitated immediately about uploading personal AI chats, found the early site hard to trust without Josh explaining it verbally, and later asked "Prove it" when told his data had been deleted, revealing unpurged `uploads/` and `v2/bronze/` rows in production storage.
>
> **What we're changing:** Immediately purged all raw `uploads/` and `v2/bronze/` keys for Zach (verified 0 remaining), aligned `/privacy` and `deleteEverything` (commit `5e8f623`), and simplified homepage privacy copy to match exact live behavior ("Secrets scrubbed locally first", "wipe everything in one click", commit `8926619` and `da1c865`).
>
> **Why:** Privacy is the #1 objection before signup on any tool touching personal AI chats. Trust holds only when the deletion behavior matches the claim verbatim.

### 4. Replace dense text dumps with scannable visual payoffs and signed-out first-click value

> **What we observed:** In `session_4.md` (Zach, Dec 4), the early Story slides moved too fast without a clear pause control and looked like a small-text dump, leaving Zach only mildly interested even after completing his report. In `session_3.md` (Collin), vague activity logs failed to give him concrete head-to-head comparisons.
>
> **What we're changing:** Rebuilt Chat Recap's Story UI with edge-to-edge mobile framing, clear pause/step controls, and a separate structured Engineering Monograph (`fc84559`, `da1c865`). On Claude Daycare, removed the pre-value login wall and confusing "blind" jargon (PR #109/#110) so visitors immediately compare live `weather.gov` / Hacker News builds or replay AI Settlers, Hold'em, Chess, and Avalon matches in Match Studio (PR #112 to #114).
>
> **Why:** Showing a real visual payoff on the first click eliminates the need to convince someone to install a tool on faith.

## What we're not changing (yet)

- **Custom stock-trading competitions (`session_3.md`):** Collin asked for head-to-head trading performance comparisons; deferred because real-time market/financial evaluation falls outside semester scope and our new strategy-game ladder (Settlers, No-Limit Hold'em, Chess, Avalon) tests the same multi-turn competitive urge cleanly.
- **OpenCode and unused multi-agent runner folders (`session_2.md`):** Cleaning up unused OpenCode/Gemini skill directory writes is low priority compared to zero-install `.zip` uploads and campus user growth.
- **Public Local BYOK tab on `mychatrecap.com`:** Kept unlisted while we validate the core hosted onboarding and privacy-deletion flow first.
