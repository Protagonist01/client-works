# Automated Testimony Operations System

## Summary

Automated Testimony Operations System is a private operations dashboard built for a church organization in the faith-based nonprofit sector. The system centralizes testimony submissions, review workflows, AI-assisted summaries, team access, analytics, and approved sharing into a single authenticated web application.

The public case study is sanitized for portfolio use. It describes the architecture, engineering decisions, and outcomes without exposing client-specific source code, credentials, private URLs, customer data, or internal operating details.

## Situation

The organization had a high-volume testimony review process that required significant manual effort across a team. Submissions needed to be collected, reviewed, summarized, categorized, tracked, and prepared for sharing across communication channels.

Before automation, this work could involve a team of 10 people working for a week.

## Task

The task was to design and develop a secure, browser-based system that could:

- Ingest testimony submissions from a form provider.
- Let authenticated users review and filter submissions.
- Generate readable summaries for operational review.
- Track which testimonies had been approved or shared.
- Support team access through invite-based authentication.
- Persist shared workspace state across devices.
- Provide analytics and evidence views for operational follow-up.
- Keep secrets, service-role credentials, and third-party API keys outside the browser where required.

## Action

I designed and developed the system as a React and TypeScript dashboard backed by serverless API handlers and a managed database service.

Key implementation work included:

- Built a Vite, React, TypeScript, and Tailwind CSS frontend for live review, filtering, category analytics, summaries, sharing status, and team workflows.
- Integrated a form provider API for submission ingestion.
- Added AI-assisted summary generation through a model gateway, with fallback behavior when the summarization provider is not configured.
- Implemented authenticated serverless endpoints for workspace persistence, summary email delivery, team invitations, and approved channel posting.
- Used a managed backend/database service for authentication, invite flows, and persisted workspace snapshots.
- Added local browser persistence as a fallback cache so users could continue working if the shared workspace endpoint was temporarily unavailable.
- Supported deployment through serverless platforms with sanitized environment-variable based configuration.

## Result

The system reduced a manual testimony operations workflow from work previously handled by a team of 10 people over a week to one person completing the work in under an hour.

Additional safe outcomes:

- Centralized testimony review and tracking in one authenticated workspace.
- Reduced duplicate manual review through persisted status maps and summaries.
- Improved operational visibility through analytics, filters, and sharing status views.
- Created reusable serverless boundaries for secure third-party integrations.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | Vite, React, TypeScript, Tailwind CSS |
| UI and charts | lucide-react, Recharts |
| Authentication | Managed auth service with invite-based access |
| Persistence | Managed database via serverless backend |
| Form ingestion | Third-party form API |
| AI summaries | Model gateway API |
| Notifications/sharing | Messaging platform bot API |
| Email/digest delivery | Transactional email API |
| Deployment | Serverless hosting, Netlify/Vercel-compatible routes |

## Architecture Overview

The system separates browser UI concerns from privileged backend operations. The frontend handles review workflows, local state, filtering, analytics, and user interactions. Serverless API routes handle authenticated requests, private credentials, database writes, invitation flows, outbound channel posting, and email delivery.

Sensitive operations use server-side environment variables and authenticated API boundaries. Public browser configuration is limited to values intended for client-side use.

See [architecture.md](architecture.md) for the sanitized architecture diagram.

## Key Engineering Decisions

| Decision | Rationale |
|---|---|
| Serverless API boundary for privileged operations | Keeps service-role credentials, bot tokens, and email API keys out of browser code. |
| Shared handler layer for platform adapters | Allows Vercel and Netlify style functions to reuse backend logic. |
| Workspace snapshot persistence | Preserves summaries, category rules, shared status, and fetched submission state across devices. |
| Local persistence fallback | Keeps the dashboard usable when the shared persistence API is temporarily unavailable. |
| Invite-based authentication | Restricts access to authorized team members while supporting distributed operational work. |
| Configurable categorization rules | Lets the workflow adapt to changing testimony categories without rebuilding the app. |
| AI-assisted summaries with manual review | Speeds up digest preparation while keeping human review in the loop. |

## Evidence

Approved screenshots are stored in [screenshots/](screenshots/).

Included visual evidence:

- Dashboard and review workflow screenshots.
- Summary and filtering screens.
- Operational tracking views.

Configuration evidence is summarized in [scrubbed-config.example.md](scrubbed-config.example.md). It uses placeholders only and does not include real credentials, domains, account IDs, client identifiers, form IDs, or API keys.

## Redaction Notes

Excluded for safety:

- Raw proprietary application source files.
- `.env` and any live environment values.
- Logs and generated output artifacts.
- Internal project notes that may contain client-specific planning details.
- Database dumps, production records, testimony text, phone numbers, names, emails, account IDs, and private URLs.
- Client-specific branding and organization identifiers, except where already present in approved screenshots.

Public-safe substitutions:

- Client name: `Confidential Church Organization`.
- Industry: `Faith-based nonprofit`.
- Private service names: replaced with generic service labels.
- Secrets and tokens: replaced with placeholders such as `REDACTED_SECRET`.
- URLs and bucket names: replaced with placeholders such as `YOUR_APP_URL` and `EXAMPLE_BUCKET_NAME`.

