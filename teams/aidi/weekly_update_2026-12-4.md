# Weekly Update: AIDI (Aplovia), December 4, 2026

## Accountability: what we did

- **Build.** We reviewed existing college records with missing GPA ranges or gaps in campus safety reporting and looked for additional authoritative sources. In some source tables, schools omitted a category or left its cell blank when the count was zero. We filled in zero values where the source supported that interpretation. A team cross-check also found that several University of California records used California resident tuition for all students, which understated costs for international applicants. The review put the affected tuition records at the top of the next build cycle.

- **Grow.** Edison published a student survey on the RedNote direct-promotion account, a developer post on our repository, tech stack, and MVP, and an education post comparing two colleges' acceptance rates. Jonah's November 28 international outreach schedule included an article about finding U.S. college tuition information. Three college counselors and two friends at study-abroad advising agencies also helped distribute the survey. We asked them to recommend Aplovia to students researching U.S. colleges. The paid RedNote effort began December 1, one day after the planned start. The campaign notes record a small pilot followed by promotion across eight posts, an expansion from the one post in the original plan.

- **Analyze.** The three posts published this week recorded **1,620 impressions, 187 reads, 21 likes, 5 comments, and 12 saves**. The developer post led with **91 reads and 12 saves**. The survey post received **4 of the 5 comments**, and each post drew fewer than our standing estimate of 200 reads. The December 1–2 pilot spent **RMB 70** and generated **2,841 impressions**, **209 reads**, and **12 website visitors** recorded in GA4. The pilot exceeded RedNote's estimate of 2,800 impressions by 41.

  **Campaign readout after December 4.** The full December 1–7 run cost **RMB 700** and generated **23,012 impressions, 1,588 post reads, 376 tagged GA4 sessions, and 4 completed registrations**. The read rate was **6.90%**. We recorded **23.68 website sessions per 100 reads** and **1.06 registrations per 100 sessions**, at **RMB 175 per registration**. Four registrations fell in the pre-launch **UNCLEAR** range of 4–5. Next, we'll find out whether visitors get useful answers from the school data and when they see a reason to create an account.

- **Research.** The student survey identified annual cost of attendance, scholarships and financial aid, historical admission rates for international students, and safety on and around campus as priorities. Students also asked about local transportation, undergraduate research opportunities, nighttime escort and emergency help, and guaranteed housing. These responses give us specific fields to check and maintain now and a list of possible additions to investigate. Product-use feedback from the counselor and agency referrals was still pending at the end of the week.

## Planning: what we're doing next

- **Build.** Verify and correct the affected UC tuition records against official sources, then check that the detail pages show the applicable costs for international students. Next, add shortcuts to the costs, admissions, safety, and sources sections of the detail page. Prepare bilingual explanations of the terms that caused hesitation in usability testing. The broader visual and layout improvements can follow these changes, with the application checklist and new data categories scheduled for later.

- **Grow.** Publish a RedNote post that shows students how to verify a college's annual cost of attendance. Follow up with the counselors and agency contacts who helped circulate the survey and ask them to share a Find Colleges link with students actively comparing schools. Give the public post and the referrals distinct UTM links so we can see what each brings to the site.

- **Analyze.** Compare tagged GA4 sessions and completed registrations by channel. Review post reads alongside those website results to see which topics attract attention and which lead students to try Aplovia. Use the paid campaign as a baseline for comparing the next round of outreach.

- **Research.** Invite students through our existing contacts to find one college, locate a cost or admissions detail, and check the original source. Observe where they pause, which terms require explanation, and whether they see a reason to save a school or register. Ask counselors which college facts they verify most often and which missing fields would change their advice. Use that feedback to choose the next data checks and which parts of the detail page to improve.

## Issues

- **Accuracy of international-student costs.** The UC tuition mismatch can affect decisions about which schools are affordable. The affected records need a final check against the published nonresident or international rates.
- **Low registration after arrival.** Students can use Find Colleges as guests. They may find the information they need in one visit and have little immediate reason to register. We need to observe actual use to test that explanation.
- **Uneven data reporting.** Some institutions encode a true zero as a blank or omitted field. Each ambiguous value needs to be checked against its source before we can present it as zero.
