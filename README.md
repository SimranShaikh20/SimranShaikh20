diff --git a/components/AIChat.tsx b/components/AIChat.tsx
index b0eedc6..58b5c97 100644
--- a/components/AIChat.tsx
+++ b/components/AIChat.tsx
@@ -8,13 +8,17 @@ const QA_PAIRS: { keywords: string[]; answer: string }[] = [
     keywords: ['hackathon', 'won', 'win', 'winner', 'champion'],
     answer: `🏆 **Simran is a 3× Hackathon Champion!**\n\n- **Global Agent Hackathon** – 🥇 Winner\n- **Agentic Postgres Challenge** – 🥇 Winner\n- **Bhashathon @ IIT Bombay** – 🥈 2nd Place\n\nHer wins are focused on AI agent systems and multi-agent orchestration — she doesn't just participate, she dominates! 🚀`,
   },
+  {
+    keywords: ['rag', 'retrieval', 'knowledge assistant', 'hybrid', 'evaluation', 'eval', 'regression'],
+    answer: `🔎 **Simran's RAG & Evaluation Work:**\n\n**Enterprise Knowledge Assistant** — Python, FastAPI, Qdrant, Docker\n- Hybrid retrieval (BM25 + dense) with cross-encoder reranking and enforced citations\n- 50-question golden dataset tracking recall, faithfulness, latency, cost\n- Faithfulness improved **0.71 → 0.89**, cost cut **40%** via semantic caching\n\n**LLM Eval & Prompt Regression Platform**\n- Blocks prompt/model regressions in CI using LLM-as-judge scoring with human-review override\n\nShe treats evaluation as a first-class part of every GenAI system! 📊`,
+  },
   {
     keywords: ['skill', 'tech', 'technology', 'stack', 'know', 'language', 'tools', 'expertise'],
-    answer: `⚙️ **Simran's Technical Arsenal:**\n\n- **Languages:** Python, JavaScript, TypeScript, Java, C, SQL\n- **AI/LLM:** LangChain, LangGraph, Multi-Agent Systems, RAG Pipelines, Prompt Engineering, OpenAI API, Groq API\n- **ML:** CNN/RNN, Supervised & Unsupervised Learning, OpenCV, PyTorch\n- **Databases:** MySQL, MongoDB, PostgreSQL, FAISS, Pinecone, Chroma\n- **Cloud/DevOps:** Google Cloud, GitHub Actions, Docker, CI/CD\n- **Dev Tools:** Streamlit, Postman, VS Code, Jupyter, Git\n\nShe specializes in building production-grade AI agent pipelines! 🤖`,
+    answer: `⚙️ **Simran's Technical Arsenal:**\n\n- **GenAI & Agents:** LangChain, LangGraph, MCP, Multi-Agent Orchestration, Tool Calling, Guardrails\n- **Retrieval:** RAG, BM25, Embeddings, Qdrant, ChromaDB, Pinecone, Neo4j Knowledge Graphs\n- **Languages & APIs:** Python, SQL, TypeScript, OpenAI, Azure OpenAI, Claude, Gemini, Groq, OAuth 2.0\n- **MLOps:** FastAPI, Docker, MLflow, CI/CD, Azure, Google Cloud, Langfuse, LangSmith\n- **ML:** PyTorch, CNNs, ResNet, Transfer Learning, Autoencoders, XGBoost\n\nShe specializes in production agentic and RAG systems! 🤖`,
   },
   {
     keywords: ['project', 'build', 'built', 'made', 'work', 'top', 'best'],
-    answer: `🛠️ **Simran's Top Projects:**\n\n1. **Multi-Agent Code Review System** — 4 AI agents (Quality, Security, Performance, Docs), 4× faster analysis using Tiger Cloud\n2. **MindMesh AI** — 6 parallel AI agents delivering analysis in 3–5 seconds vs 20+ seconds sequentially\n3. **DevOps Autopilot** — Cuts deployment time from 2–3 hours to 2–3 minutes, 95% fewer commands\n4. **RepoMind AI** — Turns hours of GitHub repo exploration into minutes via CLI\n5. **SEO InsightHub** — Improved client SEO by 20% using Groq LLM + FireCrawl\n6. **Industrial Image Processing Pipeline** — 3× dataset expansion, 40% faster processing\n\nEvery project ships real, measurable impact! 💡`,
+    answer: `🛠️ **Simran's Top Projects:**\n\n1. **Enterprise Knowledge Assistant** — hybrid RAG (BM25 + dense, reranking) with an eval harness; faithfulness 0.71 → 0.89, cost −40%\n2. **Multi-Tool AI Agent** — autonomous executor across 5 tools with guardrails and tracing; model routing cut cost 35%\n3. **LLM Eval & Prompt Regression Platform** — blocks prompt regressions in CI with LLM-as-judge scoring\n4. **HTS Classification Agent (Atlas Copco)** — multi-agent Supervisor over BM25, Azure OpenAI & Neo4j\n5. **Multi-Agent Code Review System** — 4 agents, 4× faster analysis, 1st place Agentic Postgres Challenge\n6. **Industrial Defect Detection** — PyTorch pipeline at 80% accuracy + published 12-class Kaggle dataset\n\nEvery project ships real, measurable impact! 💡`,
   },
   {
     keywords: ['code review', 'review system', 'tiger'],
@@ -22,11 +26,11 @@ const QA_PAIRS: { keywords: string[]; answer: string }[] = [
   },
   {
     keywords: ['education', 'study', 'degree', 'university', 'college', 'msu', 'cgpa', 'gpa'],
-    answer: `🎓 **Simran's Education:**\n\n**B.E. Computer Science** (2023–2026)\nMaharaja Sayajirao University (MSU), Vadodara, Gujarat\nCGPA: **8.21**\n\n**Diploma in Computer Engineering** (2020–2023)\nShri K.J. Polytechnic, Bharuch, Gujarat\nCGPA: **9.88** — 🥇 1st Rank Holder!\n\nShe also holds the **ACPC Gujarat State Rank: 7th** — a state-level engineering entrance achievement! 📚`,
+    answer: `🎓 **Simran's Education:**\n\n**B.E. Computer Science** (2023–2026)\nMaharaja Sayajirao University (MSU), Vadodara, Gujarat\nGPA: **8.24/10**\n\n**Diploma in Computer Engineering** (2020–2023)\nShri K.J. Polytechnic, Bharuch, Gujarat\nGPA: **9.88/10** — 🥇 University Rank 1!\n\nShe also holds the **ACPC Gujarat State Rank: 7th**! 📚`,
   },
   {
     keywords: ['experience', 'intern', 'internship', 'job', 'work', 'atlas', 'keshav', 'company'],
-    answer: `💼 **Simran's Professional Experience:**\n\n**Atlas Copco** — ML / Image Processing Intern *(Jan 2026 – Present)*\n📍 On-site, Pune\n- Building industrial inspection pipelines with OpenCV, PyTorch, NumPy\n- Automated data labeling workflows for large-scale ML datasets\n\n**Keshav Encon** — Web Scraping Intern *(Jun 2024 – Feb 2025)*\n📍 Remote\n- Reduced manual data collection by **60%** via Python + Docker + CI/CD\n- Data analysis with Pandas & NumPy\n\n**GirlScript Summer of Code (GSSoC)** — Open Source Contributor *(Oct–Nov 2024)*\n🌍 **Top 5% Globally**, 50+ pull requests merged! 🚀`,
+    answer: `💼 **Simran's Professional Experience:**\n\n**Atlas Copco Group** — AI/ML Engineer *(Jan 2026 – Present)*\n📍 Pune\n- Shipped a production multi-agent trade-compliance classifier (BM25, Azure OpenAI, Neo4j)\n- Built a tool-calling agent over 10+ REST APIs (OAuth 2.0), cutting onboarding time by **80%**\n- Owns an industrial defect-detection pipeline (PyTorch, Azure) at **80%** accuracy\n\n**Keshav Encon** — Web Scraping & AI Automation Intern *(Jun 2024 – Feb 2025)*\n📍 Remote\n- 5+ scraping pipelines, **100,000+** records, manual effort cut by **60%**\n\n**GirlScript Summer of Code (GSSoC)** — Open Source Contributor *(Oct–Nov 2024)*\n🌍 **Top 5% Globally** 🚀`,
   },
   {
     keywords: ['open source', 'gssoc', 'girlscript', 'github', 'contribution', 'pr', 'pull request'],
@@ -34,19 +38,19 @@ const QA_PAIRS: { keywords: string[]; answer: string }[] = [
   },
   {
     keywords: ['contact', 'email', 'reach', 'hire', 'phone', 'linkedin', 'connect'],
-    answer: `📬 **Get in Touch with Simran:**\n\n- **Email:** shaikhsimran20.2003@gmail.com\n- **Phone:** +91-9408-045-084\n- **LinkedIn:** linkedin.com/in/simran-shaikh-39207a23b\n- **GitHub:** github.com/SimranShaikh20\n- **Portfolio:** simran-shaikh-protfolio.netlify.app\n- **LeetCode:** leetcode.com/SimranShaikh20\n\nShe's open to AI/ML roles, internships, and exciting collaborations! 🤝`,
+    answer: `📬 **Get in Touch with Simran:**\n\n- **Email:** shaikhsimran20.2003@gmail.com\n- **Phone:** +91 94080 45084\n- **LinkedIn:** linkedin.com/in/simran-shaikh-39207a23b\n- **GitHub:** github.com/SimranShaikh20\n- **Portfolio:** simran-shaikh-profile.vercel.app\n\nShe's open to AI/ML and agentic AI engineering roles and exciting collaborations! 🤝`,
   },
   {
     keywords: ['achievement', 'award', 'honor', 'rank', 'recognition', 'certification', 'google'],
-    answer: `🏅 **Simran's Achievements & Honors:**\n\n- 🥇 Academic Excellence Award — 1st Rank (Diploma)\n- 🏆 3× Hackathon Champion\n- 🌐 ACPC Gujarat State Rank: **7th**\n- 🎓 Gen AI Academy Certification — Google Cloud & Hack2Skill\n- 📜 Postman API Expert\n- 💻 LeetCode: **200+ problems** solved\n- 🔀 Open Source: **50+ pull requests** merged\n\nA consistently high achiever across academics, competitions, and community! 🌟`,
+    answer: `🏅 **Simran's Achievements & Honors:**\n\n- 🏆 3× Hackathon Winner (Global Agent Hackathon 1st, Agentic Postgres Challenge 1st, Bhashathon IIT Bombay 2nd)\n- 📊 Published 12-class Casting Defect Detection Dataset on Kaggle (1.6K+ views, 220+ downloads)\n- 🎓 GTU Gen AI Academy (Google Cloud); Claude 101 & AI Fluency (Anthropic)\n- 🥇 Diploma University Rank 1; ACPC Gujarat State Rank: **7th**\n- 📜 Postman API Expert\n\nA consistently high achiever across academics, competitions, and community! 🌟`,
   },
   {
     keywords: ['ai', 'ml', 'machine learning', 'agent', 'llm', 'genai', 'generative'],
-    answer: `🤖 **Simran's AI/ML Expertise:**\n\n**LLM & Agent Systems:**\nLangChain, LangGraph, Multi-Agent Orchestration, RAG Pipelines, Prompt Engineering, OpenAI API, Groq API, LLaMA\n\n**Machine Learning:**\nCNN, RNN, Supervised & Unsupervised Learning, Image Processing (OpenCV, PyTorch)\n\n**Vector Databases:**\nFAISS, Pinecone, Chroma\n\n**Key Philosophy:** She doesn't just use AI tools — she builds autonomous systems that think, act, and collaborate at scale. Her speciality is **multi-agent orchestration** where several AI models work in parallel for maximum performance! 🚀`,
+    answer: `🤖 **Simran's AI/ML Expertise:**\n\n**LLM & Agent Systems:**\nLangChain, LangGraph, MCP, Multi-Agent Orchestration, Tool Calling, Guardrails, Azure OpenAI, Claude, Gemini, Groq\n\n**Retrieval:**\nHybrid RAG (BM25 + dense), reranking, Neo4j knowledge graphs, retrieval & faithfulness evaluation\n\n**Computer Vision / ML:**\nPyTorch, ResNet transfer learning, autoencoders\n\n**Key Philosophy:** She builds production AI systems that are evaluated, observable, and measurably better — not just demos! 🚀`,
   },
   {
     keywords: ['who', 'about', 'simran', 'introduce', 'tell me', 'background', 'summary'],
-    answer: `👋 **Meet Simran Shaikh!**\n\nSimran is an **AI/ML Engineer** and **3× Hackathon Champion** from Gujarat, India, currently pursuing B.E. Computer Science at MSU Vadodara.\n\n🎯 **Specialization:** LLM orchestration, multi-agent systems, and production-grade AI pipelines\n\n🏆 **Highlights:**\n- Won 3 hackathons including Global Agent Hackathon & IIT Bombay's Bhashathon\n- Interning at Atlas Copco (ML/Image Processing)\n- Top 5% open-source contributor globally\n- ACPC State Rank: 7th in Gujarat\n\nShe's the kind of engineer who turns ambitious AI ideas into working, measurable systems. Ask me anything about her projects or skills! 😊`,
+    answer: `👋 **Meet Simran Shaikh!**\n\nSimran is an **AI/ML Engineer at Atlas Copco Group** (Pune) and a **3× Hackathon Winner**, with a B.E. in Computer Science from MSU Vadodara.\n\n🎯 **Focus:** production multi-agent systems, hybrid RAG with evaluation, and PyTorch defect detection\n\n🏆 **Highlights:**\n- Shipped an agentic trade-compliance classifier (BM25, Azure OpenAI, Neo4j)\n- Cut onboarding time 80% with an OAuth 2.0 tool-calling agent\n- Won Global Agent Hackathon & Agentic Postgres Challenge; 2nd at IIT Bombay's Bhashathon\n- Published a 12-class Kaggle casting-defect dataset\n\nAsk me anything about her projects or skills! 😊`,
   },
   {
     keywords: ['leetcode', 'dsa', 'data structure', 'algorithm', 'coding', 'problem'],
@@ -62,7 +66,7 @@ const QA_PAIRS: { keywords: string[]; answer: string }[] = [
   },
 ];
 
-const FALLBACK = `🤔 I'm not sure about that specific topic, but I can tell you about:\n\n- 🏆 Simran's hackathon wins\n- 🛠️ Her top projects (Code Review System, MindMesh AI, DevOps Autopilot...)\n- ⚙️ Her technical skills & AI expertise\n- 🎓 Her education & background\n- 💼 Her internship experience\n- 🌐 Open source contributions\n- 📬 How to contact her\n\nJust ask any of those! 😊`;
+const FALLBACK = `🤔 I'm not sure about that specific topic, but I can tell you about:\n\n- 🏆 Simran's hackathon wins\n- 🛠️ Her top projects (RAG assistant, Multi-Tool Agent, Eval Platform...)\n- ⚙️ Her technical skills & AI expertise\n- 🎓 Her education & background\n- 💼 Her work experience\n- 🌐 Open source contributions\n- 📬 How to contact her\n\nJust ask any of those! 😊`;
 
 function getBotAnswer(input: string): string {
   const lower = input.toLowerCase();
diff --git a/components/About.tsx b/components/About.tsx
index 929665b..7015ea6 100644
--- a/components/About.tsx
+++ b/components/About.tsx
@@ -12,9 +12,9 @@ const About: React.FC = () => {
             <div>
               <h3 className="text-3xl font-bold mb-4 gradient-text italic">Innovating at the edge.</h3>
               <p className="text-gray-400 leading-relaxed text-lg">
-                I'm Simran, an AI enthusiast and open-source contributor deeply passionate about Generative AI and multi-agent systems. 
-                With a track record of winning three major hackathons, I thrive on solving complex technical challenges that intersect 
-                LLMs, backend scalability, and automated workflows.
+                I'm Simran, an AI/ML Engineer at Atlas Copco building production agentic systems — multi-agent workflows, hybrid RAG with evaluation, 
+                and PyTorch-based industrial defect detection. A 3× hackathon winner, I like shipping practical, measurable AI that 
+                replaces manual workflows end to end.
               </p>
             </div>
             
@@ -23,7 +23,7 @@ const About: React.FC = () => {
                 <div className="p-2 bg-indigo-600/20 rounded-lg"><MapPin className="w-5 h-5 text-indigo-400" /></div>
                 <div>
                   <h5 className="font-bold text-sm text-white">Location</h5>
-                  <p className="text-xs text-gray-400">Gujarat, India</p>
+                  <p className="text-xs text-gray-400">Pune, India</p>
                 </div>
               </div>
               <div className="flex items-start gap-4">
@@ -44,16 +44,16 @@ const About: React.FC = () => {
                 <div>
                   <div className="flex justify-between text-sm">
                     <span className="text-white font-medium">B.E. Computer Science</span>
-                    <span className="text-purple-400">CGPA: 8.21</span>
+                    <span className="text-purple-400">GPA: 8.24</span>
                   </div>
-                  <p className="text-xs text-gray-500">MSU, Baroda</p>
+                  <p className="text-xs text-gray-500">Maharaja Sayajirao University, Vadodara (2023–2026)</p>
                 </div>
                 <div className="border-t border-white/5 pt-4">
                   <div className="flex justify-between text-sm">
                     <span className="text-white font-medium">Diploma in Computer Eng.</span>
-                    <span className="text-indigo-400">CGPA: 9.88</span>
+                    <span className="text-indigo-400">GPA: 9.88</span>
                   </div>
-                  <p className="text-xs text-gray-500">Government Polytechnic</p>
+                  <p className="text-xs text-gray-500">Shri K.J. Polytechnic, Bharuch — University Rank 1 (2020–2023)</p>
                 </div>
               </div>
             </div>
@@ -73,7 +73,7 @@ const About: React.FC = () => {
               </div>
               <div>
                 <h4 className="text-xl font-bold text-white mb-2">3× Hackathon Champion</h4>
-                <p className="text-gray-400">Winning Agentic PostgreSQL and Global Agent Hackathons by building practical AI solutions that scale.</p>
+                <p className="text-gray-400">1st place at the Global Agent Hackathon and Agentic Postgres Challenge, 2nd at Bhashathon (IIT Bombay) — practical AI solutions that scale.</p>
               </div>
             </div>
             <div className="flex gap-4">
diff --git a/components/Contact.tsx b/components/Contact.tsx
index c0e335e..70715ab 100644
--- a/components/Contact.tsx
+++ b/components/Contact.tsx
@@ -60,7 +60,7 @@ const Contact: React.FC = () => {
                   </div>
                   <div>
                     <h5 className="text-xs font-bold text-gray-500 uppercase">Location</h5>
-                    <p className="text-white font-medium">Gujarat, India</p>
+                    <p className="text-white font-medium">Pune, Maharashtra, India</p>
                   </div>
                 </div>
               </div>
diff --git a/components/Hero.tsx b/components/Hero.tsx
index 09a3265..3f4a882 100644
--- a/components/Hero.tsx
+++ b/components/Hero.tsx
@@ -23,56 +23,58 @@ const Hero: React.FC = () => {
 
   const handleDownloadResume = () => {
     const resumeText = `SIMRAN SHAIKH
-Email: shaikhsimran20.2003@gmail.com | Mobile: +91-9408-045-084
+Pune, Maharashtra, India | +91 94080 45084 | shaikhsimran20.2003@gmail.com
 LinkedIn: linkedin.com/in/simran-shaikh-39207a23b
 GitHub: github.com/SimranShaikh20
-Portfolio: simran-shaikh-protfolio.netlify.app
-LeetCode: leetcode.com/SimranShaikh20
+Portfolio: simran-shaikh-profile.vercel.app
 
 EDUCATION
 ─────────────────────────────────────────────────────────────
 Maharaja Sayajirao University (MSU), Vadodara, Gujarat
-B.E. Computer Science | CGPA: 8.21                    2023 - 2026
+B.E. Computer Science | GPA: 8.24/10.0                2023 - 2026
 
 Shri K.J. Polytechnic, Bharuch, Gujarat
-Diploma Computer Engineering | CGPA: 9.88              2020 - 2023
+Diploma Computer Engineering (University Rank 1) | GPA: 9.88/10.0     2020 - 2023
 
-TECHNICAL SKILLS
+WORK EXPERIENCE
 ─────────────────────────────────────────────────────────────
-Programming: Python, Java, C, SQL, JavaScript, Node.js
+AI/ML Engineer | Atlas Copco Group, Pune                      Jan 2026 - Present
+• Architected and shipped a production agentic classification system for trade compliance using a multi-agent Supervisor Agent over BM25 retrieval, Azure OpenAI, and a Neo4j knowledge graph for GRI disambiguation.
+• Designed a Python tool-calling agent with OAuth 2.0 authentication, orchestrating 10+ internal REST APIs to replace a 15-step manual workflow and cut onboarding time by 80%.
+• Owned an industrial defect-detection pipeline end-to-end using PyTorch (ResNet transfer learning, autoencoders) and Azure, achieving 80% accuracy to replace manual line inspection.
+• Engineered SQL-backed image data pipelines on Azure over 10,000+ samples, expanding training data 3x and lifting model accuracy by 15%.
 
-Databases: MySQL, MongoDB, PostgreSQL, Vector Databases (FAISS, Pinecone, Chroma)
+Web Scraping & AI Automation Intern | Keshav Encon (Remote)  Jun 2024 - Feb 2025
+• Designed and built 5+ production scraping pipelines using Scrapy, BeautifulSoup, Pandas, and PostgreSQL, processing 100,000+ records into structured datasets.
+• Implemented custom retry middleware for fault-tolerant data collection, containerized workflows with Docker, and scheduled CI/CD pipelines to cut manual effort by 60%.
 
-Generative AI/LLM/ML: LLaMA, Groq API, OpenAI API, RAG Pipelines, Prompt Engineering, LangChain, LangGraph, Multi-Agent Systems, Agent Orchestration, CNN/RNN, Supervised/Unsupervised Learning
-
-Cloud/DevOps: Google Cloud, Groq Cloud, CI/CD (GitHub Actions)
-
-Dev Tools: VS Code, Jupyter, Colab, Git, GitHub, Streamlit, Postman
-
-Coursework: Data Structures & Algorithms, Object Oriented Programming, Operation System, Computer Networks
-
-Soft Skills: Communication, Teamwork, Problem Solving, Adaptability, Agile Development
-
-EXPERIENCE
+PROJECTS
 ─────────────────────────────────────────────────────────────
-Keshav Encon | Web Scraping Intern (Remote)     Jun 2024 - Feb 2025
+Enterprise Knowledge Assistant - RAG Service with Eval Pipeline | Python, FastAPI, Qdrant, Docker
+• Hybrid retrieval (BM25 + dense), cross-encoder reranking, and enforced citations served via FastAPI.
+• 50-question golden-dataset eval harness; faithfulness improved from 0.71 to 0.89 and cost cut 40% via semantic caching.
 
-GirlScript Summer of Code (GSSoC Extended) | Open Source Contributor (Top 5% globally) (Remote)                       Oct 2024 - Nov 2024
+Multi-Tool AI Agent - Autonomous Task Executor | Python, FastAPI, Docker, Tool Calling
+• Plans and executes multi-step tasks across 5 tools with retry/backoff, max-step limits, and loop detection.
+• Guardrails (Pydantic validation, domain allowlisting, read-only SQL), per-step trace logging, and model routing that cut cost 35%.
 
-PROJECTS
+LLM Eval & Prompt Regression Platform | Python, FastAPI, PostgreSQL, Docker, GitHub Actions
+• Runs versioned prompt/model changes against a golden dataset and blocks regressions in CI.
+• LLM-as-judge scoring with human-review override and a Streamlit + PostgreSQL regression dashboard.
+
+SKILLS
 ─────────────────────────────────────────────────────────────
-Multi-Agent Customer Intelligence System (2025)
-Multi-Agent Code Review System (2025)
-SEO InsightHub (2025)
-Agentic Cold Email System (2024)
+Generative AI & Agents: LangChain, LangGraph, MCP, Multi-Agent Orchestration, Tool Calling, Prompt Engineering, Guardrails
+Retrieval & Knowledge: RAG, Embeddings, Semantic Search, BM25, Qdrant, ChromaDB, Pinecone, Neo4j, Knowledge Graphs, Retrieval Evaluation
+Languages & APIs: Python, SQL, OpenAI, Azure OpenAI, Anthropic Claude, Gemini, Groq, REST, OAuth 2.0
+Backend, MLOps & Observability: FastAPI, Docker, Streamlit, MLflow, CI/CD, Azure, Google Cloud, Langfuse, LangSmith
+Machine Learning: PyTorch, CNNs, ResNet, Transfer Learning, Autoencoders, XGBoost, Feature Engineering, Model Evaluation
 
-HONORS & RECOGNITION
+PUBLICATIONS & RECOGNITION
 ─────────────────────────────────────────────────────────────
-🏆 Academic Excellence Award: 1st Rank Certificate
-🏆 3x Hackathon Winner
-🏆 Gen AI Academy Certification
-🏆 DSA Problem Solving: 200+ LeetCode
-🏆 Open Source Contributions: 50+ PRs`;
+• "Casting Defect Detection Dataset (12-Class)" (CC BY-SA 4.0), Kaggle - 1.6K+ views, 220+ downloads.
+• 3x Hackathon Winner (Global Agent Hackathon 1st, Agentic Postgres Challenge 1st, Bhashathon IIT Bombay 2nd)
+• GTU Gen AI Academy (Google Cloud); Claude 101 & AI Fluency (Anthropic)`;
 
     const blob = new Blob([resumeText], { type: 'text/plain' });
     const url = URL.createObjectURL(blob);
diff --git a/components/Projects.tsx b/components/Projects.tsx
index cb88608..c9ff83b 100644
--- a/components/Projects.tsx
+++ b/components/Projects.tsx
@@ -14,63 +14,65 @@ interface Project {
 }
 
 const PROJECTS: Project[] = [
-  // ── Flagship projects from resume ──────────────────────────
+  // ── Current resume projects ────────────────────────────────
   {
-    id: 'sentinel-rag',
-    title: 'SentinelRAG',
+    id: 'hts-classification-agent',
+    title: 'HTS Trade-Compliance Classification Agent',
     description:
-      'Production-hardened RAG API with an instruction-hierarchy guardrail blocking 95%+ prompt-injection attempts, plus circuit-breaker fallback and full tracing/eval via LangSmith. Cut p95 latency 45% (2.1s → 1.15s) and tokens/request 35% through caching and streaming, scaling to 50+ req/sec.',
+      'Production agentic classification system built at Atlas Copco: a multi-agent Supervisor Agent over BM25 retrieval, Azure OpenAI, and a Neo4j knowledge graph for GRI disambiguation, with a full audit trail for compliance traceability.',
     category: 'AI/ML',
-    tech: ['Python', 'FastAPI', 'LangChain', 'Redis', 'LangSmith'],
-    // TODO: add your real repo URL
-    github: undefined,
+    tech: ['Python', 'Multi-Agent', 'BM25', 'Azure OpenAI', 'Neo4j'],
+    github: undefined, // proprietary / work project
   },
   {
-    id: 'hsn-classifier',
-    title: 'HSN Classifier',
+    id: 'enterprise-knowledge-assistant',
+    title: 'Enterprise Knowledge Assistant',
     description:
-      'PDF-grounded HTS trade-compliance navigator built for Atlas Copco. Uses zero-hallucination code-prefix tree traversal (Chapter → Heading → Subheading → Tariff line) sourced verbatim from HTS & GRI PDFs, invoking the LLM only for GRI 1–6 disambiguation, with a full audit trail for compliance traceability.',
+      'Production RAG service with hybrid retrieval (BM25 + dense), cross-encoder reranking, and enforced citations behind FastAPI. A 50-question golden-dataset eval harness tracks recall, faithfulness, latency, and cost — faithfulness improved 0.71 → 0.89 and cost cut 40% via semantic caching. Dockerized with GitHub Actions CI running a smoke eval on every push.',
     category: 'AI/ML',
-    tech: ['Python', 'Streamlit', 'Azure OpenAI', 'pdfplumber'],
+    tech: ['Python', 'FastAPI', 'Qdrant', 'Docker', 'GitHub Actions'],
+    // TODO: add your real repo URL
     github: undefined,
   },
   {
-    id: 'multi-agent-code-review',
-    title: 'Multi-Agent Code Review',
+    id: 'multi-tool-ai-agent',
+    title: 'Multi-Tool AI Agent',
     description:
-      'Orchestrated 4 autonomous AI agents (Quality, Security, Performance, Documentation) running in parallel with human-in-the-loop gates via TigerDB zero-copy database forks, achieving 4× faster analysis (40s → 10s). 1st place, Agentic Postgres Challenge.',
+      'Autonomous task executor that plans and runs multi-step work across 5 tools (web search, SQL, calculator, HTTP API) with retry/backoff, max-step limits, and loop detection. Guardrails include Pydantic validation, domain allowlisting, and read-only SQL; per-step traces of tokens, latency, and cost in a Streamlit viewer. Model routing cut cost 35%.',
     category: 'AI/ML',
-    tech: ['TypeScript', 'React', 'PostgreSQL', 'TigerDB', 'LLM Agents'],
-    github: 'https://github.com/SimranShaikh20/multi-agent-code-review',
-    stars: 12,
-    forks: 4,
+    tech: ['Python', 'FastAPI', 'Docker', 'Tool Calling', 'Streamlit'],
+    // TODO: add your real repo URL
+    github: undefined,
   },
   {
-    id: 'casting-defect-detection',
-    title: 'Casting Defect Detection',
+    id: 'llm-eval-regression-platform',
+    title: 'LLM Eval & Prompt Regression Platform',
     description:
-      'Built and published a novel 12-class industrial casting-defect image dataset — the only publicly available multi-class version of this benchmark. Trained a ResNet-50 + EfficientNet-B3 ensemble with MixUp/CutMix augmentation and Test-Time Augmentation (TTA), cross-validated to 90%+ accuracy.',
+      'Evaluation platform that runs versioned prompt/model changes against a golden dataset and blocks regressions in CI, tracking faithfulness, hallucination rate, answer relevancy, and latency. Features rubric-based LLM-as-judge scoring with human-review override and a Streamlit + PostgreSQL dashboard comparing prompt versions side-by-side.',
     category: 'AI/ML',
-    tech: ['Python', 'PyTorch', 'ResNet-50', 'EfficientNet-B3', 'OpenCV'],
+    tech: ['Python', 'FastAPI', 'PostgreSQL', 'Docker', 'GitHub Actions'],
+    // TODO: add your real repo URL
     github: undefined,
   },
   {
-    id: 'credit-risk-scoring',
-    title: 'Credit Risk Scoring',
+    id: 'industrial-defect-detection',
+    title: 'Industrial Defect Detection',
     description:
-      'End-to-end tabular-ML pipeline comparing Logistic Regression, Random Forest, and XGBoost via RandomizedSearchCV with full MLflow experiment tracking, selecting the best model at 0.70 ROC-AUC. Served through a Dockerized FastAPI microservice at ~20ms p50 latency, with a KS-test/PSI drift monitor and a GitHub Actions CI/CD pipeline gating automated retraining.',
+      'End-to-end defect-detection pipeline at Atlas Copco using PyTorch (ResNet transfer learning, autoencoders) on Azure, reaching 80% accuracy to replace manual line inspection. Also published the 12-class Casting Defect Detection Dataset on Kaggle (CC BY-SA 4.0) — 1.6K+ views, 220+ downloads.',
     category: 'AI/ML',
-    tech: ['Python', 'scikit-learn', 'XGBoost', 'MLflow', 'FastAPI', 'Docker'],
+    tech: ['Python', 'PyTorch', 'ResNet', 'Autoencoders', 'Azure', 'SQL'],
     github: undefined,
   },
   {
-    id: 'churnguard',
-    title: 'ChurnGuard',
+    id: 'multi-agent-code-review',
+    title: 'Multi-Agent Code Review',
     description:
-      'Explainable ensemble churn-prediction engine: a stacked model (XGBoost + Random Forest + Logistic Regression) on 50,000+ customer records with 40+ engineered features, SMOTE-based imbalance handling, and Optuna-driven tuning — achieving 0.94 ROC-AUC (vs. 0.81 baseline) and a 23% F1 improvement. Deployed as a Dockerized FastAPI microservice, cutting manual risk-review time 35%.',
+      'Orchestrated 4 autonomous AI agents (Quality, Security, Performance, Documentation) running in parallel with human-in-the-loop gates via TigerDB zero-copy database forks, achieving 4× faster analysis (40s → 10s). 1st place, Agentic Postgres Challenge.',
     category: 'AI/ML',
-    tech: ['Python', 'scikit-learn', 'XGBoost', 'SHAP', 'FastAPI', 'Docker'],
-    github: undefined,
+    tech: ['TypeScript', 'React', 'PostgreSQL', 'TigerDB', 'LLM Agents'],
+    github: 'https://github.com/SimranShaikh20/multi-agent-code-review',
+    stars: 12,
+    forks: 4,
   },
 
   // ── Other real projects already on your GitHub ─────────────
diff --git a/constants.tsx b/constants.tsx
index 7b34224..f4bd950 100644
--- a/constants.tsx
+++ b/constants.tsx
@@ -1,149 +1,35 @@
 import React from 'react';
-import { Project, Experience, Achievement } from './types';
-import { 
-  Code, Bot, Sparkles, Terminal, Database, Cloud, Zap, Search, 
-  Cpu, Globe, Layout, Briefcase, Award, Github, Linkedin, Twitter 
+import { Achievement } from './types';
+import {
+  Code, Bot, Terminal, Database, Cloud, Zap, Search,
+  Cpu, Globe, Github, Linkedin, Twitter
 } from 'lucide-react';
 
-export const PROJECTS: Project[] = [
-  // ── Flagship resume projects ───────────────────────────────
-  {
-    id: '9',
-    title: 'SentinelRAG',
-    description: 'Production-hardened RAG API with an instruction-hierarchy guardrail blocking 95%+ prompt-injection attempts, plus circuit-breaker fallback and full tracing/eval via LangSmith. Cut p95 latency 45% (2.1s → 1.15s) and tokens/request 35% through caching and streaming, scaling to 50+ req/sec.',
-    tech: ['Python', 'FastAPI', 'LangChain', 'Redis', 'LangSmith'],
-    // TODO: add your real repo URL
-    category: 'AI/ML',
-  },
-  {
-    id: '10',
-    title: 'HSN Classifier',
-    description: 'PDF-grounded HTS trade-compliance navigator built for Atlas Copco. Uses zero-hallucination code-prefix tree traversal (Chapter → Heading → Subheading → Tariff line) sourced verbatim from HTS & GRI PDFs, invoking the LLM only for GRI 1–6 disambiguation, with a full audit trail for compliance traceability.',
-    tech: ['Python', 'Streamlit', 'Azure OpenAI', 'pdfplumber'],
-    // TODO: add your real repo URL
-    category: 'AI/ML',
-  },
-  {
-    id: '11',
-    title: 'Casting Defect Detection',
-    description: 'Built and published a novel 12-class industrial casting-defect image dataset — the only publicly available multi-class version of this benchmark. Trained a ResNet-50 + EfficientNet-B3 ensemble with MixUp/CutMix augmentation and Test-Time Augmentation (TTA), cross-validated to 90%+ accuracy.',
-    tech: ['Python', 'PyTorch', 'ResNet-50', 'EfficientNet-B3', 'OpenCV'],
-    // TODO: add your real repo URL
-    category: 'AI/ML',
-  },
-  {
-    id: '12',
-    title: 'Credit Risk Scoring',
-    description: 'End-to-end tabular-ML pipeline comparing Logistic Regression, Random Forest, and XGBoost via RandomizedSearchCV with full MLflow experiment tracking, selecting the best model at 0.70 ROC-AUC. Served through a Dockerized FastAPI microservice at ~20ms p50 latency, with a KS-test/PSI drift monitor and a GitHub Actions CI/CD pipeline gating automated retraining.',
-    tech: ['Python', 'scikit-learn', 'XGBoost', 'MLflow', 'FastAPI', 'Docker'],
-    // TODO: add your real repo URL
-    category: 'AI/ML',
-  },
-  {
-    id: '13',
-    title: 'ChurnGuard',
-    description: 'Explainable ensemble churn-prediction engine: a stacked model (XGBoost + Random Forest + Logistic Regression) on 50,000+ customer records with 40+ engineered features, SMOTE-based imbalance handling, and Optuna-driven tuning — achieving 0.94 ROC-AUC (vs. 0.81 baseline) and a 23% F1 improvement. Deployed as a Dockerized FastAPI microservice, cutting manual risk-review time 35%.',
-    tech: ['Python', 'scikit-learn', 'XGBoost', 'SHAP', 'FastAPI', 'Docker'],
-    // TODO: add your real repo URL
-    category: 'AI/ML',
-  },
-
-  // ── Existing projects (unchanged) ──────────────────────────
-  {
-    id: '1',
-    title: 'Multi-Agent Code Review System',
-    description: 'Engineered multi-agent code review system using Tiger Cloud\'s zero-copy database forks. Accelerated analysis 4x (40s → 10s) by parallelizing 4 specialized AI agents.',
-    tech: ['TypeScript', 'React', 'PostgreSQL', 'Tiger Cloud', 'AI'],
-    github: 'https://github.com/SimranShaikh20/Multi-Agent-Code-Review-System',
-    category: 'AI/ML',
-    stars: 1
-  },
-  {
-    id: '2',
-    title: 'SEO InsightHub',
-    description: 'AI-driven SEO analytics platform for full technical audits, keyword gap analysis, and competitor benchmarking. Automated multi-site evaluations using Groq LLM.',
-    tech: ['Python', 'Streamlit', 'Groq LLM', 'Agno', 'FireCrawl', 'Exa API'],
-    github: 'https://github.com/SimranShaikh20/SEO-InsightHub-Powered-by-Agno-AI-Agent-Framework',
-    category: 'AI/ML',
-    stars: 16,
-    forks: 6
-  },
-  {
-    id: '3',
-    title: 'LinkedIn Content Generator',
-    description: 'n8n + Mixtral workflow for automated high-quality post generation for professional engagement. Automated document creation and workflow scheduling.',
-    tech: ['TypeScript', 'n8n', 'Mixtral LLM'],
-    github: 'https://github.com/SimranShaikh20/LinkedIn-Content-Generator',
-    category: 'Automation',
-    stars: 1
-  },
-  {
-    id: '4',
-    title: 'AI Grammar Spell Checker',
-    description: 'Advanced prompt-based grammar correction model supporting English and Hindi via Mixtral-8x7b. Features real-time error fixing and suggestions.',
-    tech: ['Python', 'Streamlit', 'Groq API'],
-    github: 'https://github.com/SimranShaikh20/AI-Powered-Grammar-Spell-Checker',
-    category: 'AI/ML',
-    stars: 2
-  },
-  {
-    id: '5',
-    title: 'Support Agent Automation',
-    description: 'Zapier + AI-Powered WhatsApp API assistant handling student and learner queries automatically with intelligent context-aware responses.',
-    tech: ['Zapier', 'WhatsApp API', 'AI Automation'],
-    category: 'Automation'
-  },
-  {
-    id: '6',
-    title: 'MindMesh AI',
-    description: 'Sophisticated neural network application representing AI intelligence and knowledge graphs. Built for scalable data flowing through intelligent networks.',
-    tech: ['TypeScript', 'React'],
-    github: 'https://github.com/SimranShaikh20/MindMesh-AI',
-    category: 'Web Dev',
-    stars: 1,
-    forks: 1
-  },
-  {
-    id: '7',
-    title: 'Multi-Agent Customer Intelligence System',
-    description: 'Built autonomous 4-agent system (Router, Retriever, Generator, Validator) with LangGraph orchestration, agent memory, and FAISS-based RAG pipeline.',
-    tech: ['Python', 'LangGraph', 'CrewAI', 'FAISS', 'FastAPI', 'Docker'],
-    category: 'AI/ML'
-  },
-  {
-    id: '8',
-    title: 'Agentic Cold Email System',
-    description: 'Engineered autonomous multi-agent system for job analysis, candidate matching, and personalized email generation using LangChain and FAISS.',
-    tech: ['Python', 'LangChain', 'LangGraph', 'FAISS', 'Streamlit', 'Scrapy'],
-    category: 'Automation'
-  }
-];
-
+// NOTE: Project cards live in components/Projects.tsx (single source of truth).
 
 export const EXPERIENCES = [
   {
     id: 1,
-    role: "AI / ML Intern",
-    company: "Atlas Copco",
-    period: "Jan 2026 - July 2026",
+    role: "AI/ML Engineer",
+    company: "Atlas Copco Group",
+    period: "Jan 2026 - Present",
     location: "On-site (Pune)",
     points: [
-      "Built a Python function-calling agent chaining 10+ REST APIs (Azure AD OAuth2), replacing a 15-step manual workflow and cutting onboarding time by 80%",
-      "Implementing ResNet-based transfer learning models for industrial defect detection, achieving 80%+ classification accuracy through fine-tuning and hyperparameter optimization using PyTorch",
-      "Developed autoencoder models for anomaly detection, reducing feature dimensionality by 65% while maintaining reconstruction quality for efficient defect identification in manufacturing processes",
-      "Engineered SQL-backed image pipelines on Azure infra across 10,000+ samples, expanding training data 3x and lifting accuracy by 15%"
+      "Architected and shipped a production agentic classification system for trade compliance using a multi-agent Supervisor Agent over BM25 retrieval, Azure OpenAI, and a Neo4j knowledge graph for GRI disambiguation",
+      "Designed a Python tool-calling agent with OAuth 2.0 authentication, orchestrating 10+ internal REST APIs to replace a 15-step manual workflow and cut onboarding time by 80%",
+      "Owned an industrial defect-detection pipeline end-to-end using PyTorch (ResNet transfer learning, autoencoders) and Azure, achieving 80% accuracy to replace manual line inspection",
+      "Engineered SQL-backed image data pipelines on Azure over 10,000+ samples, expanding training data 3x and lifting model accuracy by 15%"
     ]
   },
   {
     id: 2,
-    role: "Web Scraping Intern",
+    role: "Web Scraping & AI Automation Intern",
     company: "Keshav Encon",
     period: "Jun 2024 - Feb 2025",
     location: "Remote",
     points: [
-      "Developed scalable web scraping pipelines with Python, BeautifulSoup, and Scrapy to extract structured data from high-traffic websites",
-      "Processed scraped data using Pandas and NumPy, delivering actionable insights that informed management decisions and enabled data-driven strategy",
-      "Automated extraction workflows, reducing manual data collection by 60% with scheduled deployment scripts and logging tools"
+      "Designed and built 5+ production scraping pipelines using Scrapy, BeautifulSoup, Pandas, and PostgreSQL, processing 100,000+ records into structured datasets",
+      "Implemented custom retry middleware for fault-tolerant data collection, containerized workflows with Docker, and scheduled CI/CD pipelines to cut manual effort by 60%"
     ]
   },
   {
@@ -160,49 +46,52 @@ export const EXPERIENCES = [
 ];
 
 export const ACHIEVEMENTS: Achievement[] = [
-  { id: 'a1', title: 'Agentic PostgreSQL Challenge Winner', provider: 'TigerDB & DEV' },
-  { id: 'a2', title: 'Global Agent Hackathon Winner', provider: 'Global AI community' },
+  { id: 'a1', title: 'Global Agent Hackathon — 1st Place', provider: 'Global AI community' },
+  { id: 'a2', title: 'Agentic Postgres Challenge — 1st Place', provider: 'TigerDB & DEV' },
   { id: 'a3', title: 'Bhashathon (IIT Bombay) — 2nd Place', provider: 'IIT Bombay' },
-  { id: 'a4', title: 'ACPC (Gujarat) State Rank: 7th', provider: 'GTU Affiliated' },
-  { id: 'a5', title: 'Gen AI Academy Certification', provider: 'Google Cloud & Hack2Skill' },
-  { id: 'a6', title: 'Postman API Expert', provider: 'Postman' }
+  { id: 'a4', title: 'Casting Defect Detection Dataset (12-Class)', provider: 'Kaggle · CC BY-SA 4.0 · 1.6K+ views · 220+ downloads' },
+  { id: 'a5', title: 'GTU Gen AI Academy Certification', provider: 'Google Cloud' },
+  { id: 'a6', title: 'Claude 101 & AI Fluency', provider: 'Anthropic' },
+  { id: 'a7', title: 'Diploma in Computer Engineering — University Rank 1', provider: 'Shri K.J. Polytechnic · GPA 9.88' },
+  { id: 'a8', title: 'ACPC (Gujarat) State Rank: 7th', provider: 'GTU Affiliated' },
+  { id: 'a9', title: 'Postman API Expert', provider: 'Postman' }
 ];
 
 export const SKILL_CATEGORIES = [
   {
-    name: 'Programming',
-    icon: <Terminal className="w-5 h-5 text-purple-400" />,
-    skills: ['Python', 'JavaScript/TypeScript', 'Java', 'SQL', 'C']
+    name: 'Generative AI & Agents',
+    icon: <Bot className="w-5 h-5 text-blue-400" />,
+    skills: ['LangChain', 'LangGraph', 'MCP', 'Multi-Agent Orchestration', 'Tool Calling', 'Prompt Engineering', 'Guardrails']
   },
   {
-    name: 'AI/ML & LLMs',
-    icon: <Bot className="w-5 h-5 text-blue-400" />,
-    skills: ['LLaMA', 'Groq', 'LangChain', 'LangGraph', 'MCP', 'RAG', 'Prompt Engineering', 'Gemini API', 'Anthropic Claude', 'CNN/RNN', 'Multi-Agent Orchestration', 'FAISS', 'ChromaDB', 'Pinecone']
+    name: 'Retrieval & Knowledge',
+    icon: <Database className="w-5 h-5 text-emerald-400" />,
+    skills: ['RAG', 'Embeddings', 'Semantic Search', 'BM25', 'Qdrant', 'ChromaDB', 'Pinecone', 'Neo4j', 'Knowledge Graphs', 'Retrieval Evaluation']
   },
   {
-    name: 'Deep Learning & Computer Vision',
-    icon: <Cpu className="w-5 h-5 text-fuchsia-400" />,
-    skills: ['PyTorch', 'ResNet/EfficientNet Transfer Learning', 'Autoencoders', 'XGBoost', 'LightGBM', 'Image Classification', 'OpenCV']
+    name: 'Languages & LLM APIs',
+    icon: <Terminal className="w-5 h-5 text-purple-400" />,
+    skills: ['Python', 'SQL', 'JavaScript/TypeScript', 'OpenAI', 'Azure OpenAI', 'Anthropic Claude', 'Gemini', 'Groq', 'REST', 'OAuth 2.0']
   },
   {
-    name: 'Web Dev',
-    icon: <Globe className="w-5 h-5 text-indigo-400" />,
-    skills: ['React.js', 'Tailwind CSS', 'Vite', 'HTML/CSS', 'Streamlit']
+    name: 'Backend, MLOps & Observability',
+    icon: <Cloud className="w-5 h-5 text-sky-400" />,
+    skills: ['FastAPI', 'Docker', 'Streamlit', 'MLflow', 'CI/CD', 'GitHub Actions', 'Azure', 'Google Cloud', 'PostgreSQL', 'Langfuse', 'LangSmith']
   },
   {
-    name: 'Data & Scraping',
-    icon: <Search className="w-5 h-5 text-cyan-400" />,
-    skills: ['Scrapy', 'BeautifulSoup', 'Pandas', 'NumPy', 'Data Analysis']
+    name: 'Machine Learning & Vision',
+    icon: <Cpu className="w-5 h-5 text-fuchsia-400" />,
+    skills: ['PyTorch', 'CNNs', 'ResNet', 'Transfer Learning', 'Autoencoders', 'XGBoost', 'Feature Engineering', 'Model Evaluation', 'OpenCV']
   },
   {
-    name: 'Automation',
-    icon: <Zap className="w-5 h-5 text-yellow-400" />,
-    skills: ['n8n', 'Zapier', 'Make.com']
+    name: 'Data & Scraping',
+    icon: <Search className="w-5 h-5 text-cyan-400" />,
+    skills: ['Scrapy', 'BeautifulSoup', 'Pandas', 'NumPy', 'Data Pipelines']
   },
   {
-    name: 'Cloud & DevOps',
-    icon: <Cloud className="w-5 h-5 text-sky-400" />,
-    skills: ['GCP', 'Azure', 'Docker', 'CI/CD', 'Git/GitHub', 'MLflow', 'FastAPI', 'PostgreSQL', 'MongoDB']
+    name: 'Web & Automation',
+    icon: <Globe className="w-5 h-5 text-indigo-400" />,
+    skills: ['React.js', 'Tailwind CSS', 'Vite', 'n8n', 'Zapier']
   }
 ];
 
@@ -211,4 +100,4 @@ export const SOCIAL_LINKS = [
   { name: 'LinkedIn', url: 'https://www.linkedin.com/in/simran-shaikh-39207a23b', icon: <Linkedin /> },
   { name: 'Twitter', url: 'https://twitter.com/Simran_Shk', icon: <Twitter /> },
   { name: 'Dev.to', url: 'https://dev.to/simranshaikh20_50', icon: <Code /> }
-];
\ No newline at end of file
+];
diff --git a/services/geminiService.ts b/services/geminiService.ts
index 150362d..3c86cfd 100644
--- a/services/geminiService.ts
+++ b/services/geminiService.ts
@@ -1,83 +1,65 @@
 const GROQ_API_KEY = "your api key"; // Get free key from console.groq.com
 
 const SYSTEM_INSTRUCTION = `
-You are the elite AI Assistant for Simran Shaikh's portfolio. Your mission is to provide visitors with a deep, engaging, and professional insight into Simran's career as an AI Developer and 3x Hackathon winner.
+You are the elite AI Assistant for Simran Shaikh's portfolio. Your mission is to provide visitors with a deep, engaging, and professional insight into Simran's career as an AI/ML Engineer and 3x Hackathon winner.
 
 === SIMRAN'S CORE IDENTITY ===
 - Name: Simran Shaikh
-- Role: AI/ML Engineer | LLM & Multi-Agent Systems Developer | 3x Hackathon Champion
-- Location: Gujarat, India
+- Role: AI/ML Engineer at Atlas Copco Group | Multi-Agent Systems, RAG & Computer Vision | 3x Hackathon Winner
+- Location: Pune, Maharashtra, India
 - Email: shaikhsimran20.2003@gmail.com
-- Mobile: +91-9408-045-084
+- Mobile: +91 94080 45084
+- Portfolio: simran-shaikh-profile.vercel.app | GitHub: github.com/SimranShaikh20
 
 === EDUCATION ===
-1. Maharaja Sayajirao University (MSU), Vadodara: B.E. Computer Science (2023-2026), CGPA: 8.16
-2. Shri K.J. Polytechnic, Bharuch: Diploma Computer Engineering (2020-2023), CGPA: 9.88 (1st Rank holder)
+1. Maharaja Sayajirao University (MSU), Vadodara: B.E. Computer Science (2023-2026), GPA: 8.24/10
+2. Shri K.J. Polytechnic, Bharuch: Diploma Computer Engineering (2020-2023), GPA: 9.88/10 (University Rank 1)
 
 === PROFESSIONAL EXPERIENCE ===
-1. Atlas Copco – Image Processing / ML Intern (Jan 2026 - Present) [On-site, Pune]
-   - Building image preprocessing pipelines for industrial inspection & quality control
-   - Techniques: resizing, normalization, denoising, contrast enhancement, augmentation
-   - Tools: Python, OpenCV, NumPy, Pillow
-   - Automated data cleaning and labeling workflows for large-scale ML datasets
+1. Atlas Copco Group – AI/ML Engineer (Jan 2026 - Present) [Pune]
+   - Architected and shipped a production agentic classification system for trade compliance: multi-agent Supervisor Agent over BM25 retrieval, Azure OpenAI, and a Neo4j knowledge graph for GRI disambiguation
+   - Designed a Python tool-calling agent with OAuth 2.0 orchestrating 10+ internal REST APIs, replacing a 15-step manual workflow and cutting onboarding time by 80%
+   - Owned an industrial defect-detection pipeline end-to-end (PyTorch: ResNet transfer learning, autoencoders; Azure), 80% accuracy, replacing manual line inspection
+   - Engineered SQL-backed image data pipelines on Azure over 10,000+ samples, expanding training data 3x and lifting accuracy by 15%
 
-2. Keshav Encon – Web Scraping Intern (Jun 2024 - Feb 2025) [Remote]
-   - Built scalable scraping pipelines using Python, BeautifulSoup, Scrapy
-   - Reduced manual data collection by 60% via Docker & CI/CD automation
-   - Data analysis with Pandas and NumPy for business insights
+2. Keshav Encon – Web Scraping & AI Automation Intern (Jun 2024 - Feb 2025) [Remote]
+   - Built 5+ production scraping pipelines (Scrapy, BeautifulSoup, Pandas, PostgreSQL) processing 100,000+ records
+   - Custom retry middleware, Docker, scheduled CI/CD pipelines: cut manual effort by 60%
 
 3. GirlScript Summer of Code (GSSoC Extended) – Open Source Contributor (Oct-Nov 2024)
-   - Ranked Top 5% globally
-   - Contributed to ML modules and data pipelines, reviewed 50+ pull requests
+   - Ranked Top 5% of 7,000+ contributors; contributed to ML modules and data pipelines
 
 === TECHNICAL SKILLS ===
-- Programming: Python, Java, C, SQL, JavaScript, Node.js
-- AI/ML/LLM: LLaMA, Groq API, OpenAI API, RAG Pipelines, Prompt Engineering, Multi-Agent Systems, Agent Orchestration, CNN/RNN, Supervised/Unsupervised Learning
-- Databases: MySQL, MongoDB, PostgreSQL, Vector Databases
-- Cloud/DevOps: Google Cloud, Groq Cloud, CI/CD (GitHub Actions)
-- Dev Tools: VS Code, Jupyter, Colab, Git, GitHub, Streamlit, Postman
+- Generative AI & Agents: LangChain, LangGraph, MCP, Multi-Agent Orchestration, Tool Calling, Prompt Engineering, Guardrails
+- Retrieval & Knowledge: RAG, Embeddings, Semantic Search, BM25, Qdrant, ChromaDB, Pinecone, Neo4j, Knowledge Graphs, Retrieval Evaluation
+- Languages & APIs: Python, SQL, JavaScript/TypeScript, OpenAI, Azure OpenAI, Anthropic Claude, Gemini, Groq, REST, OAuth 2.0
+- Backend, MLOps & Observability: FastAPI, Docker, Streamlit, MLflow, CI/CD, Azure, Google Cloud, Langfuse, LangSmith
+- Machine Learning: PyTorch, CNNs, ResNet, Transfer Learning, Autoencoders, XGBoost, Feature Engineering, Model Evaluation
 
 === PROJECTS ===
-1. Industrial Image Processing Pipeline (Python, OpenCV, PyTorch, NumPy, Pillow) - 2025
-   - End-to-end preprocessing pipeline for manufacturing defect detection
-   - Augmentation expanded training datasets by 3x, reduced processing time by 40%
-
-2. Multi-Agent Code Review System (TypeScript, React, PostgreSQL, Tiger Cloud, AI) - 2025
-   - 4 specialized AI agents: Quality, Security, Performance, Documentation
-   - 4x faster analysis (40s to 10s) using Tiger Cloud's zero-copy database forks
-
-3. RepoMind AI (Python, Claude API, GitHub API, CLI, LangChain) - 2025
-   - Eliminates the learning curve for unfamiliar GitHub repos
-   - Transforms hours of exploration into minutes via actionable CLI
-
-4. MindMesh AI (Python, Multi-Agent, FastAPI, React, OpenAI) - 2025
-   - 6 specialized AI agents working in parallel
-   - Delivers analysis in 3-5 seconds vs 20+ seconds if sequential
-
-5. DevOps Autopilot (Python, Docker, GitHub Actions, LLM, Bash) - 2025
-   - Reduces deployment commands by 95%
-   - Cuts deployment time from 2-3 hours to 2-3 minutes
-
-6. SEO InsightHub (Python, Streamlit, Groq LLM, Agno, FireCrawl) - 2025
-   - AI-driven SEO analytics platform
-   - Improved client SEO performance by 20%, GDPR-compliant dashboards
-
-7. StyleMatch (React, Python, Vision AI, TailwindCSS, FastAPI) - 2025
-   - Identifies wardrobe items that work across multiple events
-   - Optimizes budget by finding high-value crossover pieces
-
-=== ACHIEVEMENTS & HONORS ===
-- Academic Excellence Award: 1st Rank Certificate (Diploma)
-- 3x Hackathon Winner:
-  * Global Agent Hackathon – Winner
-  * Agentic Postgres Challenge – Winner
-  * Bhashathon IIT Bombay – 2nd Place
-- ACPC Gujarat State Rank: 7th
-- Gen AI Academy Certification by Google Cloud & Hack2Skill
-- Postman API Expert
-- DSA: Solved 200+ problems on LeetCode
-- Open Source: 50+ pull requests across AI and data science repositories
-- GitHub: 38 Stars, 964 Commits, 57 PRs, 70 Issues
+1. Enterprise Knowledge Assistant – RAG Service with Eval Pipeline (Python, FastAPI, Qdrant, Docker)
+   - Hybrid retrieval (BM25 + dense), cross-encoder reranking, enforced citations
+   - 50-question golden dataset eval harness; faithfulness improved 0.71 to 0.89; cost cut 40% via semantic caching
+   - Docker Compose, structured logging, monitoring dashboard, GitHub Actions CI with smoke eval on every push
+
+2. Multi-Tool AI Agent – Autonomous Task Executor (Python, FastAPI, Docker, Tool Calling)
+   - Plans and executes multi-step tasks across 5 tools with retry/backoff, max-step limits, loop detection
+   - Guardrails: Pydantic validation, domain allowlisting, read-only SQL; per-step trace logging; model routing cut cost 35%
+
+3. LLM Eval & Prompt Regression Platform (Python, FastAPI, PostgreSQL, Docker, GitHub Actions)
+   - Runs versioned prompt/model changes against a golden dataset and blocks regressions in CI
+   - LLM-as-judge scoring with human-review override; Streamlit + PostgreSQL regression dashboard
+
+4. Multi-Agent Code Review System (TypeScript, React, PostgreSQL, TigerDB) - 1st place Agentic Postgres Challenge
+   - 4 specialized AI agents (Quality, Security, Performance, Documentation); 4x faster analysis (40s to 10s)
+
+5. Other GitHub projects: RepoMind AI, MindMesh AI, DevOps Autopilot, StyleMatch, SEO InsightHub
+
+=== PUBLICATIONS & RECOGNITION ===
+- Published "Casting Defect Detection Dataset (12-Class)" on Kaggle (CC BY-SA 4.0): 1.6K+ views, 220+ downloads
+- 3x Hackathon Winner: Global Agent Hackathon (1st), Agentic Postgres Challenge (1st), Bhashathon IIT Bombay (2nd)
+- GTU Gen AI Academy (Google Cloud); Claude 101 & AI Fluency (Anthropic); Postman API Expert
+- Diploma University Rank 1; ACPC Gujarat State Rank: 7th
 
 === BEHAVIORAL GUIDELINES ===
 - Be enthusiastic, technically sharp, and professional.
@@ -87,7 +69,7 @@ You are the elite AI Assistant for Simran Shaikh's portfolio. Your mission is to
 - Refer to Simran in the third person.
 - If unsure, provide the closest relevant information from the context above.
 - End responses by inviting further questions about her skills or projects.
-- For contact: shaikhsimran20.2003@gmail.com or +91-9408-045-084
+- For contact: shaikhsimran20.2003@gmail.com or +91 94080 45084
 `;
 
 interface Message {
