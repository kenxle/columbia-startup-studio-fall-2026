# Weekly Update: AstraPath (Team Pola), December 11, 2026

*Retrospective for December 5–11, prepared December 18.*

## Accountability: what we did

### Tech (build)

- **Milstein on the web.** On December 5, Yining updated the Fly deployment to bundle the student app, Milstein map and routing service. A visitor can follow a browser link without joining TestFlight. That matters for someone who needs directions once, on the way to a meeting.
- **Counting first opens.** Yining added GoatCounter to the public web build and a GA4 event when a browser first saves an anonymous ID. Reopening the site with that ID doesn't fire the event again. The iPhone build is outside this web count.

### Marketing (grow, analyze)

- [GoatCounter](https://astrapath.goatcounter.com/?period-start=2026-12-05&period-end=2026-12-11&filter=&group=day) recorded **1 visit** to the web app this week. We couldn't trace it to a campaign. The [December 4 update](https://github.com/kenxle/columbia-startup-studio-fall-2026/pull/126/files) recorded our own tracking check before the planned Meta run.
- We found a counting problem for our [demand strategy](demand_strategy.md). The waitlist form and the app both use `sign_up`. Someone who signs up and then opens the app can trigger both. We'll use the marketing site's waitlist submissions for the ad result and report app visits separately.

### Product (build, research)

- The web build gives us a way to test a proposed department invitation on the phone a visitor already has. We didn't run a new in-person walkthrough this week. The earlier agreement to meet is still the last confirmed outreach milestone.

### Fundraising

- The Columbia AI Venture Studio application was in progress in our December 4 update. We don't have a confirmed submission to report.

## Planning: what we're doing next

### Product and tech (build)

- Use one trip through Milstein for Demo Day. Start at the entrance, choose a room and show where the elevator lets the visitor out.  
  **Why:** All three earlier testers could explain the trip once they had the right route. Finding that route was harder.

### Marketing (grow, analyze)

- Check the actual delivery dates and spend in Ads Manager. Compare the campaign's GA4 traffic with waitlist submissions tagged `pola_astrapath_ad_dec2026`.  
  **Why:** The ad points to the waitlist site. Someone can join without opening Milstein.

### Research

- Ask the department contact for a room-change email with names removed. The first instruction people need repeated will tell us where to add a landmark.

## Issues

- We still need delivery and signup evidence before we can score the ad. We also need confirmation of Milbank's deployment and Lerner's coverage before recommending either building to visitors.
