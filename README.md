## Hi, I'm Lokesh 👋

Software Engineer at interface.ai in the San Francisco Bay Area, building voice and chat AI for credit unions. MS Data Science from Indiana University Bloomington, graduated May 2026. I build ML systems, data pipelines, and backend services. Most of my recent work is around voice AI, retrieval systems, and getting models into production instead of leaving them in notebooks.

Published in IEEE CONIT 2023 on ML based XSS vulnerability detection.

[Portfolio](https://lokesh1566.github.io/lokeshreddyelluri.github.io/) · [LinkedIn](https://www.linkedin.com/in/lokesh-reddy-elluri-a77a7b201) · [Email](mailto:redfylokesh@gmail.com)

---

### What I'm working on

- **[Sableau](https://github.com/Lokesh1566/sableau/tree/main-2)** · Browser automation that compiles LLM discovery runs into deterministic, zero LLM replay artifacts. Cross tenant reuse through control alias overlays, plus a capability API with a dashboard and chat endpoint.
- **[Wove](https://github.com/Lokesh1566/wove)** · AI stylist that builds outfits from the clothes you already own. Zero shot CLIP tagging, in browser color analysis, occasion aware outfit scoring. Static frontend plus an optional FastAPI service.
- **[NYC Taxi Data Pipeline](https://github.com/Lokesh1566/nyc-taxi-pipeline)** · End to end pipeline over 3.3M trip records. PySpark structured streaming, medallion architecture, Airflow orchestration, Great Expectations validation, Snowflake warehouse, Streamlit dashboard.
- **[RAG Document Q&A System](https://github.com/Lokesh1566/doc-qa-rag)** · Ask questions about your documents and get answers with citations. Semantic chunking, BGE embeddings, FAISS HNSW index, cross encoder reranking, and an evaluation harness for retrieval quality.
- **[Secure Financial Transactions](https://github.com/Lokesh1566/Secure-Financial-Transaction-System)** · Hybrid encryption using AES-256-GCM for data and RSA-2048 for key exchange, with digital signatures for tamper detection. Validated across 10,000 transactions.
- **[XSS Vulnerability Detector](https://github.com/Lokesh1566/Real-time-XSS-Vulnerability-Detection)** · Feature based ML classifier for real time cross site scripting detection. Published in IEEE CONIT 2023.
- **[Customer Churn Predictor](https://github.com/Lokesh1566/churn-predictor)** · Gradient boosted classifier with SHAP attributions, served through FastAPI with a Streamlit dashboard. Dockerized.

---

### Tech I use

**Languages**
TypeScript, Python, SQL, JavaScript

**Voice AI**
Twilio, SIP, Deepgram, ElevenLabs, Cartesia, Speechmatics, speech-to-text, text-to-speech

**Machine Learning**
PyTorch, scikit-learn, XGBoost, Hugging Face Transformers, SHAP, cross validation, hyperparameter tuning

**NLP and LLMs**
BERT and DistilBERT fine tuning, RAG, LangChain, FAISS, sentence embeddings, reranking, prompt engineering, MCP

**Backend**
Node.js, Fastify, WebSockets, FastAPI, Django, REST APIs, PostgreSQL, Redis, Temporal, query optimization, Vitest, pytest, Streamlit

**Data and Infrastructure**
Pandas, NumPy, PySpark, Airflow, Snowflake, Great Expectations, ETL, Docker, Kubernetes, Helm, Git, Linux, CI/CD, AWS

**Working knowledge**
Java, MLflow, Kafka

---

### Experience

**Software Engineer I** · interface.ai, San Francisco Bay Area · Sep 2026 to present

Working on the voice and chat AI platform behind conversational banking for credit unions, across backend services, client launches, and production support. Took ownership of the voice platform in November 2026.

- Led Spanish support for voice calls, including language detection, routing, and on-request switching
- Shipped voice input for an employee AI assistant in English and Spanish
- Built most of a QA platform for test calls, call replay, and automatic scoring, now in pilot with 50+ clients and usable by AI agents through MCP
- Built evidence checks so AI coding agents can only pass a ticket with proof from a real build and test session

**Data Scientist Intern** · Vidal Health, Bengaluru · Feb 2024 to Apr 2024

Built and shipped an intent classifier for member support queries, around 5,000 a month. Started with TF-IDF and logistic regression, then moved to a fine tuned DistilBERT once the baseline stopped improving on multi intent messages. Ran at sub 200ms p95 and deflected 15% of L1 tickets. Caught two low volume intents sitting under 0.40 F1 that overall accuracy was hiding, switched model selection to macro F1, and took it from 0.71 to 0.86.

**Software Engineer Intern** · Team Lease, Bengaluru · May 2023 to Jun 2023

Built an ATS integrated recruitment platform in Django, PostgreSQL, and JavaScript for 500+ concurrent applicants. Recruiter search was slow under load, so I read the query plan, found a sequential scan behind a non sargable filter, and cut p99 read latency 35% with a composite index and a rewritten predicate. Also shipped REST services and analytics dashboards on materialized views, which brought time to hire down 10%.

---

### Education

**Indiana University Bloomington** · MS Data Science · Aug 2024 to May 2026 · GPA 3.77/4.0

Applied Machine Learning, Data Mining, Big Data Management, Advanced Databases, Applied Algorithms, Statistics

**Vellore Institute of Technology** · BTech Computer Science, Bioinformatics · Sep 2020 to May 2024 · GPA 8.14/10

Data Structures and Algorithms, Object Oriented Programming, Database Management Systems, Software Engineering, Statistical Analysis

---

Always happy to talk about ML systems, retrieval, and getting models into production. Feel free to reach out.
