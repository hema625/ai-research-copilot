# ai-research-copilot
# AI Research & Knowledge Copilot

An enterprise-grade **Agentic AI platform** that combines Retrieval-Augmented
Generation (RAG), LangGraph workflows, ReAct agents, planning, reflection,
multi-agent collaboration, multimodal document understanding, and production
observability to generate **grounded, cited research reports and answers**.

This repository is built as a **learning journey** — it grows from a basic RAG
system (Version 1) all the way up to a production-grade, multi-agent research
platform (Version 9). Each version is self-contained, runnable, and ships with
its own deep-dive **explanation document + interview questions**.

> **Current status:** Versions 1 (Basic RAG), 1.1 (+ RAGAS), 1.1.1 (+ advanced
> retrieval), 2 (LangGraph workflow), 3 (ReAct agent + tools), and 4 (Reflection
> agent) are implemented. Versions 5–9 are specified in this README and will be
> built incrementally.

---

## Overview

Most AI assistants answer questions from model knowledge alone. They hallucinate,
can't cite sources, can't use tools, and can't break big tasks into steps.

This system goes beyond simple chat by:

- **Retrieving** relevant knowledge from your documents
- **Searching** external sources
- **Using tools** (web search, calculator, retrievers, custom tools)
- **Planning** complex tasks
- **Reflecting** on answer quality and self-correcting
- **Coordinating** multiple specialized agents
- **Supporting** multimodal inputs (PDFs, images, diagrams)
- **Producing** cited and verifiable responses

The goal is to create a mini **"Deep Research"** platform.

### The problem with traditional chatbots

```
Question  →  LLM  →  Answer
```

Limitations: hallucinations, no source grounding, limited reasoning, no task
decomposition, no tool usage.

### What this project adds

```
Knowledge + Reasoning + Tools + Planning + Reflection + Agents
```

---

## The Learning Journey (9 Versions)

The project is intentionally layered. Each version introduces **one new core
concept** on top of the previous one. You can stop at any version and have a
working, demonstrable system.

| Version | Name | Core Concept Introduced | Key Tech |
|--------:|------|-------------------------|----------|
| **1** | **Basic RAG** | Embeddings, chunking, similarity search, retrieval | LangChain, FAISS |
| **1.1** | **Basic RAG + Evaluation** | Measuring RAG quality (faithfulness, relevancy, context precision/recall) | RAGAS |
| **1.1.1** | **Basic RAG + Advanced Retrieval** | Query rewriting, hybrid search (dense + BM25), RRF, cross-encoder re-ranking | BM25, cross-encoder |
| **2** | **LangGraph Workflow** | State machines: nodes, edges, conditional routing, context grading | LangGraph |
| **3** | **ReAct Agent** | Reason + Act loop, tool calling, observations | LangGraph, Tavily, tools |
| **4** | **Reflection Agent** | Self-critique, self-correction, quality assurance | LangGraph |
| **5** | Plan-and-Execute | Task decomposition, planning, execution pipelines | LangGraph |
| **6** | Router Agent | Intent classification, agent routing, specialization | LangGraph |
| **7** | Multi-Agent Team | Agent collaboration, supervisor pattern | LangGraph |
| **8** | Multimodal Copilot | Vision models, multimodal retrieval | Claude Vision |
| **9** | **Production Platform** | API, caching, persistence, observability, deployment | FastAPI, Redis, PostgreSQL, Docker, LangSmith |

> **Design rule:** Redis, Docker, structured logging, PostgreSQL, and full
> observability are deliberately **deferred to Version 9**. Versions 1–8 stay
> simple and local so you can focus on the AI concepts, not the infrastructure.

### Version-by-version

<details>
<summary><b>Version 1 — Basic RAG</b> (implemented)</summary>

```
Question → Retriever → LLM → Answer
```
- **Capabilities:** Upload PDFs, ask questions, get source-grounded answers.
- **Concepts:** Embeddings, Chunking, Similarity Search, Retrieval.
</details>

<details>
<summary><b>Version 1.1 — Basic RAG + RAGAS Evaluation</b> (implemented)</summary>

```
Question → Retriever → LLM → Answer
                              ↓
        RAGAS judge → faithfulness · answer relevancy ·
                      context precision · context recall
```
- **Adds:** an objective way to measure RAG quality, with the RAGAS judge wired
  to Claude + local embeddings (no OpenAI key needed).
- **Concepts:** LLM-as-judge evaluation, retrieval vs. generation metrics,
  reference-free vs. reference-based scoring.
</details>

