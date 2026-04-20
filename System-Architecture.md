User Message
│
▼
┌─────────────────────────────────┐
│        Intent Classifier        │
│   llama-3.1-8b-instant (Groq)   │
│   MEDICAL ──────────► CHAT      │
└──────────┬──────────────────────┘
│ MEDICAL only
▼
┌─────────────────────────────────┐
│     Embedding (HuggingFace)     │
│   all-MiniLM-L6-v2 (384-dim)   │
│   query only — not context      │
└──────────┬──────────────────────┘
│
▼
┌─────────────────────────────────┐
│      Pinecone Vector Search     │
│   top-10 candidates retrieved   │
│   cosine similarity ≥ 0.3       │
└──────────┬──────────────────────┘
│
▼
┌─────────────────────────────────┐
│         LLM Reranker            │
│   llama-3.1-8b-instant scores  │
│   each chunk 0–10, top 3 kept  │
└──────────┬──────────────────────┘
│
▼
┌─────────────────────────────────┐
│      Response Generation        │
│  llama-3.3-70b-versatile (Groq) │
│  full conversation history      │
│  streamed via SSE               │
└──────────┬──────────────────────┘
│
▼
Streaming response tokens

PubMed source citations
Doctor contact card


Component Descriptions

Frontend (frontend/index.html)
Single self-contained HTML/CSS/JS file. Handles multi-conversation state, SSE stream reading, message rendering, mobile layout, and all UI interactions.

FastAPI Backend (src/main.py)
Serves the frontend, exposes `/chat/stream` (SSE) and `/chat` (blocking) endpoints, enforces rate limiting and input validation, validates env vars on startup.

Pipeline (src/pipeline.py)
Orchestrates the full RAG flow: classify → embed → retrieve → rerank → generate → emit events.

Embedding (src/embedding.py)
Thin wrapper around the HuggingFace Inference API for `all-MiniLM-L6-v2`.

Pinecone Vector Index
Stores 384-dimensional embeddings of PubMed question texts with context and title as metadata.

Groq API
Provides fast inference for all three LLM tasks: classification (8b), reranking (8b), generation (70b).