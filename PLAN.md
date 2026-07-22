# Client Save — Phase 1 Implementation Plan

## Tech Stack

| Layer | Choice |
|-------|--------|
| Backend | FastAPI + Python 3.11 (monolith) |
| Database | PostgreSQL + SQLAlchemy 2.0 + asyncpg |
| Voice AI | Retell AI (custom LLM WebSocket) |
| LLM | OpenAI GPT-4o mini |
| SMS | Twilio API |
| Caching | Redis |
| Frontend | FastAPI serves API only (no dashboard yet) |
| Deployment | Docker + single VM |
| Auth | JWT + API keys |

---

## Project Structure

```
client_save/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
├── .env.example
├── alembic/
│   ├── alembic.ini
│   └── versions/
├── app/
│   ├── __init__.py
│   ├── main.py
│   ├── config.py
│   ├── database.py
│   ├── models/
│   │   ├── __init__.py
│   │   ├── business.py
│   │   ├── user.py
│   │   ├── customer.py
│   │   ├── call.py
│   │   ├── call_transcript.py
│   │   ├── lead.py
│   │   ├── appointment.py
│   │   ├── knowledge_article.py
│   │   ├── pricing_rule.py
│   │   ├── notification.py
│   │   ├── integration.py
│   │   ├── industry.py
│   │   ├── module.py
│   │   └── call_analytic.py
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── businesses.py
│   │   ├── customers.py
│   │   ├── calls.py
│   │   ├── leads.py
│   │   ├── knowledge.py
│   │   ├── pricing.py
│   │   ├── appointments.py
│   │   ├── analytics.py
│   │   ├── webhooks/
│   │   │   ├── __init__.py
│   │   │   ├── retell.py
│   │   │   └── twilio.py
│   │   └── sms.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── auth.py
│   │   ├── retell.py
│   │   ├── twilio.py
│   │   ├── notifications.py
│   │   └── analytics.py
│   ├── conversation/
│   │   ├── __init__.py
│   │   ├── engine.py
│   │   ├── websocket.py
│   │   └── state.py
│   ├── sdk/
│   │   ├── __init__.py
│   │   ├── module.py
│   │   ├── models.py
│   │   └── registry.py
│   └── modules/
│       └── hvac/
│           ├── __init__.py
│           ├── plugin.py
│           ├── intents.py
│           ├── pricing.py
│           ├── faq.py
│           ├── conversation_rules.py
│           ├── qualification.py
│           ├── emergency.py
│           ├── services.py
│           └── prompts.py
├── tests/
│   ├── conftest.py
│   ├── test_routers/
│   ├── test_conversation/
│   └── test_modules/
```

---

## Database Schema

### 14 Tables

| Table | Purpose |
|-------|---------|
| `businesses` | Tenants (HVAC companies) |
| `users` | Owners, staff, technicians |
| `customers` | Callers |
| `calls` | Inbound/outbound call records |
| `call_transcripts` | Per-turn transcript lines |
| `leads` | Qualified leads from calls |
| `appointments` | Booked service appointments |
| `knowledge_articles` | Per-business FAQ |
| `pricing_rules` | Per-business price ranges (cents) |
| `notifications` | SMS/email/push log |
| `integrations` | CRM/calendar connections |
| `industries` | Registry of available industry types |
| `modules` | Which industries a business enables |
| `call_analytics` | Daily aggregates for dashboard |

**Conventions:**
- All PKs: UUID with `gen_random_uuid()`
- All timestamps: `timestamptz` with `DEFAULT now()`
- `updated_at` auto-updated via trigger
- Soft deletes via nullable `deleted_at`
- Unique indexes with `WHERE deleted_at IS NULL`
- Composite indexes on `(business_id, created_at DESC)`
- Row-level security enabled on all tenant-scoped tables
- Prices stored in cents (integer)

---

## Module SDK Architecture

### BusinessModule ABC

Each industry module implements 8 capability groups via a single abstract base class:

