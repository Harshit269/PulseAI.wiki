Project Objectives

- Implement a RAG pipeline over PubMed literature using vector embeddings and semantic retrieval
- Classify user intent to distinguish medical queries from casual conversation and route accordingly
- Use LLM-based reranking to improve retrieval quality without adding local model dependencies
- Stream responses token-by-token using Server-Sent Events for a modern, real-time feel
- Build a multi-conversation UI with persistence, search, and date-grouped history
- Deliver a fully mobile-responsive interface with proper safe area and viewport handling
- Deploy as a production web service accessible from any device

Scope

The project covers the full stack — data ingestion, backend API, RAG pipeline, and frontend UI. It handles medical symptom queries and natural conversation in the same interface. The system is deployed on Render and accessible publicly via a permanent URL.

Out of scope for the current version: user authentication, location-based doctor lookup, multi-language support, and native mobile apps (though the web app is fully mobile-responsive).

Applications / Use Cases

- A student or working professional who wants quick, research-backed information about symptoms before deciding whether to see a doctor
- Someone in a region with limited healthcare access who wants to understand what their symptoms might indicate
- A medical student looking to quickly surface relevant PubMed papers on a condition
- Anyone who wants a conversational alternative to searching health symptoms online

Expected Outcomes

- A deployed, publicly accessible medical research chatbot
- Accurate retrieval of relevant PubMed papers for a wide range of symptom queries
- Natural, human-sounding responses that do not diagnose but do inform
- A codebase that is clean, documented, and extensible for future improvements