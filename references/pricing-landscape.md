# Pricing Landscape Reference (March 2026)

Last updated: March 2026. Verify current pricing before quoting to users.

## AI Model Pricing (Per Million Tokens)

### Anthropic Claude
| Model | Input | Output | Notes |
|-------|-------|--------|-------|
| Claude Opus 4.6 | $5.00 | $25.00 | Best reasoning. Batch: 50% off |
| Claude Sonnet 4.6 | $3.00 | $15.00 | Best balance quality/cost |
| Claude Haiku 4.5 | $1.00 | $5.00 | Best value, fast |
| Prompt cache reads | 0.1x base | — | 90% discount on cached input |

### OpenAI
| Model | Input | Output | Context |
|-------|-------|--------|---------|
| GPT-4.1 | $2.00 | $8.00 | 1.05M tokens |
| GPT-4o | $2.50 | $10.00 | 128K tokens |

### Google Gemini
| Model | Input (<=200K) | Output (<=200K) |
|-------|---------------|-----------------|
| Gemini 2.5 Pro | $1.25 | $10.00 |
| Gemini 2.5 Flash | $0.30 | $2.50 |
| Gemini 2.5 Flash-Lite | $0.10 | $0.40 |

### DeepSeek
| Model | Input | Output |
|-------|-------|--------|
| DeepSeek V3 | $0.14 | $0.28 |
| DeepSeek R1 | $0.55 | $2.19 |

### Open Source (Hosted)
| Model | Provider | Input | Output |
|-------|----------|-------|--------|
| Llama 4 Scout | Groq | ~$0.08 | ~$0.11 |
| Llama 4 Maverick | Together AI | $0.15 | $0.27 |
| Mistral Large 3 | Mistral | $2.00 | ~$6.00 |
| Mistral Medium 3 | Mistral | $0.40 | $2.00 |

### Cost Tiers Summary
| Tier | Input/M | Examples | Best For |
|------|---------|---------|----------|
| Ultra-cheap (<$0.20) | $0.05-$0.15 | DeepSeek V3, Llama Scout/Groq, Flash-Lite | Classification, routing, simple extraction |
| Cheap ($0.20-$1.50) | $0.30-$1.25 | Gemini Flash, Haiku 4.5, Gemini Pro | RAG, summarization, chat |
| Mid ($1.50-$3.00) | $2.00-$3.00 | GPT-4.1, Sonnet 4.6, Mistral Large | Complex reasoning, code gen |
| Premium ($3.00+) | $5.00+ | Opus 4.6 | Agentic, multi-step reasoning |

---

## Backend-as-a-Service / Headless CMS

| Service | Free | Starter/Pro | Notes |
|---------|------|-------------|-------|
| Supabase | $0 (500MB DB, 50K MAU) | $25/mo (8GB DB, 100K MAU) | Postgres, Auth, Realtime, Storage |
| Firebase | Pay-as-you-go after free tier | ~$10-$300/mo depending on ops | Per-operation billing, can spike |
| Strapi Cloud | $0 (2,500 API req/mo) | $18/mo Essential, $90/mo Pro | Headless CMS, content-focused |
| Payload CMS | Free (self-hosted) | $35/mo Cloud | TypeScript-native, code-first |
| PocketBase | Free (self-hosted, single binary) | ~$7-14/mo managed | SQLite, ultra-lightweight |
| Directus | Free (self-hosted) | ~$49-$499/mo cloud | SQL wrapper, any database |

---

## Cloud Infrastructure

| Provider | Entry Price | Mid-Tier | Best For |
|----------|-----------|----------|----------|
| AWS Lightsail | $3.50/mo (512MB) | $12/mo (2GB) | Predictable pricing, simple apps |
| Railway | $5/mo (w/ credit) | $20/mo Pro | Deploy anything, scale-to-zero |
| Render | Free (sleeps) | $7-$25/mo | Simple deploys, managed Postgres |
| Fly.io | ~$2/mo minimal | $10-20/mo typical | Edge deployment, low latency |
| Vercel | Free (hobby) | $20/user/mo | Next.js, frontend-first |
| Netlify | Free (100GB BW) | $19/user/mo | Static/JAMstack |

---

## Vector Databases

| Service | Free Tier | Paid | Sweet Spot |
|---------|-----------|------|------------|
| pgvector | Free (Postgres extension) | Included in DB cost | <10M vectors, already using Postgres |
| Qdrant Cloud | 1GB RAM free forever | Usage-based | Best free tier, fast |
| Pinecone | Limited free | $0.33/GB/mo serverless | Managed, enterprise |
| Chroma | Free self-hosted | Cloud: free up to 1M embeddings | Prototyping, embedded |
| Weaviate | 14-day trial | ~$25/mo+ | Multi-modal search |

---

## LLM Observability / MLOps

| Tool | Free Tier | Paid | Self-Host |
|------|-----------|------|-----------|
| Langfuse | 50K observations/mo | $59/mo | Yes (open source) |
| Helicone | 10K requests/mo | $79/mo | Yes (open source) |
| LangSmith | 5K traces/mo | $39/user/mo | Enterprise only |
| Braintrust | 1M events/mo | Usage-based | No |
| W&B | Free (personal) | $60/mo | Yes |

---

## GPU / Inference Platforms

| Provider | Entry GPU | Price | Notes |
|----------|-----------|-------|-------|
| Modal | T4 | ~$0.59/hr, $30/mo free credits | Per-second billing, serverless |
| Groq | LPU | $0.05-$1.50/M tokens | Fastest inference, custom silicon |
| Together AI | H100 | $3.49/hr dedicated | 200+ open models |
| Fireworks AI | H100/H200 | Per-second, on-demand | Fine-tuning from $0.50/M tokens |
| Replicate | Various | $0.35/hr+ | Best for multimodal prototyping |

---

## Self-Hosting Break-Even Points

| Scenario | API Cost/mo | Self-Host Cost/mo | Break-Even |
|----------|------------|-------------------|------------|
| Llama 4 70B (2xA100) | Varies by usage | ~$5,000-$7,000/mo | ~10M tokens/day |
| Small model (<13B) | <$100/mo at most volumes | $500-$1,000/mo infra | Almost never worth it at <100M tokens/day |
| Embedding model | ~$50-$200/mo typical | $300-$500/mo GPU | ~50M embeddings/day |

Rule of thumb: Self-host only when API costs exceed $3,000-$5,000/month AND you have ML engineering capacity.
