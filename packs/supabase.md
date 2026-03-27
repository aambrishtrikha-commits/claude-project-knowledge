# Supabase — Project Knowledge

## Schema Rules
- All PKs: `UUID DEFAULT uuid_generate_v4()`
- All tables: `created_at TIMESTAMPTZ DEFAULT NOW()`, `updated_at` with trigger
- Soft deletes only: `is_active BOOLEAN DEFAULT true`
- Enums for all status/type fields
- Index every FK column
- RLS enabled on EVERY table — no exceptions

## RLS Patterns
- Service key (backend): bypasses all RLS
- User auth: `auth.uid()` matches user_id column
- Multi-tenant: org_id IN (user's org memberships)
- NEVER expose service key to frontend

## Common Gotchas
- Forgetting `ALTER TABLE x ENABLE ROW LEVEL SECURITY` → data exposed
- No policy = no access (not all access)
- `auth.uid()` is NULL for anonymous requests
- Free tier: 2 projects max
