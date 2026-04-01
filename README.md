# 🧠 RAG Variants — Complete Guide & Comparison

> A comprehensive overview of all major Retrieval-Augmented Generation (RAG) architectures and techniques, from basic to state-of-the-art.

---

## 📚 Table of Contents

- [What is RAG?](#what-is-rag)
- [RAG Family Map](#rag-family-map)
- [Variants](#variants)
  - [Naive RAG](#1--naive-rag)
  - [Corrective RAG](#2--corrective-rag-c-rag)
  - [Adaptive RAG](#3--adaptive-rag)
  - [Self RAG](#4--self-rag)
  - [HyDE](#5--hyde-hypothetical-document-embeddings)
  - [RAG Fusion](#6--rag-fusion)
  - [FLARE](#7--flare)
  - [Parent Document Retriever](#8--parent-document-retriever-rag)
  - [Graph RAG](#9--graph-rag)
  - [Modular RAG](#10--modular-rag)
  - [Autonomous RAG](#11--autonomous-rag)
  - [Agentic RAG](#12--agentic-rag)
  - [Multi-Agent RAG](#13--multi-agent-rag-supervisor)
  - [Speculative RAG](#14--speculative-rag)
- [Full Comparison Table](#full-comparison-table)
- [How to Choose](#how-to-choose)

---

## What is RAG?

**Retrieval-Augmented Generation (RAG)** is a technique that enhances LLM responses by retrieving relevant external knowledge before generating an answer.
```
Standard LLM:   Question → LLM → Answer
                (limited to training data)

RAG:            Question → Retrieve Docs → LLM + Docs → Answer
                (grounded in external knowledge)
```

### Why RAG?
- ✅ Reduces hallucinations
- ✅ Keeps answers up to date
- ✅ Grounds responses in real documents
- ✅ No need to retrain the model

---

## RAG Family Map
```
RAG Variants
│
├── 🟢 Basic
│     └── Naive RAG
│
├── 🟡 Quality-Focused
│     ├── Corrective RAG (C-RAG)       → fixes bad retrieval
│     └── Self-RAG                     → self-critiques output
│
├── 🟠 Retrieval-Enhancement
│     ├── HyDE                         → hypothetical doc embeddings
│     ├── RAG Fusion                   → multi-query + rank fusion
│     ├── FLARE                        → mid-generation retrieval
│     └── Parent Document Retriever    → two-level chunking
│
├── 🔵 Routing & Adaptation
│     ├── Adaptive RAG                 → routes by query complexity
│     └── Modular RAG                  → swappable pipeline modules
│
├── 🟣 Knowledge Structure
│     └── Graph RAG                    → knowledge graph retrieval
│
└── 🔴 Agentic
      ├── Autonomous RAG               → single agent loop
      ├── Agentic RAG                  → agent with multiple tools
      ├── Multi-Agent RAG              → supervisor + specialist agents
      └── Speculative RAG              → draft → verify pattern
```

---

## Variants

---

### 1 — Naive RAG

**The baseline.** Retrieve the top-k most similar documents and pass them to the LLM.
```
Question → Embed Query → Vector Search → Top-K Docs → LLM → Answer
```

| | |
|---|---|
| ✅ Pros | Simple, fast, easy to implement |
| ❌ Cons | No quality check, can hallucinate from bad docs |
| 🎯 Best For | Simple Q&A over clean, reliable knowledge bases |

---

### 2 — Corrective RAG (C-RAG)

**Adds a correction layer** that evaluates retrieval quality and routes accordingly.
```mermaid
flowchart TD
    A([User Query]) --> B[Retrieve from KB]
    B --> C[Evaluate Doc Relevance]
    C -->|CORRECT| D[Use Retrieved Docs]
    C -->|INCORRECT| E[Web Search]
    C -->|AMBIGUOUS| F[KB Docs + Web Search]
    D --> G[Refine Context]
    E --> G
    F --> G
    G --> H([Final Answer])
```

| Verdict | Meaning | Action |
|---|---|---|
| ✅ CORRECT | KB has the answer | Use retrieved docs |
| ❌ INCORRECT | KB has nothing relevant | Fall back to web search |
| ⚠️ AMBIGUOUS | Partial match in KB | Combine KB + web search |

| | |
|---|---|
| ✅ Pros | Handles knowledge gaps gracefully |
| ❌ Cons | Extra LLM call for evaluation adds latency |
| 🎯 Best For | KBs that may have incomplete or outdated information |

---

### 3 — Adaptive RAG

**Routes queries** to the most appropriate retrieval pipeline based on complexity.
```mermaid
flowchart TD
    A([User Query]) --> B[Complexity Classifier]
    B -->|Simple| C[No Retrieval\nDirect LLM Answer]
    B -->|Moderate| D[Single-step Retrieval\nKB → Generate]
    B -->|Complex| E[Multi-step Iterative Retrieval]
    E --> E1[Retrieve] --> E2[Analyze] --> E3[Refine Query] --> E4[Retrieve Again]
    E4 --> E5{Sufficient?}
    E5 -->|No| E3
    E5 -->|Yes| F
    C --> F([Final Answer])
    D --> F
```

| Complexity | Pipeline | Example |
|---|---|---|
| Simple | Direct LLM answer | "What is a transformer?" |
| Moderate | Single retrieval | "Summarize our Q3 report" |
| Complex | Multi-step retrieval | "Compare our strategy vs industry trends" |

| | |
|---|---|
| ✅ Pros | Efficient — doesn't over-retrieve for simple questions |
| ❌ Cons | Classifier can misroute edge cases |
| 🎯 Best For | Systems with mixed simple and complex queries |

---

### 4 — Self-RAG

**The model critiques its own output** using special reflection tokens baked in via fine-tuning.
```
Question → Retrieve? → [Retrieve] token → Retrieve Docs
                     → [No Retrieve] token → Answer Directly

After generation:
  → [Supported] token    → answer is grounded ✅
  → [Not Supported] token → re-retrieve and regenerate ❌
```

| Token | Meaning |
|---|---|
| `[Retrieve]` | Retrieval is needed |
| `[No Retrieve]` | Answer directly |
| `[Relevant]` | Doc is relevant |
| `[Irrelevant]` | Doc is not relevant |
| `[Supported]` | Answer is grounded |
| `[Not Supported]` | Answer is hallucinated |

| | |
|---|---|
| ✅ Pros | Best hallucination reduction, self-contained |
| ❌ Cons | Requires fine-tuning, not plug-and-play |
| 🎯 Best For | High-stakes applications where accuracy is critical |

---

### 5 — HyDE (Hypothetical Document Embeddings)

**Generates a hypothetical answer first**, then uses it as the search query.
```
Standard RAG:   Query Embedding → Search → Docs
HyDE:           Query → LLM generates hypothetical answer
                      → Embed hypothetical answer
                      → Search → Real Docs → Generate
```

> 💡 A hypothetical answer is closer in embedding space to real relevant documents than the raw question is.

| | |
|---|---|
| ✅ Pros | Better retrieval for vague or short queries |
| ❌ Cons | Extra LLM call, hypothetical answer can mislead |
| 🎯 Best For | Weak or ambiguous query embeddings |

---

### 6 — RAG Fusion

**Generates multiple query variations**, retrieves for each, then fuses results.
```
Original Query
      │
      ▼
LLM generates 4 query variations
      │
  ┌───┴───┐
  │  Query variations  │
  └───┬───┘
      │
┌─────┼─────┐
▼     ▼     ▼
Search Search Search  (per variation)
      │
      ▼
Reciprocal Rank Fusion (RRF)
      │
      ▼
Merged & Re-ranked Results
      │
      ▼
Generate Answer
```

| | |
|---|---|
| ✅ Pros | Catches docs missed by a single query wording |
| ❌ Cons | Multiple retrieval calls, higher latency and cost |
| 🎯 Best For | Ambiguous or multi-faceted questions |

---

### 7 — FLARE (Forward-Looking Active Retrieval)

**Retrieves mid-generation** — pauses whenever the model becomes uncertain.
```
Generate token by token...

"The capital of France is Paris, which has a population of..."
                                                    ↑
                                            Uncertainty detected!
                                                    │
                                            Pause & Retrieve
                                                    │
                                    "Paris population 2024" → fetch docs
                                                    │
                                            Continue generation
                                            with new context
```

| | |
|---|---|
| ✅ Pros | Most accurate for long-form generation |
| ❌ Cons | Complex to implement, slow due to mid-generation pauses |
| 🎯 Best For | Long-form content generation requiring high factual accuracy |

---

### 8 — Parent Document Retriever RAG

**Two-level chunking** — small chunks for search, large chunks for context.
```
Document ingestion:
  Full Doc → Split into large Parent Chunks
           → Split each parent into small Child Chunks
           → Store child embeddings in vector DB
           → Store parent chunks separately

At retrieval:
  Query → Search child chunks (precise match)
        → Return parent chunk (rich context)
```

| | Small Chunks | Large Chunks |
|---|---|---|
| Used for | Semantic search | LLM context |
| Size | ~200 tokens | ~800-1500 tokens |
| Stored in | Vector DB | Document store |

| | |
|---|---|
| ✅ Pros | Balances retrieval precision with generation context |
| ❌ Cons | More complex ingestion pipeline |
| 🎯 Best For | Long documents where precision and context both matter |

---

### 9 — Graph RAG

**Builds a Knowledge Graph** from documents and retrieves by traversing entity relationships.
```
Documents → Extract Entities & Relations → Knowledge Graph

       [Tesla] ──founded_by──> [Elon Musk]
          │                         │
     makes_car               also_founded
          │                         │
       [Model S]              [SpaceX] ──operates──> [Starlink]

Query: "What companies did Elon Musk found?"
  → Traverse graph from [Elon Musk] node
  → Return connected entities + relationships
  → Generate answer
```

| | |
|---|---|
| ✅ Pros | Excellent for entity-rich, relationship-heavy documents |
| ❌ Cons | Complex graph construction, expensive |
| 🎯 Best For | Legal, medical, scientific, financial documents |

---

### 10 — Modular RAG

**Treats every pipeline component as a swappable module.** Compose your own RAG pipeline.
```
Available Modules:
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ Retriever│ │Reranker  │ │ Filter   │ │Generator │
│ - FAISS  │ │ - Cross  │ │ - LLM    │ │ - GPT-4  │
│ - BM25   │ │  encoder │ │  judge   │ │ - Claude │
│ - Graph  │ │ - Cohere │ │ - score  │ │ - Llama  │
└──────────┘ └──────────┘ └──────────┘ └──────────┘

You compose:  Retriever → Reranker → Filter → Generator
```

| | |
|---|---|
| ✅ Pros | Maximum flexibility, mix and match components |
| ❌ Cons | More engineering overhead |
| 🎯 Best For | Teams building custom, production-grade RAG systems |

---

### 11 — Autonomous RAG

**A single agent loop** that autonomously decides when and what to retrieve.
```mermaid
flowchart TD
    A([User Query]) --> B[Agent reasons about query]
    B --> C{Need to retrieve?}
    C -->|Yes| D[Retrieve from KB]
    C -->|No| G
    D --> E[Analyze results]
    E --> F{Sufficient context?}
    F -->|No| B
    F -->|Yes| G([Generate Final Answer])
```

| | |
|---|---|
| ✅ Pros | Most flexible single-agent approach |
| ❌ Cons | Can loop excessively, hard to control |
| 🎯 Best For | Dynamic, multi-step research tasks |

---

### 12 — Agentic RAG

Like Autonomous RAG but the retriever itself is an **agent with multiple tools**.
```
Agent Tools:
  - 🔍 Vector DB search
  - 🌐 Web search
  - 🗄️  SQL database query
  - 📊 API calls
  - 💻 Code execution
```

| | |
|---|---|
| ✅ Pros | Can retrieve from any source, not just vector DBs |
| ❌ Cons | Complex tool management, higher cost |
| 🎯 Best For | Multi-source retrieval across heterogeneous data |

---

### 13 — Multi-Agent RAG (Supervisor)

**Multiple specialized agents** coordinated by a Supervisor orchestrator.
```mermaid
flowchart TD
    A([User Query]) --> B[Supervisor Agent\nOrchestrator]
    B --> C[Retriever Agent\nVector DB Search]
    B --> D[Web Search Agent\nLive Data]
    B --> E[SQL Agent\nStructured Data]
    B --> F[Summarizer Agent\nCondense Docs]
    C --> G[Supervisor\nSynthesizes Results]
    D --> G
    E --> G
    F --> G
    G --> H[Critic Agent\nHallucination Check]
    H --> I([Final Answer])
```

**Supervisor Patterns:**
```
Pattern 1 — Centralized:
Supervisor → Agent A → Supervisor → Agent B → Supervisor → Answer

Pattern 2 — Hierarchical:
Top Supervisor
├── Research Sub-Supervisor
│     ├── Retriever Agent
│     └── Web Search Agent
└── Analysis Sub-Supervisor
      ├── Summarizer Agent
      └── Critic Agent
```

| | |
|---|---|
| ✅ Pros | Most powerful, parallelism, specialization |
| ❌ Cons | Most complex, expensive, hard to debug |
| 🎯 Best For | Complex multi-domain enterprise tasks |

---

### 14 — Speculative RAG

**Draft-then-verify** approach using a small and large model.
```
Query → Small/Fast Model → Draft Answer
                               │
                               ▼
                    Large Model verifies draft
                    using retrieved context
                               │
                               ▼
                         Final Answer
```

| | |
|---|---|
| ✅ Pros | Faster and cheaper than using large model alone |
| ❌ Cons | Two models needed, draft can mislead verifier |
| 🎯 Best For | Cost and latency-sensitive production systems |

---

## Full Comparison Table

| Variant | Quality Check | Web Fallback | Multi-step | Self-critique | Agents | Fine-tune Needed | Complexity |
|---|---|---|---|---|---|---|---|
| Naive RAG | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ⭐ |
| Corrective RAG | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ | ⭐⭐ |
| Adaptive RAG | ⚠️ | ❌ | ✅ | ❌ | ❌ | ⚠️ Optional | ⭐⭐ |
| Self-RAG | ✅ | ❌ | ❌ | ✅ | ❌ | ✅ | ⭐⭐⭐ |
| HyDE | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ⭐ |
| RAG Fusion | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ⭐⭐ |
| FLARE | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ⭐⭐⭐ |
| Parent Doc Retriever | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ⭐⭐ |
| Graph RAG | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ⭐⭐⭐ |
| Modular RAG | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ⚠️ | ❌ | ⭐⭐⭐ |
| Autonomous RAG | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ⭐⭐⭐ |
| Agentic RAG | ✅ | ✅ | ✅ | ❌ | ✅ | ❌ | ⭐⭐⭐ |
| Multi-Agent RAG | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ⭐⭐⭐⭐ |
| Speculative RAG | ✅ | ❌ | ❌ | ✅ | ❌ | ❌ | ⭐⭐ |

---

## How to Choose: [Please Check This Link](DECISION_FRAMEWORK.md)
```

In this repo we have gone through some of the more advanced architecture as examples. But given a particular srchitecture, once finalized, can be very easily replicated using LangGraph.