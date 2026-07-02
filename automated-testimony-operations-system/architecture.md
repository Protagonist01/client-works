# Architecture Overview

This is a sanitized architecture summary for a private testimony operations dashboard. It describes boundaries and data flow without exposing proprietary source code, private service names, production URLs, credentials, or client-specific identifiers.

## System Diagram

```mermaid
flowchart LR
  User["Authenticated Team Member"] --> UI["React Operations Dashboard"]
  UI --> FormAPI["Form Provider API"]
  UI --> Auth["Managed Auth Client"]
  UI --> API["Serverless API Layer"]

  API --> DB["Managed Database / Workspace Snapshots"]
  API --> AuthAdmin["Auth Admin API"]
  API --> Email["Transactional Email Provider"]
  API --> Channel["Approved Sharing Channel"]

  UI --> AI["AI Summary API"]

  DB --> API
  Auth --> API
```

## Boundary Summary

| Boundary | Responsibility |
|---|---|
| Browser frontend | Review dashboard, filters, analytics, category rules, summary views, local fallback state, and user interactions. |
| Serverless API layer | Authenticated persistence, invite operations, summary email sending, approved channel posting, and platform-specific routing. |
| Managed auth | User sessions, sign-in, password setup, invite-based access. |
| Managed database | Shared workspace snapshots, saved form profiles, generated summaries, category rules, shared flags, exceptional flags, and delivery status. |
| Form provider | Source of testimony submissions. |
| AI provider | Generates draft summaries for human review. |
| Messaging/email providers | Delivers approved summaries or posts after authenticated user action. |

## Data Flow

1. An authenticated user opens the dashboard.
2. The frontend loads saved workspace state through an authenticated serverless endpoint.
3. The frontend fetches submissions from the configured form provider.
4. The dashboard normalizes submission fields for review, filtering, analytics, and summaries.
5. Users generate or review AI-assisted summaries.
6. Workspace state is saved back through the serverless API.
7. Approved items can be sent to a configured sharing channel or exported into digest formats.
8. Local browser storage remains available as a fallback when the shared persistence endpoint is unavailable.

## Security Notes

- Service-role database keys are server-side only.
- Messaging bot tokens and transactional email keys are server-side only.
- Browser-exposed variables are limited to values intended for client-side use.
- Authenticated API routes validate user sessions before privileged actions.
- This public case study omits source files, raw submissions, private URLs, production logs, and real credentials.

## Reusable Patterns

- Shared business logic behind multiple serverless platform adapters.
- Snapshot-style persistence for collaborative dashboard state.
- Human-in-the-loop AI summary workflow.
- Rule-based categorization layered over raw form submissions.
- Local persistence fallback for operational continuity.
- Sanitized configuration through environment variables.

