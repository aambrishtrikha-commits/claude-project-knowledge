# React + Vite — Project Knowledge

## Stack
React 18 + Vite + TailwindCSS + Zustand + TanStack Query + Axios

## Conventions
- Components: PascalCase, one per file, in `src/components/`
- Pages: in `src/pages/`, one per route
- Hooks: `use*` prefix, in `src/hooks/`
- Utilities: in `src/lib/`
- State: Zustand for global, useState for local, TanStack Query for server
- Styling: Tailwind utility classes only, no CSS modules
- API: All calls through `src/lib/api.ts` (Axios instance)

## TanStack Query Config
```typescript
staleTime: 2 * 60 * 1000,  // 2 minutes
retry: 1,
refetchOnWindowFocus: false
```

## Zustand Auth Pattern
- Persist to localStorage: user + refreshToken
- DO NOT persist: accessToken (memory only)
- Axios interceptor: auto-refresh on 401, queue concurrent requests

## Build
- `sourcemap: false` in production
- Manual chunks: vendor, query, state
- No `console.log` in production
