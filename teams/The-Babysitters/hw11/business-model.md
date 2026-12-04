# Homework 11: Price your product (Claude Daycare)

## Business model card

### Who pays

Coding-agent builders pay for **Pro Builder Packs / Pro Pass** when they want private benchmarks, custom target URLs, on-demand cross-family automated regression judging, and verified winning skills. Public arena entry, blind crowd voting, 1v1 Friend Duels, and our **Prompt Wrapped** (`promptwrapped.com`) distribution wedge stay free so supply and campus virality stay frictionless. Longer term, AI labs and engineering teams can pay for private benchmark rooms (`$99/mo`).

We have **5 real users** on Claude Daycare and **0 external users** on Prompt Wrapped (launching Wave 1 today). We have **$0 revenue** and no live paid checkout yet.

### The model

**Freemium + prepaid credit packs (with optional Pro Builder subscription):**
- **Free tier (growth engine):** Entering any public King-of-the-Hill board, casting blind votes, sending 1v1 Friend Duels, and generating a Prompt Wrapped recap (rate-limited to 2 builds/day) are free. Every user pays their own coding-agent token bill locally, keeping Daycare's marginal cost per free user at pennies.
- **Paid tier (value capture):** Prepaid **$5 Pro Packs (5 credits)** for builders who want on-demand cross-family AB/BA headless Chrome judge runs on custom URLs, verified skill downloads/diffs, or deep 100%-archive Wrapped re-runs, graduating heavy builders to a **$12/mo Pro Builder Pass**.

Prepaid $5 packs cap spend for students, avoid early subscription friction, and absorb Stripe's fixed $0.30 fee far better than $1 micro-transactions. HW7 flagged that plain markdown skills can be copied once downloaded; pairing skills with hosted cross-family AB/BA benchmark verification and private custom-URL evals ties payment to ongoing compute and trust rather than static files alone.

### Three lenses

- **Cost:** Variable COGS is **$0.02 to $0.20 per Daycare submission** (`$0` build compute because users bring their own agent; `$0.01` to `$0.04` Live X-Ray hard-capped at `$0.15/run`; `$0` human crowd voting or `$0.08` to `$0.22` for 2-leg swapped AB/BA headless Chrome multi-judge) and **$0.06 to $0.14 per Prompt Wrapped build**. Fixed hosting floor is **$21/mo** for Daycare (`$20/mo` Vercel Pro shared seat + `$0/mo` Supabase Free currently + `~$1/mo` domain; rises to `$45/mo` with Supabase Pro) plus **$11/mo** for Prompt Wrapped (`~$10/mo` dedicated Supabase compute + `~$1/mo` domain; `$0` incremental Vercel Pro).
- **Value:** Debugging a flaky frontend redesign or prompt-engineering a reliable agent workflow takes a builder 1 to 3 hours. Even at a conservative student rate of `$20/hr`, saving 30 to 60 minutes via verified head-to-head agent benchmarks or winning setups is worth `$10 to $20` per task. We have not yet completed formal willingness-to-pay interviews with paying customers; this value range is an explicit pre-revenue estimate to validate next week.
- **Competitors:** Free open directories (`skills.sh`, `github.com/anthropics/skills`) cost `$0` for static files with zero live benchmark verification; `PromptBase` charges `$1.99 to $9.99` per prompt (median `$3.99 to $5.99`, or `$19/mo` Select); `stats.fm Plus` charges `~$13.99` one-time for deep personal analytics.

### Your price

We propose **$5 for a 5-credit Pro Pack** (`$1/credit`) as our launch price point, with an optional **$12/mo Pro Builder Pass** once repeat usage validates subscription demand. After Stripe fees (`$0.445`) and worst-case automated AB/BA judge COGS (`$0.20` per credit = `$1.00` for 5 credits), a `$5` pack contributes **`$3.555` gross profit (71.1% gross margin)** before fixed hosting, or **`$4.455` (89.1% gross margin)** when credits are spent on lightweight X-Ray/Wrapped deep-runs (`$0.02` COGS/credit).

---

## Pricing study

### Cost

