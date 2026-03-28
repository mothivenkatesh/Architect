# Open Source & Chinese AI Models Reference (March 2026)

## Quick Selection Guide

| Use Case | Best Open Model | Why |
|----------|----------------|-----|
| General-purpose (best quality) | Qwen3.5-Plus (397B MoE) | Most downloaded OSS family, Apache 2.0 |
| Code / SWE tasks | GLM-4.7 or Kimi K2.5 | Top SWE-Bench scores, agentic coding |
| Cheap high-volume | Mistral NeMo ($0.02/M) or Yi-Lightning ($0.14/M) | Cost leaders |
| Math / STEM reasoning | Phi-4-reasoning (14B) | Matches DeepSeek-R1 (671B) at 14B params |
| On-device / Edge | Phi-4-mini (3.8B) or Gemma 3 (1B-4B) | Small, fast, capable |
| Enterprise RAG | Cohere Command A | Best reranker + embeddings + generation combo |
| Long context (1M tokens) | MiniMax M1 | Native 1M-token context |
| Multilingual (200+ languages) | Qwen3.5 | 201 languages, Apache 2.0 |
| Medical / Healthcare | Baichuan-M3 | Specialized medical AI |
| Scientific research | Intern-S1-Pro (1T MoE) | Chemistry, physics, life science |
| European data sovereignty | Mistral models | French company, EU-hosted |

---

## Model Details

### Qwen (Alibaba) — Best All-Round Open Source
| Attribute | Details |
|-----------|---------|
| Latest | Qwen3.5 (Feb 2026): 9B, 27B, 35B, 397B MoE |
| License | Apache 2.0 |
| API Pricing | 9B: ~$0.10/M; 27B: $0.195/$1.56/M; Plus: $0.26/$1.56/M; Max: $1.60/$6.40/M |
| Hosting | DashScope, Groq ($0.29/M for 32B), OpenRouter, DeepInfra |
| Best at | Code, math, multilingual (201 langs), long-context (1M supported) |
| Scale | 300M+ downloads, 100K+ derivative models |

### GLM (Zhipu AI / Z.ai)
| Attribute | Details |
|-----------|---------|
| Latest | GLM-5 (745B/44B active, Feb 2026), GLM-4.7 (355B/32B active) |
| License | GLM-4.7: open-weight commercial; GLM-5: MIT |
| API Pricing | GLM-4.7: $0.60/$2.20/M; Flash versions: **FREE**; GLM-4.5-X: $8.90/M out |
| Hosting | Z.ai/BigModel.cn, SiliconFlow, NVIDIA NIM |
| Best at | Agentic coding (84.9% LiveCodeBench-v6), math (95.7% AIME 2025) |
| Notable | GLM-5 trained exclusively on Huawei Ascend chips — zero NVIDIA dependency |

### Kimi K2.5 (Moonshot AI)
| Attribute | Details |
|-----------|---------|
| Latest | K2.5 (Jan 2026): 1T total / 32B active MoE |
| License | Open-weight |
| API Pricing | $0.50-$0.60/$2.50-$2.80/M via Moonshot/Together |
| Context | 256K tokens |
| Best at | Agentic coding (76.8% SWE-Bench), 200-300 sequential tool calls autonomously |
| Cost | 76% lower than Claude Opus 4.5 on HLE; trained for $4.6M total |

### MiniMax M2.7
| Attribute | Details |
|-----------|---------|
| Latest | M2.7 (March 2026): 230B/10B active sparse MoE |
| License | Open-weight |
| Context | M1: 1M tokens natively |
| Best at | Agentic tool use, SWE (56.22% SWE-Pro), multimodal |
| Notable | Highest-ranked open-weight model on Artificial Analysis Intelligence Index v3 |

### Phi-4 (Microsoft)
| Attribute | Details |
|-----------|---------|
| Models | Phi-4 (14B), Phi-4-reasoning (14B), Phi-4-mini-reasoning (3.8B), Phi-4-multimodal |
| License | MIT |
| API Pricing | ~$0.065/$0.14/M via Azure |
| Best at | Math (81.3% AIME 2024 plus), STEM, on-device inference, ASR (6.14% WER) |
| Limitation | 16K context window, primarily English |

### Gemma 3 (Google DeepMind)
| Attribute | Details |
|-----------|---------|
| Sizes | 270M, 1B, 4B, 12B, 27B |
| License | Custom Google license — NOT Apache 2.0 (commercial risk) |
| Context | 128K (4B+), 32K (1B) |
| Best at | Multilingual (35 languages built-in, 140+ pretrained), on-device (270M runs anywhere) |
| 27B performance | Beats Gemini 1.5 Pro and Llama3-405B on benchmarks |
| Warning | Custom license needs legal review for commercial deployment |

### Mistral Ecosystem
| Model | Params | Price (Input/M) | License | Best For |
|-------|--------|----------------|---------|----------|
| NeMo | 12B | $0.02 | Apache 2.0 | Cheapest capable model |
| Small 4 | — | ~$0.20 | Apache 2.0 | Unified reasoning+multimodal+agentic |
| Codestral | — | $0.30 | Proprietary | Code generation |
| Devstral 2 | 24B | — | Open | Coding agents |
| Large 3 | 675B/41B active | $2.00 | Proprietary | Frontier quality |

