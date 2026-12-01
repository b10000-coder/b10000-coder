## Featured projects

**[ClaimLens](https://github.com/b10000-coder/ClaimLens)**
English/Turkish medical claim verifier. Hybrid retrieval with reranking (nDCG@10 0.899), a fine-tuned Qwen3.5-4B (F1 0.62 → 0.86), and calibrated confidence that routes unsure cases to human review.

**[Multi-Agent Retail Assistant](https://github.com/b10000-coder/Multi-Agent-Retail-Assistant)**
Retail copilot on Google ADK and Vertex AI. An orchestrator agent routes questions to BigQuery analytics (via MCP) through a semantic layer with a query-spec cache, and to RAG agents with citations, guardrails and LLM-as-judge evals. [Demo](https://youtu.be/l1SS0Xw8OfI)

**[YouTube Lyrics Agent](https://github.com/b10000-coder/youtube-lyric-ai-agent)**
AI pipeline that goes from a YouTube link to an artist's first album, collects the lyrics and analyzes them.

## Data and analytics work

- [mobile-game-analytics-architecture](https://github.com/b10000-coder/mobile-game-analytics-architecture): end-to-end data engineering, analytics and LiveOps diagnostics for mobile games
- [KPI-Forecasting-System-and-Analysis-Mobile-Games](https://github.com/b10000-coder/KPI-Forecasting-System-and-Analysis-Mobile-Games): soft-launch campaign analysis, LTV modeling and predictive ROAS
- [deep-autoencoder-anomaly-detection](https://github.com/b10000-coder/deep-autoencoder-anomaly-detection): autoencoder that flags unusual time-series signals
- [e-commerce-analytics](https://github.com/b10000-coder/e-commerce-analytics): dbt, star schema, SCD Type 2, Airflow, Looker Studio, GitHub Actions CI

## Stack

- **Agents & LLM apps:** LangGraph, Google ADK, MCP, tool calling, RAG, hybrid retrieval & reranking, guardrails, structured outputs
- **Evals & observability:** LLM-as-judge, retrieval metrics (nDCG), LangSmith, OpenTelemetry
- **Models & fine-tuning:** PyTorch, Hugging Face, SFT, LoRA/QLoRA, DPO, quantization, vLLM, Ollama
- **LLM platforms:** Vertex AI, AWS Bedrock, Azure AI, LiteLLM, OpenRouter
- **Vector search:** pgvector, embeddings
- **Backend:** Python (async), FastAPI, Flask, REST APIs, Celery, Redis, PostgreSQL, Java (Spring Boot), TypeScript
- **Data:** SQL, BigQuery, ClickHouse, Airflow, dbt
- **DevOps & cloud:** Docker, Kubernetes, CI/CD (GitHub Actions), Git, uv, GCP, Azure
- **Extra:** Unity, C#, Unity Editor tooling, Flutter, Swift, Firebase, GameAnalytics, Amplitude
