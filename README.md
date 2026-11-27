
# Enterprise Agentic AI Knowledge Retrieval Assistant

A production-oriented, agentic Retrieval-Augmented Generation (RAG) system built with **LangGraph, FastAPI, Qdrant Cloud, and Gemini Embeddings**. Designed to distinguish reliable technical documentation from irrelevant or noisy information through history-aware planning, hybrid retrieval, semantic reranking, and AI safety guardrails.

The system combines multi-step agentic reasoning, secure LLM orchestration, and enterprise-grade observability to deliver context-grounded answers from complex technical knowledge bases.

## Key Features

- **Agentic Intelligence:** LangGraph-powered cyclic workflows with multi-step planning, conditional routing, and conversation memory.
- **AI Safety & Guardrails:** NVIDIA NeMo Guardrails filters off-topic queries, jailbreak attempts, and prompt injection before retrieval, with output safety checks.
- **LLM Gateway:** Portkey manages LLM requests with primary and fallback Groq API key routing.
- **Hybrid Enterprise Retrieval:** Qdrant Cloud vector search combined with FlashRank semantic reranking to prioritize relevant technical documentation.
- **Gemini Embeddings:** Google `gemini-embedding-2-preview` with 3072-dimensional embeddings for semantic document representation.
- **Local Document Ingestion:** Processes PDF, HTML, TXT, DOCX, and PPTX documents locally without relying on external OCR services.
- **Conversation Memory:** LangGraph MemorySaver maintains conversational context across interactions.
- **Observability:** Nested execution traces using Pydantic Logfire and LangSmith across agent nodes and application workflows.
- **Evaluation Suite:** RAGAS-based evaluation covering six metrics, complemented by custom Tool Correctness evaluation using Jaccard similarity.
- **Interactive Interfaces:** Streamlit chat application with reasoning-step transparency and a dedicated evaluation dashboard.

## System Architecture

```mermaid
flowchart TD
    A[User] --> B[Streamlit UI]
    B --> C[FastAPI /query]

    C --> D{NeMo Guardrails}
    D -->|Blocked| B
    D -->|Passed| E[LangGraph Workflow]

    E --> F{Planner Node}

    F -->|Conversational| G[Responder Node]
    F -->|Technical Query| H[Retriever Node]

    H --> I[Qdrant Cloud]
    I --> J[FlashRank Reranker]
    J --> G

    G --> K[Portkey LLM Gateway]
    K --> L[Groq Llama 3.3 70B]

    L --> M[Response + Sources]
    M --> N[Output Guardrails]
    N --> B

    G -.-> O[(LangGraph MemorySaver)]
    O -.-> F
```

## Agentic Workflow

### 1. Input Validation & Guardrails

Incoming queries pass through NVIDIA NeMo Guardrails before entering the retrieval workflow.

The guardrails layer filters:
- Off-topic queries.
- Jailbreak attempts.
- Prompt injection attempts.
- Unsafe or inappropriate inputs.

Output checks provide an additional safety layer before responses are returned.

### 2. History-Aware Planning

The LangGraph Planner Node determines the appropriate execution path based on the user's query and conversation context.

- **Conversational queries:** Routed directly to the Responder Node.
- **Technical queries:** Routed to the Retriever Node for knowledge-grounded retrieval.

LangGraph MemorySaver maintains conversation state to support context-aware interactions.

### 3. Enterprise Document Retrieval

The Retriever Node searches the indexed knowledge base using Gemini embeddings and Qdrant Cloud.

The system is designed to distinguish relevant technical documentation (True Data) from irrelevant or noisy content.

### 4. Semantic Reranking

Retrieved candidates are passed through FlashRank, a locally executed reranking component.

It reorders retrieved documents according to their relevance to the original query, helping prioritize useful technical context before generation.

### 5. Context-Grounded Response Generation

The Responder Node uses retrieved context and conversation history to construct responses.

LLM requests are routed through Portkey, with Groq's Llama 3.3 70B serving as the primary reasoning engine and fallback API key routing for resilience.

### 6. Response Delivery & Memory

The generated response passes through output guardrails and is returned to the Streamlit interface.

Conversation state is maintained through LangGraph MemorySaver.

## Project Structure

