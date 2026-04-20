Background

The healthcare information gap is a well-documented problem. Patients often cannot access timely medical consultations and resort to searching symptoms online. General-purpose search engines surface a mix of reliable and unreliable content with no way to distinguish between them. Large language models (LLMs) have emerged as conversational interfaces for health information but suffer from hallucination — generating confident-sounding answers with no grounding in actual research.

Retrieval-Augmented Generation (RAG) addresses this by combining the conversational ability of LLMs with real-time retrieval from verified knowledge bases. PubMed, maintained by the National Library of Medicine, is the world's largest database of biomedical literature and a natural fit as a knowledge source.

Motivation

The motivation for Pulse AI came from a simple observation: people Google their symptoms constantly, but what they actually need is a tool that can surface what the medical literature says — not just what ranks highest in a search engine. The goal was to make PubMed accessible to someone with no medical training, through a natural conversation interface.

Existing Systems

WebMD / Healthline — static articles, no personalisation, no conversation
Ada Health / Symptomate — rigid decision-tree symptom checkers, no literature grounding
ChatGPT / Gemini — conversational but not grounded in real-time verified sources, prone to hallucination on medical topics

Limitations of Existing Systems

- Static symptom checkers cannot handle nuanced or multi-symptom descriptions
- General LLMs are not grounded in verified medical literature
- No existing tool combines conversational AI with real PubMed retrieval in a streaming interface
- None provide a doctor contact suggestion as part of the response flow

Proposed Solution

Pulse AI uses a multi-stage RAG pipeline: user queries are embedded, matched against a Pinecone vector index of PubMed abstracts, reranked by an LLM for relevance, and then passed as grounded context to a large language model for generation. The system maintains full conversation history, streams responses in real time, and presents source citations with every medical answer.