# Homework 11: Price Your Product (Claude Daycare & Chat Recap)

## Business model card

### Who pays

We price Chat Recap for students and builders who want a full multi-tool archive report across their web chats and coding agents, or want to compare recaps with friends. We propose separate Daycare credit packs for coding-agent builders because private custom-URL benchmarks and repeat automated judging consume compute on every run. Public Arena entry, signed-out voting, 1v1 Friend Duels, and four strategy games (Settlers, No-Limit Hold'em, Chess, and Avalon with Match Studio replays, Play vs Bot, and MCP entry) stay free so builders can test the product before paying. [Daycare Games](https://claudedaycare.com/daycare/games)

As of **December 11, 2026, 11:52 AM ET**, we have **32 unique verified Suite signups, 18 active users, and 2 waitlist entries** on the unified team endpoint (up from 5 signups on Dec 4 and 17 on Dec 9; all 33 team, admin, owner, test, bot, and benchmark accounts excluded). Live shared Google sign-in provisions a linked Daycare account automatically for every new Chat Recap user, counting each person once with zero duplicates. Separately, Chat Recap records **23 signups**, **17 active users**, **8 completed reports** out of **8 report records**, **11 verified Columbia email accounts**, and **720 page views**. [Suite metrics](https://claudedaycare.com/api/metrics), [Chat Recap metrics](https://mychatrecap.com/api/metrics)

Live Stripe Checkout is active on Chat Recap. In our Dec 9 checkout verification test (when the page listed a **$5 Deep Pass** and **$12 Squad 4-Pack**), we completed a real payment to confirm checkout works end to end. The current live public upgrade page ([mychatrecap.com/upgrade](https://mychatrecap.com/upgrade), verified Dec 11) offers:
- **Starter Free:** up to 250 chats (currently expanded to **Launch Free: up to 1,500 chats** for the first 100 hosted cloud builds)
- **Full Archive Pass:** **$10 one-time** (up to 2,000 chats, 4 report views, printable 18-page PDF, 1 free rebuild)
- **Deep Archive Pass:** **$20 one-time** (up to 6,000 chats across multiple machines, project curation, agent harness preset)
- **Group 4-Pack:** **$30 one-time** (shared group passes)

The earlier payment test proves Stripe checkout functions cleanly; we do not yet have a measured paid conversion rate from organic external customers at the current `$10 / $20 / $30` posted prices.

### The model

**Free entry with paid depth.**

- **Free.** Public Daycare challenges, signed-out voting, Friend Duels, strategy games, and Starter/Launch Chat Recap stay free so visitors reach a real result before paying. Daycare challengers run builds on their own coding-agent plans, keeping our build compute cost at $0.
- **Paid.** Chat Recap sells one-time archive and group passes (`$10 / $20 / $30` live on `/upgrade`, never auto-renewing). For Daycare, we propose a **$5 Pro Pack (5 credits, $1/credit)** for on-demand swapped AB/BA custom-URL judge runs, with a **$12/mo Pro Builder Pass** to test repeat builder demand.

We bundle Daycare credits in $5 packs because Stripe's fixed $0.30 fee takes 8.9% of $5 versus 32.9% of $1. Because static skills can be copied once downloaded, we charge for fresh benchmark evaluations whenever a builder updates a site, prompt, or agent setup.

### Three lenses

- **Cost.** We budget **$0.02 to $0.20 per Daycare submission** in the model (individual 2-leg automated AI judge runs can reach $0.22, shown in sensitivity below). Chat Recap full builds measured $0.06 to $0.14 per build on Dec 4, but the pipeline now runs the best models on every report by choice, so we budget **about $1+ per report**. Fixed hosting floor is **$32/mo combined** ($21/mo Daycare + $11/mo Chat Recap; **$57/mo** once Daycare upgrades to Supabase Pro at +$25/mo).
- **Value.** A verified head-to-head comparison saves a builder an estimated 30 to 60 minutes of manual prompt/UI testing. At a $20/hr student benchmark, that is $10 to $20 of time saved per task. Paid willingness-to-pay interviews are still needed to validate whether builders buy credits at $5 or archive passes at $10 to $20.
- **Competitors:** Free open directories (`skills.sh`, `github.com/anthropics/skills`) cost `$0` for static files with zero live benchmark verification; `PromptBase` charges `$1.99 to $9.99` per prompt (median `$3.99 to $5.99`, or `$19/mo` Select); `stats.fm Plus` charges `~$13.99` one-time for deep personal analytics.

### Your price

On Daycare, we propose **$5 for a 5-credit Pro Pack** ($1/credit), paired with Chat Recap's live **$10 Full Archive / $20 Deep Archive / $30 Group 4-Pack** one-time passes. At the class Stripe rate (`2.9% + $0.30`), a $5 Daycare pack incurs `$0.445` in fees. With automated judging modeled at `$0.20/credit` (`$1.00/pack`), each pack contributes **$3.555 (71.1% gross margin)** before fixed hosting (`$3.455` / `69.1%` at `$0.22/credit`; `$4.455` / `89.1%` for lightweight checks at `$0.02/credit`). On Chat Recap's live `$10 Full Archive Pass`, Stripe fees (`$0.59`) plus about `$1.00` build COGS leave **$8.41 contribution (84.1% gross margin)**.

---

## Pricing study

### Cost

| Cost component | Measured / current cost | Notes and source |
|---|---|---|
| Challenger agent build compute | **$0.00 / submission** | Owners run their own Claude Code, Codex, or Antigravity plan locally or upload `.zip`. |
| Daycare automated check pipeline | **$0.01 to $0.04 / run** | Hard-capped at `$0.15/run` with `$0` heuristic fallback. |
| Daycare blind judging | **$0.00 (crowd)** / **$0.08 to $0.22 (2-leg AI judge)** | Human votes at `/daycare/vote` cost `$0`. Automated 2-leg swapped AB/BA headless browser judging (`1440px` + `390px`) costs `~$0.08 to $0.22` at API rates. |
| Chat Recap full build | **~$1+ / report** | Dec 4 measurement was `$0.06` to `$0.14` across 6 runs; the pipeline now uses the best models on every report by choice, budgeted at about `$1` per user. |
| Stripe Payment Links fee | **2.9% + $0.30 / transaction** | `$0.329` (32.9%) on `$1` vs. `$0.445` (8.9%) on `$5` vs. `$0.59` (5.9%) on `$10`. |
| Fixed infrastructure (current) | **$32/mo combined** | Daycare `$21/mo` (`$20` Vercel Pro + `$0` Supabase Free + `~$1` domain) + Chat Recap `$11/mo` (`$10` Supabase compute + `~$1` domain). |
| Fixed infrastructure (scaled) | **$57/mo combined** | Adding `$25/mo` for Daycare Supabase Pro brings Daycare to `$46/mo`; Chat Recap stays at `$11/mo`. |

At 100 monthly active users, fixed hosting is `$32 / 100 = $0.32/MAU` today (`$0.57/MAU` scaled). At 1,000 MAUs, scaled hosting drops to `$0.057/MAU`.

### Value

- **What builders pay today:** Target users already pay `$20 to $200/mo` for Claude Pro/Max or ChatGPT Plus/Pro coding-agent subscriptions and spend hours debugging recurring agent mistakes.
- **User testing signal (Dec 10 Butler Library stranger, P5):** Seeing the `"Top Fixes"` section in Chat Recap triggered immediate utility interest (`"Ooh this actually seems really useful. I feel like there's so many dumb mistakes my AIs make over and over again that I just haven't bothered to try to fix."`), alongside immediate sensitivity to pricing (`"Is it free?"`) and quota cost (flagged earlier by Jonah and Collin).
- **Evidence caveat:** Formal willingness-to-pay conversion data from external buyers on `/upgrade` (`$10 / $20 / $30`) and Daycare `$5` packs is still unmeasured.

### Competitors (verified Dec 2026)

| Alternative | Price | What it includes |
|---|---|---|
| Do nothing (use existing chat/CLI tabs) | **$0 extra** | User keeps existing `$20 to $200/mo` plan with scattered history and no blind verification. |
| Single-lab built-in summaries | **Included in subscription** | Siloed to one vendor; does not combine ChatGPT + Claude + Gemini + Claude Code + Codex. |
| `skills.sh` (Vercel Labs) | **Free (MIT open-source)** | Open cross-agent skill directory and CLI; install counts only, zero live head-to-head build arena or blind visual judging. |
| `github.com/anthropics/skills` & `awesome-claude-skills` | **Free (Apache 2.0 / MIT)** | Static skill repositories; no live sandboxed verification or Elo ratings. |
| `PromptBase` | **$1.99 to $9.99 / prompt** (`$19/mo` Select) | Static prompt templates; 20% commission; no live agent execution arena. |
| `stats.fm Plus` (Wrapped benchmark) | **~$13.99 one-time** | Lifetime deep Spotify analytics (validates consumer one-time `$10 to $15` willingness to pay for personal usage analytics). |

---

## CAC and LTV

### CAC (paid vs. organic)

1. **Observed paid Reddit test (Nov 18 to 25):** Spent `$100` for `7,285` impressions, `177` clicks (`2.43%` CTR, `$0.56` CPC), `134` GA sessions, `4` seconds average engagement, and **0 traceable signups**. Observed paid CAC is undefined; spend stopped Nov 25.
   - Crediting 1 untraced Nov 25 outside signup at Class 11's 4% free-to-paid conversion benchmark: `$100 / 0.04 = $2,500` paying-customer CAC.
   - Using Class 9's 3.8% SaaS click-to-signup benchmark at `$0.56` CPC: `$0.56 / 0.038 = $14.74` signup CAC -> `$14.74 / 0.04 = $368.42` paying-customer CAC.
2. **Organic Chat Recap to Daycare (modeled):** Direct campus, Ed Discussion, and LinkedIn outreach has `$0` cash ad spend (today's jump from 5 to 32 verified signups cost `$0` in ads). Assuming about `$1` variable API cost per Chat Recap report:
   - If 100 students run Chat Recap (`$100` API cost) and 30 actively use Daycare (`$8.10`): at 10% purchase conversion (3 buyers), modeled paying-customer CAC = **`$36.03`**; at 4% conversion (1.2 buyers), modeled CAC = **`$90.08`**.

### LTV, gross margin, and break-even

For the proposed `$5` Daycare Pro Pack (5 credits) with conservative `$0.20/credit` judging COGS (`$1.00/pack`) and `$0.445` Stripe fee:
- **Contribution per `$5` pack (before fixed hosting):** `$5.00 - $0.445 - $1.00 = $3.555` (**71.1% gross margin**).
- **Conservative one-off buyer (2 packs lifetime):** `2 * $3.555 = $7.11` gross contribution (`$6.47` net after `$0.32/MAU` hosting for 2 months).
- **Repeat-builder scenario (1 pack/month, 15% monthly churn, 6.67-month expected lifetime):**
  - Net monthly contribution after `$0.32/MAU` hosting = `$3.235/mo` -> **LTV = `$3.235 / 0.15 = $21.57`** (`$32.35` at 10% churn; `$12.94` at 25% churn).
- **Fixed hosting break-even:** At `$32/mo` combined hosting, `$32 / $3.555 = 9.001` packs -> **10 whole `$5` Daycare packs/month** (or just **4 whole `$10` Chat Recap Full Archive Passes/month** at `$8.41` contribution each). At `$57/mo` scaled hosting: **17 whole `$5` packs/month** (or **7 `$10` Recap passes/month**).

### Payback and LTV:CAC comparison

| Acquisition channel | Paying-customer CAC | Payback (`CAC / $3.235`) | LTV:CAC (`$21.57 / CAC`) | Verdict |
|---|---:|---:|---:|---|
| Paid Reddit (observed, 0 signups) | Undefined | Undefined | Undefined | Spend stopped |
| Paid Reddit (if Nov 25 signup = ad, 4% conv.) | $2,500.00 | 772.8 months | 0.01:1 | Unviable |
| Paid Reddit (3.8% SaaS click-to-signup, 4% conv.) | $368.42 | 113.9 months | 0.06:1 | Unviable |
| Organic Chat Recap to Daycare (modeled, 4% conv.) | $90.08 | 27.8 months | 0.24:1 | Below 3:1 target |
| Organic Chat Recap to Daycare (modeled, 10% conv.) | $36.03 | 11.1 months | 0.60:1 | Below 3:1 target |

At about `$1` per Recap report, a `$5` Daycare pack alone does not pay back the Recap builds it takes to find a buyer. Recap's own `$10` to `$30` passes (`$8.41` contribution on the `$10` pass) have to carry the economics, and we have not yet measured how many people buy them.

## Price test (next step)

1. Measure real click-through and checkout conversion on live `mychatrecap.com/upgrade` (`$10 Full Archive / $20 Deep Archive / $30 Group 4-Pack`) as we push past 32 toward 100 active users before Demo Day (Dec 18).
2. Show 10 active builders a live swapped AB/BA Daycare evaluation report and record clicks on a `"Buy 5 Pro Credits ($5)"` interest prompt before enabling paid Daycare billing.
