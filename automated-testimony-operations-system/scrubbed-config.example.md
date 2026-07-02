# Scrubbed Configuration Example

This file captures safe configuration patterns only. It is not copied from production and does not contain real client values.

## Environment Variables

```bash
# Browser-safe values
VITE_AUTH_PUBLIC_URL=https://YOUR_AUTH_PROJECT.example
VITE_AUTH_ANON_KEY=YOUR_PUBLIC_ANON_KEY
VITE_FORM_ID=YOUR_FORM_ID
VITE_FORM_API_KEY=REDACTED_FORM_API_KEY
VITE_AI_MODEL=PROVIDER/MODEL_NAME

# Server-only values
DATABASE_URL=https://YOUR_DATABASE_PROJECT.example
DATABASE_SERVICE_ROLE_KEY=REDACTED_SECRET
APP_URL=https://YOUR_APP_URL
INVITE_ADMIN_EMAILS=admin@example.com

# Approved sharing channel
MESSAGING_BOT_TOKEN=REDACTED_SECRET
MESSAGING_CHANNEL_ID=CLIENT_SERVICE_CHANNEL

# Email/digest delivery
EMAIL_API_KEY=REDACTED_SECRET
SUMMARY_EMAIL_FROM="Automated Testimony Operations <summaries@example.com>"
```

## Serverless Redirect Pattern

```toml
[build]
  command = "npm run build"
  publish = "dist"

[[redirects]]
  from = "/api/form/*"
  to = "https://FORM_PROVIDER_API.example/v1/:splat"
  status = 200
  force = true

[[redirects]]
  from = "/api/workspace"
  to = "/.netlify/functions/workspace"
  status = 200
  force = true

[[redirects]]
  from = "/api/summary-email"
  to = "/.netlify/functions/summary-email"
  status = 200
  force = true

[[redirects]]
  from = "/api/share-approved-item"
  to = "/.netlify/functions/share-approved-item"
  status = 200
  force = true

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

## Workspace Snapshot Schema Pattern

```sql
create table if not exists public.workspace_snapshots (
  workspace_id text primary key,
  headers jsonb not null default '[]'::jsonb,
  records jsonb not null default '[]'::jsonb,
  rules jsonb not null default '[]'::jsonb,
  summaries jsonb not null default '{}'::jsonb,
  shared_map jsonb not null default '{}'::jsonb,
  exceptional_map jsonb not null default '{}'::jsonb,
  delivery_map jsonb not null default '{}'::jsonb,
  last_fetched timestamptz,
  updated_at timestamptz not null default timezone('utc', now())
);

alter table public.workspace_snapshots enable row level security;
```

## Redaction Notes

- Real project names, organization names, account IDs, URLs, tokens, form IDs, channel IDs, and sender domains were removed.
- Production `.env` files were not included.
- Raw source files were not copied.
- This example is intended to show architecture and configuration shape only.

