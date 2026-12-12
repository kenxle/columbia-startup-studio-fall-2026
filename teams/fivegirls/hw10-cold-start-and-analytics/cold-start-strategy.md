# Restroom Ready cold-start strategy

**Team:** Five Girls<br>
**Prepared:** December 8, 2026<br>
**Execution evidence:** Historical implementation and reported activity through December 2, plus a read-only public-content desk audit and guest website QA on December 8.

## 1. What is our cold-start type?

**Content / Supply.** Restroom Ready needs useful restroom information before people have a reason to open the map or contribute. A location alone does not tell someone whether they can enter, what hours apply or how to reach the restroom inside. The Class 10 team table identifies Restroom Ready as Content / supply, with visitors who report details as the hard side.

We addressed the initial empty-map problem by combining official NYC public-restroom records with locations and notes collected from Reddit and other social media. The team confirmed that it used crawlers for this collection. Earlier release records document coverage across all five boroughs and imported source notes appearing in cards. This is an existing foundation, not a new December collection or a claim that every NYC restroom is listed, accurate or open now.

The current supply challenge is sustaining community contributions after the initial map has been populated: users sharing or updating passcodes, submitting new restroom locations and leaving ratings. Continued participation keeps the information useful as conditions change.

## 2. Who is the hard side?

The hard side is **community contributors who continue sharing passcodes, submitting new restroom locations and leaving ratings**. The initial NYC dataset is already available. Our continuing challenge is getting people who use the app to contribute useful information and return to contribute again.

Our concrete starting group is the contributors behind five received location requests: **McDonald's at 208 Varick St, Swallow Cafe at 156 Atlantic Ave, Room 207 at 207 2nd Ave, Take 31 at 15 E 31st St and Michiko Studios at 15 W 39th St**. Their original submissions date from November 8–15. Their identities remain private. These records establish actual location contributions; they do not establish repeat contribution or passcode/rating activity by the same people.

**Zheli Chen supports this process as moderator**, reviewing location requests and operating the admin dashboard. Moderation helps publish and maintain community-supplied information, while continued participation comes from the contributors.

## 3. What are our primary and secondary strategies?

### Primary: Content seeding

The classroom decision table pairs an empty platform with **Content seeding**. We supplied the initial information ourselves so a first visitor could find locations before there was a large contributor base. The October 15 citywide release and October 21–24 source imports are historical execution of that strategy.

The seeded map gives people immediate value while the community supplies additional passcodes, locations and ratings. The existing contribution and moderation workflows support that ongoing supply. The admin dashboard lets Zheli approve or deny new location requests and manage improper public comments. On December 2, five location requests were approved and their public map records were checked.

### Secondary: Single-player mode

The decision table pairs Content seeding with **Single-player mode**. One person can use Restroom Ready to find a suitable restroom without inviting friends or waiting for other users to join. The website allows guest search, filtering, public card viewing and directions. Saving and contributing require an accepted account. The released iPhone flow retains its account requirement, but the lookup still works independently of a social network.

The November 30 Hudson Park Library walkthrough is one concrete example of independent lookup value. It was completed by a signed-in team member, so it does not establish first-time guest usability or new-user conversion. A December 8 anonymous browser check also confirmed that the website can show search results and a restroom detail card without signing in. That check was Codex-assisted desk QA, not a first-time human target-user session.

## 4. What did we do this week?

### Completed this week: December 7–13

The two actions below were completed on December 8 and correspond to our two selected strategies.

| Strategy | Completed action | Observed outcome |
| --- | --- | --- |
| Primary — Content seeding: maintenance of seeded records | December 8, 2:36 PM EST: Codex performed a read-only desk audit for the team of those five previously approved venues, with 20 exact public-document reads. | All five listings were still publicly readable. The checked listing/hours/access sources supplied no restroom schedule for any of the five. Four step-free fields and two entry rules were unknown. Swallow Cafe's stairs note and Michiko Studios' eighth-floor note identify specific route questions for moderation. No records were edited, operators contacted or on-site visits claimed. [Audit evidence](evidence/public-content-audit-2026-12-08.md). |
| Secondary — Single-player mode | December 8, 2:31 PM EST: a Codex-assisted check used a fresh anonymous browser context, searched “Hudson Park” after the website loaded and opened Hudson Park Library. Analytics requests were blocked for QA. | The search showed Henry Hudson Park and Hudson Park Library. The library card opened without authentication and displayed Tuesday 10 AM–6 PM; entry-code, purchase and access notes remained “Not reported.” A Google Maps walking-directions link was present but was not followed. The completed attempt recorded zero page errors. This was a desk check, not a physical visit or first-time human test. [Captured page text and links](evidence/guest-hudson-detail-2026-12-08.json) · [search screenshot](evidence/guest-hudson-search-2026-12-08.png) · [detail screenshot](evidence/guest-hudson-detail-2026-12-08.png). |

