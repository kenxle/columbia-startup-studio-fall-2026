# Milstein 707 and 708 are one number apart

**AstraPath · Team Pola · HW10 · December 5–14, 2026 · Follow-up on December 18–19**

Imagine a seminar moves from Milstein 707 to 708. The host changes one digit in the calendar invite. A student who knows 707 might walk the same way and look for the next door.

On our map, those trips split as soon as the elevator opens.

## 1. Cold start type

**Content/Supply.** In [HW9](../hw9-ad-result-and-cold-start/cold-start-strategy.md) we asked whether a department would put our directions in a class email. A room change gives us a sharper test. Can we tell the host exactly which part of the old directions to replace?

The host already has the group and a reason to reach everyone. We can supply the one detail missing from “Same time, new room.” The student should be able to use it even if nobody else in the class opens AstraPath.

## 2. Who has to trust the directions

We'd start with **Sopia and the one contact who confirmed our department meeting**. Sopia has already spoken with the department. We'd ask for the last room-change email, with names removed, and an introduction to whoever wrote it. That person can tell us what they'd be willing to send to an entire class.

For the next walkthrough, **Oleh** could verify both exits and watch the visitor’s first turn. **Jiawen** could check whether TopoNavi selected the right corridor. **Yining** could compare that route with what the visitor saw on the phone. We'd ask **the person at the first-floor information desk** which landmarks visitors recognize. “North corridor” makes sense on a plan. Can anyone tell which way north is when the elevator opens?

## 3. Two strategies and what we did

The [Class 10 table](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/classes/20261113_c10w10_fri_cold-start/class-10-slides.html) pairs content seeding with single-player mode when missing content makes the product unusable. We packaged the web version on December 5. We did no new outreach or in-person walkthroughs on December 7–14. The [December 18 checks](verification.md) and December 19 replication were follow-up work.

### Primary — Content seeding

On December 5, Yining changed the Fly deployment to package Milstein's map, the route service and the student web app together. A host could now point visitors to one building link. For the room-change example, we wanted to know which classrooms a visitor could reach through each exit from the seventh-floor elevator lobby.

**December 18 follow-up.** We traced both exits separately, counting the classrooms reachable without doubling back through the lobby. All 15 numbered classrooms on that floor fell into two groups.

| Lobby exit in our map | Rooms reached | Count |
| --- | --- | ---: |
| By the door to Stairs B | 701–707 | 7 |
| Toward Room 718 | 708 and 713–719 | 8 |

**The way to 707 passes 701. The way to 708 passes 718.** That gives us a way to catch a wrong turn while the elevator is still close. The [recorded paths](checks/milstein-floor7.txt) show the first room on each route. We still need to check the sightlines and signs in person.

### Secondary — Single-player mode

Our first-year tester wanted a browser link. The December 5 deployment packaged the browser planner, which visitors can use without TestFlight or an account. Yining added an event for a new browser ID. We can separate it from a waitlist registration by filtering on the site and event method.

GoatCounter recorded [one visit from December 5–13](screenshots/goatcounter-dec05-13.jpg). We don't know who opened it or whether they followed a route.

In a December 18 local test, we ran the first-open code twice with one shared storage record and counted one `sign_up` event. The [repeat check](checks/browser-identity.txt) confirmed the same behavior. A visitor could turn toward 707 by mistake and still count. We need to watch which hallway they choose.

## 4. What we'd put in the invitation

After checking the signs in person, we'd try this note beside the room number in a calendar invite. The link lets each visitor choose their own route.

> **Room change · Milstein 708**  
> Take the elevator to 7. Look for the hallway with Room 718. If you pass 701, head back to the elevator lobby and take the other exit.  
> [Open AstraPath](https://astrapath-milstein.fly.dev/) and choose Room 708 to see the full route or set your route preference.

We'd test the message with five first-time visitors individually before sending it to a class. We'd watch which exit each person chooses and whether they reach 708 unaided. If someone turns back, we'd ask what tipped them off.

**Before we ask a host to share it with the class, at least four of five should pick the right exit first and all five should reach 708 unaided.** A wrong exit tells us to change the landmark. A missed door after the correct exit tells us to improve the last stretch.

*Team records · [Browser preference in the usability sessions](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/76/files) · [Department outreach and tracking plan](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/126/files) · AstraPath web builds `63d415b` and `e4fab7e` · `maps/Milstein/Milstein_Floor7`*
