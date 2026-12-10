### Session 4

**Date:** 2026-12-04 (evening, ~9:15 PM to 9:55 PM ET; follow-up deletion check on 2026-12-08)  
**Participant:** P4 (Zach)  
**Who they are:** Columbia student and heavy AI user (friend of Josh) who uses both web chats and coding agents  
**How we found them:** Direct invite from Josh Hegstad (`promptwrapped.com/?cohort=columbia&pass=JOSH20X`, sent 9:15 PM ET; early Dec 4 release prior to commit `7f447d6` and prior to the Dec 5 rebrand to `mychatrecap.com`)  
**Stranger or someone we know?** Someone we know (friend, Columbia student)  
**Consent form signed?** No (known friend, informal moderated hands-on test)  
**Recording consent?** No (live in-person observation + real-time moderator troubleshooting log on Dec 4 + Dec 8 deletion follow-up)  
**Recording link:** None (observed live in person by Josh Hegstad; exact site version verified from Dec 4 commits `551cecc` and `7f447d6`)  
**Moderator:** Josh Hegstad  
**Note-taker:** Josh Hegstad (live notes and Dec 10 retrospective walkthrough cross-checked against Dec 4 build commits)

#### Task-by-task observations

##### Task 1: Open the invite link, understand how privacy works, and decide whether to sign up

- **What they did:** Opened the Dec 4 evening invite link (`promptwrapped.com/?cohort=columbia&pass=JOSH20X`) with Josh sitting beside him. Stopped immediately when asked to share AI chat history. Waited while Josh verbally walked through how local redaction and privacy worked before deciding to proceed with Google sign-in.
- **What they said out loud:** Expressed immediate reluctance about sharing personal AI chat data right away. Asked how the data was handled and did not trust the early site copy on its own; Josh noted it was difficult to explain clearly from the landing screen.
- **Completed?** With trouble (required verbal moderator explanation to get past initial data-sharing reluctance)

##### Task 2: Complete onboarding and connect/upload AI chat history

- **What they did:** After signing in on the pre-`7f447d6` Dec 4 evening build, landed on a cluttered multi-step onboarding flow (`/app/connect` vs. `/start`) with competing popups and unclear next steps. Pasted the setup prompt into his AI coding agent, which printed confusing instructions telling him to navigate into settings / export controls and Chat Recap settings that he could not parse on his own. Stopped and handed control to Josh, who had to intervene manually, switch to the right onboarding path, and kick off live fixes (`7f447d6`, shipped 11:00 PM ET) before returning to Zach's agent to finish the upload.
- **What they said out loud:** Could not follow the instructions his agent gave him about going into settings; expressed confusion at the signup and connect screens. Josh logged live during the session at 9:28 PM ET that the signup flows were driving them both crazy and that expected onboarding steps and live build status were missing.
- **Completed?** With trouble (blocked without moderator hands-on intervention and live troubleshooting)

##### Task 3: Wait for the build and explore the generated Wrapped Story (aha moment)

- **What they did:** After upload succeeded, looked for progress feedback while the report generated and saw no clear live build status on screen (Josh had to check backend job state separately at 9:29 PM ET without viewing Zach's chat content). Once the finished Story loaded (early Dec 4 dense text-heavy slide layout) and Josh shared a Friend Blend link at 9:41 PM ET, Zach browsed parts of his report briefly and did not linger.
- **What they said out loud:** Showed mild interest in a few items, then trailed off ("kind of interested in some of it, not really"). Josh observed live at 9:32 PM ET that the early Story slides moved too fast with no clear pause control and looked like a cluttered, small-text dump rather than readable visual cards.
- **Completed?** Yes (reached the finished report after moderator help, but weak aha moment on the early slide UI)

##### Task 4 (post-session trust check, Dec 8): Verify data deletion

- **What they did:** Four days after the session (Dec 8), followed up asking Josh to make sure his uploaded chat data was deleted from the server. When Josh told him it was deleted after report generation, Zach asked for proof and asked whether he needed to email `support@mychatrecap.com`. Checking production Supabase for Zach's deletion request uncovered that raw `uploads/` chunk keys and `v2/bronze/` keys were still sitting in `store_items` days after build completion; the team immediately purged all raw keys and verified zero remaining.
- **What they said out loud:** "Prove it" and "I email them?"
- **Completed?** Yes (after manual server purge and verification)

**Hesitations:**
- Stopped immediately before sign-up due to reluctance about sharing personal AI chat history.
- Paused repeatedly on the Dec 4 multi-step connect screen and when his agent output settings instructions he could not map to the UI.

**Wrong clicks:**
- Entered the wrong onboarding flow (`/app/connect` vs. browser `/start` path) because the early Dec 4 site did not force one clear screen-by-screen sequence.

**Questions out loud:**
- How private chat data was handled and whether it stayed stored after generating the recap.
- Where the settings options his AI agent referenced actually lived.
- On Dec 8: "Prove it" (confirming raw data deletion) and "I email them?"

**Dropped tasks:**
- Self-guided onboarding without help (Josh had to step in manually and route around the broken flow).

**Workarounds:**
- Josh verbally explained privacy before sign-up, manually stepped through the correct onboarding path and live fixes on Zach's machine, checked backend build status out of band, and manually verified raw-data deletion on Dec 8.

**Did they reach the aha moment?** Partially / No. He finished generating a report only with hands-on moderator rescue, reacted lukewarmly to the cluttered Dec 4 text-dump Story UI, and cared more afterward about confirming his raw data was deleted than sharing the result.

#### Post-session answers

1. Most confusing part: The split/cluttered Dec 4 onboarding screens, confusing agent instructions referencing settings steps, and having zero visible live status while the report built.
2. Trust and privacy takeaway: Verbal reassurance was not enough on its own; asking to delete his data days later ("Prove it") exposed that raw upload artifacts were not auto-purging after build completion.
3. Reaction to the early report: Mild curiosity on a few highlights, but the dense, fast-moving Dec 4 slide layout did not hold attention.

#### Quick insight

The biggest thing this session showed us was that privacy skepticism hits before the first click, cluttered multi-path onboarding plus missing build-progress status breaks self-serve completion completely, and users expect verifiable, automatic raw-data deletion rather than a verbal promise.
