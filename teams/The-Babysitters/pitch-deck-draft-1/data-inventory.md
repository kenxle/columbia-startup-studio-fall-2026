# The Babysitters: Pitch Data Inventory (Updated December 11, 2026)

*Follows Class 12 Slides 115 to 117 (8 required pitch data inventory rows) plus combined live endpoints, event instrumentation, and funnel metrics as of December 11, 2026, 11:52 AM ET.*

## 1. Eight-Row Pitch Data Inventory Sheet

| # | Data | Feeds This Slide | Status (Dec 11) | Owner | Current Evidence / Plan to Close Before Dec 18 |
|---|---|---|---|---|---|
| 1 | **User quotes, verbatim** | Problem, Solution, Traction, Stuck | **Have it** | Josh / Mansi | 4 hands-on sessions (including Butler Library stranger P5 Dec 10, Jonah Dec 3, Collin Dec 3, Zach Dec 4/8) + SIPA stranger P1 packaged in `user-interviews-quotes.md`. |
| 2 | **Usage numbers** | Traction | **Have it (growing to 100)** | All 4 teammates | Live Dec 11 11:52 AM ET: **32 verified unique Suite signups**, **18 active users**, **2 waitlist** (`claudedaycare.com/api/metrics`); **23 signups**, **17 active**, **8 completed reports**, **11 verified Columbia**, **720 page views** (`mychatrecap.com/api/metrics`). Team/test/bot accounts (33) excluded. |
| 3 | **The aha moment, as a video or GIF** | Product | **Have live demo; Need backup GIF/video** | Josh | Live walkthrough ready today (`/v3`, `/columbia`, `/daycare/vote`, `showcase-settlers-2`) with static screenshots as Wi-Fi backup. Record 45-second backup screen video by Dec 16 for Demo Day. |
| 4 | **Funnel: signup, activation, return** | Traction, Business model | **Have signup -> activation; Need 7d return & UTM split** | Josh / Mansi | Current live funnel below (`720` views -> `23` Recap signups `3.2%` -> `17` active `73.9%` -> `8` completed reports `34.8%`; Suite `32` signups -> `18` active `56.3%`). Adding UTM tags on Dec 11 to 17 outreach and logging 7-day return rate by Dec 17. |
| 5 | **Competitor screenshots and comparisons** | Competition | **Have comparisons; Need clean screenshots for final leave-behind** | Mitchell | Live Dec 2026 comparison table built across Status Quo (`$0`), Single-lab recaps, `skills.sh` (MIT), `github.com/anthropics/skills`, `PromptBase` (`$1.99-$9.99`, `$19/mo`), and `stats.fm Plus` (`~$13.99`). Add crisp competitor captures for final Dec 18 leave-behind. |
| 6 | **Bottom-up market sizing math** | Market | **Have draft math; Need source verification for Demo Day** | Almog | Bottom-up beachhead: paid AI coding and pro-chat subscribers (Claude Pro/Max, ChatGPT Plus/Pro, Cursor/Codex); initial Columbia/college CS wedge (~5,000+ Columbia SEAS/CS + adjacent NYC campuses) -> at `$10 to $30` annual Recap passes + `$5/mo` repeat Daycare credits, `100,000` active builders = `$2M to $6M` initial wedge ARR. Cite public seat counts cleanly by Dec 16. |
| 7 | **Founder bios and credibility moments** | Team | **Need 1-line bios on Team block** | Mitchell / Almog / Josh / Mansi | All 4 teammates listed (`Mitchell Rosenthal, Almog Ankori, Josh Hegstad, Mansi Rank`); add concise 1-line technical/domain credibility bullets for the Dec 18 final deck. |
| 8 | **Commitments, LOIs, waitlist counts** | Traction, Ask | **Have waitlist + live checkout; Need paid conversion proof** | Almog / Josh | **2 waitlist entries** on Daycare, **32 verified signups**, **11 verified Columbia accounts**, live Stripe checkout verified on Chat Recap (`$10 / $20 / $30` live on `/upgrade`). Target: log first organic paid conversions or 10+ Daycare credit pre-commitments by Dec 17. |

---

## 2. Live API Endpoints & Verification Log (Dec 11, 2026, 11:52 AM ET)

