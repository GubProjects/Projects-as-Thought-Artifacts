# Trust-First AI Customer Service Platform

**A Deterministic, Governed AI Architecture for Enterprise Support**

Knowledge is not a chatbot. Support is not a prompt. This project demonstrates how to build a production-grade AI customer service system that is trusted, auditable, and safe by design.

> **This is not an LLM app. It is a control plane with a language layer.**

## 1. The Problem

Most AI customer service tools fail in the same ways:

- They hallucinate authority
- They make promises they cannot enforce
- They act without traceability
- They scale risk faster than they scale trust

Companies want automation — but cannot risk irreversibility.

This project solves that by enforcing:

> **All authority lives outside the model. The LLM explains and proposes. The system decides and executes.**

## 2. Design Philosophy

This architecture is based on three non-negotiable constraints:

1. **Determinism before generation** — Policies and facts are determined before any language is generated
2. **Policy before privilege** — What the system can do is constrained before the model runs
3. **Evidence before execution** — All decisions are logged and auditable before action

The result is a **Deterministic Sandwich:**

```
[ Control ] → [ Language ] → [ Control ]
```

**The model is never the source of truth.**

## 3. System Architecture — The Deterministic Sandwich

```
Client (Web / Chat / Email)
   ↓
CX Gateway (auth, abuse, rate-limit)
   ↓
Conversation Orchestrator (session, loop detection)
   ↓
Intent Router Model (fast, local)
   ↓
Flow Engine (deterministic state machine)
   ↓
Policy Gate (OPA, RBAC, ABAC, limits)
   ↓
Backend Integrations (CRM, Billing, Orders)
   ↓
LLM Composer (language only)
   ↓
Validator (schema + semantic checks)
   ↓
Response + Audit + Escalation
```

### Key Principle

**Models never execute. Policies never hallucinate.**

## 4. Core Components

### CX Gateway

First-line protection and normalization.

- Auth + session validation
- Rate limiting
- Prompt injection detection
- Abuse heuristics
- Attachment validation

### Conversation Orchestrator

Maintains deterministic session state.

```json
{
  "session_id": "SESSION-UUID",
  "current_flow": "refund_v1",
  "step": "eligibility_check",
  "reentry_count": 0,
  "facts": {
    "order_id": "ORD-8831",
    "customer_sentiment": "frustrated"
  }
}
```

Triggers escalation after two failed loops.

### Intent Router (Model Layer 1)

**Purpose:** Classify user intent into flow types.

- Fast (<100ms)
- Local
- Deterministic output

**Suggested models:**
- Llama 3.2 (3B)
- Phi-3.5 Mini
- Mistral 7B

### Flow Engine

All logic is deterministic. No LLM executes a business decision.

```json
{
  "flow_completed": true,
  "final_state": "compose_response",
  "actions_executed": [
    {"type": "query"},
    {"type": "policy_gate"},
    {"type": "execute"}
  ],
  "context_for_composer": {
    "refund_amount": "20.00",
    "method": "credit"
  }
}
```

### Policy Gate (OPA)

```json
{
  "allowed": true,
  "limits": {
    "max_credit": 20.00
  },
  "audit_flags": ["customer_flagged_for_abuse"]
}
```

**No policy → no execution.**

### LLM Composer (Model Layer 2)

Receives a **Fact Packet**, not a prompt.

```json
{
  "facts": {
    "refund_amount": 20.00,
    "processing_time": "1-3 business days"
  },
  "restrictions": ["Cannot mention alternative compensation"]
}
```

### Validator

Blocks unsafe or out-of-policy responses.

```json
{
  "name": "refund_amount_match",
  "max": 20.00,
  "error": "LLM promised more than policy allows"
}
```

## 5. Interchangeable Models

All models are loaded from a registry:

```yaml
intent_router: llama3.2
composer: mistral-7b
```

**Swap models without changing code.**

## 6. Failure Modes

| Scenario | System Response |
|----------|-----------------|
| LLM hallucination | Block + escalate |
| Policy rejection | Offer authorized alternative |
| Backend timeout | Human escalation |
| Loop detection | Route to specialist |
| Injection attempt | Block + log |

## 7. Implementation Roadmap

| Phase | Focus |
|-------|-------|
| 1 | Orchestrator + routing |
| 2 | Policy + validation |
| 3 | Core flows (refunds, account, billing) |
| 4 | Security & abuse detection |
| 5 | Deployment & demo |

## 8. Success Criteria

- ✅ Zero unapproved actions
- ✅ 100% policy enforcement
- ✅ Model swap without code change
- ✅ P99 response time < 2 seconds
- ✅ 100% audit trail coverage

## 9. Why This Matters

This design proves:

- **AI can be useful without being dangerous** — Intelligence is constrained by policy
- **Control planes scale better than heuristics** — Policies enforce at scale, models cannot
- **Governance is an engineering problem** — Not compliance theater, but system architecture

**This is how AI becomes operationally safe.**

---

## Quick Start

### Prerequisites

