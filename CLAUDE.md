# CLAUDE.md

This file gives AI assistants (Claude Code and similar tools) the context needed to work productively in this repository.

## What this project is

A minimal full-stack chatbot that lets a user ask questions about a PDF document (a legal case, by default — `docs/MorseVsFrederick.pdf`). It's a reference/starter implementation, not a production app: error handling is intentionally thin, there's no test suite, and configuration is hardcoded in a few places rather than fully driven by env vars.

Stack: **Next.js 13 (pages router) + TypeScript + LangChain.js 0.0.33 + OpenAI + Pinecone (vector store) + Tailwind CSS**.

High-level flow:
1. `scripts/ingest-data.ts` loads a PDF, splits it into chunks, embeds the chunks with OpenAI embeddings, and upserts them into a Pinecone index/namespace. This is a one-off CLI script, run manually, not part of the running app.
2. The Next.js app (`pages/index.tsx`) renders a chat UI. On submit, it streams a response from `pages/api/chat.ts` via Server-Sent Events (`fetchEventSource`).
3. `pages/api/chat.ts` builds a `PineconeStore` retriever over the existing index/namespace and calls into `utils/makechain.ts`, which wires up a LangChain `ChatVectorDBQAChain` (condense-question chain + QA chain) against GPT-4, streaming tokens back to the client.

## Repository layout

```
pages/
  index.tsx          # Single-page chat UI (all client state/logic lives here)
  _app.tsx, _document.tsx
  api/chat.ts         # POST endpoint: SSE streaming chat completion over Pinecone-retrieved context
components/
  layout.tsx          # Page chrome (header/nav wrapper)
  ui/                 # LoadingDots, TextArea, accordion (Radix-based, shadcn-style) — generic, reusable
config/
  pinecone.ts          # PINECONE_INDEX_NAME / PINECONE_NAME_SPACE constants (edit these per-project)
utils/
  makechain.ts         # LangChain chain construction + prompts (CONDENSE_PROMPT, QA_PROMPT)
  pinecone-client.ts   # Initializes the singleton Pinecone client from env vars
  openai-client.ts     # Bare OpenAI LLM client (currently unused by the chat flow; chat.ts/makechain.ts construct their own)
  cn.ts                # clsx + tailwind-merge classname helper
scripts/
  ingest-data.ts       # CLI: PDF -> chunks -> embeddings -> Pinecone upsert
types/
  chat.ts              # Message type used by the UI
docs/
  *.pdf                # Source document(s) to ingest — swap in your own PDF here
styles/                # Tailwind base + CSS module files for the chat UI
visual-guide/           # Architecture diagram image referenced in README
```

## Environment & setup

Required env vars (see `.env.example`):
- `OPENAI_API_KEY`
- `PINECONE_API_KEY`
- `PINECONE_ENVIRONMENT`

`utils/pinecone-client.ts` throws at import time if Pinecone vars are missing, and `utils/openai-client.ts` throws if `OPENAI_API_KEY` is missing — both modules do top-level validation, so a missing env var fails fast at startup rather than on first request.

Package manager is **pnpm** (`pnpm-lock.yaml` is committed — don't introduce a package-lock.json/yarn.lock). Node `>=18` is required (`package.json#engines`).

## Common commands

```bash
pnpm install          # install deps
pnpm run dev           # start Next.js dev server
pnpm run build         # production build
pnpm run start         # run production build
pnpm run type-check    # tsc --noEmit
pnpm run lint          # eslint over ts/js/tsx
pnpm run format        # prettier --write over ts/js/tsx
pnpm run ingest        # tsx scripts/ingest-data.ts — embeds docs/*.pdf into Pinecone
```

There is no test suite in this repo. After making changes, run `pnpm run type-check` and `pnpm run lint` at minimum; for UI changes, run `pnpm run dev` and manually exercise the chat flow in a browser.

## Conventions

- **Prettier**: single quotes, trailing commas everywhere, 80-char print width, 2-space tabs (`.prettierrc`). Run `pnpm run format` rather than hand-formatting.
- **ESLint**: extends `next/core-web-vitals` only — no custom rules.
- **Imports**: use the `@/*` path alias (maps to repo root, see `tsconfig.json`) instead of relative `../../` paths for cross-directory imports.
- **Styling**: Tailwind utility classes for layout/spacing; CSS Modules (`styles/Home.module.css`, etc.) for the chat-specific visual styling that predates the Tailwind pass. `utils/cn.ts` (`clsx` + `tailwind-merge`) is the standard way to merge conditional class names — used in the Radix-based `components/ui/*` primitives.
- **TypeScript**: `strict: true`. Module system is ESM (`"type": "module"` in `package.json`).
- No comment-heavy style in source — keep additions terse and only comment non-obvious behavior, consistent with the existing code.

## Key implementation details worth knowing before editing

- **`utils/makechain.ts`** is the place to change the LLM model, temperature, prompts, or number of retrieved chunks (`k`). `modelName: 'gpt-4'` is hardcoded — swap to `gpt-3.5-turbo` if GPT-4 access isn't available. `CONDENSE_PROMPT` rewrites follow-up questions as standalone questions using chat history; `QA_PROMPT` is the actual answer-generation prompt and is the one most likely to need customizing per use case.
- **`config/pinecone.ts`** hardcodes `PINECONE_INDEX_NAME` and `PINECONE_NAME_SPACE` — these must match whatever index/namespace was used during ingestion, and must exist in the user's Pinecone dashboard (vector dimension 1536, matching OpenAI's embedding size).
- **Streaming** is implemented manually with raw SSE (`res.writeHead` + `res.write('data: ...')` in `chat.ts`, consumed by `@microsoft/fetch-event-source` in `pages/index.tsx`) — there's no use of Next.js streaming helpers or the Vercel AI SDK. The `[DONE]` sentinel string signals stream end; source documents are sent as a separate SSE message with a `sourceDocs` key before `[DONE]`.
- **Chat history** is plain client-side state (`history: [string, string][]` tuples of question/answer), sent back to the server on every request — there's no server-side session/persistence.
- **`utils/openai-client.ts`** exports an unused `openai` client; the actual chat flow constructs its own `OpenAIChat` instances inline in `makechain.ts`. Don't assume `openai-client.ts` is on the request path.
- **Ingestion (`scripts/ingest-data.ts`)** is a standalone script (immediately-invoked at the bottom of the file), not invoked by the Next.js app. It chunks documents in batches of 50 before upserting, per Pinecone's batch-size guidance. To ingest a different PDF, change `filePath` in this file and the constants in `config/pinecone.ts`, then `pnpm run ingest`.
- Dependency versions are pinned to an early LangChain.js API (`langchain@0.0.33`, deep imports like `langchain/llms`, `langchain/chains`, `langchain/vectorstores`). This predates LangChain's later package split (`@langchain/openai`, `@langchain/pinecone`, etc.) — don't "helpfully" upgrade these imports to modern LangChain APIs without being asked, since the whole chain-construction code in `makechain.ts` and the loaders/splitters in `ingest-data.ts` depend on this exact API shape.

## Things to be careful about

- Changing `config/pinecone.ts` values without re-running ingestion will silently break retrieval (empty/wrong context) rather than erroring loudly.
- `pages/api/chat.ts` and `scripts/ingest-data.ts` both construct a `PineconeStore`/index client per call — there's no caching/connection pooling concern to worry about, but also no batching beyond what's already there.
- The committed `docs/MorseVsFrederick.pdf` is sample content for the demo; treat it as a fixture, not something to "clean up."
