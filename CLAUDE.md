# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe components in natural language; the AI (Claude Haiku 4.5) generates working React/JSX code backed by a virtual file system and rendered in real-time.

## Commands

```bash
npm run dev          # Start dev server (Next.js + Turbopack)
npm run dev:daemon   # Start dev server in background (output → logs.txt)
npm run build        # Production build
npm run start        # Production server (requires build first)
npm run lint         # ESLint via Next.js
npm test             # Run all tests (Vitest)
npm test -- path/to/file   # Run a single test file
npm run setup        # First-time setup: install + Prisma generate + migrate
npm run db:reset     # Reset SQLite database (destructive)
```

Environment: set `ANTHROPIC_API_KEY` in `.env`. Without it, the app falls back to a mock provider that returns static templates.

## Architecture

### Core Data Flow

```
User chat message
  → POST /api/chat (src/app/api/chat/route.ts)
  → Language model (Claude or Mock via src/lib/provider.ts)
  → Tool calls: str_replace_editor / file_manager
  → Virtual File System (src/lib/file-system.ts)
  → FileSystemContext broadcasts changes
  → PreviewFrame (src/components/preview/PreviewFrame.tsx) transpiles JSX via Babel and renders live
```

### Virtual File System (`src/lib/file-system.ts`)

The central abstraction. All generated code lives in memory — nothing writes to disk. Supports full CRUD + rename. Serializes to JSON for database persistence. The AI always targets `/App.jsx` as the component entrypoint and uses `@/` import aliases within the virtual FS.

### AI Integration (`src/app/api/chat/route.ts` + `src/lib/provider.ts`)

- Uses Vercel AI SDK's `streamText()` with up to 40 tool-call steps per request
- Two tools given to the model: `str_replace_editor` (targeted string replacement) and `file_manager` (create/rename/delete files)
- `provider.ts` abstracts between real Anthropic API and `MockLanguageModel` (used when no API key). The mock returns static templates (Counter, Form, Card) and simulates 4 tool-call steps
- Anthropic ephemeral prompt caching is enabled on the system message to reduce token costs across turns
- Project is saved to the database in the `onFinish` callback only if the user is authenticated; anonymous sessions stay in-memory
- System prompt (`src/lib/prompts/generation.tsx`) enforces `/App.jsx` as the entrypoint and includes detailed visual design guidelines (Linear/Vercel/Stripe aesthetic — intentionally avoids generic Tailwind patterns)

### Authentication & Persistence

- JWT sessions stored as httpOnly cookies (`src/lib/auth.ts`)
- Server actions for sign-up/sign-in/sign-out in `src/actions/index.ts`
- Projects (chat messages + serialized file system) saved to SQLite via Prisma
- Anonymous users get a full in-memory experience; projects only persist for authenticated users

### Preview Transpilation (`src/components/preview/PreviewFrame.tsx`)

The preview renders inside an `<iframe>` using a two-step process:
1. Each virtual file is transpiled by Babel (via `@babel/standalone` in-browser) and turned into a blob URL
2. An import map resolves `@/`-prefixed virtual file paths to those blob URLs; third-party packages resolve via `esm.sh` CDN

Entry point detection tries `/App.jsx`, `/App.tsx`, `/index.jsx`, `/index.tsx`, `/src/App.jsx`, `/src/App.tsx`, then falls back to the first `.jsx`/`.tsx` file found. Syntax errors surface as an in-frame error display rather than a crash.

`FileSystemContext` uses a numeric `refreshTrigger` counter to signal consumers (PreviewFrame, FileTree) that files have changed, avoiding object identity issues.

### UI Layout (`src/app/main-content.tsx`)

Resizable four-panel layout: Chat | File Tree | Monaco Editor | Live Preview. All panels are client components; data flows through `ChatProvider` and `FileSystemProvider` contexts.

## Key Files

| File | Role |
|------|------|
| `src/app/api/chat/route.ts` | Chat API endpoint — AI orchestration, tool calling, project saving |
| `src/lib/file-system.ts` | Virtual file system — core of all code generation |
| `src/lib/provider.ts` | LLM abstraction — real Claude or mock |
| `src/lib/prompts/generation.tsx` | System prompt defining component generation rules |
| `src/components/preview/PreviewFrame.tsx` | Transpiles and renders generated JSX live |
| `src/lib/transform/jsx-transformer.ts` | Babel-based JSX→JS transpilation |
| `src/lib/contexts/` | React contexts for chat and file system state |
| `prisma/schema.prisma` | `User` and `Project` models (SQLite) |

## Conventions

- `"use client"` on all interactive components; pages and layouts are server components by default
- Styling exclusively with Tailwind CSS v4; UI primitives from Radix UI (shadcn/ui pattern)
- Path alias `@/` maps to `src/` — used everywhere in imports
- Tests use Vitest + jsdom + Testing Library, colocated in `__tests__/` folders next to source; `vite-tsconfig-paths` provides `@/` alias resolution in tests
- `node-compat.cjs` patches away `localStorage`/`sessionStorage` globals during SSR to prevent errors on Node.js 25+ where these exist but are non-functional
