# Would you put this route in a class email?

**AstraPath · Team Pola · HW9 · Week ending December 4, 2026**

A Columbia first-year typed “Northwest Corner 502” into AstraPath and almost followed our directions to a water fountain. They tried “502” alone. This time they could tell us which floors the elevator served and that their classroom was the third door on the right.

One bad search can send a student down the wrong hallway. Put that search in a class email and we risk sending the whole class there.

## 1. Cold start type

**Content/Supply.** An invitation distributes the route. It works for one person even if nobody else in the class joins. Our constraint is having a trustworthy route ready before the room assignment goes out.

Once a student finds Milstein 701, they may never need us for that walk again. The person sending the room assignment gets a fresh group of first-time visitors every semester. **We want that sender to use us again for the next class.**

## 2. Who we need first

- **Sopia and the one department contact who agreed to meet us.** Sopia spoke to both departments and can ask for the person who sends the invitations. We'll ask whoever writes the directions, “Which room do people call you about most often, and what do you usually tell them?”
- **Oleh, Jiawen and Yining.** Oleh mapped two Barnard buildings and [moderated the session in which the student got the fountain result](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/teams/pola/hw7-usability-testing/sessions/session_3.md). For the next check, Oleh would trace the doors and test the directions, Jiawen would check the route in TopoNavi and Yining would compare the room labels on the web and iPhone screens. We'd ask the staff member at the Milstein information desk which entrance visitors actually use and where they lose their way.

## 3. Two strategies and what happened this week

### Primary — Content seeding

We chose the supply-first row of the [Class 10 decision table](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/classes/20261113_c10w10_fri_cold-start/class-10-slides.html). A visitor running late has little reason to help us finish a map.

**This week we finished mapping Milbank Hall at Barnard and started Lerner Hall at Columbia.** On December 4, Milbank was waiting for deployment and Lerner was still in progress. Neither was ready to put in an invitation.

For our first walkthrough we'd use Milstein, where we already have a route from the entrance to Room 701. We'll count a room as ready to recommend once someone new to the building can follow the route to the door unaided. That's how we'll judge [our top backlog priority](backlog.md), route reliability.

### Secondary — Single-player mode

P1 initially missed the step-free checkbox. P3 could view an elevator route but could not switch routes for the same room. In the November 30 Milstein iPhone build, Yining put **Faster** and **More accessible** together in the route planner. We also added warnings for sections where we have yet to check for steps.

One visitor can now choose a route privately, even if the host sends everyone the same room number. The November 30 build was prepared for TestFlight. This is the [single-player change we shipped](../hw10-cold-start-and-analytics/verification.md) during the week of November 30. We still need to see whether people notice the choice on their own.

## 4. The next department meeting

We'll bring the 701 example and ask the contact to try one task before we explain the map. “You've just come in from Lehman Lawn. You're going to 701 and want to avoid stairs. What will you do when you get out of the elevator?”

If they can answer, we'll ask for a real room assignment to try next. If they need to call a colleague, we'll write down the question. That's the next detail the route needs.

*Team records · [Usability sessions and synthesis](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/76/files) · [December 4 update](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/126/files) · Milstein iPhone build `0efd7f5`*
