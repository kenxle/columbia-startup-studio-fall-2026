# Restroom Ready ranked backlog

**Team:** Five Girls · **Updated:** December 2, 2026\
**Framework:** Impact / Effort matrix.

High impact means the item affects a core lookup, a contribution or our ability to measure acquisition. Medium impact improves readability or reduces secondary friction. Low effort is a scoped link, interface or regression check. Medium effort crosses authentication, data or moderation boundaries. These are planning estimates.

We use the three HW7 usability sessions, the Reddit readout and the current product implementation as inputs. Several usability fixes already exist in source, so the work below includes checking the released experience and correcting any remaining gaps. Source changes and local QA do not establish that every user has received a fix.

## Ranked work

| Rank | Work item | Impact / Effort | Why it matters and acceptance check |
| --- | --- | --- | --- |
| **⭐ 1** | **Verify and repair acquisition tracking for social posts** | **High / Medium** | The Reddit campaign's eight GA signup users appeared under Direct / None. Before comparing Instagram, Nextdoor and Threads, give every placement its own tagged link and verify receipt in GA. A controlled test must reach the actual landing page, retain the intended source and record the applicable signup and restroom-card-open events. Save dated evidence and separate test activity from the growth readout. |
| 2 | Validate filter recovery and unknown-data labels in the current release | High / Low | P01 struggled to recover from Clean + Public returning no matches. P01 and P02 interpreted missing information differently. Verify that users can remove one active filter without losing their search, and distinguish unreported information from a negative report. These controls already exist in source. Fix only a reproduced release gap. |
| 3 | Check guest lookup, account prompts and return to the selected restroom | High / Medium | Guest web browsing already provides value before signup. Verify that a visitor can search and open cards, then choose Save, sign in and return to the intended restroom. Check the installed iPhone release separately from the unshipped guest-browsing candidate. Preserve existing agreement and account requirements for protected actions. |
| 4 | Make contribution outcomes understandable from submission to review | High / Medium | P03 stalled at submission and could not find the result where expected. The admin platform and submission/status interfaces already exist. Verify that a new restroom request, a problem report and a public note each show their actual outcome and a useful next action. Keep pending review distinct from immediate publication, and verify that approved information reaches the intended field. |
| 5 | Verify the hours and entry-information correction loop | High / Medium | P02's approved listing lacked hours. Optional hours, moderation and correction paths already exist. Check a real correction through submission, review and card display, preserving its source and date. Keep restroom hours distinct from venue hours and leave unsupported facts unknown. |
| 6 | Improve condition-report and source-date readability where testing finds confusion | Medium / Low | P03 found expanded condition information difficult to scan. Check the existing row-based presentation on phone screens and with larger text. Keep each issue and its relevant date readable. **AI candidate:** suggest concise wording for a moderator to review against the original text. |

Tracking is ranked first because it is a prerequisite for interpreting every planned acquisition channel. The filter and unknown-label checks are quick wins that can run alongside it. The remaining integration work follows the lookup and contribution workflow.

## What we are not building next

- **A social feed, leaderboards or gamification.** The immediate priorities are a useful lookup, understandable contributions and measurable acquisition.
- **Another broad data collection pass as a substitute for fixing specific gaps.** The initial dataset already covers NYC. Use incoming reports and moderation to identify the records that need attention.
- **Automatic venue-hours import.** Venue opening times do not necessarily describe restroom access. Retain the existing manual reporting and review path.
- **Automatic approval or AI replacement of source facts.** Keep moderator decisions and original evidence. Additional AI features wait behind the higher-ranked work.

## Inputs

- [December 2 admin approval log](execution-evidence/admin-approval-log-2026-12-02.md): five reviewed requests with matching approval receipts and public listings. Further contribution work should focus on remaining user-facing gaps.
- [HW7 usability synthesis](https://github.com/kenxle/columbia-startup-studio-fall-2026/blob/main/teams/fivegirls/hw7-usability-testing/usability_synthesis.md).
- [HW8 experiment and result](../hw8-ad-experiment/experiment_card.md#9-result).
- [Current demand strategy](../demand_strategy.md).
- [Team execution report received December 2](execution-evidence/team-report-2026-12-02.md): the reported Instagram and Nextdoor results and Zheli's November 30 lookup and visit.
- Existing implementation records in the [development project](https://github.com/imnotmomo/nyc-restroom): the three-session usability follow-up, moderator dashboard, hours corrections and guest browsing.
