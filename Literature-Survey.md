Research Papers & Articles

1. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks
Introduced the RAG framework that combines a dense retrieval component with a sequence-to-sequence generator. The paper demonstrated that grounding LLM responses in retrieved documents significantly reduces hallucination and improves factual accuracy on knowledge-intensive tasks. Pulse AI's core pipeline architecture is directly inspired by this work.

2. Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks
Introduced the sentence-transformers framework and demonstrated that fine-tuned BERT models can produce high-quality semantic embeddings for similarity search. The `all-MiniLM-L6-v2` model used in Pulse AI for query embedding is a direct descendant of this work — a distilled, efficient variant optimised for semantic similarity.

3. Efficient Passage Retrieval with Hashing for Open-domain Question Answering
Explored dense passage retrieval as an alternative to BM25 sparse retrieval for open-domain QA. Demonstrated that embedding-based retrieval significantly outperforms keyword matching for semantically complex queries — directly relevant to symptom-based search where users rarely use exact medical terminology.

4. PubMedQA: A Biomedical Research Question Answering Dataset
Introduced the PubMedQA dataset used for data ingestion in Pulse AI. The paper describes the dataset construction methodology and demonstrates that biomedical QA is a challenging task requiring both retrieval and reasoning — motivating the RAG approach over simple keyword search.

5. Large Language Models are Zero-Shot Reasoners
Demonstrated that large language models can perform complex reasoning tasks without task-specific fine-tuning. This supports Pulse AI's use of `llama-3.3-70b-versatile` as a zero-shot generator and `llama-3.1-8b-instant` as a zero-shot reranker and intent classifier — no fine-tuning required.

Existing Tools Comparison

| Tool | Conversational | Literature-Grounded | Streaming | Multi-turn History | Open Source |
| WebMD | No | No | No | No | No |
| Ada Health | Partial | No | No | Partial | No |
| ChatGPT | Yes | No (hallucination risk) | Yes | Yes | No |
| Pulse AI | Yes | Yes (PubMed) | Yes | Yes | Yes** |