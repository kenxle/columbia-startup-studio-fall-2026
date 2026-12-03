# Weekly Update: The Babysitters (Claude Daycare), December 4, 2026
Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank

#### Accountability: what we did
- **Build:** We shipped last week's plan and rebuilt the first-entry path because 4-second ad visits showed the page was off. Almog shipped account source tracking, setup and runner fixes, and the homepage headline; Mitchell shipped sign-in, hub, and phone hand-off; Josh put Claude Daycare on Google's sign-in screen and, on Dec 3, merged PR #98, which scores practice entries by default and counts only real users (its production deploy was still running at 3:11 PM Dec 3), and runner PR #31, a README a careful reviewer can check plus signed builds. Open, not merged: Josh's PR #97 (the setup prompt tells chat-app users to use a terminal) and runner PR #32 (keeps Claude Code subagents and output styles out of a challenge unless approved), and Mitchell's setup guide (PR #96) and next-step card (PR #95); which to merge is a team decision.
- **Grow:** We sent no planned outreach because we were rebuilding the first-entry path and had no open challenge to invite people into. Mansi booked Divv for Dec 4.
- **Analyze:** We have 3 real users total (database, Dec 3), and none has entered a challenge; the public count read 26 at 1:16 PM Dec 3 because it excluded only 3 admins (15 test or system, 6 teammate, 2 never signed in). We read the ad's final result against the HW8 card's bar: FAIL ($100, 177 clicks, 0 traced signups). We could not compare channels because tracking shipped Nov 30 and no outreach ran.
- **Research:** We ran no planned stranger sessions because nobody claimed them; HW7 got 0 on Dec 1 for opinion chats, needing 3 product sessions (at least one stranger, 3 to 5 tasks). In Mitchell's Dec 2 demo, B. pasted the prompt into the Claude chat app, which cannot run it; Josh's clean Claude Code and Codex runs worked that evening. A Dec 3 newcomer walkthrough finished a practice entry in 5 minutes, then found no score and no open challenge.
#### Planning: what we're doing next
- **Build:** We are giving newcomers something after practice because a dead end wastes visits. We will confirm practice scoring works in production once PR #98's deploy finishes. Pending team decisions, we plan to open one real challenge through Demo Day (Mitchell proposed competitions), say plainly to use Claude Code or Codex in a terminal (PR #97 or #96), and merge the next-step card. After the Dec 4 freeze, we ship only fixes.
- **Grow:** Each teammate will message about 25 friends using Claude Code or Codex once a challenge is open, plus Mansi's Dec 4 Divv launch. Direct outreach reaches our hard side after the $100 ad brought 0 traced signups.
- **Analyze:** We will count real users from the database each Friday, by tagged link per channel, because the public count overcounts and tagged links show which channel works.
- **Research:** We plan three hands-on sessions with strangers (3 to 5 tasks, homepage to practice entry) for the HW7 revision, with no owner yet. This completes HW7 and catches onboarding drop-offs before scaling outreach.
#### Issues
- We have 3 real users and none has entered a challenge, with 14 days to Demo Day.
- A newcomer finishing practice got no score as of Dec 3 (PR #98's fix not yet live at 3:11 PM), and no challenge is open.
- The public count overstated our users (26 reported at 1:16 PM Dec 3, 3 real); PR #98's fix was merged but not yet live at 3:11 PM Dec 3.
- The HW7 revision and stranger sessions have no owner yet.
