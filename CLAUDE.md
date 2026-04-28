# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. Users describe a component in a chat interface, Claude generates it using tools, and the result is previewed live in an iframe — all without writing files to disk (virtual file system).

## Commands

```bash
# First-time setup
npm run setup          # Install deps + Prisma generate + migrate

# Development
npm run dev            # Next.js dev server with Turbopack (localhost:3000)

# Production
npm run build
npm run start

# Quality
npm run lint           # ESLint via Next.js

# Testing
npm run test           # Vitest

# Database
npm run db:reset       # Destructive — resets SQLite database
```

To run a single test: `npx vitest run path/to/test.ts`

## Environment Variables

- `ANTHROPIC_API_KEY` — Optional. When set, uses real Claude API (`claude-haiku-4-5`). Without it, a `MockLanguageModel` returns hardcoded Counter/Form/Card components.
- `JWT_SECRET` — Session signing. Defaults to a dev key.

## Architecture

### Data Flow

1. User types in `ChatInterface` → `ChatProvider` (wraps Vercel AI SDK's `useChat`)
2. POST to `/api/chat` — sends conversation history + serialized virtual file system
3. Claude streams a response and calls tools (`str_replace_editor`, `file_manager`)
4. `FileSystemContext` intercepts tool calls, updates the in-memory virtual FS
5. `PreviewFrame` detects changes, transforms files via Babel (JSX → JS), builds import maps with CDN URLs (esm.sh), renders into an `<iframe>`

### Key Abstractions

**Virtual File System** (`src/lib/file-system.ts`) — All files live in memory (`VirtualFileSystem` class). No disk writes. Serialized to JSON and sent to the API on each request so Claude has full context.

**AI Tools** — Claude modifies files via two structured tools:
- `str_replace_editor` (`src/lib/tools/str-replace.ts`) — view, create, str_replace, insert, undo_edit
- `file_manager` (`src/lib/tools/file-manager.ts`) — rename, delete

**JSX Transformer** (`src/lib/transform/jsx-transformer.ts`) — Transpiles React/TypeScript using Babel in-browser. Resolves `@/` aliases, maps npm imports to `esm.sh` CDN URLs, and produces blob URLs for iframe module loading.

**LLM Provider** (`src/lib/provider.ts`) — Single place that decides real vs. mock Claude. The system prompt lives in `src/lib/prompts/generation.tsx`.

**Persistence** — SQLite via Prisma. The database schema is defined in `prisma/schema.prisma` — reference it whenever you need to understand the structure of stored data. `User` → many `Project`s; a Project stores messages and file system state as JSON strings. Only saved when authenticated.

### Context Providers

- `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`) — owns the `VirtualFileSystem` instance, exposes selected file, handles tool call execution
- `ChatContext` (`src/lib/contexts/chat-context.tsx`) — wraps `useChat`, passes file system state to the API, forwards tool results back to the context

### Auth

JWT sessions in HTTP-only cookies (7-day expiry). Server actions in `src/actions/index.ts` handle sign-up, sign-in, sign-out. Middleware (`src/middleware.ts`) protects routes.

### UI Structure

`src/app/main-content.tsx` is the root shell — a three-panel layout (Chat | Code editor | Preview) using `react-resizable-panels`. The Monaco editor (`src/components/editor/CodeEditor.tsx`) and file tree (`src/components/editor/FileTree.tsx`) work against the virtual FS.

## Code Style

Use comments sparingly. Only comment complex or non-obvious code.

## Path Alias

`@/` maps to `src/`. Used everywhere in imports and must be resolved specially in the Babel transformer for preview.

## Tech Stack

- **Framework:** Next.js 15 App Router, React 19, TypeScript (strict)
- **Styling:** Tailwind CSS v4, shadcn/ui (Radix UI primitives)
- **AI:** Anthropic Claude via `@ai-sdk/anthropic` + Vercel AI SDK streaming
- **Editor:** Monaco Editor
- **Database:** Prisma + SQLite
- **Testing:** Vitest + React Testing Library (jsdom)
