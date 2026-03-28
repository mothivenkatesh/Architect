<h1 align="center">Architect</h1>

<p align="center">
  <strong>A CTO-level systems architect in your terminal.</strong>
</p>

<p align="center">
  <a href="https://github.com/anthropics/claude-code"><img src="https://img.shields.io/badge/Claude_Code-skill-blueviolet?style=flat-square" alt="Claude Code Skill"/></a>
  <img src="https://img.shields.io/badge/domains-10_covered-f76b1c?style=flat-square" alt="10 Domains"/>
  <img src="https://img.shields.io/badge/principles-30_battle--tested-3178c6?style=flat-square" alt="30 Principles"/>
  <img src="https://img.shields.io/badge/models-40%2B_tracked-e535ab?style=flat-square" alt="40+ Models"/>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-green?style=flat-square" alt="MIT"/></a>
</p>

<div align="center">
  <a href="#-quickstart">Quickstart</a>
  <span>&nbsp;&nbsp;✦&nbsp;&nbsp;</span>
  <a href="#-what-it-does">What it does</a>
  <span>&nbsp;&nbsp;✦&nbsp;&nbsp;</span>
  <a href="#-the-9-domains">Domains</a>
  <span>&nbsp;&nbsp;✦&nbsp;&nbsp;</span>
  <a href="#-see-it-live">Demo</a>
  <span>&nbsp;&nbsp;✦&nbsp;&nbsp;</span>
  <a href="#-faq">FAQ</a>
</div>

<br/>

```
    ┌─────────────────────────────────────────────────────────────────┐
    │                                                                 │
    │   Most architecture advice is theoretical.                      │
    │   "It depends" is not an answer.                                │
    │                                                                 │
    │   This skill gives you opinionated, cost-specific               │
    │   recommendations with migration paths.                         │
    │                                                                 │
    │   Strapi at $18/mo for an MVP? Yes.                             │
    │   Kubernetes for a team of 3? Never.                            │
    │   DeepSeek V3 at $0.14/M for classification? Obviously.        │
    │                                                                 │
    │   Built from lessons that cost real companies real money.        │
    │                                                                 │
    └─────────────────────────────────────────────────────────────────┘
```

---

## Why This Exists

Every AI assistant will tell you to "consider your requirements" and list 5 options without picking one.

**Architect does the opposite.** It picks one. It tells you the monthly cost. It tells you when to migrate away. It tells you what Zerodha, Shopify, Reddit, and Hevo learned the hard way so you don't have to.

**This is not a generic chatbot.** It's a 100KB+ structured knowledge system with:
- March 2026 pricing for 40+ AI models, 15+ cloud services, 8+ vector databases
- 30 battle-tested principles from companies processing billions of events/month
- Stage-specific recommendations (MVP / Early / Growth / Scale)
- Concrete dollar amounts, not vibes

It's the closest thing to having a pragmatic CTO who has built 0-to-1 AND scaled to millions sit with you in your terminal. Except it's free, instant, and won't sugarcoat.

---

## ⚡ Quickstart

```console
# Clone into your Claude Code skills directory
$ git clone https://github.com/mothivenkatesh/Architect.git ~/.claude/skills/architect
```

Done. Say *"what tech stack should I use"* or type `/architect` and it activates.

---

## 🧠 What It Does

```
  ≡ × ════════════════════ ARCHITECT ════════════════════

  ┌───────────┐       ┌───────────┐       ┌───────────┐
  │  ✦ YOUR   │       │  ✦ STAGE  │       │  ✦ COST   │
  │  QUESTION │──────▶│  CLASSIFY │──────▶│  SPECIFIC │
  │           │       │  MVP/Early │       │  PICKS    │
  └───────────┘       │  Growth/   │       └─────┬─────┘
                      │  Scale     │             │
                      └───────────┘       ┌─────▼─────┐
                                          │ ✦ MIGRATE │
                      ┌───────────┐       │   PATH    │
                      │  ✦ TOTAL  │◀──────│ when to   │
                      │    COST   │       │ graduate  │
                      │  $/month  │       └───────────┘
                      └───────────┘
```