| Product | Live Endpoint | Verified Response (Dec 11, 11:52 AM ET) | Filtering & Counting Rules |
|---|---|---|---|
| **Unified Suite / Claude Daycare** | `https://claudedaycare.com/api/metrics` | `{"signups":32,"active_users":18,"waitlist":2,"page_views":null}` | Primary class leaderboard endpoint. Deduplicated across Chat Recap + Daycare shared Google accounts. Excludes 33 team, admin, owner, test, bot, and benchmark accounts. `active_users` (18) requires a DB-logged in-app action (bare signups stripped via PR #120/#121); 8 full Recap reports are broken out separately. |
| **Claude Daycare Public Counter** | `https://claudedaycare.com/api/public/user-count` | Live verified external user count synced with `/api/metrics` | Public landing counter backed by same exclusion rules. |
| **Chat Recap** | `https://mychatrecap.com/api/metrics` | `{"app":"mychatrecap","signups":23,"active_users":17,"completed_reports":8,"total_reports":8,"verified_columbia":11,"waitlist":0,"page_views":720,"utm_sources":{},"utm_campaigns":{}}` | Excludes team/test records. Tracks signups, active users, completed report builds, verified `.columbia.edu` / `.barnard.edu` accounts, and total page views. |

---

## 3. Observed Funnels and Channel Readouts

### Paid Acquisition Funnel (Stopped Nov 25, 2026)

| Funnel Stage | Count | Rate | Notes |
|---|---:|---:|---|
| Reddit Impressions (r/ClaudeAI, r/AI_Agents, r/vibecoding) | 7,285 | 100% | Nov 18 to 25; `$100.00` total spend (`$0` spent since) |
| Ad Clicks | 177 | 2.43% CTR | `$0.56` CPC |
| Google Analytics Sessions | 134 | 75.7% of clicks | Average engagement time: **4 seconds** |
| Traceable Signups | **0** | **0.0%** | Visitors bounced at the pre-value CLI install wall; spend halted Nov 25 |

### Organic Chat Recap + Suite Funnel (Live Dec 11, 11:52 AM ET)

| Funnel Stage | Count | Conversion | Source |
|---|---:|---:|---|
| Chat Recap Page Views | 720 | 100% | `mychatrecap.com/api/metrics` (`387` Dec 9 -> `543` Dec 10 -> `720` Dec 11) |
| Chat Recap Verified Signups | 23 | 3.2% of views | `mychatrecap.com/api/metrics` |
| Chat Recap Active Users | 17 | 73.9% of Recap signups | Signed in + engaged with tools/cards/recap |
| Chat Recap Completed Reports | 8 | 34.8% of Recap signups | Full generated reports (out of 8 external report records) |
| Verified Columbia Accounts | 11 | 47.8% of Recap signups | `.columbia.edu` / `.barnard.edu` campus density |
| **Unified Suite Verified Signups** | **32** | Up 6.4x from Dec 4 (`5`) | `claudedaycare.com/api/metrics` (`5` Dec 4 -> `17` Dec 9 -> `30` Dec 11 8:59 AM -> `32` Dec 11 11:52 AM) |
| **Unified Suite Active Users** | **18** | 56.3% of Suite signups | Active across Daycare / Chat Recap |

### Active Organic Channels & Event Instrumentation

- **Events tracked:** Page views, Google OAuth signups, Suite cross-provisioning, `.columbia.edu` verification, Chat Recap upload/build stages (`/api/v2/live-status`), completed reports, one-click delete purges, Daycare signed-out votes (`/daycare/vote`), and Match Studio replays (`/daycare/games`).
- **Attribution note:** Live organic waves (Dec 5 DivvLaunches badge at `divvlaunches.com/product/claude-daycare`, Dec 9 LinkedIn post, Dec 10 Ed Discussion `#14`, direct friend/campus outreach) did not pass UTM parameters (`utm_sources: {}` on live endpoint), so we attribute total lift conservatively across organic outreach and are adding tagged UTMs for Dec 11 to 17.
- **Target interviews for Dec 12 to 17 (3 to 5 additional users before Demo Day):** (1) 2 Columbia CS/Claude Builder Club students testing the decluttered Chat Recap hero + local skill install, (2) 1 to 2 classmates from the Ed Discussion swap thread, (3) 1 repeat builder reviewing Daycare swapped AB/BA custom-URL judging and `$5` credit willingness to pay.