### Cohere Command A
| Attribute | Details |
|-----------|---------|
| Params | 111B |
| License | Proprietary API; open weights on HF |
| API Pricing | $2.50/$10.00/M; Command R7B: $0.0375/$0.15/M |
| Context | 256K |
| Best at | Enterprise RAG, multilingual (23 langs), 156 tokens/sec |
| Unique | Rerank 3.5 ($2/1K queries) + Embed 4 ($0.12/M) — best RAG pipeline vendor |
| Note | Command R+ is now legacy — Command A is the current flagship |

### Yi (01.AI)
| Attribute | Details |
|-----------|---------|
| Latest | Yi-Lightning (speed-optimized), Yi-Large (dense flagship) |
| License | Lightning: Apache 2.0; Large: Proprietary |
| API Pricing | Lightning: $0.14/M combined; Large: $2.00/M |
| Best at | Low-latency real-time apps (200+ tokens/sec RTX 4090, 500+ H100) |
| Cost | Trained for $3M — 70-80% cheaper than US frontier models |

### InternLM (Shanghai AI Lab)
| Attribute | Details |
|-----------|---------|
| Latest | Intern-S1-Pro (1T MoE, Feb 2026), InternLM3-8B |
| License | Apache 2.0 |
| Best at | Scientific domains (S1-Pro), data-efficient training (8B outperforms models trained on 4x data) |
| Hosting | Self-host via LMDeploy; no widely accessible commercial API |

### Baichuan — Medical Only
| Attribute | Details |
|-----------|---------|
| Latest | Baichuan-M3-235B (early 2026) |
| License | Apache 2.0 |
| Focus | Healthcare/medical AI exclusively (pivoted March 2025) |
| Not for | General-purpose use cases |

### Jamba (AI21) — Poor Value
| Attribute | Details |
|-----------|---------|
| Latest | Jamba Large 1.7 (52B/12B active) |
| License | Open-weight |
| API Pricing | $2.00/$8.00/M — expensive for capabilities |
| Architecture | Hybrid SSM+Transformer — fast on long contexts |
| Verdict | Hard to justify vs Kimi K2.5 ($0.60/$2.50) or Qwen Max ($1.60/$6.40) |

---

## Cost Comparison (Sorted Cheapest First)

| Model | Input $/1M | Output $/1M | License |
|-------|-----------|------------|---------|
| Mistral NeMo 12B | $0.02 | — | Apache 2.0 |
| Cohere Command R7B | $0.0375 | $0.15 | Proprietary |
| Phi-4 14B | $0.065 | $0.14 | MIT |
| Llama 4 Scout (Groq) | ~$0.08 | ~$0.11 | Llama license |
| Qwen3.5-9B | ~$0.10 | ~$0.10 | Apache 2.0 |
| DeepSeek V3 | $0.14 | $0.28 | Open |
| Yi-Lightning | $0.14 combined | — | Apache 2.0 |
| Llama 4 Maverick | $0.15 | $0.27 | Llama license |
| Qwen3.5-27B | $0.195 | $1.56 | Apache 2.0 |
| Qwen3.5-Plus (397B) | $0.26 | $1.56 | Apache 2.0 |
| Mistral Medium 3 | $0.40 | $2.00 | Proprietary |
| Kimi K2.5 (1T/32B) | $0.50-$0.60 | $2.50-$2.80 | Open-weight |
| DeepSeek R1 | $0.55 | $2.19 | Open |
| GLM-4.7 (355B/32B) | $0.60 | $2.20 | Open-weight |
| Qwen Max (235B) | $0.78 | $3.90 | Proprietary |
| Qwen3 Max | $1.60 | $6.40 | Proprietary |
| Mistral Large 3 | $2.00 | ~$6.00 | Proprietary |
| Jamba Large 1.7 | $2.00 | $8.00 | Open-weight |
| Cohere Command A | $2.50 | $10.00 | Proprietary |

---

## Decision: When to Use Open Source vs Commercial

| Scenario | Use Open Source | Use Commercial (Claude/GPT) |
|----------|----------------|----------------------------|
| Cost-sensitive bulk processing | Qwen3.5, DeepSeek V3 | — |
| Latency-critical (<100ms) | Groq + Llama/Qwen | — |
| Data sovereignty / on-prem | Any self-hostable model | — |
| Best coding quality | — | Claude Sonnet/Opus |
| Best reasoning | — | Claude Opus, GPT-4.1 |
| Enterprise RAG (managed) | Cohere Command A | — |
| Regulatory (EU data residency) | Mistral (France) | — |
| Math/STEM (small footprint) | Phi-4-reasoning | — |
| Multilingual (200+ langs) | Qwen3.5 | — |
| Agentic workflows | GLM-4.7, Kimi K2.5, MiniMax M2.7 | Claude Opus (best but expensive) |
| Simple classification/routing | Any cheap model works | — |

## Self-Hosting Decision

Self-host when:
- API costs > $3,000-$5,000/month consistently
- Data cannot leave your infrastructure (regulatory)
- Latency requirements < 50ms p95 (colocate model with app)
- You need to fine-tune frequently

Don't self-host when:
- Usage < 10M tokens/day (almost always cheaper via API)
- No ML engineering capacity on team
- Model needs change frequently (switching providers is easier than redeploying)