```text
├── app/
│   ├── agents/
│   │   └── nodes/
│   │       ├── planner.py
│   │       ├── retriever.py
│   │       └── responder.py
│   │
│   ├── gateway/
│   │   └── # Portkey LLM gateway and fallback routing
│   │
│   ├── guardrails/
│   │   └── # NeMo Guardrails input/output filtering
│   │
│   ├── ingestion/
│   │   ├── chunking/
│   │   │   └── # Paragraph-based text splitter
│   │   ├── loaders/
│   │   │   └── # PDF, HTML, TXT, DOCX, PPTX loaders
│   │   └── processor.py
│   │
│   ├── services/
│   │   └── retrieval/
│   │       └── # Gemini embeddings, Qdrant, FlashRank
│   │
│   ├── config.py
│   └── main.py
│
├── evals/
│   ├── # RAGAS evaluation pipeline
│   └── # Streamlit evaluation dashboard
│
├── ui/
│   └── # Streamlit conversational interface
│
├── processed_data/
│   └── # Generated parsed and chunked document data
│
├── docs/
│   ├── 01_SYSTEM_OVERVIEW.md
│   ├── 02_INGESTION_ENGINE.md
│   ├── 03_NODE_INTELLIGENCE.md
│   ├── 04_TRACING_AND_OBSERVABILITY.md
│   ├── 05_ENVIRONMENT_VARIABLES.md
│   ├── 06_KNOWN_GOTCHAS.md
│   ├── 07_FLASHRANK_RERANKING.md
│   ├── 08_GUARDRAILS.md
│   ├── 09_LLM_GATEWAY.md
│   ├── 10_EVALS.md
│   └── 11_EVALS_PIPELINE.md
│
├── DATA/
│   └── # Sample True Data and Noisy Data datasets
│
└── requirements.txt
```

## Technology Stack

| Layer | Technology |
|---|---|
| Programming Language | Python |
| Backend API | FastAPI |
| Workflow Orchestration | LangChain + LangGraph |
| Reasoning Model | Groq Llama 3.3 70B |
| LLM Gateway | Portkey |
| AI Guardrails | NVIDIA NeMo Guardrails |
| Vector Database | Qdrant Cloud |
| Embeddings | Gemini Embedding 2 Preview |
| Embedding Dimensions | 3072 |
| Semantic Reranking | FlashRank |
| Document Parsing | pypdf, pdfplumber, HTML, TXT, DOCX, PPTX |
| Conversation Memory | LangGraph MemorySaver |
| Observability | Pydantic Logfire + LangSmith |
| Evaluation | RAGAS + Custom Tool Correctness |
| Frontend | Streamlit |

## Getting Started

### Prerequisites

- Python 3.10+
- Qdrant Cloud account and API key
- Groq API key
- Portkey API key
- Google Gemini API key
- Pydantic Logfire token (optional for observability)
- LangSmith API key (optional for tracing)

### 1. Clone the Repository

```powershell
git clone <YOUR_REPOSITORY_URL>
cd Enterprise-Agentic-AI-Knowledge-Retrieval-Assistant
```

### 2. Create a Virtual Environment

```powershell
python -m venv tenvv
.\tenvv\Scripts\activate

pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the project root.

```env
# Groq Reasoning Engine
GROQ_API_KEY=""
GROQ_FALLBACK_API_KEY=""

# Portkey LLM Gateway
PORTKEY_API_KEY=""

# Qdrant Cloud
QDRANT_API_KEY=""
QDRANT_CLUSTER_ENDPOINT=""

# Gemini Embeddings
GEMINI_API_KEY=""

# Pydantic Logfire
LOGFIRE_TOKEN=""

# LangSmith Observability
LANGSMITH_TRACING=true
LANGSMITH_ENDPOINT="https://api.smith.langchain.com"
LANGSMITH_API_KEY=""
LANGSMITH_PROJECT=""

# Streamlit UI → FastAPI
BACKEND_URL="http://localhost:8000"

