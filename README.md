<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0b1120,50:1e1b4b,100:312e81&height=150&section=header&text=Suraj%20Nayak&fontSize=44&fontColor=ffffff&fontAlignY=42&desc=Agentic%20AI%20%E2%80%A2%20Product%20Design%20%E2%80%A2%20Full-Stack&descSize=16&descAlignY=66&descColor=c7d2fe" width="100%" alt="Suraj Nayak" />

<a href="https://github.com/surajxnayak">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=20&duration=2800&pause=900&color=818CF8&center=true&vCenter=true&width=680&height=40&lines=I+design+and+build+AI+products+end+to+end;Agentic+AI+%E2%80%A2+multi-agent+systems+on+Google+ADK+%2B+MCP;Full-stack+%E2%80%A2+MERN+%E2%80%A2+Next.js+%E2%80%A2+FastAPI;Contributor+to+OpenTelemetry+GenAI+%28CNCF%29;Founder+%40+InseLabs+%E2%80%A2+B.Tech+CSE+%40+KIIT" alt="Typing intro" />
</a>

<p>
  <a href="https://www.inselabs.com"><img src="https://img.shields.io/badge/InseLabs-inselabs.com-4f46e5?style=flat-square&logo=googlechrome&logoColor=white" alt="InseLabs" /></a>
  <a href="https://www.linkedin.com/in/suraj-nayak-47913b315/"><img src="https://img.shields.io/badge/LinkedIn-Suraj%20Nayak-0077b5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:suraj@inselabs.com"><img src="https://img.shields.io/badge/Email-suraj%40inselabs.com-ea4335?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

### Profile

