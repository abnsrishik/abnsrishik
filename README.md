# A.B.N.S Rishik

**B.Tech Artificial Intelligence · SRM Institute of Science and Technology, Ramapuram**
Chennai, India · [LinkedIn](https://www.linkedin.com/in/abnsrishik) · [Portfolio](https://portfolio-inky-five-79.vercel.app/) · rishikcr72401@gmail.com

---

## About

Second-year AI student who builds and ships — not just learns.

I'm focused on the full stack of intelligence: agentic AI systems that can reason and act, LLM pipelines that run in production, and automation tools that solve real problems. My approach is simple — start building early, break things, improve iteratively, and keep everything public.

Currently deepening my work in **LangChain, LangGraph, RAG architectures, and ML fundamentals**, with a focus on deployable AI systems. Open to internship opportunities in **Data Science, ML Engineering, and Generative AI**.

---

## Featured Projects

### 🎓 Assignment Evaluator · [Live](https://assigneval.onrender.com) · [Repo](https://github.com/abnsrishik/assignment-evaluator)

AI-powered assignment grading pipeline for handwritten PDFs and photos.

- **Vision OCR** — Llama 4 Scout extracts text from handwritten student submissions
- **Rubric-grounded scoring** — Llama 3.3 70B evaluates answers against the rubric at `temperature=0` for consistency
- **Structured output** — returns JSON: marks per question, correct content, missing content, feedback paragraph
- **Teacher review loop** — teacher approves or overrides any score before finalisation

No keyword matching. Supports partial credit based only on what is actually written.

`Python` `Llama 4 Scout` `Llama 3.3 70B` `Vision OCR` `Multi-model Pipeline` `Flask` `SQLite` `Render`

---

### ⚡ FinPilot · [Repo](https://github.com/abnsrishik/finpilot)

AI content pipeline for finance creators — cuts weekly content production from 5–8 hours to ~1 minute.

- **Voice analysis** — extracts your writing style: opening patterns, paragraph rhythm, transitions
- **Research** — 3 targeted web searches via Tavily API, deduplicated
- **Angle selection** — LLM picks the best content angle from research + your voice profile
- **Multi-format output** — newsletter, LinkedIn post, Twitter thread, and email copy in one run

Cost: ~$0.02/run on Groq's free tier.

`Python` `Streamlit` `Groq API` `Llama 3.3 70B` `Tavily API` `Streamlit Cloud`

---

### 🤖 Multi-Tool Agentic Chatbot · [Repo](https://github.com/abnsrishik/multi-tool-agentic-chatbot)

LangGraph-powered AI agent that autonomously routes queries across arXiv, Wikipedia, and live web search — picking the right source based on query intent and synthesising a unified response.

`Python` `LangGraph` `LangChain` `Groq` `arXiv` `Wikipedia` `Tavily`

---

### 📡 LinkedIn Autopost · [Repo](https://github.com/abnsrishik/linkedin_autopost)

Telegram-controlled LinkedIn autoposter — researches AI topics via Groq, drafts posts, waits for human approval via Telegram bot, then publishes to LinkedIn automatically.

`Python` `n8n` `Groq` `Telegram Bot API` `LinkedIn API`

---

### 📊 Reliability Analytics Dashboard · [Live](https://reliability-analytics-dashboard-main-yvgqnfehn.vercel.app) · [Repo](https://github.com/abnsrishik/reliability-analytics-dashboard)

Full-stack vendor reliability monitoring platform — **Runner-Up, AI Hackathon-1**.

- RBAC with separate admin and vendor dashboards
- Reliability scoring: Completed Orders / Total Orders × 100
- Recharts analytics: complaint trends, delivery insights, regional breakdown
- CSV import/export and vendor benchmarking

`React` `Tailwind CSS` `Node.js` `Express.js` `Recharts` `REST APIs`

---

### 🧠 Generative AI & Agentic RAG Workflows · [Repo](https://github.com/abnsrishik)

Hands-on LangChain and LangGraph implementations across multiple RAG architectures and agentic workflow patterns:

| Pattern | What it does |
|---|---|
| Agentic RAG | Vector retrieval + retriever tools + document grading + query rewriting |
| Corrective RAG (CRAG) | Relevance grading + corrective web search via Tavily |
| Adaptive RAG | Query routing between web search and vectorstore + hallucination + answer grading |
| Prompt chaining | LangGraph state graphs + conditional logic + iterative refinement |
| Parallelization | Independent LLM tasks + downstream aggregation |
| Orchestrator-worker | Dynamic task decomposition using LangGraph `Send` |
| Evaluator-optimizer | One LLM generates, another evaluates and feeds back corrections |
| Streaming | `stream()`, `astream()`, `astream_events()` + checkpointed state via thread IDs |

`Python` `LangChain` `LangGraph` `FAISS` `HuggingFace Embeddings` `Sentence Transformers` `Tavily` `Pydantic` `Groq`

---

### 🤖 ShadowFox Internship — ML Projects · [Repo](https://github.com/abnsrishik/shadowfox)

Three end-to-end ML projects from a structured AI/ML internship (Exceptional Performance award):

| Project | What it does | Stack |
|---|---|---|
| Image Classifier | CNN trained on CIFAR-10 for 10-class image classification | TensorFlow, Keras |
| Car Price Predictor | Random Forest regression with feature engineering + RMSE evaluation | Scikit-learn |
| Trigram Language Model | Interpolated n-gram LM built from scratch | Python, NLP |

---

### 📈 Automation & API Projects

| Project | What it does |
|---|---|
| [Stock News Alert](https://github.com/abnsrishik/stock-news-alert-python) | Monitors Alpha Vantage price movement, sends WhatsApp alerts with top news via Twilio — scheduled with GitHub Actions |
| Workout Tracker | Natural-language exercise logging using Nutritionix NLP API + Sheety API + Google Sheets |
| Rain Alert | OpenWeatherMap forecasts → scheduled WhatsApp notifications |
| Birthday Emailer | Automates personalised birthday emails from CSV data using Gmail SMTP |

---

## Skills

| Area | Stack |
|---|---|
| Languages | Python, JavaScript, SQL |
| ML / Deep Learning | TensorFlow, Keras, Scikit-learn, CNNs, Random Forest, Regression, NLP |
| Generative AI / LLMs | Llama 3.3 70B, Llama 4 Scout, Groq API, Hugging Face, Prompt Engineering, Vision OCR |
| RAG / Agentic AI | LangChain, LangGraph, FAISS, Sentence Transformers, Agentic RAG, CRAG, Adaptive RAG, Tool Calling, Streaming, Checkpointing |
| Full-Stack | React, Node.js, Express.js, Flask, FastAPI, Tailwind CSS, Streamlit |
| Automation | GitHub Actions, n8n, Twilio, REST APIs, Google Sheets API, SMTP |
| Tools | Git, GitHub, Render, Vercel, Jupyter, Pandas, NumPy, BeautifulSoup, Selenium |

---

## Certifications & Awards

| Award | Issuer | Note | Year |
|---|---|---|---|
| Python for Data Science — **Elite+** | NPTEL · IIT Madras | Top 2% of 16,401 candidates · 75% score | 2026 |
| AI Hackathon-1 — **Runner-Up** | ParaNode Technologies | Full-stack analytics platform | 2026 |
| AI/ML Internship — **Exceptional Performance** | ShadowFox | 3 ML projects in 30-day sprint | 2026 |
| Prompt Engineering Workshop | ParaNode Technologies | | 2026 |
| Getting Started with AI | IBM | | 2026 |

---

## Currently

- Building and shipping agentic AI tools with LangChain / LangGraph
- Deepening SQL for data science roles
- **16+ projects shipped** — all public, all documented
- **Actively seeking internships** in Data Science, ML Engineering, and Generative AI

---

## Connect

📧 rishikcr72401@gmail.com · 🔗 [linkedin.com/in/abnsrishik](https://www.linkedin.com/in/abnsrishik) · 🌐 [portfolio](https://portfolio-inky-five-79.vercel.app/) · 📍 Chennai, India
