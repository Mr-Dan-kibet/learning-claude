# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run setup        # First-time setup: install deps + prisma generate + migrate
npm run dev          # Dev server with Turbopack (http://localhost:3000)
npm run build        # Production build
npm run lint         # ESLint
npm test             # Vitest (all tests)
npx vitest run src/path/to/test.ts  # Run a single test file
npm run db:reset     # Reset SQLite database (destructive)
```

Dev requires `NODE_OPTIONS='--require ./node-compat.cjs'` — this is baked into the npm scripts for Node.js compatibility.

## Environment

Create a `.env` file with:
- `ANTHROPIC_API_KEY` — if absent, the app uses `MockLanguageModel` (static responses, no LLM calls)
- `JWT_SECRET` — defaults to `"development-secret-key"` if unset

## Architecture

### Virtual File System (VFS)
The core abstraction. `src/lib/file-system.ts` implements an in-memory `VirtualFileSystem` class — generated React files are never written to disk. The VFS is serialized as `Record<string, FileNode>` (JSON) for persistence in the database and transmission to the API route.

### Data Flow
1. User sends chat message → `ChatContext` (`src/lib/contexts/chat-context.tsx`) calls `POST /api/chat` with message history + serialized VFS
2. API route (`src/app/api/chat/route.ts`) reconstructs the VFS, calls Claude (or mock) with two tools: `str_replace_editor` and `file_manager`
3. Claude streams back tool calls → Vercel AI SDK forwards them to the client via `onToolCall`
4. `FileSystemContext.handleToolCall` applies tool calls (create/edit/delete/rename) to the client-side VFS
5. `PreviewFrame` (`src/components/preview/PreviewFrame.tsx`) watches `refreshTrigger` from `FileSystemContext`, transpiles all JSX/TSX files using Babel standalone, builds an ES module import map with blob URLs, and renders in a sandboxed iframe

### AI Tools
- **`str_replace_editor`**: `command: "create" | "str_replace" | "insert"` — operates on VFS files. Built in `src/lib/tools/str-replace.ts`.
- **`file_manager`**: `command: "rename" | "delete"` — renames/deletes VFS entries. Built in `src/lib/tools/file-manager.ts`.

### Preview Pipeline
`src/lib/transform/jsx-transformer.ts` handles the browser-side compilation:
1. Each `.jsx/.tsx/.js/.ts` file is Babel-transformed to ES modules
2. Each transformed file becomes a blob URL
3. An import map maps file paths (and `@/` aliases) to their blob URLs
4. Third-party imports (e.g. `lucide-react`) are proxied to `esm.sh`
5. Missing local imports get auto-generated placeholder modules
6. The iframe uses `srcdoc` with `<script type="importmap">` + `<script type="module">` that imports and renders the entry point (`/App.jsx` by default)
7. Tailwind CSS CDN is injected into the preview iframe

### Authentication & Persistence
- JWT sessions via `jose`, stored as httpOnly cookie (`auth-token`), 7-day expiry. `src/lib/auth.ts` is `server-only`.
- `src/middleware.ts` verifies the JWT on protected routes.
- Prisma + SQLite (`prisma/dev.db`). Prisma client is generated to `src/generated/prisma/`.
- `Project` model stores `messages` and `data` (serialized VFS) as JSON strings. Only authenticated users get persistence; anonymous work is tracked in localStorage via `src/lib/anon-work-tracker.ts`.

### Context Hierarchy
`FileSystemProvider` wraps `ChatProvider`. `ChatProvider` depends on `useFileSystem()` to serialize the VFS into each API request body and to route tool call results back into the VFS.

### Provider / Mock
`src/lib/provider.ts` exports `getLanguageModel()`. With `ANTHROPIC_API_KEY` set it returns `anthropic("claude-haiku-4-5")`; without it, returns `MockLanguageModel` which streams static hardcoded component code without hitting any API.

### Tests
Tests are colocated in `__tests__/` directories next to source files. Vitest runs in a jsdom environment (`vitest.config.mts`).

## Database Schema
The database schema is defined in `prisma/schema.prisma`. Always reference it when understanding the structure of data stored in the database.