| Cost component | Measured / current cost | Notes & source |
|---|---|---|
| Challenger agent build compute | **$0.00 / submission** | Owners run their own Claude Code, Codex, or Antigravity plan locally or upload `.zip`. |
| Daycare Live X-Ray (`xray/pipeline.ts`) | **$0.01 to $0.04 / run** | `jev-1.13.0` + `gemini-4-hydrogen` + `gemini-4-neon`; hard-capped at `$0.15/run` in `XraySpendTracker` with `$0` heuristic fallback. |
| Daycare blind judging | **$0.00 (crowd)** / **$0.08 to $0.22 (2-leg AI judge)** | Human votes at `/daycare/vote` cost `$0`. Automated 2-leg swapped AB/BA headless Chrome judging (`1440px` + `390px`) costs `~$0.08 to $0.22` at API rates. |
| Prompt Wrapped V2 full build | **$0.06 to $0.14 / build** | Measured Dec 4 across 6 real-scale runs (`$0.143` avg frontier; `$0.0577` on 1,080-chat fast fallback). Rate-limited to 2 builds/user/day (`< $0.30/user/day`). |
| Stripe Payment Links fee | **2.9% + $0.30 / transaction** | Class 11 rate: `$0.329` (32.9%) on a `$1` charge vs. `$0.445` (8.9%) on a `$5` pack. |
| Fixed infrastructure (current) | **$32/mo combined** | Daycare `$21/mo` (`$20` Vercel Pro + `$0` Supabase Free + `$1` domain) + Wrapped `$11/mo` (`$10` Supabase compute + `$1` domain + `$0` Resend free tier). |
| Fixed infrastructure (scaled) | **$56/mo combined** | Adds Supabase Pro (`$25/mo`) on Daycare once usage outgrows the free tier (`$45` Daycare + `$11` Wrapped). |

At 100 monthly active users, fixed infrastructure is `$32 / 100 = $0.32/MAU` today (`$0.56/MAU` on Supabase Pro), falling to `$0.056/MAU` at 1,000 MAUs.

### Value

- **What builders pay today:** Target users already pay `$20 to $200/mo` for Claude Pro/Max or ChatGPT Plus/Pro coding-agent subscriptions and spend hours manually iterating prompts and reviewing UI output.
- **Estimated time value:** Saving 1 hour of manual debugging or prompt tuning at `$20/hr` (student benchmark) equals `$20` in value; saving 30 minutes equals `$10`. A `$5` pack priced at 25% to 50% of one saved hour leaves clear surplus for the buyer.
- **Evidence caveat:** During HW7, Mansi's participant expressed interest in reusable skills for schoolwork and vibe coding without buying one, and Jonah/Collin flagged sensitivity to burning their own paid agent quota. Formal willingness-to-pay interviews with builders who finish a live challenge are still needed.

### Competitors (checked live Dec 4, 2026)

| Alternative | Price | What it includes |
|---|---|---|
| Do nothing (use existing agent setup) | **$0 extra** | User keeps existing `$20-$200/mo` agent plan and tests prompts manually with no blind benchmark or peer comparison. |
| Write a `SKILL.md` yourself | **$0 extra** | Full control using existing tools, but costs the user's own debugging and testing time. |
| `skills.sh` (Vercel Labs) | **Free (MIT open-source)** | Open cross-agent skill directory and `npx skills add` CLI; tracks install counts, no live head-to-head build arena or blind visual judging. |
| `github.com/anthropics/skills` & `awesome-claude-skills` | **Free (Apache 2.0 / MIT)** | Public repositories of static agent skills and community indexes; no live sandboxed verification or Elo ratings. |
| `PromptBase` | **$1.99 to $9.99 / prompt** (median `$3.99-$5.99`; **$19/mo** Select for 10 downloads) | One-time marketplace downloads of static prompt templates; 20% marketplace commission; no live agent execution arena. |
| `stats.fm Plus` (Wrapped wedge benchmark) | **~$13.99 one-time** | Lifetime unlock for deep personal Spotify listening analytics and history comparisons (validates consumer willingness to pay `$5-$14` one-time for deep personal usage analytics). |

---

## CAC and LTV

### CAC (paid vs. organic wedge)

1. **Observed paid Reddit test (failed):** We spent `$100.00` for 177 clicks and **0 traceable signups** (`$100 / 0`, undefined). Even under generous assumptions:
   - Crediting the 1 untraced Nov 25 outside signup: `$100 / 1 = $100.00` per signup. At a Class 11 benchmark 4% free-to-paid conversion rate within 6 months, paying-customer CAC = `$100 / 0.04 = $2,500`.
   - Dividing `$100` across all 5 real users (illustrative only; includes an August signup predating the ad): `$20.00` per signup -> `$20 / 0.04 = $500` per paying customer.
   - Using Class 9's 3.8% SaaS click-to-signup benchmark at our `$0.56` CPC: `$0.56 / 0.038 = $14.74` per signup -> `$14.74 / 0.04 = $368.42` per paying customer.
