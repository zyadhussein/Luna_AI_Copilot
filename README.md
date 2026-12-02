# Luna AI Copilot

Luna is a production-minded AI hospitality operations copilot built with a local LLM, RAG, tool calling, human approval gates, persistent conversation state, analytics, and automated evaluations.

## Features

- Local LLM inference with Gemma via LM Studio
- Multi-step tool calling
- Retrieval-Augmented Generation for policies
- PostgreSQL-backed operational data
- Persistent conversation history
- Structured conversation state
- Human confirmation for sensitive actions
- Booking creation and cancellation
- Availability and pricing tools
- Usage analytics
- Automated evaluation suite
- React + TypeScript frontend
- FastAPI backend
- Alembic database migrations

## Architecture

```mermaid
flowchart TD

    U[User] --> FE[React + TypeScript<br/>Luna Web UI]

    FE -->|REST API| API[FastAPI Backend]

    API --> AGENT[Luna Agent Orchestrator]

    AGENT --> LLM[Gemma 4<br/>LM Studio]
    AGENT --> RAG[RAG Retrieval<br/>Nomic Embeddings]
    AGENT --> TOOLS[Operational Tools]

    RAG --> POLICIES[Hospitality Policy Documents]

    TOOLS --> BOOKING[Booking Service]
    TOOLS --> QUOTE[Quote Service]
    TOOLS --> AVAIL[Availability Service]

    BOOKING --> DB[(PostgreSQL)]
    QUOTE --> DB
    AVAIL --> DB

    AGENT --> STATE[Conversation State]
    STATE --> DB

    AGENT --> APPROVAL[Human Approval Gate]
    APPROVAL --> PENDING[Pending Actions]
    PENDING --> DB

    APPROVAL -->|User confirms| BOOKING

    BOOKING -->|Booking Created Event| N8N[n8n Automation]

    N8N --> EMAIL[Email Notification]

    API --> ANALYTICS[Agent Analytics]
    ANALYTICS --> DB
```
### Development & CI

```mermaid
flowchart LR

    DEV[Developer] --> GIT[Feature Branch]
    GIT --> PR[Pull Request]

    PR --> CI[GitHub Actions]

    CI --> TESTS[Pytest]
    CI --> LINT[Frontend Lint]
    CI --> BUILD[Production Build]

    TESTS --> PASS{Checks Pass?}
    LINT --> PASS
    BUILD --> PASS

    PASS -->|Yes| MAIN[Main Branch]
```
## Agent Tools

Luna can currently:

- Retrieve booking details
- Check apartment availability
- Calculate quotes
- Create bookings
- Cancel bookings
- Retrieve hospitality policies

State-changing actions require explicit user confirmation.

## AI Safety

Luna is allowed to propose sensitive actions but cannot authorize them herself.

For example:

User → "Cancel booking 2"

Luna → proposes `cancel_booking`

Backend → stores pending action

User → Confirm / Reject

Backend → executes only after confirmation

## Evaluation

The project includes an automated evaluation suite covering:

- Tool selection
- Multi-step tool execution
- RAG grounding
- Sensitive-action approval
- Missing resource handling
- Latency

Eval reports are generated as JSON for regression tracking.
## Tech Stack
Backend
- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
- Alembic
- Psycopg
## AI
- Gemma
- LM Studio
- Nomic Embed Text
- RAG
- Tool Calling
## Frontend
- React
- TypeScript
- Vite
- Oxlint
## Running Locally
Backend
cd backend
.\.venv\Scripts\Activate.ps1
python -m uvicorn main:app --reload

## Frontend
cd frontend
npm install
npm run dev

## Services
The application also requires:
- PostgreSQL
- LM Studio local inference server
## Current Status
The current MVP supports real booking operations, conversational state, tool-based reasoning, human approval gates, analytics, and automated evaluations.

## Future work includes:
- CI/CD
- n8n workflow automation
- MCP integrations
- deployment
- richer observability
Run:

```bash
python evals/run_evals.py

