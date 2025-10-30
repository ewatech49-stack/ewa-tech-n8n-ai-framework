# EWA TECH — n8n AI Agent Framework

**EWA TECH** — open-source n8n automation framework that demonstrates how to integrate AI agents into no-code workflows.

## What this repo contains

- `n8n_workflows/` — Example workflows you can import into n8n:
  - `resolve_client_context.json` — an example workflow that accepts a client identifier, enriches via fuzzy matching, and returns matched client context.
  - `ai_auto_response.json` — a sample workflow demonstrating an AI-based auto-response pipeline.
- `docs/architecture.md` — high-level architecture and explanation of the node flows.
- `assets/ewatech-logo.svg` — simple EWA TECH logo (SVG).
- `LICENSE` — MIT License.
- `README.md` — (this file).

## Quick start

1. Download this repository and unzip it.
2. Open your n8n instance (cloud or self-hosted).
3. In n8n, go to **Workflows → Import**, then choose one of the JSON files from `n8n_workflows/`.
4. Configure credentials:
   - Add an **OpenAI / OpenAI-compatible** credential (or replace with your LLM provider node).
   - If workflows call external APIs, add any required HTTP credentials.
5. Activate or run the workflow to test.

## About the example workflows

- **resolve_client_context.json**  
  Demonstrates:
  - Receiving an input (HTTP Trigger or manual trigger).
  - Normalizing the identifier.
  - Calling an AI-completion node to perform fuzzy matching guidance.
  - Looking up a mock dataset using a Function node (local example).
  - Returning the best match and context.

- **ai_auto_response.json**  
  Demonstrates:
  - Triggering on new messages (webhook or webhook-like trigger).
  - Enriching the message with intent via AI.
  - Generating a draft response via AI.
  - Sending response via an HTTP request or saving to a database (example placeholder).

## License

This project is released under the MIT License. See `LICENSE`.

---

---

### 🧠 Powered by Dartnode Open Source Program

This project is supported by the [**Dartnode Open Source Program**](https://dartnode.com/open-source).

[![Powered by Dartnode](https://dartnode.com/assets/img/logo.png)](https://dartnode.com)

---

If you'd like:
- I can tailor the workflows to specific credential names used in your n8n instance.
- Add more real-world nodes (Google Sheets, Supabase, or other databases) and sample dataset tables.
- Turn this into a proper GitHub repo (I can provide commit-ready commands).

EWA TECH — AI Automation by EWA TECH
