# Restroom Ready cold-start strategy

**Team:** Five Girls · **Updated:** December 2, 2026

## 1. Cold-start type

**Content / Supply.** Restroom Ready needs useful restroom information before people have a reason to use it or contribute. Someone opening the map for the first time should already be able to find nearby locations and read the available access information.

We addressed this by building the initial dataset ourselves. The map now contains locations across NYC, with official public-restroom listings and information collected and checked through social media. Our next challenge is keeping those details useful as hours, entry requirements and conditions change.

## 2. Hard side

The hard side is the people who supply and maintain restroom details. A map pin alone does not answer whether a person can enter, whether a purchase is required or how to reach the restroom.

Initially, Zheli Chen and the Five Girls team supplied the content by collecting existing information and organizing it into the map. Zheli is also the initial administrator of the moderator dashboard. As visitors submit locations, notes and problem reports, the team can review those contributions through the existing admin platform.

## 3. Two strategies

### Primary — Content seeding

We used crawlers to collect restroom locations and notes from Reddit and other social media, then combined them with NYC official public-restroom data. We used official publications and social-media information to check and supplement the listings. This gave the map an initial supply of locations and practical notes across NYC before we had a large contributor base.

The admin platform was put into operation to approve or deny new restroom requests and remove inappropriate visitor comments. This provides a way to maintain the content as people contribute. The initial dataset gives users something to work with, while moderation supports ongoing updates. On December 2, access for the existing moderator account was restored after an outdated account binding caused a denial, and the live dashboard was checked in Safari.

### Secondary — Single-player mode

One person can benefit from Restroom Ready without inviting friends or waiting for other people to participate. On the guest website, a visitor can search the map, use filters, open a restroom card and check the reported information before deciding where to go. Saving a place and contributing require an account.

This gives people a useful lookup tool on their first visit. After using it, they can save a location or contribute information that helps the next person.

## 4. Execution, results and this week's position

| Strategy | Action already implemented | Observed result |
| --- | --- | --- |
| **Content seeding** | Imported official NYC public-restroom listings and supplemented them with social-media locations and notes. | The initial map has listings across all five boroughs. Earlier release checks confirmed citywide map coverage and that imported source notes appeared in restroom cards. |
| **Single-player mode** | Made the web map available for guest browsing, with search, filters and public restroom cards. | A person can use the lookup workflow independently. Account creation is reserved for saving and contributing. |
| **Ongoing content maintenance** | Put the admin dashboard into operation for reviewing new restroom requests and managing visitor comments. | The review mechanism is available, with the existing moderator account's access restored and checked on December 2. |

These capabilities were implemented before the week beginning November 30. The table above describes that existing foundation, rather than new work completed this week.

### This week's reported execution

On **November 30**, **Zheli Chen**, already signed in, opened Restroom Ready and used location from **435 Hudson St, New York, NY 10014**. The app showed Hudson Park Library as the nearest result in that lookup. Zheli checked its displayed hours and access information, went there, obtained a key at the front desk and successfully used the restroom.

| Strategy | Actual action | Reported outcome |
| --- | --- | --- |
| **Content seeding / supply check** | Checked an existing seeded listing's card and followed its access workflow during the November 30 visit. | The listing led to a usable restroom, with a key obtained at the front desk on that occasion. This supports one existing listing's practical usefulness, not a new import, a complete weekly-hours verification or a database correction. |
| **Single-player mode** | Used the app independently to locate a restroom, read its card and complete the visit. | The lookup led to successful use without waiting for another person to join the product. Zheli was signed in, so this does not test guest browsing or first-time account creation. |
| **Content seeding / supply maintenance** | On December 2, Zheli verified and approved five community restroom requests through the admin platform: McDonald's, Swallow Cafe, Room 207, Take 31 and Michiko Studios. | Live checks confirmed all five approval receipts and their matching public map records. Their original submissions were from November 8–15. See the [approval log](execution-evidence/admin-approval-log-2026-12-02.md) for separate submission and approval times. |

The visit is **one team-member walkthrough**, not two independent tests or a new stranger usability session. 435 Hudson St is the starting point, not the library's address. “Nearest” is the app's result for that attempt. The [December 2 execution record](execution-evidence/team-report-2026-12-02.md) preserves the visit report. The [moderator access check](execution-evidence/moderator-access-check-2026-12-02.md) records the earlier account repair, and the [approval log](execution-evidence/admin-approval-log-2026-12-02.md) records the five subsequent approvals and publication checks.

Our next step is to use incoming submissions and problem reports to identify missing or outdated details, review them in the admin dashboard and update the affected listings. We will prioritize information that affects someone's decision to visit, such as restroom hours and entry requirements.

## References

- [Class 10: Cold Start Decision Table](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/classes/20261113_c10w10_fri_cold-start/class-10-slides.html).
- [Development project](https://github.com/imnotmomo/nyc-restroom): citywide import release record dated October 15, map-source research dated October 24, moderator-dashboard record dated November 5 and guest-browsing record dated November 19.
- Team clarification on December 2: the initial collection used crawlers, the map has citywide coverage, and the admin platform had been put into operation. Current moderator access was subsequently restored and verified.
- [Team execution report received December 2](execution-evidence/team-report-2026-12-02.md): the November 30 lookup and visit, organic promotion results and remaining evidence gaps.
- [Admin approval log, December 2](execution-evidence/admin-approval-log-2026-12-02.md): five verified and approved requests, original reporting dates, review times and public map results.
