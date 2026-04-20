Project Setup

```bash
1. Clone
git clone https://github.com/Harshit269/PulseAI.git
cd PulseAI

2. Install dependencies
pip install -r requirements.txt

3. Configure environment
cp .env.example .env
Fill in PINECONE_API_KEY, GROQ_API_KEY, HF_API_KEY

4. Ingest PubMed data (run once)
python src/ingest.py

5. Start server
uvicorn src.main:app --reload

6. Open browser
http://localhost:8000
```

## Code Structure
PulseAI/
├── src/
│   ├── main.py        # FastAPI app, endpoints, rate limiting, SSE
│   ├── pipeline.py    # Full RAG pipeline — classify, embed, retrieve, rerank, generate
│   ├── embedding.py   # HuggingFace embedding API wrapper
│   └── ingest.py      # One-time PubMed data ingestion script
├── frontend/
│   └── index.html     # Complete UI — sidebar, streaming, mobile layout
├── .env.example       # Environment variable template
├── requirements.txt
├── Procfile           # Render deployment config
└── README.md

Key Code Snippets

Intent Classifier
```python
def classify_intent(message: str) -> str:
    resp = client.chat.completions.create(
        messages=[
            {"role": "system", "content":
                "Classify as MEDICAL or CHAT. Reply with one word only."},
            {"role": "user", "content": message},
        ],
        model="llama-3.1-8b-instant",
        temperature=0, max_tokens=5,
    )
    label = resp.choices[0].message.content.strip().upper()
    return "MEDICAL" if "MEDICAL" in label else "CHAT"
```

LLM Reranker
```python
def llm_rerank(query, matches, k_final=3):
    chunks_text = "\n\n".join(
        f"[{i+1}] {m['metadata']['context'][:400]}"
        for i, m in enumerate(matches)
    )
    prompt = (f"Query: {query}\n\nScore each chunk 0-10 for relevance.\n\n"
              f"{chunks_text}\n\nReply with comma-separated scores only.")
    resp = client.chat.completions.create(
        messages=[{"role": "user", "content": prompt}],
        model="llama-3.1-8b-instant", temperature=0, max_tokens=60,
    )
    scores = [float(s) for s in resp.choices[0].message.content.split(",")]
    ranked = sorted(zip(scores, matches), key=lambda x: x[0], reverse=True)
    return [m for _, m in ranked[:k_final]]
```

SSE Streaming Endpoint
```python
@app.post("/chat/stream")
@limiter.limit("20/minute")
async def chat_stream(request: Request, body: ChatRequest):
    def generate():
        for event in stream_pipeline(body.message, history):
            yield f"data: {json.dumps(event)}\n\n"
        yield "data: [DONE]\n\n"
    return StreamingResponse(generate(),
        media_type="text/event-stream",
        headers={"X-Accel-Buffering": "no"})
```

Frontend Stream Reader
```javascript
const reader = res.body.getReader();
const decoder = new TextDecoder();
let buffer = '';
while (true) {
    const { done, value } = await reader.read();
    if (done) break;
    buffer += decoder.decode(value, { stream: true });
    const lines = buffer.split('\n');
    buffer = lines.pop();
    for (const line of lines) {
        if (!line.startsWith('data: ')) continue;
        const ev = JSON.parse(line.slice(6));
        if (ev.type === 'text') {
            fullText += ev.content;
            bubble.innerHTML = escapeHtml(fullText) + '<span class="cursor"></span>';
        }
    }
}
Repository Link

[https://github.com/Harshit269/PulseAI](https://github.com/Harshit269/PulseAI)