Deployed Application

Live URL: [https://pulseai-xg75.onrender.com](https://pulseai-xg75.onrender.com)

Sample Outputs

Medical Query
Input: "I have a persistent cough, fever, and fatigue for the past week"

Output: A streamed response referencing PubMed literature on respiratory infections, discussing possible conditions such as viral upper respiratory tract infection, followed by a recommendation to consult a healthcare professional. PubMed source chips and a doctor contact card appear below the response.

Conversational Query
Input: "Hi, how are you?"

Output: A warm, natural greeting response — no medical content forced, no RAG pipeline triggered. Responds like a human companion.

Follow-up Query
Input: "What did you mean by respiratory infection?"

Output: A direct follow-up that references the previous answer — demonstrates full conversation history awareness.

Performance Observations

| Metric | Observation |
| Intent classification | ~250–350ms per message |
| Embedding generation | ~300–500ms via HuggingFace API |
| Pinecone retrieval (top-10) | ~150–250ms |
| LLM reranking | ~400–600ms |
| Time to first token | ~1.5–2.5s total |
| Full response stream | ~4–8s depending on length |
| Mobile usability | Fully functional on Android and iOS |

Key Observations

- The intent classifier correctly routes casual messages without triggering the RAG pipeline, reducing latency and making conversation feel natural
- LLM reranking visibly improves the relevance of retrieved chunks compared to cosine-only ordering
- Streaming makes the perceived response time feel significantly faster than the actual generation time
- The multi-conversation sidebar with localStorage persistence works reliably across page refreshes