Planned Improvements

Location-Based Doctor Lookup
Replace the static doctor contact with a real API call (Google Places API or a medical directory) using the user's geolocation to suggest actual nearby doctors with specialties relevant to the described symptoms.

User Authentication & Cloud Storage
Move conversation history from `localStorage` to a backend database (PostgreSQL or SQLite) tied to user accounts. Enables access from multiple devices and prevents data loss on browser clear.

Smarter Conversation Titles
Use `llama-3.1-8b-instant` to generate a 4–5 word descriptive title from the first message instead of truncating the raw text — "Persistent cough and fatigue" instead of "I have a persistent cough, fev…"

Thumbs Up / Down Feedback
Add a feedback button on each AI response. Log ratings to a database to identify which types of queries the system handles well or poorly — enables targeted improvement.

Re-ingestion Pipeline
Automate periodic re-ingestion of new PubMed papers so the knowledge base stays current. Could be triggered monthly as a scheduled Render job.

Confidence Score Display
Use Pinecone's cosine similarity scores to display a confidence indicator on responses. Low-confidence retrievals would show a warning: "I couldn't find strong research on this — here's what I know generally."

Multi-language Support
Add language detection and translation to support non-English speakers, making the tool accessible to a much wider population.

Native Mobile App
Package the web app as a PWA (Progressive Web App) for installability, or build a React Native app for a native iOS/Android experience with push notifications for doctor appointment reminders.

Fine-tuned Embedding Model
Fine-tune `all-MiniLM-L6-v2` on medical symptom–paper pairs to produce embeddings better suited to the symptom → research paper retrieval task.

Research Opportunities

- Evaluating RAG vs fine-tuned models for medical QA accuracy
- Studying user trust in AI-generated health information
- Comparing LLM reranking vs cross-encoder reranking on biomedical retrieval benchmarks