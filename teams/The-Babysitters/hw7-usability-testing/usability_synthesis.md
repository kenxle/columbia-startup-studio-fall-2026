# Usability Synthesis - The Babysitters (HW7 Revision)

**Sessions run:** 5 total (4 hands-on product sessions including 1 real stranger: P5 Butler CS junior on `mychatrecap.com` 12/10, P4 Zach on early Chat Recap 12/4, P3 Collin on `claudedaycare.com` 12/3, P2 Jonah on `claudedaycare.com` 12/3; plus P1 Mansi's 11/10 SIPA stranger concept interview w/ no product use).  
**Participants who reached the aha moment:** 1 of 4 cleanly on their own (P5 stranger on `mychatrecap.com` hit both the Crashout mix and "Top Fixes" without help; P2 Jonah partially on Daycare; P3 Collin and P4 Zach only got through setup w/ live help from Josh).  
**Note on versions tested:** P2 and P3 tested `claudedaycare.com` on 12/3. P4 tested our first early Chat Recap build (`promptwrapped.com`) on 12/4, after which we completely redesigned the site and onboarding flow. P5 (stranger) tested the redesigned `mychatrecap.com` on 12/10.

## Patterns across sessions

- **Privacy, server uploads, and "what does this touch?" come up immediately** (4 of 4 hands-on sessions: P2, P3, P4, P5)
  - P5 refused raw chat upload on screen 1 and asked `"Does it post my data publicly?"`, `"Can it see my projects code?"`, and `"Is it free?"`
  - P3 Collin stopped mid-setup on FaceTime asking `"is my data safe like is claude actually going onto a server somehow?"`
  - P4 Zach hesitated before signing up and texted `"Prove it"` 4 days later, which caught a real bug where raw upload keys were still in storage
  - P2 Jonah flagged that Daycare's prompt never said what model ran or what quota it used (47% to 48%)

- **First-screen clutter and terminal/setup friction tripped up everyone** (4 of 4 hands-on sessions: P2, P3, P4, P5)
  - P5 thought the header might be an AI extension / OpenRouter, tried clicking the non-clickable `"Connect ChatGPT..."` step card, and said the first page had too much going on
  - P3 Collin tried reading the whole quick-paste prompt himself (which confused him more) and got lost juggling overlapping terminal and browser windows until Josh told him to move them side by side
  - P2 Jonah hit mismatched signed-out vs signed-in prompts and stalled on Claude Code's `/exit` ghost text
  - P4 Zach landed in the wrong connect route (`/app/connect` vs `/start`) and his agent printed confusing settings steps

- **Concrete outputs hooked people, clever/dense stuff didn't** (3 of 4 hands-on sessions: P3, P4, P5)
  - P5 didn't get what the `"Polite in Chat, Bossy in Terminal"` title meant, skipped the Story card completely, skimmed past the charts, and lit up at subscription `$` value, the Crashout mix, and `"Top Fixes"`
  - P4 Zach reacted lukewarmly (`"kind of interested in some of it, not really"`) to the early dense fast-moving Story slides
  - P3 Collin questioned `"whats the point of this"` during CLI setup because the payoff wasn't obvious before doing work

- **No clear live progress / results loop broke momentum** (3 of 3 live-run sessions: P2, P3, P4)
  - P2 Jonah finished Sheet Rescue in 41s w/ no terminal command to see his check results
  - P3 Collin wasnt sure what the agent was doing or when it finished during setup/run
  - P4 Zach had zero build progress on screen after upload so Josh had to check backend job state manually

## What surprised us

- **P5 tried to click the static step card and completely skipped the Story card.** We thought the Story card was the obvious main thing to click in the sample recap, and didn't expect anyone to try clicking the 3-step info cards on the homepage.
- **"Top Fixes" beat the charts.** A CS Claude Code user scrolled straight past the visual charts and stopped dead on `"Top Fixes"` in the written report (`"so many dumb mistakes my AIs make over and over again"`).
- **Even Claude Code power users hate multi-window CLI setup.** Both P3 Collin (reading the whole prompt + overlapping terminals on FaceTime) and P5 (`"I wish it was just a skill I could download and tell my claude to use"`) pushed back hard on setup friction.
- **Zach's `"Prove it"` text caught a real backend bug.** Raw `uploads/` and `v2/bronze/` keys were still sitting in `store_items` days after his build finished.

## What we're changing and why

### 1. Cut hero clutter, answer privacy/code/pricing upfront, and fix dead-click step cards

> **What we observed:** P5 thought the header might be OpenRouter/an extension, said the first page had too much going on, asked `"Does it post my data publicly?"`, `"Can it see my projects code?"`, and `"Is it free?"`, and clicked the non-clickable `"Connect ChatGPT..."` card. P3 Collin and P4 Zach both stalled over server/privacy fears before even starting.
>
> **What we're changing:**
> - *Already changed (after P3/P4):* Purged raw `uploads/` and `v2/bronze/` keys from storage, made deletion automatic after report generation, and tightened privacy copy during the full site redesign before P5's session.
> - *Changing next (from P5):* Simplify the redesigned hero to immediately say Spotify Wrapped + workflow fixes for your AI chats, put a 3-item trust line right below it (private by default, scans prompts only / never repo code, free), move the sample recap higher, and either link the `"Connect ChatGPT..."` step card into `/start` or remove button-like card styling.
>
> **Why:** Every stranger hits trust and clarity objections in the first 10 seconds before they ever see the sample recap.

### 2. Surface "Top Fixes" and Crashout mix higher, fix confusing card labels, and make Story obviously clickable

> **What we observed:** P5 didn't get what `"Polite in Chat, Bossy in Terminal"` meant, didnt know what each mix contained, skipped the Story card completely, skimmed past the charts, and got hooked on `$` value, Crashout mix, and `"Top Fixes"`. P4 Zach bounced off the early dense Dec 4 Story slides.
>
> **What we're changing:**
> - *Already changed (after P4):* Completely redesigned the site and Story view after Zach's walkthrough (cleaner mobile framing, pause/step controls, separate written report and Mixes).
> - *Changing next (from P5):* Add a clear `"Play Story"` button on the Story card, swap opaque titles like `"Polite in Chat, Bossy in Terminal"` for plain labels + 1-line mix previews, and move `"Top Fixes"` + `$` value to the top of the Report page above the charts.
>
> **Why:** People dont decode clever titles or dig past charts - putting the actual aha moments front and center gets them hooked right away.

### 3. Simplify onboarding into one clean screen + local downloadable skill path

> **What we observed:** P3 Collin got tangled in overlapping terminal windows and reading the whole quick-paste prompt, P2 Jonah hit mismatched prompts and `/exit` ghost text, P4 Zach landed in the wrong connect flow, and P5 explicitly wished for a downloadable local Claude skill because setup looked confusing.
>
> **What we're changing:**
> - *Already changed (after P2/P3/P4):* Replaced the messy multi-path connect flow with a single step-by-step onboarding screen, decluttered the CLI setup step, and added zero-install `.zip` upload options on Daycare.
> - *Changing next (from P5):* Package the local Chat Recap flow as a dead-simple downloadable skill so Claude Code users dont have to juggle setup flags or copy long prompts.
>
> **Why:** Almost every drop-off happened before the user got their first output.

### 4. Make build progress and results visible in place

> **What we observed:** P2 Jonah had no CLI command to read check results, P3 Collin wasnt sure what the agent was doing during the run, and P4 Zach stared at a blank wait after uploading.
>
> **What we're changing:**
> - *Already changed (after P2/P3/P4):* Added real-time build progress status on Chat Recap so users watch each stage run live, and added automatic practice scoring + inline run summaries on Daycare.
>
> **Why:** Waiting on a black box kills momentum right before the payoff.

## What we're not changing (yet)

- **Scanning users' project source code (P5):** Keeping Chat Recap strictly scoped to prompt/chat logs so the privacy boundary stays simple (`"never sees your project code"`).
- **Pre-setup CLI onboarding for Daycare (P3):** Instead of spending more time polishing Daycare's CLI setup wizard, we shifted our main acquisition wedge to Chat Recap where users can see a full live sample before installing anything.
- **Cleaning up unused OpenCode/Gemini skill folder writes (P2):** Low priority compared to landing-page clarity, local skill UX, and getting to 100 real users.
