# Cloudflare Workers — Project Knowledge

## Runtime Constraints
- CPU time: 10ms free, 50ms paid (per request)
- Memory: 128MB
- No Node.js `fs`, `crypto` (use Web Crypto API), `child_process`
- No `require()` — ESM only
- `fetch` is available globally

## Library Compatibility
| Library | Status | Alternative |
|---------|--------|------------|
| bcrypt | BROKEN — exceeds CPU limit | PBKDF2 via Web Crypto API |
| jsonwebtoken | BROKEN — needs Node crypto | jose |
| express | BROKEN — Node.js only | Hono.js |
| pg (node-postgres) | BROKEN — TCP sockets | Supabase client or Hyperdrive |
| axios | Works but unnecessary | Native fetch |
| zod | Works perfectly | — |

## Auth Pattern (Proven)
- Password hashing: PBKDF2, 100K iterations, SHA-256, Web Crypto API
- JWT: jose library, HS256
- Access token: 15 min expiry
- Refresh token: 7 day expiry, SHA-256 hash stored in DB, rotated every refresh
- Constant-time password comparison (bitwise XOR)

## CORS
Lock to specific origin via env var:
```typescript
cors({ origin: c.env.ALLOWED_ORIGIN })
```

## Deployment
- `wrangler.toml` for config (never put secrets here)
- `wrangler secret put SECRET_NAME` for secrets
- `wrangler dev` for local development
- `wrangler deploy` for production
