# Kailash Nadh / Zerodha Architecture Principles

Source: nadh.in, zerodha.tech/blog, Software at Scale Podcast #37

## Context
- Zerodha: India's largest stock broker, $1B+ revenue, $500M+ profit
- 35 engineers serve 16 million customers, 15-20% of India's daily trades
- Zero external funding. Ever.
- Mean latency ceiling: 40ms
- PostgreSQL: ~20TB, hundreds of billions of rows, 4 sharded nodes, 40-50K QPS peak

## The 10 Principles

### 1. Boring Technology Compounds
Choose the most boring, well-understood technology. Postgres over exotic NoSQL. Go over microservice orchestration. Boring tech has deep documentation, known failure modes, established ops patterns. Excitement has a tax paid in production incidents.

### 2. The Hot Path is Sacred
Identify the latency-sensitive path and eliminate every disk touch. Hot paths serve from memory (Redis). Everything else (reporting, analytics, back-office) tolerates latency and uses different, slower, cheaper patterns.

### 3. Your Database is Your Bottleneck. Accept It Early.
Before reaching for distributed databases or sharding frameworks, exhaust indexing, query optimization, and table partitioning. Zerodha ran a single Postgres master-replica with billions of rows before sharding. When needed, they used per-month partitioning (domain-aligned) rather than generic sharding extensions.

### 4. Self-Hosting is a Competitive Moat
Every SaaS subscription is a capability you don't own. Self-hosted CRM on Frappe costs "a few thousand dollars/year" vs "many millions" for equivalent SaaS. Self-hosting compounds: lower costs, full control, ability to modify, deep operational expertise.

### 5. The Single Binary is the Right Deployment Primitive
Distribute as compiled, statically linked single binaries. No runtime environments, no dependency managers, no version conflicts. listmonk sends 7M emails using 57MB RAM. This is a philosophy, not convenience.

### 6. Libraries Over Frameworks, Always
Frameworks own your architecture; libraries compose into it. When you hit scaling constraints, frameworks impede optimization. Build with replaceable libraries.

### 7. Technical Debt is Exponential. Pay It Before It Compounds.
Debt creates conditions for more debt. Pause feature development to address it. Every Zerodha core system has been rewritten multiple times. Shipping velocity increased after each rewrite. "Ironically, we've shipped a lot of things fast and well by slowing down."

### 8. Technical Decisions Must Stay With Technical People
No PMs at Zerodha. Small micro-teams of 2-4 devs own products end-to-end. No deadlines committed publicly, no business-driven feature pressure. CTO autonomy over stack is a prerequisite for long-term system health.

### 9. Concurrency is a Language-Level Decision
Go was chosen after evaluating Python, C++, Java, NodeJS, Erlang for WebSocket/real-time. Go won: goroutines + channels for I/O concurrency, single binary deployment, operational simplicity. Choose languages for concurrency and deployment characteristics, not ecosystem size.

### 10. Scale Team Density, Not Team Size
35 engineers / 16M customers is correct when tech debt is near-zero, autonomy is high, stack is boring. Hire hackers who tinker; ignore credentials.

## Tech Stack
- **Languages**: Go (real-time, latency-critical), Python/Django/Flask (back-office, batch)
- **Database**: PostgreSQL (primary), Redis (in-memory/caching)
- **No Kubernetes**. No Docker unless justified. No microservices hells.
- **All self-hosted**: CRM (Frappe), HR, support, chat, forums, monitoring, logging, mail servers, proxies
- **Open source tools built**: listmonk, koanf, dns.toys, dictpress, dungbeetle

## Additional Principles (from specific blog posts)

### 11. Scale Vertically Before Horizontally
Vertical scaling (more CPU/RAM) is dramatically simpler than horizontal. Avoids networking complexity. Most well-built software handles far more load on a single box than people assume.

### 12. Network as Little as Possible
Connections are expensive — pool aggressively. Latency is THE metric, not throughput. "Keep networking and IO minimal."

### 13. Human Impediment is Real
"A manager who pushes a distributed NoSQL cluster where SQLite would suffice, or microservices where a couple processes behind Nginx would do, is a bottleneck for which there is no technical solution."

### 14. Code Generation is Cheap; Code Ownership is Expensive
LLMs have ended software development as practiced for decades. Code quality signals (clean docs, organized READMEs) are dead as indicators. The new advantage: ability to imagine, articulate, architect, and engineer. Knowledge of specific syntax/frameworks is no longer a bottleneck.

### 15. MCP Changes System Integration Fundamentally
MCP shifts integration from hand-built point-to-point connections to AI-mediated, dynamic plumbing. Services can become "headless" — users interact through AI mediation rather than rigid UIs. Past attempts (Alexa Skills) failed because every integration required manual construction.

### 16. User Disengagement as Design Philosophy
"Engagement" as a design principle is anti-user. Optimize for utility and meaning, not screen time. Friction can be a feature (signup fees filter low-intent users). Zerodha has spent $0 on advertising — ever. Organic peer referral only.

### 17. Common-Sense Decisions Become Safety Nets
Zerodha's 2017 SSO + 2FA + self-hosted VPN decisions were made for operational convenience. They produced automatic SEBI regulatory compliance in 2018, and enabled overnight remote work for 1,000+ employees in March 2020. Good architecture accidentally solves future problems.

### 18. RDBMS Works, Almost Always
Reaching for NoSQL before exhausting relational capacity is premature optimization. "The bottleneck is almost always the database" — fix the query, add the index, tune the schema first.

### 19. Dumb Caching is Best Caching
HTTP ETags (304 responses) are an underused caching primitive. Don't over-engineer caching layers before using what HTTP already provides.

### 20. IT Spend is Not a Proxy for Software Quality
"If IT spend was the right metric, banking applications and government portals would have been shining examples of good software, but they are not, globally."

## Key Data Points
| Metric | Value |
|--------|-------|
| Engineers | ~35 |
| Customers | 16M |
| Daily trades (peak) | 14M |
| Annual trades | 1B+ |
| Mean latency | 40ms |
| Postgres size | ~20TB, 4 sharded nodes |
| Postgres QPS (peak) | 40-50K |
| Market ticks/sec | ~16M |
| listmonk RAM (7M emails) | 57MB |
| External funding | $0 |