### Earlier execution supporting these strategies

| Strategy | Dated action | Outcome and limit |
| --- | --- | --- |
| Content seeding | October 15: published the citywide official-directory import. October 21–24: supplemented existing records with social-media and other source information. | Release records describe 1,064 distinct official listings, five-borough searches and imported notes appearing in cards. These are historical inventory and publication checks, not today's live location count or physical inspections. |
| Content maintenance | December 2, 10:39–10:40 PM EST: Zheli reviewed and approved the five venue-specific requests listed above. | Saved live checks confirmed all five approval receipts and their matching public map records. Their original November submission dates remain separate from their December approvals. |
| Single-player mode | November 30: Zheli, already signed in, used location from 435 Hudson St, opened the Hudson Park Library card, checked the reported information, went there and obtained a key at the front desk. | Zheli reported successful restroom use. This supports one listing and one independent lookup on that occasion. It was not a stranger session, a guest-mode test, a complete weekly-hours check or a reported database edit. 435 Hudson St was the starting point, not the library address. |

The first guest QA attempt typed before the website's client controls finished loading and timed out. Waiting for the loaded controls allowed the second attempt to complete. This identifies an initialization timing issue to examine; it does not establish how often human visitors encounter it. The displayed hours are published card information, not a new confirmation that the restroom is open.

Related acquisition activity was also reported: a November 30 Nextdoor placement had 50 views, and a December 1 school-community Instagram Story had 473 views. The team estimated about 20 people registered and opened at least one card from its organic outreach. That is a team estimate without source-level GA evidence or a platform split. Views are not unique users, and this activity does not establish repeat contribution or retention.

### Conclusion

The initial dataset and independent lookup flow are already operating in the released product. This week's completed actions were the five-record public-content audit and anonymous guest search/card-opening check. They documented specific information gaps and confirmed that guest lookup works. Our continuing focus is attracting and retaining community contributors who share passcodes, submit locations and leave ratings, alongside user acquisition and activation measurement. The existing moderator workflow supports incoming location requests and corrections.

## Evidence

- [Class 10 cold-start tables and strategies](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/classes/20261113_c10w10_fri_cold-start/class-10-slides.html): Restroom Ready's type and hard side, plus the Content seeding / Single-player mode pairing.
- [HW9 cold-start strategy](https://github.com/imnotmomo/columbia-startup-studio-fall-2026/blob/40c4d20b97ebae325511edacc15b5653fdbd10ea/teams/fivegirls/hw9-ad-result-and-cold-start/cold-start-strategy.md): historical dataset and product implementation, with the team's crawler clarification and development-record references.
- [Team execution report received December 2](https://github.com/imnotmomo/columbia-startup-studio-fall-2026/blob/40c4d20b97ebae325511edacc15b5653fdbd10ea/teams/fivegirls/hw9-ad-result-and-cold-start/execution-evidence/team-report-2026-12-02.md): reported organic activity and the November 30 lookup and visit.
- [December 2 approval log](https://github.com/imnotmomo/columbia-startup-studio-fall-2026/blob/40c4d20b97ebae325511edacc15b5653fdbd10ea/teams/fivegirls/hw9-ad-result-and-cold-start/execution-evidence/admin-approval-log-2026-12-02.md): separate submission/approval dates, public map links and saved verification evidence.
- [December 4 weekly update](https://github.com/imnotmomo/columbia-startup-studio-fall-2026/blob/40c4d20b97ebae325511edacc15b5653fdbd10ea/teams/fivegirls/weekly_update_2026-12-04.md): confirmed activity through December 2 and the remaining measurement gaps.
- [December 8 public-content desk audit](evidence/public-content-audit-2026-12-08.md): five public records checked and specific hours/access gaps. No on-site verification or database edits.
- [December 8 guest website QA](evidence/guest-hudson-detail-2026-12-08.json): fresh anonymous context, captured page text, walking-directions link and zero page errors. QA traffic was excluded from Analytics; this is not a new user or conversion.
