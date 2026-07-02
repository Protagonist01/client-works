# Client Works

A central, NDA-safe portfolio of freelance and agency client work by Protagonist01. This repository showcases business outcomes, architecture decisions, sanitized implementation patterns, and visual evidence without publishing proprietary client source code.

> Client names, private infrastructure details, credentials, raw source code, and protected business logic are intentionally excluded or anonymized.

## Project Matrix

| Project | Industry | Tech Stack | Key Deliverable | Deep Dive |
| --- | --- | --- | --- | --- |
| Automated Testimony Operations System | Faith-based nonprofit | React, TypeScript, Tailwind CSS, Supabase, serverless APIs, AI summaries, third-party form and messaging integrations | Designed and developed an authenticated dashboard that reduced a manual workflow previously handled by 10 people over a week to one person in under an hour. | [Case study](automated-testimony-operations-system/README.md) |
| Fruit Quality Prediction System | AgricTech, Research | FastAPI, React, Tailwind CSS, ONNX Runtime, scikit-learn, PostgreSQL, Vercel-style deployment | Full-stack ML web app for fruit ripeness classification, post-harvest quality prediction, charted forecasting, and prediction history. | [Case study](fruit-quality-prediction-system/README.md) |

## Repository Structure

```text
client-works/
|-- README.md
|-- .gitignore
`-- project-name/
    |-- README.md
    |-- architecture.md
    |-- scrubbed-config.example.yaml
    `-- screenshots/
```

## What Each Case Study Should Include

Each project folder should be self-contained and safe to share publicly:

| File or Folder | Purpose |
| --- | --- |
| `README.md` | STAR-format case study: Situation, Task, Action, Result |
| `architecture.md` or `architecture.png` | Sanitized architecture overview with private service names removed |
| `scrubbed-config.example.*` | Optional anonymized configuration, CI/CD, Docker, Terraform, or deployment sample |
| `screenshots/` | Optional approved screenshots, GIFs, mockups, or redacted workflow captures |
| `notes.md` | Optional private working notes; keep this ignored if it contains sensitive context |

## Safety Rules

- Do not upload raw proprietary client source code.
- Do not include secrets, tokens, API keys, private URLs, client databases, production logs, or internal documentation.
- Replace client names with neutral labels unless the client has approved public attribution.
- Convert implementation details into architecture notes, generic snippets, and decision records.
- Prefer outcomes over internals: performance gains, reliability improvements, delivery speed, adoption, revenue impact, or operational savings.
- Get explicit permission before publishing real screenshots, logos, brand assets, or product names.

## Case Study Template

Use this outline in each project folder:

```md
# Project Name

## Summary

One or two sentences describing the client problem, your role, and the result without revealing protected information.

## Situation

What business or technical problem existed before the work began?

## Task

What were you responsible for delivering?

## Action

What architecture, tooling, implementation strategy, tradeoffs, and engineering decisions mattered most?

## Result

What changed after delivery? Include verified metrics where available.

## Tech Stack

- Frontend:
- Backend:
- Database:
- Infrastructure:
- Integrations:

## Evidence

- Architecture: `architecture.md`
- Screenshots: `screenshots/`
- Sanitized examples: `scrubbed-config.example.*`

## Redaction Notes

List what was anonymized, removed, or generalized for public sharing.
```

## Preparing a New Project

Use a private project-preparation prompt from inside the original project workspace. Then copy only the generated, sanitized case-study folder into this repository.
