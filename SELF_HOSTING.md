# Self-Hosting / Private Deployment (Experimental)

This guide describes how to run Supermemory in a **private or self-hosted** environment. It is intended for advanced users who want to control their own data and LLM providers. The hosted service at [console.supermemory.ai](https://console.supermemory.ai) remains the primary offering.

> **Status:** Experimental. Not officially supported for production. No guarantees of long-term support or compatibility. Enterprise customers with a formal self-hosting agreement should follow the [Enterprise Self-Hosting guide](apps/docs/deployment/self-hosting.mdx) instead.

---

## Overview

A minimal self-hosted setup typically includes:

1. **Database** – PostgreSQL with pgvector support
2. **API server** – The Supermemory API (e.g. via Cloudflare Workers or your own deployment path)
3. **Auth** – Local auth configuration (Better Auth) pointed at your API URL
4. **LLM providers** – Configured via environment variables

This document focuses on **configuration and documentation** only. It does not change product behavior or hosted infrastructure.

---

## Prerequisites

- **Bun** (>= 1.2.17) or Node.js for running the monorepo
- **PostgreSQL** with the **pgvector** extension
- **API keys** for at least one LLM provider (OpenAI, Anthropic, Gemini, Groq, etc.)

---

## Environment variables

These are the main variables relevant to a private deployment. Exact support depends on how you run the API (e.g. Cloudflare Workers vs. local dev).

### API / Auth

| Variable | Description | Example |
|----------|-------------|---------|
| `BETTER_AUTH_URL` | Public base URL of your API (no trailing slash) | `https://api.yourdomain.com` |
| `BETTER_AUTH_SECRET` | Secret for auth; generate with `openssl rand -base64 32` | (32-byte string) |
| `DATABASE_URL` | PostgreSQL connection string | `postgres://user:pass@host:5432/db` |

### LLM providers (configure as needed)

| Variable | Description |
|----------|-------------|
| `OPENAI_API_KEY` | OpenAI API key |
| `ANTHROPIC_API_KEY` | Anthropic (Claude) API key |
| `GEMINI_API_KEY` | Google Gemini API key |
| `GROQ_API_KEY` | Groq API key |

### Optional

- **Email:** `RESEND_API_KEY` for magic links / notifications  
- **OAuth:** `AUTH_GITHUB_ID` / `AUTH_GITHUB_SECRET`, `AUTH_GOOGLE_ID` / `AUTH_GOOGLE_SECRET`  
- **Connectors:** `GOOGLE_CLIENT_ID` / `GOOGLE_CLIENT_SECRET`, `MICROSOFT_CLIENT_ID` / `MICROSOFT_CLIENT_SECRET`, etc.

For the full list and enterprise deployment (Cloudflare Workers, deployment package), see [Deployment / Self-Hosting](apps/docs/deployment/self-hosting.mdx).

---

## Local development path

For local development against your own API and database:

1. Clone the repo and install dependencies:

   ```bash
   git clone https://github.com/supermemoryai/supermemory.git
   cd supermemory
   bun install
   ```

2. Copy environment files and set variables (see `apps/web/.env.example` and the tables above). At minimum, set:
   - `DATABASE_URL` – your Postgres (with pgvector)
   - `BETTER_AUTH_URL` – e.g. `http://localhost:3000` or your API base URL
   - `BETTER_AUTH_SECRET`
   - At least one LLM key (`OPENAI_API_KEY`, etc.)

3. Run the app (see [CONTRIBUTING.md](CONTRIBUTING.md) for proxy and dev server details):

   ```bash
   bun run dev
   ```

The web app uses `NEXT_PUBLIC_BACKEND_URL` to talk to the API. Point it to your API base URL (e.g. `http://localhost:8787` or your self-hosted API) so the UI uses your instance.

---

## Chrome extension and Raycast

- **Chrome extension** – The browser extension can work with a custom API URL when configured to use your backend (e.g. via the env/config that sets the API base; see `apps/browser-extension`).
- **Raycast extension** – Point the extension at your self-hosted API by setting the API base URL in the extension’s configuration (or equivalent), if supported. The MCP server uses `API_URL` to validate tokens against your API.

Using a custom `BASE_URL` / API URL allows Chrome and Raycast to work with your private deployment instead of the hosted API.

---

## Limitations and non-goals

- **No behavior changes** – This guide does not modify billing, auth logic, or hosted infrastructure assumptions.
- **No production guarantee** – Self-hosting is experimental; the team may change internals without preserving self-host compatibility.
- **Enterprise** – For a supported, production self-hosted setup, use the [Enterprise Self-Hosting](apps/docs/deployment/self-hosting.mdx) path and deployment package.

---

## Related

- [CONTRIBUTING.md](CONTRIBUTING.md) – Development setup
- [Deployment / Self-Hosting (Enterprise)](apps/docs/deployment/self-hosting.mdx) – Full Cloudflare Workers deployment and env reference