<details>
<summary><b>Version 1.1.1 — Basic RAG + Advanced Retrieval</b> (implemented)</summary>

```
Question → query rewriting → hybrid search (dense FAISS + sparse BM25)
         → Reciprocal Rank Fusion → cross-encoder re-ranking → top_k
         → LLM → Answer (cited)   [+ RAGAS from v1.1]
```
- **Adds:** a stronger retriever — LLM query rewriting (recall), hybrid
  dense+BM25 search fused with RRF (coverage), and cross-encoder re-ranking
  (precision). Each stage toggles on/off so you can A/B test it with RAGAS.
- **Concepts:** recall vs. precision, bi-encoder vs. cross-encoder, Reciprocal
  Rank Fusion, ablation studies.
</details>

<details>
<summary><b>Version 2 — LangGraph Workflow</b> (implemented)</summary>

```
Question → retrieve → grade context ──relevant──→ generate → Answer
                            └── not relevant ────→ fallback ("I don't know")
```
- **Adds:** RAG as an explicit LangGraph state machine, with a context-grading
  node that lets the system refuse instead of hallucinating. Carries RAGAS over.
  `python -m app.main graph` prints the workflow as a Mermaid diagram.
- **Concepts:** StateGraph, Nodes, Edges, Conditional Routing, structured-output
  grading.
</details>

<details>
<summary><b>Version 3 — ReAct Agent</b> (implemented)</summary>

```
        ┌─ agent (LLM) ─┐  tool calls?  ┌─ tools ─┐
Question →              ├──────yes─────▶│         │→ observation ─┐
        └───────────────┘               └─────────┘               │
                ▲ ──────────────── loops back ─────────────────────┘
                │ no tool calls → Final Answer
```
- **Adds:** the LLM drives a Reason→Act→Observe loop, choosing tools itself.
  Tools: document_search, calculator, Tavily web_search. Carries RAGAS (context
  captured from doc-search calls). `python -m app.main graph` shows the loop.
- **Concepts:** Tool Selection, Agent Loops, Tool Calling, Observations,
  `add_messages` reducer.
</details>

<details>
<summary><b>Version 4 — Reflection Agent</b> (implemented)</summary>

```
Draft (V3 agent) → Critique → Revise → Critique → … → Final
                       └── approved / max revisions ──→ Final
```
- **Adds:** a self-critique loop around the V3 agent. A structured critic checks
  completeness, citations, hallucinations, and clarity; the answer is revised
  until approved or `MAX_REVISIONS` is hit. Carries RAGAS.
- **Concepts:** Reflection, Self-Correction, Quality Assurance, graph-in-a-graph.
</details>

<details>
<summary><b>Version 5 — Plan-and-Execute</b></summary>

```
Goal → Planner → Task List → Executor → Final Report
```
- **Concepts:** Task Decomposition, Planning, Execution Pipelines.
</details>

<details>
<summary><b>Version 6 — Router Agent</b></summary>

```
Question → Router → {Research | Coding | Document | Math} Agent
```
- **Concepts:** Intent Classification, Agent Routing, Specialization.
</details>

<details>
<summary><b>Version 7 — Multi-Agent Research Team</b></summary>

```
Supervisor
 ├── Research Agent   (collects information)
 ├── Writer Agent     (generates draft)
 ├── Fact Checker     (validates claims)
 └── Critic Agent     (improves final quality)
```
- **Concepts:** Agent Collaboration, Agent Communication, Supervisor Pattern.
</details>

<details>
<summary><b>Version 8 — Multimodal Research Copilot</b></summary>

```
{PDF | Screenshot | Diagram} → Vision Processing → Knowledge Extraction → RAG → Answer
```
- **Concepts:** Vision Models, Multimodal Retrieval, Image Understanding.
</details>

<details>
<summary><b>Version 9 — Production Platform</b></summary>

```
Client → FastAPI → LangGraph Runtime → Agents → Tools → Knowledge Sources
                                  ↓
                            Observability → Response
```
- **Adds:** Redis caching, PostgreSQL, Docker, structured logging, LangSmith
  tracing, evaluation pipelines.
- **Concepts:** Deployment, Monitoring, Scaling, Reliability.
</details>

---

## Technology Stack