- Python 3.10+
- Ollama (for local intent router)
- PostgreSQL (for session state)
- OPA (for policy enforcement)

### Setup

```bash
# Clone repository
git clone https://github.com/yourorg/trust-first-csx.git
cd trust-first-csx

# Create environment
python -m venv venv
source venv/bin/activate  # or `venv\Scripts\activate` on Windows

# Install dependencies
pip install -r requirements.txt

# Start Ollama (for intent router)
ollama pull llama2:7b

# Initialize database
python scripts/init_db.py

# Start OPA policy engine
opa run -s
```

### Deploy

```bash
# Development
python -m uvicorn app.main:app --reload

# Production (with gunicorn)
gunicorn app.main:app --workers 4 --bind 0.0.0.0:8000
```

## Configuration

### Model Registry

Edit `config/models.yaml`:

```yaml
intent_router:
  provider: ollama
  model: llama2:7b
  timeout: 100ms

composer:
  provider: openai
  model: gpt-4
  temperature: 0.3
  max_tokens: 256
```

### Policies

Define OPA policies in `policies/customer_service.rego`:

```rego
package customer_service

default allow = false

allow {
    input.action == "refund"
    input.amount <= 100
    input.customer_status == "verified"
}
```

### Flows

Define deterministic flows in `flows/refund_v1.yaml`:

```yaml
name: refund_v1
steps:
  - id: eligibility_check
    type: policy_gate
    policy: check_refund_eligibility
    next: get_amounts
  - id: get_amounts
    type: query_backend
    query: get_order_total
    next: compose_response
  - id: compose_response
    type: llm_compose
    model: composer
    next: validate
  - id: validate
    type: validator
    rules: [refund_amount_match, policy_compliance]
    next: execute_or_escalate
```

## Architecture Files

```
.
├── app/
│   ├── main.py              # FastAPI application
│   ├── gateway.py           # CX Gateway layer
│   ├── orchestrator.py      # Conversation Orchestrator
│   ├── intent_router.py     # Intent classification (Model Layer 1)
│   ├── flow_engine.py       # Deterministic flow execution
│   ├── policy_gate.py       # Policy enforcement (OPA)
│   ├── composer.py          # LLM Composer (Model Layer 2)
│   └── validator.py         # Response validation
├── config/
│   ├── models.yaml          # Model registry
│   └── policies.rego        # OPA policy rules
├── flows/
│   ├── refund_v1.yaml
│   ├── account_update.yaml
│   └── billing_inquiry.yaml
├── schemas/
│   ├── session.py           # Session data model
│   ├── flow_context.py      # Flow execution context
│   └── policy_decision.py   # Policy gate output
├── tests/
│   ├── test_orchestrator.py
│   ├── test_policy_gate.py
│   └── test_validator.py
└── README.md
```

## Testing

```bash
# Unit tests
pytest tests/ -v

# Policy testing
opa test policies/

# Integration tests
pytest tests/integration/ --live-backend

# Load testing
locust -f tests/load_test.py --host=http://localhost:8000
```

## Security

- **No secrets in code** — Use environment variables or secret managers
- **Validate all inputs** — CX Gateway enforces strict input validation
- **Policy-first execution** — All decisions go through OPA
- **Immutable audit logs** — Every action is logged and cannot be modified
- **Model sandboxing** — Intent router and composer run in isolated processes

## Monitoring & Observability

```bash
# View audit logs
tail -f logs/audit.log

# Monitor policy decisions
curl http://localhost:8080/debug/policies  # OPA debug endpoint

# Check session state
curl http://localhost:8000/sessions/{session_id}

# Metrics (Prometheus)
curl http://localhost:8000/metrics
```

Key metrics to track:

- `intent_router_latency_ms` — Intent classification time
- `policy_gate_allow_rate` — % of requests approved by policy
- `composer_latency_ms` — LLM response generation time
- `validator_block_rate` — % of responses blocked by validator
- `escalation_rate` — % of conversations escalated to human

## Known Limitations

- Intent router limited to ~50 intent classes (expand with hierarchical classification)
- OPA policies must be pre-defined (no dynamic policy generation)
- Composer model is stateless (context provided via Fact Packet only)
- No multi-turn conversation state persistence (single turn only, escalate for complex)

## Roadmap

- [ ] Multi-turn conversation state management
- [ ] Dynamic policy generation from business rules
- [ ] Streaming responses for better UX
- [ ] A/B testing framework for flow optimization
- [ ] Real-time policy updates without restart
- [ ] Integration with Slack, Teams, email

## Contributing

Issues and PRs welcome. Please:

1. Describe the problem or feature
2. Include test cases
3. Update documentation
4. Ensure all tests pass

## Philosophy

> **Production AI systems are defined by what they refuse to allow, not by what they can do.**

This platform treats AI as a component in a larger control system, not as the system itself. Authority is explicit, policy is enforced, and every decision is auditable.

---

**Stage:** Production-ready architecture  
**Last Updated:** December 2025  
**License:** [Add appropriate license]  
**Maintainers:** [Add team info]

For questions, open an issue or discussion.
