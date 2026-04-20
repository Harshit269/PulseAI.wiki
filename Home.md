Welcome to the PulseAI wiki!

Pulse AI — Medical Research Assistant
Project Details

| Field | Details |
| Project Title | Pulse AI — AI-Driven Medical Research Chatbot |
| Developer | Harshit Dave |
| Roll No | 2405688 |
| GitHub | [Harshit269](https://github.com/Harshit269) |
| Guide | Yogesh Sir |
| Domain | Artificial Intelligence, Web Development |

Short Description

Pulse AI is an AI-powered medical research assistant that uses Retrieval-Augmented Generation (RAG) to provide symptom-based health guidance grounded in real PubMed research literature. Users describe their symptoms in plain language and receive informed, research-backed responses streamed in real time. The system routes casual conversation naturally while reserving the full RAG pipeline for genuine medical queries.

Problem Statement

People experiencing health symptoms often turn to generic internet searches which return unreliable, unverified, or fear-inducing results. There is no accessible tool that combines the credibility of medical research literature with the conversational ease of a modern AI assistant. Existing symptom checkers are either too rigid (decision trees) or too general (LLMs with no grounding), and none provide a seamless multi-turn conversational experience backed by actual published research.

Objectives

- Build a RAG pipeline that retrieves relevant PubMed literature based on user-described symptoms
- Provide research-grounded responses without making definitive diagnoses
- Support natural multi-turn conversation with full history awareness
- Deliver a production-ready, mobile-responsive UI with real-time streaming
- Connect users with a doctor contact for follow-up

Key Features

- RAG Pipeline — embeds queries, retrieves from Pinecone, reranks with an LLM, generates with Llama 3.3 70B
- Intent Classifier — routes medical queries through RAG, casual messages skip retrieval entirely
- Streaming Responses — token-by-token via Server-Sent Events, feels instant
- Multi-Conversation Sidebar — create, switch, search, and delete conversations with localStorage persistence
- Source Citations — PubMed papers used in each response shown as clickable chips
- Doctor Contact Card — smart call button that dials directly on mobile, shows a popup on desktop
- Link Preview Panel — paste any URL to get an AI summary in a side panel
- Mobile UI — full responsive layout with a drawer sidebar, fixed input bar, and safe area support