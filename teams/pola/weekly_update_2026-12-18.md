# Weekly Update: AstraPath (Team Pola), December 18, 2026

## Accountability: what we did

### Tech (build)

- **Milstein, Floor 7.** We had planned to get a room-change email from a host. Without a confirmed example, we checked what would change if a seminar moved from Room 707 to Room 708. We traced routes on the map from the elevator lobby to all 15 numbered classrooms. One exit leads to Rooms 701–707. The other leads to 708 and 713–719. That puts 707 and 708 in different hallways even though their numbers are consecutive.
- **Analytics.** We ran Yining’s December 5 first-open code twice with the same stored browser ID. It sent one `sign_up` event. With storage blocked, it sent none. That tells us where the browser count can miss a visit.

### Marketing (grow, analyze)

- **iOS.** The December 17 App Store Connect overview for AstraPath Milstein shows **112 first-time downloads** and **4 redownloads**, alongside **477 impressions**, **275 product page views** and a **38.9% daily average conversion rate**. The overview doesn't show a start date. We kept these figures separate from weekly web traffic in our [analytics snapshot](hw10-cold-start-and-analytics/analytics-snapshot.md). The [one-page December 19 review](hw10-cold-start-and-analytics/analytics-snapshot.pdf) pairs the original Apple report with the usability findings.

<details>
<summary>View the December 17 App Store Connect screenshot</summary>

![AstraPath Milstein acquisition in App Store Connect](hw10-cold-start-and-analytics/screenshots/app-store-connect-dec17.png)

</details>

- GoatCounter showed **6 web visits from December 12–18**, up from 1 the previous week. The [two-week report](hw10-cold-start-and-analytics/screenshots/goatcounter-dec05-18.jpg) shows 7 visits in total. All 7 have an unknown referrer. We can't attribute these visits to a particular channel.
- We updated the [demand strategy](demand_strategy.md) around the person sending the room assignment. A student might only need directions to 708 once. The person organizing the seminar has a new group to guide next semester.

### Product (build, research)

- We prepared our Demo Day deck around one trip through Milstein. The most useful detail to show is what happens after the elevator opens.
- We wrote a [room-change message](hw10-cold-start-and-analytics/cold-start-strategy.md) for a seminar moving from 707 to 708. Someone who passes 701 can catch the mistake while the elevator is still close. We checked the connections on the map. We still need to see which room signs are visible from the lobby.

### Fundraising

- In the deck we separated what a venue could pay for today, mapping and upkeep, from the longer-term work on venue operations. We used our hospital, elevator and warehouse demos to explain the second part.

## Planning: what we're doing next

### Product and tech (build)

- Check the signs at both seventh-floor exits with someone who hasn't been there.  
  **Why:** If 718 is hidden from the lobby, the first instruction needs a landmark people can see sooner.

### Marketing (grow, analyze)

- Ask one host to try the invitation after we check the route. Count recipients and calls for directions, then ask whether the host would use the link again. That tells us whether the note saves the host work.

### Research

- After verifying the signs, give five first-time visitors the room-change message individually. Ask each to find the step-free option and name the elevator. Our target is four of five on the first try. We want at least four to choose the right exit first and all five to reach 708 without help. Record the first turn and the arrival separately.

## Issues

- We cannot confirm whether Meta delivered ads or attribute waitlist signups to the campaign. The [experiment review](hw8-ad-experiment/experiment_card.md#9-result) stays open.
- We still need to separate team and test downloads from the iOS total. We also need to measure how many first-time visitors open the app, preview a route and start navigating. The 112 downloads alone can't tell us how many people reached a room.
