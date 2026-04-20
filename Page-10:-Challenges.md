Challenges Faced

1. Cold Start Latency with Local Reranker
Initially used `cross-encoder/ms-marco-MiniLM-L-6-v2` as a reranker. This required downloading a 90MB model on every Render cold start, causing 30+ second delays on the first request. Solved by replacing it with an LLM-based reranker using the fast 8B model already available on Groq — zero download, zero cold-start overhead.

2. Mobile Viewport Layout
`100vh` on mobile browsers includes the browser's address bar and bottom navigation bar in its calculation, causing the layout to be taller than the visible screen and pushing the input bar off the bottom. Solved by switching to `100dvh` (dynamic viewport height) with `-webkit-fill-available` as a Safari fallback, and making the input area `position: fixed`.

3. Ghost Overlay Blocking Touch Events
The mobile drawer overlay was set to `display: block` but `opacity: 0` by default. Being a `position: fixed; inset: 0` element, it intercepted all touch events even while invisible. Fixed by adding `pointer-events: none` by default, only enabling it when `.visible` is applied.

4. JavaScript Temporal Dead Zone
The boot IIFE was placed at line 30 in the script but referenced `EXAMPLES` (a `const`) declared at line 233. `const` variables are not accessible before their declaration — the `ReferenceError` silently killed all subsequent JS including event listeners, making the entire UI unresponsive. Fixed by moving the boot call to the end of the script after all declarations.

5. SSE Buffering on Render
Render's Nginx reverse proxy buffers responses by default, breaking the streaming effect. Fixed by adding `X-Accel-Buffering: no` to the SSE response headers.

6. Embedding Quality
Initially embedding `question + context` together muddied the vector space. Retrieval was matching on surface-level context words rather than semantic query meaning. Fixed by embedding only the question and storing context separately as metadata.

Current Limitations

- No user authentication — all conversations are stored locally in the browser, not tied to an account
- Render free tier cold starts — first request after 15 minutes of inactivity takes ~30 seconds to wake up
- Doctor contact is static — currently a single configured contact, not a real location-based lookup
- PubMed coverage — some very rare conditions or very recent research may not be well represented in the ingested dataset
- No image input — users cannot upload medical images, reports, or documents
- English only — no multi-language support