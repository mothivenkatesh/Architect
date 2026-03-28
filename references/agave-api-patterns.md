# Agave API Architecture Patterns

Source: Agave pitch deck + engineering docs. Construction data infrastructure company.
Context: YC startup, $3M raised, 70+ customers, PHP Laravel backend, 10%+ MoM revenue growth.

## Architecture Lessons for the Systems Architect

### 1. The Unification Problem
When building an API that normalizes across dozens of fragmented legacy systems:
- Standardize data objects, data models, auth, account-linking UX, filters, pagination
- Every new feature must be designed system-agnostic from day one
- Research EACH underlying system before designing the generic solution
- "It's part engineering, part archeology" — old systems have undocumented quirks

### 2. Building a Skyscraper on Quicksand
Creating a reliable API layer on top of legacy systems WITHOUT APIs:
- On-prem systems: SQL-based, DLL-based, API-based — some built 20-40 years ago
- Must support real-time communication and webhooks when they don't exist natively
- Use WebSockets to simulate real-time on systems that don't have it
- Enforce SLAs on top of unreliable underlying systems — requires creative caching, retry logic, circuit breakers

### 3. Dogfooding as Architecture Strategy
Build front-end apps (Sync, Analytics) that consume your own API:
- Reveals pain points in API design that customers would hit
- Forces you to build "API niceties" like caching layers, advanced filtering
- "We suffer any pain present in our API" — this drives quality

### 4. PHP Laravel at Scale — The Pragmatic Choice
Why PHP for a modern API startup:
- Founders used PHP to scale Alexa's NLP to 100M users at Amazon
- PHP is boring technology that works — aligns with "choose boring" principle
- Laravel provides rapid development with convention over configuration
- Not a "cool" choice, but a pragmatic one that maximizes shipping velocity
- Stack: PHP Laravel + TypeScript React + Redis + Postgres + AWS CDK/EC2

### 5. The Integration Business Architecture Pattern
Three-sided platform model:
- SaaS Companies (customers) → need integrations to sell
- Construction Companies (end users) → need data flowing between systems
- Systems of Record (partners) → legacy systems that hold the data

Flywheel: More SaaS demand → more integration depth → more awareness among construction cos → more SaaS demand

### 6. API-First → Platform → Data Products Pipeline
Start with an API (code tools for developers) → build no-code tools on top (Sync, Analytics) → expand from developer customers to end-user customers. Each layer creates data and relationships that make the next layer possible.

### 7. The On-Prem Challenge
Connecting with on-prem systems requires:
- Multiple connection methods (SQL, DLL, API) depending on system age
- Secure tunneling into customer networks
- Making legacy systems behave like modern cloud products
- Edge computing / agent-based architecture for on-prem connectivity

### 8. Testing as a Core Differentiator at Scale
With 1000+ endpoints across dozens of systems:
- Scalable testing frameworks that catch edge cases across ALL endpoints
- Each integration is unique — no cookie-cutter testing
- Automated regression testing across the full unification layer
- Integration testing is part of the product, not just QA

### 9. Small Team, High Leverage
~8 engineers building:
- Unified API across dozens of construction systems
- Front-end apps (Sync, Analytics)
- Internal tools (custom API docs, demo tools, deployment automation)
- SysOps and on-call
Split: 70% integrations, 10% internal tools, 10% customer features, 10% ops

### 10. When "Not Cool" Tech is the Right Tech
Agave's stack contradicts Silicon Valley fashion:
- PHP (not Go, not Rust, not TypeScript backend)
- EC2 (not Kubernetes, not serverless)
- Laravel (not microservices)
- Postgres + Redis (not exotic databases)
Result: 10%+ MoM revenue growth, 70+ customers, 4x YoY revenue growth

## Key Takeaway for the Architect
The most impactful architecture decision isn't which language or framework — it's identifying WHERE in the value chain your product sits and building the simplest possible system that ships value there. Agave chose PHP/Laravel/Postgres/EC2 because those tools let them spend 70% of engineering time on the actual hard problem (integrating with legacy construction systems) instead of fighting their own infrastructure.
