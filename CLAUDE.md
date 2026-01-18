# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

UIGen is an AI-powered React component generator with live preview. It allows users to describe React components in natural language and generates them with real-time preview capabilities. The app uses a virtual file system (no files written to disk) and can operate with or without an Anthropic API key.

## Development Commands

### Setup
```bash
npm run setup
```
Installs dependencies, generates Prisma client, and runs database migrations. Run this first.

### Development Server
```bash
npm run dev
```
Starts Next.js dev server with Turbopack at http://localhost:3000

### Testing
```bash
npm test              # Run all tests with Vitest
npm test -- <file>    # Run specific test file
```
Tests use Vitest with jsdom environment and React Testing Library.

### Database
```bash
npx prisma migrate dev        # Create and apply new migration
npm run db:reset             # Reset database (WARNING: destructive)
npx prisma generate          # Regenerate Prisma client
npx prisma studio            # Open database GUI
```

Prisma client is generated to `src/generated/prisma/` (non-standard location).

### Build
```bash
npm run build    # Production build
npm start        # Start production server
npm run lint     # Run ESLint
```

## Architecture

### Core Concept: Virtual File System

The application's key architectural feature is the `VirtualFileSystem` class (`src/lib/file-system.ts`), which maintains an in-memory file tree. This enables:
- Real-time component generation and editing without disk I/O
- Serialization/deserialization for database persistence
- File operations (create, edit, delete, view) via AI tools

### AI Integration Flow

1. **Chat API Route** (`src/app/api/chat/route.ts`):
   - Receives user messages and current virtual filesystem state
   - Prepends system prompt from `src/lib/prompts/generation.tsx`
   - Uses Vercel AI SDK's `streamText` with either Claude or mock provider
   - Provides two AI tools: `str_replace_editor` and `file_manager`

2. **AI Tools** (`src/lib/tools/`):
   - `str-replace.ts`: File viewing, creation, string replacement, insertion, undo
   - `file-manager.ts`: List files, create directories, delete files/directories
   - Both operate on the VirtualFileSystem instance

3. **Provider System** (`src/lib/provider.ts`):
   - Uses Claude Haiku 4.5 when `ANTHROPIC_API_KEY` is set
   - Falls back to `MockLanguageModel` that returns static code when no API key
   - Mock provider limits to 4 steps vs. 40 for real model

### Data Persistence

- **Database**: SQLite via Prisma with two models:
  - `User`: Authentication (email/password with bcrypt)
  - `Project`: Stores serialized messages and VirtualFileSystem state as JSON strings

- **Sessions**: JWT-based authentication using jose library (`src/lib/auth.ts`)
  - 7-day token stored in httpOnly cookie
  - Middleware (`src/middleware.ts`) protects `/api/projects` and `/api/filesystem`

- **Anonymous Users**: Tracked via `anon-work-tracker.ts` to enforce project limits

### Frontend Structure

- **Next.js 15 App Router** with React 19 and TypeScript
- **Main Page Routes**:
  - `/` - Landing/signup page
  - `/[projectId]` - Project workspace with chat and preview

- **Key Component Groups**:
  - `components/chat/`: Chat interface, message list, markdown rendering
  - `components/editor/`: Code editor (Monaco), file tree viewer
  - `components/preview/`: Component preview with Babel standalone transpilation
  - `components/auth/`: Login/signup forms

- **Server Actions** (`src/actions/`):
  - `create-project.ts`, `get-project.ts`, `get-projects.ts`
  - Handle project CRUD operations

### State Management

- Uses React Context (`src/lib/contexts/`) for shared state
- VirtualFileSystem state maintained client-side and synced to server on completion
- Vercel AI SDK's `useChat` hook manages streaming AI responses

## Important Patterns

### Import Aliases
The AI generates components using `@/` import alias (configured in `tsconfig.json`):
```tsx
import Calculator from '@/components/Calculator'
```

### Root File Requirement
Every project must have `/App.jsx` as the root component with a default export. This is the entrypoint for the preview system.

### Styling
All components use Tailwind CSS v4 (`@tailwindcss/postcss`). No hardcoded styles or separate HTML files.

### API Key Optional
The app works without `ANTHROPIC_API_KEY` by using static component generation. Check `process.env.ANTHROPIC_API_KEY` presence to determine behavior.

## Environment Variables

Required in `.env`:
```
ANTHROPIC_API_KEY=""  # Optional: enables real AI generation
JWT_SECRET=""         # Optional: defaults to 'development-secret-key'
```

## Tech Stack Notes

- **Next.js 15**: Uses App Router, Server Actions, and Turbopack
- **Prisma**: Custom output path `src/generated/prisma/`
- **Tailwind CSS v4**: New architecture with `@tailwindcss/postcss`
- **Vercel AI SDK**: Handles streaming, tool calling, and response management
- **Monaco Editor**: Code editor with syntax highlighting
- **Babel Standalone**: Client-side JSX transpilation for preview
