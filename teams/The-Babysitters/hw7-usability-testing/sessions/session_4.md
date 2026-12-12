### Session 4

**Date:** 12/4/26 (~9:15-9:55pm) + deletion follow-up 12/8/26  
**Participant:** P4 (Zach)  
**Who they are:** friend, Columbia student, heavy AI user (both web chats and coding agents)  
**How we found them:** sent him the early invite link (`promptwrapped.com/?cohort=columbia&pass=JOSH20X`) before the mychatrecap rebrand and watched him try it  
**Stranger or someone we know?** someone i know (friend)  
**Consent form signed?** No  
**Recording consent?** No  
**Recording link:** none (in person notes + live debugging timestamps from that night)  
**Moderator:** Josh  
**Note-taker:** Josh

#### Task-by-task observations

##### Task 1 - Open link, read privacy info, sign up

- **What they did:**
  - opened the invite link next to me and stopped almost right away when it asked for his AI chats
  - didnt really buy what the early landing page said about privacy
  - only signed in w/ google after i explained how the redaction works out loud

- **What they said out loud:**
  - immediately hesitant about sharing personal chats
  - asked what happens to the data, hard for me to point to anything clear on the page

- **Completed?** With trouble (had to explain privacy myself first)

##### Task 2 - Onboarding & connecting/uploading chats

- **What they did:**
  - after signing in he hit the messy early onboarding (`/app/connect` vs `/start`) with competing popups
  - pasted the setup prompt into his coding agent
  - his agent started telling him to go into settings / export menus that made no sense and didnt match the page
  - he got stuck and basically handed it to me so i had to step in, switch flows, and push live fixes (`7f447d6`) before his upload went thru

- **What they said out loud:**
  - confused by what his agent was telling him to click in settings
  - both of us were getting frustrated at how messy the signup/connect screens were

- **Completed?** With trouble (definitely couldnt have finished without me stepping in)

##### Task 3 (aha moment) - Wait for build & look at the early Story

- **What they did:**
  - after upload finished, there was zero progress bar or build status on screen - i had to check the backend job manually at 9:29pm just to know it was running
  - once the early Dec 4 Story loaded (super dense text slides moving too fast w/ no obvious pause button), he clicked thru a bit and lost interest pretty quick

- **What they said out loud:**
  - "kind of interested in some of it, not really"

- **Completed?** Yes (got to the report w/ my help, weak reaction to the early slides)

##### Task 4 (follow-up 12/8) - Checking if his data was actually deleted

- **What they did:**
  - 4 days later he texted asking to make sure his uploaded chats were deleted
  - when i told him they get deleted after the report finishes, he didnt just take my word for it
  - i checked supabase to be 100% sure and found raw `uploads/` and `v2/bronze/` keys were still sitting in `store_items` - purged all of them immediately and verified 0 left

- **What they said out loud:**
  - "Prove it"
  - "I email them?" (asking if he had to email support@mychatrecap.com)

- **Completed?** Yes (after manual purge + checking DB)

**Hesitations:**
- froze right before sign-up over sharing personal chats
- kept pausing on the messy connect screens and weird settings instructions his agent printed

**Wrong clicks:**
- went into `/app/connect` instead of the `/start` browser path because there wasnt one clear flow

**Questions out loud:**
- how is my chat data handled / do you keep it
- where are these settings my agent is talking about
- "Prove it" / "I email them?" (on Dec 8)

**Dropped tasks:**
- self-serve onboarding (would have totally bounced if i wasnt sitting there)

**Workarounds:**
- i explained privacy verbally, rescued his onboarding live, checked backend build status myself, and manually verified deletion in supabase on Dec 8

**Did they reach the aha moment?** No / barely. Getting stuck on onboarding + waiting on a blank screen + super dense text slides killed the vibe, and afterwards he cared more about proving his chats were deleted than sharing the recap.

#### Post-session answers

1. **Most confusing part:** messy multi-path onboarding, agent telling him to open random settings, and zero live build progress
2. **Privacy takeaway:** just saying "we delete it" isnt enough - his "Prove it" check literally caught a real bug where raw upload keys werent auto-purging
3. **Report reaction:** mild interest in a couple things, early Dec 4 slides were way too dense and fast

#### Quick insight

The biggest thing this session showed us was that privacy skepticism hits before click 1, messy multi-path onboarding + no build status breaks self-serve completely, and people actually want proof their raw chats get deleted (which caught a real deletion bug for us).
