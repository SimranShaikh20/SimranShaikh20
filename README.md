<h1 align="center">
  <img src="https://raw.githubusercontent.com/Tarikul-Islam-Anik/Animated-Fluent-Emojis/master/Emojis/Hand%20gestures/Waving%20Hand.png" alt="Wave" width="30px"/>
  Hi, I'm <a href="https://linkedin.com/in/simran-shaikh-39207a23b/">Simran Shaikh</a>
  <img align="right" src="https://komarev.com/ghpvc/?username=SimranShaikh20&label=Profile+Views&color=0e75b6&style=flat" alt="Profile views"/>
</h1>

<h3 align="center">🤖 GenAI / LLM Engineer · Agentic Systems · RAG & Evaluation · Knowledge Graphs</h3>

<p align="center">
  <i>I build agentic LLM systems that ship to production, and I measure them before I trust them.</i>
</p>

<p align="center">
  <a href="https://linkedin.com/in/simran-shaikh-39207a23b/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white"/></a>
  <a href="https://simran-shaikh-protfolio.netlify.app/"><img src="https://img.shields.io/badge/Portfolio-FF5722?style=for-the-badge&logo=google-chrome&logoColor=white"/></a>
  <a href="https://www.kaggle.com/simranshaikh"><img src="https://img.shields.io/badge/Kaggle-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white"/></a>
  <a href="https://orcid.org/0009-0002-2854-8468"><img src="https://img.shields.io/badge/ORCID-A6CE39?style=for-the-badge&logo=orcid&logoColor=white"/></a>
  <a href="mailto:shaikhsimran20.2003@gmail.com"><img src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"/></a>
  <a href="https://dev.to/simranshaikh20_50"><img src="https://img.shields.io/badge/Dev.to-0A0A0A?style=for-the-badge&logo=dev.to&logoColor=white"/></a>
</p>

---

<!-- SEO KEYWORDS -->
<!--
Simran Shaikh | GenAI Engineer | LLM Engineer | AI Engineer | Forward Deployed Engineer | Agentic Systems | Multi-Agent | RAG | Hybrid Retrieval | LLM Evaluation | Knowledge Graphs | MCP
LangChain LangGraph MCP | OpenAI Azure OpenAI Anthropic Claude Gemini Groq | PyTorch | Azure | FastAPI | Docker | LangSmith Langfuse | Neo4j | Qdrant | BM25
Open to work: GenAI Engineer · LLM Engineer · AI Engineer · Forward Deployed Engineer
India | Pune | Gujarat | MSU Vadodara | Remote friendly
-->

## 🧠 Who I Am, in 30 Seconds

```text
🎯 Role        →  GenAI / LLM Engineer: Agentic Systems, RAG & Knowledge Graphs
🏭 Now         →  AI/ML Engineer @ Atlas Copco Group, Pune (Jan 2026 – Present)
📍 Location    →  Pune, India (Remote-friendly)
🎓 Education   →  B.E. Computer Science, MSU Vadodara. CGPA 8.24 (2023–2026)
🏆 Wins        →  3× Hackathon Winner (Global Agent Hackathon · Agentic Postgres · Bhashathon IIT Bombay)
⚡ Superpower  →  Production agentic systems with evaluation, guardrails and observability built in
🔬 Research    →  Published 12-class casting defect dataset on Kaggle (ORCID registered)
🌍 Open Source →  Top 5% of 7,000+ contributors globally, GSSoC Extended 2024
```

---

## 📈 Impact at a Glance

| Metric | Result | Where |
|---|---|---|
| Manual onboarding workflow | **−80% time** (15 steps → 1 agent) | Atlas Copco |
| Internal REST APIs orchestrated | **10+** | Atlas Copco |
| Training data / model accuracy | **3× data, +15% accuracy** over 10,000+ samples | Atlas Copco |
| Defect detection accuracy | **80%+**, replaces manual line inspection | Atlas Copco |
| RAG faithfulness | **0.71 → 0.89** on a 50-question golden set | Enterprise Knowledge Assistant |
| RAG cost | **−40%** via semantic caching | Enterprise Knowledge Assistant |
| Prompt-injection defense | **95%+ blocked** | SentinelRAG |
| p95 latency | **−45%** (2.1s → 1.15s) | SentinelRAG |
| Agent cost | **−35%** via model routing | Multi-Tool AI Agent |
| Code review speed | **4× faster** (40s → 10s) | Multi-Agent Code Review |

