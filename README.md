# FinFox — AI-First Personal Finance App

FinFox is an AI-first personal finance app that securely connects to a user’s bank accounts via **Plaid**, syncs accounts and transactions, and turns that data into clear insights and next actions through dashboards, alerts, and a conversational assistant (“Ask Fox”).

## What it does (high level)

- **Authentication** (JWT-based)
- **Plaid Link** account connection + **transaction syncing**
- **Recurring transactions** and balances
- **Alerts/monitoring** for financial events
- **Ask Fox**: chat-based finance copilot (LLM-backed) that can pull relevant user context from stored financial data
- **API-first backend** documented with an OpenAPI schema

## Technical highlights (what’s interview-relevant)

- Cursor-based transaction sync and webhook-driven updates (incremental reconciliation)
- Sensitive data handling (encrypted fields for selected financial metadata)
- Background/scheduled jobs (monitoring/fraud-style checks + alert triggers)
- Full-stack integration: backend API + frontend UI + external provider (Plaid)

## Tech stack

- **Backend**: Django + Django REST Framework
- **Auth**: JWT
- **Docs**: OpenAPI (drf-yasg schema)
- **Integrations**: Plaid
- **Frontend**: Next.js
- **Database**: PostgreSQL (typical deployment; local/test modes supported)

## Source code access

This is a **private project**. The source code is not publicly available.

If you’re a recruiter/hiring manager and would like access to the original repository, email **`contact.nirmankhadka@gmail.com`** and I can provide an invite upon request.

