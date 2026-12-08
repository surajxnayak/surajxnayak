## Hi, I'm Suraj 👋

I build AI agents, and the systems that test them before they reach users. Founder of **[InseLabs](https://www.inselabs.com)**, an AI product studio.

B.Tech CSE, 3rd year at KIIT, Bhubaneswar.

### LLM evaluation

**AI agent evaluation platform**: tests AI agents before release and monitors them in production
- Runs evals with Promptfoo and 9 scoring methods (tiered weighting, human-review queue for scores that need a person)
- Simulates multi-turn conversations between persona agents and the target agent, scored turn by turn, with cascade-failure detection
- Red-teams agents with 19 attack plugins (prompt injection, PII leaks, RBAC bypass, jailbreaks) plus domain-specific ones
- Ingests production traces over OpenTelemetry or from Langfuse, broken down by cost, latency and agent
- Next.js, Prisma, Postgres-backed job queue

**Indic healthcare LLM benchmark**: decides which model answers which clinical request in production
- 9 clinical task categories (triage, symptom extraction, medication explanation, refusal, escalation) in 6 Indian languages
- Extends [KARMA-OpenMedEvalKit](https://github.com/eka-care/KARMA-OpenMedEvalKit)

### AI agents

**Multi-agent travel assistant**: plans, books and cancels flights, hotels and cabs through conversation
- Root agent routes to specialist agents (search, booking, cancellation) on Google ADK; tools served over MCP
- FastAPI with streamed responses (SSE); remembers user preferences across trips

**TrueHuman** (InseLabs): finds deepfakes and unauthorised use of a person's face across the web
- InsightFace 512-d embeddings in pgvector; cosine matching against candidates from 9 sources crawled concurrently with asyncio
- Rates risk by context (deepfake, scam ad, explicit), drafts the takedown notice and tracks removal
- FastAPI, Next.js, Docker Compose; LLM falls back from Anthropic to Ollama to templates

**Software factory**: a Claude Code plugin that turns GitHub issues into reviewed pull requests
- Each PR comes with a spec, a test that fails before and passes after, check results and independent reviews
- Agents do the judgement work; deterministic scripts and GitHub hold state. Covered by a 47-step end-to-end test

### Full-stack

- **[SkyMetrics](https://github.com/surajxnayak/SkyMetrics)**: real-time airfare price index for Indian flights (Smart India Hackathon 2026). Robots.txt-gated scraping, IQR outlier cleaning, Laspeyres/Paasche/Fisher indices. FastAPI, React, Docker
- **Restaurant POS**: multi-tenant QR ordering and GST billing. Live kitchen updates over SSE through Postgres `LISTEN/NOTIFY` (no Redis); tenant isolation tested in every query. Hono, Drizzle, React
- **Bilingual website (English/Odia)** for 6 colleges: own Node static-site build that fails on broken links, missing alt text, invalid JSON-LD or a missing translation

<sub>Most of these repositories are private. Happy to walk through the code.</sub>

### Contact

suraj@inselabs.com · [LinkedIn](https://www.linkedin.com/in/suraj-nayak-47913b315/)
