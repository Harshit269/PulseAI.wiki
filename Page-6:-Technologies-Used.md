Programming Languages

| Language | Usage |
| Python 3.11+ | Backend, pipeline, data ingestion |
| JavaScript (ES2022) | Frontend logic, streaming, conversation management |
| HTML5 / CSS3 | Frontend markup and styling |

Frameworks & Libraries

| FastAPI | Web framework and API server |
| Uvicorn | ASGI server for FastAPI |
| Pydantic | Request validation and schema definition |
| slowapi | Rate limiting middleware |
| Pinecone Python SDK | Vector database client |
| Groq Python SDK | LLM inference client |
| python-dotenv | Environment variable loading |
| requests | HTTP client for HuggingFace API |
| datasets (HuggingFace) | Loading PubMedQA dataset for ingestion |

External APIs & Services

| Service | Role |
| Groq API | LLM inference — Llama 3.3 70B (generation), Llama 3.1 8B (classifier + reranker) |
| HuggingFace Inference API | Embedding generation — all-MiniLM-L6-v2 |
| Pinecone | Serverless vector database for PubMed embeddings |

Tools

| Tool | Usage |
| Git / GitHub | Version control and source hosting |
| Render | Cloud deployment platform |
| VS Code | Development environment |
| Google Fonts | Typography (Plus Jakarta Sans, DM Mono) |

Frontend — No Build Tools
The frontend intentionally uses no framework, bundler, or build step. Everything runs directly in the browser as standard HTML, CSS, and vanilla JavaScript.