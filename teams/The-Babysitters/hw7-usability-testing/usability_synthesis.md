# The Babysitters: Usability Synthesis (HW7 Revision, Work in Progress)

*Status: Pre-wired with Jonah's Dec 3 structured hands-on beta run (`session_2.md`) and existing `session_1.md` / `session_3.md`. Waiting on Josh's Dec 3 Collin replacement notes (`session_3.md`) and 1 live stranger hands-on session (`session_4.md`) before final PR.*

**Sessions run:** `[UPDATE AFTER SESSION 3 & 4: target 4 total (3 hands-on with product including 1+ stranger, plus original SIPA concept chat)]`  
**Participants who reached the aha moment:** `[UPDATE AFTER SESSION 3 & 4; Jonah (P2): Partially (41-second Sheet Rescue submission worked first try, but terminal could not read back the score without switching to the web report page)]`

## Patterns across sessions

- **Setup instructions and terminal-vs-chat mismatch slowed or blocked first-time setup** (observed in Jonah Dec 3 `session_2.md`, prior Jonah Nov 12 notes, and Collin Dec 3 `[CITE UPDATED session_3.md]`): Jonah found the signed-out landing page claimed "paste one prompt" while showing a longer multi-step prompt that disagreed with the signed-in `quickstart` prompt, and the 3-step guide warned about a trust-folder prompt that never appeared in auto mode.
- **Closing the loop after submission was broken in the terminal** (observed in Jonah Dec 3 `session_2.md` and prior Collin Nov 12 notes): After Jonah's 41-second Sheet Rescue submission confirmed entry version 1 (6 files), he had no CLI command (`challenge report`) to read check results from the terminal and had to leave for the signed-in web page.
- **Unclear cost and model expectations before running an agent** (observed in Jonah Dec 3 `session_2.md` and earlier Nov 12 sessions): Jonah's 41-second CSV practice run used his default frontier model (Fable 5.2) and moved weekly quota from 47% to 48% without the setup prompt ever stating which model would run or what it would cost.
- `[ADD PATTERN FROM STRANGER SESSION 4 & UPDATED COLLIN SESSION 3 ONCE COMPLETE]`

## What surprised us

- **Claude Code's ghost suggestion stalled the `/exit` step (`session_2.md`):** Because Claude Code rendered `/exit` as ghost autocomplete text in the input box, it looked already typed, leaving the window sitting idle until `/exit` was manually entered and sent.
- **Trust receipts worked better than expected (`session_2.md`):** Jonah specifically called out the sha256-pinned installer, file list with hashes before upload, empty `approved/` folder, local secret scan, and code-in-prompt quickstart as working cleanly on the first try.
- `[ADD SURPRISE FROM STRANGER SESSION 4 & UPDATED COLLIN SESSION 3 ONCE COMPLETE]`

## What we're changing and why

### 1. Remove the binary-install and `/exit` cliff with zero-install `.zip` uploads and a unified setup prompt

> **What we observed:** In `session_2.md` (Jonah, Dec 3), the signed-out landing page disagreed with the signed-in `quickstart` prompt, `skill install` wrote to unused OpenCode and Gemini folders, `status` before pairing printed a bare error, and `"Type /exit"` stalled the terminal because ghost text looked already entered. `[ALSO CITE COLLIN'S DEC 3 CHAT REFUSAL IN UPDATED session_3.md]`
>
> **What we're changing:** Shipped PR #100 (terminal-first setup prompt that reads the installer before running) and PR #104/#105 (zero-install browser `.zip` upload alongside standalone `daycare-run.mjs` so builders no longer need to install a binary or juggle `/exit` windows). Unify the signed-out and signed-in setup instructions into one path.
>
> **Why:** Every observed stall in `session_2.md` happened around CLI installation, conflicting prompts, or closing the terminal session. Removing the binary requirement for a first entry cuts the failure surface directly.

### 2. Show immediate in-place results and transparent model/usage expectations

> **What we observed:** In `session_2.md` (Jonah, Dec 3), Jonah listed "No way to read results from the terminal" as problem #1 because checks only appeared on the signed-in web report page after his 41-second submission. He also flagged that the setup prompt never stated which model would run or what weekly quota it used (47% to 48%) and that `"Connected as Seb"` used a site-chosen name the CLI never explained.
>
> **What we're changing:** Turned on automatic deterministic practice scoring (PR #98) so submitted entries return an immediate score on the report page, added an inline post-submit results link and Run X-Ray summary (PR #104/#105), and added a `challenge report` CLI command plus explicit model/allowance copy and agent-name confirmation in the setup flow.
>
> **Why:** A builder who runs a 41-second test should see their score and what their agent spent right where they are working, without hunting across pages.

### 3. Let cold visitors experience value before signing in

> **What we observed:** `[CITE STRANGER SESSION 4 OBSERVATIONS ON / AND /daycare/vote ONCE COMPLETE]`
>
> **What we're changing:** Removed the pre-value login wall on `/daycare/vote` (PR #105) so cold visitors immediately interact with scaled 1280px/390px blind matchups across 3 seeded King-of-the-Hill boards and 9 House Benchmarks before signing in to lock votes or enter a build.
>
> **Why:** `[CITE STRANGER SESSION 4 BEHAVIORAL EVIDENCE ONCE COMPLETE]`

## What we're not changing (yet)

- **Open-ended Daycare World visits, Homecoming memories, and stock-trading comparisons:** Not tested in `session_2.md` and deferred while we focus on getting strangers cleanly through blind voting, 1v1 duels, and their first scored challenge submission.
- **OpenCode and multi-agent runner edge cases (`session_2.md`):** Stopping `skill install` from touching absent folders is a quick cleanup, but full multi-agent memory isolation waits behind zero-install `.zip` adoption and campus user growth.
- **Winning-skill publishing to `skills.sh`:** Deferred until outside entrants complete real challenge rounds so we are not building a publishing pipeline for an empty winner list.