---

## 🏅 Honors & Recognition

| 🏆 | Award | Details |
|---|---|---|
| 🥇 | **Global Agent Hackathon, 1st Place** | Agentic LLM system competing globally |
| 🥇 | **Agentic Postgres Challenge, 1st Place** | Hosted by TigerDB & DEV Community |
| 🥈 | **Bhashathon, IIT Bombay, 2nd Place** | NLP & language AI competition |
| 🎓 | **1st Rank Certificate, GTU** | Academic excellence |
| 🎓 | **Certifications** | Gen AI Academy (Google Cloud) · Claude 101 & AI Fluency (Anthropic) |
| 🔬 | **Publication** | Casting Defect Detection Dataset (12-Class) · 1.6K+ views, 220+ downloads · ORCID: [0009-0002-2854-8468](https://orcid.org/0009-0002-2854-8468) |

---

## 🔥 Featured Projects

### 📚 Enterprise Knowledge Assistant: RAG Service with Eval Pipeline
> `Python` `FastAPI` `Qdrant` `Docker` `GitHub Actions`

Production RAG service with **hybrid retrieval (BM25 + dense)**, **cross-encoder reranking**, context engineering and **enforced citations**, served as structured JSON. An evaluation harness over a **50-question golden dataset** tracks retrieval recall, answer faithfulness, latency and cost. Prompt iteration lifted **faithfulness from 0.71 to 0.89**, and **semantic caching cut cost 40%**. Ships with Docker Compose, health checks, a latency/token-spend dashboard and CI that runs a smoke eval on every push.

---

### 🧰 Multi-Tool AI Agent: Autonomous Task Executor
> `Python` `FastAPI` `Docker` `Tool Calling` `Streamlit`

Agent that plans and executes multi-step tasks across **5 tools** (web search, SQL, calculator, HTTP API) with retry/backoff, max-step limits and loop detection. **Guardrails** include Pydantic validation, domain allowlisting and read-only SQL. Per-step traces of tokens, latency and cost are viewable in a Streamlit app, and **model routing cut cost 35%**. A 25-task benchmark tracks success rate.

---

### 🧪 LLM Eval & Prompt Regression Platform
> `Python` `FastAPI` `PostgreSQL` `Docker` `GitHub Actions` `Streamlit`

Runs versioned prompt/model changes against a golden dataset and **blocks regressions in CI**, tracking faithfulness, hallucination rate, answer relevancy and latency. Uses **LLM-as-judge with rubric prompts**, human-review override and inter-rater agreement checks so automated scores stay trustworthy. A side-by-side dashboard shows per-question diffs between prompt versions.

---

### 🛡️ SentinelRAG: Production-Hardened RAG API with Prompt-Injection Defense
> `Python` `FastAPI` `LangChain` `Redis` `LangSmith` · 2025

FastAPI RAG microservice with an **instruction-hierarchy guardrail blocking 95%+ prompt-injection attempts** and circuit-breaker fallback; full tracing/eval via LangSmith. Cut **p95 latency 45% (2.1s → 1.15s)** and **tokens/request 35%** via caching/streaming, scaling to **50+ req/sec**.

---

### 🔌 KnowledgeBase MCP Server: Hierarchical Retrieval on the Model Context Protocol
> `Python` `MCP SDK` `BM25Plus` · 2026

MCP server exposing document indexing and search as agent-callable tools, with **BM25Plus-ranked retrieval** and **parent→child category-prefix scoping** over a hierarchical taxonomy; fully offline with no model downloads. Caught and fixed a classic-BM25 zero-IDF edge case on small corpora via a **6-test pytest suite (6/6 passing)**, and shipped a working Claude Desktop integration config.

---

### 🤖 [Multi-Agent Code Review System](https://github.com/SimranShaikh20/Multi-Agent-Code-Review-System): 🥇 Hackathon Winner
> `TypeScript` `React` `PostgreSQL` `TigerDB` `LLM Agents` · 2025

4 autonomous AI agents (Quality · Security · Performance · Documentation) running **in parallel** with human-in-the-loop gates via TigerDB zero-copy forks. **4× faster analysis (40s → 10s)**. **1st place, Agentic Postgres Challenge.**

---

## 🧠 Technical Skills

### 🤖 Generative AI & Agents
![LangChain](https://img.shields.io/badge/LangChain-0F4C81?style=flat-square)
![LangGraph](https://img.shields.io/badge/LangGraph-1a1a2e?style=flat-square)
![MCP](https://img.shields.io/badge/MCP-4A90D9?style=flat-square)
![Multi-Agent](https://img.shields.io/badge/Multi--Agent_Orchestration-8E44AD?style=flat-square)
![Tool Calling](https://img.shields.io/badge/Tool_Calling-2C3E50?style=flat-square)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-9B59B6?style=flat-square)
![Guardrails](https://img.shields.io/badge/Guardrails-C0392B?style=flat-square)

### 🔎 Retrieval & Knowledge
![RAG](https://img.shields.io/badge/RAG-FF6F61?style=flat-square)
![Hybrid Retrieval](https://img.shields.io/badge/Hybrid_Retrieval_(BM25_+_Dense)-E67E22?style=flat-square)
![Embeddings](https://img.shields.io/badge/Embeddings_&_Semantic_Search-1ABC9C?style=flat-square)
![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square)
![ChromaDB](https://img.shields.io/badge/ChromaDB-FFB300?style=flat-square)
![Pinecone](https://img.shields.io/badge/Pinecone-000000?style=flat-square)
![Neo4j](https://img.shields.io/badge/Neo4j-008CC1?style=flat-square&logo=neo4j)
![Retrieval Evaluation](https://img.shields.io/badge/Retrieval_Evaluation-34495E?style=flat-square)

### 🔌 LLM APIs & Languages
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python)
![SQL](https://img.shields.io/badge/SQL-336791?style=flat-square)
![OpenAI](https://img.shields.io/badge/OpenAI-412991?style=flat-square&logo=openai)
![Azure OpenAI](https://img.shields.io/badge/Azure_OpenAI-0078D4?style=flat-square&logo=microsoftazure)
![Claude](https://img.shields.io/badge/Anthropic_Claude-CC785C?style=flat-square)
![Gemini](https://img.shields.io/badge/Gemini-4285F4?style=flat-square&logo=google)
![Groq](https://img.shields.io/badge/Groq-00BFFF?style=flat-square)
![REST + OAuth2](https://img.shields.io/badge/REST_+_OAuth_2.0-27AE60?style=flat-square)

### ⚙️ Backend, MLOps & Observability
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square)
![MLflow](https://img.shields.io/badge/MLflow-0194E2?style=flat-square&logo=mlflow)
![CI/CD](https://img.shields.io/badge/CI/CD_(GitHub_Actions)-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure)
![Google Cloud](https://img.shields.io/badge/Google_Cloud-4285F4?style=flat-square&logo=googlecloud)
![Langfuse](https://img.shields.io/badge/Langfuse-0A0A0A?style=flat-square)
![LangSmith](https://img.shields.io/badge/LangSmith-1C3C3C?style=flat-square)

### 🧪 Machine Learning
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch)
![CNNs](https://img.shields.io/badge/CNNs-3498DB?style=flat-square)
![ResNet](https://img.shields.io/badge/ResNet_Transfer_Learning-FF8C00?style=flat-square)
![Autoencoders](https://img.shields.io/badge/Autoencoders-16A085?style=flat-square)
![XGBoost](https://img.shields.io/badge/XGBoost-2E7D32?style=flat-square)
![Feature Engineering](https://img.shields.io/badge/Feature_Engineering-5D6D7E?style=flat-square)
![Model Evaluation](https://img.shields.io/badge/Model_Evaluation-34495E?style=flat-square)

---

## 💼 Experience

### 🏭 AI / ML Engineer: [Atlas Copco Group](https://www.atlascopco.com/) *(Jan 2026 – Present)* · Pune, On-site

- **HTS/HSN Tariff Classification (agentic):** Architected and shipped a multi-agent **Supervisor Agent** classifier over **BM25 parent→child code-prefix retrieval** and Azure OpenAI, paired with a **Neo4j tariff-hierarchy knowledge graph** for GRI-based disambiguation. Instrumented full tracing and cost/latency monitoring with **Langfuse**, and benchmarked **GPT-5, Claude Opus and Claude Sonnet across 100+ industrial line items**
- **Secure Agentic Integration:** Designed a Python tool-calling agent with **Azure AD OAuth 2.0** service-to-service authentication, orchestrating **10+ REST APIs** to replace a 15-step manual workflow and **cut onboarding time 80%**
- **Industrial Defect Detection:** Owned the pipeline end-to-end (data ingestion, augmentation, PyTorch training with ResNet transfer learning and autoencoders, Azure deployment, post-deployment monitoring), reaching **80%+ accuracy** and replacing manual visual inspection on the line
- **Data Pipelines:** Engineered SQL-backed image pipelines on Azure over **10,000+ samples**, expanding training data **3×** and lifting accuracy **15%**

### 🕷️ Web Scraping & AI Automation Intern: Keshav Encon *(Jun 2024 – Feb 2025)* · Remote

- **Pipelines:** Designed and built **5+ production scraping pipelines** (Scrapy · BeautifulSoup · Pandas · PostgreSQL) processing **100,000+ records** into structured datasets
- **Automation:** Implemented custom retry middleware for fault-tolerant collection, containerized workflows with Docker, and scheduled CI/CD pipelines, cutting manual effort **60%**

### 🌍 Open Source Contributor: GirlScript Summer of Code (GSSoC Extended) *(Oct – Nov 2024)* · Remote

- **Top 5% of 7,000+ contributors globally.** Merged **20+ PRs** across LLM tooling and GenAI repos; reviewed **30+ peer PRs**, cutting review cycle time **25%**

---

## 🎓 Education

| Institution | Degree | CGPA | Years |
|---|---|---|---|
| Maharaja Sayajirao University (MSU) Vadodara, Gujarat | B.E. Computer Science | 8.24 | 2023 – 2026 |
| Shri K.J. Polytechnic Bharuch, Gujarat | Diploma Computer Engineering (University Rank 1) | 9.88 | 2020 – 2023 |

---

## 📊 GitHub Analytics

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=SimranShaikh20&show_icons=true&theme=transparent&hide_border=true&include_all_commits=true&count_private=true&rank_icon=github" width="48%"/>
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=SimranShaikh20&layout=compact&theme=transparent&hide_border=true&langs_count=8" width="38%"/>
</div>
<div align="center">
  <img src="https://streak-stats.demolab.com/?user=SimranShaikh20&theme=transparent&hide_border=true" width="55%"/>
  <img src="https://github-readme-activity-graph.vercel.app/graph?username=SimranShaikh20&theme=github-light&area=true&hide_border=true" width="90%"/>
</div>

---

## 🔬 Publications & Datasets

📦 **[12-Class Casting Defect Detection Dataset](https://www.kaggle.com/simranshaikh)**, Kaggle · CC BY-SA 4.0 · 1.6K+ views · 220+ downloads
> ORCID: [0009-0002-2854-8468](https://orcid.org/0009-0002-2854-8468)

---

## 🤝 Let's Talk

I'm open to **GenAI Engineer · LLM Engineer · AI Engineer · Forward Deployed Engineer** roles in India or remote. If you're building agentic systems, RAG with real evaluation, or knowledge-graph retrieval, I'd like to hear about it.

📧 [shaikhsimran20.2003@gmail.com](mailto:shaikhsimran20.2003@gmail.com) · 💼 [LinkedIn](https://linkedin.com/in/simran-shaikh-39207a23b/) · 🌐 [Portfolio](https://simran-shaikh-protfolio.netlify.app/)

---

<div align="center">
  <picture>
    <source media="(prefers-color-scheme:dark)" srcset="https://raw.githubusercontent.com/platane/platane/output/github-contribution-grid-snake-dark.svg">
    <source media="(prefers-color-scheme:light)" srcset="https://raw.githubusercontent.com/platane/platane/output/github-contribution-grid-snake.svg">
    <img alt="GitHub contribution snake" src="https://raw.githubusercontent.com/platane/platane/output/github-contribution-grid-snake.svg"/>
  </picture>
</div>

<div align="center">
  <sub>
    <!-- SEO: Simran Shaikh · GenAI Engineer · LLM Engineer · AI Engineer · Agentic Systems · RAG · LLM Evaluation · Knowledge Graphs · MCP · LangChain · LangGraph · PyTorch · India · Open to work -->
    Open to <strong>GenAI · LLM Engineering · Forward Deployed Engineer</strong> roles · India & Remote
  </sub>
</div>