I design and build AI products end to end: the agents, the product around them, and the full stack underneath.
Founder of [**InseLabs**](https://www.inselabs.com), an AI product studio.

- **Agentic AI**: multi-agent routing on Google ADK, tools over MCP, streamed responses, memory across sessions
- **Product design**: from problem to shipped product, covering user flows, interfaces and the decisions in between
- **Full-stack**: MERN, Next.js, FastAPI and Postgres, from schema to deployment with Docker
- **Languages**: Python, TypeScript/JavaScript, Java, C
- **Education**: B.Tech CSE, KIIT University

---

### Open Source

Merged into:

- [OpenTelemetry Python GenAI](https://github.com/open-telemetry/opentelemetry-python-genai) (CNCF), the OpenTelemetry instrumentation for LLM SDKs such as OpenAI and Anthropic
- [OpenVerifiableLLM](https://github.com/AOSSIE-Org/OpenVerifiableLLM) (AOSSIE), a language model whose training anyone can recompute and check bit for bit

| Pull request | What it fixed | Status |
| :--- | :--- | :--- |
| **[#1329](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1329)** · OpenTelemetry, OpenAI | Embeddings calls made through `with_raw_response` recorded no response model, input tokens or dimension count. They are now read from the buffered response body, without calling the SDK's `parse()`. Regression tests cover sync and async, float and base64. Fixes [#1262](https://github.com/open-telemetry/opentelemetry-python-genai/issues/1262). | <img src="https://img.shields.io/badge/Merged-8250df?style=flat-square&logo=github&logoColor=white" alt="Merged" /> |
| **[#437](https://github.com/AOSSIE-Org/OpenVerifiableLLM/pull/437)** · OpenVerifiableLLM | The evaluation's weight distance between two models counted the tied embedding twice, because it is stored as both `transformer.wte.weight` and `lm_head.weight`. For a fork that changes only the embedding, the reported distance was 32% too high. Each parameter now counts once, with a regression test. | <img src="https://img.shields.io/badge/Merged-8250df?style=flat-square&logo=github&logoColor=white" alt="Merged" /> |
| **[#1231](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1231)** · OpenTelemetry, OpenAI | Follow-up to #1220, at a maintainer's request. After re-instrumenting with a new `TracerProvider`, calls through the SDK's cached `with_raw_response` / `with_streaming_response` accessors still sent spans to the old one. Wrappers are now looked up at call time. Regression tests cover chat, completions, embeddings and Responses, sync and async, plain and streamed. | <img src="https://img.shields.io/badge/Merged-8250df?style=flat-square&logo=github&logoColor=white" alt="Merged" /> |
| **[#1220](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1220)** · OpenTelemetry, Anthropic | The SDK caches `with_raw_response` / `with_streaming_response` per client, so those calls kept being traced after `uninstrument()`, and kept going to the old `TracerProvider` after re-instrumenting. Wrappers are now looked up at call time. Regression tests cover sync and async, beta and streamed calls. Fixes [#892](https://github.com/open-telemetry/opentelemetry-python-genai/issues/892). | <img src="https://img.shields.io/badge/Merged-8250df?style=flat-square&logo=github&logoColor=white" alt="Merged" /> |
| **[#1219](https://github.com/open-telemetry/opentelemetry-python-genai/pull/1219)** · OpenTelemetry, OpenAI | Chat sampling parameters (`temperature`, `top_p`, penalties) were recorded as ints when passed as whole numbers. The GenAI semantic conventions type them as doubles, so they are now converted. | <img src="https://img.shields.io/badge/Merged-8250df?style=flat-square&logo=github&logoColor=white" alt="Merged" /> |

<sub>[All my merged pull requests to other projects](https://github.com/search?q=is%3Apr+author%3Asurajxnayak+is%3Amerged+-user%3Asurajxnayak&type=pullrequests)</sub>

---

### Tech

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java" />
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C" />
  <img src="https://img.shields.io/badge/React-20232a?style=flat-square&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js" />
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express" />
  <img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB" />
  <img src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Google_ADK-4285F4?style=flat-square&logo=google&logoColor=white" alt="Google ADK" />
  <img src="https://img.shields.io/badge/MCP-111827?style=flat-square&logo=anthropic&logoColor=white" alt="MCP" />
  <img src="https://img.shields.io/badge/OpenTelemetry-000000?style=flat-square&logo=opentelemetry&logoColor=white" alt="OpenTelemetry" />
</p>

---

### Agentic AI & AI Products

| Project | What it does | Engineering highlights | Stack |
| :--- | :--- | :--- | :--- |
| **Multi-agent travel assistant** | Plans, books and cancels flights, hotels and cabs through conversation | Root agent routes to specialist search, booking and cancellation agents · tools served over MCP · streamed responses over SSE · remembers preferences across trips | Google ADK, FastAPI, MCP |
| **TrueHuman** · InseLabs | Finds deepfakes and unauthorised use of a person's face across the web | InsightFace 512-d embeddings in pgvector · 9 sources crawled concurrently with asyncio · context-weighted risk · drafts and tracks takedown notices · LLM fallback chain (Anthropic → Ollama → templates) | FastAPI, Next.js, pgvector, Docker |
| **Software factory** | Claude Code plugin that turns GitHub issues into reviewed pull requests | Every PR carries a spec, a fail-then-pass test, check results and independent reviews · deterministic scripts own state · 47-step end-to-end test | Claude Code, Python, GitHub |
| **AI agent evaluation platform** | Tests AI agents before release and monitors them in production | Eval runs with 9 scoring methods and tiered weighting · persona-driven multi-turn simulation with cascade-failure detection · red-teaming with 19 attack plugins · OTLP + Langfuse trace ingestion · Postgres-backed job queue | Next.js, Prisma, Promptfoo, Langfuse |
| **Indic healthcare LLM benchmark** | Decides which model handles which clinical request in production | 9 clinical task categories (triage, symptom extraction, refusal, escalation…) across 6 Indian languages · extends [KARMA-OpenMedEvalKit](https://github.com/eka-care/KARMA-OpenMedEvalKit) | Python |

### Full-Stack

| Project | What it does | Engineering highlights | Stack |
| :--- | :--- | :--- | :--- |
| **[Retake](https://github.com/surajxnayak/retake)** <br><img src="https://img.shields.io/badge/Public-238636?style=flat-square" alt="Public" /> | Teleprompter that records you in the browser: read a timed script, redo any part, save one video · [Try it](https://surajxnayak.github.io/retake/) | Captions timed to the voice without speech recognition · takes with the same settings joined without re-encoding · uploads blocked by a Content Security Policy · tested in real Chrome with a pretend camera | JavaScript, HTML, CSS, Mediabunny |
| **[SkyMetrics](https://github.com/surajxnayak/SkyMetrics)** <br><img src="https://img.shields.io/badge/Public-238636?style=flat-square" alt="Public" /> | Real-time airfare price index for Indian domestic flights · Smart India Hackathon 2026 | Robots.txt-gated scraping · IQR outlier cleaning · Laspeyres, Paasche and Fisher indices weighted by DGCA traffic | FastAPI, React, Postgres, Docker |
| **Restaurant POS** | Multi-tenant QR ordering, kitchen display and GST billing | Shared live table cart · SSE fan-out through Postgres `LISTEN/NOTIFY` (no Redis) · tenant isolation tested in every query · UPI QR billing | Hono, Drizzle, React |
| **Bilingual website** | English and Odia site for 6 colleges | Custom Node static-site build that fails on broken links, missing alt text, invalid JSON-LD or a missing translation · full hreflang and schema.org | Node, esbuild, sharp |

<sub>Unless marked Public, these repositories are private (company, client or pre-launch work). Happy to walk through the code.</sub>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:312e81,50:1e1b4b,100:0b1120&height=90&section=footer" width="100%" alt="" />

</div>
