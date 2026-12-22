# SLICE AI V1 — free starter prototype

## What works now
- Responsive browser interface for phone, tablet and desktop
- Local task list with completion and delete
- Starter chat commands
- Web and Wikipedia research shortcuts
- AI blueprint generator
- Local browser storage; no account or API key required
- Basic installable PWA support when hosted over HTTPS

## What is not connected yet
This is a functional starter prototype, not yet a full generative AI. The chat uses a small set of built-in rules. Live AI responses, automatic learning, multi-agent execution and secure task integrations need a model/API and a backend. Do not put private API keys in `index.html`.

## Run it locally
1. Extract the ZIP.
2. Open a terminal in this folder.
3. Run `python -m http.server 8000`
4. Open `http://localhost:8000` in your browser.

Opening the HTML directly also works for the basic interface, but PWA installation requires localhost or HTTPS.

## Publish free
One beginner-friendly option is GitHub Pages:
1. Create a GitHub repository.
2. Upload `index.html`, `manifest.webmanifest`, and `sw.js`.
3. In repository Settings → Pages, publish from the main branch.
4. Open the HTTPS Pages URL on your phone or computer.
5. On Android Chrome, use the browser menu → Install app / Add to Home screen (wording can vary).

## Safe V2 architecture
Use a small backend (for example, a free-tier serverless function where available) to call an AI model. Keep the API key only on the server. Add rate limits, input validation, consent before sending personal data, and approval before external actions. Model/API free tiers and availability can change; check current provider terms before choosing one.