1. You ask an architecture question. Any kind.
2. Architect classifies your product stage. Asks what it needs to know.
3. Gives an opinionated recommendation with exact costs.
4. Names the migration trigger. "When you hit 10K DAU, move from X to Y."
5. Tells you what to do this week. 3-5 concrete steps.

---

## 🏗 The 9 Domains

```
  ≡ × ═══════════════════ DOMAINS ═══════════════════════

  D1  ░░  Tech Stack Selection    Stage-appropriate. Strapi → Custom.
  D2  ░░  AI Model Selection      40+ models. Cost/quality matrix.
  D3  ░░  Evals                   4-level eval stack. Ship quality.
  D4  ░░  Temperature & Config    Per-use-case settings. Cache-first.
  D5  ░░  MLOps & Infrastructure  Deploy trees. GPU decisions. Caching.
  D6  ░░  General Architecture    Postgres-first. Monolith-first.
  D7  ░░  Resource Allocation     Budget templates. Team allocation.
  D8  ░░  Open Source Models      Qwen, GLM, Kimi, Phi-4, Gemma, etc.
  D9  ░░  Battle-Tested Principles 30 from Zerodha, Hevo, Shopify, Reddit.
  D10 ░░  Building with Claude Code  Block-by-block execution workflow.

  ─────────────────────────────────────────────────────────────
  Doesn't lecture on all 10. Identifies YOUR question's domain
  and goes deep there. Opinionated. Cost-specific.
```

---

## 🎬 See It Live

```
  ≡ × ═══════════════════ SESSION ═══════════════════════

  you ·····  I want to build a LinkedIn-like social network.
             2 developers, $200/month budget.

  ai  ·····  Stage: MVP. Two devs. $200 budget.

             Use Strapi Cloud Essential ($18/mo) for content +
             Supabase ($25/mo) for auth, realtime, user data.
             Next.js on Vercel (free). Cloudflare R2 for media.

             Total: $43/month. Ship in 2-4 weeks.

             Custom from day 1 would cost $2,000-$5,000 in dev
             time + $50-$200/mo infra. Strapi buys you 3-6
             months of speed at 1/10th the cost.

  you ·····  When do I migrate off Strapi?

  ai  ·····  At 10K users when API limits hit regularly.
             Migrate content service to custom Node.js on
             Railway ($20/mo). Keep Supabase for auth.
             2-3 weeks effort. SQL underneath means clean
             data migration.
```

---

## 📊 AI Model Quick Reference

```
  ≡ × ═══════════════ MODEL SELECTION ═══════════════════

  Classification     Gemini Flash-Lite    $0.10/M   temp=0
  Extraction         Haiku 4.5            $1.00/M   JSON mode
  RAG / Q&A          Sonnet 4.6           $3.00/M   grounded
  Code generation    Sonnet 4.6           $3.00/M   best quality
  Complex reasoning  Opus 4.6             $5.00/M   agents, planning
  Bulk processing    DeepSeek V3          $0.14/M   95% cheaper than GPT

  ─── Open Source ──────────────────────────────────────────
  Best all-round     Qwen3.5-Plus (397B)  $0.26/M   Apache 2.0
  Cheapest capable   Mistral NeMo (12B)   $0.02/M   routing/classify
  Agentic coding     GLM-4.7 / Kimi K2.5  $0.50/M   200+ tool calls
  Math/STEM small    Phi-4-reasoning      $0.065/M  matches 671B R1
  On-device          Phi-4-mini (3.8B)    free      runs on laptops
```

---

## 🔥 The 30 Principles (Sample)

```
  ≡ × ════════════ BATTLE-TESTED PRINCIPLES ═════════════

  #1   Simple scales. Boring compounds.
       Zerodha: 35 engineers, 16M users, Postgres + Go.

  #2   Three Innovation Tokens per company. Spend on
       what differentiates, not on reinventing Memcache.

  #5   Your database is your bottleneck. Accept it early.
       Fix the query before reaching for distributed systems.

  #6   Modular monolith is the correct default.
       Shopify: 30TB/min Black Friday, 2.8M-line Ruby monolith.

  #17  Replacing managed with self-managed inherits
       invisible burden. (Hevo NAT Gateway outage, 6mo later)

  #27  "Not cool" tech is often the right tech.
       Agave: PHP Laravel + EC2. 70+ customers, 4x YoY growth.

  ─────────────────────────────────────────────────────────
  Sources: Zerodha, Hevo, Reddit, Shopify, Agave, Etsy
```

