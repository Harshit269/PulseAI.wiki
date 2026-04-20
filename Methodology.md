System Working

Step 1: Data Ingestion (one-time)
The `pubmed_qa` dataset is loaded from HuggingFace. For each record, the research question is embedded using `all-MiniLM-L6-v2` via the HuggingFace Inference API. The resulting 384-dimensional vector is upserted to Pinecone with the PubMed ID as the key and `{title, context, source}` as metadata. Context is cleaned to sentence boundaries rather than a hard character slice.

Step 2: User sends a message
The frontend maintains a conversation history array. On send, the current message and the last 24 turns of history are sent to `/chat/stream` as a POST request with `Content-Type: application/json`.

Step 3: Intent Classification
`llama-3.1-8b-instant` receives the user message with a tightly constrained system prompt and returns either `MEDICAL` or `CHAT`. This is a single fast API call that takes under 300ms. CHAT messages skip directly to Step 7.

Step 4: Embedding
The user's query is sent to the HuggingFace Inference API which returns a 384-dimensional float vector representing the semantic meaning of the query.

Step 5: Vector Retrieval
The embedding is sent to Pinecone which performs approximate nearest-neighbour search over the full PubMed index and returns the top 10 matches by cosine similarity. Matches below 0.3 similarity are filtered out.

Step 6: LLM Reranking
The remaining candidates are sent to `llama-3.1-8b-instant` in a single prompt. The model scores each chunk 0–10 for relevance to the query. Scores are parsed, chunks sorted, and the top 3 are selected. If parsing fails, cosine order is used as fallback.

Step 7: Response Generation
The top 3 context chunks, the user's message, and the conversation history (last 12 turns) are assembled into a messages array and sent to `llama-3.3-70b-versatile` on Groq with `stream=True`. The model generates a response grounded in the retrieved literature.

Step 8: SSE Streaming
The backend yields each token chunk as a `{"type": "text", "content": "..."}` SSE event. After the text stream ends, source citations and the doctor contact are emitted as separate events.

Step 9: Frontend rendering
The browser reads the SSE stream via `ReadableStream`. Text chunks are appended to the message bubble character by character with a blinking cursor. Source chips and the doctor card are rendered when their events arrive.

Algorithms Used

Cosine Similarity** — used by Pinecone for vector matching. Measures the angle between two vectors; 1.0 = identical meaning, 0.0 = unrelated.

Approximate Nearest Neighbour (ANN)** — Pinecone's index uses ANN search rather than exact search, enabling sub-second retrieval across millions of vectors.

LLM-as-Reranker** — instead of a dedicated cross-encoder model (which requires a local download), the fast 8B LLM is prompted to score relevance directly. Effective and adds zero cold-start latency.

Data Flow

User types message
       ↓
Frontend sends {message, history} to /chat/stream
       ↓
Backend: validate → classify intent
       ↓ (MEDICAL)
Embed query → Pinecone search → filter → LLM rerank
       ↓
Build prompt with context + history
       ↓
Stream from Groq: text chunks → SSE events
       ↓
Emit sources event → emit doctor event → [DONE]
       ↓
Frontend: render tokens → render chips → render card
       ↓
Update conversation history → save to localStorage