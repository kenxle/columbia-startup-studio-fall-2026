# Public-content desk audit — December 8, 2026

**Completed:** December 8, 2026, 2:36 PM EST (19:36:31 UTC).<br>
**Method:** Codex performed a read-only desk audit for the team, using 20 unauthenticated HTTP GETs for five previously approved venues. No database records were changed. This was not an on-site visit, operator confirmation or first-time-user usability session.

## Scope and results

The audit checked each venue's public listing and its exact public hours-update, structured-access and research-profile document paths. All five listings returned HTTP 200. Each of the 15 checked supplementary document paths returned HTTP 404. A missing document does not establish that a venue is closed or an amenity is absent.

| Previously approved venue | Entry rule stored in listing | Step-free field stored in listing | Hours in checked listing/hours/access records | Route information and review item |
| --- | --- | --- | --- | --- |
| [McDonald's, 208 Varick St](https://nyc.imfinethanku.me/find/?place=community-4mIxGhjZz7FJfNFxYaKu) | Public | Unknown | Not supplied | Code required is reported, but the checked records do not explain the entrance or route. Confirm restroom hours and route before adding those facts. |
| [Swallow Cafe, 156 Atlantic Ave](https://nyc.imfinethanku.me/find/?place=community-Eo7s7qOijHr9hBlhKibr) | Public | Unknown | Not supplied | Existing note: “Go straight down the stairs without entering the cafe.” Do not infer a stair-free alternative. No code required is reported. |
| [Room 207, 207 2nd Ave](https://nyc.imfinethanku.me/find/?place=community-1awd0Z0rwnR9272lSzju) | Customers | Unknown | Not supplied | No route note or structured elevator/entrance evidence in the checked records. Preserve the customers-only entry rule. |
| [Take 31, 15 E 31st St](https://nyc.imfinethanku.me/find/?place=community-28tnWPpvnzKiVp4lqoNp) | Unknown | Unknown | Not supplied | Entry requirements and the restroom route need confirmation. |
| [Michiko Studios, 15 W 39th St](https://nyc.imfinethanku.me/find/?place=community-VwsmtJc6DlqIuYOALCKo) | Unknown | Yes | Not supplied | Existing note: “8th floor.” The positive step-free field has no structured elevator or complete-route report in the checked records. Request supporting route details before describing the route further. |

The measurable result is **five published records checked, five missing schedules in the checked sources, four unknown step-free fields and two unknown entry rules**. No factual contradiction was established. Swallow Cafe's stairs note and Michiko Studios' upper-floor note identify specific follow-up questions, rather than proving the listings false.

## Follow-up for moderation

1. Ask the original contributors or operators for restroom-specific hours for these five venues. Venue business hours should not be substituted without confirming that they apply to the restroom.
2. Prioritize the Swallow Cafe route and Michiko Studios elevator/entrance details. Keep unknown details unknown until supported.
3. Confirm Take 31 and Michiko Studios entry requirements. A published map listing does not itself establish permission to enter.

These are follow-up tasks, not completed contacts, corrections or new approvals. The audit does not reconstruct every card field from visitor reports or bundled source data. Its missing-field findings apply to the public document paths and masks saved below, not every possible data source or the complete rendered card.

## Dates and saved evidence

The five original submissions were made November 8–15 EST. Their approval and public-record creation dates remain December 2 EST. The December 8 retrieval time is not a new visit or observation date. The existing [December 2 approval log](https://github.com/imnotmomo/columbia-startup-studio-fall-2026/blob/40c4d20b97ebae325511edacc15b5653fdbd10ea/teams/fivegirls/hw9-ad-result-and-cold-start/execution-evidence/admin-approval-log-2026-12-02.md) records the separate historical approval evidence.

The [raw masked public responses and audit summary](public-content-audit-2026-12-08.json) preserve each request URL, field mask, HTTP status, retrieval time, original submission timestamp and public create/update timestamps. All 20 saved response-body SHA-256 checks were verified. Public identity fields and actual entry-code values were outside this audit's masks. This is a fresh 2:36 PM capture, saved and reread from local temporary storage after an earlier Desktop copy became unreadable; it is not a reconstruction of that earlier raw file.