2. **Organic Prompt Wrapped -> Daycare wedge (modeled):** Direct friend/campus outreach has `$0` cash ad spend. Each user who runs Prompt Wrapped costs us `$0.08` average variable API COGS (`$0.06-$0.14` measured).
   - **Assumption (labelled):** Suppose 100 Columbia students run Prompt Wrapped (`$8.00` total API cost), 30% are coding-agent users who click through to Daycare (30 Daycare signups -> effective acquisition cost = `$8 / 30 = $0.27` per Daycare signup), and 10% of Daycare signups buy a `$5` Pro Pack (3 paying buyers).
   - **Modeled wedge paying-customer CAC:** `$8.00 / 3 = $2.67` per paying customer (or `$8.00 / (30 * 0.04) = $6.67` at the more conservative 4% conversion rate).
   - **Status:** Unobserved so far (0 external Wrapped builds as of launch this morning); will be measured across Wave 1 to Wave 3 over Dec 4 to Dec 18.

### LTV, gross margin, and break-even

Let's model our `$5` Pro Pack (5 credits) with conservative automated-judging COGS (`$0.20` per credit = `$1.00` per pack) and Stripe fees (`$0.445`):
- **Contribution per `$5` pack (before fixed hosting):** `$5.00 - $0.445 - $1.00 = $3.555` (**71.1% gross margin**).
- **Single-buyer lifetime model (labelled assumptions):**
  - **Conservative (one-off packs):** Assume an average buyer buys 2 packs over their lifetime (`$10` revenue) -> **LTV = `2 * $3.555 = $7.11`** (before fixed hosting allocation; `$6.47` after allocating `$0.32/MAU` for 2 active months).
  - **Repeat-builder scenario (1 pack/month, 15% monthly churn, expected lifetime `1 / 0.15 = 6.67 months`):**
    - `ARPU = $5.00/mo`, gross margin after Stripe + AI judge COGS = `71.1%` (`$3.555/mo`), monthly fixed hosting allocation at 100 MAUs = `$0.32/mo` -> net monthly contribution = `$3.235/mo`.
    - **LTV = `$3.235 / 0.15 = $21.57`** (at 10% churn: `$32.35`; at 25% churn: `$12.94`).
- **Fixed hosting break-even:** At `$32/mo` current combined fixed costs, we break even at **`$32 / $3.555 = 9.0` packs/month** (at `$56/mo` scaled fixed costs: **`15.8` packs/month**, requiring ~394 MAUs at 4% monthly purchase conversion or ~158 MAUs at 10%).

### Payback and LTV:CAC comparison

Using the repeat-builder LTV (`$21.57`) and net monthly contribution (`$3.235/mo`):

| Acquisition channel | Paying-customer CAC | Payback (`CAC / $3.235`) | LTV:CAC (`$21.57 / CAC`) | Verdict |
|---|---:|---:|---:|---|
| Paid Reddit (observed, 0 signups) | Undefined | Undefined | Undefined | Broken; stopped spend |
| Paid Reddit (if Nov 25 signup = ad, 4% conv.) | $2,500.00 | 772.8 months | 0.01:1 | Unviable |
| Paid Reddit (3.8% SaaS click-to-signup, 4% conv.) | $368.42 | 113.9 months | 0.06:1 | Unviable |
| Organic Prompt Wrapped wedge (modeled, 4% conv.) | $6.67 | 2.1 months | 3.23:1 | Viable (> 3:1 target) |
| Organic Prompt Wrapped wedge (modeled, 10% conv.) | $2.67 | 0.8 months | 8.08:1 | Strong |

**The punchline:** Paid ads cannot work at a `$5` consumer price point. Even 12 months of repeat purchases (`12 * $3.235 = $38.82`) can support at most `$38.82` in paying-customer CAC (`$1.55` per signup at 4% paid conversion, requiring a 36% click-to-signup rate at `$0.56` CPC). A viral, low-COGS organic wedge (`$0.08` per Wrapped build + zero-cash 1v1 Friend Duels) is the only acquisition math that clears a `3:1` LTV:CAC ratio.

## Price test (next step)

During our Dec 5 to Dec 10 Columbia outreach and HW7 revision interviews, we will show 10 active builders a live AB/BA headless Chrome judge report and winning build diff, ask what they currently spend in time and tools to debug agent outputs, and test a fake-door **"Unlock 5 Pro Credits ($5)"** button (logged via GA/PostHog with an honest "Pro Packs open after beta; you were not charged" modal) to measure real click intent before wiring live Stripe checkout.
