# Luna AI Copilot

Luna is a local-first AI hospitality operations copilot built to combine LLM reasoning with deterministic business logic, operational tools, retrieval-augmented generation, human approval gates, persistent state, automated evaluations, and workflow automation.

The project explores how an AI assistant can safely interact with real operational data without allowing the language model itself to become the source of truth.

## Key Features

- Local LLM inference with Gemma via LM Studio
- Multi-step agentic tool calling
- Retrieval-Augmented Generation for hospitality policies
- Nomic embeddings for semantic retrieval
- PostgreSQL-backed operational data
- Persistent conversation history
- Structured conversation state
- Human approval gates for state-changing actions
- Booking creation and cancellation
- Availability and pricing tools
- Pending-action workflow for sensitive operations
- Agent interaction analytics
- Automated evaluation suite
- Backend unit tests
- Mocked agent orchestration tests
- GitHub Actions CI
- n8n workflow automation
- Automated booking email notifications
- Alembic database migrations
- React + TypeScript frontend
- FastAPI backend

---

## Architecture

```mermaid
flowchart TD

    U[User] --> FE[React + TypeScript<br/>Luna Web UI]
    FE -->|REST API| API[FastAPI Backend]
    API --> AGENT[Luna Agent Orchestrator]

    AGENT --> LLM[Gemma<br/>LM Studio]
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
    APPROVAL -->|User Confirms| BOOKING

    BOOKING -->|Booking Created| N8N[n8n Automation]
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
    CI --> AGENTTESTS[Mocked Agent Tests]
    CI --> LINT[Frontend Lint]
    CI --> BUILD[Production Build]

    TESTS --> PASS{Checks Pass?}
    AGENTTESTS --> PASS
    LINT --> PASS
    BUILD --> PASS

    PASS -->|Yes| MAIN[Main Branch]
```

---

## Agent Tools

Luna can currently:

- Retrieve booking information
- Check apartment availability
- Calculate stay quotations
- Create bookings
- Cancel bookings
- Retrieve hospitality policies through RAG

The LLM does not directly modify application state.

Operational actions are executed through backend tools that enforce business rules and interact with PostgreSQL.

---

## Human-in-the-Loop Safety

State-changing operations such as booking creation and cancellation require explicit user approval.

Example flow:

```text
User
→ "Cancel booking 2"

Luna
→ requests cancel_booking

Backend
→ recognises sensitive tool
→ stores pending action
→ returns confirmation_required

User
→ Confirm

Backend
→ executes cancellation
→ updates persistent state
```

This creates a clear boundary between:

```text
LLM reasoning
        ↓
proposed action
        ↓
human authorization
        ↓
trusted backend execution
```

---

## Retrieval-Augmented Generation

Luna uses RAG for hospitality policies and house rules.

Policy documents are embedded using Nomic Embed Text and retrieved using cosine similarity.

The retrieval layer is used for questions involving:

- cancellations
- pets
- check-in rules
- operational policies
- house rules

The RAG index is lazy-loaded so importing the application does not require the local embedding server to be available. This allows deterministic tests and CI to run independently from LM Studio.

---

## Conversation Memory

Luna uses two complementary forms of conversational context.

### Conversation History

Stores the user/assistant transcript in PostgreSQL.

### Structured Conversation State

Stores authoritative operational context such as:

```json
{
  "active_booking": {},
  "last_availability": {},
  "last_quote": {}
}
```

Structured state takes precedence over stale conversational references when resolving phrases such as:

- "that booking"
- "same dates"
- "rebook it"
- "him"
- "the previous quote"

This prevents older conversational context from overriding newer operational information.

---

## Workflow Automation

Confirmed bookings trigger an n8n webhook from the backend.

Current automation flow:

```text
Confirmed Booking
        ↓
FastAPI
        ↓
n8n Webhook
        ↓
Booking Payload
        ↓
Email Notification
```

