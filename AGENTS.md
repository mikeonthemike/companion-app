# AI Companion App

## Cursor Cloud specific instructions

### Overview

This is a Next.js 13 (App Router) AI companion chat application. All infrastructure is external SaaS — no local databases or Docker required. The only local process is the Next.js dev server on port 3000.

### Node version

The project requires **Node.js 18.x** (per Dockerfile). Use `nvm use 18` before running any commands.

### Common commands

See `package.json` `scripts` section. Key commands:
- `npm run dev` — start dev server (port 3000)
- `npm run build` — production build
- `npm run lint` — ESLint via `next lint`

### Environment variables

Copy `.env.local.example` to `.env.local` and fill in real API keys. Required services for full functionality:

| Service | Required | Purpose |
|---------|----------|---------|
| Clerk | Yes | Authentication (renders sign-in UI, protects routes) |
| Upstash Redis | Yes | Chat history + rate limiting |
| OpenAI | Yes | LLM (GPT-3.5) + embeddings |
| Pinecone | Yes (default) | Vector similarity search |
| Supabase | Optional | Alternative vector DB (set `VECTOR_DB=supabase`) |
| Replicate | Optional | Vicuna/Llama2 models |
| Twilio | Optional | SMS companion texting |

### Gotchas

- Without valid Clerk keys (`NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`), the app renders blank pages. The server starts and responds, but Clerk's client JS fails to load. This is the expected behavior with placeholder keys.
- The `authMiddleware` in `src/middleware.ts` makes API routes public (`publicRoutes: ["/api(.*)"]`) but protects all other pages, so the homepage redirects to `/sign-in`.
- Before chatting works, you must generate embeddings: `npm run generate-embeddings-pinecone` (or `generate-embeddings-supabase`). This requires valid OpenAI + Pinecone/Supabase keys.
- Build warnings about `encoding` module and Edge Runtime are benign upstream issues; they do not affect functionality.
