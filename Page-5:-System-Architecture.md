Architecture Diagram
```mermaid
flowchart TD
    A([User Message]) --> B[Intent Classifier\nllama-3.1-8b-instant]
    B -->|CHAT| G[Response Generation\nllama-3.3-70b-versatile]
    B -->|MEDICAL| C[Embedding\nall-MiniLM-L6-v2 via HuggingFace\nQuery only — not context]
    C --> D[Pinecone Vector Search\nTop-10 candidates\nCosine similarity ≥ 0.3]
    D --> E[LLM Reranker\nllama-3.1-8b-instant\nScores each chunk 0–10\nTop 3 selected]
    E --> G
    G --> H[SSE Stream\nText tokens]
    G --> I[PubMed Source Citations]
    G --> J[Doctor Contact Card]
```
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