| Capability | Method(s) |
|------------|-----------|
| Metadata | `module_id`, `display_name`, `version` |
| Intent Classification | `get_supported_intents()`, `classify_intent()` |
| Pricing | `get_pricing_templates()`, `calculate_estimate()` |
| FAQ | `get_faq_entries()` |
| Conversation Rules | `get_conversation_rules()`, `evaluate_rules()` |
| Qualification | `get_qualification_flow()`, `validate_qualification_response()` |
| Emergency Detection | `detect_emergency()` |
| Service Definitions | `get_service_definitions()`, `get_service_by_id()` |
| Prompt Templates | `get_prompt_templates()` |

### Module Discovery

- Modules declare themselves via `pyproject.toml` entry points under `saas.business_modules`
- `ModuleRegistry` scans installed packages at startup
- Tenant-module binding stored in `modules` table

### Conversation Engine Lifecycle (per turn)

```
Emergency Check → Intent Classification → Rules → Qualification → Prompt Assembly → LLM
```

---

## Retell AI Integration

### FastAPI Endpoints

| Endpoint | Protocol | Purpose |
|----------|----------|---------|
| `POST /webhooks/retell/inbound` | HTTP | Pre-call: reject spam, inject dynamic vars |
| `POST /webhooks/retell/call-event` | HTTP | Call lifecycle: started, ended, analyzed, transcript |
| `WS /llm-websocket/{call_id}` | WebSocket | Live conversation control (custom LLM) |
| `POST /webhooks/retell/functions/{name}` | HTTP | Tool calls (create_lead, calculate_pricing, etc.) |
| `POST /webhooks/twilio/sms` | HTTP | Inbound SMS replies |

### Call Flow

```
Caller dials → Retell inbound webhook (lookup caller, inject vars)
  → Call connects → Retell opens WebSocket to FastAPI
  → FastAPI sends greeting + HVAC system prompt
  → Retell streams transcript as caller speaks
  → ConversationEngine: emergency check → intent classify → qualify → LLM respond
  → Tool calls: create_lead, calculate_pricing, check_availability
  → Call ends → Webhook fires → SMS confirmation via Twilio
```

---

## Phase 1 Build Order (8 Sprints)

### Sprint 1: Foundation
- FastAPI app scaffold with config, database, logging
- SQLAlchemy models (all 14 tables)
- Alembic migration setup
- Docker + docker-compose
- Health check endpoint

### Sprint 2: Auth + Multi-Tenancy
- JWT authentication (signup, login, refresh)
- API key middleware for webhooks
- Tenant resolution middleware

### Sprint 3: Module SDK + HVAC Module
- `sdk/module.py` ABC
- `sdk/models.py` data classes
- `sdk/registry.py` module discovery
- Full HVAC module implementation

### Sprint 4: Retell AI Integration
- Retell API client
- Inbound webhook (pre-call)
- Call-event webhook (post-call)
- WebSocket handler (`/llm-websocket/{call_id}`)
- Conversation engine + state machine

### Sprint 5: Conversational Lead Capture
- Inbound call → greeting → intent → lead collection
- Lead CRUD endpoints
- Customer lookup by phone
- Store calls, transcripts, leads

### Sprint 6: SMS + Notifications
- Twilio SMS sender
- SMS confirmation after calls
- Owner notification (new lead alert)
- SMS endpoints

### Sprint 7: Tool Calling
- Function endpoints for Retell tool calls
- `create_lead`, `calculate_pricing`, `check_availability`
- `schedule_appointment`, `lookup_lead`

### Sprint 8: API Polish
- All REST API endpoints per PRD
- Webhook signature verification
- Rate limiting
- Error handling middleware
- Structured logging

---

## Deployment

- **Dockerfile**: Multi-stage `python:3.11-slim`
- **docker-compose.yml**: FastAPI app + PostgreSQL 16 + Redis 7
- **Environment**: `.env` file for all secrets
- **Migrations**: Alembic (never `drizzle push`)

---

## Out of Scope for Phase 1

- Frontend dashboard (Phase 2)
- Billing / subscriptions
- CRM integrations
- External calendar sync (basic appointment storage only)
- Multi-industry (HVAC only; SDK ready for future modules)
