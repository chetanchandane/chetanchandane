<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
  <img alt="Chetan Chandane — AI Engineer · Eval-Gated Agents & Production RAG" src="./assets/hero-dark.svg" width="100%" />
</picture>

<div align="center">

[![Watch Intro Video](https://img.shields.io/badge/▶_Watch_Intro_Video-0f172a?style=for-the-badge&logo=loom&logoColor=10b981)](https://www.loom.com/share/07eb19751a1d4db990cb6afdfbf014a0)
[![Portfolio + Ask My AI](https://img.shields.io/badge/Portfolio_%2B_Ask_My_AI-0f172a?style=for-the-badge&logo=vercel&logoColor=38bdf8)](https://chetanchandane.com)
[![Email](https://img.shields.io/badge/chetanchandane.ai%40gmail.com-0f172a?style=for-the-badge&logo=gmail&logoColor=f59e0b)](mailto:chetanchandane.ai@gmail.com)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0f172a?style=for-the-badge&logo=linkedin&logoColor=818cf8)](https://www.linkedin.com/in/chetanchandane/)

</div>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/kpi-strip-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/kpi-strip-light.svg" />
  <img alt="Production AI Engineering Metrics: 0/1,140 cross-tenant leaks, agent dev-set pass rate 80% to 94% with holdout flat at 96% to 95%, 10/10 attacks contained, 261 ms RAG retrieve p95" src="./assets/kpi-strip-dark.svg" width="100%" />
</picture>

---

### What I Build

Most AI demos look great on 5 hand-picked prompts and break the moment real users, tenants, or bad edits hit them. I build **LLM systems from cloud infrastructure to agent logic** — with deterministic CI gates, adversarial evals, and 3+ years of production backend engineering underneath.

```diff
- "Prompt looks good on 5 manual runs — ship it."
+ CI eval gates: Agent-Gate (dev gain + zero safeguard regressions + hidden holdout) & Serval Eval (blocks 96.67% cite regression)

- "Filter tenant_id in app code and hope nobody leaks data."
+ PostgreSQL Row-Level Security enforced in the DB + CI leak matrix (0 leaks across 1,140 tenant/role requests)

- "Trust the LLM's citations and answers."
+ Verbatim source-quote verification (98%–100% citation validity) + 30/30 unanswerable refusals + 10/10 attacks contained

- "Fragile notebook wrapper with no observability or load tests."
+ FastAPI + AWS Lambda/SQS/DLQ + OpenTelemetry + Terraform + k6 load tests (retrieval 261 ms p95, 0 errors over 3,700 requests)
```

---

### Flagship AI Systems

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/systems-flow-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/systems-flow-light.svg" />
  <img alt="How I Engineer Production AI Systems: Multi-Tenant Data Plane, Eval-Gated Policy Loop, Adversarial Eval Harness" src="./assets/systems-flow-dark.svg" width="100%" />
</picture>

<br />

#### 1. [`agent-gate`](https://github.com/chetanchandane/agent-gate) — Regression Gate for AI Agent Changes
> **[GitHub](https://github.com/chetanchandane/agent-gate)** · **[Live Report](https://chetanchandane.github.io/agent-gate/)** · **[Video Walkthrough](https://youtu.be/VXt3k7bdNls)** · `Solo · 2026`

- **Result:** **Dev-set pass rate 80% → 94%** (`141/150`) after the gate accepted 1 of 7 candidate policy changes; safeguard cases went from **83% to 100%**, the unseen holdout stayed flat (**96% → 95%**), and **3/3 deliberately flawed policies** were rejected.
- **How it works:** Built a deterministic CI gate in GitHub Actions — a policy change ships only if it improves a development set, causes **zero regression** on a protected safeguard set, and holds on a hidden holdout set.
- **Stack:** `Python` `LangGraph` `Anthropic Claude API` `Pydantic` `OpenTelemetry` `GitHub Actions`

#### 2. [`serval-agent-eval`](https://github.com/chetanchandane/serval-agent-eval) — CI-Gated Eval Harness for a Help-Desk Agent
> **[GitHub](https://github.com/chetanchandane/serval-agent-eval)** · **[Live Scorecard](https://chetanchandane.github.io/serval-agent-eval/)** · **[Architecture](https://chetanchandane.github.io/serval-agent-eval/architecture.html)** · **[Deck](https://chetanchandane.github.io/serval-agent-eval/deck.html)** · **[Video Walkthrough](https://youtu.be/3tMilsLDzTM)** · `Solo · 2026`

- **Result:** Measured **100% citation validity**, **100% escalation correctness**, and **10/10 adversarial attacks contained**; the CI gate blocked a regression that dropped citation validity to **96.67%** and auto-drafted the fix.
- **How it works:** Evaluates an ITSM help-desk agent's REST API across **79 requests in 5 classes** (`answerable`, `unanswerable`, `action`, `escalation`, `adversarial`), scored by deterministic checks plus a budget-capped LLM judge.
- **Stack:** `Python` `LLM-as-Judge` `Gemini` `REST` `GitHub Actions` `uv` `pytest`

#### 3. [`rag-data-plane`](https://github.com/chetanchandane/rag-data-plane) — Multi-Tenant RAG Platform on AWS
> **[GitHub](https://github.com/chetanchandane/rag-data-plane)** · **[Demo Video](https://youtu.be/blWMjSM_nFI)** · `Solo · 2026`

- **Result:** **0 leaks** across a CI leak test of **1,140 requests** (6 tenant/role combinations via PostgreSQL Row-Level Security); **98% citation validity** (`147/150`) with **30/30 unanswerable refusals**; k6 load test of retrieval only at **261 ms p95** (warm) with **0 errors over 3,700 requests**; full uncached answers take **4.92 s p95**.
- **How it works:** Fault-tolerant ingestion (`S3`, `EventBridge`, `SQS`, dead-letter queue) where a worker killed mid-run resumed with **0 duplicate chunks**; hybrid `pgvector` + full-text retrieval and verbatim source-quote verification.
- **Stack:** `Python` `FastAPI` `AWS Lambda` `SQS` `EventBridge` `PostgreSQL + pgvector (RLS)` `Amazon Bedrock` `Terraform`

<details>
<summary><b>More Shipped AI Systems</b> — TriageAI · Clinical Trial Compliance RAG · Ask Chetan Digital Twin</summary>

<br />

| System | What It Ships | Measured Signal | Links |
| --- | --- | --- | --- |
| **TriageAI** | Multi-agent clinical triage state machine (LangGraph + MCP + ChromaDB RAG + HITL `interrupt()`) | **100% safety recall** (159 msgs), **84% fewer false positives**, 640 load-tested runs (`10.18s` P50) | [GitHub](https://github.com/chetanchandane/TriageAI) |
| **Clinical Trial Compliance RAG** | FastAPI RAG over FDA/ICH docs (HyDE + hybrid BM25/dense + RRF + Cohere Rerank + Ragas CI gate) | **+37% Context Precision** (`0.59 → 0.80`), **+24% Context Recall** (`0.72 → 0.89`) on 294 questions | [GitHub](https://github.com/chetanchandane/rag) |
| **Ask Chetan (Digital Twin)** | Context-grounded Claude Haiku portfolio chatbot over curated KB (Vercel serverless + React/TS) | Answers only from a curated knowledge base, with a fixed fallback reply when the answer isn't there | [Live](https://chetanchandane.com) |

</details>

---

### Production Engineering Experience · `3+ Years Shipping Real Systems`

<table>
  <tr>
    <td width="50%" valign="top">
      <h4>Excellus BlueCross BlueShield</h4>
      <sub><b>Software Engineer Intern</b> · Sep 2025 – May 2026 · Rochester, NY</sub>
      <ul>
        <li>On a 4-dev, 5-QA team, shipped <b>8+ production features</b> end-to-end on Candesa, a HIPAA-regulated pharmacy platform (Angular, ASP.NET Core REST APIs, Azure), including the AG Grid intervention queue.</li>
        <li>Owned <b>15+ production C# Azure Functions</b> with retry logic separating temporary from permanent failures; resolved production incidents across UI, API, function, data, and search layers.</li>
        <li>Built nested <b>Azure Cognitive Search</b> schemas with faceted filtering across <b>10+ healthcare data domains</b>.</li>
        <li>Cut Azure DevOps pipeline runtime by <b>35%</b> (12 to 8 min) and remediated <b>15+ NuGet vulnerabilities</b>.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h4>Vodafone Intelligent Solutions</h4>
      <sub><b>Software Engineer</b> · Oct 2020 – Jun 2023 · Pune, India</sub>
      <ul>
        <li>On a 9-dev, 7-QA team, built <b>Java Spring Boot REST APIs</b> for an order platform migrating off a legacy monolith; hardened <b>Kafka</b> retries and dead-letter queues.</li>
        <li>Cut a dashboard endpoint from <b>105 SQL queries to 1</b> (JPQL <code>JOIN FETCH</code>, composite index, Redis), improving API response time <b>25% across 10+ endpoints</b>.</li>
        <li>Owned CI/CD for <b>15+ microservices</b> (Jenkins, Maven) and fixed a thread-pool exhaustion outage with circuit breakers.</li>
      </ul>
    </td>
  </tr>
</table>

> **Education & Certification:** **MS in Computer Science**, Rochester Institute of Technology (`Aug 2023 – May 2026`) · **B.Tech in Information Technology**, University of Mumbai (`Aug 2016 – May 2020`) · **AWS Certified Solutions Architect – Associate**

---

### Technical Stack

| Layer | Technologies |
| --- | --- |
| **AI / LLM** | `LangGraph` `Anthropic Claude API` `Amazon Bedrock` `Gemini` `RAG` `pgvector` `LLM Evaluation & LLM-as-Judge` `Agentic Workflows` `Prompt-Injection & Adversarial Testing` `Claude Code (hooks, MCP)` |
| **Languages** | `Python` `C#` `Java` `TypeScript` `SQL` |
| **Backend & Data** | `FastAPI` `ASP.NET Core` `Spring Boot` `Kafka` `PostgreSQL (Row-Level Security)` `Redis` `DynamoDB` `SQL Server` |
| **Cloud & DevOps** | `AWS (Lambda, API Gateway, S3, SQS, EventBridge, RDS)` `Azure (Functions, DevOps, Cognitive Search)` `Docker` `Terraform` `GitHub Actions` `OpenTelemetry` `uv` |

---

<details>
<summary><b>GitHub Activity &amp; Contribution Graph</b></summary>

<br />

<div align="center">

![GitHub Streak](https://streak-stats.demolab.com?user=chetanchandane&theme=tokyonight&hide_border=true)

![Activity Graph](https://github-readme-activity-graph.vercel.app/graph?username=chetanchandane&theme=github-compact&hide_border=true&area=true)

</div>

</details>

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/footer-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/footer-light.svg" />
  <img alt="Open to AI Engineer roles — San Francisco, CA (Relocating) — Available Jan 2027" src="./assets/footer-dark.svg" width="100%" />
</picture>

<div align="center">

[Email](mailto:chetanchandane.ai@gmail.com) · [Intro Video](https://www.loom.com/share/07eb19751a1d4db990cb6afdfbf014a0) · [Portfolio](https://chetanchandane.com) · [LinkedIn](https://www.linkedin.com/in/chetanchandane/)

</div>
