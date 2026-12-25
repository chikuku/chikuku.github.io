# Annie Whimsy Stack

A bilingual, static-first portfolio showcasing systems analysis, integration, Python automation, technical delivery and personal prototypes.

[Production portfolio](https://anniewhimsystack.com/)

## Portfolio v2.0.1 — Grem prototype retirement

The portfolio retains the Grem AI Portfolio Assistant as an engineering case study, rather than an interactive chatroom. Its input, conversation state and browser-side API requests have been removed. Neither the former proxy URL nor model credentials are required by the new case study.

### Original prototype architecture (historical)

```mermaid
flowchart TD
  UI["Browser / JavaScript UI"] <--> Worker["Cloudflare Worker / API proxy"]
  Worker <--> API["Backend API / Flowise + RAG"]
  API <--> DB["PostgreSQL / chat history"]
  API <--> LLM["OpenAI API"]
```

The original documentation describes these components; current backend hosting, database status and security controls have not been reverified. The architecture is illustrative, not a live endpoint. The proxy was intended to keep backend credentials out of browser code; this is not proof of authentication or rate limiting.

### Current site

- Static HTML with CSS and JavaScript; no chat backend calls.
- English and Traditional Chinese switching, responsive layouts and keyboard navigation.
- Existing professional cases, experience and visual identity remain.
- Tailwind browser CDN, Google Fonts, Font Awesome and the existing PayPal widget remain separate third-party dependencies. Review or replace them in a later hardening pass.

### Security and restoration

Retiring the frontend does not disable the former Worker, Flowise deployment, database or OpenAI API credentials. Review those services independently; check usage and rotate or revoke unused keys. Do not restore a public live demo until the backend and server-side request limits are verified.

Previous chat code is preserved in Git history. Restore only after reviewing old configuration and replacing credentials as needed. Never put secret keys in frontend code or commit history.

### Local preview

Open `index.html` in a browser, or run `python -m http.server 8000` in the repository directory and visit `http://localhost:8000`. Network access is needed for existing CDN assets. No backend is required for the Grem case study.
