# Weekly Update: Aditya (Gable), December 4, 2026

## Accountability: what we did

- **Build:** Michelle changed the UI to feel more intuitive, and added new buttons so people can see a place's pictures more easily. She also added chat: group chats and individual (private) chats between people. We did these because the usability sessions showed people got confused around search and messaging, and Messages was the most confusing screen in sessions 2 and 3.
- **Grow:** Ran the $100 Reddit ad test from Nov 20 to Nov 27, with Reddit suggesting r/columbia, r/nyc_sublets and r/nycollegestudents. Ad delivery shows Nov 22 to Nov 28: 8,676 impressions, 68 clicks, $81.27 spent. **Signups: 0.** The only two accounts tagged to the ad were our own test accounts, so we excluded them. Our bar said 2 or fewer is a FAIL, so it is a FAIL. We had planned for about 60 clicks and 3 signups: clicks matched the plan, signups did not. Then, on Dec 3, Sam posted in two Columbia housing groups on Facebook (98.6K and 41.5K members), offering to set up a listing on Gable for any student who is subletting. Too early for results; we read them on Dec 10.
- **Analyze:** Read the result once after the end date, as the card says: Supabase for signups (excluding our two test accounts) and Google Analytics as a cross-check (86 sessions from Paid Social). Written up in section 9 of the experiment card. We also caught that our daily check had counted our own test accounts as signups, and fixed it, so no test account is in the result.
- **Research:** No new usability sessions since Nov 11. We wrote our cold start plan (`hw9-ad-result-and-cold-start/cold-start-strategy.md`) and looked at what students actually post in the Columbia housing groups: most posts are students offering their own room, which is the supply we need.

## Planning: what we're doing next

- **Build:** Make "Sign up" the obvious path and put the search box first on the first page (backlog #1). The ad sent 68 people to the homepage and none made an account, and our usability testers all tried to sign in before they had one. Then retry Google sign-in.
- **Grow:** Stop the paid ad; the campaign is off. Go back to outreach to real students, as in our cold start plan: post in Columbia housing groups and set up listings by hand for anyone who replies, within 24 hours. Read the two Facebook posts on Dec 10 against our bar (3 replies and 1 live listing is a pass, 0 replies is a fail). After the first-page fix, re-run the ad.
- **Analyze:** Fix the Google Analytics `account_created` key event so it matches Supabase, and keep counting signups by UTM.
- **Research:** 3 to 5 usability sessions on the current site, with at least one stranger, focused on sign-up, the search box and sending a message.

## Issues

- **The ad did not produce signups,** and one ad with one audience can't tell us whether the message or the page was the problem. We fix the page first.
- **Analytics:** Google Analytics sessions (86) are higher than Reddit's clicks (68), because they include our own test visits.
- **Supply:** still few real listings, which every tester raised.
