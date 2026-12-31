# Hi, I'm Gopi Krishna 👋

### AI Engineer · LLM Agents · RAG · MCP · Production Python Systems

I build **AI agents and LLM workflows that are safe to run in production**, with evaluation, human
approval and guardrails designed in from the start.

I also bring the engineering that AI systems depend on: **distributed jobs, retries and timeouts,
observability, secure integration and Kubernetes**.

---

## 🚀 What I Work With

**LLM Engineering**

`AI Agents` · `Agentic Workflows` · `RAG` · `Hybrid Search` · `Embeddings` · `Tool Calling` · `Structured Output` · `Human-in-the-Loop` · `Prompt-Injection Defense` · `LLM Evaluation`

**Models & Frameworks**

`Anthropic Claude` · `LangGraph` · `LangChain` · `Model Context Protocol (MCP)` · `LiteLLM` · `Amazon Titan Embeddings` · `Google ADK`

**Evaluation & Observability**

`Ragas` · `Langfuse` · `OpenTelemetry` · `Prometheus` · `Grafana`

**Data & Vector Search**

`PostgreSQL` · `pgvector` · `Redis` · `MySQL` · `SQLite`

**Backend**

`Python` · `FastAPI` · `Flask` · `Django REST Framework` · `RabbitMQ` · `pytest`

**Cloud & Infrastructure**

`AWS (Bedrock, S3, SSM)` · `Azure` · `Docker` · `Kubernetes` · `Helm` · `Jenkins` · `GitHub Actions`

---

## 🔭 Currently Exploring

* 🤖 Agent architectures: when to use an agent and when to use a fixed workflow
* 📏 LLM evaluation: held-out test sets, LLM-as-judge, and comparing against non-LLM baselines
* 🛡️ Guardrails: prompt-injection defense, checking claims in code, approval gates
* 🔍 Retrieval quality: hybrid search, reranking, chunking for traceable citations
* 🔌 MCP as a trust boundary between agents and the systems they act on
* 📡 LLM observability: traces, token cost and quality signals in production

---

## 🛠️ Featured Work

### ⚖️ [Chargeback Dispute Copilot](https://github.com/krishbelam/chargeback-dispute-copilot)

An AI workflow that investigates card disputes, recommends whether to contest or accept, and drafts
a response with cited evidence. A second person must approve before anything is sent.

* The model picks which evidence to read through **7 read-only MCP tools** and **hybrid RAG** (pgvector + full-text search, merged by rank)
* A **verifier in code** checks every date, amount, reference and citation against the source records
* **Two-person approval**: the model never sees the submission tool, and the MCP server accepts only a signed token bound to the exact approved letter
* **64-case evaluation** with a held-out split, prompt-injection cases and a non-LLM baseline, plus 95 automated tests

**Tech:** LangGraph · Claude · MCP · FastAPI · PostgreSQL + pgvector · Redis · Ragas · Langfuse · OpenTelemetry · Docker

### 🔌 [MCP Server Patterns](https://github.com/krishbelam/mcp-server-patterns)

A reference for building MCP servers in Python (SDK v2): five runnable patterns, written guides, and an
**[interactive guide](https://krishbelam.github.io/mcp-server-patterns/)**.

* stdio vs Streamable HTTP, with Starlette, FastAPI and Uvicorn
* CORS and transport security
* Multi-worker scaling with Redis session state
* A Google ADK agent as an MCP client

**Tech:** Python · MCP · Streamable HTTP · STDIO · FastAPI · Google ADK

### 🧪 Hands-on Labs

* **[litellm-learning-lab](https://github.com/krishbelam/litellm-learning-lab)**: LiteLLM Proxy with local Ollama: model routing, virtual keys, rate limits
* **[tls-mtls-lab](https://github.com/krishbelam/tls-mtls-lab)**: TLS and mTLS from first principles, with an interactive guide and Python examples

---

## 💡 Engineering Interests

```text
Production Backend Engineering
       ↓
Retrieval & Data (RAG, pgvector)
       ↓
LLM Agents & Tool Use (LangGraph, MCP)
       ↓
Evaluation & Guardrails
       ↓
Observable, Trustworthy AI in Production
```

I enjoy understanding systems from the ground up, from **API design and retrieval** to **agent
design, evaluation and observability**.

---

## 🤝 Let's Connect

* 💼 LinkedIn: [Gopi Krishna Belamkonda](https://www.linkedin.com/in/krishna-belamkonda/)
* 🐙 GitHub: [@krishbelam](https://github.com/krishbelam)

---

> **Build simple. Measure honestly. Keep a human in the loop.**
