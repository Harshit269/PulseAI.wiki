Summary

Pulse AI is a full-stack AI application that demonstrates how Retrieval-Augmented Generation can be applied to medical information to produce responses that are both conversational and grounded in real research literature. The project spans data ingestion, vector search, LLM orchestration, real-time streaming, and a production-deployed responsive web interface.

Key Learnings

- RAG architecture — how to design a pipeline that combines semantic retrieval with LLM generation, and why grounding matters for factual accuracy
- Vector embeddings — the importance of what you embed (query only vs query+context) and how it affects retrieval quality
- Streaming with SSE — implementing real-time token streaming from backend to frontend using Server-Sent Events and ReadableStream
- LLM routing — using a fast small model as an intent classifier to decide when to trigger expensive pipeline steps
- Production deployment — managing environment variables, cold starts, reverse proxy buffering, and auto-deploy workflows on Render
- Mobile web development — `100dvh` vs `100vh`, safe area insets, `position: fixed` input bars, iOS zoom prevention, and touch event handling
- Debugging JS execution order — understanding `const` temporal dead zones and how silent errors can cascade into complete UI failure

Final Outcome

The result is a deployed, publicly accessible medical research assistant that handles both medical and conversational queries naturally, streams responses in real time, maintains multi-turn conversation history, and works correctly on both desktop and mobile devices. The codebase is clean, documented, and structured for future extensions including location-based doctor lookup, user authentication, and cloud conversation storage.