---

## 🗂 Repo Structure

```
  architect/
  │
  ├── SKILL.md                        ← core skill (9 domains, 30 principles)
  │
  ├── references/
  │   ├── pricing-landscape.md        ← AI models, BaaS, cloud, GPU pricing
  │   ├── open-source-models.md       ← 12 model families, costs, capabilities
  │   ├── nadh-zerodha-principles.md  ← 20 principles from Zerodha CTO
  │   ├── hevo-engineering-principles.md ← 23 from Hevo (150Bn events/mo)
  │   ├── reddit-architecture-wisdom.md  ← 15 from Reddit/HN community
  │   └── agave-api-patterns.md       ← 10 API platform patterns
  │
  ├── evals/
  │   └── evals.json                  ← 8 test cases
  │
  ├── LICENSE
  └── README.md
```

---

## ❓ FAQ

<details>
<summary><strong>Who is this for?</strong></summary>

Anyone making technology decisions. Solo founders choosing a stack. CTOs evaluating build-vs-buy. Engineers picking AI models. Teams planning infrastructure. Anyone who wants an opinionated recommendation with a dollar amount, not "it depends."
</details>

<details>
<summary><strong>Is it just a checklist?</strong></summary>

No. It classifies your product stage, asks clarifying questions, and gives a recommendation tailored to your team size, budget, and timeline. Different stages get different answers. An MVP gets Strapi. A growth-stage product gets custom infrastructure. Same question, different context, different answer.
</details>

<details>
<summary><strong>How current is the pricing?</strong></summary>

March 2026. Covers Claude Opus/Sonnet/Haiku 4.5-4.6, GPT-4.1/4o, Gemini 2.5 Pro/Flash, DeepSeek V3/R1, Llama 4, Qwen 3.5, GLM-4.7/5, Kimi K2.5, Phi-4, and 30+ more. Plus Supabase, Firebase, Strapi, AWS, Railway, Render, Fly.io, vector databases, and GPU providers. The skill will web search for latest pricing when exact numbers matter.
</details>

<details>
<summary><strong>What's a Claude Code skill?</strong></summary>

Knowledge files installed into <a href="https://github.com/anthropics/claude-code">Claude Code</a> (Anthropic's CLI). They give Claude specialized capabilities that activate automatically based on what you're asking.
</details>

<details>
<summary><strong>Too opinionated?</strong></summary>

By design. "It depends" wastes your time. Architect picks one option and tells you what would change the decision. If two options are genuinely close, it says so — but still picks one.
</details>

<details>
<summary><strong>Where do the 30 principles come from?</strong></summary>

Real production systems: Zerodha (16M users, 35 engineers, $0 funding), Hevo Data (150Bn+ events/month), Reddit (1B pageviews/month), Shopify (30TB/minute Black Friday), Agave (construction API, PHP Laravel at scale), plus Dan McKinley (Etsy), Sandi Metz, Kailash Nadh, and the r/ExperiencedDevs community.
</details>

---

## 🤝 Contributing

1. Fork  2. Edit `SKILL.md` or `references/`  3. Test with `claude`  4. PR

**The bar:** would a pragmatic CTO who ships give this advice? If yes, it belongs.

---

<p align="center">
  <strong>MIT License</strong>
</p>

<br/>

```
    ┌─────────────────────────────────────────────────────────────────┐
    │                                                                 │
    │   The best architecture is the one that exists and serves       │
    │   users. Ship > Perfect.                                        │
    │                                                                 │
    │   If this saved you from over-engineering or choosing the       │
    │   wrong stack, consider giving it a ⭐                           │
    │                                                                 │
    └─────────────────────────────────────────────────────────────────┘
```