# Evaluation Judge Model
JUDGE_GROQ=""
```

Never commit API keys or other sensitive credentials to version control.

### 4. Run Document Ingestion

The ingestion pipeline parses documents, generates chunks, stores processed metadata, and indexes document embeddings in Qdrant Cloud.

```powershell
python -m app.ingestion.processor DATA --wipe
```

**Important:**
- `--wipe` drops and recreates the existing Qdrant collection before indexing.
- Omit `--wipe` to append documents to an existing collection.

The ingestion pipeline supports:

- PDF
- HTML
- TXT
- DOCX
- PPTX

Document parsing and chunking are performed locally.

### 5. Launch the Application

Open two separate terminals.

**Terminal 1 — FastAPI Backend**

```powershell
uvicorn app.main:app --reload --port 8000
```

**Terminal 2 — Streamlit Chat Interface**

```powershell
streamlit run ui/app.py
```

The FastAPI Swagger documentation is available at:

```text
http://localhost:8000/docs
```

### 6. Run the Evaluation Suite

Start the FastAPI backend first, then launch the evaluation dashboard:

```powershell
streamlit run evals/app.py
```

The evaluation application provides a dedicated interface for assessing retrieval and generation quality using RAGAS and custom evaluation metrics.

## Evaluation Framework

The project includes a RAGAS-powered evaluation pipeline with six evaluation metrics and a custom Tool Correctness metric based on Jaccard similarity.

The evaluation suite is designed to assess:

- Faithfulness of generated responses.
- Relevance of answers to user queries.
- Retrieval coverage and contextual relevance.
- Quality of retrieved context.
- Overall RAG response quality.
- Tool correctness through custom Jaccard-based evaluation.

### Reported Evaluation Results

| Metric | Score |
|---|---:|
| Faithfulness | 0.85 |
| Answer Relevancy | 0.86 |
| Context Recall | 0.77 |

These are the reported scores for the evaluated dataset. Results may vary depending on the evaluation samples, model configuration, and retrieval settings.

## Observability & Monitoring

The application integrates two observability platforms:

**Pydantic Logfire**
- Nested execution traces.
- Agent-node execution visibility.
- Application-level observability.
- Debugging and execution analysis.

**LangSmith**
- LangGraph workflow tracing.
- LLM call monitoring.
- Agent execution inspection.
- Retrieval and generation debugging.

Together, they provide visibility across the agentic execution pipeline.

## Documentation

The repository includes 11 technical guides covering architecture, implementation, and operational details.

| # | Documentation | Description |
|---|---|---|
| 01 | [System Overview](docs/01_SYSTEM_OVERVIEW.md) | Architecture and end-to-end workflow |
| 02 | [Ingestion Engine](docs/02_INGESTION_ENGINE.md) | Document parsing, chunking, and indexing |
| 03 | [Node Intelligence](docs/03_NODE_INTELLIGENCE.md) | Planner, Retriever, and Responder nodes |
| 04 | [Observability](docs/04_TRACING_AND_OBSERVABILITY.md) | Logfire and LangSmith tracing |
| 05 | [Environment Variables](docs/05_ENVIRONMENT_VARIABLES.md) | Configuration reference |
| 06 | [Known Gotchas](docs/06_KNOWN_GOTCHAS.md) | Architectural decisions and known issues |
| 07 | [FlashRank Reranking](docs/07_FLASHRANK_RERANKING.md) | Local semantic reranking |
| 08 | [Guardrails](docs/08_GUARDRAILS.md) | NeMo Guardrails implementation |
| 09 | [LLM Gateway](docs/09_LLM_GATEWAY.md) | Portkey routing and fallback configuration |
| 10 | [Evaluations](docs/10_EVALS.md) | RAGAS metrics and evaluation considerations |
| 11 | [Evaluation Pipeline](docs/11_EVALS_PIPELINE.md) | Evaluation workflow and Streamlit dashboard |

## Use Cases

- Enterprise technical knowledge assistants.
- Kubernetes and infrastructure documentation search.
- Technical troubleshooting and knowledge discovery.
- Context-aware enterprise support systems.
- Reliable retrieval from large documentation collections.
- AI-powered internal knowledge management.

## Future Improvements

- Advanced query decomposition and multi-query retrieval.
- Adaptive retrieval strategies based on query complexity.
- Improved citation validation and source attribution.
- Expanded document ingestion and multimodal support.
- Automated retrieval benchmarking and regression testing.
- Production deployment with distributed monitoring and scaling.

---

**Built for scalable, secure, and context-aware enterprise knowledge retrieval.**