The automation layer is intentionally separated from Luna's reasoning layer.

- Luna handles reasoning and interaction
- FastAPI enforces business rules
- PostgreSQL stores authoritative state
- n8n handles deterministic downstream automation

---

## Testing

The backend contains deterministic tests that do not require a running LLM.

Current test coverage includes:

- health endpoint
- successful booking creation
- apartment validation
- capacity validation
- invalid dates
- booking conflicts
- availability checks
- quote calculation
- agent tool execution
- sensitive-action approval gates

Agent tests mock model responses so orchestration logic can be tested without LM Studio.

Example:

```text
Mocked LLM
    ↓
requests get_booking
    ↓
agent executes tool
    ↓
conversation state updated
    ↓
tool result returned
    ↓
final mocked response
```

This allows GitHub Actions to test the agent control loop without external inference infrastructure.

---

## Evaluation

The project also contains a separate AI evaluation suite covering:

- tool selection
- multi-step tool execution
- RAG grounding
- sensitive-action behaviour
- missing-resource handling
- latency

Evaluation reports are generated as JSON for regression tracking.

Run:

```bash
python evals/run_evals.py
```

The evaluation suite uses the real local model and is therefore run locally rather than during standard CI.

---

## Analytics

Agent interactions are logged to PostgreSQL.

Current metrics include:

- total requests
- average latency
- average tools used per request
- completion rate

These metrics are exposed through the backend and displayed in the Luna interface.

---

## Tech Stack

### Backend

- Python
- FastAPI
- SQLAlchemy
- PostgreSQL
- Psycopg
- Alembic

### AI

- Gemma
- LM Studio
- Nomic Embed Text
- Retrieval-Augmented Generation
- Tool Calling
- Agent Orchestration

### Frontend

- React
- TypeScript
- Vite
- Oxlint

### Automation & Engineering

- n8n
- Git
- GitHub
- GitHub Actions
- Pytest
- Docker

---

## Running Locally

### Backend

```powershell
cd backend
.\.venv\Scripts\Activate.ps1
python -m uvicorn main:app --reload
```

Backend API:

```text
http://127.0.0.1:8000
```

Swagger:

```text
http://127.0.0.1:8000/docs
```

### Frontend

```powershell
cd frontend
npm install
npm run dev
```

Frontend:

```text
http://localhost:5173
```

### Required Services

The local application also requires:

- PostgreSQL
- LM Studio
- Gemma model
- Nomic Embed Text model

n8n is required for workflow automation features.

---

## Engineering Principles

Luna is designed around several key principles:

**LLMs reason; backend services decide.**

The language model does not directly access or mutate operational data.

**PostgreSQL is the source of truth.**

Conversation text is never treated as authoritative business state.

**Sensitive actions require confirmation.**

The model may propose an action but cannot authorize it.

**External automation is decoupled from core operations.**

An n8n failure does not invalidate a booking that has already been successfully created.

**AI behaviour should be measurable.**

Unit tests, mocked-agent tests, evaluation reports, analytics, and CI are used to detect regressions.

---

## Current Status

The current MVP supports:

- conversational hospitality operations
- booking retrieval
- availability checks
- quote calculation
- booking creation
- booking cancellation
- policy retrieval
- persistent conversations
- structured operational state
- approval-gated mutations
- agent analytics
- automated testing
- AI evaluations
- GitHub CI
- n8n booking automation
- automated email notifications

---

## Future Work

Potential future extensions include:

- authentication and role-based access
- richer observability and tracing
- Redis-backed caching and distributed state
- additional n8n workflows
- calendar automation
- MCP integrations
- cloud deployment
- multi-property / multi-tenant support
- broader evaluation datasets

---

## Project Goal

Luna is primarily an engineering exploration of how to build a reliable AI operations assistant around an LLM while keeping deterministic business rules, persistent state, approvals, testing, and external automation outside the model itself.
