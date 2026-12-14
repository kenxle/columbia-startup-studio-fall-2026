# Gable backlog (ranked with RICE, Nov 2026)

Ranked with **RICE** (Reach x Impact x Confidence / Effort), using the class scales: Reach 1, 2, 3, 5, 8, 13; Impact 3, 2, 1; Confidence 100%, 80%, 50%; Effort 1, 2, 3, 5, 8, 13, 21. The arithmetic is in [backlog_rice.csv](backlog_rice.csv).

**Inputs:** the three usability sessions (Nov 6, 10, 11) and `hw7-usability-testing/usability_synthesis.md`, our own earlier backlog, and the Reddit ad result (68 clicks, 0 signups; see section 9 of `hw8-ad-experiment/experiment_card.md`). The ad sent 68 people to the homepage and none made an account. That is why #1 is the sign-up path.

AI = a place where AI could help.

| Rank | Item | Reach | Impact | Confidence | Effort | RICE |
|---|---|---|---|---|---|---|
| 1 ⭐ | Sign-up path and search box first on the first page | 13 | 3 | 80% | 2 | **15.6** |
| 2 | One clear commute line on each listing card | 8 | 1 | 80% | 2 | 3.2 |
| 3 | "We'll look for it" request when a search finds nothing | 8 | 2 | 80% | 5 | 2.56 |
| 4 | Real supply: first 10 real listings from our network | 13 | 3 | 80% | 13 | 2.4 |
| 5 | Re-test Messages and sign-up with real people | 3 | 2 | 100% | 3 | 2.0 |
| 6 | Sign in with Google | 5 | 1 | 50% | 8 | 0.31 |

## 1. ⭐ Sign-up path and search box first on the first page

- **What:** a new visitor lands in sign-up, not sign-in, and the "what do you want" box comes first.
- **Why it is #1:** all 3 testers tried to sign in before they had an account, and 2 of 3 missed the chat search. The Reddit ad then sent 68 clicks to this page and produced 0 accounts. It is cheap (copy and button order) and it touches every new visitor, so it scores 15.6, far above the rest.
- **AI:** no.

## 2. One clear commute line on each listing card

- **What:** replace the two or three travel lines and "Replies in ~3h" with one line: minutes to Columbia.
- **Why:** 2 of 3 testers did not understand them ("Is that how far away it is?"). Small and cheap, so it ranks second even though its impact is lower.
- **AI:** yes. The commute can be worked out from the listing's address.

## 3. "We'll look for it" request when a search finds nothing

- **What:** when no sublet fits, say "We don't have that one yet", take the email and the request, and answer within 48 hours by hand.
- **Why:** all 3 testers said there are too few listings, and today an empty search is a dead end. It is built on the `no-results-request` branch but not merged, and it needs an email service. It also matches our cold start plan (Wizard of Oz).
- **AI:** yes. AI can read the request, match it to listings and draft the reply.

## 4. Real supply: first 10 real listings from our network

- **What:** ask students who are away to post their place with List your room, make posting faster, and ask new accounts "subletting your own place?" once.
- **Why:** supply came up in 3 of 3 sessions. It scores lower only because Effort is 13 (mostly outreach by hand). We don't treat the score as the whole story: this one is our biggest blocker, so the cold start plan works on it every week.
- **AI:** yes. AI can pick the best cover photo (the first real listing leads with a bathroom photo) and tidy a description.

## 5. Re-test Messages and sign-up with real people

- **What:** 3 to 5 sessions on the current site, with at least one stranger, on sign-up, the search box, and messaging a lister.
- **Why:** we changed a lot since the first sessions (sign-up step, hearts, photo gallery and new picture buttons, private messages, group chats), and the old Messages screen was the most confusing part. We have not checked the fix.
- **AI:** no.

## 6. Sign in with Google

- **What:** a Google button on sign-up and sign-in.
- **Why:** it removes typing a password, but it only helps people already past the first page, and our first attempt failed. Confidence is only 50%.
- **AI:** no.

## Not building (yet)

- **A "Why you can trust them" panel with vouches and LinkedIn or Instagram cards.** We have no real data for it and no tester asked for it.
- **Payments or booking inside Gable.** Renters and lister deal directly, and we tell people to see the place and the lease before they pay.
- **Scraping StreetEasy, Zillow or Facebook listings.** Their terms don't allow it, so supply has to come from students.
- **A native mobile app.** The web site works on a phone and we don't have the time.
- **More filters and map layers.** No tester got stuck on search itself; the problems were around it.