| Layer | Technology | Introduced In |
|-------|------------|---------------|
| LLM | **Claude** (GPT / Gemini swappable) | V1 |
| Embeddings | HuggingFace `sentence-transformers` (local, free) | V1 |
| Vector Store | **FAISS** (Chroma swappable) | V1 |
| Orchestration | **LangChain** | V1 |
| Evaluation | **RAGAS** (judge = Claude + local embeddings) | V1.1 |
| Hybrid / Re-rank | **BM25** + cross-encoder (`ms-marco-MiniLM`) | V1.1.1 |
| Workflow Engine | **LangGraph** (StateGraph) | V2 ✅ |
| Web search tool | **Tavily** (`langchain-tavily`) | V3 ✅ |
| API | FastAPI | V9 |
| Database | PostgreSQL | V9 |
| Cache | Redis | V9 |
| Containerization | Docker | V9 |
| Observability | LangSmith | V9 |

> This project defaults to **Anthropic Claude** for generation and **local
> HuggingFace embeddings** (Anthropic has no embeddings API). Every version's
> `config.py` is written so you can swap providers with one or two lines.

---

## Repository Structure

```
ai-research-copilot/
├── README.md                 ← you are here (the master roadmap)
├── CLAUDE.md                 ← guidance for Claude Code / AI assistants
└── versions/
    ├── v1_basic_rag/         ← implemented
    │   ├── README.md         ← how to run V1
    │   ├── EXPLANATION.md    ← technical deep-dive + interview questions
    │   ├── requirements.txt
    │   ├── .env.example
    │   ├── app/
    │   │   ├── config.py     ← provider + settings (swap LLM here)
    │   │   ├── ingest.py     ← load → chunk → embed → index
    │   │   ├── rag.py        ← retrieve → prompt → generate (with citations)
    │   │   └── main.py       ← CLI: `ingest` and `ask`
    │   └── data/documents/   ← drop your PDFs here
    ├── v1.1_basic_rag/       ← implemented (V1 + RAGAS evaluation)
    │   ├── app/evaluate.py   ← run RAG → score with RAGAS
    │   ├── data/eval/qa.json ← evaluation questions + ground truth
    │   └── …                 ← same layout as V1, plus the `evaluate` command
    ├── v1.1.1_basic_rag_rerank/  ← implemented (V1.1 + advanced retrieval)
    │   ├── app/retrieval.py  ← query rewrite → hybrid (dense+BM25) → RRF → rerank
    │   └── …                 ← same layout as V1.1; retrieval is the upgrade
    ├── v2_langgraph_workflow/    ← implemented (RAG as a LangGraph state machine)
    │   ├── app/graph.py      ← StateGraph: retrieve → grade → generate/fallback
    │   └── …                 ← simple retrieval + RAGAS; control flow is the upgrade
    ├── v3_react_agent/           ← implemented (ReAct agent loop + tools)
    │   ├── app/tools.py      ← document_search, calculator, Tavily web_search
    │   ├── app/graph.py      ← the agent⇄tools loop (ToolNode + tools_condition)
    │   └── …                 ← carries RAGAS; the LLM picks tools at runtime
    ├── v4_reflection_agent/      ← implemented (self-critique loop)
    │   ├── app/agent.py      ← the V3 ReAct agent (now writes the draft)
    │   ├── app/graph.py      ← reflection: generate → critique → revise
    │   └── …                 ← structured critic; loops until approved
    ├── v5_plan_execute/         (coming next)
    ├── ...
    └── v9_production_platform/
```

Each version folder is **independent**: it has its own `requirements.txt`,
its own `README.md`, and its own `EXPLANATION.md`. Later versions reuse and
build on the code patterns of earlier ones.

---

## Quick Start (Version 1)

```bash
cd versions/v1_basic_rag

# 1. Create a virtual environment
python -m venv .venv && source .venv/bin/activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Configure your API key
cp .env.example .env
#   then edit .env and set ANTHROPIC_API_KEY=sk-ant-...

# 4. Add some PDFs
cp ~/some-paper.pdf data/documents/

# 5. Build the index, then ask questions
python -m app.main ingest
python -m app.main ask "What is this document about?"
```

Full details are in [`versions/v1_basic_rag/README.md`](versions/v1_basic_rag/README.md).

---

## What This Project Demonstrates

Embeddings · Vector Databases · LangGraph · ReAct · Reflection · Planning ·
Routing · Multi-Agent Systems · Tool Calling · Multimodal AI · Observability ·
Evaluation · Production AI Systems.

## Learning Outcomes

By working through the versions, you will understand:

- How RAG grounds answers in real documents
- How agents use tools
- How the ReAct loop works
- How reflection improves quality
- How planning agents decompose tasks
- How multiple agents collaborate
- How multimodal systems operate
- How production AI systems are designed

## Future Enhancements

MCP integration · Long-term memory · Knowledge-graph retrieval · Autonomous
research mode · Human-in-the-loop approvals · Multi-modal report generation ·
Voice interface.
