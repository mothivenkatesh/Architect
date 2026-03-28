# Architecture Wisdom from Reddit, HN, and Engineering Community

Top battle-tested principles from r/ExperiencedDevs, High Scalability, Hacker News, and engineering blogs.

## The Top 15 Principles

### 1. Three Innovation Tokens (Dan McKinley, ex-Etsy)
Every company gets about three innovation tokens. Spend them on what differentiates your business, not on reinventing Memcache. Boring technology (Postgres, Cron, Python) has known failure modes. Shiny tech has unknown unknowns that find you at 3am.

### 2. Don't Build Scalable Architecture From Day One (Jeremy Edberg, Reddit)
You don't know your feature set when you start, so you won't know your scaling problems. Let actual traffic patterns reveal real bottlenecks. Reddit ran 1B pageviews/month starting as a monolith.

### 3. Best Practices vs Senior Engineering (r/ExperiencedDevs, 7,100+ upvotes)
"Being a good engineer means knowing best practices. Being a senior engineer means knowing when to break them." Context and judgment > rule-following. Also: "Technology stacks don't really matter. There are about 15 fundamental patterns in software engineering."

### 4. Duplication > Wrong Abstraction (Sandi Metz)
"Duplication is far cheaper than the wrong abstraction." Don't let sunk cost of an abstraction trap you. Inline it back, let duplication surface, re-extract only when the real pattern emerges.

### 5. Modular Monolith is the Underrated Middle Ground
Shopify: 2.8M lines of Ruby, handles 30TB/minute on Black Friday. Built Packwerk to enforce module boundaries without decomposing. "All the things we liked about our monolith were a result of code living in one place. All the issues were a result of lack of boundaries." Fix: boundaries, not decomposition.

### 6. The Kubernetes Threshold
< 10 engineers = probably no. No dedicated DevOps = definitely no. No one has run K8s in prod = hell no. One team moved K8s → Render: saved $3,800/year, shipped 4x more features. Another reached 200K users on Docker Compose.

Scale framework:
- 0-10K users: Render/Railway/Fly.io ($7-50/mo)
- 10K-100K: VPS + Docker Compose ($40-200/mo)
- 100K-500K: Multi-server Docker or managed K8s
- 500K+: EKS/GKE with dedicated DevOps

### 7. Just Use Postgres for Everything (amazingcto.com)
Up to millions of users, Postgres can replace Kafka, RabbitMQ, MongoDB, and Redis for most use cases. Each additional database adds operational "dotted lines" that compound coordination cost. Start with one tool you understand deeply.

### 8. Conway's Law is Inescapable
Your architecture WILL mirror your org chart. Amazon's two-pizza teams produced SOA because each team communicated via APIs. The "Reverse Conway Maneuver": design teams to match desired architecture, not vice versa.

### 9. The Hero Engineer is a Bus Factor of One
"A single point of failure dressed up as a single point of genius." Real mark of senior: not what only they can do, but what they enable others to do. "If your top engineer left tomorrow, what would break?" If "everything" — you built a shrine, not a system.

### 10. Real Cost of Self-Hosting = Engineer Time
Senior engineer spending 6 hrs/week on DB ops at $150/hr = $3,600/month before server costs. Managed services frequently cost less than self-hosted when you account for labor honestly. Calculus flips at large scale — but most teams make this comparison wrong.

### 11. Technical Debt is a Trade-off, Not Accounting
Engineers spend ~33% of time on tech debt (~$85B/year industry-wide, Stripe research). Ward Cunningham meant it as a metaphor for explaining incomplete code to non-technical people. Better frame: every decision is a trade-off with a known cost and expiry date.

### 12. 2am On-Call = System Design Failure
"If I'm awakened at 2am more than once per quarter, something is seriously wrong and I will either fix it or quit." Chronic on-call pain signals missing observability, safeguards, or runbooks.

### 13. SSDs: Think Cheap RAM, Not Expensive Disk (Jeremy Edberg)
Reddit: spinning disk → SSD migration reduced 12 servers to 1. SSDs cost 4x more but delivered 16x performance. That math holds at almost any scale.

### 14. Cloud != Datacenter Performance
Reddit's EC2 mistake: Redis/Memcache was sub-ms in datacenter → ~1ms on EC2 (10x increase). 1,000 calls per page load became unusable. Fix: batch calls. Re-benchmark everything when migrating to cloud.

### 15. Microservices: 85% Adoption, 35% More Debugging Time
Microservices promise independent deployments. What they deliver: network latency, eventual consistency, debugging "like performing surgery while blindfolded." The distributed monolith — all complexity, none of the benefits — is the common failure mode.

## Key Data Points
| Metric | Value |
|--------|-------|
| Shopify monolith | 2.8M lines Ruby, 30TB/min Black Friday |
| Microservices debugging overhead | +35% vs monolith |
| Engineer time on tech debt | ~33% (Stripe) |
| Tech debt industry cost | ~$85B/year |
| Reddit SSD migration | 12 servers → 1 |
| EC2 vs datacenter Memcache latency | 10x increase |
| Postgres popularity | 49%+ developers (Stack Overflow 2023) |
| Innovation tokens per company | ~3 (Dan McKinley) |
