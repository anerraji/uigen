# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
npm run dev          # Start dev server (Turbopack) — requires cross-env on Windows
npm run build        # Production build
npm run start        # Run production server
npm run test         # Run Vitest
npm run setup        # Install deps + generate Prisma client + run migrations
npm run db:reset     # Reset SQLite database (destructive)
npx vitest run src/components/chat/__tests__/ChatInterface.test.tsx  # Run single test file
npx prisma studio    # Open DB GUI
```

`NODE_OPTIONS="--require ./node-compat.cjs"` is prepended to all server scripts — this polyfill deletes global `localStorage`/`sessionStorage` on the server side to fix Next.js 15 / Node 25+ SSR crashes.

## Environment

Copy `.env` and set `ANTHROPIC_API_KEY`. Without it, the app falls back to a `MockLanguageModel` that returns static sample components — the UI works fully without a key.

## Architecture

**UIGen** is an AI-powered React component generator with live preview. Users describe components in a chat interface; Claude generates JSX files into a virtual file system; changes render in a live preview via Babel.

### Request Flow

1. User sends message → `POST /api/chat` (`src/app/api/chat/route.ts`)
2. Vercel AI SDK streams response from Claude (`claude-haiku-4-5`) with tool calls
3. Claude calls `str_replace_editor` (create/view/edit files) and `file_manager` (rename/delete)
4. Tools mutate the in-memory `VirtualFileSystem` (`src/lib/file-system.ts`)
5. `onFinish` saves messages + serialized FS to Prisma `Project.data` (JSON)
6. Frontend renders updated files via `PreviewFrame` (Babel standalone compilation)

### Key Abstractions

**Virtual File System** (`src/lib/file-system.ts`): In-memory only — no disk writes. Serialized to JSON for DB persistence. Shared via `FileSystemContext` (`src/lib/contexts/file-system-context.tsx`).

**LLM Provider** (`src/lib/provider.ts`): Returns real Anthropic client or `MockLanguageModel`. Prompt caching is enabled (ephemeral cache on system message). Max tokens: 10,000. Max steps: 40 (real) / 4 (mock).

**Server Actions** (`src/actions/`): Auth (`signUp`, `signIn`, `signOut`, `getUser`) and project CRUD. Auth actions set/clear HttpOnly JWT cookies.

**Authentication** (`src/lib/auth.ts`): JWT in HttpOnly cookie (`auth-token`), 7-day expiry. Middleware at `src/middleware.ts` protects `/api/projects/*` and `/api/filesystem/*`. Anonymous users can work freely; their work is tracked in localStorage (`src/lib/anon-work-tracker.ts`) and imported as a project on sign-in.

**System Prompt** (`src/lib/prompts/generation.tsx`): Instructs Claude to use Tailwind CSS, produce JSX (not TSX), and always keep a root `/App.jsx` file.

### Routing

- `/` — Home: redirects authenticated users with projects to `/{projectId}`; creates a new project for new authenticated users; shows anonymous workspace otherwise
- `/[projectId]` — Protected project view; loads FS + messages from DB
- `/api/chat` — Streaming AI endpoint

### Database

SQLite via Prisma. Schema: `User` (email + bcrypt password) → `Project` (name, messages JSON, data JSON). Generated client outputs to `src/generated/prisma`. Migrations in `prisma/migrations/`.

### UI Layout

Three-panel layout (resizable via `react-resizable-panels`): Chat (left, 35%) | Preview or Code Editor (right, 65%). Code editor tab shows FileTree (30%) + Monaco editor (70%). shadcn/ui components live in `src/components/ui/`.

### Path Alias

`@/*` maps to `src/*`.

## Database

The database schema is defined in the `prisma/schema.prisma` file. Reference it anytime you need to understand the structure of data stored in the database.

## Code Style

Use comments sparingly. Only comment complex code.
