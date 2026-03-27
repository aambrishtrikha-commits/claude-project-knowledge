# Claude Project Knowledge Packs

Pre-built knowledge files for Claude Projects — drop into any project to give Claude instant expertise in your stack.

## How to Use

1. Create a Claude Project (claude.ai → Projects → New)
2. Download the knowledge pack for your stack
3. Add the `.md` files as project knowledge
4. Claude now understands your stack's conventions, gotchas, and best practices

## Knowledge Packs

| Pack | Stack | What Claude Learns |
|------|-------|-------------------|
| [React + Vite](packs/react-vite.md) | React 18, Vite, TailwindCSS | Component patterns, hooks, state management |
| [Next.js 15](packs/nextjs.md) | Next.js App Router | Server components, routing, data fetching |
| [Cloudflare Workers](packs/cloudflare-workers.md) | Workers, Hono, KV, R2 | Runtime limits, compatible libraries, deployment |
| [Supabase](packs/supabase.md) | PostgreSQL, RLS, Auth, Storage | Schema patterns, RLS rules, Edge Functions |
| [Python FastAPI](packs/python-fastapi.md) | FastAPI, Pydantic, SQLAlchemy | Async patterns, dependency injection, validation |
| [ElevenLabs Voice](packs/elevenlabs.md) | Voice agents, Web SDK, API | Agent config, embedding, troubleshooting |
| [Make.com](packs/make-com.md) | Automation scenarios | Module patterns, webhook handling, error handling |
| [TypeScript Strict](packs/typescript-strict.md) | TypeScript 5.5+ | Strict mode patterns, type utilities, no `any` |

## What Makes These Different

These aren't documentation summaries. They encode **practitioner knowledge** — the things you learn after shipping, not after reading docs:

- **Gotchas**: "bcrypt doesn't work on Cloudflare Workers" (use PBKDF2)
- **Conventions**: "Use Zustand for global state, useState for local"
- **Anti-patterns**: "Never expose SUPABASE_SERVICE_KEY to frontend"
- **Decisions**: "Use `jose` for JWT, not `jsonwebtoken`" (with explanation why)

## Topics

`claude` `claude-projects` `knowledge-base` `developer-tools` `react` `nextjs` `cloudflare` `supabase`

## License

MIT
