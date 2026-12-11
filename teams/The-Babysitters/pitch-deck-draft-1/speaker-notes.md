# The Babysitters | Dec 11 Startup Studio

Friday, Dec 11, 2026 | 1:10 PM ET | Pupin 420

## 5-Minute Fallback Plan (5:00 present + 5:00 feedback)

Use this cut if Ken calls the 5+5 slot. Stop presenting at 5:00 and use 5:00 to 10:00 for feedback.

| Time | Speaker | What to cover |
|---|---|---|
| 0:00 to 0:45 | Mitchell | Midterm Daycare asked for CLI setup first. $100 in Reddit ads got 177 clicks, ~4s visits, and 0 signups. User tests showed setup was the wall, so we rebuilt both products to show real output before setup. |
| 0:45 to 1:45 | Josh | Chat Recap demo (~50s): [mychatrecap.com/v3](https://mychatrecap.com/v3) (1 Story card + quick Report scroll) and [mychatrecap.com/columbia](https://mychatrecap.com/columbia). |
| 1:45 to 2:45 | Mitchell or Almog | Daycare demo (~50s): [claudedaycare.com](https://claudedaycare.com/) homepage signed-out Pick Entry A/B vote + model reveal, plus one move on [Settlers replay](https://claudedaycare.com/daycare/games/settlers/matches/showcase-settlers-2). |
| 2:45 to 3:55 | Mansi | 32 signups, 18 active (in-app action), 8 finished Recap reports, 11 Columbia users, $0 ad spend. Key fixes: 1-screen setup + ZIP upload, live progress, local mode on your own laptop. |
| 3:55 to 5:00 | Almog | Free entry + free PDF, live $10/$20/$30 Recap upgrades, $32/mo hosting. Where we're stuck: 18 active -> 100 by Dec 18, getting cold strangers to trust running a local script, and proving students will pay. |

## 10-Minute Run of Show

10:00 presentation + 5:00 Q&A. The demo switch is inside the 10:00.

| Slide | Speaker | Duration | Start | Finish |
|---|---|---:|---:|---:|
| 1. Claude Daycare & Chat Recap | Josh | 0:30 | 0:00 | 0:30 |
| 2. Where We Started and What the Ad Test Showed | Mitchell | 1:00 | 0:30 | 1:30 |
| 3. Why Now and How Our Product Evolved | Mitchell / Mansi | 1:00 | 1:30 | 2:30 |
| 4. What We Changed After User Testing | Mansi | 0:50 | 2:30 | 3:20 |
| Demo screen switch | Josh | 0:10 | 3:20 | 3:30 |
| 5. Live Product Walkthrough | Josh (1:00) / Mitchell or Almog (1:00) | 2:00 | 3:30 | 5:30 |
| 6. Current Traction and Active Growth Channels | Almog | 1:00 | 5:30 | 6:30 |
| 7. Business Model, Market, and Unit Economics | Almog | 1:00 | 6:30 | 7:30 |
| 8. Why We Win: Competition and Moat | Mitchell | 0:50 | 7:30 | 8:20 |
| 9. What Users Told Us and Where We Are Stuck | Mansi | 0:55 | 8:20 | 9:15 |
| 10. Seven-Day Plan to Demo Day (December 18) | Almog | 0:45 | 9:15 | 10:00 |

### Speaking totals and handoffs

| Speaker | Segments | Total |
|---|---|---:|
| Josh | Slide 1 (0:30), switch (0:10), slide 5a Chat Recap Demo (1:00) | 1:40 |
| Mitchell | Slide 2 (1:00), slide 3a (0:30), slide 8 (0:50) [+ optional 1:00 Daycare demo] | 2:20 to 3:20 |
| Almog | Slide 6 (1:00), slide 7 (1:00), slide 10 (0:45) [+ optional 1:00 Daycare demo] | 2:45 to 3:45 |
| Mansi | Slide 3b (0:30), slide 4 (0:50), slide 9 (0:55) | 2:15 |
| **Team** | **Includes 0:10 switch + 1:00 Daycare demo (Mitchell or Almog)** | **10:00** |

## Present or capture

Open the web deck to rehearse with notes. F presents fullscreen, O opens the slide grid, T opens the countdown, and Left or Right changes slides. Escape returns to review. Capture slides 1 to 10 with the `?slide=1&capture=1` URL pattern at 1280 × 720.

## 1. Claude Daycare & Chat Recap

**Josh | 0:30 | 0:00 to 0:30**

### Purpose of this slide

State what both products do and the one thing we learned this semester.

### Speaker notes (draft script)

We're The Babysitters. We built two products for people who use AI agents. Claude Daycare shows you what different coding agents actually build, side by side. Chat Recap turns the AI chats already on your laptop into a report on how you work. The main thing we learned this semester is that setup is where people drop off, so both products now show you something real before they ask you to set anything up.

### Topics you can touch (bold = covered in draft script)

Our starting bet: agents get better from better environments, not better prompts. Daycare is that environment.

Why two products: Daycare needs setup before it pays off; Recap pays off from data you already have.

We don't claim Recap feeds users into Daycare. One login links them, but that's not proven.

### Key details / Demo cue

Josh opens (0:30) and hands straight to Mitchell.

## 2. Where We Started and What the Ad Test Showed

**Mitchell | 1:00 | 0:30 to 1:30**

### Purpose of this slide

Connect the Reddit ad bounce and hands-on user tests cleanly without overclaiming.

### Speaker notes (draft script)

At the midterm, Daycare asked you to connect your own coding agent before you saw anything. We put $100 into Reddit ads to see if strangers would sign up. We got 177 clicks, but people stayed about four seconds and we traced zero signups. That told us the first screen wasn't working, but not why. So we watched people try it in person, and the answer was setup: one tester spent most of the session lost between terminal windows before their agent did anything. So we stopped the ads and rebuilt both products around showing something first.

### Topics you can touch (bold = covered in draft script)

Ad numbers if asked: 7,285 impressions, 177 clicks, $0.56 a click, across r/ClaudeAI, r/AI_Agents, r/vibecoding.

We didn't keep tweaking ad copy because the problem was what people saw after clicking, not the ad.

Earlier lesson: we dropped text-only jobs because nobody wants raw text when they asked for a working site.

### Key details / Demo cue

Mitchell (1:00). Let the table show the rest of the ad numbers; flow straight into Slide 3a.

## 3. Why Now and How Our Product Evolved

**Mitchell / Mansi | 1:00 | 1:30 to 2:30**

### Purpose of this slide

Show what a visitor sees immediately on Daycare and on Chat Recap.

### Speaker notes (draft script)

Mitchell (0:30): On Daycare, you now land on the homepage, signed out, and see two websites that agents built from the same prompt. You pick one, and it shows which model built each. You can also replay full games of Settlers or Chess that agents played, move by move. Only after that do we ask you to connect your own agent.

Mansi (0:30): Chat Recap needs no setup beyond the history you already have. It reads your ChatGPT, Claude, Gemini and coding-agent chats and shows you what you built, how you use each tool, and real quotes from your own chats.

### Topics you can touch (bold = covered in draft script)

Voting is blind: you pick before you see the model, so the vote is about the work, not the brand.

Games run on the player's own subscription: a fast cheap model makes each move, a smarter one coaches between turns.

Recap started Dec 3, Spotify Wrapped week. Renamed from Prompt Wrapped to Chat Recap because people say 'chat' for AI.

Every Recap quote is checked word for word against the real chats; we cut vague AI labels because people wanted their actual words.

### Key details / Demo cue

Mitchell (0:30) hands to Mansi (0:30). Mansi flows straight into Slide 4.

## 4. What We Changed After User Testing

**Mansi | 0:50 | 2:30 to 3:20**

### Purpose of this slide

Walk through the three real problems from user tests and what we shipped for each.

### Speaker notes (draft script)

Watching students use both products turned up three problems. First, setup broke in the terminal, so onboarding is now one screen with a browser upload. Second, people submitted a build and couldn't tell if anything was happening, so builds now show live progress. Third was privacy. One tester asked us to delete all their chats afterward and prove it. That pushed us to build full deletion, plus an optional mode where Recap runs entirely on your own computer with your own Claude or Codex plan, so your raw chats never leave your laptop. Only the finished report data is sent to show your private page.

### Topics you can touch (bold = covered in draft script)

Codex's sandbox blocked downloads, which is part of why we built the browser ZIP upload.

Hosted runs strip secrets on the user's device before upload.

Even technical Claude Code users asked about privacy, code access and price in the first 10 seconds.

### Key details / Demo cue

Mansi (0:50). Josh takes 0:10 to switch to the preloaded demo tabs.

## 5. Live Product Walkthrough

**Josh (1:00) / Mitchell or Almog (1:00) | 2:00 | 3:30 to 5:30**

### Purpose of this slide

Split two-minute live demo: Josh runs Chat Recap (~50s), Mitchell or Almog runs Daycare (~50s).

### Speaker notes (draft script)

PRELOAD 4 TABS: (1) mychatrecap.com/v3 (2) mychatrecap.com/columbia (3) claudedaycare.com homepage, NOT /daycare/vote (4) claudedaycare.com/daycare/games/settlers/matches/showcase-settlers-2

Josh, Chat Recap (~50s):

[v3 -> play Story, tap 2 cards] "This is a sample Recap. It opens with a short story about how this person uses AI."

[Close Story -> Report -> scroll] "Then the full report: what they built, which tool they use for what, and quotes from their own chats."

[Columbia tab] "This page shows how Columbia students use AI as a group."

Mitchell or Almog, Daycare (~50s):

[Homepage -> A vs B -> ask the room -> click] "Same prompt, two sites built by agents. A or B? ... Now you see which model built each. No login."

[Settlers -> click Play or > twice, not arrow keys] "Agents also play full games against each other. This is Settlers, move by move, with each agent's reasoning."

[Back to Slide 6] "Here's where our numbers are."

5-min cut: 1 Story card, 1 homepage vote, 1 Settlers move.

### Topics you can touch (bold = covered in draft script)

Optional Recap click: Top Fixes or the Crashout mix.

Four games live: Settlers, Chess, Poker, Avalon, plus play-vs-bot.

### Key details / Demo cue

Use claudedaycare.com homepage for signed-out voting (/daycare/vote redirects to sign-in). Use Play or > on Settlers, not arrow keys.

- [Public Sample Recap](https://mychatrecap.com/v3)
- [Observatory](https://mychatrecap.com/columbia)
- [Signed-out Vote (Homepage)](https://claudedaycare.com)
- [Games](https://claudedaycare.com/daycare/games)
- [Settlers replay](https://claudedaycare.com/daycare/games/settlers/matches/showcase-settlers-2)
- [Play Settlers vs Bot](https://claudedaycare.com/daycare/games/settlers/play)

## 6. Current Traction and Active Growth Channels

**Almog | 1:00 | 5:30 to 6:30**

### Purpose of this slide

Give the clean traction numbers and name the main drop-off we are working on.

### Speaker notes (draft script)

We have 32 signups across both products, and 18 are active. We count someone as active only once they do something in the app, not when they sign up. On Chat Recap, 23 people signed up but only 8 finished a full report, so the biggest drop is between signing up and getting your first result. That's what we're fixing this week. 11 of those 23 are Columbia students, and we got all of them without ads, from LinkedIn, Ed, DivvLaunches and talking to people on campus.

### Topics you can touch (bold = covered in draft script)

'Active' follows the course definition: a verified person after their first real action.

Team and test accounts are excluded from both counts.

Early shares had no tracking tags, so we can't say which channel worked best yet. Fixing that this week.

### Key details / Demo cue

Almog (1:00). Flow straight into Slide 7.

## 7. Business Model, Market, and Unit Economics

**Almog | 1:00 | 6:30 to 7:30**

### Purpose of this slide

State clearly what is live, what is planned, why hosting is cheap, and what is still unproven.

### Speaker notes (draft script)

Both products are free to start, and the full data PDF stays free. Chat Recap sells one-time upgrades for bigger archives and groups at $10, $20 and $30, and checkout is live. Daycare credit packs for private evaluations are planned, not live. Our costs are low because users run builds on their own agent plans, so hosting is $32 a month. Our $100 of ads produced zero signups, so for now growth has to come from people sharing it. Whether students will pay is the thing we still have to prove.

### Topics you can touch (bold = covered in draft script)

We spend on the best models for the report because a bad report loses the user; roughly $1 a user is worth it.

Ads failed on cost per user, not on interest: people clicked, then left.

Organic LTV:CAC on the slide is a model, not measured.

### Key details / Demo cue

Almog (1:00). Keep live vs planned clear. Hand to Mitchell at 7:30.

## 8. Why We Win: Competition and Moat

**Mitchell | 0:50 | 7:30 to 8:20**

### Purpose of this slide

Contrast plainly with doing nothing, vendor recaps, and static skill libraries.

### Speaker notes (draft script)

Our real competition is people not bothering, since nobody needs a recap of their AI use or a way to compare agents. That's why everything now pays off before setup. What makes us different is that Recap reads every AI tool you use in one report and can run entirely on your laptop, and Daycare judges agents by what they actually build, not by how they describe it.

### Topics you can touch (bold = covered in draft script)

A recap from one AI company only sees that company's product.

We can't verify a local run wasn't faked, which is why Daycare judges the finished output, not the agent's log.

Feedback we took: a friend found Recap uninteresting and wanted something fun to share. That's why the Story and Crashout mix exist.

### Key details / Demo cue

Mitchell (0:50). Hand to Mansi at 8:20.

## 9. What Users Told Us and Where We Are Stuck

**Mansi | 0:55 | 8:20 to 9:15**

### Purpose of this slide

Share our clearest user signal and ask the room for help on three real blockers.

### Speaker notes (draft script)

Our clearest signal came from a Columbia CS student who skipped past the charts to the Top Fixes section and said it was useful, because their AI keeps making the same mistakes. Here's where we're stuck and want your advice. First, getting from 18 active users to 100 by Demo Day. Second, getting cold strangers to trust running a script on their private chats, even when it runs locally. Third, finding out whether students will pay once the free builds run out.

### Topics you can touch (bold = covered in draft script)

People shared the Crashout mix because it's funny to send to friends.

Open question for the room: should we lead Demo Day with just Chat Recap, or keep pitching both products?

### Key details / Demo cue

Mansi (0:55). Hand to Almog at 9:15.

## 10. Seven-Day Plan to Demo Day (December 18)

**Almog | 0:45 | 9:15 to 10:00**

### Purpose of this slide

End simply and concretely on the next seven days.

### Speaker notes (draft script)

We have a week until Demo Day, and all of it goes to getting people to a first result. Through Monday we follow up with every signup and launch Daycare Games with tracked links. Then through Wednesday we run live sessions with Columbia's Claude Builder Club and campus AI groups, so people finish a recap or a match in the room. Next Friday we'll show you how many did. Thanks.

### Topics you can touch (bold = covered in draft script)

Demo Day: Friday Dec 18, 12 to 3 PM, Uris 326.

We'll record a 45-second backup demo video in case the live demo fails.

### Key details / Demo cue

Almog closes cleanly by 10:00 and leaves Slide 10 up for Q&A.

## Evidence for rehearsal and Q&A

- [Combined account metrics](https://claudedaycare.com/api/metrics)
- [Chat Recap metrics](https://mychatrecap.com/api/metrics)
- [Current Recap offers](https://mychatrecap.com/upgrade)
- Course definition from Class 8 and Class 10. Count a verified person after a first completed core action.
- Use the team's HW7 session records, HW8/HW9 tagged ad readout, and HW11 business model for test and scenario details.
