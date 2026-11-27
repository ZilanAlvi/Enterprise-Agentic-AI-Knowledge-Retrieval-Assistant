
# Enterprise Agentic AI Knowledge Retrieval Assistant

An enterprise-focused, agentic Retrieval-Augmented Generation (RAG) system designed to retrieve information from Kubernetes documentation and generate accurate, context-grounded responses using multi-step AI reasoning.

The system combines hybrid retrieval, semantic reranking, and agentic workflows to deliver reliable technical knowledge assistance.

## Overview

Traditional RAG systems often struggle with complex technical queries that require multiple retrieval steps, contextual understanding, and accurate source selection.

This project addresses these challenges through an agentic retrieval architecture that combines:

- **Agentic RAG:** Multi-step reasoning and retrieval workflows.
- **Hybrid Search:** Combines semantic and keyword-based retrieval.
- **Semantic Reranking:** Refines retrieved results based on query relevance.
- **Context-Aware Generation:** Generates answers grounded in retrieved documentation.
- **Evaluation Framework:** Measures retrieval and response quality using RAG evaluation metrics.

The system is designed to support technical knowledge discovery across complex Kubernetes documentation.

## Key Features

- Agentic question answering with LangGraph.
- Hybrid retrieval using vector search and BM25.
- Semantic embeddings using Gemini Embeddings.
- Vector storage and similarity search with Qdrant.
- Context reranking using FlashRank.
- LLM-powered response generation using Groq.
- Multi-step retrieval and reasoning workflows.
- Source-grounded responses to reduce unsupported answers.
- RAG evaluation using Faithfulness, Answer Relevancy, and Context Recall.

## System Architecture

```mermaid
flowchart TD
    A[User Query] --> B[FastAPI Backend]
    B --> C[LangGraph Agentic Workflow]

    C --> D[Query Processing]
    D --> E[Hybrid Retrieval]

    E --> F[Semantic Search]
    E --> G[BM25 Keyword Search]

    F --> H[Candidate Documents]
    G --> H

    H --> I[FlashRank Reranking]
    I --> J[Relevant Context]

    J --> K[LLM Response Generation]
    K --> L[Groq Inference]

    L --> M[Grounded Answer]
    M --> N[User Response with Sources]
```

## Technology Stack

| Component | Technology |
|---|---|
| Language | Python |
| Backend | FastAPI |
| Agentic Workflow | LangGraph |
| LLM Orchestration | LangChain |
| Vector Database | Qdrant |
| Embeddings | Google Gemini Embeddings |
| Keyword Retrieval | BM25 |
| Reranking | FlashRank |
| LLM Inference | Groq |
| Retrieval Architecture | Hybrid RAG |
| Evaluation | RAGAS |

## Retrieval Pipeline

### 1. Query Processing

The user submits a natural-language question. The agentic workflow processes the query and determines the retrieval steps required to answer it.

### 2. Hybrid Retrieval

The retrieval layer combines two complementary approaches:

- **Semantic Retrieval:** Uses Gemini Embeddings to retrieve conceptually relevant documents from Qdrant.
- **Keyword Retrieval:** Uses BM25 to identify documents matching important technical terms.

Combining both approaches improves retrieval coverage for technical queries, where exact terminology and semantic meaning are both important.

### 3. Context Reranking

Retrieved candidates are passed through FlashRank to reorder documents according to their relevance to the original query.

This helps prioritize the most useful context before generation.

### 4. Agentic Response Generation

LangGraph orchestrates the retrieval and response-generation workflow.

The retrieved context is passed to an LLM through Groq inference to generate a concise, context-grounded response.

### 5. Source-Grounded Answers

The system uses retrieved documentation as the basis for answering questions, helping users trace generated responses back to relevant technical knowledge.

## RAG Evaluation

The system was evaluated using three RAG quality metrics.

| Metric | Score |
|---|---:|
| Faithfulness | 0.85 |
| Answer Relevancy | 0.86 |
| Context Recall | 0.77 |

### Metric Interpretation

- **Faithfulness (0.85):** Measures how consistently generated answers are supported by the retrieved context.
- **Answer Relevancy (0.86):** Measures how relevant generated responses are to the original questions.
- **Context Recall (0.77):** Measures how effectively the retrieval system captures the relevant information required to answer questions.

These scores represent the reported evaluation results and should be interpreted in the context of the evaluation dataset and methodology.

## Project Workflow

1. User submits a technical question.
2. FastAPI receives and processes the request.
3. LangGraph orchestrates the agentic workflow.
4. Hybrid retrieval searches the Kubernetes knowledge base.
5. FlashRank reranks retrieved documents.
6. Relevant context is passed to the LLM.
7. Groq generates a context-grounded response.
8. The system returns the answer with supporting sources.

## Getting Started

### Prerequisites

- Python 3.10+
- Qdrant instance
- Groq API key
- Google Gemini API key
- Required environment variables

### Installation

```bash
git clone <YOUR_REPOSITORY_URL>
cd Enterprise-Agentic-AI-Knowledge-Retrieval-Assistant

python -m venv venv

# Linux / macOS
source venv/bin/activate

# Windows
venv\Scripts\activate

pip install -r requirements.txt
```

### Environment Configuration

Create a `.env` file:

```env
GROQ_API_KEY=your_groq_api_key
GOOGLE_API_KEY=your_google_api_key

QDRANT_URL=your_qdrant_url
QDRANT_API_KEY=your_qdrant_api_key
```

Configure the environment variables according to your deployment setup.

### Run the Application

```bash
uvicorn app.main:app --reload
```

The API documentation can be accessed at:

```text
http://localhost:8000/docs
```

> Note: Adjust the application entry point and environment variables to match your actual repository structure.

## Use Cases

- Kubernetes documentation question answering.
- Technical knowledge discovery.
- Infrastructure and DevOps troubleshooting assistance.
- Context-aware enterprise documentation search.
- Retrieval-augmented technical support systems.

## Future Improvements

- Query decomposition for complex multi-part questions.
- Advanced agent routing and retrieval strategies.
- Improved citation verification.
- Expanded document format support.
- Comprehensive benchmarking across retrieval and generation models.
- Production deployment with monitoring and observability.

## Acknowledgements

Built using the LangChain, LangGraph, Qdrant, Google Gemini, FlashRank, and Groq ecosystems.
