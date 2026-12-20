# What we need to get right before a host shares a route

**Team Pola · HW9 · December 19 revision**

A first-year student asked for Northwest Corner 502 and got directions to a water fountain. The instructions were clear enough that the student nearly followed them. That is why we put route reliability first. A host can forward one wrong answer to an entire class.

## Impact and effort

We used the [three HW7 sessions and synthesis](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/teams/pola/hw7-usability-testing/usability_synthesis.md) and our [original backlog](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/126/files). We've narrowed each item to a testable change for Milstein.

A high-impact issue can send someone to the wrong place or stop them finishing the trip. Medium-impact work helps them recover or report a problem. Low effort fits an existing screen, medium effort changes interaction logic and high effort requires map or field validation. These are planning estimates.

**Route reliability is a prerequisite for sharing.** After that we take higher impact first, then lower effort. Within a tie we fix the earliest point of confusion in the trip. The [spreadsheet](priority-matrix.xlsx) recalculates the order.

| Rank | Next change | Impact | Effort | Evidence and acceptance test | AI could help with |
| --- | --- | --- | --- | --- | --- |
| **★ 1** | Verify the first turn after the elevator | High | High | P2 nearly missed a turn. Walk to 707 and 708 from the same lobby, check the signs and require five of five unaided arrivals for the 708 invitation. | Flag disconnected doors for human review. |
| 2 | Name the starting entrance | High | Low | P1 couldn't match a map node to their surroundings. A newcomer should be able to select the Lehman Lawn entrance from the sign they see. | — |
| 3 | Match building and room together | High | Medium | P3's search failed. “Northwest Corner 502,” “NWC 502” and “502” in that building must return the same room. An unknown room must never open a route to a different place. | Suggest aliases for a mapper to approve. |
| 4 | Explain the accessible route on the current card | High | Medium | P1 initially overlooked the checkbox. P3’s example page had no switch for the selected room. Keep the destination selected, name the elevator and flag unchecked sections. Four of five new visitors should find the option and name the elevator on their first attempt. | — |
| 5 | Keep the next landmark visible on a phone | High | Medium | P2 couldn't tell how far to walk. At the seventh-floor exit show the next confirmed sign and the turn together, without scrolling or rotating the map. | — |
| 6 | Keep the building and floor visible when returning | Medium | Low | P3 left through a demo link. Return to the same floor and selected room after opening building details. | — |
| 7 | Let visitors report the exact wrong turn | Medium | Low | A map update needs a location. A report from the elevator should include floor, expected hallway and a description of the sign, with no personal details required. | Group similar reports by location. |

## What waits

We'll defer a wider campus rollout until we can verify both elevator exits at Milstein. A second building multiplies the number of signs we have to maintain. We'll also defer beacons and personalized route histories. Neither would stop a search for 502 from returning a fountain. QR posters can wait until the department agrees to share the route and we know which entrance visitors actually use.
